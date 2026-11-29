---
kind: component
scope: nova-async-job-worker
status: draft
origin: generated
source_paths: [nova/service.py, nova/rpc.py, nova/conductor/api.py, nova/conductor/rpcapi.py, nova/conductor/manager.py, nova/cells/manager.py, nova/scheduler/manager.py, nova/compute/manager.py, nova/compute/rpcapi.py, nova/compute/task_states.py]
symbols: [Service, start, add_dynamic_timer, periodic_tasks, init, get_client, get_server, get_notifier, LegacyValidatingNotifier, ClientRouter, ComputeTaskAPI, build_instances, schedule_and_build_instances, CellsManager]
upstream: [architecture/api-service.md, architecture/core-engine.md]
downstream: [business/instance-lifecycle.md, integrations/downstream/rabbitmq.md, integrations/downstream/cells.md, contracts/configuration.md]
---

# Nova 异步作业与周期任务框架：Service、Conductor 与消息底座

Nova 没有独立的 Worker 进程类型，而是把后台执行能力拆成三层：常驻 `Service` 通过 `oslo_service` 的定时器驱动 Manager 周期任务；跨进程动作通过 `oslo.messaging` 的 `cast`（异步）与 `call`（同步）投递到目标 topic；cell v1 再叠加一层按 cell 转发的 fan-out。本页聚焦这三层触发、并发与可靠性机制，实机执行的状态机见 [`architecture/core-engine.md`](core-engine.md)，实例任务态的逐阶段语义见 [`business/instance-lifecycle.md`](../business/instance-lifecycle.md)。

## 1. 后台任务类型全集（Job Registry）

| 任务标识 / 类别 | 触发源 | 间隔 / 阈值 | 执行主函数（`路径:行号`） | 状态与产物落点 |
|---|---|---|---|---|
| 服务心跳与通用周期任务 | `Service.start()` 注册的动态定时器 | `periodic_interval_max` / `periodic_fuzzy_delay` 配置 | `nova/service.py:273` `periodic_tasks()` → Manager.periodic_tasks | `services` 表心跳与 Manager 内部状态 |
| 计算节点资源同步 | nova-compute 进程周期轮询 | `CONF.update_resources_interval` | `nova/compute/manager.py:6591` `update_available_resource()` | `compute_nodes` 表与 ResourceTracker 本地视图 |
| 配额预留过期 | nova-scheduler 周期任务 | 默认 `periodic_task` 间隔 | `nova/scheduler/manager.py:84` `_expire_reservations()` | 调用 `QUOTAS.expire(context)` 释放过期预留 |
| cell v1 主机发现 | nova-scheduler 周期任务 | `CONF.scheduler.discover_hosts_in_cells_interval`，`run_immediately=True` | `nova/scheduler/manager.py:90` `_discover_hosts_in_cells()` | `host_mappings` 表新增条目 |
| 调度驱动周期任务 | nova-scheduler 周期任务 | `CONF.scheduler.periodic_task_interval` | `nova/scheduler/manager.py:101` `_run_periodic_tasks()` | 交由 `self.driver.run_periodic_tasks(context)` |
| 实例构建/迁移编排 | API 层 cast 投递 | 同步 `call` 用于版本探测等短操作 | `nova/conductor/manager.py:928` `schedule_and_build_instances()` | 实例 `task_state` + `migrations` 表 |
| 跨 cell 构建转发 | cells v1 RPC fan-out | 由 cell 路由决定 | `nova/cells/manager.py:184` `build_instances()` | `msg_runner.build_instances` 投递到目标 cell |
| 通知事件上报 | 各服务运行期 `info`/`error` 上报 | `notification_format` 配置控制 | `nova/rpc.py:205` `get_notifier()` | RabbitMQ 通知 topic |

## 2. 周期定时器与服务守护装配

`nova/service.py:98` 的 `Service` 同时承担 RPC 服务端与周期任务宿主。其 `start()`（`:138`）先执行 `basic_config_check()` 与 `manager.init_host()`，再查询或创建 `services` 表中的服务登记项（`:145-159`），随后以 `messaging.Target(topic=self.topic, server=self.host)` 构造目标（`:168`）。端点列表为 `[self.manager, baserpc.BaseRPCAPI(...)]` 再加 `self.manager.additional_endpoints`（`:170-174`），序列化器使用 `objects_base.NovaObjectSerializer()`（`:176`），最终通过 `rpc.get_server(target, endpoints, serializer)` 建立 RPC 服务端并 `start()`（`:178-179`）。这意味着 Manager 上任何公开的 `def` 都可能成为可远程调用的方法，新增方法等同于扩大 RPC 面。

周期任务在 `nova/service.py:188-197` 注册：`periodic_enable` 为真时调用 `self.tg.add_dynamic_timer(self.periodic_tasks, initial_delay=..., periodic_interval_max=...)`，`initial_delay` 在 `periodic_fuzzy_delay` 开启时由 `random.randint(0, delay)` 生成，用于错开多节点同时轮询。回调 `nova/service.py:273` 的 `periodic_tasks(raise_on_error=False)` 只取管理员上下文并委托 `self.manager.periodic_tasks(ctxt, ...)`。Scheduler 侧周期方法均以 `@periodic_task.periodic_task` 装饰（`nova/scheduler/manager.py:83,87,99`），compute 侧 `update_available_resource()` 同样以 `@periodic_task.periodic_task(spacing=CONF.update_resources_interval)` 装饰（`nova/compute/manager.py:6590`）；配置键全集见 [`contracts/configuration.md`](../contracts/configuration.md)。

## 3. 执行流与并发控制调用树

从 API 受理到实例落地，异步链路经过 conductor 与 scheduler 两次转发。符号级调用树如下：

```text
nova/compute/api.py:1584 create(context, instance_type, image_href) -> (instances, reservation_id)
  └─ nova/conductor/api.py:81 ComputeTaskAPI -> nova/conductor/rpcapi.py:358 schedule_and_build_instances(context, build_requests, ...) -> cast 投递
       └─ nova/conductor/manager.py:928 schedule_and_build_instances(context, build_requests, request_specs, ...) -> hosts
            └─ nova/scheduler/manager.py:104 select_destinations(ctxt, request_spec) -> dest_dicts
                 └─ nova/compute/rpcapi.py:1108 build_and_run_instance(ctxt, instance, host, ...) -> cast 到 compute topic
```

`nova/conductor/api.py:29` 的 `API` 是对象级 RPC 门面，`wait_until_ready()`（`:40`）在服务启动时用 `base_rpcapi.ping` 反复探测 conductor，前 10 次用 10 秒短超时（`early_timeout=10, early_attempts=10`），之后回落到配置超时，避免 compute 比 conductor 先启动时直接失败。`nova/conductor/api.py:81` 的 `ComputeTaskAPI` 则承载编排任务：`resize_instance()`（`:87`）把请求转成 `migrate_server(..., live=False)`，`live_migrate_instance()`（`:99`）在 `async=True` 时直接调 conductor 的 `live_migrate_instance`。

Manager 端对应 `nova/conductor/manager.py:257` `migrate_server()`、`:379` `live_migrate_instance()`、`:517` `build_instances()`（cells v1 与 compute 重调度专用，方法注释明确其不做 cell 定向）、`:928` `schedule_and_build_instances()`（现代 build request 流程）。`nova/conductor/rpcapi.py:242` `object_action()`、`:300` `migrate_server()`、`:328` `build_instances()`、`:358` `schedule_and_build_instances()` 构成客户端方法族，版本号从 1.50 起加入 `object_action`。

cell v1 的 fan-out 由 `nova/cells/manager.py:184` `build_instances(ctxt, build_inst_kwargs)` 完成：它先把 `filter_properties` 中的旧 flavor 字典还原为 `objects.Flavor`、把实例字典还原为 `InstanceList`，再取 `our_cell` 并调用 `self.msg_runner.build_instances(ctxt, our_cell, build_inst_kwargs)`，即优先在本 cell 构建。`nova/cells/manager.py:221` `instance_update_at_top()` 把实例状态回写到上层 cell，`:314` `proxy_rpc_to_manager()` 则按 `compute_topic` 前缀切出 cell 名与主机名，把原始 RPC 消息按 `call` 标志原样代理。RabbitMQ 拓扑与隔离边界见 [`integrations/downstream/rabbitmq.md`](../integrations/downstream/rabbitmq.md) 与 [`integrations/downstream/cells.md`](../integrations/downstream/cells.md)。

## 4. RPC 底座：客户端、服务端与通知守门

`nova/rpc.py:60` 的 `init(conf)` 建立两套 transport：`TRANSPORT` 服务控制消息，`NOTIFICATION_TRANSPORT` 服务通知消息；序列化器为 `RequestContextSerializer(JsonPayloadSerializer())`（`:66`）。`notification_format` 决定 `LEGACY_NOTIFIER` 与 `NOTIFIER` 谁被置为 noop：值为 `unversioned` 时只启用旧通知（`:67-71`），`both` 时两者并行并给版本化通知配置 topics（`:72-78`），否则只启用版本化通知（`:79-86`）。

| 底座符号 | 源码锚点 | 职责 | 关键约束 |
|---|---|---|---|
| `RequestContextSerializer` | `nova/rpc.py:122` | `serialize_context` 调 `context.to_dict()`（`:137-138`），`deserialize_context` 用 `RequestContext.from_dict` 还原（`:140-141`） | 收端拿到的上下文携带身份、项目与 cell 路由信息 |
| `get_client` | `nova/rpc.py:175` | 构造 `messaging.RPCClient` 并注入 `version_cap` | profiler 开启时换成 `ProfilerRequestContextSerializer`（`:178-181`） |
| `get_server` | `nova/rpc.py:189` | 返回 `executor='eventlet'` 的 RPC server | 使用 `DefaultRPCAccessPolicy`（`:196-202`） |
| `get_notifier` | `nova/rpc.py:205` | 生成 `LegacyValidatingNotifier` 包装的旧通知器 | `publisher_id` 默认 `service.host`（`:207-210`） |
| `allowed_legacy_notification_event_types` | `nova/rpc.py:250-366` | 旧通知白名单，含 `compute.instance.create.start/end` 等 | 新增条目被明确禁止；不在白名单时默认只告警，`fatal=False`（`:243`） |
| `ClientRouter` | `nova/rpc.py:397` | 按 `context.mq_connection` 选择目标 MQ 的 RPC client（`:413-420`） | cells v1 通过上下文携带的 transport 实现跨 cell 定向 |

`LegacyValidatingNotifier._notify()`（`nova/rpc.py:386-394`）对白名单外的 `event_type` 记录警告后仍会发送，除非 `fatal=True`。`FilterScheduler` 在 `nova/scheduler/filter_scheduler.py:77-79` 与 `:106-108` 分别上报 `scheduler.select_destinations.start` / `.end`，这两个事件都在白名单内（`nova/rpc.py:360-361`）。注意通知层与 RPC 调用层共用 `RequestContextSerializer`，因此任何上下文字段变更都会同时影响 cast/call 与通知消费者。

## 5. 任务状态、重试与可靠性边界

实例任务态在 `nova/compute/task_states.py:29-32` 定义为 `SCHEDULING`、`BLOCK_DEVICE_MAPPING`、`NETWORKING`、`SPAWNING`，分别对应调度、块设备映射、网络准备与镜像落地阶段；任务态与稳定态的区分见 [`overview/glossary.md`](../overview/glossary.md)。

```mermaid
stateDiagram-v2
    [*] --> SCHEDULING
    SCHEDULING --> NETWORKING: 调度成功
    NETWORKING --> SPAWNING: 网络就绪
    SPAWNING --> ACTIVE: 落地成功
    SCHEDULING --> failed: NoValidHost
    NETWORKING --> failed: 网络异常
    SPAWNING --> failed: 驱动异常
    failed --> [*]
    ACTIVE --> [*]
```

可靠性边界由三点保证：其一，`cast` 是无回执投递，调用方只能靠实例 `task_state` 与 DB 记录推断进度，因此 conductor 在失败路径上负责把状态回写为错误态；其二，`retry_filter`（`nova/scheduler/filters/retry_filter.py`）结合 `scheduler_utils.populate_retry`（`nova/conductor/manager.py:546`）提供有限重调度，避免无限重试；其三，cell v1 的 `proxy_rpc_to_manager()` 用 `@oslo_messaging.expected_exceptions(exception.CellRoutingInconsistency)` 标注（`nova/cells/manager.py:313`），把路由不一致显式暴露给调用方。进程重启后，内存中的定时任务状态不保留，但 `services` 表心跳、实例任务态与 `migrations` 表记录会继续存在，恢复语义依赖 Manager 的 `init_host()` 与周期任务重新收敛。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增周期任务：用 `@periodic_task.periodic_task` 装饰 Manager 方法 → 若为新增间隔配置键，同步登记到 [`contracts/configuration.md`](../contracts/configuration.md) → 检查 `nova/service.py:194` 的动态定时器是否会因 `periodic_fuzzy_delay` 造成测试抖动。
2. 新增 RPC 方法：在 `nova/compute/rpcapi.py` 或 `nova/conductor/rpcapi.py` 增加客户端方法 → 在对应 Manager 上以同名 `def` 暴露端点 → 若跨 cell，确认 `nova/cells/manager.py:314` 的 `proxy_rpc_to_manager()` 能按 topic 前缀正确拆出 cell 名 → 升 RPC 版本并在 [`contracts/api-reference.md`](../contracts/api-reference.md) 记录。
3. 修改上下文字段：`nova/rpc.py:122` 的序列化/反序列化会同时作用于 cast、call 与通知，必须同步检查 `nova/service.py:176` 的 `NovaObjectSerializer` 与 [`architecture/data-and-adapter.md`](data-and-adapter.md) 的 OVO 版本兼容策略。
4. 调整通知事件：新事件必须走版本化通知；旧事件类型不得加入 `nova/rpc.py:250-366` 白名单，相应修改要同步 [`operations/runbook-and-observability.md`](../operations/runbook-and-observability.md) 的告警清单。
5. 验证命令：在仓库根目录执行 `python -m pytest nova/tests/unit/test_service.py -q`、`python -m pytest nova/tests/unit/conductor/test_conductor.py -q` 与 `python -m pytest nova/tests/unit/test_rpc.py -q`，分别覆盖定时器装配、conductor 编排与序列化守门。
