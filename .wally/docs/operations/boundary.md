---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: [setup.cfg, nova/conf/opts.py, nova/api/ec2/cloud.py, nova/api/openstack/wsgi_app.py, nova/network/neutronv2/api.py, nova/image/glance.py, nova/volume/cinder.py, nova/scheduler/client/report.py, nova/rpc.py, etc/nova/api-paste.ini]
symbols: [list_opts, CloudController, LegacyValidatingNotifier, NovaObjectSerializer, get_allocation_candidates]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/pitfalls-and-adr.md, integrations/index.md]
---

# 认知边界与外部黑盒声明

本页界定本套文档已核验的源码快照、仓外不可见的黑盒服务、静态代码分析的局限与生成物可信度，防止把弱命中当字面证据或脑补仓外实现。外部服务的本仓客户端契约见[集成总览](../integrations/index.md)，历史死路径见[高危修改清单](pitfalls-and-adr.md)。

## 1. 核验基准快照与生成物状态

| 项目 | 本快照事实 |
|---|---|
| 分支 | `chore/wally-init-20261129-c62750` |
| 完整提交号 | `92851c2895d3f722b113d23e827f49e13e14115f` |
| 文档生成模式 | 自动生成，页面头部一律标记 `status: draft`、`origin: generated` |
| 已扫描的源码顶层目录 | `nova/api`、`nova/cmd`、`nova/compute`、`nova/scheduler`、`nova/conductor`、`nova/cells`、`nova/conf`、`nova/db`、`nova/objects`、`nova/network`、`nova/image`、`nova/volume`、`nova/virt`、`nova/tests` 等 |
| 不在本仓的内容 | 部署编排清单、镜像构建定义、凭据与密钥实体、外部服务端实现 |

生成物只描述当前快照：源码改动后必须按各页 `路径:行号` 回读核验字面实现。任何页面都没有自封为 `verified` 的权限；人工精修页即使存在也不得被自动生成覆盖。

## 2. 仓库外黑盒系统清单

| 外部黑盒目标 | 本仓边界文件 | 本仓已核实的契约范围 | 不可见的远端范围 |
|---|---|---|---|
| `keystone` | `nova/api/auth.py:72` | 令牌与服务目录的上下文转换，401 返回 | 令牌签发与吊销、用户与角色数据 |
| `glance` | `nova/image/glance.py:816-849` | 身份头字典、镜像异常翻译 | 镜像存储后端与配额策略 |
| `cinder` | `nova/volume/cinder.py:230-305` | 卷请求字典与异常翻译 | 卷驱动与快照后端 |
| `neutron` | `nova/network/neutronv2/api.py:399-425` | 端口请求字典键与地址错误翻译 | 网络控制器与底层交换 |
| `placement` | `nova/scheduler/client/report.py:315` | 候选查询串与分配请求字典 | 资源账本存储与一致性策略 |
| `rabbitmq` | `nova/rpc.py:48-51,238` | 主题常量、通知器与白名单校验 | 消息持久化、限流与镜像队列 |
| `mysql` | `nova/conf/database.py:54-73` | 连接配置与数据访问函数调用 | 数据库实例内部状态与备份策略 |
| `ec2-api` 独立服务 | `nova/api/ec2/cloud.py:23-31` | 仅废弃占位类，无在用请求处理 | 真实接口动作与兼容语义 |

`nova/api/ec2/cloud.py` 在本快照只有 31 行，构造函数直接报告「树内 EC2 接口已在 Mitaka 移除」，因此本仓不存在可枚举的 EC2 动作接口；声明为 `[外部黑盒：本仓未包含服务端实现]`。

## 3. 动态分发与运行期注入边界

| 动态机制位置 | 机制说明 | 注意事项 |
|---|---|---|
| `nova/conf/opts.py:42-64` | 按模块名动态导入配置组 | 新增文件必须可被 `importlib.import_module` 解析 |
| `setup.cfg:30-44` | 配置选项、策略与策略规则入口点 | 外部工具通过入口点枚举，不导入业务代码 |
| `setup.cfg:76-88` | 调度驱动、宿主机管理器与网际协议后端插件入口点 | 实际驱动由配置在运行时选择，源码无法静态确定唯一实现 |
| `nova/conf/compute.py:33` | `compute_driver` 决定虚拟化驱动 | `nova/virt/` 下多驱动并存，未加载目录不等于死代码 |
| `nova/api/metadata/base.py:200-202` | 按配置字符串导入厂商数据驱动 | 类路径写错只会在运行期暴露 |
| `nova/api/openstack/wsgi_app.py:38` | 通过 `OS_NOVA_CONFIG_DIR` 指向宿主机配置目录 | 目标文件内容不在 Git 仓内，测试须用临时目录模拟 |
| `nova/service.py:54-62` | 二进制名到管理器类的字符串映射 | 改名不会触发静态检查，须人工核对 |
| `etc/nova/api-paste.ini:1-87` | WSGI filter/app 名称与管道样例 | 仅提供可装载名称清单，实际启用的管道由运行期配置决定，样例内容不等于线上配置 |

静态分析无法回答运行期问题：某个插件是否被加载、外部服务是否可达、配置项在宿主环境的实际取值。排障时必须结合运行环境的配置与命令输出，命令入口见[可观测性与故障定位](runbook-and-observability.md)。

## 4. 字面证据纪律与可信度分层

| 命中类型 | 判定规则 | 处置动作 |
|---|---|---|
| 源码字面存在 | `Read` 或 `Grep` 找到符号与行号 | 可作为契约依据引用 |
| 邻近词弱命中 | 语义搜索仅返回相近概念 | 必须回读原文，未找到则标注 `[仓库内未找到字面实现]` |
| 仓外实现 | 仅有本仓客户端调用封装 | 标注 `[外部黑盒：本仓未包含服务端实现]`，禁止猜测远端内部逻辑 |
| 生成目录 | `nova/locale/` 等由工具链产出 | 不手工编辑，不作为业务入口 |
| 配置样例 | 本仓无 `etc/nova/nova.conf.sample` | 以 `etc/nova/nova-config-generator.conf` 与 `etc/nova/README-nova.conf.txt` 为准 |

错误码、配置项与接口清单三类契约的核验方法分别见[错误码字典](../contracts/error-codes.md)、[配置全集](../contracts/configuration.md)与[入向接口契约全集](../contracts/api-reference.md)。

## 共变耦合与修改清单（Co-Change Playbook）

1. 源码快照变更：提交号变动后，按[入向接口契约全集](../contracts/api-reference.md)的接口表与[高危修改清单](pitfalls-and-adr.md)的锚点逐项回读，修正漂移行号。
2. 新增外部依赖：在对应下游契约页补齐请求字典后，同步本页第 2 节黑盒清单，明确远端不可见范围。
3. 新增插件入口点：改 `setup.cfg:76-88` 后同步本页第 3 节，并在[配置全集](../contracts/configuration.md)登记运行期选择项。
4. 遇到弱命中：先回读原文；无字面证据时按第 4 节标注，禁止把猜测写成事实。
5. 验证命令：执行 `python -m pytest nova/tests/unit/test_conf.py -q` 与 `python -m pytest nova/tests/unit/api/openstack -q`，确认入口点枚举与接口契约未因快照漂移失效。
