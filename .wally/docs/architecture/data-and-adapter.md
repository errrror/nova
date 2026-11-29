---
kind: component
scope: nova-data-and-adapter
status: draft
origin: generated
source_paths: [nova/db/sqlalchemy/api.py, nova/db/sqlalchemy/models.py, nova/objects/base.py, nova/objects/instance.py, nova/conductor/api.py, nova/conductor/rpcapi.py, nova/conductor/manager.py, nova/cmd/compute.py, nova/rpc.py, nova/test.py]
symbols: [instance_create, instance_destroy, instance_get, instance_update, compute_node_create, migration_create, NovaObjectRegistry, NovaObject, NovaPersistentObject, NovaObjectSerializer, object_action, object_backport_versions, RequestContextSerializer]
upstream: [architecture/core-engine.md, architecture/async-job-worker.md]
downstream: [integrations/downstream/mysql.md, integrations/downstream/rabbitmq.md, business/domain-models/index.md, overview/glossary.md]
---

# Nova 数据持久化与适配层：SQLAlchemy、版本化对象与 Indirection

Nova 的存储面由三层构成：底层 `nova/db/sqlalchemy/api.py` 直接操作关系表，中层 `nova/objects/*` 以版本化对象（OVO）封装领域语义，上层通过 `NovaObject.indirection_api` 把数据库访问转发给 conductor。这样 `nova-compute` 进程可以在 `block_db_access` 约束下完全不碰数据库，而对象跨 RPC 传输时由 `NovaObjectSerializer` 保证版本兼容。术语与符号对照见 [`overview/glossary.md`](../overview/glossary.md)，领域模型全集见 [`business/domain-models/index.md`](../business/domain-models/index.md)。

## 1. 本地持久化契约（SQL / ORM）

`nova/db/sqlalchemy/api.py` 的函数普遍带 `@require_context`、`@pick_context_manager_writer`（读路径为 reader）与 `@oslo_db_api.wrap_db_retry(max_retries=5, retry_on_deadlock=True)` 三个装饰器，例如 `instance_create()`（`:1775-1778`）与 `instance_destroy()`（`:1849-1852`）。写操作通过 `model_query(...).filter_by(uuid=...)` 构造参数化查询，不拼接裸 SQL 字符串；`instance_destroy()` 调用 `query.soft_delete()`（`:1862`）并对关联的安全组、信息缓存、元数据等做级联软删除（`:1865-1871`），未删到任何行则抛 `exception.ConstraintNotMet()`。

| 表名 | 权威读写函数（`路径:行号`） | 模型定义 | 主键 / 约束与安全机制 |
|---|---|---|---|
| `instances` | `instance_create` (`nova/db/sqlalchemy/api.py:1778`)、`instance_destroy` (`:1852`)、`instance_get` (`:1927`)、`instance_update` (`:2638`) | `nova/db/sqlalchemy/models.py:200` (`Instance`) | `id` 自增主键；`uuid` 唯一索引（`:204,224`）；`expected_task_state` 条件更新（`:2638` 注释于 `:2655-2657`） |
| `compute_nodes` | `compute_node_create` (`nova/db/sqlalchemy/api.py:742`) | `nova/db/sqlalchemy/models.py:110` (`ComputeNode`) | `uuid` 唯一索引且 `(host, hypervisor_hostname, deleted)` 联合唯一（`:115-118`）；记录 vCPU/内存/磁盘总量与用量（`:130-135`） |
| `migrations` | `migration_create` (`nova/db/sqlalchemy/api.py:4697`) | `nova/db/sqlalchemy/models.py:746` (`Migration`) | `instance_uuid` 外键指向 `instances.uuid`（`:767`）；`migration_type` 枚举 `migration`/`resize`/`live-migration`/`evacuation`（`:770-772`） |

`instance_update(context, instance_uuid, values, expected=None)` 的 `expected` 参数实现比较并交换：若 `expected_task_state` 与写前任务态不符，抛 `UnexpectedTaskStateError`，配合 `_retry_instance_update()`（`:2636`）避免并发写覆盖。MySQL 连接与事务配置见 [`integrations/downstream/mysql.md`](../integrations/downstream/mysql.md)。

## 2. 版本化对象（OVO）与对象工厂

`nova/objects/base.py:42` 的 `NovaObjectRegistry` 继承 `VersionedObjectRegistry`，其 `registration_hook()`（`:45-56`）在注册时比较 `VERSION`，把最高版本的类挂到 `nova.objects.<名称>` 上，从而让调用方无需关心具体版本。`nova/objects/base.py:84` 的 `NovaObject` 是所有可 RPC 传输领域对象的基类，定义 `OBJ_SERIAL_NAMESPACE = 'nova_object'` 与 `OBJ_PROJECT_NAMESPACE = 'nova'`（`:94-95`），并提供 `obj_as_admin()`（`:119-139`）临时提权上下文。

| 基类 / 工具 | 源码锚点 | 作用 |
|---|---|---|
| `NovaObjectRegistry` | `nova/objects/base.py:42` | 按版本注册并暴露 `nova.objects.$OBJECT` 最高版本实现 |
| `NovaObject` | `nova/objects/base.py:84` | 可远程实例化对象的工厂基类，约定 `get`/`save` 方法 |
| `NovaTimestampObject` | `nova/objects/base.py:142` | 为 DB 对象补充 `created_at`/`updated_at` 字段 |
| `NovaPersistentObject` | `nova/objects/base.py:154` | 补充 `deleted_at`/`deleted` 软删除字段 |
| `ObjectListBase` | `nova/objects/base.py:167` | 列表类对象的 primitive key 前缀 `nova_object.%s`（`:171-172`） |
| `NovaObjectSerializer` | `nova/objects/base.py:184` | RPC 边界的 OVO 序列化器 |

`obj_to_primitive()`（`nova/objects/base.py:260-279`）递归把 `NovaObject` 转为字典、`ObjectListBase` 转为列表、`netaddr.IPAddress`/`IPNetwork` 转为字符串。新增对象字段必须升 `VERSION` 并提供 `obj_from_primitive` 兼容，否则老版本消费者在反序列化时会被判为不兼容对象版本。

## 3. Indirection：把数据库访问转发给 Conductor

`nova/cmd/compute.py:53-54` 先调用 `cmd_common.block_db_access('nova-compute')`，再把 `objects_base.NovaObject.indirection_api` 设为 `conductor_rpcapi.ConductorAPI()`；`nova/cmd/api_metadata.py:45`、`nova/cmd/network.py:54` 也做同样设置。`nova/service.py:124-126` 在 `Service.__init__` 中检测 `indirection_api` 已设置时，会先 `conductor.API().wait_until_ready(context.get_admin_context())`，避免 conductor 尚未就绪时服务带病启动。

符号级 indirection 调用树（以实例写库为例）：

```text
nova/objects/instance.py:666 Instance.save(expected_vm_state, expected_task_state) -> 持久化
  └─ nova/conductor/rpcapi.py:242 object_action(context, objinst, objmethod, args, kwargs) -> call 到 conductor
       └─ nova/conductor/manager.py:152 object_action(context, objinst, objmethod, args, kwargs) -> (updates, result)
            └─ nova/db/sqlalchemy/api.py:2638 instance_update(context, instance_uuid, values, expected) -> Instance 行
```

`nova/conductor/manager.py:152-170` 的 `object_action()` 先克隆对象，经 `_object_dispatch()` 执行目标方法，再逐字段 diff 生成 `updates` 字典并附加 `obj_what_changed`，把变更集回传调用方；这是 OVO 在 compute 侧“无数据库句柄”前提下仍能 `save()` 的关键。对象回移植由 `nova/conductor/manager.py:172` 的 `object_backport_versions()` 处理，客户端入口是 `nova/conductor/api.py:36` 的 `object_backport_versions()`（经 `conductor_rpcapi`），服务端入口在 `nova/conductor/rpcapi.py:242` 同族的 RPC 版本中。测试态通过 `nova/test.py:259` 把 `indirection_api = None`，或借助 `nova/tests/fixtures.py:923` 的 `FakeIndirectionHack` 注入替身，避免单测依赖真实 conductor。

## 4. RPC 序列化边界与通知角色

`nova/objects/base.py:184` 的 `NovaObjectSerializer` 继承 `messaging.NoOpSerializer`：`serialize_entity()`（`:242-249`）对容器递归处理，对实现 `obj_to_primitive` 的对象转成 primitive；`deserialize_entity()`（`:251-257`）只在字典含 `'nova_object.name'` 键时调用 `_process_object()`。`_process_object()`（`:200-218`）先尝试 `NovaObject.obj_from_primitive()`，遇到 `IncompatibleObjectVersion` 时若为三段版本号则去掉 `.z` 重试，否则经 `self.conductor.object_backport_versions()` 请 conductor 回移植。`nova/service.py:176` 与 `nova/compute/rpcapi.py:352` 都把该序列化器注入 RPC 客户端/服务端。

`nova/rpc.py:122` 的 `RequestContextSerializer` 负责上下文本身：`serialize_context()` 调 `context.to_dict()`（`:137-138`），`deserialize_context()` 用 `RequestContext.from_dict()` 还原（`:140-141`）；这说明上下文中携带的 `mq_connection` 等路由信息会跨 RPC 完整传递，是 cells v1 定向的基础。通知侧 `nova/rpc.py:238` 的 `LegacyValidatingNotifier` 以 `allowed_legacy_notification_event_types`（`:250-366`）约束旧事件类型，新事件一律走版本化通道，配置开关在 `nova/rpc.py:60-86` 的 `init()` 中按 `notification_format` 决定。

| 序列化层 | 源码锚点 | 处理对象 | 失败行为 |
|---|---|---|---|
| `NovaObjectSerializer.serialize_entity` | `nova/objects/base.py:242` | OVO 与容器 | 非 OVO 对象原样返回 |
| `NovaObjectSerializer.deserialize_entity` | `nova/objects/base.py:251` | 含 `nova_object.name` 的字典 | 不匹配则原样返回 |
| `NovaObjectSerializer._process_object` | `nova/objects/base.py:200` | 版本不兼容的 OVO | 回移植或抛 `IncompatibleObjectVersion` |
| `RequestContextSerializer` | `nova/rpc.py:122` | `RequestContext` | 收端 `from_dict` 还原 |

## 5. 事务、软删除与 Fixture 降级

写路径的 `@pick_context_manager_writer` 选择事务上下文，`wrap_db_retry(max_retries=5, retry_on_deadlock=True)` 在死锁时重试；唯一约束与软删除建在模型层（`nova/db/sqlalchemy/models.py:110-119,200-225,746-772`），因此直接改 DB 行会绕过 OVO 版本兼容与 indirection，必须走对象层。离线或测试态的降级策略为：把 `NovaObject.indirection_api` 置 `None`（`nova/test.py:259`）使对象直接走本地 DB，或用 `FakeIndirectionHack`（`nova/tests/fixtures.py:923-938`）模拟 conductor 返回，从而无需真实 RabbitMQ 与 MySQL。部署形态上还要注意数据库并非单库：`nova/cmd/status.py:376-381` 的文档字符串明确指出升级检查会访问 `nova`、`nova_api`、`nova_api_cell0` 等多个库以及 placement 服务，说明 cell 映射与 API 层数据独立于计算 cell 的实例数据。编写跨库查询的运维命令时，必须显式切换会话到目标库，不能假定 `nova/db/sqlalchemy/api.py` 的默认上下文覆盖全部数据；否则会出现“实例存在但 cell 映射查不到”的假阴性。

## 共变耦合与修改清单（Co-Change Playbook）

1. 修改 DB 表结构：先改 `nova/db/sqlalchemy/models.py` 对应模型 → 同步 `nova/db/sqlalchemy/api.py` 的读写函数 → 升 `nova/objects/<entity>.py` 的 `VERSION` 并提供 `obj_from_primitive` 兼容 → 在 `nova/db/sqlalchemy/migrate_repo/` 追加迁移脚本 → 同步 [`business/domain-models/index.md`](../business/domain-models/index.md)。
2. 新增 OVO 字段：若字段由 compute 写入，确认 `nova/objects/base.py:184` 的序列化器能转换该字段类型；涉及 IP 地址时复用 `obj_to_primitive()`（`:260-279`）已有的 `netaddr` 分支。
3. 调整 indirection：`nova/cmd/compute.py:53-54` 的 `block_db_access` 与 `indirection_api` 必须成对出现；若新增同样禁用 DB 访问的服务二进制，复核 `nova/service.py:124-126` 的 `wait_until_ready()` 是否被调用，否则启动期竞态会被掩盖。
4. 变更通知事件类型：旧事件不得新增到 `nova/rpc.py:250-366` 白名单；如需新增事件，使用版本化 notifier 并同步 [`operations/runbook-and-observability.md`](../operations/runbook-and-observability.md)。
5. 验证命令：在仓库根目录执行 `python -m pytest nova/tests/unit/objects/test_objects.py -q`、`python -m pytest nova/tests/unit/db/test_db_api.py -q` 与 `python -m pytest nova/tests/unit/db/test_models.py -q` 与 `python -m pytest nova/tests/unit/conductor/test_conductor.py -q`，分别覆盖 OVO 序列化、DB API 与 conductor indirection。
