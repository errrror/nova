---
kind: downstream-contract
scope: rabbitmq-oslo-messaging
status: draft
origin: generated
source_paths: [nova/rpc.py, nova/compute/rpcapi.py, nova/compute/manager.py, nova/scheduler/manager.py, nova/context.py]
symbols: [init, create_transport, get_client, get_server, get_notifier, RequestContextSerializer, RequestContext, ComputeAPI, select_destinations]
upstream: [integrations/index.md, integrations/topology-and-mapping.md, architecture/async-job-worker.md]
downstream: []
---

# 下游出向接口契约：`RabbitMQ`（oslo.messaging RPC 与通知）

Nova 各服务进程通过 `oslo.messaging` 以 AMQP（RabbitMQ）完成跨进程方法调用与事件通知，本仓的业务封装集中在 `nova/rpc.py`，计算域的 RPC 客户端在 `nova/compute/rpcapi.py`。通信分两类：`cast`（异步、无返回）与 `call`（同步、有返回）；成功判定由 `RequestContextSerializer` 序列化上下文后交由 transport 投递，通知类走 `LegacyValidatingNotifier` 的事件白名单校验。序列化边界见[异步任务与 Worker](../../architecture/async-job-worker.md)，上下文符号见[术语表](../../overview/glossary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值或规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `nova/rpc.py`（上下文序列化、transport 装配、通知校验） | `nova/rpc.py:60` |
| 底层传输基类 | `oslo.messaging` 的 `messaging.Transport` / `Notifier` | `nova/rpc.py:231` (`create_transport`) |
| 端点配置键 | `transport_url = get_transport_url()` | `nova/rpc.py:63` |
| 公共请求信封格式 | `Target(topic, version)` + 序列化后的 `context` 字典 + 方法 `kwargs` | `nova/rpc.py:175` (`get_client`) |
| 上下文序列化器 | `RequestContextSerializer(JsonPayloadSerializer())` | `nova/rpc.py:66`；`:122` |
| 计算域 RPC topic | `RPC_TOPIC = "compute"` | `nova/compute/rpcapi.py:34` |
| 默认目标版本 | `messaging.Target(topic=RPC_TOPIC, version='4.0')` | `nova/compute/rpcapi.py:345` |
| 公共成功判定条件 | `call` 返回解包后的对象；`cast` 以消息入队成功为准 | `nova/compute/rpcapi.py:343` |

---

## 2. 本仓上游调用方反查表

> 修改任一 serializer 方法或 RPC 方法签名前，必须逐一核对以下调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流或接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `get_client` → `ComputeAPI.cast` | `nova/compute/api.py` `create` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/compute/rpcapi.py:343` |
| `get_server` | `nova/service.py` 各 Manager 的服务启动 | [API 服务](../../architecture/api-service.md) | `nova/rpc.py:189` |
| `get_notifier` | `nova/compute/manager.py` 状态变更通知 | [可观测性运维](../../operations/runbook-and-observability.md) | `nova/rpc.py:205` |
| `select_destinations` | `nova/conductor/tasks/scheduler.py` | [调度业务流](../../business/scheduling.md) | `nova/scheduler/manager.py:105` |
| `serialize_context` / `deserialize_context` | 全部 RPC 客户端与服务端 | [核心引擎架构](../../architecture/core-engine.md) | `nova/rpc.py:137-141` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 目标 Topic / 语义 | 读写类型 | 幂等与重试 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `init(conf)` | 建立全局 transport 与 notifier | 初始化 | 进程启动一次 | `nova/rpc.py:60` |
| 2 | `get_client(target, version_cap=None, serializer=None)` | 同步 `call` / 异步 `cast` | 读写双向 | 依赖 transport 重试 | `nova/rpc.py:175` |
| 3 | `get_server(target, endpoints, serializer=None)` | 服务端订阅 topic | 读写双向 | 长驻监听 | `nova/rpc.py:189` |
| 4 | `get_notifier(service, host=None, publisher_id=None)` | 传统通知 | 写 | 受白名单约束 | `nova/rpc.py:205` |
| 5 | `get_versioned_notifier(publisher_id)` | 版本化通知 | 写 | 无传统白名单 | `nova/rpc.py:213` |
| 6 | `serialize_context(context)` | 出向上下文字典 | 读 | 幂等 | `nova/rpc.py:137` |
| 7 | `deserialize_context(context)` | 入向上下文还原 | 读 | 幂等 | `nova/rpc.py:140` |

---

## 4. 逐方法请求字典与响应解包契约

### 4.1 `RequestContextSerializer` → 上下文字典（`nova/rpc.py:122-141`）

#### A. 发往下游的组装字典表（Outbound Context Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值或固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `context` | `dict` | 必填 | — | `serialize_context(self, context)` 调 `context.to_dict()` | `nova/rpc.py:137-138` |
| `context.to_dict()` 内部键 | `dict` | 必填 | — | `RequestContext.to_dict` 产出 `user_id` / `project_id` / `roles` / `is_admin` 等 | `nova/context.py:188` |
| `context.user_identity` | `dict` | 版本化通知时附加 | — | `ProfilerRequestContextSerializer.serialize_context` 在父类结果上叠加 | `nova/rpc.py:144-147` |
| `Target.topic` | `str` | 必填 | `"compute"` | 客户端 `messaging.Target(topic=RPC_TOPIC, version='4.0')` | `nova/compute/rpcapi.py:345` |
| `Target.version` | `str` | 必填 | `'4.0'` | 由 `_determine_version_cap` 动态下调 | `nova/compute/rpcapi.py:348`；`:356` |
| `version_cap` | `str` | 可选 | `None` | `get_client(target, version_cap=None, ...)` 入参 | `nova/rpc.py:175` |
| `serializer` | `Serializer` | 可选 | `RequestContextSerializer` | 若开启 profiler 则换 `ProfilerRequestContextSerializer` | `nova/rpc.py:179-181` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径（类型） | 本仓提取与兜底规则 | 回填目标字段路径（类型） | 解包行号 |
|---|---|---|---|
| RPC 消息中的 `context` (`dict`) | `deserialize_context(self, context)` 调 `RequestContext.from_dict(context)` | `RequestContext` OVO 实例 | `nova/rpc.py:140-141`；`nova/context.py:219` |
| `call` 返回值 (`dict` / OVO primitive) | `NovaObjectSerializer` 还原为版本化对象 | `Instance` / `RequestSpec` 等业务对象 | `nova/objects/base.py:184` |
| `cast` 返回 | 无返回值，成功即入队 | 无 | `nova/compute/rpcapi.py:343` |

#### C. 通知事件字典与白名单

| 契约项 | 值或规则 | 源码锚点 |
|---|---|---|
| 传统通知事件白名单 | `allowed_legacy_notification_event_types`（`compute.*`、`scheduler.*` 等字面量列表） | `nova/rpc.py:250-366` |
| 白名单外的事件 | 抛 `AssertionError` 或仅告警，取决于 `LegacyValidatingNotifier` 的严格模式 | `nova/rpc.py:387-392` |
| 版本化通知入口 | `get_versioned_notifier(publisher_id)` | `nova/rpc.py:213` |

---

### 4.2 传输初始化与通知通道的补充契约

`init(conf)`（`nova/rpc.py:60`）一次性建立四条全局状态：`TRANSPORT` 承担 RPC 调用，`NOTIFICATION_TRANSPORT` 承担通知，`LEGACY_NOTIFIER` 与 `NOTIFIER` 分别服务传统与版本化通知，四者缺一不可；`cleanup()`（`:89`）在进程退出时统一置空，测试夹具反复初始化时必须先清理，否则会复用上一个用例的 transport。`create_transport`（`:231`）允许 `executor='eventlet'`（`:200`），因此服务端并发模型与 RPC 超时强相关。通知与传统 RPC 走不同 exchange，事件白名单只约束传统通知：`LegacyValidatingNotifier`（`:238`）在严格模式下对白名单外事件直接抛 `AssertionError`，宽松模式仅告警，部署前应确认运行模式以免告警淹没真实异常。`set_defaults`（`:100`）设定 control_exchange，`add_extra_exmods`/`clear_extra_exmods`（`:104`/`:108`）维护跨进程异常模块白名单——新增自定义异常若不在此列，反序列化时会被当作不可识别异常。`ClientRouter`（`:397`）提供另一种路由式客户端，与 `get_client` 并存，改动 topic 时需同时核对两条路径。验证命令为 `python -m pytest nova/tests/unit/test_rpc.py -q`。

## 5. 符号级调用树

```text
nova/service.py 启动 -> nova/rpc.py:60 init(conf)
  ├─ TRANSPORT = create_transport(get_transport_url())       (:63)
  └─ serializer = RequestContextSerializer(JsonPayloadSerializer()) (:66)
API 发起计算调用 -> nova/compute/rpcapi.py:343 __init__()
  ├─ target = messaging.Target(topic="compute", version="4.0") (:345)
  ├─ version_cap = _determine_version_cap(target)             (:348, :356)
  └─ [outbound] get_client(target, ...).cast(context, "build_instances", ...) -> RabbitMQ
服务端接收 -> nova/rpc.py:189 get_server(target, endpoints)
  └─ [inbound] RequestContextSerializer.deserialize_context() -> RequestContext.from_dict() (:140)
通知路径 -> nova/rpc.py:205 get_notifier(service, ...)
  └─ LegacyValidatingNotifier._notify(priority, ctxt, event_type, payload) (:386)
       └─ [guard] event_type 不在 allowed_legacy_notification_event_types -> AssertionError (:387)
```

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增 RPC 方法：在 `nova/compute/rpcapi.py` 增加客户端方法 → 在 `nova/compute/manager.py` 增加同名 `def` → 升级 `Target.version` 或 `_determine_version_cap` 上限 → 更新[契约 API 参考](../../contracts/api-reference.md)与[核心引擎架构](../../architecture/core-engine.md)。
2. 修改 `RequestContext.to_dict` 字段：同步 `from_dict`（`nova/context.py:219`）、`nova/rpc.py:137-141` 序列化边界，以及[调度业务流](../../business/scheduling.md)中跨进程上下文消费点。
3. 新增传统通知事件：必须把事件字面量加入 `nova/rpc.py:250-366` 白名单，否则 `_notify` 拒绝投递；同步[可观测性运维](../../operations/runbook-and-observability.md)事件清单。
4. 隐式陷阱：`cast` 与 `call` 语义不同，写操作误用 `call` 会阻塞 API；`version_cap` 下调必须兼容旧版 manager 否则触发 `Target` 版本不匹配；profiler 开启后序列化器被替换，上下文字典会多出 `user_identity` 键，单测桩必须覆盖。
5. 验证命令与观测要点：执行 `python -m pytest nova/tests/unit/test_rpc.py -q` 覆盖 transport 初始化、上下文序列化与通知白名单三条路径；排查消息丢失时先看 `get_client` 构造的 `Target` 主题与版本是否匹配服务端 `get_server` 的订阅目标；通知类问题需区分走 `get_notifier` 的传统通道还是 `get_versioned_notifier` 的版本化通道，二者事件名规则不同。`cleanup` 未调用导致的全局 transport 残留是单测串扰的常见根因，测试夹具必须在每个用例后重置四个全局变量。跨域异常若未加入 `add_extra_exmods` 白名单，会在消费端被降级为不可识别异常，表现为调用方收到通用错误而非原始业务异常。
