---
kind: downstream-contract
scope: cinder-volume
status: draft
origin: generated
source_paths: [nova/volume/cinder.py, nova/conf/cinder.py]
symbols: [cinderclient, API, attach, initialize_connection, terminate_connection, create, delete, attachment_create, attachment_update, attachment_delete, _untranslate_volume_summary_view, translate_cinder_exception, translate_volume_exception]
upstream: [integrations/index.md, integrations/topology-and-mapping.md, business/instance-lifecycle.md]
downstream: []
---

# 下游出向接口契约：`Cinder`（块存储服务）

Nova 通过 Cinder 完成卷的创建、删除、挂载/卸载与连接信息协商，业务封装集中在 `nova/volume/cinder.py`，底层使用 `cinderclient` 经 Keystone 服务目录发现端点。本页聚焦 Nova 自己拼装的 `connector` 字典和返回的 `connection_info` 解包：`initialize_connection` 把 Cinder 返回的连接信息回写 `connector` 键，`_untranslate_volume_summary_view` 则把卷对象展开成 Nova 侧字段。卷符号见[术语表](../../overview/glossary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值或规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `nova/volume/cinder.py`（请求组装与返回解包层） | `nova/volume/cinder.py:309` |
| 底层传输基类 | `cinderclient.client.Client`（`cinderclient` 函数构造） | `nova/volume/cinder.py:82` |
| 端点配置键 | `[cinder] catalog_info`（`StrOpt`） | `nova/conf/cinder.py:25` |
| 覆盖端点配置 | `[cinder] endpoint_template`（设置后覆盖 `catalog_info`） | `nova/conf/cinder.py:43` |
| 重试配置键 | `[cinder] http_retries` | `nova/conf/cinder.py:69` |
| 公共请求信封格式 | `cinderclient(context, microversion).volumes.<method>(*args)` | `nova/volume/cinder.py:82`；`:409-410` |
| 公共成功判定条件 | 返回 Cinder 资源对象或 `connection_info` 字典，异常经装饰器翻译 | `nova/volume/cinder.py:230`；`:252` |
| 微版本 | 附件类 API 要求 `>= 3.27` | `nova/volume/cinder.py:553` |

---

## 2. 本仓上游调用方反查表

> 修改任一方法签名或字典键前，必须逐一核对以下调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流或接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `attach` | `nova/virt/block_device.py` `VolumeDriver.attach` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/volume/cinder.py:371` |
| `initialize_connection` | `nova/virt/block_device.py` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/volume/cinder.py:407` |
| `terminate_connection` | `nova/virt/block_device.py` detach | [实例生命周期](../../business/instance-lifecycle.md) | `nova/volume/cinder.py:439` |
| `create` / `delete` | `nova/volume/api.py` | [计算 API 契约](../../contracts/api/compute.md) | `nova/volume/cinder.py:450`；`:474` |
| `attachment_create/update/delete` | `nova/compute/manager.py` volume attachment 流程 | [实例生命周期](../../business/instance-lifecycle.md) | `nova/volume/cinder.py:538`；`:566`；`:593` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标方法 | 读写类型 | 幂等与重试 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `cinderclient(context, microversion=None, skip_version_check=False)` | 构造客户端 | 初始化 | 幂等 | `nova/volume/cinder.py:82` |
| 2 | `attach(context, volume_id, instance_uuid, mountpoint, mode='rw')` | `volumes.attach` | 写 | 由 exception 装饰器兜底 | `nova/volume/cinder.py:371` |
| 3 | `initialize_connection(context, volume_id, connector)` | `volumes.initialize_connection` | 写 | 失败回滚 `terminate_connection` | `nova/volume/cinder.py:407` |
| 4 | `terminate_connection(context, volume_id, connector)` | `volumes.terminate_connection` | 写 | 幂等 | `nova/volume/cinder.py:439` |
| 5 | `create(context, size, name, description, snapshot=None, ...)` | `volumes.create` | 写 | 非幂等 | `nova/volume/cinder.py:450` |
| 6 | `delete(context, volume_id)` | `volumes.delete` | 写 | 幂等 | `nova/volume/cinder.py:474` |
| 7 | `attachment_create(context, volume_id, instance_id, connector=None)` | `attachments.create`（微版本 3.27） | 写 | 非幂等 | `nova/volume/cinder.py:538` |
| 8 | `attachment_update(context, attachment_id, connector)` | `attachments.update` | 写 | 幂等覆盖 | `nova/volume/cinder.py:566` |
| 9 | `attachment_delete(context, attachment_id)` | `attachments.delete` | 写 | 幂等 | `nova/volume/cinder.py:593` |

---

## 4. 逐方法请求字典与响应解包契约

### 4.1 `initialize_connection` → Cinder 连接协商（`nova/volume/cinder.py:407-436`）

#### A. 发往下游的组装字典表（Outbound `connector` Dict）

| 下游字典键路径 | 类型 | 必填条件 | 默认值或固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `connector` | `dict` | 必填 | — | 由 virt 层（如 `os_brick`）生成，Nova 原样透传给 `volumes.initialize_connection(volume_id, connector)` | `:409-410` |
| `connector['host']` | `str` | 必填 | — | 日志与回滚上下文使用 `connector.get('host')` | `:420` |
| `volume_id` | `str` | 必填 | — | 卷 UUID，作为首个位置参数 | `:410` |
| `attachment_create` 的 `connector` | `dict` | 可选 | `None` | 为 `None` 时附件被预留但未连接 | `:538-539`；`:553-554` |
| `attachment_create` 的 `instance_id` | `str` | 必填 | — | 实例 UUID，作为第三个位置参数 | `:554` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径（类型） | 本仓提取与兜底规则 | 回填目标字段路径（类型） | 解包行号 |
|---|---|---|---|
| `connection_info` (`dict`) | 取 `volumes.initialize_connection` 返回值 | 连接信息字典 | `:409-410` |
| `connection_info['connector']` (`dict`) | 无条件 `connection_info['connector'] = connector` 回写宿主机 connector | 连接信息字典的 `connector` 键 | `:411` |
| `attachment_ref` (`VolumeAttachment`) | `attachments.create` 返回后经 `_translate_attachment_ref` 转字典 | 向后兼容的 `connection_info` 字典 | `:553-555` |
| Cinder 卷对象 (`vol`) | `_untranslate_volume_summary_view(context, vol)` 展开 | Nova 卷摘要字典 | `:152-191` |

`_untranslate_volume_summary_view` 的关键解包键：`id`/`status`/`size`/`availability_zone`/`created_at` 直接取卷对象属性（`:155-159`）；`attach_time`/`mountpoint` 固定填空串（`:165-166`）；`multiattach` 用 `getattr(vol, 'multiattach', False)` 兜底（`:167`）；`attachments` 按 `server_id` 组织为 `OrderedDict`，元素键为 `attachment_id` 与 `mountpoint`（实际取 `attachment['device']`，`:169-176`）；`display_name`/`display_description` 分别取 `vol.name`/`vol.description`（`:181-182`）；`bootable` 用 `strutils.bool_from_string` 强转（`:186`）；`volume_metadata` 由 `vol.metadata` 逐键复制（`:187-189`）。

#### C. 下游错误码拦截与翻译

| 下游错误码或条件 | 下游语义 | 本仓转换后的异常或行为 | 代码行号 |
|---|---|---|---|
| `cinder_exception.ClientException` | 通用 Cinder 客户端错误 | 装饰器 `translate_cinder_exception` 转 Nova 异常 | `nova/volume/cinder.py:230` |
| `initialize_connection` 失败 | 连接协商失败 | 记录日志后尝试 `terminate_connection` 回滚 | `:413-424` |
| `attachment_create` 失败 | 附件创建失败 | 记录 `ex.code` 后原样重抛 | `:556-563` |
| 卷异常 | 卷状态不符 | 装饰器 `translate_volume_exception` 转 Nova 卷异常 | `nova/volume/cinder.py:252` |

---

### 4.2 卷异常翻译与跨可用域配置的补充契约

`translate_cinder_exception`（`nova/volume/cinder.py:230`）与 `translate_volume_exception`（`:252`）是两类装饰器，分别包裹通用客户端调用与卷状态相关调用；新增封装方法时必须显式选用其一，遗漏装饰会让 Cinder 的 `ClientException` 穿透到 API 层，产生未定义的错误码。`attach` 的 `mode='rw'` 默认可读写，只读卷场景需显式传 `'ro'`，挂载点由调用方给出而非 Cinder 分配。`attachment_create/update/delete` 三件套使用微版本 3.27 的客户端（`nova/volume/cinder.py:553`），与旧的 `attach`/`initialize_connection` 流程并存，改动卷挂载逻辑前必须确认走的是哪条路径，二者不可混用。`[cinder] cross_az_attach`（`nova/conf/cinder.py:82`）控制是否允许实例与卷跨可用域挂载，默认策略会拒绝跨域，多可用域部署需显式评估。`[cinder] os_region_name`（`:60`）决定从服务目录选取哪个区域的端点，区域配错会连到错误集群。`_untranslate_volume_summary_view` 的 `multiattach` 字段用 `getattr` 兜底（`:167`），老版本 Cinder 对象缺少该属性时不会报错而是取 `False`，调用方不应假设它一定存在。验证命令为 `python -m pytest nova/tests/unit/volume/test_cinder.py -q`。

## 5. 符号级调用树

```text
nova/virt/block_device.py VolumeDriver.attach()
  └─ [outbound] nova/volume/cinder.py:371 attach(volume_id, instance_uuid, mountpoint, mode)
  └─ [outbound] nova/volume/cinder.py:407 initialize_connection(volume_id, connector)
       ├─ cinderclient(context).volumes.initialize_connection(volume_id, connector) (:409-410)
       ├─ [transform] connection_info['connector'] = connector (:411)
       └─ [on error] terminate_connection(volume_id, connector) (:424)
新附件流程 -> nova/volume/cinder.py:538 attachment_create(volume_id, instance_id, connector)
  └─ cinderclient(context, '3.27').attachments.create(volume_id, connector, instance_id) (:553-554)
       └─ [return] _translate_attachment_ref(attachment_ref) (:555)
卷摘要 -> _untranslate_volume_summary_view(context, vol) (:152) -> Nova 卷字典
异常 -> @translate_cinder_exception / @translate_volume_exception (:230, :252)
```

## 共变耦合与修改清单（Co-Change Playbook）

1. 给 `connector` 新增键：改 virt 层connector 生成（如 `os_brick.initiator`）→ 核对 `initialize_connection`（`:407`）、`attachment_create`（`:538`）、`attachment_update`（`:566`）三处透传 → 更新[上下游映射矩阵](../topology-and-mapping.md)第 2 节。
2. 修改卷摘要解包字段：改 `_untranslate_volume_summary_view`（`:152-191`）→ 同步 `nova/volume/api.py` 的响应序列化 → 更新[计算 API 契约](../../contracts/api/compute.md)。
3. 改动 Cinder 端点或重试：核对 `nova/conf/cinder.py:25`、`:43`、`:69`，同步[配置字典](../../contracts/configuration.md)与[keystone 契约](keystone.md)服务目录消费点。
4. 隐式陷阱：`connector` 由 Nova 原样透传，Cinder 侧若要求特定键（如 `host`、`multipath`）缺失会协商失败；`initialize_connection` 失败后会尝试 `terminate_connection` 回滚，幂等性必须保证；附件类 API 强制微版本 3.27，低版本 Cinder 不支持；异常必须经 `translate_*` 装饰器转换，直接抛 `ClientException` 会污染 Nova 错误码体系。
5. 验证命令与观测要点：执行 `python -m pytest nova/tests/unit/volume/test_cinder.py -q` 覆盖卷创建、连接协商与异常翻译三条路径；`initialize_connection` 的失败回滚必须注入 `ClientException` 验证 `terminate_connection` 被调用，且回滚自身的异常不能吞掉原始错误。`_untranslate_volume_summary_view` 的 `attachments` 字典按 `server_id` 组织，多挂载场景要确认每个挂载点的 `attachment_id` 与 `mountpoint` 正确映射，`mountpoint` 取自 `attachment['device']` 而非 `mountpoint` 字段。`bootable` 用 `strutils.bool_from_string` 转换，输入非布尔字符串时的取值要纳入用例。跨可用域挂载需覆盖 `cross_az_attach` 开与关两种配置，确认拒绝路径返回可理解的错误。附件类接口升级微版本前要核对 Cinder 端实际支持版本，否则 `attachments.create` 会在服务端直接被拒。
