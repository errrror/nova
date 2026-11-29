---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [nova/objects/base.py, nova/objects/instance.py, nova/objects/migration.py, nova/objects/resource_provider.py, nova/objects/request_spec.py, nova/db/sqlalchemy/models.py, nova/db/sqlalchemy/api.py]
symbols: [NovaObject, NovaPersistentObject, Instance, InstanceList, Migration, MigrationList, ResourceProvider, Inventory, Allocation, RequestSpec, Destination]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/domain-models/instance.md, business/domain-models/migration.md, business/domain-models/resource-provider.md, architecture/data-and-adapter.md]
---

# 领域与数据模型总览

本页归档 Nova 四类核心领域对象：实例（`Instance`）、迁移单（`Migration`）、资源账本（`ResourceProvider` / `Inventory` / `Allocation`）以及调度契约（`RequestSpec` / `Destination`）。全部对象均为版本化对象（OVO），统一基类为 `nova/objects/base.py:84` 的 `NovaObject`，持久化对象叠加 `nova/objects/base.py:154` 的 `NovaPersistentObject` mixin。术语与口语别名映射见[术语表](../../overview/glossary.md)，读写隔离机制见[数据与适配层](../../architecture/data-and-adapter.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    INSTANCE ||--o{ MIGRATION : "instance_uuid"
    INSTANCE ||--|| REQUEST_SPEC : "scheduled_by"
    REQUEST_SPEC ||--o{ DESTINATION : "select_destinations"
    RESOURCE_PROVIDER ||--o{ INVENTORY : "reports"
    RESOURCE_PROVIDER ||--o{ ALLOCATION : "hosts"
    INSTANCE ||--o{ ALLOCATION : "consumer_id"
    INSTANCE {
        string uuid PK
        string vm_state
        string task_state
    }
    MIGRATION {
        int id PK
        string migration_type
        string status
    }
    RESOURCE_PROVIDER {
        int id PK
        string uuid
        int generation
    }
    ALLOCATION {
        int id PK
        string consumer_id
        int used
    }
```

## 2. 核心领域对象总表

| 业务语义 | 精确对象类 | 源码锚点 | 版本号 | 权威存储 | 专页 |
|---|---|---|---|---|---|
| 虚拟机实例 | `Instance` | `nova/objects/instance.py:109` | `2.3` | `instances` 表 | [实例模型](instance.md) |
| 实例列表 | `InstanceList` | `nova/objects/instance.py:1207` | — | `instances` 表 | [实例模型](instance.md) |
| 迁移单 | `Migration` | `nova/objects/migration.py:34` | `1.4` | `migrations` 表 | [迁移模型](migration.md) |
| 迁移单列表 | `MigrationList` | `nova/objects/migration.py:156` | — | `migrations` 表 | [迁移模型](migration.md) |
| 资源提供者 | `ResourceProvider` | `nova/objects/resource_provider.py:392` | `1.4` | `resource_providers` 表 | [资源提供者模型](resource-provider.md) |
| 资源清单 | `Inventory` | `nova/objects/resource_provider.py:1370` | `1.2` | `inventories` 表 | [资源提供者模型](resource-provider.md) |
| 分配记录 | `Allocation` | `nova/objects/resource_provider.py:1470` | `1.2` | `allocations` 表 | [资源提供者模型](resource-provider.md) |
| 调度规格 | `RequestSpec` | `nova/objects/request_spec.py:34` | — | 内存对象，RPC 传输 | 本页第 4 节 |
| 调度结果 | `Destination` | `nova/objects/request_spec.py:614` | — | 内存对象，RPC 传输 | [调度流程](../scheduling.md) |

## 3. 版本化对象基类与持久化契约

| 基类 / mixin | 源码锚点 | 关键能力 | 对子类的约束 |
|---|---|---|---|
| `NovaObject` | `nova/objects/base.py:84` | 版本协商、`obj_to_primitive` 序列化、`indirection_api` 转发 | 子类必须声明 `VERSION` 与 `fields` |
| `NovaPersistentObject` | `nova/objects/base.py:154` | `get_by_uuid` / `create` / `save` / `destroy` 持久化模板 | 提供 `_from_db_object` 转换 |
| `NovaObjectDictCompat` | `nova/objects/base.py`（实例与迁移 mixin） | 字典式访问兼容 | 允许 `obj['field']` 读写 |
| `ObjectListBase` | `nova/objects/base.py` | 列表对象的 `objects` 字段与序列化 | 列表类声明 `fields = {'objects': ListOfObjectsField(...)}` |

字段类型统一来自 `nova/objects/fields.py:19-45`（`IntegerField`、`StringField`、`UUIDField`、`NonNegativeIntegerField`、`ResourceClassField` 等由 `oslo_versionedobjects.fields` 导入或在本文件定义）。新增字段必须提升 `VERSION` 并提供 `obj_make_compatible` 兼容旧版本。

## 4. 全库存储介质与读写归属矩阵

| 存储载体 | 精确表名 | 权威写入方（`路径:行号`） | 读取消费方（`路径:行号`） | 并发机制 |
|---|---|---|---|---|
| MySQL `instances` | `instances` | `instance_create` (`nova/db/sqlalchemy/api.py:1778`) | `Instance.get_by_uuid` (`nova/objects/instance.py:109`) | 乐观锁 `expected_task_state` |
| MySQL `migrations` | `migrations` | `migration_create` (`nova/db/sqlalchemy/api.py:4697`) | `Migration.get_by_id` (`nova/objects/migration.py:34`) | 事务写入 |
| MySQL 资源账本 | `resource_providers` / `inventories` / `allocations` | `ResourceProvider.add_inventory` (`nova/objects/resource_provider.py:437`) | `Allocation` (`nova/objects/resource_provider.py:1470`) | `generation` 乐观锁 |
| 内存 RPC 契约 | `RequestSpec` / `Destination` | API 侧构造 (`nova/objects/request_spec.py:34`) | scheduler `select_destinations` (`nova/scheduler/manager.py:105`) | OVO 版本协商 |

上述表的列类型与唯一约束以 ORM 定义为权威来源：`nova/db/sqlalchemy/models.py:200` (`Instance`)、`:746` (`Migration`)、`:1483` (`ResourceProvider`)。OVO 字段与 SQLAlchemy 列不一致时，以 ORM 列为存储事实、以 OVO `VERSION` 为传输兼容事实，二者必须成对修改。

## 5. 版本兼容与序列化边界

版本化对象是 Nova 跨进程协作的基石。`NovaObject`（`nova/objects/base.py:84`）继承版本化对象基类，为每个领域对象提供 `VERSION` 声明、原语与对象互转以及向下兼容裁剪能力。当远程过程调用对端运行旧版本代码时，发送方按目标版本裁剪掉新字段，接收方因此不会因未知字段而解析失败。实例对象的兼容逻辑见 `nova/objects/instance.py:221-229`，迁移单的兼容逻辑见 `nova/objects/migration.py:78-92`。

转发接口是对象层的访问转发开关。计算进程启动时先禁止直接访问数据库，再把该接口设为协调器接口，于是实例查询这类看似本地的对象方法实际经远程过程调用转发到协调器执行。这一机制让计算节点无需直接连接数据库，也意味着对象方法的调用延迟与失败语义不同于普通函数调用，排查时必须跨越远程过程调用边界追踪。

持久化对象通过混入类增强。持久化对象混入类（`nova/objects/base.py:154`）提供查询、创建、保存、销毁的模板方法，子类只需实现从数据库行到对象的字段转换；字典兼容混入类则保留字典式下标访问，兼容历史调用方。列表对象统一继承列表基类，以对象字段承载同构对象集合，并提供批量转换方法。

字段类型体系集中在 `nova/objects/fields.py:19-45`：基础类型由开源版本化对象库导入，资源类字段（`nova/objects/fields.py:1124`）等 Nova 特有类型在本文件自定义。新增领域对象字段时必须选用既有字段类型，并在兼容方法中处理旧版本裁剪，否则跨版本远程过程调用会出现字段解析错误。

## 6. 常见误用与排查要点

第一，不要把版本化对象当成普通数据传输对象直接构造后写库。对象方法自带转发语义，从计算进程调用时会经协调器中转，若跳过对象层直接操作数据库模型，会丢失版本协商与兼容裁剪，导致滚动升级期间旧节点解析失败。

第二，列表对象与单体对象的字段集合不同。列表类只声明对象集合字段，实体字段定义在单体类上，误把列表对象当实体访问会触发字段未设置异常。排查时先确认当前持有的是单体还是列表。

第三，跨版本字段裁剪是静默发生的。兼容方法直接删除目标版本不支持的字段而不报错，因此上游以为写入成功的字段可能在对端被丢弃。新增字段后务必在混合版本环境验证远程过程调用往返。

第四，字段类型决定校验强度。非负整数字段拒绝负值，通用唯一标识字段拒绝非法格式，枚举字段拒绝集合外字面量，选型过宽会让脏数据在对象层就通过校验，过严则会误拒合法历史数据。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增领域对象：在 `nova/objects/<entity>.py` 定义 OVO 子类并登记 `nova/objects/__init__.py` → 同步本页第 2 节总表与[术语表](../../overview/glossary.md)。
2. 提升对象 `VERSION`：同步 `obj_make_compatible`、[术语表](../../overview/glossary.md)与[异步任务 Worker](../../architecture/async-job-worker.md)的序列化边界。
3. 改动持久化字段：按「ORM 模型 → DB API → OVO 字段 → 响应 DTO → 单测夹具」顺序联动，见[数据与适配层](../../architecture/data-and-adapter.md)。
4. 验证命令：执行 `python -m pytest nova/tests/unit/objects -q` 覆盖全部 OVO 的序列化与兼容测试。
