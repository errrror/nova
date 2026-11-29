---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [setup.cfg, nova/service.py, nova/cmd/api.py, nova/cmd/compute.py, nova/cmd/common.py, nova/wsgi.py, nova/conf/paths.py, etc/nova/api-paste.ini, etc/nova/rootwrap.conf, etc/nova/rootwrap.d, nova/common/config.py]
symbols: [Service, WSGIService, serve, main, load_app, block_db_access, state_path, SERVICE_MANAGERS]
upstream: [INDEX.md, contracts/configuration.md, architecture/api-service.md]
downstream: [operations/runbook-and-observability.md, operations/boundary.md]
---

# 部署产物、进程拓扑与持久化目录契约

本页描述本仓能核实的打包产物与运行期进程形态，不虚构镜像或编排清单。`setup.cfg:49-74` 声明 21 个常驻二进制与 3 个外部应用工厂，`nova/service.py:98` 的 `Service` 与 `:292` 的 `WSGIService` 是两类进程的装配核心。配置发现与解析规则见[配置全集](../contracts/configuration.md)，运行期排障见[可观测性与故障定位](runbook-and-observability.md)。

## 1. 构建资产与包产物清单

| 构建文件 | 产物 | 关键约束 | 源码锚点 |
|---|---|---|---|
| `setup.cfg` | 分发包元数据、`console_scripts`、`wsgi_scripts`、`oslo.config.opts` 入口点 | 由包管理器生成可执行命令，不承载业务逻辑 | `setup.cfg:30-44,49-74` |
| `requirements.txt` | 运行依赖清单 | 新增运行依赖必须先在此声明 | `requirements.txt` |
| `test-requirements.txt` | 测试依赖清单 | 由 `tox.ini:18` 安装 | `test-requirements.txt` |
| `etc/nova/api-paste.ini` | 接口管道定义 | 定义复合应用、过滤器与应用工厂 | `etc/nova/api-paste.ini:4-18,39-86` |
| `etc/nova/rootwrap.conf`、 `etc/nova/rootwrap.d/` | 特权命令白名单配置 | 由 `nova-rootwrap` 在两个命令行入口中读取 | `setup.cfg:64-65`；`etc/nova/rootwrap.conf` |
| `etc/nova/nova-config-generator.conf` | 配置样例生成规则 | 本仓没有 `etc/nova/nova.conf.sample`，样例由此生成 | `etc/nova/nova-config-generator.conf` |
| `etc/nova/logging_sample.conf` | 日志配置样例 | 供部署时复制调整 | `etc/nova/logging_sample.conf` |

本仓不包含镜像构建文件或部署编排清单，部署 manifests 与凭据均在仓外；相关边界见[认知边界文档](boundary.md)。

## 2. 进程拓扑与二进制装配

```mermaid
graph TB
    A["启动器 ProcessLauncher"] --> B["nova-api 常驻服务"]
    A --> C["nova-compute 常驻服务"]
    A --> D["nova-scheduler 常驻服务"]
    A --> E["nova-conductor 常驻服务"]
    B --> F["WSGIService 装载管道"]
    C --> G["Service 装配计算管理器"]
    D --> G
    E --> G
    G --> H["持久化与消息通道"]
```

| 二进制 | 入口符号 | 进程类型 | 源码锚点 |
|---|---|---|---|
| `nova-api` | `nova.cmd.api:main` | 常驻接口服务，遍历启用接口 | `setup.cfg:50`；`nova/cmd/api.py:39,54` |
| `nova-api-metadata` | `nova.cmd.api_metadata:main` | 常驻元数据服务 | `setup.cfg:51` |
| `nova-api-os-compute` | `nova.cmd.api_os_compute:main` | 常驻计算接口服务 | `setup.cfg:52` |
| `nova-compute` | `nova.cmd.compute:main` | 常驻计算节点服务 | `setup.cfg:54`；`nova/cmd/compute.py:53` |
| `nova-conductor` | `nova.cmd.conductor:main` | 常驻编排服务 | `setup.cfg:55` |
| `nova-scheduler` | `nova.cmd.scheduler:main` | 常驻调度服务 | `setup.cfg:66` |
| `nova-cells` | `nova.cmd.cells:main` | 常驻单元服务 | `setup.cfg:53` |
| `nova-manage` | `nova.cmd.manage:main` | 一次性运维命令 | `setup.cfg:60` |
| `nova-status` | `nova.cmd.status:main` | 一次性健康检查命令 | `setup.cfg:69` |
| `nova-placement-api` | `nova.api.openstack.placement.wsgi:init_application` | 外部应用工厂 | `setup.cfg:72` |
| `nova-api-wsgi` | `nova.api.openstack.compute.wsgi:init_application` | 外部应用工厂 | `setup.cfg:73` |
| `nova-metadata-wsgi` | `nova.api.metadata.wsgi:init_application` | 外部应用工厂 | `setup.cfg:74` |

`nova/cmd/api.py:54` 的循环遍历 `CONF.enabled_apis`，对每个接口名构造 `WSGIService` 并以 `launcher.launch_service(server, workers=...)` 启动（`nova/cmd/api.py:58`）；`nova/service.py:425` 的 `serve(server, workers=None)` 是唯一的启动器封装，禁止在同一进程重复调用。`nova/service.py:54` 的 `SERVICE_MANAGERS` 把二进制名映射到管理器类，新增服务必须先登记该表，否则管理器查表为空。

## 3. 配置装载与持久化路径契约

| 路径或配置项 | 来源 | 作用 | 源码锚点 |
|---|---|---|---|
| `/etc/nova/api-paste.ini` | `OS_NOVA_CONFIG_DIR` 环境变量 | WSGI 管道与过滤器定义 | `nova/api/openstack/wsgi_app.py:29,38-40` |
| `/etc/nova/nova.conf` | `OS_NOVA_CONFIG_DIR` 环境变量 | 全部配置组的主配置文件 | `nova/api/openstack/wsgi_app.py:29` |
| `state_path` | `cfg.StrOpt('state_path')` | 运行时状态文件根目录，默认由代码给出 | `nova/conf/paths.py:58` |
| `pybasedir` / `bindir` | `cfg.StrOpt` | 代码根目录与脚本目录 | `nova/conf/paths.py:24,43` |
| `<state_path>/` 子目录 | 由 `state_path_def` 拼接 | 锁文件、实例目录等运行期文件的基准 | `nova/conf/paths.py:87-89` |
| WSGI 中间件默认值 | `oslo.config.opts.defaults` 入口点 | 部署时无需在 `nova.conf` 重复声明的中间件默认值 | `nova/common/config.py:18` (`set_middleware_defaults`)、`setup.cfg:33-34` |

`nova/api/openstack/wsgi_app.py:35` 的 `_get_config_files` 从环境变量取配置目录并拼接固定文件名；`_setup_service`（同文件 `:43`）负责把应用登记为服务记录。`nova/wsgi.py:465` 的 `Loader` 与 `:486` 的 `load_app` 是按 Paste 名称装载应用的统一入口。智能体编写涉及路径的逻辑时必须使用 `state_path_def` 拼接，禁止硬编码宿主机绝对路径。三类进程的目录诉求并不相同：接口服务只需要配置与日志目录，计算节点还需要可写的状态目录与虚拟机镜像缓存目录，编排与调度服务主要依赖数据库和消息通道。部署时若把 `state_path` 指向只读挂载，计算进程会在启动阶段的配置自检中失败，`nova/service.py:277-285` 的 `basic_config_check` 通过创建临时目录验证可写性，并在失败时直接退出进程。

## 4. 进程边界、特权与安全约束

| 边界类型 | 方向与协议 | 调用模块 | 安全与隔离约束 | 源码锚点 |
|---|---|---|---|---|
| 入向监听 | 各接口的 `*_listen` 与 `*_listen_port` | `WSGIService` 装配 | 由管道中的鉴权过滤器守门 | `nova/service.py:292`；`etc/nova/api-paste.ini:83-86` |
| 特权命令 | 本地子进程执行 | `nova-rootwrap` 与 `nova-rootwrap-daemon` | 命令白名单来自 `etc/nova/rootwrap.d/`，禁用任意 shell 串 | `setup.cfg:64-65` |
| 数据库访问 | 结构化查询语言连接 | 数据库配置组统一解析 | 计算进程禁止直连数据库 | `nova/cmd/compute.py:53`；`nova/cmd/common.py:38` |
| 消息通道 | 远程过程调用与通知 | `nova/config.py:55` 的 `rpc.init` | 控制交换机名固定为 `nova` | `nova/config.py:44,55` |
| 外部应用装载 | 外部服务器直接加载应用 | 三个 `wsgi_scripts` 工厂 | 不启动内置启动器，由宿主服务器管理生命周期 | `setup.cfg:72-74` |

`nova/cmd/compute.py:53` 调用 `block_db_access('nova-compute')`（定义在 `nova/cmd/common.py:38`），使计算进程只能经编排服务访问持久化数据；新增计算侧数据库直读会破坏该边界。容器与镜像相关产物不在本仓，相关声明见[认知边界文档](boundary.md)。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增二进制：在 `setup.cfg:49-74` 登记入口 → 若需心跳登记，在 `nova/service.py:54` 的 `SERVICE_MANAGERS` 增加映射 → 同步本页第 2 节与[入向接口契约全集](../contracts/api-reference.md)。
2. 修改管道定义：`etc/nova/api-paste.ini:39-86` 的过滤器顺序决定鉴权与错误包装时机，变更后核对 `nova/api/openstack/wsgi_app.py:29` 与[接口服务架构](../architecture/api-service.md)。
3. 调整文件路径：改动 `nova/conf/paths.py:58,87-89` 后，必须同步部署侧目录挂载说明，并避免在任何业务模块硬编码绝对路径。
4. 新增特权操作：必须把命令加入 `etc/nova/rootwrap.d/` 白名单，禁止绕过 `nova-rootwrap` 直接提权。
5. 验证命令：执行 `python -m pytest nova/tests/unit/test_service.py -q` 与 `python -m pytest nova/tests/unit/api/openstack -q`，覆盖服务装配与应用装载两条链路。
