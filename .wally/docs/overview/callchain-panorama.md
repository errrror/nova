---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [nova/api/openstack/compute/servers.py, nova/compute/api.py, nova/conductor/api.py, nova/conductor/manager.py, nova/scheduler/manager.py, nova/scheduler/filter_scheduler.py, nova/compute/manager.py, nova/compute/rpcapi.py, nova/virt/libvirt/driver.py, nova/rpc.py, nova/service.py]
symbols: [create, schedule_and_build_instances, select_destinations, build_instances, build_and_run_instance, buildAndRunInstance, NovaObjectSerializer]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [business/instance-lifecycle.md, business/scheduling.md, integrations/index.md]
---

# 主干调用链全景

以最高频的**创建实例**链路为骨架，串起 API → 编排 → 调度 → 执行 → 数据五层，并标注线程/队列/子进程/跨仓桥接点与异常短路出口。符号级条件调用树中 `[guard]` 表示前置条件，`-> fail:` 表示短路出口；所有 `路径:行号` 均可在当前工作树直接 `Read` 复核。

## 1. 创建实例主干符号调用树

```text
POST /v2.1/{project_id}/servers -> nova/api/openstack/compute/servers.py:create
  ├─ [middleware] nova/api/auth.py:72 NovaKeystoneContext.__call__() -> ctx | 401 HTTPUnauthorized
  ├─ [policy] nova/policy.py get_enforcer() -> 越权 fail: Forbidden(403)
  ├─ [quota guard] nova/quota.py:41 DbQuotaDriver.reserve() -> fail: QuotaExceededError(403)
  ├─ nova/compute/api.py:1584 create(ctxt, instance_type, image, ...)
  │    ├─ [if boot_from_image] nova/compute/api.py:2725 _create_image() -> fail: ImageNotFound(404)
  │    ├─ create_db_entry_for_new_instance() (:1539) -> OVO Instance 落库 (indirection->conductor)
  │    └─ nova/conductor/api.py:125 schedule_and_build_instances(build_requests, request_spec, ...)
  ├─ [RPC cast] nova/conductor/rpcapi.py:358 schedule_and_build_instances -> topic=conductor
  └─ -> return 202 + instance stub  (API 进程不等待落地)

conductor 进程 (nova/conductor/manager.py:928 schedule_and_build_instances)
  ├─ nova/scheduler/rpcapi.py select_destinations -> topic=scheduler (RPC call)
  │    └─ nova/scheduler/manager.py:105 select_destinations(spec_obj)
  │         ├─ [if driver.USES_ALLOCATION_CANDIDATES] nova/scheduler/client/report.py get_allocation_candidates()
  │         │    └─ -> fail: NoValidHost(reason="")  (nova/scheduler/manager.py:137)
  │         ├─ nova/scheduler/filter_scheduler.py:46 select_destinations -> :111 _schedule
  │         │    ├─ 27 过滤模块 nova/scheduler/filters/* (RetryFilter/AvailabilityZoneFilter/...)
  │         │    └─ 6 权重模块 nova/scheduler/weights/* (RAMWeight/IOOpsWeight/...)
  │         └─ -> [Destination(host, nodename, limits)]  (nova/objects/request_spec.py:614)
  └─ nova/conductor/manager.py:517 build_instances -> nova/compute/rpcapi.py:1108 build_and_run_instance
       └─ [RPC cast] topic=compute, server=host

compute 进程 (nova/compute/manager.py:1702 build_and_run_instance)
  ├─ [claim] nova/compute/claims.py -> 资源预留，失败 fail: NoValidHost
  ├─ nova/compute/manager.py:1427 _allocate_network() -> Neutron create_port (RPC/HTTP 跨仓)
  │    └─ fail: PortBindingFailed / PortLimitExceeded (nova/network/neutronv2/api.py:391-417)
  ├─ nova/virt/libvirt/driver.py spawn() -> 子进程 qemu/libvirt via rootwrap
  │    └─ fail: InstanceSpawnFailure -> task_state=ERROR
  ├─ [OVO save] NovaObject.indirection_api -> nova/conductor/rpcapi.py:242 object_action (RPC call)
  └─ [notification] nova/rpc.py:205 get_notifier -> compute.instance.create.end / versioned event
```

同步/异步边界：API 到 conductor 是 `cast`（`nova/compute/rpcapi.py` 的多数方法），conductor 到 scheduler 是 `call`（需要立刻拿到调度结果），conductor 到 compute 是 `cast`。因此「建机返回成功」只代表请求已入队，落地失败需通过 instance `task_state=ERROR` 与通知发现。

## 2. 线程 / 队列 / 子进程 / 跨仓桥接

```mermaid
sequenceDiagram
    participant U as Client
    participant A as API WSGI
    participant C as Conductor
    participant S as Scheduler
    participant P as Placement
    participant M as Compute Manager
    participant V as virt driver
    U->>A: POST /servers
    A->>C: cast schedule_and_build
    C->>S: call select_destinations
    S->>P: GET allocation_candidates
    P-->>S: providers + allocation requests
    S-->>C: Destination list
    C->>M: cast build_and_run_instance
    M->>M: claim + _allocate_network
    M->>V: spawn (subprocess/rootwrap)
    V-->>M: domain running
    M-->>U: notification create.end (async)
```

| 桥接类型 | 实现锚点 | 关键约束 |
|---|---|---|
| 事件循环 / greenthread | `nova/service.py:27` oslo_service、`nova/rpc.py:200` `executor='eventlet'` | 阻塞 IO 已 monkey_patch（`nova/cmd/compute.py:46` `utils.monkey_patch()`），禁止在 RPC 端点做长 CPU 计算 |
| 消息队列 | `nova/rpc.py:63` `create_transport(get_transport_url())`、`:175` `get_client`、`:189` `get_server` | RPC topic 与通知 transport 分离；上下文经 `RequestContextSerializer`（`nova/rpc.py:122`）透传 |
| 周期任务定时器 | `nova/service.py:194` `tg.add_dynamic_timer` → `:273` `periodic_tasks` → `nova/compute/manager.py:6591` `update_available_resource` | 周期性采集宿主资源并上报 placement，是调度候选数据的来源 |
| 子进程 / 提权 | `nova/cmd/compute.py:45` `priv_context.init(root_helper=...)`、`setup.cfg:64-65` `nova-rootwrap` | 所有宿主机特权命令走 rootwrap 白名单，禁止直接 `sudo` |
| 跨仓 HTTP | `nova/image/glance.py:151` `GlanceClientWrapper.call`、`nova/network/neutronv2/api.py:122` `get_client`、`nova/volume/cinder.py:82` `cinderclient` | 业务封装层负责重试、鉴权头、异常翻译；详见[集成总览](../integrations/index.md) |
| 跨 cell RPC | `nova/cells/manager.py:314` `proxy_rpc_to_manager`、`:221` `instance_update_at_top` | cells v1 上下层各有独立 MQ/DB，实例状态通过 top 方法回传 |

## 3. 异常短路与补偿出口

| 故障点（`路径:行号`） | 触发条件 | 短路结果 | 补偿动作 |
|---|---|---|---|
| `nova/api/auth.py:101-103` | `ctx.user_id is None` | `HTTPUnauthorized` (401) | 无副作用，请求未进入编排 |
| `nova/scheduler/manager.py:137` | placement 无 allocation candidates | `NoValidHost(reason="")` | API 返回 no valid host；配额 reservation 必须 rollback |
| `nova/network/neutronv2/api.py:391-394` | 端口绑定失败 | `PortBindingFailed` | `port_client.delete_port(port_id)` 清理已建端口 |
| `nova/network/neutronv2/api.py:413-421` | Neutron OverQuota / IP 耗尽 | `PortLimitExceeded` / `NoMoreFixedIps` | 网络资源未落地，配额释放 |
| `nova/image/glance.py:830-851` | Glance 客户端异常 | `_translate_image_exception` 转 Nova 异常 | 镜像创建流程回退 |
| `nova/compute/manager.py:1702` 内 spawn 失败 | libvirt spawn 抛异常 | `task_state=ERROR` | 通知 `compute.instance.create.error`、quota rollback、实例记录保留供排障 |

`nova/rpc.py:386-394` 的 `LegacyValidatingNotifier._notify` 对不在 `:250-366` 白名单内的旧事件仅 `LOG.warning`（`fatal=False`），不会中断业务；但新增事件必须走 versioned notifier，排障时不要把这条 warning 误判为业务失败。

## 4. 阅读顺序建议（Agent）

1. 先读[术语表](glossary.md)锁定 `Instance`/`RequestSpec`/`Destination` 概念；
2. 再按本页 §1 调用树从 API 入口向下逐层 `Read` 源码；
3. 涉及下游字典组装转到 [`integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md) 与对应 `integrations/downstream/*.md`；
4. 涉及状态机与阈值转到 [`business/instance-lifecycle.md`](../business/instance-lifecycle.md) 与 [`business/scheduling.md`](../business/scheduling.md)。

## 共变耦合与修改清单（Co-Change Playbook）

1. 调整建机链路任一步：同步本页 §1 调用树、[`business/instance-lifecycle.md`](../business/instance-lifecycle.md) 状态机与 [`architecture/core-engine.md`](../architecture/core-engine.md) 组件表。
2. 改动 RPC cast/call 语义：联动 [`integrations/downstream/rabbitmq.md`](../integrations/downstream/rabbitmq.md)、[`contracts/api/other-apis.md`](../contracts/api/other-apis.md) 的方法清单。
3. 改动调度候选获取：联动 [`business/scheduling.md`](../business/scheduling.md)、[`integrations/downstream/placement.md`](../integrations/downstream/placement.md)。
4. 每次改动后跑 `nova/tests/unit/test_service.py`、`nova/tests/unit/compute/test_compute.py`、`nova/tests/unit/scheduler/test_scheduler.py` 对应用例（命令见 [`operations/dev-and-test.md`](../operations/dev-and-test.md)）。
