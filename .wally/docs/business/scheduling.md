---
kind: workflow
scope: instance-scheduling
status: draft
origin: generated
source_paths: [nova/scheduler/manager.py, nova/scheduler/filter_scheduler.py, nova/scheduler/host_manager.py, nova/objects/request_spec.py, nova/scheduler/filters, nova/scheduler/weights, setup.cfg, nova/objects/resource_provider.py]
symbols: [SchedulerManager, select_destinations, _expire_reservations, _discover_hosts_in_cells, _run_periodic_tasks, _schedule, USES_ALLOCATION_CANDIDATES, get_allocation_candidates, NoValidHost, RequestSpec, Destination, FilterScheduler]
upstream: [business/index.md, architecture/core-engine.md, contracts/api-reference.md]
downstream: [business/domain-models/resource-provider.md, integrations/downstream/placement.md, business/instance-lifecycle.md]
---

# 实例调度：候选查询、过滤与权重决策闭环

本页描述 `RequestSpec` 如何经 `SchedulerManager` 转成 placement 候选查询，再由 `FilterScheduler` 经过滤器与权重器选出宿主机的完整链路。调度器在 placement 侧先声明分配，compute 节点再做本地 claim；调度结果与实例落地见[实例生命周期](instance-lifecycle.md)，账本实体见[资源提供者模型](domain-models/resource-provider.md)。调度输入契约 `RequestSpec` 与输出 `Destination` 的精确定义见[术语表](../overview/glossary.md)。

## 1. 符号级端到端执行调用树

```text
cast scheduler.select_destinations -> nova/scheduler/manager.py:105 select_destinations(ctxt, request_spec, filter_properties, ...)
  ├─ [旧字典兼容] nova/scheduler/manager.py:117 将 filter_properties 转为 objects.RequestSpec (:34)
  ├─ [资源抽取] utils.resources_from_request_spec(spec_obj) -> resources 字典
  ├─ [候选查询] if self.driver.USES_ALLOCATION_CANDIDATES (:123)
  │    ├─ nova/scheduler/manager.py:124 placement_client.get_allocation_candidates(resources)
  │    ├─ 连线失败返回 None -> nova/scheduler/manager.py:137 raise NoValidHost(reason="")
  │    └─ 成功 -> 按 resource_provider.uuid 聚合 alloc_reqs_by_rp_uuid (:142-146)
  └─ [驱动决策] nova/scheduler/manager.py:148 driver.select_destinations(ctxt, spec_obj, instance_uuids, alloc_reqs_by_rp_uuid, provider_summaries)
       └─ nova/scheduler/filter_scheduler.py:46 select_destinations -> :111 _schedule -> Destination(host, nodename, limits)
```

`nova/scheduler/manager.py:64` 的 `SchedulerManager` 是每 scheduler 进程单例，由 stevedore 入口点加载驱动；`setup.cfg:84` 的 `nova.scheduler.driver` 组把 `filter_scheduler` 映射到 `nova.scheduler.filter_scheduler:FilterScheduler`。placement 查询的字段变形见[上下游映射矩阵](../integrations/topology-and-mapping.md)。

## 2. 周期任务与候选查询精确规则表

> 下列行号已按当前工作树核对，周期任务的 `def` 行较任务简报略有偏移。

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 常量 | 命中分支行为 | 数据副作用 |
|---|---|---|---|---|
| 预留过期 | `_expire_reservations` (`nova/scheduler/manager.py:84`) | 周期任务触发 | 清理过期 reservation 记录 | 释放陈旧预留 |
| 单元发现 | `_discover_hosts_in_cells` (`nova/scheduler/manager.py:90`) | 周期任务触发 | 刷新各 cell 的宿主机集合 | 更新 `HostManager` 状态 |
| 周期调度 | `_run_periodic_tasks` (`nova/scheduler/manager.py:101`) | 周期任务触发 | 顺序执行上述清理与发现 | 维护可用主机视图 |
| 候选分支 | `select_destinations` (`nova/scheduler/manager.py:123`) | `self.driver.USES_ALLOCATION_CANDIDATES` 为真 | 走 placement 候选查询，否则跳过 | 得到 `alloc_reqs_by_rp_uuid` |
| 连线失败 | `select_destinations` (`nova/scheduler/manager.py:125-137`) | `res is None` | `provider_summaries` 置空并按无候选处理 | `:137` 抛 `NoValidHost(reason="")` |
| 分配聚合 | `select_destinations` (`nova/scheduler/manager.py:142-146`) | 遍历 `allocation_requests` | 按 `resource_provider.uuid` 分组追加 | 构造候选分配字典 |
| 结果下发 | `select_destinations` (`nova/scheduler/manager.py:148-149`) | 候选数组就绪 | 调用 `self.driver.select_destinations` | 返回 `Destination` 列表 |

## 3. 过滤与权重管线阶段表

`nova/scheduler/filter_scheduler.py:46` 的 `select_destinations()` 先上报 `scheduler.select_destinations.start` 通知，再调 `_schedule()`（`:111`）；候选不足时把 `host.updated = None` 以便下次刷新并抛 `NoValidHost`。`_schedule()` 通过 `_get_all_host_states()` 拿主机状态迭代器，按过滤器与权重器排序后逐个尝试 `_claim_resources()`，全部失败则回滚已占用分配。

| 管线阶段 | 源码位置 | 数量与模块 | 判定规则 |
|---|---|---|---|
| 主机状态维护 | `nova/scheduler/host_manager.py`（全文 823 行） | `HostManager` 单例 | 聚合宿主机资源、实例数与元数据 |
| 过滤器 | `nova/scheduler/filters/` | 27 个模块文件（其中 `utils.py` 为共享辅助，`__init__.py` 为包标识） | 逐个谓词判定 `host_passes`，任一失败即淘汰主机 |
| 权重器 | `nova/scheduler/weights/` | 6 个：`affinity`、`disk`、`io_ops`、`metrics`、`pci`、`ram` | `weigh_hosts` 打分后按权重降序排序 |
| 资源预留 | `nova/scheduler/filter_scheduler.py`（`_claim_resources` 调用点 `:210-213`） | 逐个候选主机 | 向 placement 写入 `Allocation`，失败则换下一候选 |
| 结果封装 | `nova/objects/request_spec.py:614` | `Destination` | 输出 `(host, nodename, limits)` 三元组 |

## 4. 调度请求与结果契约表

| 契约对象 | 源码锚点 | 关键字段 | 角色 |
|---|---|---|---|
| `RequestSpec` | `nova/objects/request_spec.py:34` | `flavor`、`image`、`networks`、`requested_destination`、`scheduler_hints` | scheduler 与 conductor 之间的唯一输入契约 |
| `Destination` | `nova/objects/request_spec.py:614` | `host`、`nodename`、`limits` | 调度结果三元组，字段变更会传导到 claim 与 conductor |
| `AllocationRequest` | `nova/objects/resource_provider.py:2327` | `resource_requests` | placement 返回的一组候选分配请求 |
| `AllocationRequestResource` | `nova/objects/resource_provider.py:2315` | `resource_provider`、`resource_class`、`amount` | 单个资源提供者上的资源占用量 |

`RequestSpec` 与旧字典 `FilterProperties` 不可混用，混用会触发 `obj_from_primitive` 解析错误；二者辨析见[术语表](../overview/glossary.md)。

## 5. 幂等、并发互斥与异常补偿回滚表

| 边界场景 | 源码检测条件（`路径:行号`） | 保护与回滚动作 |
|---|---|---|
| placement 连线失败 | `res is None`（`nova/scheduler/manager.py:125`） | 安全降级为空候选，最终抛 `NoValidHost(reason="")`（`:137`） |
| 候选主机被抢占 | `_claim_resources` 失败（`nova/scheduler/filter_scheduler.py:210-213`） | 换下一候选；全部失败则 `_cleanup_allocations` 回滚 |
| 主机状态陈旧 | 候选不足时 `host.updated = None` | 下次 `_get_all_host_states` 强制刷新 |
| 同批多实例调度 | `select_destinations` 接收 `instance_uuids` 列表 | 批量分配后统一返回，避免逐个调度产生碎片 |

## 6. 调度决策的工程含义

`USES_ALLOCATION_CANDIDATES` 是新旧调度路径的分水岭。为真时驱动完全依赖 placement 返回的候选分配，`alloc_reqs_by_rp_uuid` 按资源提供者 UUID 分组（`nova/scheduler/manager.py:142-146`）；为假时驱动需自行从主机管理器维护的本地视图筛选。混用两条路径会导致资源账本与实际分配脱节，因此新增调度驱动时必须明确声明该标志。

placement 连线失败被刻意设计成安全降级而非硬失败：`get_allocation_candidates` 返回空值时，调度器把候选摘要置空并按无候选处理，最终抛出原因为空字符串的 `NoValidHost`（`nova/scheduler/manager.py:125-137`）。空原因是上游区分「真正无资源」与「placement 临时不可用」的信号，改动它会影响错误码映射与重试策略。

过滤器与权重器是两类正交扩展点。过滤器做硬性淘汰，任一主机判定返回假即出局，当前目录下共 27 个模块文件，其中辅助工具模块为共享代码；权重器做软性排序，六个模块分别覆盖亲和性、磁盘、输入输出操作、指标、外设互联与内存维度。新增扩展点必须在入口点配置中登记，且不得硬编码新的状态字面量，应复用 `nova/objects/fields.py:19-45` 的字段类型。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增调度过滤器：在 `nova/scheduler/filters/` 增加模块 → 确认其依赖的 `RequestSpec` 字段已在 `nova/objects/request_spec.py` 定义 → 同步本页第 3 节 → 运行 `python -m pytest nova/tests/unit/scheduler/test_filter_scheduler.py -q`。
2. 新增调度权重器：在 `nova/scheduler/weights/` 增加模块并核对权重配置键 → 同步本页第 3 节 → 运行 `python -m pytest nova/tests/unit/scheduler/test_weights.py -q`。
3. 变更调度驱动：在 `setup.cfg:84` 的 `nova.scheduler.driver` 组登记入口点，且新驱动必须正确实现 `USES_ALLOCATION_CANDIDATES` 分支，否则 placement 候选被忽略。
4. 改动 `Destination` 字段：需同步 `nova/objects/request_spec.py:614`、claim 调用点与[核心引擎](../architecture/core-engine.md)的调度结果三元组说明。
5. 隐式陷阱：placement 候选查询串必须先排序再拼接，否则不同字典顺序产生不同缓存指纹；`NoValidHost(reason="")` 的空 reason 是有意为之，改动会影响[错误码契约](../contracts/error-codes.md)。
