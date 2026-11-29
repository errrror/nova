---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [setup.cfg, nova/api/openstack/compute/routes.py, nova/api/openstack/compute/servers.py, nova/api/auth.py, nova/api/openstack/wsgi.py, nova/api/openstack/wsgi_app.py, nova/compute/rpcapi.py, nova/conductor/rpcapi.py, nova/scheduler/rpcapi.py, nova/cells/rpcapi.py, nova/cmd/api.py, nova/service.py]
symbols: [console_scripts, wsgi_scripts, pipeline_factory_v21, NovaKeystoneContext, APIRouterV21, ROUTE_LIST, ServersController, RPC_TOPIC, Fault]
upstream: [INDEX.md, overview/system-architecture.md, architecture/api-service.md]
downstream: [contracts/api/compute.md, contracts/api/other-apis.md, contracts/error-codes.md, integrations/topology-and-mapping.md]
---

# 入向接口契约全集（HTTP / RPC / 命令行）

本页是 Nova 入向接口的唯一总索引，覆盖本仓实际注册的全部对外入口：v2.1 计算接口的 76 个控制器模块、元数据接口、placement 接口、四类进程间远程过程调用，以及 21 个命令行二进制。接口协议形态包括超文本传输协议、远程过程调用与命令行三种；统一鉴权由 `nova/api/auth.py:72` 的上下文中间件完成。逐控制器字段字典见[计算接口分组页](api/compute.md)，其他协议与远程过程调用见[其他接口分组页](api/other-apis.md)，错误到状态的映射见[错误码字典](error-codes.md)。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 进程与入口声明 | `setup.cfg:49` 起 `console_scripts` 声明 21 个二进制，`setup.cfg:71` 起 `wsgi_scripts` 声明 3 个外部应用工厂 | `setup.cfg:49-74` |
| 管道拼装 | `pipeline_factory_v21` 按 `CONF.api.auth_strategy` 从局部配置取中间件序列；旧 `pipeline_factory` 仅告警 | `nova/api/auth.py:44`、`:54` |
| 身份注入 | `InjectContext` 写固定上下文；`NovaKeystoneContext` 解析服务目录并生成请求上下文，无用户标识返回 401 | `nova/api/auth.py:59`、`:72` (`__call__` 在 `:76`) |
| 路由分发 | `APIRouterV21` 遍历 `ROUTE_LIST` 与自定义路由，逐条调用 `create_route`；每个路由新建控制器实例 | `nova/api/openstack/compute/routes.py:406`、`:876`、`:891`、`:908` |
| 错误包络 | `Fault` 类把内部异常转成带 `code` 与 `message` 的响应体；默认名 `computeFault` | `nova/api/openstack/wsgi.py:996`、`:1026` |
| 异步语义 | 写操作以 `@wsgi.response(202)` 标注，响应表示已受理而非已完成 | `nova/api/openstack/compute/servers.py:444`、`:453` |
| 上下文序列化 | 远程过程调用边界统一经对象序列化器与上下文字典转换 | `nova/rpc.py:122`、`:137`、`:140` |

`nova/api/openstack/wsgi_app.py:35` 的 `_get_config_files` 从环境变量指向的配置目录加载 `api-paste.ini` 与 `nova.conf`，`_setup_service` 负责把应用登记为服务记录；因此同一 `nova-api` 进程可并行承载多套应用，而每套应用持有独立端口与工作进程数。完整装配链见[接口服务架构](../architecture/api-service.md)。

## 2. 入向接口分组与数量对账

| 分组 | 协议形态 | 接口数量 | 注册位置 | 展开页 |
|---|---|---|---|---|
| v2.1 计算控制器 | 超文本传输协议 | 76 个控制器模块，`ROUTE_LIST` 统一注册 | `nova/api/openstack/compute/routes.py:20-95` | [计算接口分组页](api/compute.md) |
| 元数据接口 | 超文本传输协议 | 1 个处理器类加 3 类数据源分支 | `nova/api/metadata/handler.py:42` | [其他接口分组页](api/other-apis.md) |
| placement 接口 | 超文本传输协议 | 9 个处理器模块 | `nova/api/openstack/placement/handlers/root.py:23` | [其他接口分组页](api/other-apis.md) |
| 计算远程过程调用 | 远程过程调用 | 71 个公开方法（`:401-1150`） | `nova/compute/rpcapi.py:34` | [其他接口分组页](api/other-apis.md) |
| 编排远程过程调用 | 远程过程调用 | 12 个方法（`:225-392`） | `nova/conductor/rpcapi.py:225` | [其他接口分组页](api/other-apis.md) |
| 调度远程过程调用 | 远程过程调用 | 6 个方法（`:123-159`） | `nova/scheduler/rpcapi.py:27` | [其他接口分组页](api/other-apis.md) |
| 单元远程过程调用 | 远程过程调用 | 55 个公开方法（`:153-666`） | `nova/cells/rpcapi.py:140` | [其他接口分组页](api/other-apis.md) |
| 命令行二进制 | 命令行 | 21 个 `console_scripts` 加 3 个 `wsgi_scripts` | `setup.cfg:49-74` | [其他接口分组页](api/other-apis.md) |
| EC2 兼容接口 | 超文本传输协议 | 0 个在用接口，仅 1 个废弃占位类 | `nova/api/ec2/cloud.py:23` | [其他接口分组页](api/other-apis.md) |

## 3. 全量入向接口路由总表

下表逐项列出 v2.1 计算接口全部 76 个控制器模块，路径与动作取自 `ROUTE_LIST`，控制器类取自 `nova/api/openstack/compute/routes.py:100-405` 的分部构造；`扩展` 表示通过 `register_extensions` 挂载，`动作` 表示通过 `register_actions` 挂载到服务器资源的动作集合。

| 分组 | 控制器模块 | 代表路径与动作 | 挂载方式 | 源码锚点 |
|---|---|---|---|---|
| 实例主资源 | `servers` | `GET /servers -> index`、`POST /servers -> create`、`GET /servers/{id} -> show`、`DELETE /servers/{id} -> delete`、`POST /servers/{id}/action -> action` | 主控制器 | `nova/api/openstack/compute/routes.py:20-95,277`；`servers.py:150,453,828` |
| 实例扩展 | `config_drive` | 服务器视图注入配置盘字段 | 扩展 | `nova/api/openstack/compute/routes.py:277-304` |
| 实例扩展 | `extended_availability_zone` | 服务器视图注入可用域字段 | 扩展 | `nova/api/openstack/compute/routes.py:277-304` |
| 实例扩展 | `extended_server_attributes` | 服务器视图注入主机与电源属性 | 扩展 | `nova/api/openstack/compute/routes.py:277-304` |
| 实例扩展 | `extended_status` | 服务器视图注入 `vm_state` 与 `task_state` | 扩展 | `nova/api/openstack/compute/routes.py:277-304` |
| 实例扩展 | `extended_volumes` | 服务器视图注入卷标识列表 | 扩展 | `nova/api/openstack/compute/routes.py:277-304` |
| 实例扩展 | `hide_server_addresses` | 按策略隐藏服务器地址字段 | 扩展 | `nova/api/openstack/compute/routes.py:277-304` |
| 实例扩展 | `keypairs` | 服务器视图注入密钥对名称 | 扩展 | `nova/api/openstack/compute/routes.py:277-304` |
| 实例扩展 | `security_groups` | 服务器视图注入安全组列表 | 扩展 | `nova/api/openstack/compute/routes.py:277-304` |
| 实例扩展 | `server_usage` | 服务器视图注入用量信息 | 扩展 | `nova/api/openstack/compute/routes.py:277-304` |
| 实例动作 | `admin_actions` | 强制删除、重置网络、注入网络信息 | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `admin_password` | `set_admin_password` 管理员改密 | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `console_output` | `get_console_output` 读取控制台输出 | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `create_backup` | `createBackup` 创建备份 | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `deferred_delete` | `forceDelete`、`restore` 延迟删除与恢复 | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `evacuate` | `evacuate` 疏散实例 | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `floating_ips` | `addFloatingIp`、`removeFloatingIp` | 动作与主控制器 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `lock_server` | `lock`、`unlock` 锁定与解锁 | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `migrate_server` | `migrate`、`resize`、`confirmResize`、`revertResize` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `multinic` | `addFixedIp`、`removeFixedIp` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `pause_server` | `pause`、`unpause` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `remote_consoles` | `POST /servers/{id}/remote-consoles -> create` | 动作与主控制器 | `nova/api/openstack/compute/routes.py:288-304,310` |
| 实例动作 | `rescue` | `rescue`、`unrescue` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `shelve` | `shelve`、`shelveOffload`、`unshelve` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例动作 | `suspend_server` | `suspend`、`resume` | 动作 | `nova/api/openstack/compute/routes.py:288-304` |
| 实例资源 | `console_auth_tokens` | `GET /os-console-auth-tokens/{id} -> show` | 主控制器 | `nova/api/openstack/compute/routes.py:306` |
| 实例资源 | `consoles` | `GET /servers/{id}/consoles -> index`、`POST /servers/{id}/consoles -> create` | 主控制器 | `nova/api/openstack/compute/routes.py:309` |
| 实例资源 | `server_metadata` | `GET /servers/{id}/metadata -> index`、`PUT /servers/{id}/metadata -> update_all` | 主控制器 | `nova/api/openstack/compute/routes.py:320` |
| 实例资源 | `server_tags` | `GET /servers/{id}/tags -> index`、`PUT /servers/{id}/tags -> update_all` | 主控制器 | `nova/api/openstack/compute/routes.py:320` |
| 实例资源 | `server_password` | `GET /servers/{id}/os-server-password -> index`、`DELETE /servers/{id}/os-server-password -> clear` | 主控制器 | `nova/api/openstack/compute/routes.py:320` |
| 实例资源 | `server_diagnostics` | `GET /servers/{id}/diagnostics -> index` | 主控制器 | `nova/api/openstack/compute/routes.py:312` |
| 实例资源 | `server_external_events` | `POST /os-server-external-events -> create` | 主控制器 | `nova/api/openstack/compute/routes.py:313` |
| 实例资源 | `server_groups` | `GET /os-server-groups -> index`、`POST /os-server-groups -> create` | 主控制器 | `nova/api/openstack/compute/routes.py:314` |
| 实例资源 | `server_migrations` | `GET /servers/{id}/migrations -> index`、`DELETE /servers/{id}/migrations/{id} -> delete` | 主控制器 | `nova/api/openstack/compute/routes.py:320` |
| 实例资源 | `instance_actions` | `GET /servers/{id}/os-instance-actions -> index`、`.../{id} -> show` | 主控制器 | `nova/api/openstack/compute/routes.py:224` |
| 实例资源 | `instance_usage_audit_log` | `GET /os-instance_usage_audit_log -> index`、`.../{id} -> show` | 主控制器 | `nova/api/openstack/compute/routes.py:227` |
| 实例资源 | `ips` | `GET /servers/{id}/ips -> index`、`.../{id} -> show` | 主控制器 | `nova/api/openstack/compute/routes.py:230` |
| 实例资源 | `virtual_interfaces` | `GET /servers/{id}/os-virtual-interfaces -> index` | 主控制器 | `nova/api/openstack/compute/routes.py:390` |
| 实例资源 | `attach_interfaces` | `POST /servers/{id}/os-interface -> create`、`DELETE /servers/{id}/os-interface/{id} -> delete` | 主控制器 | `nova/api/openstack/compute/routes.py:320` |
| 实例资源 | `simple_tenant_usage` | `GET /os-simple-tenant-usage -> index`、`.../{id} -> show` | 主控制器 | `nova/api/openstack/compute/routes.py:366` |
| 版本与扩展 | `versionsV21` | `GET / -> show`、`GET /versions/{id} -> show` | 主控制器 | `nova/api/openstack/compute/routes.py:392` |
| 版本与扩展 | `extension_info` | `GET /extensions -> index`、`GET /extensions/{id} -> show` | 主控制器 | `nova/api/openstack/compute/routes.py:145` |
| 配额与限额 | `limits` | `GET /limits -> index` | 主控制器 | `nova/api/openstack/compute/routes.py:240` |
| 配额与限额 | `used_limits` | 限额视图注入已用资源字段 | 扩展 | `nova/api/openstack/compute/routes.py:240-244` |
| 配额与限额 | `quota_classes` | `GET /os-quota-class-sets/{id} -> show`、`PUT .../{id} -> update` | 主控制器 | `nova/api/openstack/compute/routes.py:355` |
| 配额与限额 | `quota_sets` | `GET /os-quota-sets/{id} -> show`、`PUT .../{id} -> update`、`DELETE .../{id} -> delete` | 主控制器 | `nova/api/openstack/compute/routes.py:358` |
| 探测 | `fping` | `GET /os-fping -> index`、`GET /os-fping/{id} -> show` | 主控制器 | `nova/api/openstack/compute/routes.py:200` |
| 镜像 | `images` | `GET /images -> index`、`GET /images/detail -> detail`、`DELETE /images/{id} -> delete` | 主控制器 | `nova/api/openstack/compute/routes.py:214` |
| 镜像 | `image_metadata` | `GET /images/{id}/metadata -> index`、`PUT /images/{id}/metadata -> update_all` | 主控制器 | `nova/api/openstack/compute/routes.py:218` |
| 镜像 | `image_size` | 镜像视图注入字节大小字段 | 扩展 | `nova/api/openstack/compute/routes.py:214-216` |
| 规格 | `flavors` | `GET /flavors -> index`、`POST /flavors -> create`、`GET /flavors/detail -> detail` | 主控制器 | `nova/api/openstack/compute/routes.py:160` |
| 规格 | `flavor_access` | `GET /flavors/{id}/os-flavor-access -> index` 与规格动作 | 主控制器与动作 | `nova/api/openstack/compute/routes.py:168,150` |
| 规格 | `flavor_manage` | 规格创建与删除动作 | 动作 | `nova/api/openstack/compute/routes.py:150-160` |
| 规格 | `flavor_rxtx` | 规格视图注入读写比率字段 | 扩展 | `nova/api/openstack/compute/routes.py:150-160` |
| 规格 | `flavors_extraspecs` | `POST /flavors/{id}/os-extra_specs -> create`、`DELETE .../{id} -> delete` | 主控制器 | `nova/api/openstack/compute/routes.py:172` |
| 浮动地址 | `floating_ips` | `GET /os-floating-ips -> index`、`POST /os-floating-ips -> create` | 主控制器 | `nova/api/openstack/compute/routes.py:204` |
| 浮动地址 | `floating_ips_bulk` | `GET /os-floating-ips-bulk -> index`、`POST /os-floating-ips-bulk -> create` | 主控制器 | `nova/api/openstack/compute/routes.py:202` |
| 浮动地址 | `floating_ip_dns` | `GET /os-floating-ip-dns -> index`、`PUT /os-floating-ip-dns/{id} -> update` | 主控制器与条目控制器 | `nova/api/openstack/compute/routes.py:176` |
| 浮动地址 | `floating_ip_pools` | `GET /os-floating-ip-pools -> index` | 主控制器 | `nova/api/openstack/compute/routes.py:198` |
| 密钥与安全 | `keypairs` | `GET /os-keypairs -> index`、`POST /os-keypairs -> create`、`DELETE /os-keypairs/{id} -> delete` | 主控制器 | `nova/api/openstack/compute/routes.py:233` |
| 密钥与安全 | `security_groups` | `GET /os-security-groups -> index`、`POST /os-security-group-rules -> create` | 主控制器与动作 | `nova/api/openstack/compute/routes.py:260-268` |
| 密钥与安全 | `security_group_default_rules` | `GET /os-security-group-default-rules -> index`、`POST ... -> create` | 主控制器 | `nova/api/openstack/compute/routes.py:268` |
| 证书 | `certificates` | `POST /os-certificates -> create`、`GET /os-certificates/{id} -> show` | 主控制器 | `nova/api/openstack/compute/routes.py:134` |
| 网络 | `networks` | `GET /os-networks -> index`、`POST /os-networks/add -> add` | 主控制器 | `nova/api/openstack/compute/routes.py:247` |
| 网络 | `networks_associate` | 网络关联与解除关联动作 | 动作 | `nova/api/openstack/compute/routes.py:254` |
| 网络 | `tenant_networks` | `GET /os-tenant-networks -> index`、`POST /os-tenant-networks -> create` | 主控制器 | `nova/api/openstack/compute/routes.py:368` |
| 网络 | `fixed_ips` | `GET /os-fixed-ips/{id} -> show`、`POST /os-fixed-ips/{id}/action -> action` | 主控制器 | `nova/api/openstack/compute/routes.py:148` |
| 宿主机与单元 | `aggregates` | `GET /os-aggregates -> index`、`POST /os-aggregates -> create` | 主控制器 | `nova/api/openstack/compute/routes.py:120` |
| 宿主机与单元 | `availability_zone` | `GET /os-availability-zone -> index`、`GET .../detail -> detail` | 主控制器 | `nova/api/openstack/compute/routes.py:124` |
| 宿主机与单元 | `hosts` | `GET /os-hosts -> index`、`PUT /os-hosts/{id} -> update` | 主控制器 | `nova/api/openstack/compute/routes.py:202` |
| 宿主机与单元 | `hypervisors` | `GET /os-hypervisors/statistics -> statistics`、`GET .../detail -> detail` | 主控制器 | `nova/api/openstack/compute/routes.py:210` |
| 宿主机与单元 | `baremetal_nodes` | `GET /os-baremetal-nodes -> index`、`POST /os-baremetal-nodes -> create` | 主控制器 | `nova/api/openstack/compute/routes.py:126` |
| 宿主机与单元 | `cells` | `GET /os-cells -> index`、`GET /os-cells/capacities -> capacities` | 主控制器 | `nova/api/openstack/compute/routes.py:130` |
| 宿主机与单元 | `services` | `GET /os-services -> index`、`PUT /os-services/{id} -> update` | 主控制器 | `nova/api/openstack/compute/routes.py:362` |
| 存储 | `volumes` | `GET /os-volumes -> index`、`POST /os-volumes -> create`、`GET /os-snapshots -> index` | 主控制器 | `nova/api/openstack/compute/routes.py:394` |
| 存储 | `assisted_volume_snapshots` | `POST /os-assisted-volume-snapshots -> create`、`DELETE .../{id} -> delete` | 主控制器 | `nova/api/openstack/compute/routes.py:122` |
| 迁移 | `migrations` | `GET /os-migrations -> index` | 主控制器 | `nova/api/openstack/compute/routes.py:246` |
| 遗留 | `cloudpipe` | `GET /os-cloudpipe -> index`、`POST /os-cloudpipe -> create` | 主控制器 | `nova/api/openstack/compute/routes.py:136` |

其他协议的逐项接口、远程过程调用方法名与命令行子命令见[其他接口分组页](api/other-apis.md)，参数字典与错误分支见[计算接口分组页](api/compute.md)与[错误码字典](error-codes.md)。

## 4. 符号级调用树与协议边界

```text
POST /v2.1/{tenant_id}/servers -> nova/api/openstack/compute/servers.py:453 create(req, body) -> 202 + server dict
  ├─ [1. 装载] nova/api/openstack/wsgi_app.py:35 _get_config_files(env) -> api-paste.ini + nova.conf
  ├─ [2. 鉴权] nova/api/auth.py:72 NovaKeystoneContext.__call__(req) -> req.environ["nova.context"] 或 401
  ├─ [3. 分发] nova/api/openstack/compute/routes.py:881 APIRouterV21.__init__(custom_routes) -> (path, method, controller, action)
  ├─ [4. 校验] nova/compute/api.py:1584 create(context, ...) -> (instances, reservation_id)
  └─ [5. 异步] nova/conductor/rpcapi.py:358 schedule_and_build_instances(context, build_requests, ...) -> cast 投递
```

```mermaid
graph LR
    A["外部调用方"] --> B["Paste 管道装载"]
    B --> C["上下文鉴权"]
    C --> D["路由分发"]
    D --> E["计算控制器"]
    E --> F["同步查询直出"]
    E --> G["编排层校验"]
    G --> H["远程过程调用投递"]
```

三种协议形态的边界不同：超文本传输协议入口的响应包络由 `Fault` 统一转换；远程过程调用入口的异常由 `NovaException` 的 `code` 字段与序列化器传递；命令行入口直接调用进程装配函数而不产生网络响应。字段在三者间的变形链见[上下游映射矩阵](../integrations/topology-and-mapping.md)。

## 5. 端点参数字典示例与错误分支

以创建实例为例，展示本页契约表的最小展开格式，其余端点的字段字典按分组落在[计算接口分组页](api/compute.md)。

| 位置 | 字段名 | 类型 | 必填 | 校验约束 | 含义与透传去向 |
|---|---|---|---|---|---|
| `body` | `server` | `dict` | 是 | 必须含 `name`、`imageRef`、`flavorRef` 之一或块设备映射 | 实例创建请求主体 |
| `body.server` | `name` | `str` | 否 | 非空字符串 | 实例显示名，写入 `Instance` 对象 |
| `body.server` | `imageRef` | `str` | 条件 | 与块设备映射二选一 | 镜像标识，交给镜像封装 |
| `body.server` | `flavorRef` | `str` | 是 | 可由镜像元数据补齐 | 规格标识，交给规格查询 |
| `body.server` | `min_count` / `max_count` | `int` | 否 | 默认 1，上限受配额约束 | 批量创建数量，进入预留 |

错误分支：`400`（参数非法，`nova/api/openstack/wsgi.py:412`）、`401`（身份缺失，`nova/api/auth.py:101-103`）、`403`（策略拒绝，`nova/api/openstack/wsgi.py:400`）、`409`（状态冲突，`nova/api/openstack/wsgi.py:405`），完整字典见[错误码字典](error-codes.md)。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增计算接口：先在 `nova/api/openstack/compute/routes.py:20-95` 导入控制器并在 `ROUTE_LIST`（`:406`）注册 → 在控制器上标注 `@wsgi.response(202)`（若为异步动作，见 `nova/api/openstack/compute/servers.py:444`）→ 同步补齐[计算接口分组页](api/compute.md)与本页总表。
2. 新增进程入口：在 `setup.cfg:49-74` 登记二进制或应用工厂后，核对 `nova/cmd/api.py:54` 的启用循环与 `nova/service.py:54` 的服务管理表，避免新服务名缺失心跳登记。
3. 修改鉴权策略：改动 `nova/api/auth.py:54` 的管道或 `:72` 的上下文生成时，必须复查服务目录解析与 401 返回，并同步[鉴权下游契约](../integrations/downstream/keystone.md)。
4. 增加远程过程调用方法：在对应 `rpcapi.py` 新增方法并在 Manager 上提供同名实现，同步[其他接口分组页](api/other-apis.md)与[异步任务架构](../architecture/async-job-worker.md)。
5. 验证命令：在仓库根目录执行 `python -m pytest nova/tests/unit/api/openstack/compute/test_serversV21.py -q` 与 `python -m pytest nova/tests/unit/test_service.py -q`，覆盖路由分发与服务装配两条链路。
