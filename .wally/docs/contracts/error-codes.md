---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [nova/exception.py, nova/api/openstack/wsgi.py, nova/api/auth.py, nova/network/neutronv2/api.py, nova/image/glance.py, nova/volume/cinder.py, nova/rpc.py]
symbols: [NovaException, Forbidden, Invalid, InvalidInput, ServiceUnavailable, ResourceExceptionHandler, Fault, LegacyValidatingNotifier, translate_cinder_exception, _translate_image_exception]
upstream: [contracts/api-reference.md, integrations/index.md, overview/glossary.md]
downstream: [operations/runbook-and-observability.md, contracts/api/compute.md]
---

# 错误码、异常传播与降级标识字典

本页归档本仓真实存在的异常类型、对外超文本传输协议状态映射、三类下游错误翻译与通知白名单告警。`nova/exception.py:58` 的 `NovaException` 是所有业务异常的基类，其 `code` 默认值为 `500`（`nova/exception.py:67`）；该文件共有 465 个顶层类定义，其中 133 个为异常子类。错误到状态的完整转换规则见[入向接口契约全集](api-reference.md)，术语精确符号见[术语表](../overview/glossary.md)。

## 1. 异常捕获与协议状态映射规则

| 边界位置 | 捕获的内部异常类型 | 映射后的对外状态与错误结构 | 是否阻断写盘或重试 | 源码锚点 |
|---|---|---|---|---|
| `nova/api/auth.py:101-103` | 空用户标识 | `401` 直接返回，不进入控制器 | 阻断访问 | `nova/api/auth.py:72,101-103` |
| `nova/api/openstack/wsgi.py:399-400` | `Forbidden` | `Fault(HTTPForbidden)`，错误名 `forbidden` | 阻断访问 | `nova/api/openstack/wsgi.py:399-400` |
| `nova/api/openstack/wsgi.py:405-407` | `Invalid` | `Fault(ConvertedException)`，携带原异常 `code` | 阻断写入 | `nova/api/openstack/wsgi.py:405-407` |
| `nova/api/openstack/wsgi.py:408-412` | `TypeError` | `Fault(HTTPBadRequest)` 即 `400` | 阻断写入 | `nova/api/openstack/wsgi.py:408-412` |
| `nova/api/openstack/wsgi.py:416-418` | `webob.exc.HTTPException` | 原样包装为 `Fault` | 取决于原状态 | `nova/api/openstack/wsgi.py:416-418` |
| `nova/api/openstack/wsgi.py:999-1010` | 全部 `Fault` | 按 `_fault_names` 取错误名，缺省 `computeFault` | 不重试 | `nova/api/openstack/wsgi.py:999,1026` |
| `nova/rpc.py:387-388` | 非白名单旧式通知 | 仅告警，不阻断业务 | 不阻断 | `nova/rpc.py:368-369,387-388` |

`ResourceExceptionHandler`（`nova/api/openstack/wsgi.py:384`）的上下文管理器集中在控制器的 `Resource` 包装层，因此控制器内部抛出的业务异常最终都经此转换成 `Fault`。状态到错误名的映射表在 `nova/api/openstack/wsgi.py:999-1010` 明确定义 `400` 为 `badRequest`、`401` 为 `unauthorized`、`403` 为 `forbidden`、`404` 为 `itemNotFound`、`409` 为 `conflictingRequest`、`503` 为 `serviceUnavailable`。

## 2. 对外接口与领域层错误全表

| 错误类型 | `code` 或状态 | 定义位置 | 精确触发条件 | 调用方处置动作 |
|---|---|---|---|---|
| `NovaException` | `500` | `nova/exception.py:58`、`:67` | 兜底未知异常，`msg_fmt` 在 `:66` 定义 | 记录堆栈并返回服务错误 |
| `Forbidden` | 继承 `NovaException` | `nova/exception.py:155` | 策略或归属校验不通过 | 返回 `403`，提示权限不足 |
| `Invalid` | 继承 `NovaException` | `nova/exception.py:178` | 通用参数非法 | 返回 `400` 并修正请求体 |
| `InvalidInput` | 继承 `Invalid` | `nova/exception.py:295` | 字段取值或组合非法 | 对照端点字段字典修正入参 |
| `ServiceUnavailable` | 继承 `Invalid` | `nova/exception.py:452` | 依赖服务不可用 | 退避重试或切换可用区 |
| `ConvertedException` | 由原异常携带 | `nova/api/openstack/wsgi.py:405-407` | 控制器抛出 `Invalid` 子类 | 读取响应体 `code` 与说明 |
| `VersionNotFoundForAPIMethod` | 透传不转换 | `nova/api/openstack/wsgi.py:402-403` | 接口微版本不支持 | 降级请求版本 |
| `MalformedRequestBody` | `400` | `nova/api/openstack/wsgi.py:378` | 请求体解析失败 | 检查超文本传输协议请求体格式 |

`NovaException.__init__`（`nova/exception.py:79-88`）把 `msg_fmt` 用关键字参数格式化为最终消息，所有子类只声明 `msg_fmt` 与可选 `code`，禁止在业务代码里直接拼接错误字符串。异常类总数 133 的口径来自以 `Exception` 为基类的类定义计数，新增异常必须继承本体系的某个类，才能在API边界被正确转换。

## 3. 下游错误码翻译矩阵

| 下游系统 | 下游原始错误 | 本仓拦截位置 | 翻译后的本仓错误 | 源码锚点 |
|---|---|---|---|---|
| `neutron` | `InvalidIpForNetworkClient` | 端口创建分支 | `InvalidInput`，说明固定网际协议地址非法 | `nova/network/neutronv2/api.py:399-407` |
| `neutron` | `IpAddressInUseClient` | 端口创建分支 | `FixedIpAlreadyInUse` | `nova/network/neutronv2/api.py:408-412` |
| `neutron` | `OverQuotaClient` | 端口创建分支 | `PortLimitExceeded` | `nova/network/neutronv2/api.py:413-417` |
| `neutron` | `IpAddressGenerationFailureClient` | 端口创建分支 | `NoMoreFixedIps` | `nova/network/neutronv2/api.py:418-421` |
| `neutron` | `NeutronClientException` | 端口创建兜底 | 记录堆栈后原样重抛 | `nova/network/neutronv2/api.py:422-425` |
| `glance` | 镜像未授权与未找到 | `_translate_image_exception` | `ImageNotAuthorized` / `ImageNotFound` / `ImageBadRequest` | `nova/image/glance.py:830-837` |
| `glance` | 通用客户端异常 | `_translate_plain_exception` | `Forbidden` / `NotFound` / `Invalid` | `nova/image/glance.py:842-849` |
| `cinder` | 连接异常与键石认证连接异常 | `translate_cinder_exception` | `CinderConnectionFailed` / `InvalidInput` / `Forbidden` | `nova/volume/cinder.py:230-247` |
| `cinder` | 卷未找到与超限 | `translate_volume_exception` | `VolumeNotFound` / `OverQuota` / `VolumeAttachmentNotFound` | `nova/volume/cinder.py:252-300` |

`_reraise_translated_image_exception`（`nova/image/glance.py:816`）与 `_reraise_translated_exception`（`nova/image/glance.py:823`）负责在翻译异常时保留原始堆栈，避免排障时丢失下游现场。`translate_cinder_exception`（`nova/volume/cinder.py:230`）与 `translate_volume_exception`（`nova/volume/cinder.py:252`）是装饰器，应用到具体卷方法后才生效；逐键请求组装见[上下游映射矩阵](../integrations/topology-and-mapping.md)。

## 4. 通知白名单与异步失败标识

| 标识字符串或机制 | 产出位置 | 触发条件 | 系统自动行为 | 源码锚点 |
|---|---|---|---|---|
| `allowed_legacy_notification_event_types` | `LegacyValidatingNotifier` 类字段 | 旧式通知事件类型不在白名单 | 记录告警并跳过发送 | `nova/rpc.py:238,250` |
| `is not a versioned notification and not whitelisted` | 告警文案 | 事件既非版本化通知也不在白名单 | 写日志，不阻断业务 | `nova/rpc.py:368-369` |
| `wrap_exception` 特殊载荷 | `_is_wrap_exception_notification` | 事件由异常包装装饰器产生 | 允许通过白名单校验 | `nova/rpc.py:377-383` |
| `notification_format` 取值 `unversioned` / `both` | 通知传输初始化 | 配置决定通知格式 | 选择旧式或双格式通知器 | `nova/rpc.py:67-78` |

白名单在 `nova/rpc.py:250` 明确标注「不再允许新增旧式通知」，因此新增事件必须实现为版本化通知，不能往白名单追加字面量。该约束与运行排障直接相关，决策树见[可观测性与故障定位](../operations/runbook-and-observability.md)。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增业务异常：在 `nova/exception.py` 声明 `NovaException` 子类并定义 `msg_fmt` → 若需特定对外状态，确认 `nova/api/openstack/wsgi.py:384` 的转换器能否识别 → 同步本页第 2 节与[接口契约全集](api-reference.md)错误分支。
2. 新增下游错误翻译：在对应封装模块增加 `except` 分支并抛出本仓异常 → 复查装饰器是否已挂到目标方法 → 更新本页第 3 节与对应下游契约页。
3. 调整对外状态映射：改 `nova/api/openstack/wsgi.py:399-418` 的异常分支时，必须同步 `:999-1010` 的 `_fault_names` 字典，否则客户端拿到的错误名与新状态不一致。
4. 新增通知事件：不得修改 `nova/rpc.py:250` 的白名单，改为实现版本化通知并更新[可观测性与故障定位](../operations/runbook-and-observability.md)的信号表。
5. 验证命令：执行 `python -m pytest nova/tests/unit/api/openstack/test_faults.py -q` 与 `python -m pytest nova/tests/unit/test_exception.py -q`，覆盖错误包装与异常格式化两条链路。
