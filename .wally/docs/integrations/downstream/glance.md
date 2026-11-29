---
kind: downstream-contract
scope: glance-image
status: draft
origin: generated
source_paths: [nova/image/glance.py, nova/conf/glance.py]
symbols: [GlanceClientWrapper, GlanceImageServiceV2, generate_identity_headers, call, show, detail, download, create, _create_v2, update, delete, _translate_to_glance, _convert_to_v2, _translate_from_glance, _translate_image_exception]
upstream: [integrations/index.md, integrations/topology-and-mapping.md, business/domain-models/instance.md]
downstream: []
---

# 下游出向接口契约：`Glance`（镜像服务）

Nova 通过 Glance 完成镜像的查询、下载、创建、更新与删除，业务封装集中在 `nova/image/glance.py`，底层使用 `glanceclient` 通过 HTTP 访问 `api_servers`。本页聚焦 Nova 自己拼装的请求字典与解包规则：`_convert_to_v2` 是入向镜像元数据到 Glance v2 请求字段的变形核心，`generate_identity_headers` 则注入身份头；成功判定为镜像状态可用且无异常翻译。镜像符号见[术语表](../../overview/glossary.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值或规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `nova/image/glance.py`（请求字典拼装与返回解包层） | `nova/image/glance.py:189` |
| 底层传输基类 | `glanceclient` HTTP 客户端，经 `GlanceClientWrapper.call()` 重试 | `nova/image/glance.py:126`；`:151` |
| 端点配置键 | `[glance] api_servers`（`ListOpt`，随机洗牌后循环） | `nova/conf/glance.py:28`；`nova/image/glance.py:106-123` |
| 重试配置键 | `[glance] num_retries` | `nova/conf/glance.py:39` |
| 公共请求信封格式 | `X-Auth-*` 身份头字典 + Glance v2 镜像元数据字典 | `nova/image/glance.py:96-103` |
| 公共成功判定条件 | `show` 中 `_is_image_available(context, image)` 为真且未删 | `nova/image/glance.py:236-237` |
| 客户端构造 | `_glanceclient_from_endpoint(context, endpoint, version)` | `nova/image/glance.py:56` |

---

## 2. 本仓上游调用方反查表

> 修改任一方法签名或字典键前，必须逐一核对以下调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流或接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `show` | `nova/compute/api.py` `_create_image` | [实例生命周期](../../business/instance-lifecycle.md) | `nova/image/glance.py:213` |
| `detail` | `nova/api/openstack/compute/images.py` | [计算 API 契约](../../contracts/api/compute.md) | `nova/image/glance.py:260` |
| `download` | `nova/virt/libvirt/imagebackend.py` | [核心引擎架构](../../architecture/core-engine.md) | `nova/image/glance.py:275` |
| `create` / `_create_v2` | `nova/image/api.py` create | [镜像快照流程](../../business/instance-lifecycle.md) | `nova/image/glance.py:377`；`:451` |
| `update` / `delete` | `nova/image/api.py` update/delete | [计算 API 契约](../../contracts/api/compute.md) | `nova/image/glance.py:481`；`:524` |

---

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标方法 | 读写类型 | 幂等与重试 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `generate_identity_headers(context, status='Confirmed')` | 身份头组装 | 读 | 幂等 | `nova/image/glance.py:96` |
| 2 | `GlanceClientWrapper.call(context, version, method, *args, **kwargs)` | 通用客户端调用 | 读写双向 | `num_retries` 重试 | `nova/image/glance.py:151` |
| 3 | `show(context, image_id, include_locations=False, show_deleted=True)` | `client.get(image_id)` | 读 | 幂等 | `nova/image/glance.py:213` |
| 4 | `detail(context, **kwargs)` | `client.list(**kwargs)` | 读 | 幂等 | `nova/image/glance.py:260` |
| 5 | `download(context, image_id, data=None, dst_path=None)` | `client.get(image_id, data=...)` | 读 | 幂等 | `nova/image/glance.py:275` |
| 6 | `create(context, image_meta, data=None)` | `_create_v2` | 写 | 非幂等 | `nova/image/glance.py:377` |
| 7 | `update(context, image_id, image_meta, data=None)` | `_update_v2` | 写 | 幂等覆盖 | `nova/image/glance.py:481` |
| 8 | `delete(context, image_id)` | `client.delete(image_id)` | 写 | 幂等 | `nova/image/glance.py:524` |

---

## 4. 逐方法请求字典与响应解包契约

### 4.1 `generate_identity_headers` + `_translate_to_glance` → 创建镜像（`nova/image/glance.py:96-103`、`:639-675`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

```json
{
  "headers": {
    "X-Auth-Token": "context.auth_token",
    "X-User-Id": "context.user",
    "X-Tenant-Id": "context.tenant",
    "X-Roles": "逗号分隔角色",
    "X-Identity-Status": "Confirmed"
  },
  "image_meta": {
    "name": "镜像名",
    "visibility": "public",
    "min_ram": 0,
    "min_disk": 1,
    "properties": {"kernel_id": "..."}
  }
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值或固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `X-Auth-Token` | `str` | 可选 | `None` | `getattr(context, 'auth_token', None)` | `nova/image/glance.py:98` |
| `X-User-Id` | `str` | 可选 | `None` | `getattr(context, 'user', None)` | `nova/image/glance.py:99` |
| `X-Tenant-Id` | `str` | 可选 | `None` | `getattr(context, 'tenant', None)` | `nova/image/glance.py:100` |
| `X-Roles` | `str` | 可选 | `''` | `','.join(getattr(context, 'roles', []))` | `nova/image/glance.py:101` |
| `X-Identity-Status` | `str` | 必填 | `'Confirmed'` | `status` 参数默认 | `nova/image/glance.py:102` |
| `image_meta['visibility']` | `str` | 条件 | — | `_convert_to_v2` 把 `is_public` 真值映射为 `'public'`，否则 `'private'` | `nova/image/glance.py:669-670` |
| `image_meta['min_ram']` / `image_meta['min_disk']` | `int` | 条件 | — | `_convert_to_v2` 强制 `int(value)` | `nova/image/glance.py:667-668` |
| `image_meta['size']` / `image_meta['deleted']` | 无 | 永不写出 | 被丢弃 | `_convert_to_v2` 中 `elif name in ('size', 'deleted'): continue` | `nova/image/glance.py:671-672` |
| `image_meta['properties'][prop]` | `str` | 条件 | — | 非字符串类型强制 `str(prop_value)`；`kernel_id`/`ramdisk_id` 为 `'none'`/`''` 时跳过 | `nova/image/glance.py:654-665` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径（类型） | 本仓提取与兜底规则 | 回填目标字段路径（类型） | 解包行号 |
|---|---|---|---|
| `image` (`glanceclient.Image`) | `self._client.call(context, 2, 'get', image_id)` 获取 | `ImageMeta` 字典源 | `nova/image/glance.py:229` |
| `image.deleted` (`bool`) | `show_deleted=False` 且为真时抛 `ImageNotFound` | 门禁过滤 | `nova/image/glance.py:233-234` |
| `_is_image_available(context, image)` (`bool`) | 为假时抛 `ImageNotFound`，防止跨租户可见 | 可见性门禁 | `nova/image/glance.py:236-237` |
| `_translate_from_glance(image, include_locations)` (`dict`) | 把 Glance 对象转为本仓字典，`include_locations` 控制 locations | `ImageMeta` | `nova/image/glance.py:239-240` |
| `image.locations` (`list`) | 缺失时兜底 `[]` | `ImageMeta['locations']` | `nova/image/glance.py:241-242` |

#### C. 下游错误码拦截与翻译

| 下游错误码或条件 | 下游语义 | 本仓转换后的异常 | 代码行号 |
|---|---|---|---|
| `glanceclient.exc.NotFound` | 镜像不存在 | `exception.ImageNotFound` | `nova/image/glance.py:816-840` |
| `glanceclient.exc.Forbidden` | 无访问权限 | `exception.ImageNotFound`（避免信息泄露） | `nova/image/glance.py:830-840` |
| 其它 `ClientException` | 通用客户端错误 | 原样或转 `GlanceConnectionFailed` | `nova/image/glance.py:823-842` |

---

### 4.2 客户端重试、传输与安全配置的补充契约

`GlanceClientWrapper.call`（`nova/image/glance.py:151`）是全部镜像调用的必经入口，它对 `_create_static_client` 与 `_create_onetime_client` 建立的客户端统一执行重试，重试次数由 `[glance] num_retries`（`nova/conf/glance.py:39`）控制；写操作经过此处时需注意重复执行的风险，创建镜像的非幂等语义必须由调用方保证。`get_api_servers`（`nova/image/glance.py:106-123`）先为缺少 scheme 的地址补 `http://` 并告警，再 `random.shuffle` 后循环，因此日志中的端点顺序每次进程启动都不同，不要据此断言主备关系。`download`（`:275`）经 `_get_transfer_module`（`:250`）按镜像 location 的 scheme 选择传输模块，新增存储后端必须同步注册该模块，否则镜像下载会失败。安全侧 `[glance] verify_glance_signatures`（`nova/conf/glance.py:63`）与 `enable_certificate_validation`（`:82`）分别控制签名校验与证书校验，开启后会影响 `create` 与 `download` 的耗时与失败路径。验证命令为 `python -m pytest nova/tests/unit/image/test_glance.py -q`，重点核对 `_convert_to_v2` 对各键的转换断言。

## 5. 符号级调用树

```text
nova/compute/api.py _create_image()
  └─ [outbound] nova/image/glance.py:213 show(context, image_id)
       ├─ [outbound] self._client.call(context, 2, 'get', image_id) (:229)
       ├─ [guard] image.deleted and not show_deleted -> ImageNotFound (:233-234)
       ├─ [guard] not _is_image_available -> ImageNotFound (:236-237)
       └─ [return] _translate_from_glance(image, include_locations) (:239)
nova/image/api.py create(image_meta)
  └─ [outbound] nova/image/glance.py:377 create()
       └─ _create_v2() -> _translate_to_glance(image_meta) (:639)
            └─ _convert_to_v2(): is_public->visibility, min_ram/min_disk->int, drop size/deleted (:646-675)
异常 -> _reraise_translated_image_exception(image_id) -> _translate_image_exception() (:816, :830)
```

## 共变耦合与修改清单（Co-Change Playbook）

1. 给镜像元数据新增透传键：改 `_convert_to_v2`（`nova/image/glance.py:646-675`）字典映射 → 核对 `_translate_from_glance`（`:678`）是否有反向解包 → 更新[上下游映射矩阵](../topology-and-mapping.md)第 2 节与单测夹具。
2. 修改身份头：改 `generate_identity_headers`（`:96-103`）→ 同步 Keystone 注入的 `X_SERVICE_CATALOG`/`keystone.token_auth` 头（见[keystone 契约](keystone.md)）→ 更新[计算 API 契约](../../contracts/api/compute.md)。
3. 改动 `api_servers`/`num_retries`：核对 `nova/conf/glance.py:28`、`:39` 与 `get_api_servers` 洗牌逻辑（`nova/image/glance.py:106-123`），同步[配置字典](../../contracts/configuration.md)。
4. 隐式陷阱：`is_public` 必须改名 `visibility` 且值为 `'public'`/`'private'` 字面量；`size`/`deleted` 在 v2 请求中被静默丢弃；`properties` 内非字符串值会被 `str()` 强转；`show` 默认 `show_deleted=True`，删除态镜像是否可见必须显式传参控制。所有键已在上方精确表逐键列出，禁止按记忆透传。
5. 验证命令与观测要点：执行 `python -m pytest nova/tests/unit/image/test_glance.py -q` 校验 `_convert_to_v2` 对 `visibility`、`min_ram`、`min_disk` 的转换以及对 `size`、`deleted` 的丢弃；`_translate_image_exception` 的每条映射都要有对应用例，确保下游 `NotFound`、`Forbidden` 都收敛为 `ImageNotFound`，避免镜像 ID 枚举攻击。重试路径需验证 `num_retries` 上限，防止写操作在 Glance 超时后被重复提交。签名校验开启后要覆盖校验失败用例，确认镜像被拒绝而不是带病启动。端点洗牌导致日志中地址顺序随机，排障时应以请求上下文里的镜像位置为准，不要依赖固定的首地址假设。新增元数据键必须同时验证正向转换与 `_extract_attributes_v2` 的反向提取，否则 API 回显字段会缺失。
