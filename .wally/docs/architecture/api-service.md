---
kind: component
scope: nova-api-service
status: draft
origin: generated
source_paths: [setup.cfg, nova/service.py, nova/cmd/api.py, nova/api/auth.py, nova/api/openstack/compute/routes.py, nova/api/openstack/compute/servers.py, nova/compute/api.py, nova/conductor/rpcapi.py]
symbols: [WSGIService, serve, main, pipeline_factory_v21, NovaKeystoneContext, InjectContext, APIRouterV21, NovaObjectSerializer]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [contracts/api-reference.md, contracts/api/compute.md, contracts/api/other-apis.md, business/instance-lifecycle.md, integrations/downstream/keystone.md]
---

# Nova API 服务：WSGI 接入、鉴权洋葱与路由分发

Nova 的 API 层是一组以 PasteDeploy 管道装载的 WSGI 服务，由 `nova-api` 进程按 `enabled_apis` 配置逐项拉起 `WSGIService`，再把请求经 Keystone 鉴权中间件转成 `RequestContext` 后交给 `APIRouterV21` 分发。本页只描述接入、鉴权与同步/异步分发骨架；逐端点的字段字典查 [`contracts/api-reference.md`](../contracts/api-reference.md)，计算 API 的细节查 [`contracts/api/compute.md`](../contracts/api/compute.md)，EC2、metadata、placement 等其他协议查 [`contracts/api/other-apis.md`](../contracts/api/other-apis.md)。

## 1. 进程形态与 WSGI 服务装配

服务入口由 `setup.cfg:49-74` 的 `console_scripts` 与 `wsgi_scripts` 两组声明确定。`console_scripts` 把 `nova-api` 指向 `nova.cmd.api:main`，并把 `nova-api-metadata`、`nova-api-os-compute`、`nova-cells`、`nova-compute`、`nova-conductor`、`nova-scheduler`、`nova-manage`、`nova-policy`、`nova-status` 等各类二进制一并登记；`wsgi_scripts` 则把 `nova-placement-api`、`nova-api-wsgi`、`nova-metadata-wsgi` 分别指向 OpenStack placement、compute、metadata 三套 `init_application` 工厂。二者职责不同：前者是带 `ProcessLauncher` 的常驻服务入口，后者供外部 WSGI 服务器直接加载 application。

`nova/cmd/api.py:39` 的 `main()` 先完成 `config.parse_args`、`logging.setup`、`utils.monkey_patch` 与 `objects.register_all`，随后遍历 `CONF.enabled_apis`：对每个 api 名构造一个 `service.WSGIService(api, use_ssl=should_use_ssl)`，并以 `launcher.launch_service(server, workers=server.workers or 1)` 启动；若某个值触发 `exception.PasteAppNotFound` 只告警跳过，全部失败则 `sys.exit(1)`。这一循环意味着同一进程可并行承载 v2.1 compute、EC2、metadata 等多套 WSGI 应用，而每套应用各自持有独立的监听端口与 worker 数。

`nova/service.py:292` 的 `WSGIService` 是装配核心：它用 `wsgi.Loader().load_app(name)` 从 Paste 配置装载应用（`:310`），用 `_get_manager()`（`:348`）按 `SERVICE_MANAGERS`（`nova/service.py:54-62`）查 Manager 类，例如 `nova-metadata` 对应 `nova.api.manager.MetadataManager`，而 `nova-api`/`nova-api-os-compute` 不在该表中因而返回 `None`。监听地址与端口来自 `<name>_listen` / `<name>_listen_port`，worker 数来自 `<name>_workers`，其中 `openstack_compute_api*` 统一继承 `osapi_compute` 的 worker 配置（`:311-319`）。最终 `nova/service.py:425` 的 `serve(server, workers=None)` 通过全局 `service.launch(CONF, server, workers=workers, restart_method='mutate')` 交给进程启动器，保证 `serve()` 单进程只调用一次。

## 2. 鉴权洋葱链与上下文注入

API 请求先过 Paste 管道，再进入 Nova 自有的鉴权中间件。`nova/api/auth.py:54` 的 `pipeline_factory_v21(loader, global_conf, **local_conf)` 按 `CONF.api.auth_strategy` 从 `local_conf` 取对应中间件序列并拼装管道；同文件 `:44` 的旧 `pipeline_factory` 只做废弃告警，v2 代码树已在 Newton 移除，因此新代码只能走 v2.1 管道。`nova/api/auth.py:59` 的 `InjectContext` 直接把固定上下文写入 `req.environ['nova.context']`，用于 `noauth` 等无需外部令牌的策略。

`nova/api/auth.py:72` 的 `NovaKeystoneContext` 是真正的守门人：它读取 `X-Forwarded-For`（`:79-80`），解析 `X_SERVICE_CATALOG` 请求头并做 JSON 反序列化，非法 JSON 直接抛 `HTTPInternalServerError`（`:83-89`）；再从 `req.environ` 取 `keystone.token_auth` 认证插件（`:93`），调用 `context.RequestContext.from_environ` 生成上下文（`:95-99`）。若 `ctx.user_id` 为空，立即返回 `webob.exc.HTTPUnauthorized()` 即 401（`:101-103`），否则把上下文注入 `nova.context` 并放行（`:105-106`）。这条链把身份、项目、角色、服务目录一次性固化到上下文对象，后续所有策略检查与配额校验都只读该对象，不再回查 Keystone；下游契约见 [`integrations/downstream/keystone.md`](../integrations/downstream/keystone.md)。

符号级调用树（创建虚拟机的同步入口到异步下发）：

```text
POST /v2.1/{tenant_id}/servers -> nova/api/openstack/compute/servers.py:453 create(req, body) -> 202 + server dict
  ├─ [1. pipeline] nova/api/auth.py:54 pipeline_factory_v21(loader, global_conf) -> WSGI application
  ├─ [2. auth] nova/api/auth.py:72 NovaKeystoneContext.__call__(req) -> req.environ["nova.context"] 或 401
  ├─ [3. route] nova/api/openstack/compute/routes.py:876 APIRouterV21.__init__(custom_routes) -> (path, method, controller, action)
  ├─ [4. api] nova/compute/api.py:1584 create(context, instance_type, image_href, ...) -> (instances, reservation_id)
  └─ [5. async] nova/conductor/rpcapi.py:358 schedule_and_build_instances(context, build_requests, ...) -> cast 投递并返回
```

```mermaid
graph LR
    A["客户端 HTTP 请求"] --> B["Paste 管道装载"]
    B --> C["Keystone 上下文鉴权"]
    C --> D["APIRouterV21 分发"]
    D --> E["ServersController 创建"]
    E --> F["ComputeAPI 校验与配额"]
    F --> G["Conductor 异步投递"]
```

## 3. 路由分组、同步直出与 202 异步边界

v2.1 计算 API 的路由表在 `nova/api/openstack/compute/routes.py:20-95` 一次性导入 76 个 controller 模块，覆盖实例、镜像、flavor、密钥对、安全组、聚合、宿主机、迁移、配额、服务、服务器组等资源。`nova/api/openstack/compute/routes.py:876` 的 `APIRouterV21` 在构造时遍历 `ROUTE_LIST + custom_routes`，逐条 `self.map.create_route(path, method, controller, action)`（`:891-908`）；若某项是字符串则按重定向处理（`:898-900`）。每个路由都新建一个 controller 实例，因此 controller 内部不能依赖跨请求的可变单例状态。

执行模型分为两类。查询类接口（如 `GET /servers/{id}`，见 `nova/api/openstack/compute/servers.py:440-442`）同步查库并渲染视图后直出；创建、删除、迁移等长耗时动作以 `@wsgi.response(202)` 标注，例如 `nova/api/openstack/compute/servers.py:444` 修饰的 `create()` 在 `:453` 定义，返回的是任务已受理而非已完成。该异步动作最终经 `nova/compute/api.py:1584` 的 `create()` 进入 conductor，再由 `nova/conductor/rpcapi.py:358` 的 `schedule_and_build_instances()` 以 `cast` 投递到调度器与计算节点；实例状态机的推进过程见 [`business/instance-lifecycle.md`](../business/instance-lifecycle.md)。

| 路由族 | 源码锚点 | 端点数 / 形态 | 鉴权与校验 | 执行模型 | 下游落点 |
|---|---|---|---|---|---|
| v2.1 compute | `nova/api/openstack/compute/routes.py:20-95,876` | 76 个 controller 模块，`ROUTE_LIST` 统一注册 | `NovaKeystoneContext` + policy `context.can` | 查询同步直出；写操作 202 + 异步 cast | `nova.compute.api` → conductor |
| EC2 | `setup.cfg:50-51` 的 `nova-api` 进程内启用 | 兼容 API，按 `enabled_apis` 加载 | 同套 Keystone 上下文 | 兼容层转调计算 API | 计算 API 层 |
| metadata | `setup.cfg:51,74` 的 `nova-api-metadata` / `nova-metadata-wsgi` | 单应用，`SERVICE_MANAGERS` 中 `nova-metadata` | `InjectContext` 或 Keystone | 同步读取实例元数据 | `nova.api.manager.MetadataManager` |
| placement | `setup.cfg:72` 的 `nova-placement-api` | 独立 WSGI 应用 | 由 placement 侧策略控制 | 同步查询/上报资源 | [`integrations/downstream/placement.md`](../integrations/downstream/placement.md) |

## 4. 核心源码文件与符号表

| 源码文件 | 核心符号（`路径:行号`） | 职责边界 |
|---|---|---|
| `setup.cfg` | `console_scripts` (`:49-70`)、`wsgi_scripts` (`:71-74`) | 声明全部可执行入口与 WSGI 工厂，不承载逻辑 |
| `nova/cmd/api.py` | `main()` (`:39`) | 解析参数、遍历 `enabled_apis`、按 workers 启动 WSGI 服务 |
| `nova/service.py` | `SERVICE_MANAGERS` (`:54-62`)、`WSGIService` (`:292`)、`_get_manager()` (`:348`)、`serve()` (`:425`) | 服务进程装配、Paste 应用装载、Manager 查表与启动器封装 |
| `nova/api/auth.py` | `pipeline_factory_v21()` (`:54`)、`InjectContext` (`:59`)、`NovaKeystoneContext` (`:72`) | 管道拼装、上下文注入、401 守门 |
| `nova/api/openstack/compute/routes.py` | 76 个 controller 导入 (`:20-95`)、`APIRouterV21` (`:876`) | 路由注册与重定向，无业务逻辑 |
| `nova/api/openstack/compute/servers.py` | `create()` (`:453`，`@wsgi.response(202)` 在 `:444`) | 实例创建的请求校验、策略检查与 202 响应 |
| `nova/objects/base.py` | `NovaObjectSerializer` (`:184`) | RPC 边界上的 OVO 序列化与反序列化 |

`NovaObjectSerializer` 虽不直接参与 HTTP 渲染，却是 API 层下发的隐式契约：调用 `nova.compute.api` 时传入的实例、flavor 等对象必须能被该序列化器转换，否则 cast 消息无法编码，细节见 [`architecture/data-and-adapter.md`](data-and-adapter.md)。

## 5. 上下游调用关系与契约落点

- **上游调用方**：OpenStack 客户端与 Horizon 等外部 HTTP 调用方；`setup.cfg:72-74` 暴露的 WSGI 工厂允许以外部 WSGI 服务器替代内置启动器。
- **下游被调模块**：仓内的 `nova.compute.api`（`nova/compute/api.py:1584`）与 conductor RPC（`nova/conductor/rpcapi.py:358`）；引擎侧执行由 [`architecture/core-engine.md`](core-engine.md) 展开，异步投递由 [`architecture/async-job-worker.md`](async-job-worker.md) 展开。
- **外部系统**：Keystone 负责令牌与服务目录，RabbitMQ 承载后续 RPC，两者契约见 [`integrations/index.md`](../integrations/index.md)。

错误码与 HTTP 状态的对应关系（400、401、403、409、202 等）统一收录于 [`contracts/error-codes.md`](../contracts/error-codes.md)，本页不重复枚举。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增 HTTP 接口：先在 `nova/api/openstack/compute/routes.py:20-95` 导入 controller 并在 `ROUTE_LIST` 注册 → 在 controller 上标注 `@wsgi.response(202)`（若为异步动作，见 `nova/api/openstack/compute/servers.py:444`）→ 同步补齐 [`contracts/api-reference.md`](../contracts/api-reference.md) 与 [`contracts/api/compute.md`](../contracts/api/compute.md) 字段表。
2. 修改鉴权行为：改动 `nova/api/auth.py:54` 的管道策略或 `:72` 的上下文生成逻辑时，必须复查 `X_SERVICE_CATALOG` 解析（`:83-89`）与 401 返回（`:101-103`），并同步更新 [`integrations/downstream/keystone.md`](../integrations/downstream/keystone.md)。
3. 调整服务装载：`setup.cfg:49-74` 增删二进制或 WSGI 工厂后，核对 `nova/cmd/api.py:54` 的 `enabled_apis` 循环与 `nova/service.py:54-62` 的 `SERVICE_MANAGERS`，避免新增 api 名因 Manager 查表为空而失去心跳登记。
4. 请求体新增 OVO 字段：若字段跨 RPC 传递，需升 `nova/objects/base.py:184` 对应对象的 `VERSION` 并提供 `obj_from_primitive` 兼容，否则 API 层 cast 时会在序列化边界失败。
5. 验证命令：在仓库根目录执行 `python -m pytest nova/tests/unit/api/openstack/compute/test_serversV21.py -q` 与 `python -m pytest nova/tests/unit/test_service.py -q`，覆盖 controller 与 WSGIService 装配两条链路。
