---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [nova/objects/instance.py, nova/objects/request_spec.py, nova/objects/base.py, nova/compute/task_states.py, nova/compute/vm_states.py, nova/quota.py, nova/objects/resource_provider.py]
symbols: [Instance, RequestSpec, NovaObject, InstanceTaskState, VmState, DbQuotaDriver, ResourceProvider, Allocation]
upstream: [INDEX.md]
downstream: [business/domain-models/index.md, overview/business-architecture.md]
---

# 领域术语与代码符号精确映射表

消除「用户口语 / 运维术语」与 Nova 源码类名、字段名、状态枚举之间的命名鸿沟。Agent 拿到自然语言需求后，先在本表锁定精确符号，再按 `路径:行号` 直达源码核验字面实现（`status: draft` 页为源码提取草稿，修改前必须 `Read` 复核）。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/业务常见叫法（含别名/缩写） | 精确技术与业务定义 | 源码对应类 / 表 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 虚拟机 / 云主机 / 实例 / VM | 一次计算资源分配的最小业务单元；持久化记录于 `instances` 表，运行态由 `vm_state`+`task_state` 双维度描述 | `Instance` | `nova/objects/instance.py:109` (`Instance`) |
| 实例列表 / 批量查询 | `Instance` 的聚合对象，负责列表级 `get_all` 与条件过滤 | `InstanceList` | `nova/objects/instance.py:1207` (`InstanceList`) |
| 调度请求 / 调度规格 / spec | 封装创建实例所需的镜像、flavor、网络、约束，是 scheduler 与 conductor 之间的唯一契约 | `RequestSpec` | `nova/objects/request_spec.py:34` (`RequestSpec`) |
| 候选宿主机 / 调度结果 | scheduler 输出的 `(host, nodename, limits)` 三元组 | `Destination` | `nova/objects/request_spec.py:614` (`Destination`) |
| 规格 / 套餐 / flavor | vCPU/内存/磁盘/交换分区等资源模板，带 `extra_specs` 约束 | `Flavor` | `nova/objects/flavor.py:209` (`Flavor`) |
| 迁移单 / 迁移记录 | 记录 cold/live resize 的源宿主机、目标宿主机及状态 | `Migration` | `nova/objects/migration.py:34` (`Migration`) |
| 宿主机聚合 / 可用域分组 | 带 `availability_zone` 与 `metadata` 的宿主机逻辑分组，是调度过滤依据 | `Aggregate` | `nova/objects/aggregate.py:235` (`Aggregate`) |
| 服务实例 / 进程登记项 | `nova-compute`/scheduler/conductor 在 DB 中的心跳登记与版本记录 | `Service` | `nova/objects/service.py:121` (`Service`) |
| cell / 单元（cells v1） | 上层 API cell 与下层 compute cell 的分层边界，各自独立 RabbitMQ 与 DB | `CellMapping` | `nova/objects/cell_mapping.py:23` (`CellMapping`) |
| 版本化对象 / OVO | 跨 RPC 传输、自带版本兼容与 indirection（转发 conductor）能力的领域对象基类 | `NovaObject` | `nova/objects/base.py:84` (`NovaObject`) |
| 对象序列化器 | RPC 客户端/服务端对 OVO 的 `obj_to_primitive` / `obj_from_primitive` 转换器 | `NovaObjectSerializer` | `nova/objects/base.py:184` (`NovaObjectSerializer`) |
| 配额 / 限额 | 按项目统计与预留的资源上限，由驱动执行预留与回收 | `DbQuotaDriver` | `nova/quota.py:41` (`DbQuotaDriver`) |
| 可预留资源 / 绝对资源 / 计数资源 | 配额三型：可锁定预留计数、静态上限、实时 COUNT 资源 | `ReservableResource` / `AbsoluteResource` / `CountableResource` | `nova/quota.py:1318` / `nova/quota.py:1356` / `nova/quota.py:1361` |
| 资源提供者 / placement provider | placement 侧可分配资源（计算节点、共享存储池）的抽象实体 | `ResourceProvider` | `nova/objects/resource_provider.py:392` (`ResourceProvider`) |
| 资源清单 / inventory | provider 上报的某资源类总容量、保留量与最大单位 | `Inventory` | `nova/objects/resource_provider.py:1370` (`Inventory`) |
| 分配记录 / allocation | 某 consumer（实例）对 provider 资源的占用量，调度时写入 placement | `Allocation` | `nova/objects/resource_provider.py:1470` (`Allocation`) |
| 任务状态（中间态） | 正在执行的原子动作，如 `SCHEDULING`/`NETWORKING`/`SPAWNING`/`DELETING` | `InstanceTaskState` | `nova/compute/task_states.py:29` (`SCHEDULING`) |
| 电源/运行状态（稳定态） | `ACTIVE`/`SHUTDOWN`/`PAUSED`/`SUSPENDED`/`RESCUED`/`SHELVED` 等稳定结果 | `VmState` | `nova/compute/vm_states.py`（`ACTIVE` 等字面量） |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（`源码符号`） | 概念 B（`源码符号`） | 关键差异（粒度 / 读写时机 / 存储位置 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `vm_state`（稳定态） | `task_state`（中间态） | 前者描述「实例最终处于什么状态」，后者描述「正在进行哪一步」；写流程时必须同步推进，误把稳定态当任务态会让 UI 永远转圈 | `nova/compute/vm_states.py` vs `nova/compute/task_states.py:29` |
| `Instance`（OVO） | `instances` 表（DB 模型） | OVO 是可跨 RPC 的版本化内存对象，DB 模型只是 SQLAlchemy 行；直接改 DB 行会绕过 OVO 版本兼容与 indirection | `nova/objects/instance.py:109` vs `nova/db/sqlalchemy/api.py:1778` (`instance_create`) |
| `Migration`（OVO） | live migration 动作 | `Migration` 是持久化记录，动作由 `ComputeManager.live_migration` 执行；把记录当动作会丢掉状态机语义 | `nova/objects/migration.py:34` vs `nova/compute/manager.py:5442` |
| `Aggregate`（宿主机组） | `AvailabilityZone`（可用域） | 聚合是宿主机分组并携带 `availability_zone` 元数据；可用域是调度可见的逻辑分区，二者非一一对应 | `nova/objects/aggregate.py:235` vs `nova/conf/availability_zone.py` |
| `Allocation`（placement） | `Claim`（compute 本地） | placement 分配是中心化的资源账本，claim 是 compute 节点本地的临时预留；调度先写前者，落地再由后者核对 | `nova/objects/resource_provider.py:1470` vs `nova/compute/claims.py` |
| `RequestSpec` | `FilterProperties`（旧字典） | 前者是版本化对象（API v5+），后者是历史裸字典，仅兼容旧 RPC；混用会触发 `obj_from_primitive` 解析错误 | `nova/objects/request_spec.py:34` vs `nova/scheduler/manager.py:107` |

## 3. 代码命名与枚举惯例

- **目录角色约定**：`nova/cmd/*` 只做参数解析与进程装配（如 `nova/cmd/compute.py:42` `main`）；`nova/compute/*` 是计算编排；`nova/objects/*` 全部是版本化领域对象；`nova/conf/*` 一个文件一个配置组。
- **下划线前缀约定**：`_xxx` 为模块私有的内部实现（如 `nova/compute/api.py:2725` `_create_image`），无下划线的是对外/RPC 可调用入口（如 `nova/compute/api.py:1584` `create`）。
- **状态字面量来源**：任务态枚举在 `nova/compute/task_states.py:29` 起以字段常量别名定义，稳定态在 `nova/compute/vm_states.py` 定义为字段字面量；二者均来自 `nova/fields.py` 的 `InstanceTaskState`/`VmState` 字段类型，禁止在代码里硬编码新字面量。
- **服务二进制名**：`SERVICE_MANAGERS` 字典（`nova/service.py:54`）把 `nova-compute`/`nova-conductor`/`nova-scheduler` 等二进制名映射到 Manager 类路径，新增服务必须先登记此表。
- **RPC 方法可调用性**：`nova/compute/rpcapi.py:34` 定义 `RPC_TOPIC = "compute"`，客户端 `cast`（异步）/ `call`（同步）两种语义；被调方法在 Manager 上以同名 `def` 暴露（如 `nova/compute/manager.py:2400` `terminate_instance`）。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增业务概念：先在对应 `nova/objects/<entity>.py` 定义 OVO 子类并登记 `nova/objects/__init__.py`，再补 `business/domain-models/index.md` 与本表术语行。
2. 修改状态字面量：同步 `nova/compute/task_states.py` / `nova/compute/vm_states.py`、[`business/instance-lifecycle.md`](../business/instance-lifecycle.md) 状态机与 [`contracts/error-codes.md`](../contracts/error-codes.md) 翻译表。
3. 改动对象字段：升 `VERSION` 并提供 `obj_from_primitive` 兼容，同步 [`overview/callchain-panorama.md`](callchain-panorama.md) 的序列化边与 [`operations/dev-and-test.md`](../operations/dev-and-test.md) 的对应单测。
