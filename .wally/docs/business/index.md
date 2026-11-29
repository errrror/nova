---
kind: panorama
scope: business-index
status: draft
origin: generated
source_paths: [nova/compute/api.py, nova/compute/manager.py, nova/scheduler/manager.py, nova/quota.py, nova/cells/manager.py, nova/compute/task_states.py]
symbols: [create, build_and_run_instance, select_destinations, DbQuotaDriver, proxy_rpc_to_manager]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/instance-lifecycle.md, business/scheduling.md, business/domain-models/index.md]
---

# 业务流程总表（WF-* 全量索引）

收录本仓 12 条核心业务工作流，按「工作流 → 入口接口 → 状态机 → 错误码 → 领域模型」交叉索引。业务触发角色与全局不变量见[业务架构](../overview/business-architecture.md)，主干时序见[调用链全景](../overview/callchain-panorama.md)，领域实体字段见[领域模型总表](domain-models/index.md)。

## 1. 全量工作流清单

| ID | 工作流 | 入口（`路径:行号`） | 主责组件 | 关键状态 | 正文 |
|---|---|---|---|---|---|
| `WF-01` | 创建实例 | `nova/compute/api.py:1584` `create` | compute + conductor + scheduler | `SCHEDULING → NETWORKING → SPAWNING → ACTIVE` | [实例生命周期](instance-lifecycle.md) |
| `WF-02` | 删除实例 | `nova/compute/rpcapi.py:1014` `terminate_instance` | compute | `DELETING → 记录删除` | [实例生命周期](instance-lifecycle.md) |
| `WF-03` | 调度选宿主 | `nova/scheduler/manager.py:105` `select_destinations` | scheduler + placement | `Destination(host,nodename,limits)` | [调度流程](scheduling.md) |
| `WF-04` | 冷迁移/resize | `nova/compute/manager.py:3829` `resize_instance` | compute + conductor | `RESIZE_PREP → RESIZE_MIGRATING → RESIZE_FINISH` | [迁移模型](domain-models/migration.md) |
| `WF-05` | 热迁移 | `nova/compute/manager.py:5442` `live_migration` | compute | `MIGRATING → ACTIVE` | [实例生命周期](instance-lifecycle.md) |
| `WF-06` | rebuild / rescue | `nova/compute/manager.py:2678` `rebuild_instance` | compute + Glance | `REBUILDING → REBUILD_SPAWNING → ACTIVE` | [实例生命周期](instance-lifecycle.md) |
| `WF-07` | 卷挂载/分离 | `nova/compute/rpcapi.py:447` `attach_volume` | compute + Cinder | volume attachment 建立/解除 | [Cinder 契约](../integrations/downstream/cinder.md) |
| `WF-08` | 网络端口分配 | `nova/compute/manager.py:1427` `_allocate_network` | compute + Neutron | instance info_cache 写入 VIF | [Neutron 契约](../integrations/downstream/neutron.md) |
| `WF-09` | 快照/备份 | `nova/compute/manager.py:3105` `snapshot_instance` | compute + Glance | `IMAGE_SNAPSHOT*` → 镜像可用 | [Glance 契约](../integrations/downstream/glance.md) |
| `WF-10` | 配额预留与回收 | `nova/quota.py:41` `DbQuotaDriver` | 全链路 | reservation 提交/rollback | [配置手册](../contracts/configuration.md) |
| `WF-11` | 周期资源上报 | `nova/compute/manager.py:6591` `update_available_resource` | compute | compute_nodes + placement inventory 更新 | [核心引擎](../architecture/core-engine.md) |
| `WF-12` | cell 内 RPC 代理 | `nova/cells/manager.py:314` `proxy_rpc_to_manager` | cells v1 | 下层 cell 结果回传上层 | [Cells 契约](../integrations/downstream/cells.md) |

## 2. 工作流 ↔ 接口 ↔ 错误码交叉索引

| 工作流 | 主要入向接口 | 主要出向下游 | 典型错误码 / 异常 | 领域实体 |
|---|---|---|---|---|
| `WF-01` | `POST /servers`、`nova/compute/api.py:1584` | Neutron create_port、Glance、Placement | `QuotaExceededError`、`ImageNotFound`、`NoValidHost`、`PortBindingFailed` | [Instance](domain-models/instance.md)、[Allocation](domain-models/resource-provider.md) |
| `WF-02` | `DELETE /servers/{id}`、`:1014` | Cinder detach、Neutron delete_port | `InstanceNotFound`、`InvalidInstanceState` | [Instance](domain-models/instance.md) |
| `WF-03` | conductor RPC `select_destinations` | Placement `get_allocation_candidates` | `NoValidHost(reason="")` (`nova/scheduler/manager.py:137`) | [AllocationRequest](domain-models/resource-provider.md) |
| `WF-04` | `nova/compute/rpcapi.py:868` `resize_instance` | Conductor + 目标 compute | `NoValidHost`、`MigrationNotFound` | [Migration](domain-models/migration.md) |
| `WF-05` | `nova/compute/rpcapi.py:680` `live_migration` | 目的 compute + libvirt | `MigrationPreCheckError`、`InstanceNotFound` | [Migration](domain-models/migration.md) |
| `WF-06` | `nova/compute/rpcapi.py:789` `rebuild_instance` | Glance show/download | `ImageNotFound`、`Invalid` | [Instance](domain-models/instance.md) |
| `WF-07` | `nova/compute/rpcapi.py:447` `attach_volume` | Cinder `initialize_connection` (`:407`) | `VolumeNotFound`、`InvalidVolume` | [Instance](domain-models/instance.md) |
| `WF-08` | `nova/compute/manager.py:1427` | Neutron create_port | `PortLimitExceeded`、`NoMoreFixedIps`、`FixedIpAlreadyInUse` | [Instance](domain-models/instance.md) |
| `WF-09` | `nova/compute/rpcapi.py:983` `snapshot_instance` | Glance create (`:377`) | `ImageNotFound` 翻译异常 | [Instance](domain-models/instance.md) |
| `WF-10` | 所有资源分配前 | MySQL quota 表 | `QuotaExceededError` | — |
| `WF-11` | 周期定时器 | Placement inventory、MySQL compute_nodes | `ComputeHostNotFound` | [ResourceProvider](domain-models/resource-provider.md) |
| `WF-12` | cells RPC | 下层 cell MQ | `MessagingTimeout` | [Instance](domain-models/instance.md) |

完整错误字典见 [`contracts/error-codes.md`](../contracts/error-codes.md)，完整入向端点见 [`contracts/api-reference.md`](../contracts/api-reference.md)。

## 3. 状态机速查

| 稳定态（`nova/compute/vm_states.py`） | 关键中间态（`nova/compute/task_states.py`） | 可达工作流 |
|---|---|---|
| `ACTIVE` | `SCHEDULING` / `NETWORKING` / `SPAWNING` / `REBOOTING` / `RESIZE_*` / `MIGRATING` | `WF-01/03/04/05/06` |
| `SHUTDOWN` | `POWERING_OFF` / `POWERING_ON` | `WF-01/02` 衍生动作 |
| `PAUSED` / `SUSPENDED` | `PAUSING` / `SUSPENDING` / `RESUMING` | `WF-02` 衍生动作 |
| `RESCUED` | `RESCUING` / `UNRESCUING` | `WF-06` |
| `SHELVED` | `SHELVING` / `SHELVING_IMAGE_UPLOADING` | `WF-09` 衍生动作 |
| `ERROR` | 以 `*_ERROR` / 异常结束 | 所有工作流的失败出口 |

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增工作流：分配 `WF-*` ID → 写对应 `business/<workflow>.md` → 更新本页 §1/§2 → 同步 [`overview/business-architecture.md`](../overview/business-architecture.md) 总表。
2. 修改状态字面量：联动 [`overview/glossary.md`](../overview/glossary.md)、对应流程页状态机、[`contracts/error-codes.md`](../contracts/error-codes.md)。
3. 修改入口接口：更新 [`contracts/api-reference.md`](../contracts/api-reference.md) 与本页 §2 交叉索引。
4. 工作流改动后必须跑对应模块单测（映射见 [`operations/dev-and-test.md`](../operations/dev-and-test.md)）。
