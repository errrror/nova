---
kind: panorama
scope: architecture-index
status: draft
origin: generated
source_paths: [setup.cfg, nova/service.py, nova/compute/manager.py, nova/scheduler/manager.py, nova/db/sqlalchemy/api.py, nova/objects/base.py, nova/cmd/manage.py]
symbols: [SERVICE_MANAGERS, ComputeManager, SchedulerManager, NovaObject, main]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md, architecture/api-service.md, architecture/async-job-worker.md, architecture/core-engine.md, architecture/data-and-adapter.md, architecture/ui-and-cli.md]
---

# 组件架构总表（多态组件 + Tier 3 归档）

按框架选型把 Nova 的模块归入 5 种原型（Archetype）：API 服务、定时/异步 Worker、核心引擎、数据与传输底座、UI/CLI。本页同时承担「源码目录零遗漏」对账职责：全部顶层与二级源码目录均在本表或 Tier 3 轻量工具表中落位。分层红线见[系统架构](../overview/system-architecture.md)，依赖边见[模块依赖矩阵](module-dep-matrix.md)。

## 1. 多态组件注册表

| 组件标识 | 框架原型 | 核心源码路径（`路径:行号`） | 入口符号 | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `openstack-api` | API 服务 | `nova/api/openstack/compute/routes.py:20-95`、`nova/service.py:292` | `WSGIService` (`nova/service.py:292`)、`APIRouterV21` (`nova/api/openstack/compute/routes.py:21`) | Client / novaclient | compute_api、policy、Keystone | [api-service.md](api-service.md) |
| `metadata-api` | API 服务 | `nova/api/metadata/`、`setup.cfg:51` | `nova-api-metadata` (`setup.cfg:51`) | 云主机内部 169.254.169.254 | nova-api、Neutron | [api-service.md](api-service.md) |
| `placement-api` | API 服务 | `nova/api/openstack/placement/handlers/`、`setup.cfg:72` | `init_application` (`setup.cfg:72`) | scheduler reportclient | MySQL（placement DB） | [api-service.md](api-service.md)、[placement 契约](../integrations/downstream/placement.md) |
| `conductor` | 定时/异步 Worker | `nova/conductor/api.py:81`、`nova/conductor/manager.py` | `ComputeTaskAPI` (`nova/conductor/api.py:81`) | API、compute（OVO indirection） | MySQL、RabbitMQ | [async-job-worker.md](async-job-worker.md) |
| `cells-v1` | 定时/异步 Worker | `nova/cells/manager.py:184` | `CellsManager.build_instances` (`:184`) | API 上层 cell | 下层 cell MQ/DB | [async-job-worker.md](async-job-worker.md)、[cells 契约](../integrations/downstream/cells.md) |
| `periodic-core` | 定时/异步 Worker | `nova/service.py:194,273`、`nova/manager.py` | `Service.periodic_tasks` (`nova/service.py:273`) | 系统定时器 | 各 Manager 周期方法 | [async-job-worker.md](async-job-worker.md) |
| `compute-engine` | 核心引擎 | `nova/compute/api.py:1584`、`nova/compute/manager.py:1702` | `create` / `build_and_run_instance` | API、conductor | virt driver、Neutron/Cinder/Glance | [core-engine.md](core-engine.md) |
| `scheduler-engine` | 核心引擎 | `nova/scheduler/manager.py:105`、`nova/scheduler/filter_scheduler.py:46` | `select_destinations` | conductor | Placement、host state | [core-engine.md](core-engine.md)、[scheduling](../business/scheduling.md) |
| `virt-driver` | 核心引擎 | `nova/virt/driver.py`、`nova/virt/libvirt/driver.py` | `ComputeDriver.spawn` | compute-engine | hypervisor / rootwrap | [core-engine.md](core-engine.md) |
| `data-ovo` | 数据与底座 | `nova/objects/base.py:84`、`nova/objects/instance.py:109` | `NovaObject` / `NovaObjectSerializer` (`:184`) | 全服务 | conductor indirection | [data-and-adapter.md](data-and-adapter.md) |
| `data-sql` | 数据与底座 | `nova/db/sqlalchemy/api.py:1778`、`nova/db/sqlalchemy/models.py` | `instance_create` (`:1778`) | conductor / OVO | MySQL | [data-and-adapter.md](data-and-adapter.md)、[mysql 契约](../integrations/downstream/mysql.md) |
| `mgmt-cli` | UI/CLI | `setup.cfg:49-70`、`nova/cmd/manage.py` | `main` (`nova/cmd/manage.py`) | 运维人员 | 全服务 RPC/DB | [ui-and-cli.md](ui-and-cli.md) |

## 2. Tier 3 轻量工具与支撑模块归档

> 以下模块功能单一、无独立进程，按「轻量工具」归档，不单设组件页；各自源码目录仍 100% 映射。

| 源码目录 | 角色 | 归档位置 | 说明 |
|---|---|---|---|
| `nova/common/` | 共享配置辅助 | [配置手册](../contracts/configuration.md) | `set_middleware_defaults`（`setup.cfg:34` 默认值入口） |
| `nova/conf/`（50+ 文件） | 配置组定义 | [配置手册](../contracts/configuration.md) | `nova/conf/opts.py:42` `list_opts()` 动态聚合 |
| `nova/policies/`（75 文件） | 策略规则定义 | [API 参考](../contracts/api-reference.md) | `setup.cfg:39-44` `oslo.policy.policies` 入口聚合 |
| `nova/notifications/` | 版本化通知定义 | [RabbitMQ 契约](../integrations/downstream/rabbitmq.md) | 与 `nova/rpc.py:213` versioned notifier 配套 |
| `nova/servicegroup/` | 服务存活探测 | [异步 Worker](async-job-worker.md) | `nova/service.py:186` `servicegroup_api.join` |
| `nova/console/`、`nova/consoleauth/` | 控制台代理与令牌 | [异步 Worker](async-job-worker.md) | `SERVICE_MANAGERS` 中的 `nova-console`/`nova-consoleauth` |
| `nova/vnc/`、`setup.cfg:62,67-70` | VNC/serial/spice 代理 | [UI/CLI](ui-and-cli.md) | `nova-novncproxy` 等代理二进制 |
| `nova/network/`（neutronv2） | 网络封装 | [Neutron 契约](../integrations/downstream/neutron.md) | `nova/network/neutronv2/api.py:357` 端口组装 |
| `nova/image/` | 镜像封装 | [Glance 契约](../integrations/downstream/glance.md) | `nova/image/glance.py:646` 字典转换 |
| `nova/volume/` | 卷封装 | [Cinder 契约](../integrations/downstream/cinder.md) | `nova/volume/cinder.py:309` API 类 |
| `nova/pci/`、`nova/ipv6/`、`nova/keymgr/`、`nova/hacking/` | 专用辅助与校验 | [认知边界](../operations/boundary.md) | SR-IOV PCI、IPv6 后端、密钥管理、代码规范钩子 |
| `nova/CA/` | 历史证书脚本 | [历史陷阱](../operations/pitfalls-and-adr.md) | 存量证书生成资产，非运行主链 |
| `nova/locale/` | 翻译目录 | [认知边界](../operations/boundary.md) | Babel 生成的 `.pot`/`.po`，非手写知识 |
| `nova/tests/`（696 文件） | 单元/功能测试 | [构建与单测](../operations/dev-and-test.md) | 测试映射表权威来源 |
| 根级 `nova/*.py`（`service.py`/`rpc.py`/`wsgi.py`/`quota.py`/`policy.py` 等） | 共享框架与横切 | [系统架构](../overview/system-architecture.md) / [核心引擎](core-engine.md) | 按职责分别归入横切与核心引擎页 |
| `api-guide/`、`api-ref/`、`placement-api-ref/`、`doc/`、`releasenotes/`、`etc/`、`tools/`、`gate/`、`devstack/`、`contrib/`、`plugins/` | 文档/配置样例/部署脚本 | [认知边界](../operations/boundary.md) / [部署与运行时](../operations/deployment-and-runtime.md) | 非 Python 运行主链，作为外部权威与部署资产登记 |

## 3. 组件与源码目录对账结论

- 顶层源码目录映射：**全部覆盖**，`nova/` 下 29 个子目录与根级模块均已在上表或 Tier 3 表落位。
- 二级重点目录：`nova/api/{openstack,metadata,ec2,validation}`、`nova/virt/{libvirt,hyperv,vmware,xenapi,ironic,...}`、`nova/db/sqlalchemy/*`、`nova/scheduler/{filters,weights}`、`nova/objects/*` 均在对应组件页或下游契约页展开。
- 未映射源码目录数：**0**。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增一级源码目录：先在 §1 或 §2 登记，再判断是否需要新组件页，最后更新[模块依赖矩阵](module-dep-matrix.md)与根 [INDEX](../INDEX.md)。
2. 组件原型变更（如某 Worker 改成 WSGI 服务）：同步 [系统架构](../overview/system-architecture.md) 装配树、[调用链全景](../overview/callchain-panorama.md) 线程边界。
3. 调整 stevedore 入口点（`setup.cfg:76-88`）：联动 [`business/scheduling.md`](../business/scheduling.md) 驱动清单与 [部署页](../operations/deployment-and-runtime.md)。
