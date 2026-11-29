---
kind: component
scope: nova-cli-and-entrypoints
status: draft
origin: generated
source_paths: [setup.cfg, nova/cmd/manage.py, nova/cmd/common.py, nova/cmd/status.py, nova/cmd/policy_check.py, nova/cmd/api.py, nova/cmd/compute.py]
symbols: [main, CATEGORIES, category_opt, get_action_fn, add_command_parsers, UpgradeCheckCode, UpgradeCheckResult, _upgrade_checks, PolicyCommands]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [contracts/api-reference.md, contracts/configuration.md, operations/deployment-and-runtime.md]
---

# Nova 命令行与进程入口：二进制分发、子命令路由与退出码契约

Nova 不附带需要构建的 Web 前端，交互面由 `setup.cfg` 注册的 CLI 二进制构成：`nova-manage` 负责运维与数据迁移，`nova-status` 负责升级前检查，`nova-policy` 负责策略求值，另有 `nova-novncproxy` 等控制台代理。这些命令共用 `nova/cmd/common.py` 的 argparse 子命令装配器，但不启动 HTTP 服务；需要 HTTP 的接口一律走 [`contracts/api-reference.md`](../contracts/api-reference.md)。

## 1. CLI 二进制与入口分发表

`setup.cfg:49-70` 的 `console_scripts` 段是全部可执行入口的权威清单，`setup.cfg:71-74` 的 `wsgi_scripts` 段则是供外部 WSGI 服务器加载的 application 工厂。二者都在安装时生成可执行脚本或 WSGI 入口，但生命周期不同：CLI 执行一次即退出，WSGI 入口常驻。

| 二进制 | 入口符号 | 源码锚点 | 用途分类 |
|---|---|---|---|
| `nova-manage` | `nova.cmd.manage:main` | `setup.cfg:60`、`nova/cmd/manage.py:1672` | 数据库同步、cell 映射、配额、宿主等操作 |
| `nova-status` | `nova.cmd.status:main` | `setup.cfg:69`、`nova/cmd/status.py:444` | 升级前检查，返回 `SUCCESS`/`WARNING`/`FAILURE` |
| `nova-policy` | `nova.cmd.policy_check:main` | `setup.cfg:63`、`nova/cmd/policy_check.py:154` | 离线校验 policy 规则与目标 |
| `nova-api` | `nova.cmd.api:main` | `setup.cfg:50`、`nova/cmd/api.py:39` | 常驻 WSGI 服务，非一次性 CLI |
| `nova-compute` | `nova.cmd.compute:main` | `setup.cfg:54`、`nova/cmd/compute.py:42` | 常驻计算服务，非一次性 CLI |
| `nova-novncproxy` / `nova-serialproxy` / `nova-spicehtml5proxy` / `nova-xvpvncproxy` | 各自 `nova.cmd.*:main` | `setup.cfg:62,67-68,70` | 控制台代理，转发 WebSocket/HTTP 流量 |
| `nova-rootwrap` / `nova-rootwrap-daemon` | `oslo_rootwrap.cmd:main` / `:daemon` | `setup.cfg:64-65` | 特权命令白名单执行器 |
| `nova-api-wsgi` 等 | `nova.api.*.wsgi:init_application` | `setup.cfg:71-74` | WSGI 工厂，供外部服务器加载 |

`nova-manage` 的 13 个命令类在 `nova/cmd/manage.py:1641-1655` 的 `CATEGORIES` 字典中登记：`account`、`agent`、`api_db`、`cell`、`cell_v2`、`db`、`floating`、`host`、`logs`、`network`、`project`、`shell`、`quota`。每个类用 `@cmd_common.args` 装饰的方法暴露为子命令，`nova/cmd/manage.py:112-114` 把 `args` 与 `action_description` 直接绑定到 `cmd_common`，因此新增子命令不需要改 argparse 骨架。

## 2. 命令到处理器的路由调用树

三条 CLI 主函数使用同一套路：`cfg.SubCommandOpt('category', ..., handler=add_command_parsers)` 注册分类 → `config.parse_args(sys.argv)` 解析 → `cmd_common.get_action_fn()` 取出目标函数 → 调用并处理退出码。

```text
nova-manage -> nova/cmd/manage.py:1672 main() -> 进程退出码
  ├─ nova/cmd/common.py:78 add_command_parsers(subparsers, categories) -> argparse 子命令解析器
  ├─ nova/cmd/manage.py:1662 category_opt -> cfg.SubCommandOpt("category", handler=add_command_parsers)
  ├─ nova/cmd/common.py:139 get_action_fn() -> (fn, fn_args, fn_kwargs)
  └─ nova/cmd/manage.py:1692 fn(*fn_args, **fn_kwargs) -> ret → 正常返回 ret，异常返回 1
```

```mermaid
graph LR
    A["命令行二进制"] --> B["SubCommandOpt 分类"]
    B --> C["add_command_parsers 装配"]
    C --> D["get_action_fn 解析"]
    D --> E["命令类方法执行"]
    E --> F["结果表格或退出码"]
```

`nova/cmd/common.py:78` 的 `add_command_parsers(subparsers, categories)` 根据 `CATEGORIES` 反射生成子命令；`nova/cmd/common.py:129` 的 `print_bash_completion(categories)` 提供 `bash-completion` 输出；`nova/cmd/common.py:139` 的 `get_action_fn()` 返回可调用对象及其实参。`nova/cmd/manage.py:1682-1688` 对 `version` 与 `bash-completion` 两个特殊类别直接返回，不进入命令分发表；`nova/cmd/manage.py:1690-1701` 的异常分支在 `--post-mortem` 打开时进入 `pdb.post_mortem()`，否则打印栈回溯并返回 1。命令执行完毕后 `nova/cmd/manage.py:1693` 调用 `rpc.cleanup()` 释放 transport。

## 3. 升级检查与策略检查的状态契约

`nova/cmd/status.py:51` 的 `UpgradeCheckCode` 是 `enum.IntEnum`：`SUCCESS = 0`、`WARNING = 1`、`FAILURE = 2`（`:58-66`），`UPGRADE_CHECK_MSG_MAP`（`:69-73`）把它们映射为可读文案。`nova/cmd/status.py:76` 的 `UpgradeCheckResult` 持有 `code` 与 `details`，后者在告警或失败时给出诊断与处置建议。`nova/cmd/status.py:91` 的 `UpgradeCommands` 在 `_upgrade_checks`（`:360-367`）中按序执行三项检查：`Cells v2`、`Placement API`、`Resource Providers`，顺序不可调换，因为后者依赖前者的结论；`check()`（`:375`）聚合为最终 `UpgradeCheckCode`。

| 检查项 | 函数锚点 | 输入源 | 判定要点 |
|---|---|---|---|
| Cells v2 | `nova/cmd/status.py:362` 的 `_check_cellsv2` | cell mapping 表 | cell 映射是否完整 |
| Placement API | `nova/cmd/status.py:364` 的 `_check_placement` | placement 端点 | 服务是否可达 |
| Resource Providers | `nova/cmd/status.py:366` 的 `_check_resource_providers` | placement provider 与 `compute_nodes` | provider 数量不少于计算节点数，否则返回 `WARNING`（`:348`） |

`nova/cmd/status.py:444` 的 `main()` 只注册一个 `upgrade` 分类（`CATEGORIES` 在 `:429-431`），`version` 与 `bash-completion` 仍直接返回 0；异常时返回 255（`:461-464`），刻意避开升级检查的 0/1/2，以免运维脚本把异常误判为检查失败。`nova/cmd/policy_check.py:58` 的 `PolicyCommands` 提供 `check()`（`:73`），通过 `--api-name` 与 `--target` 参数（`:65-68`）离线求值策略；其 `CATEGORIES` 在 `:139`，`main()` 在 `:154`，复用同一套 `cmd_common` 路由。

## 4. 无 HTTP 的服务入口与代理进程对照

CLI 与常驻服务共用 `setup.cfg` 入口表，但 `nova/cmd/api.py:39` 的 `main()` 走 `enabled_apis` 循环并启动 `service.WSGIService`，`nova/cmd/compute.py:42` 的 `main()` 走 `objects.register_all()` → `block_db_access` → `service.Service.create()` → `service.serve()`；两者都不解析业务子命令，也没有 `CATEGORIES`。`nova/cmd/status.py:376-381` 的文档字符串明确说明升级检查会访问多个 Nova 数据库与 placement 等外部服务，因此它是“带外部依赖的离线检查”，而非纯本地命令。

代理类二进制（`setup.cfg:62,67-68,70`）承担控制台流量转发，其配置集中在 [`contracts/configuration.md`](../contracts/configuration.md)；部署时如何与 nova-compute、Keystone 协同见 [`operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md)。服务级 API 的鉴权与路由骨架见 [`architecture/api-service.md`](api-service.md)，本页不重复展开。代理进程虽然名称相近，却不参与实例生命周期编排：它们只把控制台协议桥接到计算节点上的 virt 驱动，配置错误时表现为控制台打不开而非实例创建失败，排查路径与 CLI 子命令完全不同。运维脚本若需要读取实例状态，应调用 HTTP API 或经 conductor 查询对象，不能依赖 `nova-manage` 的输出格式，因为表格列属于展示层契约，可能随版本调整。

## 5. 输出与错误边界

`nova-manage` 与 `nova-status` 均用 `prettytable` 输出结构化结果，`nova/cmd/status.py:369-373` 的 `_get_details()` 把告警详情按 60 字符折行并加缩进，便于终端阅读。错误边界由各 `main()` 的异常分支统一收口：`nova/cmd/manage.py:1695-1701` 返回 1，`nova/cmd/status.py:461-464` 返回 255，`nova/cmd/policy_check.py:154` 起的 `main()` 沿用 `cmd_common.get_action_fn()` 的解析结果。编写自动化脚本时应按“0 正常、1 通用失败、255 检查异常”区分退出码；HTTP 侧错误码不在此列，统一见 [`contracts/error-codes.md`](../contracts/error-codes.md)。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增 `nova-manage` 子命令：在 `nova/cmd/manage.py` 定义命令类并用 `@cmd_common.args` 装饰方法 → 把类登记进 `nova/cmd/manage.py:1641-1655` 的 `CATEGORIES` → 同步 [`operations/runbook-and-observability.md`](../operations/runbook-and-observability.md) 的运维手册。
2. 新增 CLI 二进制：在 `setup.cfg:49-70` 登记入口 → 实现 `main()` 并复用 `nova/cmd/common.py:78` 的 `add_command_parsers()` 与 `:139` 的 `get_action_fn()` → 若为常驻服务，确认 `nova/service.py:54-62` 的 `SERVICE_MANAGERS` 是否需要同步登记 Manager。
3. 调整升级检查：`nova/cmd/status.py:360-367` 的 `_upgrade_checks` 有顺序依赖，新增检查须评估前置条件并同步 [`contracts/error-codes.md`](../contracts/error-codes.md) 的退出码说明；不得把新检查塞进旧白名单。
4. 修改退出码：`nova/cmd/status.py:461-464` 的 255 专用于异常，改动前需确认不会与 `UpgradeCheckCode`（`:51-66`）的取值冲突，并更新自动化脚本约定。
5. 验证命令：在仓库根目录执行 `python -m pytest nova/tests/unit/cmd/test_common.py -q`、`python -m pytest nova/tests/unit/cmd/test_status.py -q` 与 `python -m pytest nova/tests/unit/cmd/test_policy_check.py -q`，分别覆盖子命令路由、升级检查与策略求值。
