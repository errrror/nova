---
kind: domain-model
scope: resource-provider
status: draft
origin: generated
source_paths: [nova/objects/resource_provider.py, nova/objects/fields.py, nova/db/sqlalchemy/models.py, nova/scheduler/manager.py, nova/scheduler/filter_scheduler.py, nova/compute/resource_tracker.py]
symbols: [ResourceProvider, ResourceProviderList, Inventory, InventoryList, Allocation, AllocationList, ResourceClass, AllocationRequestResource, AllocationRequest, _check_capacity_exceeded]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/scheduling.md, business/instance-lifecycle.md, business/domain-models/index.md]
---

# 资源提供者领域模型

本页归档 placement 侧的资源账本对象族：`ResourceProvider`（`nova/objects/resource_provider.py:392`）、`Inventory`（`:1370`）、`Allocation`（`:1470`）与 `ResourceClass`（`:1986`）。它们分别描述「谁提供资源」「提供多少」「被谁占用」「资源类如何命名」，是调度候选查询与 compute 本地 claim 的中心化依据，见[调度流程](../scheduling.md)与[核心引擎](../../architecture/core-engine.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    RESOURCE_PROVIDER ||--o{ INVENTORY : "reports"
    RESOURCE_PROVIDER ||--o{ ALLOCATION : "hosts"
    RESOURCE_CLASS ||--o{ INVENTORY : "classifies"
    RESOURCE_CLASS ||--o{ ALLOCATION : "classifies"
    ALLOCATION_REQUEST ||--o{ ALLOCATION_REQUEST_RESOURCE : "resource_requests"
    ALLOCATION_REQUEST_RESOURCE ||--|| RESOURCE_PROVIDER : "resource_provider"
    RESOURCE_PROVIDER {
        int id PK
        string uuid
        string name
        int generation
    }
    INVENTORY {
        int id PK
        int total
        int reserved
        float allocation_ratio
    }
    ALLOCATION {
        int id PK
        string consumer_id
        int used
    }
```

## 2. 精确字段字典

> 字段 100% 取自 `nova/objects/resource_provider.py` 各类的 `fields` 字典；类型来自 `nova/objects/fields.py:19-45`（`ResourceClassField` 定义在 `:1124`）。

| 对象 / 字段 | 类型 | 必填 / 默认值 | 业务约束 | 定义源码锚点 |
|---|---|---|---|---|
| `ResourceProvider.id` | `fields.IntegerField(read_only=True)` | 只读 | 数据库主键 | `nova/objects/resource_provider.py:401` |
| `ResourceProvider.uuid` | `fields.UUIDField` | 必填，`nullable=False` | 全局唯一标识 | `nova/objects/resource_provider.py:402` |
| `ResourceProvider.name` | `fields.StringField` | 必填，`nullable=False` | 唯一可写字段 | `nova/objects/resource_provider.py:403` |
| `ResourceProvider.generation` | `fields.IntegerField` | 必填，`nullable=False` | 乐观锁版本号 | `nova/objects/resource_provider.py:404` |
| `Inventory.id` | `fields.IntegerField(read_only=True)` | 只读 | 数据库主键 | `nova/objects/resource_provider.py:1377` |
| `Inventory.resource_provider` | `fields.ObjectField('ResourceProvider')` | 必填 | 归属提供者 | `nova/objects/resource_provider.py:1378` |
| `Inventory.resource_class` | `fields.ResourceClassField(read_only=True)` | 只读 | 资源类名 | `nova/objects/resource_provider.py:1379` |
| `Inventory.total` | `fields.NonNegativeIntegerField` | 必填 | 总容量 | `nova/objects/resource_provider.py:1380` |
| `Inventory.reserved` | `fields.NonNegativeIntegerField` | 默认 `0` | 保留量 | `nova/objects/resource_provider.py:1381` |
| `Inventory.min_unit` | `fields.NonNegativeIntegerField` | 默认 `1` | 单次最小分配单位 | `nova/objects/resource_provider.py:1382` |
| `Inventory.max_unit` | `fields.NonNegativeIntegerField` | 默认 `1` | 单次最大分配单位 | `nova/objects/resource_provider.py:1383` |
| `Inventory.step_size` | `fields.NonNegativeIntegerField` | 默认 `1` | 分配步长 | `nova/objects/resource_provider.py:1384` |
| `Inventory.allocation_ratio` | `fields.NonNegativeFloatField` | 默认 `1.0` | 超分比例 | `nova/objects/resource_provider.py:1385` |
| `Allocation.id` | `fields.IntegerField` | 可空 | 数据库主键 | `nova/objects/resource_provider.py:1477` |
| `Allocation.resource_provider` | `fields.ObjectField('ResourceProvider')` | 必填 | 归属提供者 | `nova/objects/resource_provider.py:1478` |
| `Allocation.consumer_id` | `fields.UUIDField` | 必填 | 消费方实例 UUID | `nova/objects/resource_provider.py:1479` |
| `Allocation.resource_class` | `fields.ResourceClassField` | 必填 | 资源类名 | `nova/objects/resource_provider.py:1480` |
| `Allocation.used` | `fields.IntegerField` | 必填 | 已占用量 | `nova/objects/resource_provider.py:1481` |
| `ResourceClass.id` | `fields.IntegerField(read_only=True)` | 只读 | 资源类数值 ID | `nova/objects/resource_provider.py:2005` |
| `ResourceClass.name` | `fields.ResourceClassField` | 必填，`nullable=False` | 资源类名 | `nova/objects/resource_provider.py:2006` |
| `AllocationRequestResource.resource_provider` | `fields.ObjectField` | 必填 | 候选提供者 | `nova/objects/resource_provider.py:2320` |
| `AllocationRequestResource.resource_class` | `fields.ResourceClassField(read_only=True)` | 只读 | 资源类名 | `nova/objects/resource_provider.py:2321` |
| `AllocationRequestResource.amount` | `fields.NonNegativeIntegerField` | 必填 | 请求数量 | `nova/objects/resource_provider.py:2322` |
| `AllocationRequest.resource_requests` | `fields.ListOfObjectsField('AllocationRequestResource')` | 必填 | 分配请求集合 | `nova/objects/resource_provider.py:2332-2334` |

## 3. 容量计算与约束公式

| 规则 | 精确表达式 / 常量 | 源码锚点 |
|---|---|---|
| 可用容量 | `capacity = int((total - reserved) * allocation_ratio)` | `Inventory.capacity` (`nova/objects/resource_provider.py:1395-1398`) |
| 自定义资源类前缀 | `CUSTOM_NAMESPACE = 'CUSTOM_'` | `nova/objects/resource_provider.py:1990` |
| 自定义资源类最小 ID | `MIN_CUSTOM_RESOURCE_CLASS_ID = 10000` | `nova/objects/resource_provider.py:1993` |
| 资源类创建重试次数 | `RESOURCE_CREATE_RETRY_COUNT = 100` | `nova/objects/resource_provider.py:2002` |
| 超额检测 | `_check_capacity_exceeded` 抛 `InvalidAllocationCapacityExceeded` 或 `InvalidAllocationConstraintsViolated` | `nova/objects/resource_provider.py:1524` |
| 不可变字段保护 | `save()` 仅允许修改 `name`，其余抛 `ObjectActionError(Immutable fields changed)` | `nova/objects/resource_provider.py:424-430` |
| 旧版本兼容 | 自定义资源类在 v1.1 之前抛 `raise_if_custom_resource_class_pre_v1_1` | `nova/objects/resource_provider.py:1391-1393` |

`generation` 是账本乐观锁核心：调度 claim 与 compute 侧 `ResourceTracker` 写回时需比对，不一致触发重调度或清理。

## 4. 全库存储介质与读写归属矩阵

| 存储载体 | 精确表名 | 权威写入方（`路径:行号`） | 读取消费方（`路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| MySQL `resource_providers` | `resource_providers` | `ResourceProvider.create` (`nova/objects/resource_provider.py:407`) | `get_by_uuid` (`:433`) | `generation` 乐观锁 |
| MySQL `inventories` | `inventories` | `add_inventory` / `set_inventory` (`nova/objects/resource_provider.py:437` / `:451`) | `InventoryList.get_all_by_resource_provider_uuid` (`:1462`) | `_set_inventory` 事务 |
| MySQL `allocations` | `allocations` | `_create_in_db` (`nova/objects/resource_provider.py:1493`) | `_delete_current_allocs` (`:1514`) | 事务内先删后写 |
| compute 本地视图 | `compute_nodes` | `ResourceTracker.update_available_resource` (`nova/compute/resource_tracker.py:624`) | `nova/compute/manager.py:6591` | 以 placement 账本为准刷新 |

placement 三张账本表的 ORM 列定义位于 `nova/db/sqlalchemy/models.py:1483` (`ResourceProvider`)、`:1505` (`Inventory`)、`:1538` (`Allocation`)。调度侧消费这些数据的入口是 `nova/scheduler/manager.py:105` `select_destinations`，过滤与权重计算在 `nova/scheduler/filter_scheduler.py:46` 完成；账本字段变更必须同步调度侧的资源解析逻辑。

## 5. 账本一致性与预留语义

placement 账本与计算节点本地资源视图是两套相互制约的记账体系。调度器在候选查询阶段拿到分配请求对象（`nova/objects/resource_provider.py:2327`），由过滤调度器的资源预留步骤写入分配记录；计算节点落地时再由资源跟踪器做本地预留。二者以代次作为一致性令牌：任何一次资源清单或分配变更都会推进代次，写入方携带期望代次，不匹配即判定为过期并重试。

资源提供者保存方法（`nova/objects/resource_provider.py:424-430`）刻意只开放名称字段可写，其余字段变更抛不可变字段被改的异常。这是防止绕过代次协议直接篡改标识或版本号的护栏。新增可写字段必须经过完整的代次校验链，不能简单放宽该判断。

资源清单可用容量属性（`:1395-1398`）以总容量扣除保留量后乘以超分比例并取整来计算；超额检测函数（`:1524`）在此之上再校验单次最小分配单位、单次最大分配单位与分配步长三项约束，任一违反抛分配约束被破坏异常。这意味着调度器传入的分配量必须落在区间内且对齐步长，否则即使总量充足也会被拒绝。

删除当前分配函数（`:1514`）采用先按消费方标识删除旧分配、再写新分配的同一事务策略，保证重调度或变配时不会出现同一消费者双份占用。修改分配写入逻辑时必须保持这一事务边界，否则回滚会留下残缺账本。

## 6. 常见误用与排查要点

其一，不可把分配记录当成独立账本随意增删。分配必须与资源清单和提供者代次联动，直接删除分配行会让可用容量计算失真且代次未推进，后续写入仍按旧视图判定成功。

其二，超额检测与约束校验是两道独立关卡。总量足够但分配量不对齐步长仍会被拒绝，排查约束被破坏异常时应先核对步长与上下限，而非只看总量。

其三，自定义资源类必须遵循命名前缀与最小标识约束。违反前缀的资源类在旧版本对象兼容检查中会主动抛错，导致滚动升级中断。

其四，代次不匹配通常意味着并发写入。此时应重新读取提供者最新代次并重试，而不是强制推进代次覆盖他人变更，否则会丢失并发分配。

## 共变耦合与修改清单（Co-Change Playbook）

1. 变更 `Inventory` 约束字段：同步 `nova/objects/resource_provider.py:1376-1386` 的 `fields`、`capacity` 计算（`:1395`）与 `_check_capacity_exceeded`（`:1524`），并核对[调度流程](../scheduling.md)的 claim 逻辑。
2. 新增资源类：遵循 `CUSTOM_` 前缀与 `MIN_CUSTOM_RESOURCE_CLASS_ID` 约束（`nova/objects/resource_provider.py:1990-1993`），同步 placement 下游页与[资源提供者模型](index.md)。
3. 改动 `generation` 语义：需同时调整 `ResourceProvider.save`（`:424`）、调度 claim 与[核心引擎](../../architecture/core-engine.md)的资源先声明后落地不变量。
4. 验证命令：执行 `python -m pytest nova/tests/unit/objects/test_resource_provider.py -q` 与 `python -m pytest nova/tests/unit/scheduler/test_scheduler.py -q`。
