---
kind: panorama
scope: integrations-overview
status: draft
origin: generated
source_paths: [nova/rpc.py, nova/compute/api.py, nova/compute/manager.py, nova/scheduler/manager.py, nova/api/auth.py, nova/image/glance.py, nova/volume/cinder.py, nova/network/neutronv2/api.py, nova/cells/manager.py]
symbols: [get_client, NovaKeystoneContext, GlanceClientWrapper, cinderclient, ClientWrapper, proxy_rpc_to_manager]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/mysql.md, integrations/downstream/rabbitmq.md, integrations/downstream/keystone.md, integrations/downstream/glance.md, integrations/downstream/cinder.md, integrations/downstream/neutron.md, integrations/downstream/cells.md, integrations/downstream/placement.md]
---

# 上下游集成总览（双向拓扑）

Nova 自身只是编排层：真正的资源来自 8 个外部系统。本页同时回答两个方向——「**谁调用本仓**」（上游入口）与「**本仓调用谁**」（下游系统）。入向接口全量清单见[接口参考](../contracts/api-reference.md)，上游 DTO → 中间转换器 → 下游请求字典键的字段级映射见[参数组装映射](topology-and-mapping.md)。

## 1. 双向拓扑

```mermaid
graph LR
    U["novaclient / 租户"] --> A["Nova API"]
    O["运维 CLI"] --> C["Conductor"]
    A --> K["Keystone"]
    A --> Q["RabbitMQ RPC"]
    Q --> C
    Q --> S["Scheduler"]
    C --> S
    S --> P["Placement"]
    C --> M["Compute Manager"]
    M --> G["Glance"]
    M --> N["Neutron"]
    M --> V["Cinder"]
    M --> D["MySQL"]
    C --> D
    M --> E["Cells v1 下层 cell"]
```

## 2. 上游：谁调用本仓

| 上游调用方 | 入口（`路径:行号`） | 协议 | 进入本仓后的第一落点 |
|---|---|---|---|
| 租户 / python-novaclient | `setup.cfg:71-74` wsgi_scripts、`nova/api/openstack/compute/routes.py:20-95` | HTTPS/REST v2.1 | `nova/api/auth.py:72` `NovaKeystoneContext` → `nova/compute/api.py:1584` `create` |
| 云主机内部 metadata 请求 | `setup.cfg:51` `nova-api-metadata`、`:74` metadata-wsgi | HTTP 169.254.169.254 | `nova/api/metadata/handler.py` |
| 运维 CLI | `setup.cfg:60` `nova-manage`、`:69` `nova-status` | 本地命令 | `nova/cmd/manage.py` / `nova/cmd/status.py` |
| 内部服务（conductor/scheduler/cells/compute） | `nova/rpc.py:189` `get_server` 监听 topic | RabbitMQ RPC | Manager 上的同名方法（如 `nova/compute/manager.py:2400` `terminate_instance`） |
| 系统时钟 | `nova/service.py:194` `add_dynamic_timer` | 进程内定时器 | `nova/service.py:273` `periodic_tasks` → 各 Manager 周期方法 |

## 3. 下游：本仓调用谁（总表）

| 下游系统 | 独立契约页 | 关键封装模块（`路径:行号`） | 传输方式 | 失败翻译目标 |
|---|---|---|---|---|
| MySQL | [mysql.md](downstream/mysql.md) | `nova/db/sqlalchemy/api.py:1778` `instance_create` | SQLAlchemy | DB 异常 → Nova 异常 |
| RabbitMQ（RPC + 通知） | [rabbitmq.md](downstream/rabbitmq.md) | `nova/rpc.py:63` `create_transport`、`:175` `get_client` | oslo.messaging | `MessagingTimeout` 等 |
| Keystone | [keystone.md](downstream/keystone.md) | `nova/api/auth.py:72-105` `NovaKeystoneContext` | WSGI 中间件 + keystoneauth | `HTTPUnauthorized` (401) |
| Glance | [glance.md](downstream/glance.md) | `nova/image/glance.py:151` `GlanceClientWrapper.call` | HTTP SDK | `:830` `_translate_image_exception` |
| Cinder | [cinder.md](downstream/cinder.md) | `nova/volume/cinder.py:82` `cinderclient`、`:309` `API` | HTTP SDK | `:230-305` `translate_*_exception` |
| Neutron | [neutron.md](downstream/neutron.md) | `nova/network/neutronv2/api.py:122` `get_client`、`:357` `_create_port_minimal` | HTTP SDK | `:399-425` 端口异常映射 |
| Cells v1（下层 cell） | [cells.md](downstream/cells.md) | `nova/cells/manager.py:314` `proxy_rpc_to_manager` | 独立 RabbitMQ | cell 通信失败 → 上层重试/报错 |
| Placement | [placement.md](downstream/placement.md) | `nova/scheduler/client/report.py`、`nova/api/openstack/placement/handlers/` | HTTP REST | `NoValidHost(reason="")` (`nova/scheduler/manager.py:137`) |

## 4. 对称契约纪律（防三明治夹心盲区）

每个下游契约页必须同时展开**入向调用方 → 中间转换器 → 下游请求字典 Key → 返回解包字段 → 错误翻译**五段，禁止只描述底层 transport：

| 下游 | 业务封装层在哪 | 请求字典 Key 示例 | 返回解包示例 |
|---|---|---|---|
| Neutron | `nova/network/neutronv2/api.py:357` `_create_port_minimal` | `port.device_id` / `port.network_id` / `port.fixed_ips` / `port.tenant_id` / `port.security_groups` (`:375-384`) | `port_response['port']['id']` (`:388-389`) |
| Glance | `nova/image/glance.py:646` `_convert_to_v2` | `visibility`（由 `is_public` 转）/ `min_ram` / `min_disk` / `properties` | `_extract_attributes_v2` (`:782`) |
| Cinder | `nova/volume/cinder.py:407` `initialize_connection` | `connector` 字典（host/ip/initiator/target_lun） | `_untranslate_volume_summary_view` (`:152`) |
| Placement | `nova/scheduler/client/report.py` | allocation request 中的 `resource_provider.uuid` / `allocations` | `get_allocation_candidates` → `(alloc_reqs, provider_summaries)` |

## 5. 跨仓依赖说明

本工作区为**单仓**，无 `repo_deps` 跨仓代码依赖边。上表外部系统均为运行期服务而非源码仓库：本仓仅包含其**客户端封装**（`nova/image/`、`nova/volume/`、`nova/network/neutronv2/`、`nova/scheduler/client/`），不包含服务端实现，服务端行为一律视为外部黑盒（见[认知边界](../operations/boundary.md)）。禁止凭猜测补全服务端字段。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增下游系统：建 `integrations/downstream/<target>.md`（含五段对称契约）→ 更新本页 §3 → 同步 [`topology-and-mapping.md`](topology-and-mapping.md) 字段映射 → 补 [`contracts/error-codes.md`](../contracts/error-codes.md) 翻译项。
2. 修改下游请求字典：联动 [`topology-and-mapping.md`](topology-and-mapping.md)、对应 `<target>.md`、[`contracts/api-reference.md`](../contracts/api-reference.md) 的上游 DTO 与 Mock 单测。
3. 新增上游入口：更新本页 §2 与 [`contracts/api-reference.md`](../contracts/api-reference.md) 端点表。
