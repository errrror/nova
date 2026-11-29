---
kind: domain-model
scope: migration
status: draft
origin: generated
source_paths: [nova/objects/migration.py, nova/db/sqlalchemy/api.py, nova/db/sqlalchemy/models.py, nova/compute/manager.py, nova/objects/base.py, nova/objects/fields.py]
symbols: [Migration, MigrationList, migration_create, determine_migration_type, live_migration, resize_instance]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/instance-lifecycle.md, business/domain-models/index.md, architecture/data-and-adapter.md]
---

# 迁移单领域模型

`Migration` 是持久化记录，承载冷迁移、热迁移、变配（resize）与疏散（evacuation）的源/目标宿主机及进度，由 `nova/objects/migration.py:34` 定义（版本号 `1.4`）。迁移动作本身由 `ComputeManager.live_migration`（`nova/compute/manager.py:5442`）执行；把记录当动作会丢掉状态机语义，二者辨析见[术语表](../../overview/glossary.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    INSTANCE ||--o{ MIGRATION : "instance_uuid"
    MIGRATION {
        int id PK
        string instance_uuid
        string source_compute
        string dest_compute
        string migration_type
        string status
    }
```

## 2. 精确字段字典

> 字段名、类型、默认值与枚举 100% 取自 `nova/objects/migration.py:43-64` 的 `fields` 字典。

| 字段 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义源码锚点 |
|---|---|---|---|---|
| `id` | `fields.IntegerField` | 可空 | 数据库自增主键 | `nova/objects/migration.py:44` |
| `source_compute` | `fields.StringField` | 可空 | 源宿主机名 | `nova/objects/migration.py:45` |
| `dest_compute` | `fields.StringField` | 可空 | 目标宿主机名 | `nova/objects/migration.py:46` |
| `source_node` | `fields.StringField` | 可空 | 源节点名 | `nova/objects/migration.py:47` |
| `dest_node` | `fields.StringField` | 可空 | 目标节点名 | `nova/objects/migration.py:48` |
| `dest_host` | `fields.StringField` | 可空 | 目标调度 host | `nova/objects/migration.py:49` |
| `old_instance_type_id` | `fields.IntegerField` | 可空 | resize 前规格主键 | `nova/objects/migration.py:50` |
| `new_instance_type_id` | `fields.IntegerField` | 可空 | resize 后规格主键 | `nova/objects/migration.py:51` |
| `instance_uuid` | `fields.StringField` | 可空 | 关联实例 UUID | `nova/objects/migration.py:52` |
| `status` | `fields.StringField` | 可空 | 状态字面量见第 3 节 | `nova/objects/migration.py:53` |
| `migration_type` | `fields.EnumField` | 必填，`nullable=False` | `migration` / `resize` / `live-migration` / `evacuation` | `nova/objects/migration.py:54-56` |
| `hidden` | `fields.BooleanField` | 默认 `False`，`nullable=False` | 是否在列表中隐藏 | `nova/objects/migration.py:57` |
| `memory_total` | `fields.IntegerField` | 可空 | 热迁移内存总量（KB） | `nova/objects/migration.py:58` |
| `memory_processed` | `fields.IntegerField` | 可空 | 已处理内存 | `nova/objects/migration.py:59` |
| `memory_remaining` | `fields.IntegerField` | 可空 | 剩余内存 | `nova/objects/migration.py:60` |
| `disk_total` | `fields.IntegerField` | 可空 | 磁盘总量（字节） | `nova/objects/migration.py:61` |
| `disk_processed` | `fields.IntegerField` | 可空 | 已处理磁盘 | `nova/objects/migration.py:62` |
| `disk_remaining` | `fields.IntegerField` | 可空 | 剩余磁盘 | `nova/objects/migration.py:63` |

`migration_type` 为 `None` 时，`_from_db_object` 调 `determine_migration_type(db_migration)` 推断类型（`nova/objects/migration.py:66-72`）；创建时缺失该字段抛 `ObjectActionError(reason='cannot create a Migration object without a migration_type set')`（`:127-131`）。

## 3. 状态机与合法迁移约束

状态字面量散落在 `nova/compute/manager.py` 的迁移路径中，权威字段为 `Migration.status`（`nova/objects/migration.py:53`）。

```mermaid
stateDiagram-v2
    [*] --> queued: 迁移请求入队
    queued --> preparing: 源端准备
    preparing --> running: 目标端开始传输
    running --> completed: 传输与切换完成
    running --> failed: 传输失败
    running --> reverting: 手动回退
    reverting --> reverted: 回退完成
```

| 状态 | 写入点（`路径:行号`） | 语义 |
|---|---|---|
| `queued` | `nova/compute/manager.py:5454` | 迁移已入队，等待执行 |
| `preparing` | `nova/compute/manager.py:5387` | 源端准备中 |
| `running` | `nova/compute/manager.py:5417` | 数据拷贝中 |
| `completed` | `nova/compute/manager.py:5665` | 迁移成功 |
| `failed` | `nova/compute/manager.py:7020` | 迁移失败 |
| `reverting` | `nova/compute/api.py:3047` | 触发回退 |
| `reverted` | `nova/compute/manager.py:3599` | 回退完成 |
| `error` | `nova/compute/manager.py:6016` | 异常终止 |

- **不可违反的铁律**：`live_migration` 仅在 `migration.status == 'running'`（`:5502`）时允许切换；状态不符时拒绝推进，避免旧目标端被误提交。

## 4. 全库存储介质与读写归属矩阵

| 存储载体 | 精确表名 | 权威写入方（`路径:行号`） | 读取消费方（`路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| MySQL `migrations` | `migrations` | `migration_create` (`nova/db/sqlalchemy/api.py:4697`) | `Migration.get_by_id` (`nova/objects/migration.py:105`) | 事务写入 |
| MySQL 更新 | `migrations` | `Migration.save` (`nova/objects/migration.py:136`) | `Migration.get_by_instance_and_status` (`:116`) | `obj_get_changes` 增量写 |
| ORM 模型 | `nova/db/sqlalchemy/models.py:746` 的 `Migration` 类 | SQLAlchemy 会话 | OVO `_from_db_object` | 事务提交 |
| 内存缓存 | `Migration._cached_instance` | `instance` 属性 (`nova/objects/migration.py:144`) | 迁移进度查询 | 进程内缓存 |

`Migration` 的持久化能力继承自 `nova/objects/base.py:154` (`NovaPersistentObject`)，其 `status`、`migration_type` 等字段的取值校验由 `nova/objects/fields.py:19` 起的字段类型体系承担；新增枚举值必须同时更新字段定义与本页 §3 状态机，否则 DB 可写入但 OVO 反序列化会失败。

## 5. 类型推断与进度语义

迁移类型虽为必填枚举，历史数据仍可能缺省。类型判定函数（`nova/objects/migration.py:66-72`）在从数据库对象转换读到空值时按源端与目标端字段推断类型，而属性延迟加载方法（`:94-102`）针对旧节点发来的对象在延迟加载时补全迁移类型与隐藏标记。这两条路径保证跨版本对象仍能正确归类，新增迁移类型时必须同步扩展推断逻辑，否则旧记录会被误判。

进度字段采用三元组表达：内存总量、已处理内存、剩余内存以及磁盘总量、已处理磁盘、剩余磁盘分别描述内存与磁盘的拷贝进度（`nova/objects/migration.py:58-63`）。消费方通常以已处理量除以总量计算百分比，剩余量用于估算剩余时间。热迁移在迁移入口路径中持续更新这些字段（`nova/compute/manager.py:5442`），因此它们是轮询进度的权威来源，而非实例侧的任务态。

实例属性（`:143-152`）提供从迁移单到实例的懒加载快捷路径，内部以缓存实例字段保存结果，避免同一迁移单重复查询实例。变更实例 UUID 字段时需同步失效该缓存。

兼容性方面，兼容处理方法（`:78-92`）在目标版本低于 `1.2` 时裁剪迁移类型与隐藏标记，低于 `1.4` 时裁剪六个进度字段。新增字段必须提升版本号（`:41`）并补裁剪分支，否则旧版调度器与计算节点无法解析新对象。

## 6. 常见误用与排查要点

其一，迁移单与迁移动作不可混用。状态字段由计算节点在动作各阶段推进，仅修改记录不会触发实际数据拷贝；反之只执行动作不更新记录会让控制面失去进度视图。

其二，隐藏标记影响列表可见性。该字段默认取假值，设为真值后迁移单不再出现在常规列表中，清理历史记录时若忘记重置会误以为记录已被删除。

其三，进度字段可能长期为空值。冷迁移与变配不做内存实时拷贝，内存三元组保持空值属正常现象，消费方必须做判空处理，不能直接除零计算百分比。

其四，回退与失败是不同终态。回退完成表示数据已恢复到源端，失败表示迁移中止但未执行回退，二者对应的清理策略不同，误判会导致残留目标端实例。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增 `migration_type` 枚举值：改 `nova/objects/migration.py:54-56` 的 `EnumField` → 同步 `determine_migration_type` 推断逻辑 → 核对[实例生命周期](../instance-lifecycle.md)变配与热迁移入口。
2. 变更状态字面量：同步 `nova/compute/manager.py` 全部 `_set_migration_status` 调用点与 `nova/compute/api.py:3047`，并更新本页第 3 节状态机。
3. 改动进度字段：需同时调整 `_from_db_object`（`nova/objects/migration.py:66`）与 `obj_make_compatible`（`:78`）的旧版本字段裁剪。
4. 验证命令：执行 `python -m pytest nova/tests/unit/objects/test_migration.py -q` 与 `python -m pytest nova/tests/unit/compute/test_compute.py -q`。
