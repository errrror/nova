---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [nova/service.py, nova/rpc.py, nova/manager.py, nova/compute/manager.py, nova/cmd/status.py, nova/cmd/manage.py, nova/tests/functional, nova/exception.py]
symbols: [periodic_tasks, LegacyValidatingNotifier, allowed_legacy_notification_event_types, update_available_resource, check, main, SERVICE_MANAGERS]
upstream: [contracts/error-codes.md, operations/deployment-and-runtime.md]
downstream: [operations/boundary.md, operations/pitfalls-and-adr.md]
---

# 可观测性信号与故障定位决策树

本页收敛 Nova 内建健康检查、周期任务与通知信号的读取入口，并给出常见异常现象到源码根因的确定性排查路径。错误到状态的映射见[错误码字典](../contracts/error-codes.md)，进程形态见[部署与运行契约](deployment-and-runtime.md)。所有命令在仓库根目录执行。

## 1. 诊断信号读取入口表

| 信号类别 | 接口或命令位置 | 核心诊断字段 | 源码锚点 |
|---|---|---|---|
| 综合健康检查 | `nova-status check` | 升级检查结果与明细 | `nova/cmd/status.py:375,444`；`setup.cfg:69` |
| 计算节点计数 | `nova-status` 内部检查 | 计算节点数量 | `nova/cmd/status.py:100` |
| 单元版本检查 | `nova-status` 内部检查 | cells v2 映射状态 | `nova/cmd/status.py:121,259` |
| 放置服务检查 | `_placement_get` 与 `_check_placement` | 放置端点可达性与返回 | `nova/cmd/status.py:176,193` |
| 资源提供者检查 | `_check_resource_providers` | 提供者数量与非 `cell0` 映射 | `nova/cmd/status.py:234,267` |
| 运维管理命令 | `nova-manage` | 数据库与单元管理子命令 | `nova/cmd/manage.py`；`setup.cfg:60` |
| 周期任务执行 | `Service.periodic_tasks` | 由管理器执行全部周期任务 | `nova/service.py:273-275` |
| 周期任务基线 | `PeriodicTasks.periodic_tasks` | 执行并捕获周期任务异常 | `nova/manager.py:66,104-106` |
| 资源上报 | `update_available_resource` | 计算节点可用资源与虚拟化层同步 | `nova/compute/manager.py:6590-6591` |
| 旧式通知告警 | `LegacyValidatingNotifier` | 事件类型白名单校验结果 | `nova/rpc.py:238,250,387-388` |

`nova-status` 由 `nova/cmd/status.py:444` 的 `main()` 进入，集中调用多个检查函数后由 `check()`（`nova/cmd/status.py:375`）汇总结果；它是本仓唯一内建的健康检查命令，不依赖额外的探测端点。

## 2. 症状到根因定位与修复决策树

### 症状一：实例创建受理后长期停留在调度中

1. 查 `Service.periodic_tasks`（`nova/service.py:273`）是否按间隔执行；若调度服务心跳缺失，核对 `nova/service.py:54` 的 `SERVICE_MANAGERS` 是否登记对应二进制。
2. 查调度入口 `select_destinations`（`nova/scheduler/manager.py:105`）：候选为空时抛无有效主机异常，先核对放置候选查询返回。
3. 查资源上报 `nova/compute/manager.py:6591` 的 `update_available_resource` 是否把计算节点容量同步到放置服务，必要时用 `nova-status check` 复验。
4. 查任务状态字段：任务态与稳定态双维度定义见[术语表](../overview/glossary.md)，状态机推进见[实例生命周期](../business/instance-lifecycle.md)。

### 症状二：接口返回错误但响应体缺少预期错误名

1. 查 `ResourceExceptionHandler`（`nova/api/openstack/wsgi.py:384`）是否把内部异常转成 `Fault`；若异常未被识别，核对 `nova/exception.py:58` 的异常继承链。
2. 查 `_fault_names` 映射（`nova/api/openstack/wsgi.py:999-1010`）：状态值不在表中时会退化为 `computeFault`。
3. 查下游翻译分支：镜像、网络与卷的翻译位置见[错误码字典](../contracts/error-codes.md)第 3 节。

### 症状三：通知事件未发出或日志出现白名单告警

1. 读 `nova/rpc.py:368-369` 的告警文案，确认事件既非版本化通知也不在白名单。
2. 查 `allowed_legacy_notification_event_types`（`nova/rpc.py:250`）：该清单明确禁止新增旧式事件，修复方式是实现版本化通知。
3. 查 `_is_wrap_exception_notification`（`nova/rpc.py:377-383`）：由异常包装装饰器产生的事件有特殊载荷，可绕过白名单校验。

```mermaid
graph LR
    A["异常现象"] --> B["nova-status 健康检查"]
    A --> C["错误码翻译表"]
    B --> D["周期任务与资源上报"]
    C --> E["异常继承链"]
    D --> F["放置候选查询"]
    E --> G["响应错误名映射"]
```

## 3. 周期任务机制与执行边界

`nova/manager.py:54` 从 `oslo_service.periodic_task` 导入装饰器，`nova/manager.py:66` 的 `PeriodicTasks` 提供执行框架，`nova/manager.py:104` 的 `periodic_tasks` 调用 `run_periodic_tasks`。`nova/service.py:273` 的服务级包装先取管理员上下文，再委派给管理器；因此周期任务失败不会中断监听主循环，但会在日志中留下异常记录。

| 周期任务 | 绑定方式 | 作用 | 源码锚点 |
|---|---|---|---|
| `update_available_resource` | `@periodic_task.periodic_task(spacing=CONF.update_resources_interval)` | 同步计算节点资源视图与底层虚拟化层 | `nova/compute/manager.py:6590-6591` |
| 服务心跳 | 由 `Service` 启动参数控制 | 维持服务记录与状态上报 | `nova/service.py:98,226` |
| 单元同步 | 单元管理器内部周期逻辑 | 跨单元实例与状态同步 | `nova/cells/manager.py:114-184` |

`nova/service.py:244` 的 `kill()` 虽能删除数据存储中的服务记录，但源码注释明确「除测试外无其它调用点」，生产排障不得依赖该方法；清理陈旧服务记录应使用 `nova-manage` 的对应子命令。

## 4. 功能测试作为只读探针

`nova/tests/functional/` 提供接口、数据库、通知样例与计算管理器等分层目录，可在不启动完整生产拓扑的情况下复现请求序列。放置接口的功能测试位于 `nova/tests/functional/api/openstack/placement/`，其有序请求序列由 `.testr.conf:18` 的分组规则保证在同一进程执行。可执行命令与夹具规范见[构建启动与单测验证手册](dev-and-test.md)。

排障时禁止把功能测试的夹具结果当作线上真实数据；外部服务内部实现不可见，声明见[认知边界文档](boundary.md)。改错高危位置的历史清单见[高危修改清单](pitfalls-and-adr.md)。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增健康检查项：在 `nova/cmd/status.py` 增加检查函数并由 `check()`（`:375`）汇总 → 同步本页第 1 节与[部署与运行契约](deployment-and-runtime.md)的运维命令表。
2. 新增周期任务：用 `nova/manager.py:54` 导入的装饰器标注 → 确认服务级 `nova/service.py:273` 的委派链可用 → 同步本页第 3 节。
3. 改动资源上报字段：修改 `nova/compute/manager.py:6591` 前核对放置服务请求字典，见[放置服务下游契约](../integrations/downstream/placement.md)。
4. 新增通知事件：必须实现为版本化通知，禁止追加 `nova/rpc.py:250` 的旧式白名单，并更新[错误码字典](../contracts/error-codes.md)第 4 节。
5. 验证命令：执行 `python -m pytest nova/tests/functional -q` 与 `python -m pytest nova/tests/unit/test_service.py nova/tests/unit/test_rpc.py -q`，覆盖请求序列与通知序列化两条链路。
