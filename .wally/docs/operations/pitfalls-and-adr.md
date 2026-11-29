---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [nova/service.py, nova/api/auth.py, nova/cmd/compute.py, nova/cmd/common.py, nova/compute/manager.py, nova/db/sqlalchemy/api.py, nova/cells/manager.py, nova/objects/base.py, nova/api/ec2/cloud.py, nova/CA, nova/locale, nova/virt, etc/nova/api-paste.ini]
symbols: [SERVICE_MANAGERS, pipeline_factory, pipeline_factory_v21, block_db_access, kill, NovaObjectSerializer, CloudController, ROUTE_LIST]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [contracts/api-reference.md, operations/boundary.md]
---

# 关键架构决策、高危雷区与存量死路径警示

本页汇总决定本仓代码结构的硬性权衡，以及修改时极易误踩的隐式耦合与仍在源码中但主链路不再挂载的历史代码。入口契约见[入向接口契约全集](../contracts/api-reference.md)，仓外不可见部分见[认知边界文档](boundary.md)。

## 1. 核心架构决策与不可违背的工程约束

| 编号 | 决策主题 | 核心实现机制与源码锚点 | 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-01` | 管道鉴权洋葱 | `nova/api/auth.py:54` 的 `pipeline_factory_v21` 按策略拼装管道，`:72` 的 `NovaKeystoneContext` 生成上下文 | 新增接口必须经过同一上下文注入，禁止绕过策略直读请求头 |
| `ADR-02` | 二进制到管理器查表 | `nova/service.py:54-62` 的 `SERVICE_MANAGERS`，`:226` 按二进制名查管理器 | 新增服务必须先登记该表，否则管理器为空导致心跳缺失 |
| `ADR-03` | 计算进程禁直连数据库 | `nova/cmd/compute.py:53` 调用 `nova/cmd/common.py:38` 的 `block_db_access` | 计算侧数据访问必须经编排服务远程调用 |
| `ADR-04` | 版本化领域对象跨进程传输 | `nova/objects/base.py:84` 的 `NovaObject` 与 `:184` 的 `NovaObjectSerializer` | 改对象字段必须升版本并提供反序列化兼容 |
| `ADR-05` | 单元分层与现行映射并存 | `nova/cells/manager.py:184` 的 `build_instances` 与 `nova/cmd/status.py:121` 的单元检查 | 单元远程调用属于历史分层，改动需同时验证新旧两条路径 |
| `ADR-06` | 通知只增版本化事件 | `nova/rpc.py:250` 明确旧式通知白名单不再扩容 | 新增事件必须实现版本化通知，禁止修改白名单常量 |

`ADR-01` 的直接后果是 `nova/api/auth.py:44` 的旧 `pipeline_factory` 只发出废弃告警，而 v2 代码树已在 Newton 版本移除；新代码只走 v2.1 管道。接口层其余约束见[接口服务架构](../architecture/api-service.md)。

## 2. 修改高危雷区与隐式耦合表

| 高危源码位置 | 涉及符号 | 隐蔽陷阱机制 | 安全修改动作 |
|---|---|---|---|
| `nova/api/openstack/compute/routes.py:406-875` | `ROUTE_LIST` | 有序元组：`/servers/detail` 必须排在 `/servers/{id}` 之前，否则 `detail` 被当作实例标识 | 新增静态路径时检查所有参数路径的相对顺序 |
| `nova/api/openstack/compute/routes.py:101-113,277-304` | `_create_controller` | 控制器通过 `register_extensions` 与 `register_actions` 叠加，单改控制器类不会生效 | 同时核对主控制器、扩展列表与动作列表三处登记 |
| `nova/api/openstack/wsgi.py:999-1010` | `_fault_names` | 状态值不在映射表时错误名退化为 `computeFault` | 改对外状态时同步更新映射字典 |
| `nova/rpc.py:250,387-388` | `allowed_legacy_notification_event_types` | 白名单与异常包装特例共同决定通知是否发送 | 新增事件走版本化路径，不改白名单 |
| `nova/conf/opts.py:42-64` | `list_opts` | 配置模块靠动态导入发现，文件名或包名写错会静默漏注册 | 新增模块后用入口点枚举验证 |
| `nova/compute/manager.py:6590-6591` | `update_available_resource` | 周期任务按配置间隔执行，改上报字段会影响调度候选判断 | 同步核对放置服务请求字典与调度过滤条件 |
| `nova/service.py:54-62,226` | `SERVICE_MANAGERS` | 二进制名到管理器类的字符串映射，改名不会触发静态检查 | 登记新表项并补服务装配单测 |
| `etc/nova/api-paste.ini:39-86` | 过滤器链 | 顺序决定上下文注入与错误包装的生效时机 | 调整后跑接口功能测试验证顺序 |

`nova/service.py:244` 的 `kill()` 源码注释明确「除测试外无其它调用点」，把它当作生产清理手段会在运行态完全不生效；同类历史路径在第 3 节统一列出。

## 3. 存量死路径与历史兼容保留代码警示

| 存量代码位置 | 符号或目录 | 当前真实状态 | 当前真正生效的主入口 |
|---|---|---|---|
| `nova/api/auth.py:44` | `pipeline_factory` | 旧管道工厂仅告警，v2 代码树已在 Newton 移除 | `nova/api/auth.py:54` 的 `pipeline_factory_v21` |
| `nova/api/ec2/cloud.py:23-31` | `CloudController` | 树内 EC2 接口在 Mitaka 移除，仅剩废弃告警构造函数 | 仓外独立接口服务，本仓无服务端实现 |
| `nova/service.py:244` | `kill()` | 只在测试中使用，源码注释已明确 | `nova/cmd/manage.py` 的运维子命令 |
| `nova/CA/` | 证书生成脚本与模板目录 | 不是空目录，含 `genrootca.sh`、`geninter.sh`、`openssl.cnf.tmpl`、`newcerts/`、`private/`，属历史证书工具资产 | 运行期证书由配置与密钥管理服务提供，不依赖该目录 |
| `nova/locale/` | 翻译目录 `cs`、`de`、`es`、`fr`、`it` 等 | 生成的目录条目，非业务逻辑 | 翻译文件由工具链生成，禁止手工编辑 |
| `nova/virt/` | `hyperv`、`ironic`、`powervm`、`vmwareapi`、`xenapi`、`fake` 等驱动目录 | 多驱动并存，多数在默认部署中不加载 | 由 `nova/conf/compute.py:33` 的 `compute_driver` 决定实际加载项 |
| `etc/nova/api-paste.ini:63` | `legacy_v2_compatible` 过滤器 | 旧版兼容包装，仅用于历史回退 | v2.1 原生路由，见 `nova/api/openstack/compute/routes.py:876` |

搜索到同名函数后必须确认其是否挂在生效链路上：`nova/api/auth.py` 两个工厂函数同名相近，但只有 v2.1 工厂被管道引用。

## 4. 体量型雷区与维护策略

`nova/compute/manager.py` 共 7073 行，是典型的上帝对象：创建、迁移、快照、电源与资源上报全部集中在同一类中。对其任何方法下手前，应先按符号定位调用树，而非通读全文；相关流程见[实例生命周期](../business/instance-lifecycle.md)与[调度流程](../business/scheduling.md)。`nova/db/sqlalchemy/api.py` 共 6992 行，集中承载全部数据访问函数，新增字段须区分对象层与数据层的两套定义。

体量带来的第二个陷阱是测试覆盖分散：同一行为可能在 `nova/tests/unit/compute/test_compute.py` 与 `nova/tests/functional/test_compute_mgr.py` 同时有断言，修改时须按[构建启动与单测验证手册](dev-and-test.md)的映射表逐项复跑。第三个陷阱是历史兼容与现行机制同名并存，例如单元远程调用与单元映射、旧式通知与版本化通知，排障时先确认当前生效路径再动手。

## 共变耦合与修改清单（Co-Change Playbook）

1. 改路由或控制器注册：同时核对 `nova/api/openstack/compute/routes.py:406` 的顺序与 `:277-304` 的扩展动作列表，并更新[入向接口契约全集](../contracts/api-reference.md)。
2. 改鉴权或管道：核对 `nova/api/auth.py:44` 与 `:54` 两个工厂的差异，避免误改废弃入口；同步[接口服务架构](../architecture/api-service.md)。
3. 改对象字段：升 `nova/objects/base.py:84` 对应对象的版本并提供兼容，同步[术语表](../overview/glossary.md)与[上下游映射矩阵](../integrations/topology-and-mapping.md)。
4. 改历史目录：不要把 `nova/CA/`、`nova/locale/` 当作业务入口；清理前先确认生成工具链是否仍引用。
5. 验证命令：执行 `python -m pytest nova/tests/unit/compute/test_compute.py nova/tests/unit/test_service.py -q`，并在涉及协议改动时追加 `python -m pytest nova/tests/functional/api -q`。
