# pytest mark 标记与用例管理

> 本文面向已有 pytest 基础（会写 `test_` 函数、能用 `pytest` 命令跑测试）的测试工程师，系统讲解 mark 标记机制和用例管理的进阶技巧。

---

## 目录

1. [内置 mark 概览](#1-内置-mark-概览)
2. [pytest.mark.skip —— 跳过用例](#2-pytestmarkskip--跳过用例)
3. [pytest.mark.xfail —— 标记预期失败](#3-pytestmarkxfail--标记预期失败)
4. [pytest.mark.parametrize —— 参数化测试](#4-pytestmarkparametrize--参数化测试)
5. [自定义 mark](#5-自定义-mark)
6. [mark 注册（pytest.ini / pyproject.toml）](#6-mark-注册pytestini--pyprojecttoml)
7. [按 mark 筛选用例](#7-按-mark-筛选用例)
8. [用例执行顺序控制](#8-用例执行顺序控制)
9. [conftest.py 的使用](#9-conftestpy-的使用)
10. [测试目录结构最佳实践](#10-测试目录结构最佳实践)
11. [综合实战：完整项目示例](#11-综合实战完整项目示例)

---

## 1. 内置 mark 概览

pytest 通过 `@pytest.mark.xxx` 装饰器为用例打"标记（mark）"。标记的用途包括：

- 控制用例是否执行（skip / xfail）
- 提供多组输入数据（parametrize）
- 自定义业务分类（自定义 mark）

查看当前环境已注册的 mark：

```bash
pytest --markers
```

---

## 2. pytest.mark.skip —— 跳过用例

### 2.1 概念

`skip` 表示"这条用例暂时不执行"。常见场景：

- 功能尚未开发完成
- 当前平台 / 环境不支持
- 依赖外部服务不可用

### 2.2 无条件跳过

```python
# test_skip_demo.py
import pytest

@pytest.mark.skip(reason="功能尚未实现，暂跳过")
def test_new_feature():
    assert 1 + 1 == 2


@pytest.mark.skip(reason="仅在 Linux 上运行")
def test_linux_only():
    import platform
    assert platform.system() == "Linux"
```

运行结果：

```
test_skip_demo.py ss                                                    [100%]
========================= 2 skipped in 0.01s =========================
```

### 2.3 条件跳过 —— skipif

```python
# test_skipif_demo.py
import sys
import pytest

@pytest.mark.skipif(sys.platform == "win32", reason="Windows 环境跳过")
def test_posix_feature():
    """此用例只在非 Windows 平台运行"""
    import os
    assert os.name == "posix"


# 从外部条件判断版本
@pytest.mark.skipif(
    sys.version_info < (3, 10),
    reason="需要 Python 3.10+，当前版本不支持 match-case 语法"
)
def test_match_case():
    value = "hello"
    match value:
        case "hello":
            result = "greet"
        case _:
            result = "unknown"
    assert result == "greet"
```

### 2.4 在用例内部动态跳过

```python
# test_dynamic_skip.py
import pytest
import os

def test_database_connection():
    db_host = os.environ.get("DB_HOST")
    if not db_host:
        pytest.skip("环境变量 DB_HOST 未设置，跳过数据库测试")
    # 正常的数据库测试逻辑 ...
    assert True
```

### 2.5 实际场景

| 场景 | 写法 |
|------|------|
| 功能未完成 | `@pytest.mark.skip(reason="TODO")` |
| 只在 CI 环境跑 | `@pytest.mark.skipif(not os.getenv("CI"), reason="仅 CI")` |
| 依赖外部 API | 用例内 `pytest.skip()` 动态判断 |
| 已知 bug 修复前 | `@pytest.mark.skip(reason="BUG-1234")` |

---

## 3. pytest.mark.xfail —— 标记预期失败

### 3.1 概念

`xfail` 表示"我知道这条用例会失败"。与 `skip` 的区别：

| | skip | xfail |
|---|------|-------|
| 含义 | 不执行 | 执行，但预期失败 |
| 通过了 | — | **xpass**（可配置是否报错） |
| 失败了 | — | **xfail**（符合预期，不报错） |

### 3.2 基本用法

```python
# test_xfail_demo.py
import pytest

@pytest.mark.xfail(reason="已知 BUG-5678，排序逻辑有误")
def test_sort_ascending():
    data = [3, 1, 2]
    # 当前排序实现有 bug，返回 [1, 3, 2]
    assert sorted(data) == [1, 3, 2]  # 故意写一个会失败的断言


@pytest.mark.xfail(reason="新接口尚未联调", strict=True)
def test_new_api():
    """strict=True 表示如果通过了反而要报错（xpass → FAIL）"""
    result = call_unstable_api()
    assert result.status_code == 200

def call_unstable_api():
    raise ConnectionError("接口不可用")
```

运行结果：

```
test_xfail_demo.py xX                                                 [100%]
========================= 1 xfailed, 1 xpassed in 0.02s =========================
```

- `x` = xfail（预期失败，确实失败了） → 算通过
- `X` = xpass（预期失败，但居然通过了） → 默认不算失败；`strict=True` 时算 FAIL

### 3.3 条件 xfail

```python
@pytest.mark.xfail(sys.platform == "win32", reason="Windows 下该行为不同")
def test_file_permissions():
    # Unix 文件权限测试
    assert True
```

### 3.4 实际场景

- **已知 bug**：标记 xfail，bug 修复后自动变为 xpass，提醒你移除标记
- **第三方库兼容性问题**：某些版本下行为不同
- **正在开发中的功能**：先写用例，标记 xfail，逐步让用例通过

---

## 4. pytest.mark.parametrize —— 参数化测试

### 4.1 概念

`parametrize` 是 pytest 最强大的内置 mark 之一。它允许你用**一套测试逻辑**覆盖**多组输入数据**，避免重复代码。

### 4.2 基本参数化

```python
# test_parametrize_basic.py
import pytest

@pytest.mark.parametrize("input_str, expected", [
    ("hello", 5),
    ("pytest", 6),
    ("", 0),
    ("a", 1),
    ("你好世界", 4),
])
def test_string_length(input_str, expected):
    assert len(input_str) == expected
```

运行结果：

```
test_parametrize_basic.py::test_string_length[hello-5]       PASSED
test_parametrize_basic.py::test_string_length[pytest-6]      PASSED
test_parametrize_basic.py::test_string_length[-0]            PASSED
test_parametrize_basic.py::test_string_length[a-1]           PASSED
test_parametrize_basic.py::test_string_length[你好世界-4]     PASSED
========================= 5 passed in 0.01s =========================
```

### 4.3 多参数组合

```python
# test_parametrize_combo.py
import pytest

@pytest.mark.parametrize("x", [1, 2, 3])
@pytest.mark.parametrize("y", [10, 20])
def test_multiply(x, y):
    """会生成 3×2 = 6 条用例（笛卡尔积）"""
    assert x * y == x * y
```

用例 ID 列表：

```
test_multiply[10-1]
test_multiply[20-1]
test_multiply[10-2]
test_multiply[20-2]
test_multiply[10-3]
test_multiply[20-3]
```

### 4.4 自定义用例 ID

```python
# test_parametrize_ids.py
import pytest

@pytest.mark.parametrize("browser, expected_engine", [
    pytest.param("chrome", "Blink", id="chrome-browser"),
    pytest.param("firefox", "Gecko", id="firefox-browser"),
    pytest.param("safari", "WebKit", id="safari-browser"),
], ids=["chrome", "firefox", "safari"])  # 也可以用 ids 参数
def test_browser_engine(browser, expected_engine):
    engines = {
        "chrome": "Blink",
        "firefox": "Gecko",
        "safari": "WebKit",
    }
    assert engines[browser] == expected_engine
```

### 4.5 参数化 + 标记组合

```python
# test_parametrize_marks.py
import pytest

@pytest.mark.parametrize("user, password, expected", [
    ("admin", "correct_pass", True),
    ("admin", "wrong_pass", False),
    pytest.param("guest", "", False, marks=pytest.mark.xfail(reason="guest 用户尚未实现")),
    pytest.param(None, None, False, marks=pytest.mark.skip(reason="空值暂不测试")),
])
def test_login(user, password, expected):
    def login(u, p):
        if u == "admin" and p == "correct_pass":
            return True
        return False
    assert login(user, password) == expected
```

### 4.6 实际场景

```python
# test_api_parametrize.py
import pytest

API_ENDPOINTS = [
    ("/api/users", 200),
    ("/api/products", 200),
    ("/api/orders", 200),
    ("/api/admin", 403),
    ("/api/nonexistent", 404),
]

@pytest.mark.parametrize("endpoint, expected_status", API_ENDPOINTS,
                         ids=[e[0] for e in API_ENDPOINTS])
def test_api_status_code(endpoint, expected_status):
    """验证各 API 端点返回正确的状态码"""
    # 模拟 HTTP 请求（实际项目中替换为 requests 调用）
    responses = {
        "/api/users": 200,
        "/api/products": 200,
        "/api/orders": 200,
        "/api/admin": 403,
        "/api/nonexistent": 404,
    }
    status = responses.get(endpoint, 500)
    assert status == expected_status
```

---

## 5. 自定义 mark

### 5.1 概念

除了内置的 `skip`、`xfail`、`parametrize`，pytest 允许你定义**任意名称的标记**，用于按业务维度分类用例。

### 5.2 定义与使用

```python
# test_custom_marks.py
import pytest

@pytest.mark.smoke
def test_homepage_loads():
    """冒烟测试：首页能否正常加载"""
    assert True

@pytest.mark.smoke
def test_login_success():
    """冒烟测试：登录功能"""
    assert True

@pytest.mark.regression
def test_user_profile_update():
    """回归测试：修改用户资料"""
    assert True

@pytest.mark.slow
def test_large_data_import():
    """慢速测试：大数据量导入"""
    import time
    time.sleep(0.1)  # 模拟耗时操作
    assert True

@pytest.mark.security
def test_sql_injection_prevention():
    """安全测试：SQL 注入防护"""
    malicious_input = "'; DROP TABLE users; --"
    # 模拟参数化查询，不会执行恶意 SQL
    assert "DROP" in malicious_input  # 简单演示

@pytest.mark.api
@pytest.mark.regression
def test_get_user_api():
    """同时打多个标记：既属于 API 测试，也属于回归测试"""
    assert True
```

### 5.3 自定义标记的实际价值

| 标记 | 用途 |
|------|------|
| `@pytest.mark.smoke` | 每次发版前快速验证核心功能 |
| `@pytest.mark.regression` | 全量回归测试 |
| `@pytest.mark.slow` | 可单独运行或排除 |
| `@pytest.mark.security` | 安全专项测试 |
| `@pytest.mark.api` | 接口测试 |
| `@pytest.mark.ui` | UI 自动化测试 |
| `@pytest.mark.p0` / `p1` / `p2` | 按优先级分类 |

---

## 6. mark 注册（pytest.ini / pyproject.toml）

### 6.1 为什么需要注册

未注册的自定义 mark 会产生警告：

```
PytestUnknownMarkWarning: Unknown pytest.mark.smoke - is this a typo?
```

注册后警告消失，同时 `pytest --markers` 能列出你的自定义标记。

### 6.2 使用 pytest.ini 注册

```ini
# pytest.ini（项目根目录）
[pytest]
markers =
    smoke: 冒烟测试，验证核心功能
    regression: 回归测试，全量验证
    slow: 耗时较长的测试
    security: 安全相关测试
    api: API 接口测试
    ui: UI 自动化测试
    p0: 最高优先级，必须通过
    p1: 高优先级
    p2: 低优先级
```

### 6.3 使用 pyproject.toml 注册

```toml
# pyproject.toml
[tool.pytest.ini_options]
markers = [
    "smoke: 冒烟测试，验证核心功能",
    "regression: 回归测试，全量验证",
    "slow: 耗时较长的测试",
    "security: 安全相关测试",
    "api: API 接口测试",
    "ui: UI 自动化测试",
    "p0: 最高优先级，必须通过",
    "p1: 高优先级",
    "p2: 低优先级",
]
```

### 6.4 使用 setup.cfg 注册

```ini
# setup.cfg
[tool:pytest]
markers =
    smoke: 冒烟测试
    regression: 回归测试
    slow: 耗时较长的测试
```

### 6.5 验证注册结果

```bash
# 查看所有已注册的 mark
pytest --markers | head -20

# 运行时禁止未注册 mark（严格模式）
pytest --strict-markers
```

启用 `--strict-markers` 后，使用未注册的标记会直接报错而不是警告，建议在 CI 中开启。

---

## 7. 按 mark 筛选用例

### 7.1 -m 表达式语法

`-m` 参数接受一个表达式，支持 `and`、`or`、`not` 和括号：

```bash
# 只跑冒烟测试
pytest -m smoke

# 跑冒烟测试和 API 测试
pytest -m "smoke or api"

# 跑回归测试但排除慢速测试
pytest -m "regression and not slow"

# 复杂组合
pytest -m "(smoke or api) and not slow"

# 只跑最高优先级
pytest -m p0
```

### 7.2 排除特定标记的用例

```bash
# 跳过所有慢速测试
pytest -m "not slow"

# 跳过安全测试（比如在开发环境不需要）
pytest -m "not security"
```

### 7.3 列出匹配的用例（不执行）

```bash
# 只看有哪些冒烟用例，不实际运行
pytest -m smoke --collect-only

# 输出格式示例：
# <Module test_smoke.py::test_homepage_loads>
# <Module test_smoke.py::test_login_success>
```

### 7.4 实际 CI/CD 场景

```yaml
# .github/workflows/test.yml 示例
jobs:
  smoke-test:
    steps:
      - run: pytest -m smoke --tb=short

  full-regression:
    steps:
      - run: pytest -m "regression and not slow" --tb=long

  nightly:
    steps:
      - run: pytest -m slow --timeout=300
```

### 7.5 默认标记过滤（addopts）

```ini
# pytest.ini
[pytest]
# 默认跳过慢速测试，需要时用 pytest -m slow 单独跑
addopts = -m "not slow"
```

---

## 8. 用例执行顺序控制

### 8.1 默认顺序

pytest 默认按**文件名和用例名的字母顺序**执行。文件内按用例定义的先后顺序执行。

### 8.2 pytest-ordering 插件

安装：

```bash
pip install pytest-ordering
```

使用：

```python
# test_ordering.py
import pytest

@pytest.mark.run(order=1)
def test_create_user():
    """第一步：创建用户"""
    user = {"id": 1, "name": "testuser"}
    assert user["name"] == "testuser"

@pytest.mark.run(order=3)
def test_delete_user():
    """第三步：删除用户"""
    assert True

@pytest.mark.run(order=2)
def test_update_user():
    """第二步：更新用户"""
    assert True
```

### 8.3 pytest-dependency 插件

安装：

```bash
pip install pytest-dependency
```

用例之间有依赖关系时使用：

```python
# test_dependency.py
import pytest

@pytest.mark.dependency()
def test_connect_database():
    """数据库连接成功后，后续测试才能运行"""
    assert True  # 模拟连接成功

@pytest.mark.dependency(depends=["test_connect_database"])
def test_query_data():
    """依赖数据库连接"""
    assert True

@pytest.mark.dependency(depends=["test_connect_database"])
def test_insert_data():
    """也依赖数据库连接"""
    assert True

@pytest.mark.dependency(depends=["test_query_data", "test_insert_data"])
def test_cleanup():
    """依赖前面所有操作完成"""
    assert True
```

如果 `test_connect_database` 失败，后续依赖它的用例会自动跳过。

### 8.4 按文件名控制顺序

通过文件名前缀数字控制文件执行顺序：

```
tests/
├── test_01_setup.py
├── test_02_core.py
├── test_03_advanced.py
└── test_99_cleanup.py
```

### 8.5 实际场景建议

| 需求 | 推荐方案 |
|------|----------|
| 用例间无依赖 | 不需要排序，pytest 默认即可 |
| 登录 → 操作 → 登出 | `pytest-ordering` |
| 依赖前一步结果 | `pytest-dependency` 或 fixture 依赖 |
| 初始化/清理顺序 | 通过文件名前缀或 conftest.py 管理 |

> **最佳实践**：尽量让用例独立，避免强依赖顺序。如果必须有序，优先使用 fixture 的依赖机制而非运行顺序插件。

---

## 9. conftest.py 的使用

### 9.1 概念

`conftest.py` 是 pytest 的特殊文件，用于存放**共享的 fixture、hook 函数和配置**。它的核心特点：

- **不需要 import**：pytest 自动发现并加载
- **作用域分层**：放在不同目录下影响不同范围的用例
- **可以有多个**：项目中可以有多个 conftest.py

### 9.2 共享 fixture

```python
# tests/conftest.py
import pytest

@pytest.fixture(scope="session")
def db_connection():
    """整个测试会话只创建一次数据库连接"""
    print("\n[SETUP] 建立数据库连接")
    conn = {"host": "localhost", "port": 3306, "connected": True}
    yield conn
    print("\n[TEARDOWN] 关闭数据库连接")
    conn["connected"] = False

@pytest.fixture(scope="function")
def clean_table(db_connection):
    """每个用例执行前清空表（依赖 session 级别的 db_connection）"""
    print("\n[SETUP] 清空测试表")
    # 这里可以执行 TRUNCATE TABLE test_data
    yield
    print("\n[TEARDOWN] 清理测试数据")

@pytest.fixture
def sample_user():
    """提供一个示例用户数据"""
    return {
        "id": 1001,
        "name": "张三",
        "email": "zhangsan@example.com",
        "role": "tester",
    }
```

```python
# tests/test_database.py —— 直接使用 conftest.py 中定义的 fixture
def test_connection_is_active(db_connection):
    assert db_connection["connected"] is True

def test_insert_user(clean_table, sample_user):
    # clean_table 确保测试表是干净的
    assert sample_user["name"] == "张三"
```

### 9.3 共享自定义命令行选项

```python
# conftest.py
import pytest

def pytest_addoption(parser):
    """添加自定义命令行参数"""
    parser.addoption(
        "--env",
        action="store",
        default="dev",
        help="测试环境: dev / staging / prod"
    )
    parser.addoption(
        "--base-url",
        action="store",
        default="http://localhost:8000",
        help="API 基础 URL"
    )

@pytest.fixture(scope="session")
def env(request):
    """获取 --env 参数值"""
    return request.config.getoption("--env")

@pytest.fixture(scope="session")
def base_url(request):
    """获取 --base-url 参数值"""
    return request.config.getoption("--base-url")
```

```python
# tests/test_env.py
def test_current_env(env):
    print(f"\n当前测试环境: {env}")
    assert env in ("dev", "staging", "prod")

def test_api_base_url(base_url):
    print(f"\nAPI 地址: {base_url}")
    assert base_url.startswith("http")
```

运行：

```bash
pytest --env=staging --base-url=https://staging.example.com -v
```

### 9.4 hook 函数

```python
# conftest.py
import pytest

def pytest_configure(config):
    """pytest 启动时的配置钩子"""
    config.addinivalue_line("markers", "smoke: 冒烟测试标记")
    config.addinivalue_line("markers", "regression: 回归测试标记")

def pytest_collection_modifyitems(items):
    """修改收集到的用例列表——例如按文件名排序"""
    # 这里可以做自定义排序、过滤等
    pass

@pytest.hookimpl(tryfirst=True)
def pytest_runtest_makereport(item, call):
    """用例执行后的报告钩子——可以在这里做截图、日志等"""
    if call.when == "call" and call.excinfo is not None:
        print(f"\n[FAIL] 用例失败: {item.nodeid}")
```

### 9.5 conftest.py 的作用域层级

```
project/
├── conftest.py              ← 全局：影响所有用例
├── tests/
│   ├── conftest.py          ← tests/ 目录级：影响 tests/ 下的用例
│   ├── api/
│   │   ├── conftest.py      ← api/ 目录级：只影响 api/ 下的用例
│   │   └── test_users.py
│   └── ui/
│       ├── conftest.py      ← ui/ 目录级：只影响 ui/ 下的用例
│       └── test_login.py
```

下层 conftest.py 可以使用上层定义的 fixture，但不能反过来。

---

## 10. 测试目录结构最佳实践

### 10.1 推荐结构

```
my_project/
├── pyproject.toml                # 项目配置（含 pytest 配置）
├── src/                          # 源代码
│   └── my_app/
│       ├── __init__.py
│       ├── models.py
│       ├── services.py
│       └── api.py
├── tests/                        # 测试根目录
│   ├── conftest.py               # 全局 fixture 和 hook
│   ├── fixtures/                 # 公共 fixture 模块
│   │   ├── __init__.py
│   │   ├── db.py
│   │   └── auth.py
│   ├── data/                     # 测试数据文件
│   │   ├── users.json
│   │   └── products.csv
│   ├── unit/                     # 单元测试
│   │   ├── conftest.py
│   │   ├── test_models.py
│   │   └── test_services.py
│   ├── integration/              # 集成测试
│   │   ├── conftest.py
│   │   └── test_api.py
│   ├── e2e/                      # 端到端测试
│   │   ├── conftest.py
│   │   └── test_workflow.py
│   └── smoke/                    # 冒烟测试
│       ├── conftest.py
│       └── test_critical.py
```

### 10.2 pyproject.toml 完整配置

```toml
[tool.pytest.ini_options]
# 测试文件发现规则
testpaths = ["tests"]
python_files = ["test_*.py", "*_test.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]

# 默认参数
addopts = [
    "-v",                          # 详细输出
    "--strict-markers",            # 禁止未注册标记
    "--tb=short",                  # 简洁的错误回溯
    "-rx",                         # 显示 xfail 原因
]

# 标记注册
markers = [
    "smoke: 冒烟测试",
    "regression: 回归测试",
    "slow: 耗时较长的测试",
    "security: 安全测试",
    "api: API 接口测试",
    "ui: UI 自动化测试",
    "p0: 最高优先级",
    "p1: 高优先级",
    "p2: 低优先级",
]

# 日志配置
log_cli = true
log_cli_level = "INFO"
log_cli_format = "%(asctime)s [%(levelname)s] %(message)s"

# 最小覆盖率要求（需安装 pytest-cov）
# addopts 中追加: "--cov=my_app --cov-fail-under=80"
```

### 10.3 分层 conftest.py 示例

**全局 conftest.py**：

```python
# tests/conftest.py
import pytest
import json
from pathlib import Path

DATA_DIR = Path(__file__).parent / "data"

@pytest.fixture(scope="session")
def test_data():
    """加载全局测试数据"""
    with open(DATA_DIR / "users.json", encoding="utf-8") as f:
        return json.load(f)

@pytest.fixture(scope="session")
def app_config():
    """应用配置"""
    return {
        "base_url": "http://localhost:8000",
        "timeout": 30,
        "retry": 3,
    }
```

**单元测试 conftest.py**：

```python
# tests/unit/conftest.py
import pytest

@pytest.fixture(autouse=True)
def reset_singletons():
    """每个单元测试前重置单例状态"""
    # 例如：清除缓存、重置配置等
    yield
    # 清理
```

**集成测试 conftest.py**：

```python
# tests/integration/conftest.py
import pytest

@pytest.fixture(scope="module")
def api_client(app_config):
    """创建 API 客户端（复用全局 app_config）"""
    import requests
    session = requests.Session()
    session.base_url = app_config["base_url"]
    yield session
    session.close()
```

### 10.4 与 src 同级 vs tests 两种布局

**布局 A：tests 在项目根目录（推荐）**

```
project/
├── src/my_app/     ← 源码
├── tests/          ← 测试
└── pyproject.toml
```

**布局 B：tests 在 src 内部**

```
project/
└── src/
    ├── my_app/
    └── tests/
```

推荐布局 A，因为：
- 测试代码不会被打包发布
- 结构更清晰
- CI 配置更简单

---

## 11. 综合实战：完整项目示例

下面是一个综合运用所有知识点的完整示例。

### 11.1 项目结构

```
demo_project/
├── pyproject.toml
├── src/
│   └── calculator/
│       ├── __init__.py
│       └── core.py
└── tests/
    ├── conftest.py
    ├── unit/
    │   ├── conftest.py
    │   └── test_core.py
    └── regression/
        └── test_calculator.py
```

### 11.2 被测代码

```python
# src/calculator/core.py
class Calculator:
    def add(self, a, b):
        return a + b

    def subtract(self, a, b):
        return a - b

    def multiply(self, a, b):
        return a * b

    def divide(self, a, b):
        if b == 0:
            raise ValueError("除数不能为零")
        return a / b
```

### 11.3 全局 conftest.py

```python
# tests/conftest.py
import pytest

def pytest_addoption(parser):
    parser.addoption("--env", default="dev", help="测试环境")

def pytest_configure(config):
    config.addinivalue_line("markers", "smoke: 冒烟测试")
    config.addinivalue_line("markers", "regression: 回归测试")
    config.addinivalue_line("markers", "slow: 耗时测试")
    config.addinivalue_line("markers", "math: 数学运算测试")

@pytest.fixture(scope="session")
def env(request):
    return request.config.getoption("--env")

@pytest.fixture(scope="session")
def calculator():
    """全局共享的 Calculator 实例"""
    from calculator.core import Calculator
    return Calculator()
```

### 11.4 单元测试

```python
# tests/unit/conftest.py
import pytest

@pytest.fixture
def calc():
    """每个用例独立的 Calculator 实例"""
    from calculator.core import Calculator
    return Calculator()
```

```python
# tests/unit/test_core.py
import pytest

class TestAdd:
    @pytest.mark.smoke
    @pytest.mark.math
    @pytest.mark.parametrize("a, b, expected", [
        (1, 2, 3),
        (0, 0, 0),
        (-1, 1, 0),
        (100, 200, 300),
        (0.1, 0.2, pytest.approx(0.3)),  # 浮点数用 approx
    ], ids=["正数", "零值", "负数", "大数", "浮点数"])
    def test_add(self, calc, a, b, expected):
        assert calc.add(a, b) == expected


class TestDivide:
    @pytest.mark.smoke
    @pytest.mark.math
    def test_divide_normal(self, calc):
        assert calc.divide(10, 2) == 5.0

    @pytest.mark.regression
    @pytest.mark.math
    def test_divide_negative(self, calc):
        assert calc.divide(-10, 2) == -5.0

    @pytest.mark.regression
    @pytest.mark.math
    def test_divide_by_zero(self, calc):
        with pytest.raises(ValueError, match="除数不能为零"):
            calc.divide(10, 0)

    @pytest.mark.xfail(reason="浮点精度问题待处理", strict=False)
    def test_divide_precision(self, calc):
        result = calc.divide(1, 3)
        assert result == 0.3333333333333333  # 可能因精度失败


class TestMultiply:
    @pytest.mark.parametrize("a, b, expected", [
        (2, 3, 6),
        (0, 100, 0),
        (-2, -3, 6),
        (-2, 3, -6),
    ])
    def test_multiply(self, calc, a, b, expected):
        assert calc.multiply(a, b) == expected

    @pytest.mark.slow
    def test_multiply_large_numbers(self, calc):
        """大数据量乘法（标记为慢速测试）"""
        result = calc.multiply(10**100, 10**100)
        assert result == 10**200
```

### 11.5 回归测试

```python
# tests/regression/test_calculator.py
import pytest

@pytest.mark.regression
class TestCalculatorRegression:
    """回归测试套件：验证所有基本运算的组合"""

    @pytest.mark.parametrize("op", ["add", "subtract", "multiply"])
    def test_commutative_or_basic(self, calculator, op):
        """验证基本运算不抛异常"""
        method = getattr(calculator, op)
        result = method(10, 5)
        assert isinstance(result, (int, float))

    def test_add_then_subtract(self, calculator):
        """加法和减法互逆"""
        original = 42
        result = calculator.subtract(calculator.add(original, 10), 10)
        assert result == original

    def test_multiply_then_divide(self, calculator):
        """乘法和除法互逆"""
        original = 7.0
        result = calculator.divide(calculator.multiply(original, 3), 3)
        assert result == pytest.approx(original)
```

### 11.6 运行方式汇总

```bash
# 运行全部测试
pytest

# 只跑冒烟测试
pytest -m smoke

# 只跑回归测试
pytest -m regression

# 只跑单元测试目录
pytest tests/unit/

# 排除慢速测试
pytest -m "not slow"

# 只跑数学运算相关测试
pytest -m math

# 组合：冒烟测试 + 数学运算，但排除慢速
pytest -m "smoke and math and not slow"

# 查看有哪些用例匹配（不执行）
pytest -m regression --collect-only

# 指定环境运行
pytest --env=staging

# 详细输出 + 简洁回溯
pytest -v --tb=short

# 失败后立即停止
pytest -x

# 只重跑上次失败的用例
pytest --lf

# 最多失败 3 个就停止
pytest --maxfail=3
```

---

## 速查表

| 功能 | 写法 |
|------|------|
| 无条件跳过 | `@pytest.mark.skip(reason="...")` |
| 条件跳过 | `@pytest.mark.skipif(condition, reason="...")` |
| 动态跳过 | `pytest.skip("...")` |
| 预期失败 | `@pytest.mark.xfail(reason="...")` |
| 严格 xfail | `@pytest.mark.xfail(strict=True)` |
| 参数化 | `@pytest.mark.parametrize("a,b", [(1,2), (3,4)])` |
| 自定义标记 | `@pytest.mark.smoke` |
| 注册标记 | `pytest.ini` 中 `markers = smoke: ...` |
| 按标记运行 | `pytest -m smoke` |
| 组合筛选 | `pytest -m "smoke and not slow"` |
| 按目录运行 | `pytest tests/unit/` |
| 按文件运行 | `pytest tests/unit/test_core.py` |
| 按用例运行 | `pytest tests/unit/test_core.py::TestAdd::test_add` |
| 共享 fixture | 放在 `conftest.py` 中 |
| 自定义参数 | `conftest.py` 中 `pytest_addoption` |

---

## 小结

1. **内置 mark** 解决"跳过"、"预期失败"、"参数化"三大常见需求。
2. **自定义 mark** 让你按业务维度（冒烟/回归/优先级）灵活分类用例。
3. **mark 注册** 消除警告并让 `--strict-markers` 生效，推荐在 CI 中强制开启。
4. **-m 筛选** 是日常最常用的操作，支持 `and`/`or`/`not` 表达式。
5. **执行顺序** 尽量通过 fixture 依赖解决，避免用例间强耦合。
6. **conftest.py** 是 pytest 的共享基础设施，分层放置可实现不同粒度的复用。
7. **目录结构** 推荐 `tests/` 与 `src/` 并列，按 unit/integration/e2e 分层组织。

掌握以上内容，你就能高效地组织和管理中大型项目的 pytest 测试套件了。
