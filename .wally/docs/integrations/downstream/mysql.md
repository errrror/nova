---
kind: downstream-contract
scope: mysql-sqlalchemy
status: draft
origin: generated
source_paths: [nova/db/sqlalchemy/api.py, nova/db/sqlalchemy/models.py, nova/conf/database.py, nova/objects/instance.py]
symbols: [compute_node_create, instance_create, instance_destroy, instance_get, instance_update, migration_create, Instance, ComputeNode]
upstream: [integrations/index.md, integrations/topology-and-mapping.md, architecture/data-and-adapter.md]
downstream: []
---

# 下游出向接口契约：`MySQL`（SQLAlchemy 持久化层）

Nova 把所有计算域对象（实例、计算节点、迁移单、配额）持久化到关系型数据库，由 SQLAlchemy ORM 承担连接管理与 SQL 生成；本仓的业务封装即为 `nova/db/sqlalchemy/api.py` 中以 `context` 为首参、`values` 字典承载列值的函数族。通信协议是数据库驱动（生产多为 MySQL/pymysql，默认 SQLite 见 `nova/conf/database.py:21`），成功判定条件是 ORM 提交后返回 `models.*` 行对象，失败由 `oslo_db` 异常体系上抛。术语与 OVO 对照见[术语表](../../overview/glossary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值或规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `nova/db/sqlalchemy/api.py`（字典拼装与返回解包层） | `nova/db/sqlalchemy/api.py:742` |
| 底层传输基类 | SQLAlchemy ORM `models.BASE` + `oslo_db.sqlalchemy` 会话管理 | `nova/db/sqlalchemy/models.py:76` (`Service`) |
| 端点配置键 | `[database] connection`（`secret=True`） | `nova/conf/database.py:54` |
| 连接池配置键 | `max_pool_size` / `max_overflow` / `pool_timeout` | `nova/conf/database.py:71` / `:82` / `:95` |
| 连接默认值 | `sqlite:///.../nova.sqlite`（`_DEFAULT_SQL_CONNECTION`） | `nova/conf/database.py:21`；`:117` |
| 公共请求信封格式 | `func(context, values: dict)`，`values` 直接 `model.update(values)` 写入列 | `nova/db/sqlalchemy/api.py:749-750` |
| 公共成功判定条件 | 返回 ORM 行对象（`instance_ref`）或受影响行数大于 0 | `nova/db/sqlalchemy/api.py:1832` |
| 写操作重试 | `@oslo_db_api.wrap_db_retry(max_retries=5, retry_on_deadlock=True)` | `nova/db/sqlalchemy/api.py:1850` |

---

## 2. 本仓上游调用方反查表

> 修改任一函数签名或 `values` 字典键前，必须逐一核对以下调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流或接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `instance_create` | `Instance._create` → `nova/objects/instance.py` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/db/sqlalchemy/api.py:1778` |
| `instance_get` | `Instance._get_by_uuid` / `_get_by_id` | [实例领域模型](../../business/domain-models/instance.md) | `nova/db/sqlalchemy/api.py:1927` |
| `instance_update` | `Instance.save` → `_save` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/db/sqlalchemy/api.py:2638` |
| `instance_destroy` | `Instance.destroy` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/db/sqlalchemy/api.py:1852` |
| `compute_node_create` | `ComputeNode._create` | [调度业务流](../../business/scheduling.md) | `nova/db/sqlalchemy/api.py:742` |
| `migration_create` | `Migration._create` | [迁移领域模型](../../business/domain-models/migration.md) | `nova/db/sqlalchemy/api.py:4697` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 读写类型 | 幂等与重试 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|
| 1 | `compute_node_create(context, values)` | 写 | 非幂等，依赖唯一约束 | `nova/db/sqlalchemy/api.py:742` |
| 2 | `instance_create(context, values)` | 写 | 非幂等，`uuid` 缺省自动生成 | `nova/db/sqlalchemy/api.py:1778` |
| 3 | `instance_destroy(context, instance_uuid, constraint=None)` | 写 | 可重试 5 次（死锁） | `nova/db/sqlalchemy/api.py:1852` |
| 4 | `instance_get(context, instance_id, columns_to_join=None)` | 读 | 幂等 | `nova/db/sqlalchemy/api.py:1927` |
| 5 | `instance_update(context, instance_uuid, values, expected=None)` | 写 | 带 `expected` 乐观锁 | `nova/db/sqlalchemy/api.py:2638` |
| 6 | `migration_create(context, values)` | 写 | 非幂等 | `nova/db/sqlalchemy/api.py:4697` |

---

## 4. 逐方法请求字典与响应解包契约

### 4.1 `instance_create` → `instances` 表插入（`nova/db/sqlalchemy/api.py:1778-1832`）

#### A. 发往下游的组装字典表（Outbound `values` Dict）

```json
{
  "uuid": "自动生成或调用方传入",
  "user_id": "从 RequestContext 透传",
  "project_id": "从 RequestContext 透传",
  "image_ref": "镜像 UUID",
  "hostname": "实例主机名",
  "vm_state": "稳定态字面量",
  "metadata": {"key": "value"},
  "system_metadata": {"key": "value"},
  "info_cache": {},
  "security_groups": ["default"],
  "extra": {"numa_topology": null, "pci_requests": null, "vcpu_model": null}
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值或固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `values['uuid']` | `str` | 可选 | `uuidutils.generate_uuid()` | `if not values.get('uuid')` 时才注入 | `:1796-1797` |
| `values['metadata']` | `list[dict]` | 可选 | `[]` | `_metadata_refs(values.get('metadata'), models.InstanceMetadata)` | `:1788-1789` |
| `values['system_metadata']` | `list[dict]` | 可选 | `[]` | `_metadata_refs(values.get('system_metadata'), models.InstanceSystemMetadata)` | `:1791-1792` |
| `values['info_cache']` | `dict` | 可选 | `None` | `values.pop('info_cache', None)`，非空则写入 `instance_ref['info_cache']` | `:1799-1801` |
| `values['security_groups']` | `list[str]` | 可选 | `[]` | `values.pop('security_groups', [])`，`default` 组特殊处理 | `:1802`；`:1815-1818` |
| `values['extra']['numa_topology']` | `any` | 可选 | `None` | `instance_ref['extra'].update({'numa_topology': None, ...})` | `:1804-1808` |
| `values['extra']['pci_requests']` | `any` | 可选 | `None` | 同上固定字典骨架 | `:1805` |
| `values['extra']['vcpu_model']` | `any` | 可选 | `None` | 同上固定字典骨架 | `:1806` |
| `values['hostname']` | `str` | 条件 | — | `if 'hostname' in values` 时触发 `_validate_unique_server_name` | `:1824-1825` |
| `values['user_id']` / `values['project_id']` | `str` | 必填 | — | 来自 `RequestContext`，列为 `String(255)` | `nova/db/sqlalchemy/models.py:256-257` |
| `values['vm_state']` / `values['power_state']` | `str` / `int` | 必填 | — | OVO 状态字段，列定义见模型 | `nova/db/sqlalchemy/models.py:268-269` |
| `values['<**columns>']` | `any` | 透传 | — | `instance_ref.update(values)` 把剩余所有键按列名写入 | `:1810` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径（类型） | 本仓提取与兜底规则 | 回填目标字段路径（类型） | 解包行号 |
|---|---|---|---|
| `instance_ref.id` (`int`) | ORM 自增主键，直接取 | `Instance.id` | `nova/db/sqlalchemy/models.py:228` |
| `instance_ref.uuid` (`str`) | 作为 `ec2_instance_create` 入参建立映射 | `Instance.uuid` / EC2 映射行 | `:1830` |
| `instance_ref.security_groups` (`list`) | 由 `_get_sec_group_models` 构造模型列表后赋值 | `Instance.security_groups` | `:1826` |
| `instance_ref['info_cache']` (`models.InstanceInfoCache`) | 无条件初始化子对象再按需 `update` | `Instance.info_cache` | `:1798-1801` |

#### C. 错误与特殊处理

| 条件 | 语义 | 本仓转换后的异常或行为 | 代码行号 |
|---|---|---|---|
| 重复 `hostname` | 违反唯一服务器名约束 | `exception.InstanceInvalidState` 类错误中止创建 | `:1824-1825` |
| `values['uuid']` 缺失 | 未指定 UUID | 自动生成 UUID 而非报错 | `:1796-1797` |
| 死锁 | 数据库并发写冲突 | `wrap_db_retry` 自动重试至多 5 次 | `:1850` |

---

### 4.2 会话管理与事务边界的补充契约

写函数统一由 `@pick_context_manager_writer` 与 `@pick_context_manager_reader` 装饰器绑定读写会话，调用方不应自行开启事务；`instance_update_and_get_original`（`nova/db/sqlalchemy/api.py:2645`）会在同一会话里同时返回修改前后的行，供 OVO 生成状态变更通知。`model_query` 负责按 `context.read_deleted` 注入软删除过滤，因此直接拼接 SQL 会绕过软删除语义。`instance_update` 的 `expected` 参数是乐观锁：调用方传入期望的字段值字典，不匹配时抛并发异常，调度与状态机更新都依赖它避免覆盖其它进程的写入。时间字段由 `convert_objects_related_datetimes` 统一去除时区信息（`nova/db/sqlalchemy/api.py:338-348`），`compute_node_update` 即便没有其它变更也会强制写 `updated_at`（`:764`），用于失效调度器缓存。创建实例时 `ec2_instance_create`（`:1830`）额外写入 UUID 到 EC2 ID 的映射行，这是兼容性遗留，删除实例时必须对称清理。验证此类改动的最小命令是 `python -m pytest nova/tests/unit/db -q`，重点观察 `test_instance_create` 系列对 `values` 字典键的断言。

## 5. 符号级调用树

```text
Instance.save(ctx) -> nova/objects/instance.py Instance._save()
  └─ [outbound] nova/db/sqlalchemy/api.py:2638 instance_update(ctx, instance_uuid, values, expected)
       ├─ [guard] expected 乐观锁校验 -> fail: DBExpectedError
       └─ [return] models.Instance 行 -> _from_db_object() -> Instance OVO
POST /servers -> nova/compute/api.py create()
  └─ [outbound] nova/db/sqlalchemy/api.py:1778 instance_create(ctx, values)
       ├─ [transform] values['metadata'] = _metadata_refs(...)  (:1788)
       ├─ [injection] values['uuid'] = generate_uuid()          (:1797)
       └─ [outbound] ec2_instance_create(ctx, instance_ref['uuid']) (:1830)
```

## 共变耦合与修改清单（Co-Change Playbook）

1. 给 `instances` 表新增列：改 `nova/db/sqlalchemy/models.py:200` (`Instance`) 列定义 → 增加数据库迁移脚本 → 在 `nova/objects/instance.py` 的 OVO `fields` 与 `VERSION` 同步 → 核对 `instance_create` 的 `values` 组装方 → 更新[实例领域模型](../../business/domain-models/instance.md)与单测夹具。
2. 修改 `values` 字典键名：同步 `_from_db_object` 映射、[上下游映射矩阵](../topology-and-mapping.md)第 2 节，以及全部 `nova/db/sqlalchemy/api.py` 中读取该键的分支。
3. 改动连接或重试参数：核对 `nova/conf/database.py:54-95` 的 `[database]` 配置项，同步[配置字典](../../contracts/configuration.md)与[数据适配器架构](../../architecture/data-and-adapter.md)。
4. 隐式陷阱：`instance_create` 会 `pop` 掉 `info_cache`、`security_groups`、`extra` 三个键后再 `update`，若在 `values` 里塞入同名但结构不符的值会被静默改写；`metadata`/`system_metadata` 被强制转成 `models.InstanceMetadata` 行，不能直接传裸字典；生产环境必须显式设置 `[database] connection`，默认 SQLite 仅用于开发。
5. 验证命令与观测要点：执行 `python -m pytest nova/tests/unit/db/sqlalchemy -q` 校验 `values` 字典键与列映射，重点观察 `test_instance_create` 对 `info_cache`、`security_groups`、`extra` 三个被弹出键的断言；死锁重试由 `wrap_db_retry` 负责，单测中可用模拟异常注入验证重试次数不超过五次；`instance_update` 的乐观锁失败会触发 `DBExpectedError`，状态机相关用例必须覆盖并发写场景。新增列后还要确认 `nova/db/sqlalchemy/models.py` 的索引定义与查询过滤列保持一致，避免全表扫描拖慢实例列表接口。
