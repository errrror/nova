---
kind: component
scope: nova-core-engine
status: draft
origin: generated
source_paths: [nova/compute/api.py, nova/compute/manager.py, nova/compute/rpcapi.py, nova/compute/resource_tracker.py, nova/compute/claims.py, nova/compute/task_states.py, nova/scheduler/manager.py, nova/scheduler/filter_scheduler.py, nova/virt/driver.py, nova/virt/libvirt/driver.py]
symbols: [ComputeManager, build_and_run_instance, _do_build_and_run_instance, live_migration, finish_resize, SchedulerManager, select_destinations, FilterScheduler, _schedule, ResourceTracker, Claim, ComputeDriver, LibvirtDriver]
upstream: [architecture/api-service.md, architecture/async-job-worker.md]
downstream: [business/instance-lifecycle.md, business/scheduling.md, business/domain-models/resource-provider.md, integrations/downstream/placement.md, integrations/downstream/neutron.md]
---

# Nova 核心引擎：计算编排、调度决策与虚拟化抽象

核心引擎由两套 Manager 构成：`ComputeManager` 负责单个实例从调度结果到 hypervisor 落地的状态机，`SchedulerManager` 结合 placement 候选资源与 filter/weight 管线选出宿主机。两者之间不直接通信，全部经 conductor 与 RPC 转发；底层由 `ComputeDriver` 抽象屏蔽 Hypervisor 差异，`LibvirtDriver` 是生产实现。引擎级不变量与扩展点见 [`business/scheduling.md`](../business/scheduling.md) 与 [`business/instance-lifecycle.md`](../business/instance-lifecycle.md)。

## 1. 引擎核心不变量（Hard Invariants）

1. **状态双维度不变量**：实例的稳定态（`vm_state`）与中间态（`task_state`）必须同步推进。`nova/compute/task_states.py:29-32` 把创建过程拆为 `SCHEDULING` → `BLOCK_DEVICE_MAPPING` → `NETWORKING` → `SPAWNING`；`nova/compute/manager.py:1436-1438` 在 `_allocate_network()` 中把 `vm_state` 置为 `BUILDING`、`task_state` 置为 `NETWORKING` 并以 `expected_task_state=[None]` 写库，形成乐观锁。误把稳定态当任务态会让控制面永远认为实例仍在转圈。
2. **RPC 版本协商不变量**：`nova/compute/rpcapi.py:343` 的 `ComputeAPI.__init__` 以 `messaging.Target(topic=RPC_TOPIC, version='4.0')` 起步，`upgrade_level == 'auto'` 时调用 `_determine_version_cap()`（`:356`）从 `Service.get_minimum_version` 与 `SERVICE_VERSION_HISTORY` 推导上限；没有 nova-compute 在线时回落到 mitaka 别名（`:367-371`）。跨版本新增 RPC 方法必须受此上限约束。
3. **资源先声明后落地不变量**：调度器在 placement 侧先 `claim` 候选分配（`nova/scheduler/filter_scheduler.py:210-213`），compute 节点再用 `ResourceTracker.instance_claim()`（`nova/compute/resource_tracker.py:152`）做本地预留；二者不一致时以 placement 账本为准并触发重调度或清理。
4. **数据库访问隔离不变量**：`nova/cmd/compute.py:53-54` 先 `block_db_access('nova-compute')` 再把 `NovaObject.indirection_api` 设为 `ConductorAPI()`，因此 `ComputeManager` 不能直接读写 `instances` 表，所有持久化经 conductor RPC，细节见 [`architecture/data-and-adapter.md`](data-and-adapter.md)。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class ComputeManager {
        +build_and_run_instance()
        +live_migration()
    }
    class SchedulerManager {
        +select_destinations()
    }
    class FilterScheduler {
        +_schedule()
    }
    class ResourceTracker {
        +instance_claim()
    }
    class Claim {
        +abort()
    }
    class ComputeDriver {
        +spawn()
    }
    class LibvirtDriver {
        +spawn()
    }
    ComputeManager --> ResourceTracker
    ResourceTracker --> Claim
    ComputeManager --> ComputeDriver
    LibvirtDriver --|> ComputeDriver
    SchedulerManager --> FilterScheduler
```

| 核心符号 | 源码锚点 | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `ComputeManager` | `nova/compute/manager.py`（`build_and_run_instance` 在 `:1702`） | 实例任务表、构建信号量、ResourceTracker | 每 compute 进程单例，由 `SERVICE_MANAGERS` 反射加载 |
| `SchedulerManager` | `nova/scheduler/manager.py:64` | `placement_client`、stevedore 加载的 `driver` | 每 scheduler 进程单例，`target` 版本 4.4（`:67`） |
| `FilterScheduler` | `nova/scheduler/filter_scheduler.py:40` | HostManager、notifier、placement client | 由 `nova.scheduler.driver` 入口点选中（`setup.cfg:84-88`） |
| `ResourceTracker` | `nova/compute/resource_tracker.py:128` | 节点资源视图、迁移映射 | 每 compute 节点一个，随 `update_available_resource()` 刷新 |
| `Claim` | `nova/compute/claims.py:65` | 预留的 vCPU/内存/磁盘额度 | 短生命周期，构建失败时 `abort_instance_claim()` 回滚 |
| `ComputeDriver` | `nova/virt/driver.py:93`（全文 1649 行） | 抽象接口集合 | 定义 `spawn`（`:264`）、`get_available_resource`（`:796`）、`live_migration`（`:822`） |
| `LibvirtDriver` | `nova/virt/libvirt/driver.py:295`（全文 8072 行） | libvirt 连接、域对象 | 具体 `spawn`（`:2779`）、`get_available_resource`（`:5759`）、`live_migration`（`:6211`） |

## 3. 创建实例主管线与关键阈值

```text
nova/compute/api.py:1584 create(context, instance_type, image_href) -> (instances, reservation_id)
  ├─ [准入] nova/compute/api.py:1584 create -> 校验 network/quota/scheduler_hints
  ├─ [调度] nova/scheduler/manager.py:104 select_destinations(ctxt, request_spec) -> dest_dicts
  ├─ [编排] nova/conductor/manager.py:928 schedule_and_build_instances(context, build_requests, ...) -> hosts
  └─ [落地] nova/compute/manager.py:1702 build_and_run_instance(context, instance, image, request_spec, ...) -> 实例 ACTIVE
       └─ nova/compute/manager.py:1760 _do_build_and_run_instance(context, instance, image, ...) -> 驱动 spawn
```

`nova/compute/manager.py:1702` 的 `build_and_run_instance()` 带 `@wrap_exception()`、`@reverts_task_state`、`@wrap_instance_fault` 三个装饰器（`:1699-1701`），内部先用 `@utils.synchronized(instance.uuid)` 的内部函数 `_locked_do_build_and_run_instance` 拿实例级锁（`:1708-1714`），再进入 `_build_semaphore` 限制并发构建数。锁内调用 `_do_build_and_run_instance()`（`:1760`）；任何异常都会把 `result` 置为 `build_results.FAILED` 并由装饰器回滚任务态。网络准备走 `nova/compute/manager.py:1427` 的 `_allocate_network()`，它返回 `NetworkInfoAsyncWrapper` 懒解析对象（`:1442-1445`），Neutron 接口的异步语义见 [`integrations/downstream/neutron.md`](../integrations/downstream/neutron.md)。

| 关键机制 | 代码值 / 符号 | 源码位置 | 修改影响 |
|---|---|---|---|
| 实例构建并发闸 | `self._build_semaphore` | `nova/compute/manager.py:1714` | 放宽会增加宿主机并发 spawn 压力 |
| 网络异步包装 | `NetworkInfoAsyncWrapper` | `nova/compute/manager.py:1442` | 提前求值会阻塞 `NETWORKING` 阶段 |
| RPC 目标版本 | `version='4.0'`，`RPC_TOPIC="compute"` | `nova/compute/rpcapi.py:34,345` | 新增客户端方法需评估 `version_cap` 兼容 |
| 调度驱动选择 | `CONF.scheduler.driver` + stevedore 组 `nova.scheduler.driver` | `nova/scheduler/manager.py:74-79`、`setup.cfg:84-88` | 新驱动必须登记入口点 |
| 调度结果三元组 | `host` / `nodename` / `limits` | `nova/scheduler/manager.py:109-111` | 字段变更会传导到 claim 与 conductor |

## 4. 调度引擎：placement 候选与 filter/weight 管线

`nova/scheduler/manager.py:104` 的 `select_destinations(ctxt, request_spec=None, filter_properties=None, spec_obj=_sentinel, instance_uuids=None)` 先把旧字典参数转成 `objects.RequestSpec`（`:117-120`），再由 `utils.resources_from_request_spec(spec_obj)` 抽取资源需求（`:121`）。若驱动 `USES_ALLOCATION_CANDIDATES` 为真，调用 `self.placement_client.get_allocation_candidates(resources)`（`:124`）；连线失败返回 `None` 时按无候选处理并抛 `NoValidHost`（`:125-137`），成功则按 `resource_provider.uuid` 把分配请求聚合成 `alloc_reqs_by_rp_uuid`（`:142-146`），最后调用 `self.driver.select_destinations(...)`（`:148-149`）。placement 账本的读写契约见 [`integrations/downstream/placement.md`](../integrations/downstream/placement.md)。

`nova/scheduler/filter_scheduler.py:46` 的 `select_destinations()` 先上报 `scheduler.select_destinations.start` 通知（`:77-79`），再调 `_schedule()`（`:111`），候选不足时把 `host.updated = None` 以便下次刷新并抛 `NoValidHost`（`:85-104`）。`_schedule()` 内部 `_get_all_host_states()`（`:322`）拿到主机状态迭代器，`_get_sorted_hosts()`（`:290`）按 filter 与 weigher 排序，逐个尝试 `_claim_resources()`（`:247`，调用点 `:210-213`）；全部失败则 `_cleanup_allocations()` 回滚已占用分配。过滤模块位于 `nova/scheduler/filters/`（27 个模块文件，其中 `utils.py` 为共享辅助），权重模块位于 `nova/scheduler/weights/`（6 个：`affinity`、`disk`、`io_ops`、`metrics`、`pci`、`ram`）。新增过滤器或权重器不得在此硬编码新状态字面量，应复用 `nova/fields.py` 的字段类型。

## 5. 资源核算、迁移状态机与驱动边界

`nova/compute/manager.py:6591` 的 `update_available_resource(context, startup=False)` 是 compute 侧资源同步入口：它从 DB 读取 `compute_nodes` 行（`:6602-6604`），取 `driver.get_available_nodes()`（`:6605`）并逐节点刷新。`ResourceTracker.update_available_resource()`（`nova/compute/resource_tracker.py:624`）把 hypervisor 视图写回 `compute_nodes` 表，字段包括 `vcpus`/`memory_mb`/`local_gb` 及其 `*_used` 版本（`nova/db/sqlalchemy/models.py:130-135`）。本地预留由 `Claim`（`nova/compute/claims.py:65`）计算，失败时 `abort_instance_claim()`（`nova/compute/resource_tracker.py:412`）回滚。

迁移与变配的关键入口集中在 `ComputeManager`：`live_migration()` 在 `nova/compute/manager.py:5442`，底层交给 `LibvirtDriver.live_migration()`（`nova/virt/libvirt/driver.py:6211`）；磁盘与电源切换由 `migrate_disk_and_power_off()`（`nova/virt/libvirt/driver.py:7398`）执行；resize 落地为 `finish_resize()`（`nova/compute/manager.py:4006`）与 `_finish_resize()`（`:3922`）。这些动作都以 `Migration` OVO 记录进度，字段与生命周期见 [`business/domain-models/migration.md`](../business/domain-models/migration.md)。驱动接口 `ComputeDriver`（`nova/virt/driver.py:93`）只定义契约，新增后端必须实现 `spawn`/`get_available_resource`/`live_migration` 等核心方法，否则 `LibvirtDriver` 之外的实现无法被 `nova-compute` 正常驱动。资源同步在启动时同样关键：`nova/compute/manager.py:6591` 的 `update_available_resource()` 接受 `startup=True` 参数，先用 `_get_compute_nodes_in_db()` 对账已有节点，再遍历 `driver.get_available_nodes()` 返回的节点名逐个刷新；驱动返回的节点集合与数据库记录不一致时，由 `ResourceTracker` 在 `_init_compute_node()`（`nova/compute/resource_tracker.py:519`）中补齐登记。因此替换虚拟化后端时，除了实现抽象接口，还必须保证 `get_available_nodes()` 返回稳定的节点标识，否则重启后会被识别成新节点，已有实例的资源归属出现漂移。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增调度过滤器：在 `nova/scheduler/filters/` 增加模块 → 确认其依赖的 `RequestSpec` 字段已在 `nova/objects/request_spec.py` 中定义 → 同步 [`business/scheduling.md`](../business/scheduling.md) 的过滤阶段说明 → 运行 `python -m pytest nova/tests/unit/scheduler/test_filter_scheduler.py -q`。
2. 修改 `spawn` 调用参数：需同时改 `nova/virt/driver.py:264` 的抽象签名与 `nova/virt/libvirt/driver.py:2779` 的实现，并核对 `nova/compute/manager.py:1760` 的调用点；任一遗漏都会在运行时抛 `TypeError`。
3. 变更任务态字面量：先改 `nova/compute/task_states.py` 的别名来源，再核对 `nova/compute/manager.py:1436-1438`、`:1702` 附近的 `expected_task_state` 集合，并同步 [`contracts/error-codes.md`](../contracts/error-codes.md) 与 [`overview/glossary.md`](../overview/glossary.md)。
4. 提高 RPC 版本：`nova/compute/rpcapi.py:345` 的 `version` 与 `_determine_version_cap()`（`:356`）必须一起调整，同时更新 [`contracts/api-reference.md`](../contracts/api-reference.md) 的兼容矩阵，避免旧 compute 节点收到无法解析的方法。
5. 验证命令：在仓库根目录执行 `python -m pytest nova/tests/unit/compute/test_compute.py -q`、`python -m pytest nova/tests/unit/scheduler/test_scheduler.py -q` 与 `python -m pytest nova/tests/unit/virt/libvirt/test_driver.py -q`，分别覆盖计算编排、调度入口与驱动实现。
