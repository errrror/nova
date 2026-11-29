---
kind: downstream-contract
scope: keystone-auth
status: draft
origin: generated
source_paths: [nova/api/auth.py, nova/conf/api.py, nova/context.py, nova/service_auth.py, nova/api/openstack/compute/wsgi.py]
symbols: [pipeline_factory_v21, InjectContext, NovaKeystoneContext, RequestContext, from_environ, get_auth_plugin]
upstream: [integrations/index.md, integrations/topology-and-mapping.md, architecture/api-service.md]
downstream: []
---

# 下游出向接口契约：`Keystone`（身份认证与服务目录）

Nova 通过 Keystone 完成两类交互：入向是 API 请求携带的 token 经 `auth_token` 中间件解析为 `RequestContext`，出向是 Nova 作为服务用户向 Keystone 获取 service token 以调用其它 OpenStack 服务。本仓业务封装位于 `nova/api/auth.py` 与 `nova/service_auth.py`，鉴权策略开关在 `nova/conf/api.py`。通信协议为 HTTP/WSGI 中间件链 + keystoneauth1 插件；成功判定条件是 `ctx.user_id` 非空，否则返回 401。术语与上下文符号见[术语表](../../overview/glossary.md)，入口装配见[API 服务架构](../../architecture/api-service.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值或规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `nova/api/auth.py`（中间件链与上下文注入） | `nova/api/auth.py:54` |
| 底层传输基类 | `oslo_config` + `keystoneauth1.loading` 插件 | `nova/service_auth.py:31` |
| 鉴权策略配置键 | `[api] auth_strategy`，默认 `keystone`，可选 `(keystone, noauth2)` | `nova/conf/api.py:25-27` |
| 公共请求信封格式 | WSGI `req.environ` 头字典 + `X_SERVICE_CATALOG` JSON 头 | `nova/api/auth.py:83-86` |
| 服务目录头 | `X_SERVICE_CATALOG`（`jsonutils.loads` 反序列化） | `nova/api/auth.py:85-86` |
| token 认证插件 | `req.environ['keystone.token_auth']` | `nova/api/auth.py:93` |
| 公共成功判定条件 | `ctx.user_id is not None`，否则 `HTTPUnauthorized` | `nova/api/auth.py:101-103` |
| 上下文落位键 | `req.environ['nova.context'] = ctx` | `nova/api/auth.py:105` |

---

## 2. 本仓上游调用方反查表

> 修改中间件或 `from_environ` 调用前，必须逐一核对以下调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流或接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `pipeline_factory_v21` | `nova/api/openstack/compute/wsgi.py` 的 paste 管道装配 | [API 服务架构](../../architecture/api-service.md) | `nova/api/auth.py:54` |
| `NovaKeystoneContext.__call__` | v2.1 API 全部入口 | [计算 API 契约](../../contracts/api/compute.md) | `nova/api/auth.py:72` |
| `InjectContext` | `noauth2` 策略下的测试管道 | [开发与测试](../../operations/dev-and-test.md) | `nova/api/auth.py:59` |
| `get_auth_plugin` | 全部外部服务客户端（Cinder/Neutron/Glance/Placement） | [完整拓扑](../index.md) | `nova/service_auth.py:25` |
| `RequestContext.from_environ` | 鉴权中间件 | 所有入向业务流 | `nova/context.py:236` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标或语义 | 读写类型 | 幂等与重试 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `pipeline_factory_v21(loader, global_conf, **local_conf)` | 按 `auth_strategy` 选管道 | 初始化 | 幂等 | `nova/api/auth.py:54` |
| 2 | `NovaKeystoneContext.__call__(req)` | token → `RequestContext` | 读 | 幂等 | `nova/api/auth.py:76` |
| 3 | `RequestContext.from_environ(environ, **kwargs)` | 环境变量字典转上下文对象 | 读 | 幂等 | `nova/context.py:236` |
| 4 | `get_auth_plugin(context)` | 取服务用户 token 插件 | 读 | 缓存 `_SERVICE_AUTH` | `nova/service_auth.py:25` |
| 5 | `RequestContext.to_dict()` | 上下文序列化（出向） | 读 | 幂等 | `nova/context.py:188` |

---

## 4. 逐方法请求字典与响应解包契约

### 4.1 `NovaKeystoneContext` → Keystone 认证（`nova/api/auth.py:72-106`）

#### A. 发往下游的组装字典表（Outbound Environ Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值或固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `req.headers['X_SERVICE_CATALOG']` | `str`（JSON） | 可选 | `None` | 若存在则 `jsonutils.loads(catalog_header)` 得到 `service_catalog` | `:83-86` |
| `req.environ['keystone.token_auth']` | `AuthPlugin` | 可选 | `None` | 由 `auth_token` 中间件设置的完整认证插件 | `:93` |
| `remote_address` | `str` | 必填 | `req.remote_addr` | `use_forwarded_for` 开启时取 `X-Forwarded-For` 头 | `:78-80` |
| `from_environ` 入参 `user_auth_plugin` | `AuthPlugin` | 可选 | `None` | 透传 `keystone.token_auth` | `:95-97` |
| `from_environ` 入参 `service_catalog` | `dict` | 可选 | `None` | 透传反序列化后的服务目录 | `:99` |
| `from_environ` 入参 `remote_address` | `str` | 必填 | `req.remote_addr` | 透传计算后的远端地址 | `:98` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径（类型） | 本仓提取与兜底规则 | 回填目标字段路径（类型） | 解包行号 |
|---|---|---|---|
| `ctx.user` (`str`) | `oslo.context` 基础字段；若 `user_id` 为空则回填 `ctx.user_id = ctx.user` | `RequestContext.user_id` | `nova/context.py:241-242` |
| `ctx.tenant` (`str`) | 若 `project_id` 为空则回填 `ctx.project_id = ctx.tenant` | `RequestContext.project_id` | `nova/context.py:243-244` |
| `ctx.user_id` (`str`) | 为 `None` 时返回 `HTTPUnauthorized()`（401） | 鉴权门禁 | `nova/api/auth.py:101-103` |
| `req.environ['nova.context']` | 赋值为构造好的 `ctx` | 全链路上下文入口 | `nova/api/auth.py:105` |
| `_SERVICE_AUTH` (`AuthPlugin`) | `send_service_user_token` 开启时缓存 `SERVICE_USER_GROUP` 加载的插件 | `ServiceTokenAuthWrapper.service_auth` | `nova/service_auth.py:28-37` |

#### C. 错误码拦截与翻译

| 条件 | 语义 | 本仓转换后的异常或行为 | 代码行号 |
|---|---|---|---|
| `X_SERVICE_CATALOG` 非法 JSON | 服务目录头格式错误 | `webob.exc.HTTPInternalServerError`（500） | `nova/api/auth.py:87-89` |
| `ctx.user_id is None` | 无有效用户身份 | `webob.exc.HTTPUnauthorized`（401） | `nova/api/auth.py:101-103` |
| `auth_strategy=noauth2` | 测试专用，不校验凭证 | 仅提供管理员凭证，禁止生产使用 | `nova/conf/api.py:31-32` |

---

### 4.2 策略校验与上下文属性的补充契约

`NovaKeystoneContext` 只负责「认证」，真正的「授权」发生在业务层：`RequestContext.can(action, target=None, fatal=True)`（`nova/context.py:264`）调用 `oslo_policy` 校验动作与目标，缺省目标为 `{'project_id': self.project_id, 'user_id': self.user_id}`（`:272`），`fatal=False` 时返回布尔值而非抛 `Forbidden`。因此把认证头正确映射进上下文只是第一步，新增 API 动作必须同时在策略文件登记规则，否则会默认拒绝。`elevated()`（`:248`）用于内部提权，深拷贝 `roles` 后追加 `'admin'`（`:253-257`），避免污染原上下文；`read_deleted` 可在此一并覆盖，直接影响 MySQL 下游软删除查询的可见范围。`use_forwarded_for` 开启时远端地址取自 `X-Forwarded-For`（`nova/api/auth.py:79-80`），部署在反向代理后必须确认该开关，否则审计日志会记录代理地址。`service_user.send_service_user_token` 决定是否为跨服务调用附加 service token（`nova/service_auth.py:28`），关闭时下游服务只能依赖用户 token 自身的角色。验证命令为 `python -m pytest nova/tests/unit/test_context.py nova/tests/unit/api/test_auth.py -q`。

## 5. 符号级调用树

```text
WSGI 请求 -> nova/api/openstack/compute/wsgi.py
  -> nova/api/auth.py:54 pipeline_factory_v21(loader, global_conf, **local_conf)
       └─ [branch] CONF.api.auth_strategy ("keystone" | "noauth2")
            └─ NovaKeystoneContext.__call__(req)              (:76)
                 ├─ service_catalog = jsonutils.loads(X_SERVICE_CATALOG) (:85-86)
                 ├─ user_auth_plugin = req.environ['keystone.token_auth'] (:93)
                 ├─ ctx = RequestContext.from_environ(req.environ, ...) (:95-99)
                 ├─ [guard] ctx.user_id is None -> HTTPUnauthorized 401 (:101-103)
                 └─ [return] req.environ['nova.context'] = ctx (:105)
外部服务调用 -> nova/service_auth.py:25 get_auth_plugin(context)
  └─ [branch] send_service_user_token -> ServiceTokenAuthWrapper(user_auth, service_auth) (:35-37)
```

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增鉴权头：改 `nova/api/auth.py:72-99` 的中间件字典读取 → 在 `nova/context.py:236` `from_environ` 映射该头 → 更新[计算 API 契约](../../contracts/api/compute.md)与单测请求夹具。
2. 修改 `RequestContext` 字段：同步 `to_dict`（`nova/context.py:188`）、`from_dict`（`:219`）、JWT/Keystone 头映射，以及[上下游映射矩阵](../topology-and-mapping.md)第 2 节身份头信封。
3. 改动 service token 策略：核对 `nova/service_auth.py:28-37` 的 `SERVICE_USER_GROUP` 与 `[service_user]` 配置，同步[配置字典](../../contracts/configuration.md)。
4. 隐式陷阱：`X_SERVICE_CATALOG` 必须是合法 JSON 字符串，非法值直接 500 而非降级；`noauth2` 仅供测试，生产误配会绕过所有鉴权；`service_auth` 缓存于全局变量 `_SERVICE_AUTH`，配置热更新不会生效，需重启进程。
5. 验证命令与观测要点：执行 `python -m pytest nova/tests/unit/api/test_auth.py nova/tests/unit/test_context.py -q` 覆盖中间件头解析与上下文字段回填；401 冒烟测试需构造缺少 `X_USER_ID` 与 `X_USER` 的请求，确认返回 `HTTPUnauthorized` 而非继续进入业务层；服务目录解析异常要单独构造非法 JSON 头，验证返回 500 且错误信息不含原始 token。`RequestContext.can` 的策略规则变更必须配合 `oslo_policy` 单测，避免认证成功却因策略缺失被拒。`elevated` 提权后务必检查 `roles` 深拷贝是否生效，否则全局角色列表被污染会让普通请求意外获得管理员权限。跨服务调用失败时先核对 `[service_user]` 配置与 `send_service_user_token` 开关，再排查 Keystone 侧应用凭证是否过期。
