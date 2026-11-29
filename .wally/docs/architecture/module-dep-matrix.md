---
kind: panorama
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [nova/service.py, nova/compute/api.py, nova/compute/manager.py, nova/conductor/api.py, nova/scheduler/manager.py, nova/objects/base.py, nova/db/sqlalchemy/api.py, nova/rpc.py, setup.cfg]
symbols: [SERVICE_MANAGERS, ComputeManager, ConductorAPI, SchedulerManager, NovaObject, get_client]
upstream: [INDEX.md, architecture/index.md]
downstream: [architecture/core-engine.md, architecture/data-and-adapter.md, integrations/index.md]
---

# 模块依赖矩阵与环检测

本仓为**单仓工作区**，不存在跨仓 `repo_deps` 边；外部系统（Keystone/Glance/Cinder/Neutron/Placement/RabbitMQ/MySQL）以[下游契约](../integrations/index.md)登记，不计为仓间依赖。本表记录仓内模块间的真实调用/依赖边、高扇入底座与潜在环。证据均为 `路径:行号`，修改前请 `Read` 复核。

## 1. 核心模块依赖边

| 源模块 | 依赖目标 | 类型 | 证据（`路径:行号`） | 备注 |
|---|---|---|---|---|
| `nova/cmd/api.py` | `nova/service.WSGIService` | 调用 | `nova/cmd/api.py:57` `service.WSGIService(api, use_ssl=...)` | API 进程装配 |
| `nova/cmd/compute.py` | `nova/service.Service` | 调用 | `nova/cmd/compute.py:56` `service.Service.create(...)` | compute 进程装配 |
| `nova/service.py` | `nova/conductor.api.API` | 调用 | `nova/service.py:125` `conductor_api.wait_until_ready(...)` | OVO indirection 就绪检查 |
| `nova/service.py` | `nova/rpc.get_server` | 调用 | `nova/service.py:178` `rpc.get_server(target, endpoints, serializer)` | 每个 worker 起 RPC server |
| `nova/api/openstack/compute/*` | `nova/compute.api.API` | 调用 | `nova/api/openstack/compute/servers.py` create 路径 | API → 编排单向 |
| `nova/compute/api.py` | `nova/conductor.api.ComputeTaskAPI` | 调用 | `nova/conductor/api.py:125` `schedule_and_build_instances` | 长流程转 conductor |
| `nova/conductor/manager.py` | `nova/scheduler.rpcapi.SchedulerAPI` | RPC | `nova/scheduler/manager.py:105` 被调 `select_destinations` | conductor → scheduler call |
| `nova/conductor/manager.py` | `nova/compute.rpcapi.ComputeAPI` | RPC | `nova/compute/rpcapi.py:1108` `build_and_run_instance` | conductor → compute cast |
| `nova/compute/manager.py` | `nova/virt/driver.py` | 接口 | `nova/virt/libvirt/driver.py` 实现 `ComputeDriver` | hypervisor 抽象边界 |
| `nova/compute/manager.py` | `nova/network/neutronv2/api.py` | 调用 | `nova/compute/manager.py:1427` `_allocate_network` | 端口分配 |
| `nova/compute/manager.py` | `nova/volume/cinder.py` | 调用 | `nova/volume/cinder.py:371` `attach` | 卷挂载 |
| `nova/compute/manager.py` | `nova/image/glance.py` | 调用 | `nova/image/glance.py:377` `create` | 快照/镜像 |
| `nova/objects/*` | `nova/conductor/rpcapi.py` | indirection | `nova/cmd/compute.py:54` `NovaObject.indirection_api = ConductorAPI()` | OVO 写操作转发 |
| `nova/conductor/rpcapi.py` | `nova/db/sqlalchemy/api.py` | 调用 | `nova/db/sqlalchemy/api.py:1778` `instance_create` | conductor 持 DB 权限 |
| `nova/scheduler/manager.py` | `nova/scheduler/client/report.py` | 调用 | `nova/scheduler/manager.py:124` `get_allocation_candidates` | placement 客户端 |
| `nova/cells/manager.py` | `nova/compute/rpcapi.py` | RPC 代理 | `nova/cells/manager.py:314` `proxy_rpc_to_manager` | cells v1 跨层 |
| 全服务 | `nova/rpc.py` | 调用 | `nova/rpc.py:175` `get_client`、`:189` `get_server` | 统一 RPC 底座 |
| 全服务 | `nova/context.py` | 调用 | `nova/rpc.py:141` `RequestContext.from_dict` | 统一上下文 |

## 2. 高扇入底座（High Fan-in）

| 底座模块 | 被依赖方（举例） | 扇入级别 | 修改影响面 |
|---|---|---|---|
| `nova/rpc.py` | compute / scheduler / conductor / cells / 所有 Manager | 极高 | 改 transport/serializer 影响全服务，必须回归 RPC 单测 |
| `nova/objects/base.py` | 全部 `nova/objects/*.py`、所有 RPC 端点 | 极高 | 改 OVO 版本语义会触发全链路兼容问题 |
| `nova/context.py` | API 中间件、RPC 序列化、quota、policy | 高 | 上下文字段增删需同步 `to_dict`/`from_dict` |
| `nova/service.py` | 全部 worker 入口 | 高 | Manager 生命周期钩子变更影响所有服务启动 |
| `nova/exception.py` | 所有业务封装层翻译点 | 高 | 新增异常需同步 `nova/api/openstack/wsgi.py` 错误映射 |
| `nova/conf/opts.py` | 全部配置加载 | 高 | 动态发现 `list_opts()`，新增 conf 模块自动纳入 |

## 3. 环检测（Cycle Detection）

| 潜在环 | 是否真实成环 | 依据 |
|---|---|---|
| `compute.api` ↔ `conductor.api` | 否（单向下沉） | `nova/compute/api.py` 调 `ComputeTaskAPI`，反向仅通过 OVO indirection 回调 conductor 的通用对象方法（`nova/conductor/rpcapi.py:242` `object_action`），非模块级相互 import |
| `objects` ↔ `conductor` | 受控的运行时环 | `NovaObject.indirection_api`（`nova/cmd/compute.py:54`）是运行时注入而非编译期 import，不形成 import 环；新增对象方法需确认 conductor 端有对应 RPC |
| `scheduler` ↔ `placement` | 否（HTTP 边界） | `nova/scheduler/client/report.py` 为单向 HTTP 客户端，placement handler 不反向调 scheduler |
| `cells` ↔ `compute` | 受控 RPC 双向 | `nova/cells/manager.py:314` 代理到 compute，compute 通过 `:221` `instance_update_at_top` 回传状态，但二者是不同进程、不同 topic，不构成代码级死循环 |

结论：仓内**无编译期 import 环**；存在的双向调用均为 RPC/HTTP 进程边界，已通过 topic 与接口版本隔离。

## 4. 动态依赖（运行期才确定）

- `setup.cfg:80-88`：`nova.scheduler.driver`（FilterScheduler/CachingScheduler/ChanceScheduler）、`nova.scheduler.host_manager`（HostManager/IronicHostManager）、`nova.ipv6_backend` 等入口点由 stevedore 在运行时加载。
- `setup.cfg:46-47`：`nova.compute.monitors.cpu` 监控插件。
- `nova/virt/driver.py` 的具体实现由 `CONF.compute_driver` 决定，依赖 `os_vif`/hypervisor SDK 等外部运行库。
- 这类依赖无法静态穷举，排障时需结合运行配置（`contracts/configuration.md`）与部署清单（`operations/deployment-and-runtime.md`）。

## 共变耦合与修改清单（Co-Change Playbook）

1. 改动任一条 §1 依赖边：同步 [`architecture/index.md`](index.md) 组件表、[`overview/callchain-panorama.md`](../overview/callchain-panorama.md) 调用树。
2. 改动高扇入底座：必须列出受影响模块清单并跑全量相关单测（映射见 [`operations/dev-and-test.md`](../operations/dev-and-test.md)）。
3. 新增运行时插件：登记 `setup.cfg` 入口点 → 更新 §4 → 同步 [`business/scheduling.md`](../business/scheduling.md) 或对应组件页。
