---
kind: downstream-contract
scope: neutron-network
status: draft
origin: generated
source_paths: [nova/network/neutronv2/api.py, nova/conf/neutron.py]
symbols: [ClientWrapper, get_client, API, _create_port_minimal, _update_port, allocate_for_instance, deallocate_for_instance, add_network_to_project, get_dns_domains]
upstream: [integrations/index.md, integrations/topology-and-mapping.md, business/instance-lifecycle.md]
downstream: []
---

# 下游出向接口契约：`Neutron`（网络服务）

Nova 通过 Neutron 为实例创建端口、分配/释放网络、查询 DNS 域，业务封装集中在 `nova/network/neutronv2/api.py`，底层是 `neutronclient`（`ClientWrapper` 继承 `clientv20.Client`）。本页展开最关键的 `_create_port_minimal` 真实请求字典——这是「端口请求信封」的权威结构，任何网络字段透传都必须逐键核对。成功判定为 `create_port` 返回 `port_response['port']['id']` 且通过绑定失败校验。网络术语见[术语表](../../overview/glossary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值或规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `nova/network/neutronv2/api.py`（端口请求字典拼装与解包层） | `nova/network/neutronv2/api.py:231` |
| 底层传输基类 | `ClientWrapper(clientv20.Client)`，经 `get_client` 构造 | `nova/network/neutronv2/api.py:78`；`:122` |
| 端点发现 | 通过 Keystone 服务目录（见[keystone 契约](keystone.md)） | `nova/network/neutronv2/api.py:122` |
| 区域配置键 | `[neutron] region_name`（`StrOpt`） | `nova/conf/neutron.py:40` |
| 元数据代理配置 | `[neutron] service_metadata_proxy` / `metadata_proxy_shared_secret` | `nova/conf/neutron.py:83`；`:94` |
| 扩展同步配置 | `[neutron] extension_sync_interval` | `nova/conf/neutron.py:70` |
| 公共请求信封格式 | `port_client.create_port({'port': {...}})` | `nova/network/neutronv2/api.py:386` |
| 公共成功判定条件 | `port_response['port']` 存在且 `_ensure_no_port_binding_failure` 通过 | `nova/network/neutronv2/api.py:388-391` |

---

## 2. 本仓上游调用方反查表

> 修改任一方法签名或端口字典键前，必须逐一核对以下调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流或接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `allocate_for_instance` | `nova/compute/manager.py` `_setup_networks_on_host` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/network/neutronv2/api.py:801` |
| `_create_port_minimal` | `allocate_for_instance` → `_create_ports_for_instance` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/network/neutronv2/api.py:357` |
| `_update_port` | `_update_ports_for_instance` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/network/neutronv2/api.py:427` |
| `deallocate_for_instance` | `nova/compute/manager.py` 删除/迁移流程 | [实例生命周期](../../business/instance-lifecycle.md) | `nova/network/neutronv2/api.py:1167` |
| `add_network_to_project` | `nova/network/api.py` | [其它 API 契约](../../contracts/api/other-apis.md) | `nova/network/neutronv2/api.py:2122` |
| `get_dns_domains` | `nova/network/api.py` | [其它 API 契约](../../contracts/api/other-apis.md) | `nova/network/neutronv2/api.py:2374` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标方法 | 读写类型 | 幂等与重试 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `get_client(context, admin=False)` | 构造 Neutron 客户端 | 初始化 | 幂等 | `nova/network/neutronv2/api.py:122` |
| 2 | `_create_port_minimal(port_client, instance, network_id, fixed_ip=None, security_group_ids=None)` | `create_port` | 写 | 失败时 `delete_port` 回滚 | `nova/network/neutronv2/api.py:357` |
| 3 | `_update_port(port_client, instance, port_id, port_req_body)` | `update_port` | 写 | 幂等覆盖 | `nova/network/neutronv2/api.py:427` |
| 4 | `allocate_for_instance(context, instance, vpn, ...)` | 批量建端口 | 写 | 非幂等 | `nova/network/neutronv2/api.py:801` |
| 5 | `deallocate_for_instance(context, instance, ...)` | 批量删端口 | 写 | 幂等 | `nova/network/neutronv2/api.py:1167` |
| 6 | `add_network_to_project(context, project_id, network_uuid=None)` | `create_network` | 写 | 非幂等 | `nova/network/neutronv2/api.py:2122` |
| 7 | `get_dns_domains(context)` | `list_dns_domains` | 读 | 幂等 | `nova/network/neutronv2/api.py:2374` |

---

## 4. 逐方法请求字典与响应解包契约

### 4.1 `_create_port_minimal` → Neutron `create_port`（`nova/network/neutronv2/api.py:357-425`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

```json
{
  "port": {
    "device_id": "instance.uuid",
    "fixed_ips": [{"ip_address": "str(fixed_ip)"}],
    "network_id": "network_id",
    "admin_state_up": true,
    "tenant_id": "instance.project_id",
    "security_groups": ["security_group_ids"]
  }
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值或固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `port_req_body['port']['device_id']` | `str` | 必填 | `instance.uuid` | 初始化字典时固定写入，标识端口归属并阻止其它实例占用 | `:375` |
| `port_req_body['port']['fixed_ips']` | `list[dict]` | `if fixed_ip:` 非空才写入 | 不传该键 | `[{'ip_address': str(fixed_ip)}]` | `:377-379` |
| `port_req_body['port']['fixed_ips'][0]['ip_address']` | `str` | 随 `fixed_ips` | `str(fixed_ip)` | 强制字符串化 | `:379` |
| `port_req_body['port']['network_id']` | `str` | 必填 | `network_id` 入参 | 直接赋值 | `:380` |
| `port_req_body['port']['admin_state_up']` | `bool` | 必填 | `True` | 固定字面量，端口创建即启用 | `:381` |
| `port_req_body['port']['tenant_id']` | `str` | 必填 | `instance.project_id` | 取实例租户 ID | `:382` |
| `port_req_body['port']['security_groups']` | `list[str]` | `if security_group_ids:` 非空才写入 | 不传该键 | 直接赋值安全组 ID 列表 | `:383-384` |
| `port_req_body` 透传给 `create_port` | `dict` | 必填 | — | `port_client.create_port(port_req_body)` | `:386` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径（类型） | 本仓提取与兜底规则 | 回填目标字段路径（类型） | 解包行号 |
|---|---|---|---|
| `port_response['port']` (`dict`) | 直接取，缺失会 `KeyError` | `port` 局部变量 | `:388` |
| `port_response['port']['id']` (`str`) | 取端口 UUID，绑定失败时用于 `delete_port(port_id)` 回滚 | `port_id` → 实例 VIF 信息 | `:389`；`:394` |
| `_ensure_no_port_binding_failure(port)` (`None`) | 绑定失败抛 `PortBindingFailed`，随后 `delete_port` 清理 | 端口绑定门禁 | `:391-394` |

#### C. 下游错误码拦截与翻译

| 下游错误码或条件 | 下游语义 | 本仓转换后的异常 | 代码行号 |
|---|---|---|---|
| `InvalidIpForNetworkClient` | 固定 IP 不属于该网络 | `exception.InvalidInput(reason=msg)` | `nova/network/neutronv2/api.py:399-407` |
| `IpAddressInUseClient` | 固定 IP 已被占用 | `exception.FixedIpAlreadyInUse(message=msg)` | `nova/network/neutronv2/api.py:408-412` |
| `OverQuotaClient` | 端口配额超限 | `exception.PortLimitExceeded()` | `nova/network/neutronv2/api.py:413-417` |
| `IpAddressGenerationFailureClient` | 网络无可用固定 IP | `exception.NoMoreFixedIps(net=network_id)` | `nova/network/neutronv2/api.py:418-421` |
| `NeutronClientException` | 其它客户端错误 | 记录日志后原样重抛 | `nova/network/neutronv2/api.py:422-425` |

---

### 4.2 端口更新、绑定属性与批量分配的补充契约

`_update_port`（`nova/network/neutronv2/api.py:427`）复用与创建相同的 `port_req_body` 结构，但会额外从请求体读取 `mac_address` 与 `network_id`（`:437-438`、`:445`）用于回填实例网络信息；`_populate_mac_address`（`:453`）在 `available_macs` 范围内为端口分配 MAC，SR-IOV 场景还会经 `_populate_pci_mac_address`（`:1058`）写入 PCI 相关键。`BINDING_HOST_ID` 与 `BINDING_PROFILE` 是绑定属性的常量键（`:500-501`、`:1055`），迁移或冷迁时会把绑定主机置空以便重新调度，误改这两键会导致端口卡在原宿主机。`dns_name` 由 `_update_port_dns_name`（`:1122`）按实例 hostname 写入（`:1120`），`extra_dhcp_opts` 则在 `_update_ports_for_instance`（`:960`）中按安全组规则注入。`allocate_for_instance`（`:801`）是批量入口，单实例多网络时会循环建端口，任一端口失败需要整体回滚，`deallocate_for_instance`（`:1167`）负责对称释放。`[neutron] extension_sync_interval`（`nova/conf/neutron.py:70`）控制扩展能力同步周期，新增端口属性若依赖扩展必须先同步能力集。验证命令为 `python -m pytest nova/tests/unit/network/neutronv2/test_api.py -q`。

## 5. 符号级调用树

```text
nova/compute/manager.py _setup_networks_on_host()
  └─ [outbound] nova/network/neutronv2/api.py:801 allocate_for_instance(context, instance, vpn, ...)
       └─ _create_ports_for_instance()
            └─ [outbound] nova/network/neutronv2/api.py:357 _create_port_minimal(port_client, instance, network_id, fixed_ip, security_group_ids)
                 ├─ port_req_body = {'port': {'device_id': instance.uuid}}   (:375)
                 ├─ [if fixed_ip] port_req_body['port']['fixed_ips'] = [...] (:377-379)
                 ├─ [if security_group_ids] port_req_body['port']['security_groups'] = ... (:383-384)
                 ├─ [outbound] port_client.create_port(port_req_body)        (:386)
                 ├─ port_id = port_response['port']['id']                    (:388-389)
                 └─ [on PortBindingFailed] port_client.delete_port(port_id)  (:391-394)
释放路径 -> nova/network/neutronv2/api.py:1167 deallocate_for_instance() -> delete_port 逐端口释放
```

## 共变耦合与修改清单（Co-Change Playbook）

1. 给端口请求新增键：改 `_create_port_minimal`（`nova/network/neutronv2/api.py:375-384`）字典拼装 → 核对 `_update_port`（`:427`）与 `_update_ports_for_instance`（`:898`）是否需同步写入 → 更新[上下游映射矩阵](../topology-and-mapping.md)第 2 节与 Neutron Mock 夹具。
2. 修改异常翻译：改 `:399-425` 的 `except` 分支 → 同步[错误码字典](../../contracts/error-codes.md)与[计算 API 契约](../../contracts/api/compute.md)的返回码。
3. 改动 Neutron 端点或区域：核对 `nova/conf/neutron.py:40`、`:83`、`:94` 与 `get_client`（`:122`），同步[配置字典](../../contracts/configuration.md)与[keystone 契约](keystone.md)服务目录消费点。
4. 隐式陷阱：`admin_state_up` 必须传布尔 `True` 而非字符串；`fixed_ips` 与 `security_groups` 仅在非空时写入，缺省键依赖 Neutron 默认值；`create_port` 返回后必须做绑定失败校验，否则会留下未绑定端口；四类 Neutron 异常必须逐一翻译为 Nova 异常，漏一个会把下游错误码直接暴露给 API。所有键已在上方精确表逐键列出，禁止按记忆透传。
5. 验证命令与观测要点：执行 `python -m pytest nova/tests/unit/network/neutronv2/test_api.py -q` 校验 `_create_port_minimal` 的请求字典结构，重点断言 `fixed_ips` 与 `security_groups` 在缺省时不出现、`admin_state_up` 为布尔真值；绑定失败用例要确认 `delete_port` 以返回端口的 `id` 被调用，避免遗留僵尸端口。四类客户端异常各写一条用例，核对转换为 `InvalidInput`、`FixedIpAlreadyInUse`、`PortLimitExceeded`、`NoMoreFixedIps` 后的错误码与用户提示。`_update_port` 的 `mac_address`、`network_id` 回填要用真实响应体验证，SR-IOV 场景还要覆盖 `BINDING_PROFILE` 的写入。端口配额超限场景需模拟 `OverQuotaClient`，确认日志中读取 `tenant_id` 不会因键缺失而二次抛错。改动网络选择逻辑时同步核对 `allocate_for_instance` 与 `deallocate_for_instance` 的对称性，防止实例删除后端口残留。
