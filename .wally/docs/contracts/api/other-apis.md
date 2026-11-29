---
kind: api-contract
scope: other-inbound-protocols
status: draft
origin: generated
source_paths: [setup.cfg, nova/api/ec2/cloud.py, nova/api/metadata/handler.py, nova/api/metadata/base.py, nova/api/openstack/placement/handlers/root.py, nova/api/openstack/placement/handlers/resource_provider.py, nova/api/openstack/placement/handlers/allocation.py, nova/api/openstack/placement/handlers/allocation_candidate.py, nova/api/openstack/placement/handlers/inventory.py, nova/api/openstack/placement/handlers/resource_class.py, nova/api/openstack/placement/handlers/trait.py, nova/api/openstack/placement/handlers/usage.py, nova/api/openstack/placement/handlers/aggregate.py, nova/compute/rpcapi.py, nova/conductor/rpcapi.py, nova/scheduler/rpcapi.py, nova/cells/rpcapi.py, nova/cells/manager.py, nova/scheduler/manager.py]
symbols: [CloudController, MetadataRequestHandler, InstanceMetadata, RPC_TOPIC, select_destinations, schedule_and_build_instances, build_instances]
upstream: [contracts/api-reference.md, architecture/async-job-worker.md]
downstream: [contracts/error-codes.md, integrations/downstream/placement.md, integrations/downstream/rabbitmq.md]
---

# 其他入向协议：兼容接口、元数据、placement、远程过程调用与命令行

本页展开[入向接口契约全集](../api-reference.md)中除 v2.1 计算控制器之外的全部入口：已废弃的 EC2 兼容占位、元数据接口、placement 的 9 个处理器、四类远程过程调用，以及 21 个命令行二进制。远程过程调用经消息中间件投递，调用语义分为异步广播与同步等待两类，边界说明见[异步任务与工作进程](../../architecture/async-job-worker.md)。

## 1. EC2 兼容接口的真实状态

`nova/api/ec2/cloud.py` 在本快照中仅 31 行，唯一的 `CloudController.__init__`（`nova/api/ec2/cloud.py:24`）调用 `versionutils.report_deprecated_feature` 输出「树内 EC2 接口已在 Mitaka 移除」的告警。`etc/nova/api-paste.ini:4-18` 只定义元数据与计算两类复合应用，没有 EC2 应用段，因此本仓**没有在用的 EC2 动作接口**。

| 项目 | 本仓可核实事实 | 源码锚点 |
|---|---|---|
| 控制器 | `CloudController` 仅剩构造函数，报废弃告警 | `nova/api/ec2/cloud.py:23-31` |
| 管道注册 | 无 EC2 应用段，`enabled_apis` 不加载 EC2 | `etc/nova/api-paste.ini:4-18`；`nova/cmd/api.py:54` |
| 外部替代 | 真实服务端实现属于仓外的 `ec2-api` 项目 | `[外部黑盒：本仓未包含服务端实现]` |
| 残留引用 | `nova/objects/ec2.py:19` 提供 `EC2InstanceMapping` 标识映射对象，不含请求处理 | `nova/objects/ec2.py:19` |

智能体若接到 EC2 兼容需求，禁止在本仓寻找不存在的动作方法；应改为检查部署是否外接独立服务，边界声明见[认知边界文档](../../operations/boundary.md)。

## 2. 元数据接口逐项契约

元数据应用由 `nova/api/metadata/handler.py:42` 的 `MetadataRequestHandler` 承载，请求先按远程地址或实例标识定位实例，再交给 `nova/api/metadata/base.py:109` 的 `InstanceMetadata` 路由到具体数据项。

| 层次 | 方法或分支 | 精确职责 | 源码锚点 |
|---|---|---|---|
| 请求分发 | `get_metadata_by_remote_address` | 按来源网口地址查询实例 | `nova/api/metadata/handler.py:54` |
| 请求分发 | `get_metadata_by_instance_id` | 按实例标识查询，带共享密钥校验 | `nova/api/metadata/handler.py:74` |
| 请求分发 | `__call__` | 根据路径形态选择后续处理分支 | `nova/api/metadata/handler.py:92` |
| 请求分发 | `_handle_remote_ip_request` / `_handle_instance_id_request` | 两类元数据路径的入口 | `nova/api/metadata/handler.py:129,150` |
| 请求分发 | `_handle_instance_id_request_from_lb` | 经负载均衡器的实例标识请求 | `nova/api/metadata/handler.py:237` |
| 校验 | `_validate_shared_secret` | 校验请求者标识与签名 | `nova/api/metadata/handler.py:260` |
| 数据路由 | `get_ec2_metadata` / `get_ec2_item` | 兼容EC2风格的元数据版本与条目 | `nova/api/metadata/base.py:244,322` |
| 数据路由 | `get_openstack_item` / `_metadata_as_json` | 开放栈风格条目与序列化 | `nova/api/metadata/base.py:327,332` |
| 数据项 | `_user_data` / `_network_data` / `_password` | 用户数据、网络数据与密码 | `nova/api/metadata/base.py:484,489,494` |
| 数据项 | `_vendor_data` / `_get_device_metadata` | 厂商数据与设备元数据 | `nova/api/metadata/base.py:499,389` |
| 动态驱动 | `vendordata_driver` | 按配置导入厂商数据驱动类 | `nova/api/metadata/base.py:200-202` |

`get_ec2_metadata` 与 `get_openstack_item` 是元数据路径的两大出口，新增元数据项必须同时确认两类路径是否都要暴露；对应下游契约见[放置服务下游页](../../integrations/downstream/placement.md)以外的元数据本地实现说明。

## 3. placement 接口逐项契约

placement 应用由 9 个处理器模块组成，目录为 `nova/api/openstack/placement/handlers/`，每个模块暴露若干以请求对象为入参的函数。

| 处理器模块 | 公开函数与行号 | 资源语义 | 源码锚点 |
|---|---|---|---|
| `root` | `home` (`:23`) | 应用根路径发现 | `nova/api/openstack/placement/handlers/root.py:23` |
| `resource_provider` | `create_resource_provider` (`:118`)、`delete_resource_provider` (`:149`)、`get_resource_provider` (`:175`)、`list_resource_providers` (`:196`)、`update_resource_provider` (`:254`) | 资源提供者增删改查 | `nova/api/openstack/placement/handlers/resource_provider.py:118-254` |
| `allocation` | `list_for_consumer` (`:159`)、`list_for_resource_provider` (`:181`)、`set_allocations` (`:278`)、`delete_allocations` (`:290`) | 分配记录查询、写入与删除 | `nova/api/openstack/placement/handlers/allocation.py:159-290` |
| `allocation_candidate` | `list_allocation_candidates` (`:155`) | 调度候选资源组合查询 | `nova/api/openstack/placement/handlers/allocation_candidate.py:155` |
| `inventory` | `create_inventory` (`:207`)、`delete_inventory` (`:246`)、`get_inventories` (`:280`)、`get_inventory` (`:304`)、`set_inventories` (`:329`)、`delete_inventories` (`:388`)、`update_inventory` (`:426`) | 资源清单增删改查 | `nova/api/openstack/placement/handlers/inventory.py:207-426` |
| `resource_class` | `create_resource_class` (`:70`)、`delete_resource_class` (`:101`)、`get_resource_class` (`:128`)、`list_resource_classes` (`:149`)、`update_resource_class` (`:169`)、`update_resource_class` (`:206`) | 资源类定义与更新 | `nova/api/openstack/placement/handlers/resource_class.py:70-206` |
| `trait` | `put_trait` (`:94`)、`get_trait` (`:122`)、`delete_trait` (`:139`)、`list_traits` (`:164`)、`list_traits_for_resource_provider` (`:197`)、`update_traits_for_resource_provider` (`:217`)、`delete_traits_for_resource_provider` (`:253`) | 特质定义与提供者绑定 | `nova/api/openstack/placement/handlers/trait.py:94-253` |
| `usage` | `list_usages` (`:57`)、`get_total_usages` (`:94`) | 用量查询与汇总 | `nova/api/openstack/placement/handlers/usage.py:57,94` |
| `aggregate` | `get_aggregates` (`:47`)、`set_aggregates` (`:67`) | 提供者与聚合关联 | `nova/api/openstack/placement/handlers/aggregate.py:47,67` |

placement 的请求与响应字典属于本仓对放置服务的客户端契约，服务端持久化逻辑在仓外；逐键映射见[放置服务下游契约](../../integrations/downstream/placement.md)。

## 4. 远程过程调用接口全集

四类远程过程调用的主题常量分别位于 `nova/compute/rpcapi.py:34`（`RPC_TOPIC = "compute"`）、`nova/scheduler/rpcapi.py:27`（`"scheduler"`）、`nova/conductor/rpcapi.py` 与 `nova/cells/rpcapi.py`。客户端 `cast` 表示异步投递不等待返回，`call` 表示同步等待结果。

### 4.1 计算远程过程调用（71 个公开方法，`nova/compute/rpcapi.py:401-1150`）

| 分组 | 方法与精确行号 | 调用语义 |
|---|---|---|
| 生命周期与电源 | `start_instance` (`:991`)、`stop_instance` (`:997`)、`reboot_instance` (`:779`)、`terminate_instance` (`:1014`)、`soft_delete_instance` (`:1040`)、`restore_instance` (`:1047`)、`pause_instance` (`:718`)、`unpause_instance` (`:1026`)、`suspend_instance` (`:1006`)、`resume_instance` (`:885`)、`rescue_instance` (`:848`)、`unrescue_instance` (`:1032`)、`quiesce_instance` (`:1126`)、`unquiesce_instance` (`:1132`)、`trigger_crash_dump` (`:1150`) | 多数为异步广播 |
| 构建与调整 | `build_and_run_instance` (`:1108`)、`prep_resize` (`:757`)、`resize_instance` (`:868`)、`confirm_resize` (`:519`)、`revert_resize` (`:891`)、`finish_resize` (`:550`)、`finish_revert_resize` (`:561`)、`rebuild_instance` (`:789`)、`snapshot_instance` (`:983`)、`backup_instance` (`:972`) | 异步广播为主 |
| 迁移 | `check_can_live_migrate_destination` (`:460`)、`check_can_live_migrate_source` (`:488`)、`check_instance_shared_storage` (`:509`)、`live_migration` (`:680`)、`live_migration_force_complete` (`:698`)、`live_migration_abort` (`:711`)、`post_live_migration_at_destination` (`:724`)、`pre_live_migration` (`:732`)、`rollback_live_migration_at_destination` (`:900`) | 前置检查为同步等待，执行为异步广播 |
| 卷与接口 | `attach_volume` (`:447`)、`detach_volume` (`:536`)、`swap_volume` (`:929`)、`reserve_block_device_name` (`:950`)、`volume_snapshot_create` (`:1083`)、`volume_snapshot_delete` (`:1091`)、`attach_interface` (`:425`)、`detach_interface` (`:529`)、`remove_volume_connection` (`:841`) | 混合语义 |
| 控制台与诊断 | `get_console_output` (`:570`)、`get_vnc_console` (`:610`)、`get_spice_console` (`:617`)、`get_rdp_console` (`:624`)、`get_mks_console` (`:631`)、`get_serial_console` (`:638`)、`validate_console_port` (`:645`)、`get_console_pool_info` (`:577`)、`get_console_topic` (`:584`)、`get_diagnostics` (`:590`)、`get_instance_diagnostics` (`:596`)、`get_host_uptime` (`:944`) | 同步等待为主 |
| 网络与聚合 | `add_fixed_ip_to_instance` (`:418`)、`remove_fixed_ip_from_instance` (`:834`)、`inject_network_info` (`:674`)、`reset_network` (`:860`)、`refresh_instance_security_rules` (`:1139`)、`add_aggregate_host` (`:401`)、`remove_aggregate_host` (`:817`)、`host_maintenance_mode` (`:653`)、`host_power_action` (`:668`)、`set_host_enabled` (`:923`)、`change_instance_metadata` (`:453`)、`set_admin_password` (`:916`) | 混合语义 |
| 事件与搁置 | `external_instance_event` (`:1100`)、`shelve_instance` (`:1053`)、`shelve_offload_instance` (`:1062`)、`unshelve_instance` (`:1070`) | 异步广播 |

`nova/compute/rpcapi.py:34` 的主题常量与 `nova/compute/rpcapi.py:396` 的客户端获取函数共同决定消息落点；被调方法必须在计算管理器上以同名方法实现，否则消息消费时抛异常。

### 4.2 编排、调度与单元远程过程调用

| 类别 | 方法与精确行号 | 源码锚点 |
|---|---|---|
| 编排对象动作 | `object_class_action` (`:225`)、`object_class_action_versions` (`:234`)、`object_action` (`:242`)、`object_backport_versions` (`:247`) | `nova/conductor/rpcapi.py:225-247` |
| 编排构建与迁移 | `live_migrate_instance` (`:287`)、`migrate_server` (`:300`)、`build_instances` (`:328`)、`schedule_and_build_instances` (`:358`)、`unshelve_instance` (`:381`)、`rebuild_instance` (`:392`) | `nova/conductor/rpcapi.py:287-392` |
| 调度 | `select_destinations` (`:123`)、`update_aggregates` (`:139`)、`delete_aggregate` (`:144`)、`update_instance_info` (`:149`)、`delete_instance_info` (`:154`)、`sync_instance_info` (`:159`) | `nova/scheduler/rpcapi.py:123-159`；`nova/scheduler/manager.py:105` |
| 单元跨级 | `cast_compute_api_method` (`:153`)、`call_compute_api_method` (`:164`)、`build_instances` (`:175`)、`instance_update_at_top` (`:205`)、`instance_destroy_at_top` (`:214`)、`instance_delete_everywhere` (`:223`)、`instance_fault_create_at_top` (`:237`)、`bw_usage_update_at_top` (`:243`)、`instance_info_cache_update_at_top` (`:257`)、`get_cell_info_for_neighbors` (`:268`)、`sync_instances` (`:275`) | `nova/cells/rpcapi.py:153-275` |
| 单元服务与查询 | `service_get_all` (`:284`)、`service_get_by_compute_host` (`:289`)、`get_host_uptime` (`:297`)、`service_update` (`:304`)、`service_delete` (`:319`)、`proxy_rpc_to_manager` (`:325`)、`task_log_get_all` (`:336`)、`compute_node_get` (`:346`)、`compute_node_get_all` (`:359`)、`compute_node_stats` (`:367`)、`actions_get` (`:372`)、`action_get_by_request_id` (`:380`)、`action_events_get` (`:389`)、`consoleauth_delete_tokens` (`:397`)、`validate_console_port` (`:403`)、`get_capacities` (`:412`)、`bdm_update_or_create_at_top` (`:416`)、`bdm_destroy_at_top` (`:435`) | `nova/cells/rpcapi.py:284-435` |
| 单元维护与摘要 | `get_migrations` (`:449`)、`instance_update_from_api` (`:454`) | `nova/cells/rpcapi.py:449-454` |
| 单元实例代理 | `start_instance` (`:467`)、`stop_instance` (`:475`)、`reboot_instance` (`:508`)、`pause_instance` (`:518`)、`unpause_instance` (`:526`)、`suspend_instance` (`:534`)、`resume_instance` (`:542`)、`terminate_instance` (`:550`)、`soft_delete_instance` (`:565`) | `nova/cells/rpcapi.py:467-565` |
| 单元变更与镜像 | `resize_instance` (`:573`)、`live_migrate_instance` (`:594`)、`revert_resize` (`:608`)、`confirm_resize` (`:613`)、`reset_network` (`:623`)、`inject_network_info` (`:628`)、`snapshot_instance` (`:633`)、`backup_instance` (`:638`)、`rebuild_instance` (`:646`)、`set_admin_password` (`:661`)、`get_keypair_at_top` (`:666`) | `nova/cells/rpcapi.py:573-666` |
| 单元记录维护 | `cell_create` (`:491`)、`cell_update` (`:495`)、`cell_delete` (`:500`)、`cell_get` (`:504`) | `nova/cells/rpcapi.py:491-504` |

单元管理器的对应实现从 `nova/cells/manager.py:184` 的 `build_instances` 起，逐项提供同名方法；单元远程过程调用属于历史分层机制，与现行单元映射并存，陷阱见[高危修改清单](../../operations/pitfalls-and-adr.md)。

## 5. 命令行入口全集

`setup.cfg:49-74` 是命令行入口的权威声明，共 21 个常驻二进制与 3 个外部应用工厂。

| 类型 | 二进制名 | 入口符号 | 源码锚点 |
|---|---|---|---|
| 常驻 | `nova-api` | `nova.cmd.api:main` | `setup.cfg:50` |
| 常驻 | `nova-api-metadata` | `nova.cmd.api_metadata:main` | `setup.cfg:51` |
| 常驻 | `nova-api-os-compute` | `nova.cmd.api_os_compute:main` | `setup.cfg:52` |
| 常驻 | `nova-cells` | `nova.cmd.cells:main` | `setup.cfg:53` |
| 常驻 | `nova-compute` | `nova.cmd.compute:main` | `setup.cfg:54` |
| 常驻 | `nova-conductor` | `nova.cmd.conductor:main` | `setup.cfg:55` |
| 常驻 | `nova-console` | `nova.cmd.console:main` | `setup.cfg:56` |
| 常驻 | `nova-consoleauth` | `nova.cmd.consoleauth:main` | `setup.cfg:57` |
| 常驻 | `nova-dhcpbridge` | `nova.cmd.dhcpbridge:main` | `setup.cfg:58` |
| 常驻 | `nova-idmapshift` | `nova.cmd.idmapshift:main` | `setup.cfg:59` |
| 常驻 | `nova-manage` | `nova.cmd.manage:main` | `setup.cfg:60` |
| 常驻 | `nova-network` | `nova.cmd.network:main` | `setup.cfg:61` |
| 常驻 | `nova-novncproxy` | `nova.cmd.novncproxy:main` | `setup.cfg:62` |
| 常驻 | `nova-policy` | `nova.cmd.policy_check:main` | `setup.cfg:63` |
| 常驻 | `nova-rootwrap` | `oslo_rootwrap.cmd:main` | `setup.cfg:64` |
| 常驻 | `nova-rootwrap-daemon` | `oslo_rootwrap.cmd:daemon` | `setup.cfg:65` |
| 常驻 | `nova-scheduler` | `nova.cmd.scheduler:main` | `setup.cfg:66` |
| 常驻 | `nova-serialproxy` | `nova.cmd.serialproxy:main` | `setup.cfg:67` |
| 常驻 | `nova-spicehtml5proxy` | `nova.cmd.spicehtml5proxy:main` | `setup.cfg:68` |
| 常驻 | `nova-status` | `nova.cmd.status:main` | `setup.cfg:69` |
| 常驻 | `nova-xvpvncproxy` | `nova.cmd.xvpvncproxy:main` | `setup.cfg:70` |
| 应用工厂 | `nova-placement-api` | `nova.api.openstack.placement.wsgi:init_application` | `setup.cfg:72` |
| 应用工厂 | `nova-api-wsgi` | `nova.api.openstack.compute.wsgi:init_application` | `setup.cfg:73` |
| 应用工厂 | `nova-metadata-wsgi` | `nova.api.metadata.wsgi:init_application` | `setup.cfg:74` |

参数解析由 `nova/config.py:33` 的 `parse_args` 统一完成；`nova/cmd/compute.py:53` 额外调用 `block_db_access` 禁止计算进程直连数据库。完整进程拓扑见[部署与运行契约](../../operations/deployment-and-runtime.md)。

## 6. 调用树与协议边界

```text
POST /servers -> nova/api/openstack/compute/servers.py:453 create(req, body)
  ├─ [api] nova/compute/api.py:1584 create(context, ...)
  ├─ [conductor] nova/conductor/rpcapi.py:358 schedule_and_build_instances(...) -> cast
  ├─ [scheduler] nova/scheduler/rpcapi.py:123 select_destinations(ctxt, spec_obj, instance_uuids) -> call
  ├─ [placement] nova/api/openstack/placement/handlers/allocation_candidate.py:155 list_allocation_candidates(req)
  └─ [compute] nova/compute/rpcapi.py:1108 build_and_run_instance(...) -> cast
```

```mermaid
graph LR
    A["计算接口"] --> B["编排远程过程调用"]
    B --> C["调度远程过程调用"]
    C --> D["放置候选查询"]
    C --> E["计算远程过程调用"]
    B --> F["单元远程过程调用"]
    E --> G["数据库持久化"]
```

远程过程调用的异常经 `NovaException.code` 传递，事件通知受白名单约束（`nova/rpc.py:250,387-388`）；逐项错误翻译见[错误码字典](../error-codes.md)，消息通道见[消息中间件下游契约](../../integrations/downstream/rabbitmq.md)。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增远程过程调用方法：在对应 `rpcapi.py` 增加方法 → 在管理器上提供同名实现 → 同步本页第 4 节与[入向接口契约全集](../api-reference.md)；若涉及跨进程对象，需升对象版本。
2. 修改 placement 处理器：改动 `nova/api/openstack/placement/handlers/<具体模块>.py` 的公开函数后，核对[放置服务下游契约](../../integrations/downstream/placement.md)的请求字典键，并更新调度侧候选查询调用。
3. 新增元数据项：在 `nova/api/metadata/base.py:109` 的路由分支中登记，同时确认兼容风格与开放栈风格两条路径均可达。
4. 增删命令行入口：改 `setup.cfg:49-74` 后核对 `nova/cmd/common.py:38` 的参数解析与[部署与运行契约](../../operations/deployment-and-runtime.md)的进程表。
5. 验证命令：执行 `python -m pytest nova/tests/unit/test_rpc.py -q` 与 `python -m pytest nova/tests/functional/api/openstack/placement -q`，覆盖消息序列化与放置接口两条链路。
