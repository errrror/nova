---
kind: workflow
scope: instance-lifecycle
status: draft
origin: generated
source_paths: [nova/compute/api.py, nova/compute/manager.py, nova/compute/rpcapi.py, nova/compute/task_states.py, nova/compute/vm_states.py, nova/compute/instance_actions.py, nova/quota.py]
symbols: [create, _create_image, build_and_run_instance, _allocate_network, terminate_instance, rebuild_instance, reboot_instance, snapshot_instance, resize_instance, live_migration, update_available_resource]
upstream: [business/index.md, contracts/api-reference.md, overview/glossary.md]
downstream: [business/domain-models/instance.md, business/domain-models/migration.md, business/domain-models/resource-provider.md]
---

# 实例生命周期：从创建到销毁的全流程编排

本页把 `Instance` 的创建、变配、电源操作、快照与销毁等动作收敛为一张可 O(1) 定位的执行图。每个动作都是「API 准入 → conductor 转发 → compute Manager 落地 → 驱动执行 → 双维状态回写」的五段式结构；稳定态（`vm_state`）与中间态（`task_state`）的精确定义见[术语表](../overview/glossary.md)，实例字段字典见[实例领域模型](domain-models/instance.md)。所有状态字面量来自 `nova/compute/task_states.py` 与 `nova/compute/vm_states.py` 的字段别名，禁止硬编码新字面量。

## 1. 符号级端到端执行调用树

```text
POST /servers -> nova/compute/api.py:1584 create(context, instance_type, image_href, ...)
  ├─ [准入: 配额] nova/quota.py:41 DbQuotaDriver.reserve(context, resources)
  │    └─ 配额不足 -> 抛 QuotaExceededError，实例不落库
  ├─ [镜像] nova/compute/api.py:2725 _create_image(context, instance, name, image_type, ...)
  │    └─ image_href 为空且无块设备映射 -> 抛无启动源错误
  ├─ [调度] nova/scheduler/manager.py:105 select_destinations(ctxt, request_spec) -> dests
  │    └─ 无候选主机 -> 抛 NoValidHost(reason="")，回滚已预留配额
  ├─ [RPC] nova/compute/rpcapi.py:34 RPC_TOPIC="compute" -> cast build_and_run_instance
  └─ [落地] nova/compute/manager.py:1702 build_and_run_instance(context, instance, image, request_spec, ...)
       ├─ [实例锁] 内部函数 _locked_do_build_and_run_instance 以 instance.uuid 加同步锁
       ├─ [并发闸] self._build_semaphore 限制并发 spawn 数
       ├─ [网络] nova/compute/manager.py:1427 _allocate_network(...) -> NetworkInfoAsyncWrapper
       │    └─ nova/compute/manager.py:1438 写 vm_state=BUILDING, task_state=NETWORKING, expected_task_state=[None]
       └─ [驱动] 经 ComputeDriver.spawn 落地，成功后 vm_state=ACTIVE, task_state=None
```

`nova/compute/manager.py:1702` 的 `build_and_run_instance()` 带 `@wrap_exception()`、`@reverts_task_state`、`@wrap_instance_fault` 三个装饰器，网络准备走 `nova/compute/manager.py:1427` 的 `_allocate_network()`，返回 `NetworkInfoAsyncWrapper` 懒解析对象。Neutron 侧的异步端口语义见[网络下游契约](../integrations/downstream/neutron.md)。

## 2. 分阶段业务规则与分支判定表

> 下表阈值与布尔条件均从源码真实 `if/else`、`expected_task_state` 集合与状态常量中提取。

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 配额准入 | `DbQuotaDriver` (`nova/quota.py:41`) | 预留量超过项目上限 | 抛 `QuotaExceededError` 立即中止 | 无实例写入 |
| 镜像准备 | `_create_image` (`nova/compute/api.py:2725`) | `image_href` 为空且无 block device mapping | 抛无启动源错误；有映射则跳过 | 写入 `image_ref`/`kernel_id`/`ramdisk_id` |
| 网络分配 | `_allocate_network` (`nova/compute/manager.py:1427`) | `requested_networks is None` | 走默认网络分配，否则按指定网络 | `:1438` 以 `expected_task_state=[None]` 写 `BUILDING`/`NETWORKING` |
| 构建并发 | `build_and_run_instance` (`nova/compute/manager.py:1702`) | `_build_semaphore` 达上限 | 阻塞等待，超限不丢弃请求 | 持锁期间禁止同 UUID 并发构建 |
| 软硬重启分流 | `reboot_instance` (`nova/compute/manager.py:2976`) | `reboot_type == "SOFT"` vs 其他 | 软重启置 `REBOOT_PENDING`，硬重启置 `REBOOT_PENDING_HARD` | 期望态分别为 `(REBOOTING, REBOOT_PENDING, REBOOT_STARTED)` 与硬重启三元组（`:2982-2989`） |
| 救援态保持 | `reboot_instance` (`nova/compute/manager.py:3022`) | `instance.vm_state == vm_states.RESCUED` | 保持 `RESCUED`，否则回 `ACTIVE` | 重启后稳定态落点（`:3022-3025`） |
| 快照上传 | `snapshot_instance` (`nova/compute/manager.py:3105`) | `expected_task_state=IMAGE_SNAPSHOT_PENDING` | 先打快照再 `IMAGE_UPLOADING` 上传 Glance | `:3119`、`:3168` 分两段落库 |

## 3. 实体状态机与合法迁移约束

实例的稳定态由 `nova/compute/vm_states.py` 定义（`ACTIVE` 在 `:34`、`BUILDING` 在 `:37`、`PAUSED` 在 `:39`、`SUSPENDED` 在 `:42`、`RESCUED` 在 `:48`、`SHELVED` 在 `:63`），中间态由 `nova/compute/task_states.py` 定义（`SCHEDULING` 在 `:29`、`NETWORKING` 在 `:31`、`SPAWNING` 在 `:32`、`MIGRATING` 在 `:97`、`DELETING` 在 `:100`）。合法迁移约束如下。

```mermaid
stateDiagram-v2
    [*] --> BUILDING: 调度命中并开始构建
    BUILDING --> ACTIVE: 驱动启动成功
    ACTIVE --> PAUSED: 执行暂停
    PAUSED --> ACTIVE: 执行取消暂停
    ACTIVE --> SUSPENDED: 执行挂起
    SUSPENDED --> ACTIVE: 执行唤醒
    ACTIVE --> REBOOTING: 执行重启
    REBOOTING --> ACTIVE: 重启完成
    ACTIVE --> RESCUED: 进入救援模式
    ACTIVE --> DELETED: 执行销毁
```

- **电源操作落点铁律**：`pause_instance`（`nova/compute/manager.py:4069`）写 `vm_state=PAUSED`、`expected_task_state=PAUSING`（`:4081`）；`unpause_instance`（`:4091`）写 `vm_state=ACTIVE`、`expected_task_state=UNPAUSING`（`:4103`）；`suspend_instance`（`:4167`）先把旧态存入 `system_metadata['old_vm_state']`（`:4172`），再写 `SUSPENDED`（`:4181`）；`resume_instance`（`:4193`）从该键恢复旧态，缺省回 `ACTIVE`（`:4215-4216`）。

## 4. 生命周期动作入口与状态落点总表

| 业务动作 | RPC 入口（`路径:行号`） | 前置中间态 | 落点稳定态 | 关联记录 |
|---|---|---|---|---|
| 创建并运行 | `build_and_run_instance` (`nova/compute/manager.py:1702`) | `NETWORKING`→`SPAWNING` | `ACTIVE` | `Instance`（见[实例模型](domain-models/instance.md)） |
| 重建 | `rebuild_instance` (`nova/compute/manager.py:2678`) | `REBUILDING`→`REBUILD_SPAWNING` | `ACTIVE` | `Instance.image_ref` 变更 |
| 重启 | `reboot_instance` (`nova/compute/manager.py:2976`) | `REBOOT_PENDING` | `ACTIVE` 或 `RESCUED` | 无 |
| 快照 | `snapshot_instance` (`nova/compute/manager.py:3105`) | `IMAGE_SNAPSHOT_PENDING`→`IMAGE_UPLOADING` | 不变 | Glance 镜像 |
| 变配 | `resize_instance` (`nova/compute/manager.py:3829`) | `RESIZE_PREP`→`RESIZE_MIGRATING`→`RESIZE_FINISH` | `ACTIVE` | `Migration`（见[迁移模型](domain-models/migration.md)） |
| 暂停 / 恢复 | `pause_instance` (`:4069`) / `unpause_instance` (`:4091`) | `PAUSING` / `UNPAUSING` | `PAUSED` / `ACTIVE` | 无 |
| 挂起 / 唤醒 | `suspend_instance` (`:4167`) / `resume_instance` (`:4193`) | `SUSPENDING` / `RESUMING` | `SUSPENDED` / 旧态 | `system_metadata` |
| 热迁移 | `live_migration` (`nova/compute/manager.py:5442`) | `MIGRATING` | `ACTIVE` | `Migration` |
| 销毁 | `terminate_instance` (`nova/compute/manager.py:2400`) | `DELETING` | `DELETED` | 回收配额与[资源分配](domain-models/resource-provider.md) |

## 5. 幂等、并发互斥与异常补偿回滚表

| 边界场景 | 源码检测条件（`路径:行号`） | 保护与回滚动作 |
|---|---|---|
| 同 UUID 并发构建 | `build_and_run_instance` 内 `@utils.synchronized(instance.uuid)`（`:1702` 内部函数） | 实例级锁串行化，后到请求等待 |
| 状态被并发改写 | `instance.save(expected_task_state=...)`（如 `:1438`、`:4081`） | 乐观锁不匹配抛 `InstanceTaskStateInvalid`，拒绝写库 |
| 构建中途异常 | `@reverts_task_state` 装饰（`:1700` 附近） | 回滚任务态并写 `InstanceFault` |
| 配额预留后失败 | API 准入阶段 `DbQuotaDriver`（`nova/quota.py:41`） | 调度失败时释放已预留配额 |
| 资源视图陈旧 | `update_available_resource` (`nova/compute/manager.py:6591`) | 以 placement 账本为准刷新 `compute_nodes` |

## 6. 关键机制深度解读

`build_and_run_instance()` 的装饰器栈是理解构建失败语义的钥匙：`@wrap_exception()` 把内部异常转成对上层友好的 RPC 异常，`@reverts_task_state` 在异常时回滚任务态，`@wrap_instance_fault` 把异常写入实例故障记录。这三层保证任何构建中途失败都不会让实例停留在语义不明的中间态，运维可从故障表直接定位失败原因。

实例级同步锁与并发闸是两道不同的护栏。前者以实例 UUID 为粒度串行化同一实例的重复操作，避免两个 RPC 同时推进同一状态机；后者以构建信号量限制单节点并发启动数量，防止大量并发构建压垮虚拟化层。二者叠加意味着同一实例的重复请求会排队而非并发写库，不同实例则受节点级并发上限约束。

乐观锁是全流程的隐藏主线。每次保存实例都携带期望任务态，数据库层的 `instance_update`（`nova/db/sqlalchemy/api.py:2638`）以期望参数核对，不匹配时抛实例任务态非法异常。这正是软重启与硬重启各自维护三元组期望态的原因（`nova/compute/manager.py:2982-2989`）：允许请求在重启中、重启待定、重启已启动三个合法起点中的任意一个继续推进，既容忍并发状态推进，又不放过非法跃迁。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增生命周期动作：先在 `nova/compute/manager.py` 定义 Manager 方法并在 `nova/compute/rpcapi.py` 暴露客户端方法 → 在 `nova/compute/instance_actions.py` 登记动作 → 同步本页第 4 节总表与[术语表](../overview/glossary.md)。
2. 变更任务态字面量：先改 `nova/compute/task_states.py` 的别名来源 → 核对全部 `expected_task_state` 集合（如 `nova/compute/manager.py:1438`、`:4081`）→ 同步本页第 3 节状态机与[错误码契约](../contracts/error-codes.md)。
3. 改动双维状态回写：需同时核对 `nova/compute/vm_states.py` 的稳定态常量与 `nova/compute/manager.py` 的落点赋值，避免 UI 永远转圈。
4. 验证命令：在仓库根目录执行 `python -m pytest nova/tests/unit/compute/test_compute.py -q` 与 `python -m pytest nova/tests/unit/compute/test_compute_manager.py -q`，覆盖创建、重启与电源操作闭环。
