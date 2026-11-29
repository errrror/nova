# Nova · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。本次基准：`chore/wally-init-20261129-c62750` @ `92851c2895d3f722b113d23e827f49e13e14115f`；本次无受保护人工页。
> 4. **外部权威页**：§5 列出的 SOP/外部权威页仅在本表登记链接，不复制正文、不强制改写为 codewiki 模板，也不计入 `.wiki-meta.json` 的 `pageOrder`。

Nova 是 OpenStack 的计算编排中枢（Python，oslo 生态）：以无状态 WSGI API 为入口、RabbitMQ 为服务总线、版本化对象（OVO）为跨进程契约，把 REST/RPC 请求编排成 libvirt 等 hypervisor 操作。核心输入输出是 `RequestSpec → Destination → Instance` 三段式；在 OpenStack 全局中承担「计算资源调度与生命周期编排」角色。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游**（高频编排需求） | [参数组装与字段映射](integrations/topology-and-mapping.md) → [Neutron 下游契约](integrations/downstream/neutron.md) → [入向接口参考](contracts/api-reference.md) |
| **新增/修改本仓对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [API 服务组件](architecture/api-service.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游接口 / 修改下游返回解析** | [上下游集成总览](integrations/index.md) → `integrations/downstream/<目标>.md` → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转逻辑** | [业务流程总表](business/index.md) → [实例生命周期](business/instance-lifecycle.md) → [核心数据模型](business/domain-models/index.md) |
| **新增/修改定时任务或后台异步队列** | [异步 Worker 组件](architecture/async-job-worker.md) → [配置与开关手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **理解某个术语到底对应哪个类/字段** | [领域术语映射表](overview/glossary.md) → [领域模型总表](business/domain-models/index.md) → 对应实体页 |
| **仅想知道系统长什么样（快速全景）** | [系统技术架构](overview/system-architecture.md) → [业务架构全景](overview/business-architecture.md) → [组件总表](architecture/index.md) |

---

## 2. 源码目录 / 核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

> 当用户直接指定修改某个源码目录或文件时，由此表 O(1) 反查对应知识文档：

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `nova/api/openstack/compute/`、`nova/api/metadata/`、`nova/api/openstack/placement/` | `API Service` | [API 服务](architecture/api-service.md) | [接口参考](contracts/api-reference.md) |
| `nova/api/auth.py`、`nova/api/openstack/wsgi.py` | `Middleware / 鉴权` | [API 服务](architecture/api-service.md) | [Keystone 契约](integrations/downstream/keystone.md) |
| `nova/compute/api.py`、`nova/compute/manager.py`、`nova/compute/rpcapi.py` | `Core Engine` | [核心引擎](architecture/core-engine.md) | [实例生命周期](business/instance-lifecycle.md) |
| `nova/conductor/`、`nova/service.py`、`nova/cells/` | `Async/Cron Worker` | [异步 Worker](architecture/async-job-worker.md) | [Cells 契约](integrations/downstream/cells.md) |
| `nova/scheduler/`、`setup.cfg` 调度入口点 | `Core Engine / 调度` | [核心引擎](architecture/core-engine.md) | [调度流程](business/scheduling.md) |
| `nova/virt/`（libvirt/hyperv/vmware/ironic 等） | `Core Engine / 驱动` | [核心引擎](architecture/core-engine.md) | [高危雷区](operations/pitfalls-and-adr.md) |
| `nova/objects/`、`nova/db/sqlalchemy/` | `DAO / 版本化对象` | [数据与底座](architecture/data-and-adapter.md) | [MySQL 契约](integrations/downstream/mysql.md) |
| `nova/image/glance.py` | `Downstream Wrapper` | [Glance 契约](integrations/downstream/glance.md) | [参数组装映射](integrations/topology-and-mapping.md) |
| `nova/volume/cinder.py` | `Downstream Wrapper` | [Cinder 契约](integrations/downstream/cinder.md) | [参数组装映射](integrations/topology-and-mapping.md) |
| `nova/network/neutronv2/api.py` | `Downstream Wrapper` | [Neutron 契约](integrations/downstream/neutron.md) | [参数组装映射](integrations/topology-and-mapping.md) |
| `nova/scheduler/client/report.py`、`nova/api/openstack/placement/handlers/` | `Downstream Wrapper` | [Placement 契约](integrations/downstream/placement.md) | [调度流程](business/scheduling.md) |
| `nova/rpc.py`、`nova/notifications/` | `传输底座 / RPC` | [RabbitMQ 契约](integrations/downstream/rabbitmq.md) | [调用链全景](overview/callchain-panorama.md) |
| `nova/quota.py` | `业务规则 / 配额` | [业务架构](overview/business-architecture.md) | [配置手册](contracts/configuration.md) |
| `nova/conf/`、`nova/common/config.py`、`etc/nova/` | `配置` | [配置手册](contracts/configuration.md) | [部署与运行时](operations/deployment-and-runtime.md) |
| `nova/policies/`、`nova/exception.py` | `策略 / 错误` | [错误码字典](contracts/error-codes.md) | [接口参考](contracts/api-reference.md) |
| `nova/cmd/`（21 个二进制） | `UI/CLI` | [UI/CLI 组件](architecture/ui-and-cli.md) | [部署与运行时](operations/deployment-and-runtime.md) |
| `nova/tests/`（696 文件）、`tox.ini` | `验证` | [构建与单测](operations/dev-and-test.md) | [排障 Runbook](operations/runbook-and-observability.md) |
| `nova/CA/`、`nova/locale/`、`nova/pci/`、`nova/ipv6/`、`nova/keymgr/`、`nova/hacking/` | `Tier 3 轻量工具` | [组件总表](architecture/index.md) | [认知边界](operations/boundary.md) |
| `api-guide/`、`api-ref/`、`placement-api-ref/`、`doc/`、`releasenotes/`、`etc/`、`tools/`、`gate/`、`devstack/`、`contrib/`、`plugins/` | 文档/配置样例/部署资产 | [认知边界](operations/boundary.md) | [部署与运行时](operations/deployment-and-runtime.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 文档 |
|---|---|---|---|---|
| `openstack-api` | `API Service` | `nova/api/openstack/compute/` | `WSGIService` (`nova/service.py:292`) | [api-service.md](architecture/api-service.md) |
| `metadata-api` | `API Service` | `nova/api/metadata/` | `nova-api-metadata` (`setup.cfg:51`) | [api-service.md](architecture/api-service.md) |
| `placement-api` | `API Service` | `nova/api/openstack/placement/handlers/` | `init_application` (`setup.cfg:72`) | [api-service.md](architecture/api-service.md) |
| `conductor` | `Async/Cron Worker` | `nova/conductor/` | `ComputeTaskAPI` (`nova/conductor/api.py:81`) | [async-job-worker.md](architecture/async-job-worker.md) |
| `cells-v1` | `Async/Cron Worker` | `nova/cells/` | `CellsManager.build_instances` (`nova/cells/manager.py:184`) | [async-job-worker.md](architecture/async-job-worker.md) |
| `compute-engine` | `Core Engine` | `nova/compute/` | `build_and_run_instance` (`nova/compute/manager.py:1702`) | [core-engine.md](architecture/core-engine.md) |
| `scheduler-engine` | `Core Engine` | `nova/scheduler/` | `select_destinations` (`nova/scheduler/manager.py:105`) | [core-engine.md](architecture/core-engine.md) |
| `virt-driver` | `Core Engine` | `nova/virt/` | `ComputeDriver.spawn` (`nova/virt/libvirt/driver.py`) | [core-engine.md](architecture/core-engine.md) |
| `data-ovo` | `DAO` | `nova/objects/` | `NovaObject` (`nova/objects/base.py:84`) | [data-and-adapter.md](architecture/data-and-adapter.md) |
| `data-sql` | `DAO` | `nova/db/sqlalchemy/` | `instance_create` (`nova/db/sqlalchemy/api.py:1778`) | [data-and-adapter.md](architecture/data-and-adapter.md) |
| `mgmt-cli` | `UI/CLI` | `nova/cmd/` | `main` (`nova/cmd/manage.py`) | [ui-and-cli.md](architecture/ui-and-cli.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [入向接口参考](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [核心领域与数据模型](business/domain-models/index.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

---

## 5. 外部权威 / SOP 专用页（仅链接，不改写、不计入 pageOrder）

> 以下页面由 `wally-init` / 项目 SOP 维护，属于外部引用或占位模板，含模板占位符属预期；本知识库不复制正文、不自动改写为 codewiki 模板，也不将其纳入 `.wiki-meta.json` 的 `pageOrder`。

| 页面 | 性质 | 用途 |
|---|---|---|
| [`apis/index.md`](apis/index.md) | SOP API 索引模板 | 外部维护的 API 索引骨架（含模板占位符），正式契约以 [contracts/api-reference.md](contracts/api-reference.md) 为准 |
| [`apis/_template.md`](apis/_template.md) | SOP 单接口契约模板 | 供人工填写单接口契约 |
| [`sqls/README.md`](sqls/README.md) | SOP SQL 权威入口 | SQL 相关权威资料入口 |
| [`unittest/unittest.md`](unittest/unittest.md) | SOP 单测说明 | 项目单测规范入口 |
| [`integration_test/integration_test.md`](integration_test/integration_test.md) | SOP 集成测试说明 | 项目集成测试规范入口 |
| [`devops/env.md`](devops/env.md) | SOP 环境说明 | 开发环境与配置说明入口 |
| [`devops/test-env-deploy.md`](devops/test-env-deploy.md) | SOP 测试环境部署说明 | 测试环境部署规范入口 |
