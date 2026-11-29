---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [nova/compute/api.py, nova/compute/manager.py, nova/scheduler/manager.py, nova/network/neutronv2/api.py, nova/image/glance.py, nova/volume/cinder.py, nova/scheduler/client/report.py]
symbols: [Instance, RequestSpec, create, _create_image, _create_port_minimal, _convert_to_v2, attach, get_allocation_candidates, select_destinations]
upstream: [INDEX.md, overview/callchain-panorama.md, overview/business-architecture.md, contracts/api-reference.md]
downstream: [integrations/downstream/mysql.md, integrations/downstream/rabbitmq.md, integrations/downstream/keystone.md, integrations/downstream/glance.md, integrations/downstream/cinder.md, integrations/downstream/neutron.md, integrations/downstream/cells.md, integrations/downstream/placement.md]
---

# 上下游参数组装与字段映射矩阵

本页把「上游 HTTP/RPC 入参 → 中间编排层 → 下游请求字典 → 下游返回回填上游出参」的整条字段变形链收敛到一张可 O(1) 定位的矩阵。Nova 的创建实例主链路横跨鉴权、调度、镜像、网络、块存储、placement 与数据库，任一环节新增透传字段都必须按本页的映射顺序逐跳核对，否则会出现「参数进了 API 却没进下游请求字典」的断裂。术语精确符号先见[术语表](../overview/glossary.md)，完整调用链见[调用链全景](../overview/callchain-panorama.md)。

### 0.1 下游扇出拓扑速览

```mermaid
graph LR
    U["上游入口 API / RPC"] --> O["编排层 Manager"]
    O --> K["Keystone 鉴权"]
    O --> G["Glance 镜像"]
    O --> N["Neutron 网络"]
    O --> C["Cinder 卷"]
    O --> P["Placement 候选"]
    O --> M["MySQL 持久化"]
    O --> R["RabbitMQ 消息"]
    P --> O
    R --> O
```

## 1. 上游入口到下游扇出编排顺序表

| 上游入口（Action / 路由 / 任务） | 主编排函数（`路径:行号`） | 按序调用的下游封装方法链（含条件分支） | 短路与聚合规则 |
|---|---|---|---|
| `POST /servers` 创建实例 | `nova/compute/api.py:1584` (`create`) | `1. [鉴权] NovaKeystoneContext` → `2. [配额] quota.reserve` → `3. [镜像] image.show` → `4. [调度] scheduler.select_destinations` → `5. [网络] neutron.allocate_for_instance` → `6. [块存储] cinder.attach` → `7. [落库] instance_create` | 鉴权失败抛 401 立即中止；调度无候选主机抛 `NoValidHost` 回滚已预留配额 |
| `cast compute.build_instances` 到计算节点 | `nova/compute/manager.py:_build_instance` | `1. [placement] claim_resources` → `2. [网络] _setup_networks_on_host` → `3. [镜像] _create_image` → `4. [持久化] instance_update` | 任一前置步骤失败进入 `_destroy_instance` 清理并写 `task_state` 失败态 |
| `scheduler.select_destinations` 调度 | `nova/scheduler/manager.py:105` | `1. [placement] report_client.get_allocation_candidates` → `2. [过滤器] driver.select_destinations` → `3. [返回] Destination(host,nodename,limits)` | placement 返回 `None` 走安全降级；候选为空直接抛 `NoValidHost` |

---

## 2. 核心场景入参到出向字段级映射矩阵

### 场景一：创建实例时的网络端口字段变形

#### A. 上游入参字段到下游请求字典键映射

| 上游入参字段路径（类型） | 转换与默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `instance.uuid` (`str`) | 直接取 OVO 的 `uuid`，作为端口归属标识 | [`neutron`](downstream/neutron.md) `_create_port_minimal` | `port_req_body['port']['device_id']` (`str`) | `nova/network/neutronv2/api.py:375` |
| `fixed_ip` (`str`) | `str(fixed_ip)` 强制字符串化，仅非空时写入 | [`neutron`](downstream/neutron.md) `_create_port_minimal` | `port_req_body['port']['fixed_ips'][0]['ip_address']` (`str`) | `nova/network/neutronv2/api.py:377-379` |
| `network_id` (`str`) | 来自 `RequestSpec.networks` 的网络 UUID | [`neutron`](downstream/neutron.md) `_create_port_minimal` | `port_req_body['port']['network_id']` (`str`) | `nova/network/neutronv2/api.py:380` |
| 常量 `True` | 固定值注入，端口创建即启用 | [`neutron`](downstream/neutron.md) `_create_port_minimal` | `port_req_body['port']['admin_state_up']` (`bool`) | `nova/network/neutronv2/api.py:381` |
| `instance.project_id` (`str`) | 取实例租户 ID，与鉴权上下文隔离 | [`neutron`](downstream/neutron.md) `_create_port_minimal` | `port_req_body['port']['tenant_id']` (`str`) | `nova/network/neutronv2/api.py:382` |
| `security_group_ids` (`list[str]`) | `if security_group_ids:` 非空才写入 | [`neutron`](downstream/neutron.md) `_create_port_minimal` | `port_req_body['port']['security_groups']` (`list[str]`) | `nova/network/neutronv2/api.py:383-384` |
| `context` 隐式注入 | 生成身份头字典，含 token/user/tenant/roles | [`glance`](downstream/glance.md) `generate_identity_headers` | `X-Auth-Token`, `X-User-Id`, `X-Tenant-Id`, `X-Roles`, `X-Identity-Status` (`str`) | `nova/image/glance.py:96-103` |

#### B. 下游返回字典到本仓对象回填映射

| 下游返回键路径（类型） | 判空与格式转换逻辑 | 回填目标字段路径（类型） | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `port_response['port']['id']` (`str`) | 直接取，随后调用 `_ensure_no_port_binding_failure` 校验 | `VIF['id']`（写入实例网络信息） | `nova/network/neutronv2/api.py:388-389` |
| `image.status` / `image.deleted` | `not _is_image_available` 或 `show_deleted=False` 且 deleted 为真时抛 `ImageNotFound` | `ImageMeta` 字典的 `status` / `deleted` | `nova/image/glance.py:233-237` |
| `data['allocation_requests']` (`list[dict]`) | placement 200 时取；失败返回 `(None, None)` 安全降级 | `alloc_reqs` → `alloc_reqs_by_rp_uuid` | `nova/scheduler/client/report.py:342-344`；`nova/scheduler/manager.py:123-151` |

### 场景二：调度请求到 placement 候选查询的字段变形

| 上游入参字段路径（类型） | 转换逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `RequestSpec` (`OVO`) | `utils.resources_from_request_spec(spec_obj)` 按资源类聚合成 `{资源类名: 数量}` | [`placement`](downstream/placement.md) `get_allocation_candidates` | `resources` (`dict[str, int]`) | `nova/scheduler/manager.py:117-118` |
| `resources` 字典 | 排序后拼成 `资源类:数量` 逗号串 | [`placement`](downstream/placement.md) `get_allocation_candidates` | `qs_params['resources']` (`str`) | `nova/scheduler/client/report.py:333-338` |
| `consumer_uuid`（实例 UUID） | 作为 URL 路径段 | [`placement`](downstream/placement.md) `claim_resources` | `url = '/allocations/%s' % consumer_uuid` | `nova/scheduler/client/report.py:973` |

---

## 3. 通用字典拼装模式与符号级调用树

### 3.1 符号级条件调用树（创建实例主链）

```text
POST /servers -> nova/api/openstack/compute/servers.py create()
  ├─ [guard: 鉴权] nova/api/auth.py:72 NovaKeystoneContext.process_request(req)
  │    └─ [outbound] keystone.token_auth -> RequestContext.from_environ() -> req.environ['nova.context']
  ├─ [guard: 配额] nova/quota.py DbQuotaDriver.reserve(context, resources)
  ├─ [outbound] nova/image/glance.py:213 show({"X-Auth-Token":..., "X-Tenant-Id":...})
  ├─ [outbound] nova/scheduler/manager.py:105 select_destinations(spec_obj)
  │    └─ [outbound] nova/scheduler/client/report.py:315 get_allocation_candidates(resources) -> (alloc_reqs, provider_summaries)
  ├─ [outbound] nova/network/neutronv2/api.py:357 _create_port_minimal(port_req_body) -> port_response['port']['id']
  ├─ [outbound] nova/volume/cinder.py:371 attach(volume_id, instance_uuid, mountpoint)
  └─ [outbound] nova/db/sqlalchemy/api.py:1778 instance_create(values) -> Instance 行
```

### 3.2 公共信封构造器与并发汇聚器

- **身份头信封构造器**：`generate_identity_headers`（`nova/image/glance.py:96`）—— 固定写出 `X-Auth-Token` / `X-User-Id` / `X-Tenant-Id` / `X-Roles` / `X-Identity-Status` 五个键，所有镜像与部分计算下游复用。
- **端口请求构造器**：`_create_port_minimal`（`nova/network/neutronv2/api.py:357`）—— 先写 `device_id` 固定键，再按条件 `update` 可选键；对应[neutron 契约页](downstream/neutron.md)第 4 节展开全部键。
- **资源查询汇聚器**：`get_allocation_candidates`（`nova/scheduler/client/report.py:315`）—— 把资源字典排序拼接为单串，避免字典迭代顺序导致缓存指纹漂移。
- **对象序列化器**：`RequestContextSerializer`（`nova/rpc.py:122`）—— `serialize_context` 调 `context.to_dict()`（`nova/rpc.py:137`），`deserialize_context` 调 `RequestContext.from_dict`（`nova/rpc.py:140`），是跨进程字典变形的统一入口。

### 3.3 新增透传字段的标准改动链（Agent 检查清单）

1. 在入向 Schema 定义新字段与校验：`nova/api/openstack/compute/servers.py`。
2. 在 `RequestSpec` 或 `Instance` OVO 增加字段并提升 `VERSION`，提供 `obj_from_primitive` 兼容。
3. 在中间转换函数提取并映射键名与类型，例如 `_convert_to_v2`（`nova/image/glance.py:646`）。
4. 在下游封装方法写入请求字典，详见对应 `downstream/<目标>.md` 的「请求组装字典 Key 表」。
5. 如需回显，更新响应序列化函数与[契约 API 参考](../contracts/api/compute.md)。
6. 更新下游 Mock 夹具并运行 `python -m pytest nova/tests/unit -q`。

### 3.4 跨层字段变形的三条硬规则

第一，入向 DTO 与下游请求字典之间不允许「同名直传」的侥幸心理：几乎每个下游都会做一次键名或类型转换，例如镜像的 `is_public` 到 `visibility`、资源的字典到排序查询串、上下文对象到序列化字典。第二，任何条件写入的键都必须成对记录「写入条件」与「缺省行为」，Neutron 端口的 `fixed_ips`、`security_groups` 以及 MySQL 的 `extra`、`info_cache` 都采用「非空才写入、否则 pop 掉」的模式，漏记条件会让单测桩在缺省路径上失真。第三，返回解包必须标注判空与兜底：placement 候选查询失败返回 `(None, None)` 而非抛错，Glance 的 `locations` 缺省为空列表，Cinder 的 `attach_time` 固定填空串；Agent 改动这些下游时若忘记调用方会按「非 None」假设消费，就会在异常路径上触发空指针。以上规则对全部八类下游一致适用，逐键证据分别落在对应的下游契约专页中，本页只承担路由与顺序职责。

## 共变耦合与修改清单（Co-Change Playbook）

1. 给任一外部下游新增入参键：改该下游封装文件字典拼装 → 核对第 1 节扇出顺序表全部调用点传参 → 更新[完整拓扑](../integrations/index.md)与对页字典表 → 更新单测桩并执行 `python -m pytest nova/tests/unit -q`。
2. 修改入向 DTO 字段名：同步 `RequestSpec` 的 `obj_from_primitive`、本页第 2 节映射矩阵与[术语表](../overview/glossary.md)术语行。
3. 改动 OVO 字段类型：升 `VERSION` 并验证跨 RPC 序列化（`nova/rpc.py:137-141`），同步[异步任务与 Worker](../architecture/async-job-worker.md)的序列化边界。
4. 隐式陷阱：Neutron 端口键 `admin_state_up` 必须传布尔 `True` 而非字符串；Glance 的 `is_public` 在 v2 协议下必须改名为 `visibility` 且值为 `'public'`/`'private'`；placement 的候选查询串必须先排序再拼接，否则不同字典顺序会产生不同缓存指纹。本页所有字典键均已在对应下游页的精确表中逐键列出，禁止仅按记忆透传。
