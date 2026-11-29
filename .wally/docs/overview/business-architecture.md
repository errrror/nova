---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [nova/compute/api.py, nova/compute/manager.py, nova/scheduler/manager.py, nova/quota.py, nova/context.py, nova/policy.py, nova/compute/task_states.py, nova/compute/vm_states.py]
symbols: [RequestContext, compute_api.create, SchedulerManager.select_destinations, DbQuotaDriver, InstanceTaskState, VmState]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [business/index.md, business/instance-lifecycle.md, business/scheduling.md]
---

# 业务架构全景

从「谁触发、想达成什么业务结果」视角描述 Nova：终端用户通过 Compute API 管理虚机生命周期，运维通过 CLI 管理宿主机/聚合/服务，内部服务通过 RPC 与周期任务驱动编排。所有业务动作最终落到 `nova/compute/api.py` 的公共方法与 `nova/compute/manager.py` 的 RPC 端点；本页给出触发角色、业务域、`WF-*` 工作流总表与全局不变量。术语定义见[术语映射表](glossary.md)，链路细节见[调用链全景](callchain-panorama.md)。

## 1. 触发角色与入口通道

| 触发角色 | 入口通道（`路径:行号`） | 典型意图 | 同步性 |
|---|---|---|---|
| 租户终端用户 | `nova/api/openstack/compute/servers.py` → `nova/compute/api.py:1584` `create` | 创建/删除/查询虚机、挂载卷、快照 | 建机 API 同步返回，后台异步落地 |
| 租户终端用户 | `nova/api/openstack/compute/servers.py` `@wsgi.action` 分支 | reboot/resize/evacuate 等动作 | 多数 202 异步 |
| 云管理员 | `setup.cfg:60` `nova-manage = nova.cmd.manage:main` | cell 管理、DB 迁移、宿主维护 | CLI 同步执行 |
| 云管理员 | `setup.cfg:69` `nova-status = nova.cmd.status:main` | 服务健康与升级检查 | CLI 同步检查 |
| 内部服务（conductor/scheduler/cells） | `nova/compute/rpcapi.py:34` `RPC_TOPIC="compute"` 上的 cast/call | 跨服务编排、调度、cell 路由 | cast 异步、call 同步 |
| 系统时钟 | `nova/service.py:194` `add_dynamic_timer(periodic_tasks)` | 资源上报、配额过期、服务心跳 | 周期异步 |

所有用户态入口先经 `nova/context.py` `RequestContext` 注入项目/用户/角色，再到 `nova/policy.py` 的策略执行器；禁止在编排层绕过上下文直接访问资源。

## 2. 业务域划分

| 业务域 | 核心能力 | 主责模块 | 关联下游 |
|---|---|---|---|
| 实例生命周期 | 创建、删除、reboot/rebuild/resize、rescue/shelve、快照 | `nova/compute/api.py`、`nova/compute/manager.py` | [Glance](../integrations/downstream/glance.md)、[Cinder](../integrations/downstream/cinder.md)、[Neutron](../integrations/downstream/neutron.md) |
| 调度与资源放置 | 过滤/权重选宿主、placement 分配候选 | `nova/scheduler/manager.py:105`、`nova/scheduler/filter_scheduler.py:46` | [Placement](../integrations/downstream/placement.md)、[MySQL](../integrations/downstream/mysql.md) |
| 多租户与配额 | 项目级资源限额与预留、计数回收 | `nova/quota.py:41` `DbQuotaDriver` | [MySQL](../integrations/downstream/mysql.md) |
| 网络接入 | 端口创建/绑定、浮动 IP、安全组 | `nova/network/neutronv2/api.py:357` `_create_port_minimal` | [Neutron](../integrations/downstream/neutron.md) |
| 存储接入 | 卷挂载/分离、卷快照、加密元数据 | `nova/volume/cinder.py:371` `attach` | [Cinder](../integrations/downstream/cinder.md) |
| 宿主机运维 | 聚合管理、服务禁用/维护模式、资源上报 | `nova/compute/api.py` aggregate/host 类方法、`nova/compute/resource_tracker.py` | [RabbitMQ](../integrations/downstream/rabbitmq.md) |
| 分层路由（cells v1） | 上层 cell 向下层 cell 代理 RPC | `nova/cells/manager.py:184` `build_instances`、`:314` `proxy_rpc_to_manager` | [Cells](../integrations/downstream/cells.md) |

## 3. `WF-*` 工作流总表

> 每条工作流均有独立正文页，入口为[业务流程总表](../business/index.md)；状态机与精确阈值见对应流程页。

| 工作流 ID | 名称 | 起点（`路径:行号`） | 终点/关键状态 | 主责组件 | 详情 |
|---|---|---|---|---|---|
| `WF-01` | 创建实例 | `nova/compute/api.py:1584` `create` | `vm_state=ACTIVE` / `task_state=None` | compute + conductor + scheduler | [instance-lifecycle](../business/instance-lifecycle.md) |
| `WF-02` | 删除实例 | `nova/compute/rpcapi.py:1014` `terminate_instance` | 记录删除、卷/端口回收 | compute | [instance-lifecycle](../business/instance-lifecycle.md) |
| `WF-03` | 调度选宿主 | `nova/scheduler/manager.py:105` `select_destinations` | `Destination(host,nodename,limits)` | scheduler | [scheduling](../business/scheduling.md) |
| `WF-04` | 冷迁移/resize | `nova/compute/manager.py:3829` `resize_instance` | `Migration` 记录完成 | compute + conductor | [migration 模型](../business/domain-models/migration.md) |
| `WF-05` | 热迁移 | `nova/compute/manager.py:5442` `live_migration` | 源/目的宿主机切换 | compute | [instance-lifecycle](../business/instance-lifecycle.md) |
| `WF-06` | rebuild / rescue | `nova/compute/manager.py:2678` `rebuild_instance` | 镜像重建完成 | compute + Glance | [instance-lifecycle](../business/instance-lifecycle.md) |
| `WF-07` | 卷挂载/分离 | `nova/compute/rpcapi.py:447` `attach_volume` | volume attachment 建立/解除 | compute + Cinder | [Cinder 契约](../integrations/downstream/cinder.md) |
| `WF-08` | 网络端口分配 | `nova/compute/manager.py:1427` `_allocate_network` | VIF 列表写入 instance info_cache | compute + Neutron | [Neutron 契约](../integrations/downstream/neutron.md) |
| `WF-09` | 快照/备份 | `nova/compute/manager.py:3105` `snapshot_instance` | Glance 镜像可用 | compute + Glance | [Glance 契约](../integrations/downstream/glance.md) |
| `WF-10` | 配额预留与回收 | `nova/quota.py:41` `DbQuotaDriver` | reservation 提交/rollback | 全链路 | [配置手册](../contracts/configuration.md) |
| `WF-11` | 周期资源上报 | `nova/compute/manager.py:6591` `update_available_resource` | compute_nodes 更新 + placement inventory | compute | [capabilities 总表](../architecture/core-engine.md) |
| `WF-12` | cell 内 RPC 代理 | `nova/cells/manager.py:314` `proxy_rpc_to_manager` | 下层 cell 执行结果回传 | cells v1 | [Cells 契约](../integrations/downstream/cells.md) |

## 4. 全局不变量（Invariants）

1. **项目隔离**：任何实例/卷/端口查询必须带 `RequestContext.project_id`；管理员越权路径需显式 `is_admin` 且经 policy 校验（`nova/context.py`）。
2. **状态机闭环**：`task_state` 非空期间禁止对同一实例并发发起冲突动作；稳定态由 `nova/compute/vm_states.py` 定义，中间态由 `nova/compute/task_states.py:29` 起定义，二者必须同步推进。
3. **配额先行**：资源分配前必须完成 `DbQuotaDriver` 预留（`nova/quota.py:41`），失败路径必须调用 quota rollback，否则配额泄漏。
4. **调度与落地分离**：scheduler 只返回 `Destination`（`nova/objects/request_spec.py:614`），实际 claim 由 compute 侧 `nova/compute/claims.py` 完成；禁止在 API 进程直接指定宿主。
5. **跨 RPC 只用 OVO**：所有跨进程实体必须可序列化为 `NovaObject`（`nova/objects/base.py:84`），compute 侧写操作经 indirection 转 conductor，禁止 compute 直连 DB（`nova/cmd/compute.py:53`）。
6. **下游错误翻译**：Neutron/Glance/Cinder 抛出的客户端异常必须在业务封装层翻译为 Nova 异常（如 `nova/network/neutronv2/api.py:399-425`），禁止原始下游异常穿透到 API 层。
7. **幂等与重试边界**：RPC cast 失败不重试业务副作用；`GlanceClientWrapper.call`（`nova/image/glance.py:151`）仅对只读幂等调用做有限重试。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增业务动作：先定 `WF-*` 编号与状态机 → 实现 `nova/compute/api.py` 公共方法 → 补 `nova/compute/manager.py` RPC 端点 → 更新[业务流程总表](../business/index.md)与本页 §3。
2. 修改全局不变量：必须联动 [`overview/system-architecture.md`](system-architecture.md) 分层红线、[`operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) 雷区清单与 [`contracts/error-codes.md`](../contracts/error-codes.md) 错误翻译。
3. 调整配额语义：改 `nova/quota.py` 驱动 → 同步 [`business/instance-lifecycle.md`](../business/instance-lifecycle.md) rollback 分支 → 跑配额相关单测。
4. 新增下游系统：按 [`integrations/index.md`](../integrations/index.md) 注册下游契约页，并在本页 §2 业务域补一行。
