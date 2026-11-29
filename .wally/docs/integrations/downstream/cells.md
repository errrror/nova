---
kind: downstream-contract
scope: cells-v1
status: draft
origin: generated
source_paths: [nova/cells/manager.py, nova/cells/rpcapi.py, nova/cells/messaging.py, nova/conf/cells.py]
symbols: [CellsManager, CellsAPI, post_start_hook, build_instances, run_compute_api_method, instance_update_at_top, proxy_rpc_to_manager, instance_update_from_api, _BaseMessage, _TargetedMessage]
upstream: [integrations/index.md, integrations/topology-and-mapping.md, overview/system-architecture.md]
downstream: []
---

# 下游出向接口契约：`Cells v1`（分层消息路由）

Cells v1 把 nova-api 所在的上层 cell 与运行各 compute 服务的子 cell 分层隔离，每个 cell 拥有独立的数据库与 RabbitMQ。本仓封装在 `nova/cells/manager.py`（消息处理）、`nova/cells/rpcapi.py`（调用入口）与 `nova/cells/messaging.py`（消息字典序列化与路由路径映射）。这里的「下游」是子 cell 内的同名服务进程，消息通过 `_TargetedMessage` 逐跳转发。Cells v1 自 Ocata（15.0.0）起已被 cells v2 取代，仅作历史维护，术语见[术语表](../../overview/glossary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值或规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `nova/cells/manager.py`（消息处理）与 `nova/cells/messaging.py`（字典组装） | `nova/cells/manager.py:48`；`nova/cells/messaging.py:92` |
| 底层传输基类 | `oslo.messaging` RPC + `eventlet.queue` 响应队列 | `nova/cells/messaging.py:33`；`:196-203` |
| 开关配置键 | `[cells] enable`，默认 `False`（实验特性） | `nova/conf/cells.py:32-33` |
| cell 名称配置 | `[cells] name`，默认 `'nova'` | `nova/conf/cells.py:62-63` |
| 调用超时配置 | `[cells] call_timeout`，默认 `60` 秒 | `nova/conf/cells.py:96-97` |
| 能力配置 | `[cells] capabilities`，默认含 `hypervisor`/`os` | `nova/conf/cells.py:49-50` |
| 公共请求信封格式 | `_BaseMessage.base_attrs_to_json` 十一键字典 | `nova/cells/messaging.py:122-132` |
| 公共成功判定条件 | `run_compute_api_method(call=True)` 返回 `response.value_or_raise()` | `nova/cells/manager.py:218-219` |

---

## 2. 本仓上游调用方反查表

> 修改任一消息方法或字典键前，必须逐一核对以下调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流或接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `build_instances` | `nova/conductor` 经 `CellsAPI.build_instances` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/cells/manager.py:184`；`nova/cells/rpcapi.py:175` |
| `run_compute_api_method` | `nova/cells/rpcapi.py` cast/call compute API | [实例生命周期](../../business/instance-lifecycle.md) | `nova/cells/manager.py:212`；`nova/cells/rpcapi.py:153`；`:164` |
| `instance_update_at_top` | `nova/compute/manager.py` 状态上报 | [实例生命周期](../../business/instance-lifecycle.md) | `nova/cells/manager.py:221`；`nova/cells/rpcapi.py:205` |
| `proxy_rpc_to_manager` | `nova/cells/rpcapi.py:325` | [完整拓扑](../index.md) | `nova/cells/manager.py:314` |
| `instance_update_from_api` | `nova/cells/rpcapi.py:454` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/cells/manager.py:458` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标或语义 | 读写类型 | 幂等与重试 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `post_start_hook()` | 启动时建立 cell 状态与消息 runner | 初始化 | 幂等 | `nova/cells/manager.py:87` |
| 2 | `build_instances(ctxt, build_inst_kwargs)` | 选 cell 并转发建实例请求 | 写 | 非幂等 | `nova/cells/manager.py:184` |
| 3 | `run_compute_api_method(ctxt, cell_name, method_info, call)` | 在指定 cell 执行 compute API | 读写双向 | `call` 同步等待 | `nova/cells/manager.py:212` |
| 4 | `instance_update_at_top(ctxt, instance)` | 向顶层 cell 同步实例 | 写 | 幂等覆盖 | `nova/cells/manager.py:221` |
| 5 | `proxy_rpc_to_manager(ctxt, topic, rpc_message, call, timeout)` | 代理 RPC 到 Manager | 读写双向 | timeout 可配 | `nova/cells/manager.py:314` |
| 6 | `instance_update_from_api(ctxt, instance, expected_vm_state, ...)` | API 侧实例更新下沉 | 写 | 带期望状态校验 | `nova/cells/manager.py:458` |
| 7 | `_BaseMessage.to_json()` | 消息字典序列化 | 读 | 幂等 | `nova/cells/messaging.py:290` |

---

## 4. 逐方法请求字典与响应解包契约

### 4.1 `_BaseMessage.to_json` → 跨 cell 消息字典（`nova/cells/messaging.py:283-300`）

#### A. 发往下游的组装字典表（Outbound Message Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值或固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `_dict['message_type']` | `str` | 必填 | 子类覆写 | 取自 `base_attrs_to_json` 循环 | `nova/cells/messaging.py:122`；`:286-287` |
| `_dict['ctxt']` | `dict` | 必填 | 请求上下文 | 序列化时 `_dict['ctxt'] = _dict['ctxt'].to_dict()` | `:294` |
| `_dict['method_name']` | `str` | 必填 | — | 目标 Manager 方法名 | `:124`；`:150` |
| `_dict['method_kwargs']` | `dict` | 必填 | — | 每个值经 `serializer.serialize_entity(self.ctxt, v)` 处理（可能含 OVO） | `:297-299` |
| `_dict['direction']` | `str` | 必填 | — | 消息方向（上行/下行） | `:126` |
| `_dict['need_response']` | `bool` | 可选 | `False` | 是否需要回包 | `:127`；`:135` |
| `_dict['fanout']` | `bool` | 可选 | `False` | 是否广播到所有 cell | `:128`；`:135` |
| `_dict['uuid']` | `str` | 可选 | `None` | 消息唯一标识 | `:129`；`:135` |
| `_dict['routing_path']` | `str` | 必填 | `None` | 每跳用 `_PATH_CELL_SEP`（`'!'`）追加 `our_path_part` | `:130`；`:172-176` |
| `_dict['hop_count']` | `int` | 必填 | `0` | 跳数计数，防环 | `:131`；`:136` |
| `_dict['max_hop_count']` | `int` | 可选 | `None` | 最大跳数 | `:132`；`:136` |

**路由路径映射（quote mapping）**：`_response_cell_name_from_path(routing_path, neighbor_only=False)`（`nova/cells/messaging.py:77-84`）先把 `routing_path` 按 `_PATH_CELL_SEP = cells_utils.PATH_CELL_SEP`（`:67`）切分并 `_reverse_path` 反转（`:70-74`）；`neighbor_only=False` 时回传完整反转路径，`True` 时只取前两段（即仅发往父 cell）。`source_is_us()` 用 `routing_path == our_path_part` 判断是否源 cell（`:302-304`）。

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径（类型） | 本仓提取与兜底规则 | 回填目标字段路径（类型） | 解包行号 |
|---|---|---|---|
| `response.value_or_raise()` (`any`) | `call=True` 时取回包值，失败则抛异常 | Manager 方法返回值 | `nova/cells/manager.py:218-219` |
| `Response.resp_value` (`any`) | `_send_response(response, neighbor_only)` 经反向路径回传 | `_wait_for_json_responses` 的 eventlet 队列元素 | `nova/cells/messaging.py:206-228`；`:260` |
| `Response.failure` (`bool`) | 为真时 `_send_response_from_exception` 携带 `exc_info` | 异常重抛路径 | `nova/cells/messaging.py:276-280` |
| `build_inst_kwargs['instances']` (`list`) | `pre-1.32` 兼容：非 `objects.Instance` 时经 `_make_instance_list` 转换 | `objects.InstanceList` | `nova/cells/manager.py:198-204` |
| `build_inst_kwargs['filter_properties']['instance_type']` (`dict`) | `pre-1.30` 兼容：非 `objects.Flavor` 时构造 `objects.Flavor(**...)` | `objects.Flavor` | `nova/cells/manager.py:190-197` |

---

### 4.2 消息类型、扇出与响应队列的补充契约

`_BaseMessage` 是抽象基类，`process()` 在 `:306-312` 直接抛 `NotImplementedError`，实际消息由 `_TargetedMessage`（`:315`）等子类实现；`_TargetedMessage` 用 `_get_next_hop`（`:344`）按 `routing_path` 决定下一跳，命中本 cell 时本地处理，否则转发给兄弟 cell。`fanout=True` 时消息广播到所有子 cell，`need_response=True` 时每个接收方经 `_setup_response_queue`（`:196-199`）建立独立 eventlet 队列，`_wait_for_json_responses(num_responses)`（`:206`）按期望数量汇聚；响应数不匹配会超时，因此扇出调用必须明确期望回包数量。`hop_count` 与 `max_hop_count`（`:131-132`）构成防环机制，每跳 `_append_hop`（`:172-176`）递增，超过上限会被丢弃，深层 cell 树需相应调大上限。`_response_cell_name_from_path` 的 `neighbor_only=True` 分支（`:82-84`）只回传路径前两段，用于「仅通知父 cell」的场景，误用会让响应停在中途。`CellsAPI`（`nova/cells/rpcapi.py:45`）还暴露 `instance_update_from_api`（`:454`）、`instance_destroy_at_top`（`:214`）等顶层同步方法，它们与 `instance_update_at_top` 方向相反，改动实例同步逻辑时必须双向核对。`[cells] capabilities`（`nova/conf/cells.py:49-50`）用于调度过滤，可用域选择依赖该配置。验证命令为 `python -m pytest nova/tests/unit/cells -q`。

## 5. 符号级调用树

```text
nova/conductor -> nova/cells/rpcapi.py:175 CellsAPI.build_instances(ctxt, **kwargs)
  └─ [outbound] nova/cells/manager.py:184 build_instances(ctxt, build_inst_kwargs)
       ├─ [compat] filter_properties['instance_type'] -> objects.Flavor (:190-197)
       ├─ [compat] instances -> objects.InstanceList (:198-204)
       └─ msg_runner.build_instances(ctxt, our_cell, build_inst_kwargs) (:206)
            └─ [outbound] nova/cells/messaging.py:290 _BaseMessage.to_json()
                 ├─ _dict['ctxt'] = ctxt.to_dict() (:294)
                 ├─ method_kwargs 逐值 serialize_entity (:297-299)
                 └─ jsonutils.dumps(_dict) (:300)
 RPC 代理 -> nova/cells/manager.py:314 proxy_rpc_to_manager(ctxt, topic, rpc_message, call, timeout)
  └─ nova/cells/rpcapi.py:325 CellsAPI.proxy_rpc_to_manager(...) -> 子 cell Manager
响应回传 -> _response_cell_name_from_path(routing_path) (:77-84) -> _send_response() (:260)
```

## 共变耦合与修改清单（Co-Change Playbook）

1. 给跨 cell 消息新增键：改 `nova/cells/messaging.py:122-132` 的 `base_attrs_to_json` → 同步 `__init__` 签名（`:134-137`）→ 核对所有消息子类的 `to_json` 使用点 → 更新单测夹具。
2. 修改路由路径算法：改 `_reverse_path`（`nova/cells/messaging.py:70-74`）与 `_response_cell_name_from_path`（`:77-84`）→ 必须验证多层 cell 树的回包路径，否则响应丢失。
3. 改动 `build_inst_kwargs` 结构：核对 `nova/cells/manager.py:184-206` 的两个 `pre-1.x` 兼容分支（`:190-204`）→ 升级 RPC API 版本后可删除兼容代码 → 同步[实例生命周期](../../business/instance-lifecycle.md)。
4. 隐式陷阱：Cells v1 已废弃，`[cells] enable` 默认 `False`，生产不应启用；`method_kwargs` 内含 OVO，必须经 `serialize_entity` 处理，裸字典会丢版本信息；`routing_path` 以 `'!'` 分隔，回包方向必须反转，`neighbor_only=True` 只发往父 cell；`call_timeout` 默认 60 秒，跨多层 cell 调用易超时。本页消息字典键已在上方精确表逐键列出，禁止按记忆透传。
5. 验证命令与观测要点：执行 `python -m pytest nova/tests/unit/cells -q` 覆盖消息序列化、路由路径反转与响应汇聚；构造多层 cell 树验证 `_reverse_path` 与 `_response_cell_name_from_path` 在 `neighbor_only` 两种取值下都返回正确目标，路径拼接分隔符必须与 `cells_utils.PATH_CELL_SEP` 一致。`to_json` 的用例要把 OVO 放进 `method_kwargs`，确认经过 `serialize_entity` 后能从 JSON 还原为带版本的实例对象。扇出消息要设置正确的 `_wait_for_json_responses` 期望数量，数量不匹配会触发超时而非立即报错，排障时应检查每个子 cell 的响应队列是否都被清理。`hop_count` 防环机制要用人为构造的超长路径验证丢弃行为，避免消息在 cell 间无限转发。实例同步的双向上行与下行接口必须成对测试，确认 `instance_update_at_top` 与 `instance_update_from_api` 不会互相覆盖状态字段。
