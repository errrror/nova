---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [nova/conf/opts.py, nova/conf/api.py, nova/conf/paths.py, nova/conf/compute.py, nova/conf/database.py, nova/conf/glance.py, nova/conf/cinder.py, nova/conf/neutron.py, nova/conf/placement.py, nova/conf/cells.py, nova/conf/scheduler.py, nova/conf/notifications.py, nova/conf/libvirt.py, nova/conf/quota.py, nova/conf/workarounds.py, nova/config.py, nova/common/config.py, nova/api/openstack/wsgi_app.py, setup.cfg, etc/nova/api-paste.ini]
symbols: [list_opts, _import_modules, set_middleware_defaults, parse_args, auth_strategy, state_path, notification_format, CONF]
upstream: [INDEX.md, overview/system-architecture.md, architecture/api-service.md]
downstream: [operations/deployment-and-runtime.md, contracts/api-reference.md]
---

# 配置项、环境变量与动态开关全集

本页归档 Nova 全部配置分组的发现机制、覆盖优先级与关键项。`nova/conf/opts.py:42` 的 `list_opts()` 通过 `nova/conf/opts.py:61` 的 `_import_modules` 动态导入 `nova.conf` 下的模块（`:64` 的 `importlib.import_module`），因此新增配置模块无需手工登记总表。`nova/config.py:33` 的 `parse_args` 是所有二进制的统一解析入口。部署时的进程装配见[部署与运行契约](../operations/deployment-and-runtime.md)。

## 1. 配置覆盖优先级链

`命令行参数` > `nova.conf 显式配置项` > `配置文件默认值` > `代码内代码默认值`，解析入口为 `nova/config.py:49` 的 `CONF(argv[1:], project='nova', ...)`。解析前先执行两步全局默认注入：`nova/config.py:44` 的 `rpc.set_defaults(control_exchange='nova')` 固定消息交换机名，`nova/config.py:47` 调用 `nova/common/config.py:18` 的 `set_middleware_defaults()` 补齐管道中间件默认值。随后按开关初始化：`nova/config.py:55` 的 `rpc.init(CONF)` 建立消息通道，`nova/config.py:58` 的 `sqlalchemy_api.configure(CONF)` 建立数据库连接。

| 阶段 | 精确动作 | 源码锚点 |
|---|---|---|
| 选项注册 | `list_opts()` 动态发现全部配置模块并交给 `oslo.config` | `nova/conf/opts.py:42-64`；`setup.cfg:30-31` |
| 默认注入 | 设置控制交换机与中间件默认值 | `nova/config.py:44,47`；`nova/common/config.py:18` |
| 文件解析 | 读取 `api-paste.ini` 与 `nova.conf` | `nova/api/openstack/wsgi_app.py:29,38-40` |
| 运行时初始化 | 建立消息通道与数据库连接 | `nova/config.py:55,58` |

`setup.cfg:30-44` 还声明了 `oslo.config.opts.defaults`、`oslo.policy.enforcer` 与 `oslo.policy.policies` 三组入口点，使外部工具能枚举本仓配置与策略，而不必导入业务代码。理解覆盖链时还要注意两类隐式默认值：一是 `nova/conf/api.py:25-27` 的 `auth_strategy` 写死为 `keystone` 且仅接受两个枚举值，运行期改成其它字符串会在配置解析阶段直接失败；二是 `nova/conf/notifications.py:66` 的 `notification_format` 默认取 `both`，意味着同一事件可能同时走旧式与版本化两条通道。智能体修改任何配置默认值前，必须同时检查该值是否被 `nova/config.py:44,47` 的默认注入覆盖，以及是否影响部署侧配置文件生成，避免代码默认值与实际生效值不一致。配置项的读取锚点统一落在 `nova/conf/` 对应模块，禁止在业务模块里直接读环境变量替代配置组。

## 2. 配置模块全集与动态发现机制

`nova/conf/` 目录含 50 个文件（含 `__init__.py` 与 `opts.py`），实际配置分组约 48 个，全部由 `nova/conf/opts.py:42` 统一暴露。

| 领域 | 代表模块 | 关键配置键与默认值 | 源码锚点 |
|---|---|---|---|
| 接口与鉴权 | `api.py` | `auth_strategy` 默认 `keystone`，可选 `noauth2`；`use_forwarded_for` 默认关闭 | `nova/conf/api.py:25,35` |
| 路径与工作目录 | `paths.py` | `state_path`、`pybasedir`、`bindir`，均以 `cfg.StrOpt` 定义 | `nova/conf/paths.py:24,43,58` |
| 计算引擎 | `compute.py` | `compute_driver`、`allow_resize_to_same_host`、`max_local_block_devices` | `nova/conf/compute.py:33,46,108` |
| 数据库 | `database.py` | `connection`、`slave_connection`、`max_pool_size`、`idle_timeout` | `nova/conf/database.py:54,60,66,71` |
| 镜像 | `glance.py` | `api_servers`、`num_retries`、`verify_glance_signatures` | `nova/conf/glance.py:28,39,63` |
| 块存储 | `cinder.py` | `catalog_info`、`endpoint_template`、`cross_az_attach` | `nova/conf/cinder.py:25,43,82` |
| 网络 | `neutron.py` | `region_name`、`default_floating_pool`、`metadata_proxy_shared_secret` | `nova/conf/neutron.py:40,61,94` |
| 放置 | `placement.py` | `os_region_name`、`os_interface` | `nova/conf/placement.py:22,31` |
| 单元 | `cells.py` | `enable`、`call_timeout`、`cell_type`、`reserve_percent` | `nova/conf/cells.py:32,96,138,113` |
| 调度 | `scheduler.py` | `host_manager`、`driver`、`max_attempts`、`host_subset_size` | `nova/conf/scheduler.py:23,35,91,132` |
| 通知 | `notifications.py` | `notification_format` 默认 `both`，事件类型清单默认 `versioned_notifications` | `nova/conf/notifications.py:66,105` |
| 虚拟化 | `libvirt.py` | `virt_type`、`connection_uri`、`inject_password` | `nova/conf/libvirt.py:103,124,141` |
| 配额 | `quota.py` | `instances`、`cores`、`ram`、`floating_ips` | `nova/conf/quota.py:28,41,54,67` |
| 兼容开关 | `workarounds.py` | 若干 `cfg.BoolOpt` 形式的规避开关 | `nova/conf/workarounds.py:45,67,94,128` |

其余配置模块（如 `availability_zone.py`、`cache.py`、`configdrive.py`、`console.py`、`crypto.py`、`ephemeral_storage.py`、`hyperv.py`、`ironic.py`、`key_manager.py`、`mks.py`、`netconf.py`、`network.py`、`novnc.py`、`pci.py`、`rdp.py`、`remote_debug.py`、`serial_console.py`、`service.py`、`servicegroup.py`、`service_token.py`、`spice.py`、`upgrade_levels.py`、`vendordata.py`、`vmware.py`、`vnc.py`、`wsgi.py`、`xenserver.py`、`xvp.py`）遵循同一注册模式：一个文件一个配置组。配置样例不来自 `etc/nova/nova.conf.sample`（本仓无此文件），而由 `etc/nova/nova-config-generator.conf` 与 `etc/nova/README-nova.conf.txt` 描述生成方式。

## 3. 环境变量与运行时开关

| 环境变量或开关 | 类型与默认值 | 读取位置 | 控制行为与边界影响 |
|---|---|---|---|
| `OS_NOVA_CONFIG_DIR` | `str`，默认 `/etc/nova` | `nova/api/openstack/wsgi_app.py:38` | 指向 `api-paste.ini` 与 `nova.conf` 所在目录 |
| `OS_ROLES` | `str`，无默认值 | `nova/cmd/policy_check.py:43` | 策略检查命令行工具的默认角色 |
| `OS_USER_ID` | `str`，无默认值 | `nova/cmd/policy_check.py:48` | 策略检查命令行工具的默认用户 |
| `OS_TENANT_ID` | `str`，无默认值 | `nova/cmd/policy_check.py:53` | 策略检查命令行工具的默认租户 |
| `NETWORK_ID` | `str`，无默认值 | `nova/cmd/dhcpbridge.py:130` | 桥接命令行工具必须提供的网络标识 |
| `control_exchange` | `str`，默认 `nova` | `nova/config.py:44` | 消息中间件的控制交换机名，改动需两端一致 |

`auth_strategy` 是接口层最关键的策略开关：`nova/conf/api.py:25-27` 允许 `keystone` 与 `noauth2`，`nova/api/auth.py:54` 据此从管道配置中选取中间件序列。启用 `noauth2` 后由 `InjectContext` 写固定上下文，跳过外部身份校验，仅适用于受控测试环境。

## 4. 管道过滤器与动态插件边界

`etc/nova/api-paste.ini:39-66` 定义标准过滤器链：`request_id`、`request_log`、`compute_req_id`、`faultwrap`、`noauth2`、`osprofiler`、`sizelimit`、`http_proxy_to_wsgi`、`legacy_v2_compatible`。过滤器顺序决定上下文与错误包装的生效时机，改动时须同步核对[接口服务架构](../architecture/api-service.md)。

| 动态机制 | 发现方式 | 源码锚点 | 注意事项 |
|---|---|---|---|
| 配置选项发现 | `importlib.import_module("nova.conf." + modname)` | `nova/conf/opts.py:61-64` | 新增模块文件名必须以点分名可被导入 |
| 调度驱动 | `setup.cfg` 插件入口点 | `setup.cfg:84-88` | 可选 `filter_scheduler`、`caching_scheduler`、`chance_scheduler`、`fake_scheduler` |
| 宿主机管理器 | `setup.cfg` 插件入口点 | `setup.cfg:80-82` | 可选 `host_manager` 与 `ironic_host_manager` |
| 网际协议版本后端 | `setup.cfg` 插件入口点 | `setup.cfg:76-78` | 可选 `rfc2462` 与 `account_identifier` |
| 厂商数据驱动 | 按配置字符串导入类 | `nova/api/metadata/base.py:200-202` | 配置值必须是可导入的类路径 |

`nova/conf/workarounds.py` 的规避开关全部以布尔项出现，对应历史缺陷的临时绕行；关闭或开启前必须回读对应源码分支，边界清单见[高危修改清单](../operations/pitfalls-and-adr.md)。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增配置组：在 `nova/conf/` 新建模块并用 `cfg.Opt` 声明 → 由 `nova/conf/opts.py:42` 自动发现 → 同步本页第 2 节与[部署与运行契约](../operations/deployment-and-runtime.md)的样例说明。
2. 修改配置默认值：确认 `nova/config.py:44,47` 的默认注入不会覆盖该值 → 更新 `etc/nova/README-nova.conf.txt` 的生成说明与[接口契约全集](api-reference.md)相关鉴权描述。
3. 调整管道过滤器：改 `etc/nova/api-paste.ini:39-66` 顺序后，核对 `nova/api/openstack/wsgi_app.py:32` 的装载与[接口服务架构](../architecture/api-service.md)的洋葱链。
4. 新增环境变量：必须同时补本页第 3 节与[认知边界文档](../operations/boundary.md)的运行期注入表，禁止在业务代码里硬编码地址或密钥。
5. 验证命令：执行 `python -m pytest nova/tests/unit/test_conf.py -q` 与 `python -m pytest nova/tests/unit/network/test_config.py -q`，覆盖配置解析与配置组声明两条链路。
