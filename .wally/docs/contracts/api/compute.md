---
kind: api-contract
scope: v21-compute-controllers
status: draft
origin: generated
source_paths: [nova/api/openstack/compute/routes.py, nova/api/openstack/compute/servers.py, nova/api/openstack/wsgi.py, nova/api/auth.py, nova/compute/api.py, nova/conductor/rpcapi.py]
symbols: [APIRouterV21, ROUTE_LIST, _create_controller, ServersController, create, index, show, delete, action, register_extensions, register_actions]
upstream: [contracts/api-reference.md, architecture/api-service.md, overview/glossary.md]
downstream: [contracts/error-codes.md, integrations/topology-and-mapping.md, business/instance-lifecycle.md]
---

# v2.1 计算接口：76 个控制器逐项契约

本页把 `nova/api/openstack/compute/routes.py:20-95` 导入的全部 76 个控制器模块逐一展开。`nova/api/openstack/compute/routes.py:101` 的 `_create_controller` 用一个主控制器叠加「扩展控制器」与「动作控制器」构造最终资源：`register_extensions` 影响响应视图字段，`register_actions` 扩充 `POST /servers/{id}/action` 的动作集合。接口总索引见[入向接口契约全集](../api-reference.md)，术语精确符号见[术语表](../../overview/glossary.md)。

## 1. 控制器注册机制与统一分发

| 机制 | 实现符号 | 作用 | 源码锚点 |
|---|---|---|---|
| 控制器构造 | `_create_controller(main, controller_list, action_controller_list)` | 返回 `wsgi.ResourceV21` 包装后的控制器，逐项注册扩展与动作 | `nova/api/openstack/compute/routes.py:101-113` |
| 主控制器 | `ServersController` | 提供索引、详情、创建、删除与动作入口 | `nova/api/openstack/compute/servers.py:150,437,453,828` |
| 路由注册 | `APIRouterV21.__init__` 遍历 `ROUTE_LIST + custom_routes` | 逐条调用 `map.create_route` 绑定路径、方法、控制器与动作 | `nova/api/openstack/compute/routes.py:881,891,908` |
| 异步标记 | `@wsgi.response(202)` | 把长耗时动作声明为已受理 | `nova/api/openstack/compute/servers.py:444,745,768` |
| 错误包装 | `Fault` 与异常转换装饰器 | 把内部异常转成对外错误结构 | `nova/api/openstack/wsgi.py:388-418,996` |

定义顺序敏感：`ROUTE_LIST`（`nova/api/openstack/compute/routes.py:406`）中 `/servers/detail` 必须排在 `/servers/{id}` 之前，否则 `detail` 会被当作实例标识匹配。所有控制器实例在每次路由构造时新建，禁止把跨请求状态挂在控制器实例上。

## 2. 实例主资源、动作与视图扩展（25 个控制器）

| 控制器模块 | 代表方法与动作 | 角色 | 源码锚点 |
|---|---|---|---|
| `servers` | `index` / `show` / `create` / `delete` / `action` | 主控制器 | `nova/api/openstack/compute/routes.py:277`；`servers.py:150,437,453,828` |
| `admin_actions` | `forceDelete` / `resetNetwork` / `injectNetworkInfo` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `admin_password` | `setAdminPassword` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `console_output` | `getConsoleOutput` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `create_backup` | `createBackup` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `deferred_delete` | `forceDelete` / `restore` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `evacuate` | `evacuate` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `floating_ips` | `addFloatingIp` / `removeFloatingIp`；另有 `/os-floating-ips` 主资源 | 动作与主控制器 | `nova/api/openstack/compute/routes.py:204,288-304` |
| `lock_server` | `lock` / `unlock` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `migrate_server` | `migrate` / `resize` / `confirmResize` / `revertResize` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `multinic` | `addFixedIp` / `removeFixedIp` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `pause_server` | `pause` / `unpause` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `remote_consoles` | `create`；另有 `POST /servers/{id}/remote-consoles` | 动作与主控制器 | `nova/api/openstack/compute/routes.py:288-304,310` |
| `rescue` | `rescue` / `unrescue` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `shelve` | `shelve` / `shelveOffload` / `unshelve` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `suspend_server` | `suspend` / `resume` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| `config_drive` | 响应注入配置盘标志 | 扩展 | `nova/api/openstack/compute/routes.py:277-286` |
| `extended_availability_zone` | 响应注入 `availability_zone` | 扩展 | `nova/api/openstack/compute/routes.py:277-286` |
| `extended_server_attributes` | 响应注入宿主机与电源属性 | 扩展 | `nova/api/openstack/compute/routes.py:277-286` |
| `extended_status` | 响应注入 `vm_state` 与 `task_state` | 扩展 | `nova/api/openstack/compute/routes.py:277-286` |
| `extended_volumes` | 响应注入卷标识列表 | 扩展 | `nova/api/openstack/compute/routes.py:277-286` |
| `hide_server_addresses` | 按策略移除地址字段 | 扩展 | `nova/api/openstack/compute/routes.py:277-286` |
| `keypairs` | 响应注入密钥对名称；另有 `/os-keypairs` 主资源 | 扩展与主控制器 | `nova/api/openstack/compute/routes.py:233,277-286` |
| `security_groups` | 响应注入安全组；另有规则与动作控制器 | 扩展、动作与主控制器 | `nova/api/openstack/compute/routes.py:260-286` |
| `server_usage` | 响应注入用量字段 | 扩展 | `nova/api/openstack/compute/routes.py:277-286` |

`security_groups` 模块同时贡献三个控制器：视图输出、服务器动作与 `/os-security-groups` 主资源，改动其查库逻辑必须同时核对三条挂载路径。实例动作的异步边界由编排层承接，状态推进见[实例生命周期](../../business/instance-lifecycle.md)。

## 3. 实例查询与辅助资源（20 个控制器）

| 控制器模块 | 精确路径与动作 | 执行模型 | 源码锚点 |
|---|---|---|---|
| `console_auth_tokens` | `GET /os-console-auth-tokens/{id} -> show` | 同步查询 | `nova/api/openstack/compute/routes.py:306` |
| `consoles` | `GET /servers/{id}/consoles -> index`；`POST /servers/{id}/consoles -> create` | 同步与 202 | `nova/api/openstack/compute/routes.py:309` |
| `server_metadata` | `GET /servers/{id}/metadata -> index`；`PUT /servers/{id}/metadata -> update_all` | 同步与 202 | `nova/api/openstack/compute/routes.py:320` |
| `server_tags` | `GET /servers/{id}/tags -> index`；`PUT /servers/{id}/tags -> update_all` | 同步 | `nova/api/openstack/compute/routes.py:320` |
| `server_password` | `GET /servers/{id}/os-server-password -> index`；`DELETE ... -> clear` | 同步 | `nova/api/openstack/compute/routes.py:320` |
| `server_diagnostics` | `GET /servers/{id}/diagnostics -> index` | 同步 | `nova/api/openstack/compute/routes.py:312` |
| `server_external_events` | `POST /os-server-external-events -> create` | 202 异步 | `nova/api/openstack/compute/routes.py:313` |
| `server_groups` | `GET /os-server-groups -> index`；`POST /os-server-groups -> create` | 同步与 202 | `nova/api/openstack/compute/routes.py:314` |
| `server_migrations` | `GET /servers/{id}/migrations -> index`；`DELETE .../{id} -> delete` | 同步与 202 | `nova/api/openstack/compute/routes.py:320` |
| `instance_actions` | `GET /servers/{id}/os-instance-actions -> index` | 同步查询 | `nova/api/openstack/compute/routes.py:224` |
| `instance_usage_audit_log` | `GET /os-instance_usage_audit_log -> index` | 同步查询 | `nova/api/openstack/compute/routes.py:227` |
| `ips` | `GET /servers/{id}/ips -> index`；`GET .../{id} -> show` | 同步查询 | `nova/api/openstack/compute/routes.py:230` |
| `virtual_interfaces` | `GET /servers/{id}/os-virtual-interfaces -> index` | 同步查询 | `nova/api/openstack/compute/routes.py:390` |
| `attach_interfaces` | `POST /servers/{id}/os-interface -> create`；`DELETE .../{id} -> delete` | 202 异步 | `nova/api/openstack/compute/routes.py:320` |
| `simple_tenant_usage` | `GET /os-simple-tenant-usage -> index`；`GET .../{id} -> show` | 同步查询 | `nova/api/openstack/compute/routes.py:366` |
| `extension_info` | `GET /extensions -> index`；`GET /extensions/{id} -> show` | 同步查询 | `nova/api/openstack/compute/routes.py:145` |
| `versionsV21` | `GET / -> show`；`GET /versions/{id} -> show` | 同步查询 | `nova/api/openstack/compute/routes.py:392` |
| `limits` | `GET /limits -> index` | 同步查询 | `nova/api/openstack/compute/routes.py:240` |
| `used_limits` | 限额视图注入已用资源 | 扩展 | `nova/api/openstack/compute/routes.py:240-244` |
| `fping` | `GET /os-fping -> index`；`GET /os-fping/{id} -> show` | 同步查询 | `nova/api/openstack/compute/routes.py:200` |

## 4. 镜像、规格、网络与配额控制器（19 个控制器）

| 分组 | 控制器模块 | 精确路径与动作 | 源码锚点 |
|---|---|---|---|
| 镜像 | `images` | `GET /images -> index`；`GET /images/detail -> detail`；`DELETE /images/{id} -> delete` | `nova/api/openstack/compute/routes.py:214` |
| 镜像 | `image_metadata` | `GET /images/{id}/metadata -> index`；`PUT /images/{id}/metadata -> update_all` | `nova/api/openstack/compute/routes.py:218` |
| 镜像 | `image_size` | 镜像视图注入字节大小 | `nova/api/openstack/compute/routes.py:214-216` |
| 规格 | `flavors` | `GET /flavors -> index`；`POST /flavors -> create`；`GET /flavors/detail -> detail` | `nova/api/openstack/compute/routes.py:160` |
| 规格 | `flavor_access` | `GET /flavors/{id}/os-flavor-access -> index` 与规格动作 | `nova/api/openstack/compute/routes.py:168,150` |
| 规格 | `flavor_manage` | 规格创建与删除动作 | `nova/api/openstack/compute/routes.py:150-160` |
| 规格 | `flavor_rxtx` | 规格视图注入读写比率 | `nova/api/openstack/compute/routes.py:150-160` |
| 规格 | `flavors_extraspecs` | `POST /flavors/{id}/os-extra_specs -> create`；`DELETE .../{id} -> delete` | `nova/api/openstack/compute/routes.py:172` |
| 地址 | `floating_ip_dns` | `GET /os-floating-ip-dns -> index` 与条目控制器 | `nova/api/openstack/compute/routes.py:176` |
| 地址 | `floating_ip_pools` | `GET /os-floating-ip-pools -> index` | `nova/api/openstack/compute/routes.py:198` |
| 地址 | `floating_ips_bulk` | `GET /os-floating-ips-bulk -> index`；`POST /os-floating-ips-bulk -> create` | `nova/api/openstack/compute/routes.py:202` |
| 网络 | `networks` | `GET /os-networks -> index`；`POST /os-networks/add -> add` | `nova/api/openstack/compute/routes.py:247` |
| 网络 | `networks_associate` | 关联与解除关联动作 | `nova/api/openstack/compute/routes.py:254` |
| 网络 | `tenant_networks` | `GET /os-tenant-networks -> index`；`POST /os-tenant-networks -> create` | `nova/api/openstack/compute/routes.py:368` |
| 网络 | `fixed_ips` | `GET /os-fixed-ips/{id} -> show`；`POST /os-fixed-ips/{id}/action -> action` | `nova/api/openstack/compute/routes.py:148` |
| 配额 | `quota_classes` | `GET /os-quota-class-sets/{id} -> show`；`PUT .../{id} -> update` | `nova/api/openstack/compute/routes.py:355` |
| 配额 | `quota_sets` | `GET /os-quota-sets/{id} -> show`；`PUT .../{id} -> update` | `nova/api/openstack/compute/routes.py:358` |
| 安全 | `security_group_default_rules` | `GET /os-security-group-default-rules -> index`；`POST ... -> create` | `nova/api/openstack/compute/routes.py:268` |
| 证书 | `certificates` | `POST /os-certificates -> create`；`GET /os-certificates/{id} -> show` | `nova/api/openstack/compute/routes.py:134` |

## 5. 宿主机、单元、存储与遗留控制器（12 个控制器）

| 分组 | 控制器模块 | 精确路径与动作 | 源码锚点 |
|---|---|---|---|
| 宿主机 | `aggregates` | `GET /os-aggregates -> index`；`POST /os-aggregates -> create` | `nova/api/openstack/compute/routes.py:120` |
| 宿主机 | `availability_zone` | `GET /os-availability-zone -> index` 与 `detail` | `nova/api/openstack/compute/routes.py:124` |
| 宿主机 | `hosts` | `GET /os-hosts -> index`；`PUT /os-hosts/{id} -> update` | `nova/api/openstack/compute/routes.py:202` |
| 宿主机 | `hypervisors` | `GET /os-hypervisors/statistics -> statistics` 与 `detail` | `nova/api/openstack/compute/routes.py:210` |
| 裸金属 | `baremetal_nodes` | `GET /os-baremetal-nodes -> index`；`POST /os-baremetal-nodes -> create` | `nova/api/openstack/compute/routes.py:126` |
| 单元 | `cells` | `GET /os-cells -> index`；`GET /os-cells/capacities -> capacities` | `nova/api/openstack/compute/routes.py:130` |
| 服务 | `services` | `GET /os-services -> index`；`PUT /os-services/{id} -> update` | `nova/api/openstack/compute/routes.py:362` |
| 代理 | `agents` | `GET /os-agents -> index`；`POST /os-agents -> create` | `nova/api/openstack/compute/routes.py:118` |
| 遗留 | `cloudpipe` | `GET /os-cloudpipe -> index`；`POST /os-cloudpipe -> create` | `nova/api/openstack/compute/routes.py:136` |
| 存储 | `volumes` | `GET /os-volumes -> index`；`POST /os-volumes -> create`；`/os-snapshots` | `nova/api/openstack/compute/routes.py:394` |
| 存储 | `assisted_volume_snapshots` | `POST /os-assisted-volume-snapshots -> create` | `nova/api/openstack/compute/routes.py:122` |
| 迁移 | `migrations` | `GET /os-migrations -> index` | `nova/api/openstack/compute/routes.py:246` |

以上四节合计 25 + 20 + 19 + 12 = 76 个控制器模块，与 `nova/api/openstack/compute/routes.py:20-95` 的导入逐项对齐。

## 6. 核心端点字段字典与调用树

创建实例是唯一同时触发鉴权、配额、镜像、调度、网络、块存储与落库的主链路，其字段字典与错误分支如下。

| 位置 | 字段名 | 类型 | 必填 | 默认值与约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| `path` | `tenant_id` | `str` | 是 | 来自路径或上下文项目 | 资源归属，进入上下文策略检查 |
| `body.server` | `name` | `str` | 否 | 任意非空字符串 | 显示名，写入实例对象 |
| `body.server` | `imageRef` | `str` | 条件 | 与块设备映射二选一 | 交给镜像封装解析 |
| `body.server` | `flavorRef` | `str` | 是 | 可由镜像元数据补齐 | 交给规格查询 |
| `body.server` | `networks` | `list[dict]` | 否 | 每项含 `uuid` 或 `port` | 进入调度规格的网络约束 |
| `body.server` | `min_count` / `max_count` | `int` | 否 | 默认 1 | 批量创建数量，进入配额预留 |

```text
POST /servers -> nova/api/openstack/compute/servers.py:453 create(req, body)
  ├─ [guard] nova/api/auth.py:72 NovaKeystoneContext.__call__(req) -> req.environ["nova.context"] 或 401
  ├─ [route] nova/api/openstack/compute/routes.py:908 create_route(path, method, controller, action)
  ├─ [api] nova/compute/api.py:1584 create(context, instance_type, image_href, ...) -> (instances, reservation_id)
  └─ [async] nova/conductor/rpcapi.py:358 schedule_and_build_instances(context, build_requests, ...) -> cast 投递
```

成功响应为 `202` 加实例字典；`400` 由参数校验抛出，`403` 由策略拒绝，`409` 由冲突状态抛出，逐项映射见[错误码字典](../error-codes.md)，字段跨层变形见[上下游映射矩阵](../../integrations/topology-and-mapping.md)。

## 共变耦合与修改清单（Co-Change Playbook）

1. 给服务器新增动作：在 `nova/api/openstack/compute/routes.py:288-304` 的动作列表登记控制器类 → 在控制器上标注 `@wsgi.response(202)` → 同步本页第 2 节与[入向接口契约全集](../api-reference.md)总表。
2. 增加响应视图字段：扩展控制器必须挂到 `nova/api/openstack/compute/routes.py:277-286` 的扩展列表，单改控制器类不会生效；同步[术语表](../../overview/glossary.md)与客户端契约。
3. 改动创建请求字段：同步 `nova/compute/api.py:1584` 的入参、`RequestSpec` 版本与[上下游映射矩阵](../../integrations/topology-and-mapping.md)的字段矩阵。
4. 调整路由顺序：`ROUTE_LIST`（`nova/api/openstack/compute/routes.py:406`）为有序元组，静态路径必须排在参数路径之前，否则会被误匹配。
5. 验证命令：执行 `python -m pytest nova/tests/unit/api/openstack/compute/test_serversV21.py -q` 与 `python -m pytest nova/tests/unit/api/openstack/test_mapper.py -q`，覆盖控制器与路由注册两条链路。
