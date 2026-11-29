---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [nova/service.py, nova/rpc.py, nova/cmd/api.py, nova/cmd/compute.py, nova/api/auth.py, nova/compute/api.py, nova/compute/manager.py, nova/conductor/api.py, nova/scheduler/manager.py, nova/objects/base.py, nova/db/sqlalchemy/api.py]
symbols: [Service, WSGIService, SERVICE_MANAGERS, NovaKeystoneContext, ComputeManager, ConductorAPI, SchedulerManager, NovaObjectSerializer]
upstream: [INDEX.md]
downstream: [overview/business-architecture.md, overview/callchain-panorama.md, architecture/index.md]
---

# 系统技术架构全景

Nova 是 OpenStack 的计算编排中枢：以无状态 WSGI API 为入口、oslo.messaging（RabbitMQ）为服务间总线、版本化对象为跨进程数据契约，把「建虚机/迁移/删除」等请求编排成 compute 节点上的 libvirt 等 hypervisor 操作。本页锁定**分层红线与启动装配**；逐组件细节见[组件总表](../architecture/index.md)，业务语义见[业务架构](business-architecture.md)，主干时序见[调用链全景](callchain-panorama.md)。

## 1. 五层架构与红线

```mermaid
graph TB
    A["Client / python-novaclient"] --> B["API 层<br/>WSGIService + Paste pipeline"]
    B --> C["编排层<br/>compute/api.py + conductor + cells"]
    C --> D["调度层<br/>scheduler + placement"]
    C --> E["执行层<br/>ComputeManager + virt driver"]
    E --> F["数据层<br/>OVO + SQLAlchemy + RabbitMQ"]
    D --> F
```

| 层级 | 代表模块（`路径:行号`） | 允许依赖方向 | 硬红线 |
|---|---|---|---|
| 接入层 | `nova/service.py:292` (`WSGIService`)、`nova/api/auth.py:72` (`NovaKeystoneContext`) | 只调 `nova/compute/api.py` 等编排 API | API 层禁止直连 DB；`nova/cmd/compute.py:53` `block_db_access` 强制 compute 无 DB 权限 |
| 编排层 | `nova/compute/api.py:1584` (`create`)、`nova/conductor/api.py:81` (`ComputeTaskAPI`) | 调 conductor/scheduler RPC | 编排层不直接操作 hypervisor；长流程必须经 conductor 拆分 |
| 调度层 | `nova/scheduler/manager.py:105` (`select_destinations`)、`nova/scheduler/filter_scheduler.py:46` | 读 placement、维护 host state | 调度只产出 `(host,nodename,limits)` 三元组，不执行落地 |
| 执行层 | `nova/compute/manager.py:1702` (`build_and_run_instance`)、`nova/virt/libvirt/driver.py` | 调 virt driver、写本地状态 | hypervisor 调用必须封装在 `nova/virt/driver.py` 抽象后，禁止散落 |
| 数据层 | `nova/objects/base.py:84` (`NovaObject`)、`nova/db/sqlalchemy/api.py:1778` (`instance_create`)、`nova/rpc.py:189` (`get_server`) | 被上层单向依赖 | 所有跨 RPC 实体必须继承 `NovaObject`，禁止裸 dict 穿透版本边界 |

## 2. 启动装配调用树

两类进程的装配路径不同，区分是排障第一步：

```text
nova-api (nova/cmd/api.py:39 main)
  ├─ config.parse_args(sys.argv) -> 加载 nova/conf/* 全部配置组
  ├─ objects.register_all() -> 注册 OVO 子类 (nova/objects/base.py:42 NovaObjectRegistry)
  ├─ [for api in CONF.enabled_apis] -> service.WSGIService(api)  (nova/service.py:292)
  │    ├─ wsgi.Loader().load_app(api) -> Paste pipeline (nova/api/auth.py:54 pipeline_factory_v21)
  │    ├─ NovaKeystoneContext.__call__ -> RequestContext.from_environ -> 401 if no user (nova/api/auth.py:72-105)
  │    └─ wsgi.Server(...).start()  (nova/service.py:328)
  └─ service.process_launcher().wait()

nova-compute (nova/cmd/compute.py:42 main)
  ├─ priv_context.init(root_helper=...) -> rootwrap 提权边界
  ├─ objects.register_all() + os_vif.initialize()
  ├─ cmd_common.block_db_access('nova-compute') -> 关闭直连 DB
  ├─ NovaObject.indirection_api = conductor_rpcapi.ConductorAPI()  (:54) -> OVO 写操作转发 conductor
  └─ service.Service.create(binary='nova-compute', topic='compute')  (:56)
       └─ Service.__init__ (nova/service.py:106) -> SERVICE_MANAGERS['nova-compute'] -> ComputeManager
            └─ Service.start (nova/service.py:138):
                 ├─ manager.init_host() -> init_compute_node -> placement 上报
                 ├─ objects.Service.get_by_host_and_binary -> 心跳登记 (:146)
                 ├─ rpc.get_server(target, [manager, BaseRPCAPI], NovaObjectSerializer) (:168-179)
                 ├─ servicegroup_api.join(host, topic, self) (:186)
                 └─ tg.add_dynamic_timer(periodic_tasks, ...) (:194) -> update_available_resource
```

`SERVICE_MANAGERS` 注册表（`nova/service.py:54-62`）是唯一的服务类型映射入口，新增二进制必须在此登记，否则 `Service.create` 会以 `manager=None` 启动并在首次访问时抛 `AttributeError`。

## 3. 跨切面机制（Cross-Cutting）

| 机制 | 实现锚点 | 作用范围与不变量 |
|---|---|---|
| RPC 双面通信 | `nova/rpc.py:60` `init()`、`:175` `get_client`、`:189` `get_server` | RPC 与通知使用两个独立 transport（`TRANSPORT` vs `NOTIFICATION_TRANSPORT`），不可混用；eventlet executor 是默认 |
| 上下文传播 | `nova/rpc.py:122` `RequestContextSerializer`、`:137` `serialize_context` -> `context.to_dict()` | 调用方身份/配额/请求 ID 随消息透传；反序列化走 `RequestContext.from_dict` (`:141`) |
| 版本化对象 | `nova/objects/base.py:84` `NovaObject`、`:184` `NovaObjectSerializer` | OVO 自带 `VERSION`，RPC 两端按版本兼容；compute 侧写操作经 indirection 转 conductor |
| 心跳与周期任务 | `nova/service.py:273` `periodic_tasks`、`nova/manager.py` `PeriodicTasks` | 周期任务统一由 `Service.tg.add_dynamic_timer` 驱动，Manager 上用 `@periodic_task.periodic_task` 装饰 |
| 鉴权与策略 | `nova/api/auth.py:72` `NovaKeystoneContext`、`setup.cfg:36-44` oslo.policy 入口 | Keystone token 在 WSGI 中间件解析；`nova.policy:get_enforcer` 提供全局策略执行器 |
| 通知审计 | `nova/rpc.py:205` `get_notifier`、`:238` `LegacyValidatingNotifier`、`:250-366` 事件白名单 | 旧版事件只允许白名单内字面量；新版走 versioned notifier，由 `notification_format` 决定组合 |
| 配额 | `nova/quota.py:41` `DbQuotaDriver` | 资源预留先于落地，`ReservableResource` 在流程失败时必须显式 rollback |

## 4. 进程边界与部署形态

- **API 进程**：`nova-api` 一个进程可承载多套 API（`CONF.enabled_apis`），每个 API 各自 `WSGIService` 与 worker 数；`setup.cfg:71-74` 的 `wsgi_scripts` 提供 mod_wsgi 部署入口。
- **Worker 进程**：`nova-compute` / `nova-scheduler` / `nova-conductor` / `nova-cells` 等各自以 `Service` 启动 RPC server 监听 topic，`SERVICE_MANAGERS`（`nova/service.py:54`）决定 Manager 类。
- **cells v1 分层**：`nova-cells` 在上层 API cell 与下层 compute cell 之间按 `nova/cells/manager.py:184` `build_instances` / `:314` `proxy_rpc_to_manager` 做 RPC 代理，每 cell 有独立 DB 与 MQ。cells v1 与新版 cells v2 的 placement 视图共存，详见[认知边界](../operations/boundary.md)。
- **插件化**：调度驱动、host manager、virt driver、网络 API 均通过 stevedore 入口点动态加载（`setup.cfg:76-88`），运行期才可确定具体实现。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增服务二进制：登记 `setup.cfg:49-70` `console_scripts` → `nova/service.py:54` `SERVICE_MANAGERS` → `nova/cmd/<svc>.py` 的 `main()` → 本页 §2 装配树 → [`operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md) 的运行清单。
2. 改动启动顺序（如 `init_host`/`pre_start_hook`）：必须回归 [`operations/dev-and-test.md`](../operations/dev-and-test.md) 中 `nova/tests/unit/test_service.py` 对应用例，并同步 [`overview/callchain-panorama.md`](callchain-panorama.md) 的启动边。
3. 改动 OVO 序列化/indirection：联动 [`architecture/data-and-adapter.md`](../architecture/data-and-adapter.md)、[`integrations/downstream/rabbitmq.md`](../integrations/downstream/rabbitmq.md) 与全部对象单测。
4. 改动 RPC transport/通知：同步 [`integrations/downstream/rabbitmq.md`](../integrations/downstream/rabbitmq.md) 与 [`contracts/configuration.md`](../contracts/configuration.md) 的 transport_url 条目。
