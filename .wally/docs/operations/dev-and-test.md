---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [tox.ini, setup.cfg, .testr.conf, test-requirements.txt, requirements.txt, tests-py3.txt, tests-functional-py3.txt, HACKING.rst, CONTRIBUTING.rst, nova/tests/unit/test_service.py, nova/tests/unit/compute/test_compute.py, nova/tests/unit/scheduler/test_scheduler.py, nova/tests/unit/db/test_db_api.py]
symbols: [envlist, OS_TEST_PATH, test_command, build_sphinx, build_apiguide, ostestr, subunit.run]
upstream: [INDEX.md, overview/system-architecture.md, contracts/configuration.md]
downstream: [operations/deployment-and-runtime.md, contracts/api/compute.md]
---

# 构建启动与单测验证手册

本页给出 Nova 本仓可执行验证命令的真实来源。`tox.ini:1-3` 声明测试矩阵为 `py35`、`py27`、`functional`、`pep8` 与 `pip-missing-reqs`，`tox.ini:14` 把 `OS_TEST_PATH` 固定为 `./nova/tests/unit`，`.testr.conf:2-5` 定义基于 `subunit.run` 的发现命令。`nova/tests/` 下有 696 个 Python 文件；所有修改应以精准单测验证为主、全量门禁验证为辅。运行期配置来源见[配置全集](../contracts/configuration.md)。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源 | 备注 |
|---|---|---|---|
| 安装运行依赖 | `pip install -r requirements.txt` | `requirements.txt` | 与 `setup.cfg` 的打包元数据一致 |
| 安装测试依赖 | `pip install -r test-requirements.txt` | `test-requirements.txt`；`tox.ini:18` | 虚拟环境由 `usedevelop = True` 复用源码 |
| 全量单元测试 | `tox -e py35` 或 `tox -e py27` | `tox.ini:1-3,26-40` | 分别调用 `bash tools/pretty_tox3.sh` 与 `ostestr` |
| 指定单元测试 | `tox -e py35 -- nova.tests.unit.test_service` | `tox.ini:14,32` | 透传给测试发现的参数 |
| 功能测试 | `tox -e functional` | `tox.ini:57-69` | 使用 Python 2.7 基线，含消息中间件依赖 |
| 代码风格检查 | `tox -e pep8` | `tox.ini:38-46` | 调用 `bash tools/flake8wrap.sh` 并校验文档内 JSON |
| 增量风格检查 | `tox -e fast8` | `tox.ini:48-55` | 仅检查相对 `HEAD-1` 的改动 |
| 依赖缺失检查 | `tox -e pip-missing-reqs` | `tox.ini:2` | 核对运行依赖是否声明完整 |
| 文档构建 | `python setup.py build_sphinx` | `setup.cfg:90-94` | 输出到 `doc/build`，警告视为错误 |
| 接口文档构建 | `python setup.py build_apiguide` | `setup.cfg:96-99` | 输出到 `api-guide/build` |

`.testr.conf:2-5` 的发现命令默认超时 `OS_TEST_TIMEOUT=160` 秒，并支持 `LISTOPT` 与 `IDOPTION` 两次执行模式；`group_regex`（`.testr.conf:18`）保证同一放置接口测试文件内的有序请求序列落在同一进程。

## 2. 源码模块到必跑回归测试映射表

| 被修改的源码模块 | 必跑测试文件 | 关键覆盖点 | 精确运行命令 |
|---|---|---|---|
| `nova/service.py`、`nova/cmd/api.py` | `nova/tests/unit/test_service.py` | 服务创建、管理器查表、周期任务装配 | `python -m pytest nova/tests/unit/test_service.py -q` |
| `nova/api/openstack/compute/servers.py`、`routes.py` | `nova/tests/unit/api/openstack/compute/test_serversV21.py`、`nova/tests/unit/api/openstack/test_mapper.py` | 创建实例、动作分发、路由顺序 | `python -m pytest nova/tests/unit/api/openstack/compute/test_serversV21.py nova/tests/unit/api/openstack/test_mapper.py -q` |
| `nova/api/auth.py` | `nova/tests/unit/api/openstack/compute/test_auth.py` | 上下文注入与鉴权分支 | `python -m pytest nova/tests/unit/api/openstack/compute/test_auth.py -q` |
| `nova/compute/api.py`、`nova/compute/manager.py` | `nova/tests/unit/compute/test_compute.py` | 创建、迁移、删除编排链 | `python -m pytest nova/tests/unit/compute/test_compute.py -q` |
| `nova/scheduler/manager.py`、`nova/scheduler/rpcapi.py` | `nova/tests/unit/scheduler/test_scheduler.py` | 候选主机选择、过滤器与权重 | `python -m pytest nova/tests/unit/scheduler/test_scheduler.py -q` |
| `nova/db/sqlalchemy/api.py` | `nova/tests/unit/db/test_db_api.py` | 数据访问层增删改查 | `python -m pytest nova/tests/unit/db/test_db_api.py -q` |
| `nova/rpc.py`、`nova/compute/rpcapi.py` | `nova/tests/unit/test_rpc.py` | 通知白名单与消息序列化 | `python -m pytest nova/tests/unit/test_rpc.py -q` |
| `nova/api/openstack/placement/handlers/` | `nova/tests/functional/api/openstack/placement/` | 放置接口有序请求序列 | `python -m pytest nova/tests/functional/api/openstack/placement -q` |
| `nova/exception.py`、`nova/api/openstack/wsgi.py` | `nova/tests/unit/test_exception.py`、`nova/tests/unit/api/openstack/test_faults.py` | 异常格式化与错误包装 | `python -m pytest nova/tests/unit/test_exception.py nova/tests/unit/api/openstack/test_faults.py -q` |

`nova/tests/unit/db/test_sqlalchemy_api.py` 在本快照中不存在，数据库单元测试入口为 `nova/tests/unit/db/test_db_api.py`，引用旧路径会导致测试发现为空。

## 3. 测试环境隔离与夹具编写规范

| 约定 | 精确做法 | 依据 |
|---|---|---|
| 测试路径固定 | `OS_TEST_PATH=./nova/tests/unit`，功能测试另用 `nova/tests/functional/` | `tox.ini:14`；`nova/tests/functional/` |
| 测试基类 | 优先继承 `nova.test.NoDBTestCase`，避免真实数据库连接 | `nova/tests/unit/api/openstack/compute/test_api.py:28` |
| 配置隔离 | 使用 `nova/tests/unit/conf_fixture.py` 提供的配置夹具重置全局配置 | `nova/tests/unit/conf_fixture.py` |
| 依赖替身 | 用 `fakes.wsgi_app_v21()` 构造接口应用，避免真实鉴权与消息中间件 | `nova/tests/unit/api/openstack/fakes.py`、`nova/tests/unit/api/openstack/compute/test_api.py:32` |
| 已知不稳定用例 | `tests-py3.txt` 列出随机失败用例，`tests-functional-py3.txt` 记录功能测试基线 | `tests-py3.txt:1-7`；`tests-functional-py3.txt:1` |
| 提交禁令 | 禁止提交测试生成的临时数据库、日志、消息轨迹与会话记录 | `HACKING.rst`、`CONTRIBUTING.rst` |

修改源码时禁止自创绕过隔离的写法：不要直连真实数据库、不要启动真实消息中间件、不要在单测里写死宿主机路径。`HACKING.rst` 与 `CONTRIBUTING.rst` 是提交前必须遵循的工程约定，涉及行为变更的说明应写入提交信息并关联对应测试。

## 4. 测试分层与门禁选择

| 层级 | 目录 | 触发时机 | 取舍规则 |
|---|---|---|---|
| 单元测试 | `nova/tests/unit/` | 每次修改对应模块 | 必跑精准用例，改配置解析或对象版本时扩到相关模块 |
| 功能测试 | `nova/tests/functional/` | 涉及接口协议、数据库迁移或跨服务调用 | 需要外部依赖时优先用夹具替身，无法替身再起真实服务 |
| 风格与依赖 | `tox -e pep8,fast8,pip-missing-reqs` | 提交前 | 增量改动先跑 `fast8`，全量再跑 `pep8` |
| 文档构建 | `build_sphinx` 与 `build_apiguide` | 改文档或接口契约时 | 警告视为错误，需保证链接与符号字面正确 |

测试命令统一在仓库根目录执行；若需复现接口层问题，可调用[部署与运行契约](deployment-and-runtime.md)描述的进程启动方式配合功能测试夹具，接口契约逐项见[计算接口分组页](../contracts/api/compute.md)。选择门禁层级时遵循最小充分原则：只改一个配置模块的默认值，跑该模块单测与 `tox -e pep8` 即可；改远程过程调用方法签名，必须追加消息序列化与功能测试两层；改对象字段则必须覆盖版本兼容用例。全量 `python -m pytest nova/tests/unit -q` 用于提交前基线，不用于每次迭代，避免把噪声用例的随机失败误判为本次改动引入。`tests-py3.txt` 与 `tests-functional-py3.txt` 是已知不稳定用例清单，排查失败时先比对清单再决定是否深入。

## 共变耦合与修改清单（Co-Change Playbook）

1. 新增生产代码文件：同步增补对应单测文件并更新本页第 2 节映射表，避免新模块无回归覆盖。
2. 修改对象版本：升 `VERSION` 后补 `obj_from_primitive` 兼容用例，并重跑 `nova/tests/unit/objects/` 与调度单测。
3. 调整测试矩阵：改 `tox.ini:1-3` 后必须核对 `.testr.conf` 的发现命令与测试清单文件，避免门禁环境与实际测试路径不一致。
4. 新增接口：在 `nova/tests/unit/api/openstack/compute/` 增补控制器用例，并同步[入向接口契约全集](../contracts/api-reference.md)的接口表。
5. 验证命令：以 `python -m pytest nova/tests/unit -q` 为全量基线，再按本页第 2 节逐模块精准复跑。
