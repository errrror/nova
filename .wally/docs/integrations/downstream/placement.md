---
kind: downstream-contract
scope: placement-api
status: draft
origin: generated
source_paths: [nova/api/openstack/placement/handlers/resource_provider.py, nova/api/openstack/placement/handlers/allocation.py, nova/api/openstack/placement/handlers/allocation_candidate.py, nova/api/openstack/placement/handlers/inventory.py, nova/scheduler/client/report.py, nova/scheduler/manager.py, nova/objects/resource_provider.py, nova/conf/placement.py]
symbols: [ResourceProvider, Inventory, Allocation, ResourceClass, AllocationRequestResource, AllocationRequest, SchedulerReportClient, get_allocation_candidates, claim_resources, select_destinations]
upstream: [integrations/index.md, integrations/topology-and-mapping.md, business/scheduling.md]
downstream: []
---

# 下游出向接口契约：`Placement`（资源调度 API）

Placement 是中心化的资源账本，Nova 调度器通过 HTTP REST 查询候选资源提供者并写入分配记录。本仓有两侧实现：服务端是 `nova/api/openstack/placement/handlers/` 下的 WSGI 处理器，客户端是 `nova/scheduler/client/report.py` 的 `SchedulerReportClient`，领域对象是 `nova/objects/resource_provider.py` 的版本化类。本页展开候选查询的查询串字典、分配请求字典与返回解包。术语见[术语表](../../overview/glossary.md)，调度流程见[调度业务流](../../business/scheduling.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值或规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | 客户端 `nova/scheduler/client/report.py`；服务端 `nova/api/openstack/placement/handlers/` | `nova/scheduler/client/report.py:226` |
| 底层传输基类 | `keystoneauth1` session + `requests`（`get`/`post`/`put`/`delete`） | `nova/scheduler/client/report.py:252-301` |
| 端点发现配置 | `[placement] os_region_name` / `os_interface` + keystoneauth session/auth 选项 | `nova/conf/placement.py:22`；`:31`；`:39-43` |
| 公共请求信封格式 | `GET /allocation_candidates?resources=<rc:amount,...>` + JSON body（分配） | `nova/scheduler/client/report.py:333-340`；`:973-975` |
| 候选查询微版本 | `version='1.10'` | `nova/scheduler/client/report.py:341` |
| 公共成功判定条件 | HTTP 200 取 `resp.json()`；非 200 返回 `(None, None)` 安全降级 | `nova/scheduler/client/report.py:342-354` |
| 领域对象 | `ResourceProvider` / `Inventory` / `Allocation` / `ResourceClass` | `nova/objects/resource_provider.py:392`；`:1370`；`:1470`；`:1986` |

---

## 2. 本仓上游调用方反查表

> 修改任一方法签名或字典键前，必须逐一核对以下调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流或接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `get_allocation_candidates` | `nova/scheduler/manager.py:105` `select_destinations` | [调度业务流](../../business/scheduling.md) | `nova/scheduler/client/report.py:315`；`nova/scheduler/manager.py:122-123` |
| `claim_resources` | compute 节点 claim 流程 | [调度业务流](../../business/scheduling.md) | `nova/scheduler/client/report.py:942` |
| `update_compute_node` | compute 节点资源上报 | [资源提供者领域模型](../../business/domain-models/resource-provider.md) | `nova/scheduler/client/report.py:886` |
| `set_inventory_for_provider` | compute 节点 inventory 同步 | [资源提供者领域模型](../../business/domain-models/resource-provider.md) | `nova/scheduler/client/report.py:764` |
| `list_allocation_candidates` (handler) | Placement WSGI 路由 | [其它 API 契约](../../contracts/api/other-apis.md) | `nova/api/openstack/placement/handlers/allocation_candidate.py:155` |
| `_serialize_allocations_for_consumer` (handler) | `GET /allocations/{consumer_uuid}` | [其它 API 契约](../../contracts/api/other-apis.md) | `nova/api/openstack/placement/handlers/allocation.py:107` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 幂等与重试 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `get_allocation_candidates(context, resources)` | `GET /allocation_candidates` | 读 | 失败安全降级 | `nova/scheduler/client/report.py:315` |
| 2 | `claim_resources(consumer_uuid, alloc_request, project_id, user_id, attempt=0)` | `PUT /allocations/{consumer_uuid}` | 写 | 最多重试 3 次并发更新 | `nova/scheduler/client/report.py:942` |
| 3 | `put_allocations(rp_uuid, consumer_uuid, alloc_data, project_id, ...)` | `PUT /allocations/{consumer_uuid}` | 写 | 幂等覆盖 | `nova/scheduler/client/report.py:1107` |
| 4 | `set_inventory_for_provider(rp_uuid, rp_name, inv_data)` | `PUT /inventory` | 写 | 带 generation 乐观锁 | `nova/scheduler/client/report.py:764` |
| 5 | `update_compute_node(compute_node)` | provider + inventory 上报 | 写 | 幂等 | `nova/scheduler/client/report.py:886` |
| 6 | `delete_allocation_for_instance(uuid)` | `DELETE /allocations/{uuid}` | 写 | 幂等 | `nova/scheduler/client/report.py:1155` |
| 7 | `list_allocation_candidates(req)` (handler) | 候选查询服务端 | 读 | 幂等 | `nova/api/openstack/placement/handlers/allocation_candidate.py:155` |

---

## 4. 逐方法请求字典与响应解包契约

### 4.1 `get_allocation_candidates` → `GET /allocation_candidates`（`nova/scheduler/client/report.py:315-354`）

#### A. 发往下游的组装字典表（Outbound Query Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值或固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `resources` (`dict[str, int]`) | 入参 | 必填 | — | `utils.resources_from_request_spec(spec_obj)` 产出 | `nova/scheduler/manager.py:117-118` |
| `resource_query` (`str`) | 必填 | — | 排序拼接 `"%s:%s" % (rc, amount)` | `",".join(sorted(...))`，排序保证缓存指纹稳定 | `nova/scheduler/client/report.py:333-335` |
| `qs_params['resources']` (`str`) | 必填 | — | `resource_query` | 查询串参数字典 | `nova/scheduler/client/report.py:336-338` |
| `url` (`str`) | 必填 | — | `"/allocation_candidates?%s" % parse.urlencode(qs_params)` | URL 编码 | `nova/scheduler/client/report.py:340` |
| `version` | `str` | 必填 | `'1.10'` | `self.get(url, version='1.10')` | `nova/scheduler/client/report.py:341` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径（类型） | 本仓提取与兜底规则 | 回填目标字段路径（类型） | 解包行号 |
|---|---|---|---|
| `resp.json()['allocation_requests']` (`list[dict]`) | HTTP 200 时取；失败返回 `(None, None)` | `alloc_reqs` | `nova/scheduler/client/report.py:342-344`；`:354` |
| `resp.json()['provider_summaries']` (`dict`) | 以 provider UUID 为键的 inventory/capacity 字典 | `provider_summaries` | `nova/scheduler/client/report.py:344` |
| `ar['allocations'][i]['resource_provider']['uuid']` (`str`) | 遍历分配请求按 provider UUID 分组 | `alloc_reqs_by_rp_uuid[rp_uuid]` | `nova/scheduler/manager.py:142-151` |
| `alloc_reqs` 为空 | 记录日志后抛 `NoValidHost` | 调度门禁 | `nova/scheduler/manager.py:133-136` |

### 4.2 `claim_resources` → `PUT /allocations/{consumer_uuid}`（`nova/scheduler/client/report.py:942-1009`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值或固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `consumer_uuid` (`str`) | 必填 | — | 实例 UUID | 作为 URL 路径段 `'/allocations/%s' % consumer_uuid` | `:973` |
| `ar` (`dict`) | 必填 | — | `copy.deepcopy(alloc_request)` | 深拷贝避免修改调度循环共享的请求对象 | `:972` |
| `payload` (`dict`) | 必填 | — | `ar` | `payload = ar`，直接作为 PUT body | `:975` |
| `project_id` / `user_id` | 必填 | — | 入参 | 用于分配记录归属 | `:942-943` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径（类型） | 本仓提取与兜底规则 | 回填目标字段路径（类型） | 解包行号 |
|---|---|---|---|
| `r.status_code == 200` 时的现有 allocations | 判定是否为迁移场景，构造「doubled-up」分配 | 迁移期间源+目标双占 | `:980-981` |
| 并发更新冲突 | `attempt` 递归重试至多 3 次 | 成功或返回 `False` | `:958-959` |
| `claim_resources` 返回值 | `True` 表示分配成功 | 调度 claim 结果 | `:968` |

#### C. 服务端对象与序列化对应表

| Placement REST 资源 | 服务端 Handler（`路径:行号`） | 本仓领域对象（`路径:行号`） |
|---|---|---|
| resource provider | `nova/api/openstack/placement/handlers/allocation_candidate.py` / `nova/api/openstack/placement/handlers/resource_provider.py:175` (`get_resource_provider`) | `nova/objects/resource_provider.py:392` (`ResourceProvider`) |
| inventory | `nova/api/openstack/placement/handlers/inventory.py:207` (`create_inventory`) | `nova/objects/resource_provider.py:1370` (`Inventory`) |
| allocation | `nova/api/openstack/placement/handlers/allocation.py:159` (`list_for_consumer`)、`:214` (`_set_allocations`) | `nova/objects/resource_provider.py:1470` (`Allocation`) |
| resource class | `nova/api/openstack/placement/handlers/resource_class.py:70` (`create_resource_class`) | `nova/objects/resource_provider.py:1986` (`ResourceClass`) |
| allocation request | `nova/api/openstack/placement/handlers/allocation_candidate.py:48` (`_transform_allocation_requests`) | `nova/objects/resource_provider.py:2315` (`AllocationRequestResource`)、`:2327` (`AllocationRequest`) |

---

### 4.3 服务端处理器微版本与领域序列化的补充契约

Placement 服务端每个 handler 用 `@microversion.version_handler` 声明支持的版本区间，例如 `list_allocation_candidates` 仅响应 `1.10` 及以上（`nova/api/openstack/placement/handlers/allocation_candidate.py:153`），`create_resource_class` 从 `1.2` 起（`nova/api/openstack/placement/handlers/resource_class.py:68`），`put_trait` 从 `1.6` 起（`nova/api/openstack/placement/handlers/trait.py:93`），`get_total_usages` 从 `1.9` 起（`nova/api/openstack/placement/handlers/usage.py:92`）。客户端请求版本低于门槛会被拒绝，因此新增字段时必须同时评估服务端微版本与客户端 `version=` 参数。`_transform_allocation_requests`（`nova/api/openstack/placement/handlers/allocation_candidate.py:48`）与 `_transform_provider_summaries`（`:92`）把内部 OVO 转成 REST 响应字典，`_transform_allocation_candidates`（`:135`）负责总装；反向的 `AllocationRequestResource`/`AllocationRequest`（`nova/objects/resource_provider.py:2315`/`:2327`）则是调度侧构造请求的结构，两侧任一字段变动都要成对更新。inventory 的 `_extract_inventory`（`nova/api/openstack/placement/handlers/inventory.py:121`）从请求体抽取字段并交给 `_make_inventory_object`（`:145`）构造 `Inventory` OVO，`total`、`reserved`、`max_unit` 等容量字段的类型约束在对象层校验。还有 `nova/api/openstack/placement/handlers/aggregate.py:47` 的聚合关系、`nova/api/openstack/placement/handlers/trait.py:92` 的特征标签、`nova/api/openstack/placement/handlers/root.py:23` 的根资源，它们不参与调度主链但构成完整 API 面，登记见[其它 API 契约](../../contracts/api/other-apis.md)。验证命令为 `python -m pytest nova/tests/unit/api/openstack/placement nova/tests/unit/scheduler/client -q`。

## 5. 符号级调用树

```text
nova/scheduler/manager.py:105 select_destinations(ctxt, spec_obj)
  ├─ resources = utils.resources_from_request_spec(spec_obj) (:117-118)
  ├─ [if driver.USES_ALLOCATION_CANDIDATES]
  │    └─ [outbound] nova/scheduler/client/report.py:315 get_allocation_candidates(resources)
  │         ├─ resource_query = ",".join(sorted("%s:%s" % ...)) (:333-335)
  │         ├─ [outbound] self.get("/allocation_candidates?...", version='1.10') (:340-341)
  │         └─ [return] data['allocation_requests'], data['provider_summaries'] (:342-344)
  ├─ alloc_reqs_by_rp_uuid 按 provider UUID 分组 (:142-151)
  └─ driver.select_destinations(ctxt, spec_obj, ..., alloc_reqs_by_rp_uuid, provider_summaries)
资源上报 -> nova/scheduler/client/report.py:764 set_inventory_for_provider(rp_uuid, rp_name, inv_data)
  └─ [outbound] PUT /inventory (带 generation 乐观锁)
```

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增候选查询参数：改 `nova/scheduler/client/report.py:333-340` 查询串组装 → 服务端同步 `nova/api/openstack/placement/handlers/allocation_candidate.py:155` `list_allocation_candidates` 解析 → 更新[调度业务流](../../business/scheduling.md)与[其它 API 契约](../../contracts/api/other-apis.md)。
2. 修改分配请求结构：改 `nova/scheduler/client/report.py:972-975` 的 `payload` → 同步 `nova/objects/resource_provider.py:2315-2327` 的 `AllocationRequestResource`/`AllocationRequest` OVO 字段与 `VERSION` → 更新单测夹具。
3. 改动 placement 端点发现：核对 `nova/conf/placement.py:22-43` 的 `[placement]` 组与 keystoneauth session/auth 选项，同步[配置字典](../../contracts/configuration.md)与[keystone 契约](keystone.md)服务目录消费点。
4. 隐式陷阱：`resource_query` 必须先排序再拼接，否则字典顺序变化会产生不同缓存指纹；`get_allocation_candidates` 失败返回 `(None, None)` 而非抛错，调度器必须显式判空；`claim_resources` 深拷贝 `alloc_request`，因为同一请求会被多个实例 claim 复用；迁移场景会构造源+目标双占的「doubled-up」分配；inventory 更新依赖 provider generation 乐观锁，generation 过期会冲突重试。所有键已在上方精确表逐键列出，禁止按记忆透传。
