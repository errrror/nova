---
kind: domain-model
scope: instance
status: draft
origin: generated
source_paths: [nova/objects/instance.py, nova/objects/base.py, nova/db/sqlalchemy/api.py, nova/db/sqlalchemy/models.py, nova/objects/fields.py, nova/compute/vm_states.py, nova/compute/task_states.py]
symbols: [Instance, InstanceList, NovaObject, NovaPersistentObject, instance_create, instance_update, instance_destroy]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/instance-lifecycle.md, business/domain-models/index.md, architecture/data-and-adapter.md]
---

# 实例领域模型

`Instance` 是计算资源分配的最小业务单元，持久化于 `instances` 表，由 `nova/objects/instance.py:109` 的版本化对象定义（版本号 `2.3`）。它是 `NovaPersistentObject`（`nova/objects/base.py:154`）与 `NovaObject`（`nova/objects/base.py:84`）的子类；compute 进程因数据库访问隔离不能直接写库，全部持久化经 conductor RPC 转发，见[数据与适配层](../../architecture/data-and-adapter.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    INSTANCE ||--o| INSTANCE_INFO_CACHE : "info_cache"
    INSTANCE ||--o| INSTANCE_FAULT : "fault"
    INSTANCE ||--o| FLAVOR : "flavor"
    INSTANCE ||--o{ MIGRATION : "instance_uuid"
    INSTANCE ||--o{ SECURITY_GROUP : "security_groups"
    INSTANCE {
        string uuid PK
        int id
        string vm_state
        string task_state
        string host
        string node
    }
```

## 2. 精确字段字典

> 字段名、类型、默认值与可空性 100% 取自 `nova/objects/instance.py:117-217` 的 `fields` 字典；字段类型来自 `nova/objects/fields.py:19-45`。

| 字段 | 类型 | 必填 / 默认值 | 业务约束 | 定义源码锚点 |
|---|---|---|---|---|
| `id` | `fields.IntegerField` | 可空 | 数据库自增主键 | `nova/objects/instance.py:118` |
| `uuid` | `fields.UUIDField` | 必填 | 实例全局唯一标识 | `nova/objects/instance.py:171` |
| `user_id` / `project_id` | `fields.StringField` | 可空 | 租户归属，与鉴权上下文隔离 | `nova/objects/instance.py:120-121` |
| `image_ref` / `kernel_id` / `ramdisk_id` | `fields.StringField` | 可空 | 启动镜像引用 | `nova/objects/instance.py:123-125` |
| `hostname` | `fields.StringField` | 可空 | 实例主机名 | `nova/objects/instance.py:126` |
| `vm_state` | `fields.StringField` | 可空 | 稳定态，取值见 `nova/compute/vm_states.py` | `nova/objects/instance.py:133` |
| `task_state` | `fields.StringField` | 可空 | 中间态，取值见 `nova/compute/task_states.py` | `nova/objects/instance.py:134` |
| `power_state` | `fields.IntegerField` | 可空 | 电源态数值 | `nova/objects/instance.py:132` |
| `services` | `fields.ObjectField('ServiceList')` | 必填 | 关联服务列表 | `nova/objects/instance.py:136` |
| `memory_mb` / `vcpus` / `root_gb` / `ephemeral_gb` | `fields.IntegerField` | 可空 | 资源规格 | `nova/objects/instance.py:138-141` |
| `host` / `node` | `fields.StringField` | 可空 | 宿主机与节点名 | `nova/objects/instance.py:144-145` |
| `instance_type_id` | `fields.IntegerField` | 可空 | 关联 flavor 主键 | `nova/objects/instance.py:147` |
| `launched_at` / `terminated_at` | `fields.DateTimeField` | 可空 | 启动与终止时间 | `nova/objects/instance.py:153-154` |
| `availability_zone` | `fields.StringField` | 可空 | 调度可用域 | `nova/objects/instance.py:156` |
| `locked` | `fields.BooleanField` | 默认 `False` | 锁定标记，已被 `locked_by` 取代 | `nova/objects/instance.py:165` |
| `uuid` | `fields.UUIDField` | 必填 | 不可变标识 | `nova/objects/instance.py:171` |
| `access_ip_v4` / `access_ip_v6` | `fields.IPV4AddressField` / `fields.IPV6AddressField` | 可空 | 访问地址 | `nova/objects/instance.py:178-179` |
| `auto_disk_config` | `fields.BooleanField` | 默认 `False` | 自动磁盘分区 | `nova/objects/instance.py:181` |
| `shutdown_terminate` / `disable_terminate` | `fields.BooleanField` | 默认 `False` | 关机即删除 / 禁止删除 | `nova/objects/instance.py:184-185` |
| `metadata` | `fields.DictOfStringsField` | 必填 | 用户元数据 | `nova/objects/instance.py:189` |
| `system_metadata` | `fields.DictOfNullableStringsField` | 必填 | 系统元数据，含 `old_vm_state` | `nova/objects/instance.py:190` |
| `info_cache` | `fields.ObjectField('InstanceInfoCache')` | 可空 | 网络信息缓存 | `nova/objects/instance.py:192-193` |
| `security_groups` | `fields.ObjectField('SecurityGroupList')` | 必填 | 安全组列表 | `nova/objects/instance.py:195` |
| `fault` | `fields.ObjectField('InstanceFault')` | 可空 | 最近一次故障 | `nova/objects/instance.py:197` |
| `cleaned` | `fields.BooleanField` | 默认 `False` | 清理标记 | `nova/objects/instance.py:199` |
| `flavor` | `fields.ObjectField('Flavor')` | 必填 | 当前规格 | `nova/objects/instance.py:209` |
| `old_flavor` / `new_flavor` | `fields.ObjectField('Flavor')` | 可空 | resize 前后规格 | `nova/objects/instance.py:210-211` |
| `migration_context` | `fields.ObjectField('MigrationContext')` | 可空 | 迁移上下文 | `nova/objects/instance.py:214-215` |
| `keypairs` | `fields.ObjectField('KeyPairList')` | 必填 | 密钥对列表 | `nova/objects/instance.py:216` |
| `name` | `obj_extra_fields` | 派生 | 由 `instance_name_template` 计算 | `nova/objects/instance.py:219` |

## 3. 全库存储介质与读写归属矩阵

| 存储载体 | 精确表名或路径 | 权威写入方（`路径:行号`） | 读取消费方（`路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| MySQL `instances` | `instances` | `instance_create` (`nova/db/sqlalchemy/api.py:1778`) | `Instance.get_by_uuid` (`nova/objects/instance.py:109`) | `instance_update` 的 `expected` 乐观锁 (`nova/db/sqlalchemy/api.py:2638`) |
| MySQL 删除 | `instances` | `instance_destroy` (`nova/db/sqlalchemy/api.py:1852`) | 列表查询 `InstanceList` (`nova/objects/instance.py:1207`) | `constraint` 参数校验 |
| ORM 模型 | `nova/db/sqlalchemy/models.py:200` 的 `Instance` 类 | SQLAlchemy 会话 | OVO `_from_db_object` | 事务提交 |
| 内存对象 | OVO `Instance` | `nova/compute/manager.py` 各动作 | API 响应序列化 | `obj_reset_changes` 跟踪变更 |

## 4. 双维状态字段字典

| 维度 | 字段 | 取值来源 | 典型字面量 | 源码锚点 |
|---|---|---|---|---|
| 稳定态 | `vm_state` | `nova/compute/vm_states.py` | `ACTIVE` (`:34`)、`BUILDING` (`:37`)、`PAUSED` (`:39`)、`SUSPENDED` (`:42`)、`RESCUED` (`:48`)、`SHELVED` (`:63`) | `nova/objects/instance.py:133` |
| 中间态 | `task_state` | `nova/compute/task_states.py` | `SCHEDULING` (`:29`)、`NETWORKING` (`:31`)、`SPAWNING` (`:32`)、`MIGRATING` (`:97`)、`DELETING` (`:100`) | `nova/objects/instance.py:134` |
| 软重启白名单 | `vm_state` | `nova/compute/vm_states.py:69` | `ALLOW_SOFT_REBOOT = [ACTIVE]` | `nova/compute/manager.py:1003` |
| 硬重启白名单 | `vm_state` | `nova/compute/vm_states.py:72` | `ALLOW_HARD_REBOOT = ALLOW_SOFT_REBOOT + [STOPPED, PAUSED, SUSPENDED, ERROR]` | `nova/compute/manager.py:1005` |

稳定态与中间态必须同步推进，误把稳定态当任务态会让控制面永远认为实例仍在构建中；完整迁移约束见[实例生命周期](../instance-lifecycle.md)与[术语表](../../overview/glossary.md)。

## 5. 元数据跟踪与兼容机制

实例对象对用户元数据与系统元数据采用脏检查而非全量覆盖写。跟踪重置方法（`nova/objects/instance.py:239-245`）在对象初始化与变更重置时分别保存两份原始字典快照，变更检查方法（`:265-272`）把当前值与快照比对，只有真正变化才把字段加入变更集。这直接避免了无变更的元数据也被写入数据库造成无意义的更新与竞态。对象克隆方法（`:247`）在深拷贝字段之外额外复制这两份快照（`:254-257`），否则克隆对象会被误判为元数据已变更。

展示名称是派生字段而非数据库列。它列在额外字段清单（`nova/objects/instance.py:219`），由名称属性（`:281`）用实例名称模板与实例数据库主键格式化得到；当模板含占位符时走类型异常兜底分支（`:284-286`）。修改名称模板配置会影响所有实例的展示名，但不会回写数据库。

向下兼容通过兼容处理方法实现（`:221-229`）：目标版本低于 `2.3` 时裁剪设备元数据，低于 `2.2` 时裁剪密钥对列表，低于 `2.1` 时裁剪服务列表。新增字段必须同步补一段裁剪逻辑并提升版本号（`:115`），否则旧版计算节点收到新字段会抛解析异常。

镜像元数据属性（`:235-237`）通过镜像元数据类的实例构造法从实例的多个镜像相关字段实时构造元数据，而非持久化独立列，修改镜像字段映射时需同步核对 `nova/objects/image_meta.py` 的构造逻辑。

## 6. 常见误用与排查要点

其一，直接给状态字段赋新字面量会绕过字段类型校验。稳定态与中间态都来自字段枚举，手工写入未定义字符串虽能落库，但会让状态机判定与白名单校验全部失效，排查时表现为实例卡在未知状态。

其二，修改元数据后忘记重置变更跟踪会得到错误变更集。对象提供变更重置方法（`nova/objects/instance.py:260-263`），批量更新多个字段后未重置可能导致后续保存把旧值重新写回，应优先使用对象提供的批量赋值入口。

其三，展示名称不是过滤条件。名称由模板派生且不在数据库列中，按名称查询必须改用主键或通用唯一标识，否则会退化为全表扫描。

其四，故障记录只保存最近一次异常。构建与迁移等多阶段动作连续失败时，早期失败信息会被覆盖，排查需结合通知事件与日志时间线。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增 `Instance` 字段：提升 `nova/objects/instance.py:115` 的 `VERSION` → 在 `:117` 的 `fields` 字典增加字段 → 补 `obj_make_compatible`（`:221`）→ 同步 ORM 模型 `nova/db/sqlalchemy/models.py:200` 与对外响应 DTO。
2. 修改状态语义：同步 `nova/compute/vm_states.py`、`nova/compute/task_states.py`、[实例生命周期](../instance-lifecycle.md)状态机与[错误码契约](../../contracts/error-codes.md)。
3. 改动元数据跟踪：`metadata` 与 `system_metadata` 的脏检查依赖 `_orig_metadata`（`nova/objects/instance.py:239-245`），变更字段时必须同步 `_reset_metadata_tracking` 与 `obj_what_changed`（`:265`）。
4. 验证命令：执行 `python -m pytest nova/tests/unit/objects/test_instance.py -q` 与 `python -m pytest nova/tests/unit/db/test_sqlalchemy_api.py -q`。
