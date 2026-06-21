# pytest 核心概念与 Fixture 详解

> 面向已有最基础 pytest 知识的测试工程师，从基础到进阶，循序渐进掌握 pytest 的核心能力。

---

## 一、pytest 基础回顾

### 1.1 什么是 pytest

pytest 是 Python 生态中最流行的测试框架。相比 unittest，它的优势在于：

- 用普通 `assert` 语句替代 `self.assertEqual()` 等方法，写法更简洁
- fixture 机制提供了强大的测试准备与清理能力
- 丰富的插件生态（pytest-html、pytest-xdist、pytest-mock 等）
- 自动发现测试，无需手动注册

### 1.2 最小可运行示例

```python
# test_demo.py
def add(a, b):
    return a + b

def test_add_basic():
    assert add(1, 2) == 3

def test_add_negative():
    assert add(-1, 1) == 0
```

运行：

```bash
pytest test_demo.py -v
```

输出中 `PASSED` / `FAILED` 一目了然。

---

## 二、测试发现规则（Test Discovery）

pytest 按照一套约定自动发现测试文件和测试函数。理解这些规则，才能准确控制"跑哪些测试"。

### 2.1 默认发现规则

| 维度 | 规则 |
|------|------|
| 文件名 | `test_*.py` 或 `*_test.py` |
| 类名 | 以 `Test` 开头（且类中不能有 `__init__` 方法） |
| 函数/方法名 | 以 `test_` 开头 |
| 路径 | 默认从当前目录递归查找 |

### 2.2 自定义发现规则

在 `pyproject.toml` 或 `pytest.ini` 中可修改：

```ini
# pytest.ini
[pytest]
python_files = test_*.py check_*.py
python_classes = Test* Check*
python_functions = test_* check_*
testpaths = tests
```

这样 `check_login.py` 中的 `check_user_role()` 也会被识别为测试。

### 2.3 实际场景：按目录组织测试

```
project/
├── tests/
│   ├── unit/
│   │   ├── test_user_model.py
│   │   └── test_order_logic.py
│   ├── integration/
│   │   ├── test_api_user.py
│   │   └── test_db_connection.py
│   └── e2e/
│       └── test_checkout_flow.py
├── src/
└── pytest.ini
```

运行指定目录：

```bash
pytest tests/unit/ -v          # 只跑单元测试
pytest tests/integration/ -v   # 只跑集成测试
pytest -m "slow" -v            # 跑带 slow 标记的测试
```

---

## 三、断言方式

### 3.1 原生 assert（推荐）

pytest 对原生 `assert` 做了重写（assertion rewriting），失败时能展示详细的中间值。

```python
def test_string_assert():
    expected = "hello world"
    actual = get_greeting()
    assert actual == expected

def test_list_assert():
    result = get_users()
    assert len(result) == 3
    assert result[0]["name"] == "Alice"
    assert "admin" in [u["role"] for u in result]

def test_dict_assert():
    config = load_config()
    assert config["timeout"] > 0
    assert config["retries"] <= 5
```

失败时 pytest 会精确告诉你哪一行断言失败、左右两边的值分别是什么：

```
>       assert actual == "hello world"
E       AssertionError: assert "hi" == "hello world"
```

### 3.2 pytest.raises —— 断言异常

```python
import pytest

def divide(a, b):
    if b == 0:
        raise ValueError("除数不能为零")
    return a / b

def test_divide_by_zero():
    with pytest.raises(ValueError, match="除数不能为零"):
        divide(10, 0)

def test_divide_by_zero_exact():
    """还可以进一步检查异常属性"""
    with pytest.raises(ValueError) as exc_info:
        divide(10, 0
    assert "除数" in str(exc_info.value)
```

**实际场景**：测试 API 参数校验时，确认非法输入抛出正确的异常。

```python
def test_create_user_empty_name():
    with pytest.raises(ValueError, match="用户名不能为空"):
        create_user(name="", email="a@b.com")
```

### 3.3 pytest.warns —— 断言警告

```python
import pytest
import warnings

def deprecated_function():
    warnings.warn("此函数已废弃，请使用 new_function", DeprecationWarning)
    return 42

def test_deprecated_warning():
    with pytest.warns(DeprecationWarning, match="已废弃"):
        deprecated_function()
```

### 3.4 pytest.approx —— 浮点数近似比较

```python
import pytest

def test_float_compare():
    result = 0.1 + 0.2
    # 直接 == 会失败
    # assert result == 0.3  # False!
    assert result == pytest.approx(0.3)

def test_percentage():
    score = calculate_score(correct=9, total=10)
    assert score == pytest.approx(90.0, abs=0.5)  # 允许 ±0.5 的误差
```

---

## 四、Fixture 详解

Fixture 是 pytest 最核心的概念。它解决了测试中"准备前置条件"和"清理后置资源"的问题。

### 4.1 Fixture 基本定义与使用

#### 概念

Fixture 就是一个用 `@pytest.fixture` 装饰的函数，它可以为测试提供数据、对象、连接等资源。

#### 最简单的 fixture

```python
import pytest

@pytest.fixture
def sample_user():
    """提供一个测试用户字典"""
    return {
        "id": 1,
        "name": "Alice",
        "email": "alice@example.com",
        "role": "admin"
    }

def test_user_name(sample_user):
    # 参数名与 fixture 名一致，pytest 自动注入
    assert sample_user["name"] == "Alice"

def test_user_is_admin(sample_user):
    assert sample_user["role"] == "admin"
```

#### 实际场景：数据库测试数据

```python
import pytest
from myapp.models import User, Order

@pytest.fixture
def db_user():
    """在数据库中创建一个测试用户，测试结束后删除"""
    user = User.create(name="testuser", email="test@example.com")
    yield user
    user.delete()

@pytest.fixture
def db_order(db_user):
    """依赖 db_user，创建一笔订单"""
    order = Order.create(user_id=db_user.id, amount=99.9)
    yield order
    order.delete()

def test_order_belongs_to_user(db_order, db_user):
    assert db_order.user_id == db_user.id
```

### 4.2 Fixture 的 scope（作用域）

scope 决定了 fixture 实例的生命周期——即"创建一次还是每个测试都创建"。

| scope | 生命周期 | 典型用途 |
|-------|----------|----------|
| `function`（默认） | 每个测试函数执行一次 | 普通测试数据 |
| `class` | 每个测试类执行一次 | 类级别共享资源 |
| `module` | 每个模块（.py文件）执行一次 | 模块级数据库连接 |
| `session` | 整个测试会话执行一次 | 全局配置、数据库连接池 |

#### function scope（默认）

```python
@pytest.fixture  # 等价于 @pytest.fixture(scope="function")
def counter():
    """每次调用都是全新实例"""
    return {"count": 0}

def test_increment(counter):
    counter["count"] += 1
    assert counter["count"] == 1

def test_is_independent(counter):
    # 不受 test_increment 影响，因为是独立的 fixture 实例
    assert counter["count"] == 0
```

#### class scope

```python
@pytest.fixture(scope="class")
def db_connection():
    """整个测试类共享同一个连接"""
    conn = create_db_connection()
    yield conn
    conn.close()

class TestUserQuery:
    def test_query_all(self, db_connection):
        users = db_connection.execute("SELECT * FROM users")
        assert len(users) >= 0

    def test_query_by_id(self, db_connection):
        user = db_connection.execute("SELECT * FROM users WHERE id=1")
        # 同一个 db_connection 实例
```

#### module scope

```python
@pytest.fixture(scope="module")
def api_client():
    """整个模块共享同一个 API 客户端"""
    client = APIClient(base_url="http://localhost:8000")
    client.login("admin", "password123")
    yield client
    client.logout()

def test_get_users(api_client):
    resp = api_client.get("/users")
    assert resp.status_code == 200

def test_create_user(api_client):
    resp = api_client.post("/users", json={"name": "Bob"})
    assert resp.status_code == 201
```

#### session scope

```python
# conftest.py
import pytest

@pytest.fixture(scope="session")
def app_config():
    """整个测试会话只加载一次配置"""
    config = load_config("test_config.yaml")
    yield config

@pytest.fixture(scope="session")
def db_engine(app_config):
    """整个会话共享数据库引擎"""
    engine = create_engine(app_config["database_url"])
    yield engine
    engine.dispose()
```

### 4.3 yield fixture —— 带清理的 Fixture

普通 fixture 通过 `return` 提供资源，但无法执行清理。`yield fixture` 在 `yield` 之前的代码做准备，`yield` 之后的代码做清理。

#### 概念对比

```python
# return fixture：只能准备，无法清理
@pytest.fixture
def simple_resource():
    resource = create_resource()
    return resource  # 资源创建后，没有清理逻辑

# yield fixture：准备 + 清理
@pytest.fixture
def managed_resource():
    resource = create_resource()
    yield resource        # 测试使用资源
    resource.cleanup()    # 测试结束后自动执行
```

#### 实际场景：临时目录与文件

```python
import pytest
import os
import tempfile

@pytest.fixture
def temp_csv_file():
    """创建临时 CSV 文件，测试后自动删除"""
    dir_path = tempfile.mkdtemp()
    file_path = os.path.join(dir_path, "test_data.csv")

    # 准备阶段：写入测试数据
    with open(file_path, "w") as f:
        f.write("id,name,score\n")
        f.write("1,Alice,95\n")
        f.write("2,Bob,87\n")

    yield file_path

    # 清理阶段
    os.remove(file_path)
    os.rmdir(dir_path)

def test_read_csv(temp_csv_file):
    records = read_csv(temp_csv_file)
    assert len(records) == 2
    assert records[0]["name"] == "Alice"
```

#### 实际场景：浏览器自动化

```python
@pytest.fixture
def browser():
    """Selenium 浏览器 fixture"""
    from selenium import webdriver
    options = webdriver.ChromeOptions()
    options.add_argument("--headless")
    driver = webdriver.Chrome(options=options)
    driver.implicitly_wait(10)

    yield driver

    driver.quit()  # 确保浏览器被关闭，即使测试失败

def test_homepage_title(browser):
    browser.get("http://localhost:3000")
    assert browser.title == "My Application"

def test_login_page(browser):
    browser.get("http://localhost:3000/login")
    assert "登录" in browser.page_source
```

### 4.4 autouse —— 自动使用的 Fixture

`autouse=True` 让 fixture 对同作用域内的所有测试自动生效，无需显式声明参数。

#### 概念

```python
@pytest.fixture(autouse=True)
def setup_logging():
    """每个测试函数自动执行，无需在参数中引用"""
    logging.basicConfig(level=logging.DEBUG)
    yield
    logging.basicConfig(level=logging.WARNING)
```

#### 实际场景：性能计时

```python
import pytest
import time

@pytest.fixture(autouse=True)
def timer(request):
    """自动记录每个测试的执行时间"""
    start = time.time()
    yield
    duration = time.time() - start
    print(f"\n  {request.node.name} 耗时: {duration:.3f}s")

def test_slow_operation():
    time.sleep(0.5)
    assert True

def test_fast_operation():
    assert 1 + 1 == 2
```

#### 实际场景：数据库事务回滚

```python
@pytest.fixture(autouse=True)
def db_transaction():
    """每个测试自动开启事务，结束后回滚——保证测试间互不影响"""
    connection = get_db_connection()
    transaction = connection.begin()
    yield connection
    transaction.rollback()  # 回滚，不真正写入数据库

def test_insert_user():
    conn = get_db_connection()
    conn.execute("INSERT INTO users (name) VALUES ('test')")
    result = conn.execute("SELECT * FROM users WHERE name='test'")
    assert result.fetchone() is not None
    # 测试结束后事务回滚，数据库保持干净

def test_user_table_empty():
    conn = get_db_connection()
    result = conn.execute("SELECT COUNT(*) FROM users")
    assert result.fetchone()[0] == 0  # 不受上一个测试影响
```

### 4.5 Fixture 的依赖链（Fixture Composition）

fixture 可以引用其他 fixture，形成依赖链。pytest 会自动按拓扑顺序创建。

```python
import pytest

@pytest.fixture
def db_engine():
    engine = create_engine("sqlite:///:memory:")
    yield engine
    engine.dispose()

@pytest.fixture
def db_session(db_engine):
    """依赖 db_engine"""
    Session = sessionmaker(bind=db_engine)
    session = Session()
    yield session
    session.close()

@pytest.fixture
def sample_data(db_session):
    """依赖 db_session，进一步准备测试数据"""
    user = User(name="Alice", email="alice@test.com")
    db_session.add(user)
    db_session.commit()
    yield user

def test_user_exists(sample_data, db_session):
    """同时使用 sample_data 和 db_session"""
    found = db_session.query(User).filter_by(name="Alice").first()
    assert found is not None
    assert found.id == sample_data.id
```

依赖链：`test_user_exists` -> `sample_data` -> `db_session` -> `db_engine`

pytest 自动按 `db_engine` -> `db_session` -> `sample_data` -> 测试函数 的顺序执行。

### 4.6 params —— 参数化 Fixture

fixture 支持参数化，一个 fixture 可以产生多组数据，每组数据都会让引用它的测试运行一次。

```python
import pytest

@pytest.fixture(params=[
    {"browser": "chrome", "headless": True},
    {"browser": "firefox", "headless": True},
])
def driver(request):
    """参数化浏览器 fixture"""
    config = request.param
    if config["browser"] == "chrome":
        options = webdriver.ChromeOptions()
        if config["headless"]:
            options.add_argument("--headless")
        d = webdriver.Chrome(options=options)
    else:
        options = webdriver.FirefoxOptions()
        if config["headless"]:
            options.add_argument("--headless")
        d = webdriver.Firefox(options=options)

    yield d
    d.quit()

def test_homepage(driver):
    """这个测试会在 chrome 和 firefox 上各运行一次"""
    driver.get("http://localhost:3000")
    assert driver.title == "My Application"
```

#### 实际场景：多环境配置测试

```python
@pytest.fixture(params=["sqlite", "postgresql"], ids=["sqlite-db", "pg-db"])
def db_url(request):
    if request.param == "sqlite":
        return "sqlite:///:memory:"
    else:
        return "postgresql://test:test@localhost:5432/testdb"

def test_query_works(db_url):
    """每个数据库后端都会运行一次"""
    engine = create_engine(db_url)
    result = engine.execute("SELECT 1")
    assert result.fetchone()[0] == 1
```

---

## 五、内置 Fixture 详解

pytest 内置了一批常用 fixture，无需 import 即可直接使用。

### 5.1 tmp_path —— 临时目录

提供一个唯一的 `pathlib.Path` 临时目录，测试结束后自动清理。

```python
def test_write_config_file(tmp_path):
    """测试配置文件写入功能"""
    config_file = tmp_path / "config.json"

    write_config(config_file, {"debug": True, "port": 8080})

    assert config_file.exists()
    content = config_file.read_text()
    assert '"debug": true' in content

def test_export_csv(tmp_path):
    """测试 CSV 导出"""
    output = tmp_path / "export.csv"
    export_users_to_csv(output, users=[
        {"name": "Alice", "age": 30},
        {"name": "Bob", "age": 25},
    ])
    lines = output.read_text().strip().split("\n")
    assert len(lines) == 3  # header + 2 rows
```

**tmp_path 的优势**：每个测试获得独立的临时目录，互不干扰，自动清理。

### 5.2 capsys / capfd —— 捕获输出

- `capsys`：捕获 Python 层面的 `sys.stdout` 和 `sys.stderr`
- `capfd`：捕获文件描述符层面的输出（包括 C 扩展的输出）

```python
def test_print_output(capsys):
    """测试 print 输出"""
    print("Hello, pytest!")
    print("Error message", file=sys.stderr)

    captured = capsys.readouterr()
    assert "Hello, pytest!" in captured.out
    assert "Error message" in captured.err

def test_logging_output(capsys):
    """测试日志输出"""
    logger.info("User login: alice")
    captured = capsys.readouterr()
    assert "alice" in captured.out
```

#### 实际场景：CLI 工具测试

```python
def test_cli_version(capsys):
    """测试命令行 --version 输出"""
    main(["--version"])
    captured = capsys.readouterr()
    assert "1.0.0" in captured.out

def test_cli_help(capsys):
    """测试命令行 --help 输出"""
    with pytest.raises(SystemExit):
        main(["--help"])
    captured = capsys.readouterr()
    assert "usage:" in captured.out.lower()
```

### 5.3 monkeypatch —— 猴子补丁

`monkeypatch` 可以临时修改环境变量、对象属性、字典值等，测试结束后自动恢复。

#### 修改环境变量

```python
def test_read_api_key_from_env(monkeypatch):
    """测试从环境变量读取 API key"""
    monkeypatch.setenv("API_KEY", "test-key-12345")
    config = load_config()
    assert config["api_key"] == "test-key-12345"

def test_missing_api_key(monkeypatch):
    """测试缺少 API key 时的处理"""
    monkeypatch.delenv("API_KEY", raising=False)
    with pytest.raises(RuntimeError, match="API_KEY.*未设置"):
        load_config()
```

#### 替换函数/方法

```python
def test_send_email(monkeypatch):
    """替换邮件发送函数，避免真正发送邮件"""
    sent_emails = []

    def mock_send(to, subject, body):
        sent_emails.append({"to": to, "subject": subject, "body": body})
        return True

    monkeypatch.setattr("myapp.email.send_email", mock_send)

    notify_user(user_id=1, message="Your order is ready!")

    assert len(sent_emails) == 1
    assert sent_emails[0]["to"] == "alice@example.com"
    assert "order" in sent_emails[0]["subject"].lower()
```

#### 替换类的方法

```python
def test_payment_gateway(monkeypatch):
    """替换支付网关，避免真实扣款"""
    calls = []

    def mock_charge(self, amount, card_token):
        calls.append({"amount": amount, "card_token": card_token})
        return {"status": "success", "transaction_id": "mock-txn-001"}

    monkeypatch.setattr(PaymentGateway, "charge", mock_charge)

    result = process_payment(user_id=1, amount=99.9, card_token="tok_test")
    assert result["status"] == "success"
    assert calls[0]["amount"] == 99.9
```

### 5.4 tmp_path_factory —— 跨 session 的临时目录

当 `tmp_path` 的 `function` scope 不够用时（比如 session scope fixture 需要临时目录），使用 `tmp_path_factory`。

```python
@pytest.fixture(scope="session")
def shared_test_data(tmp_path_factory):
    """session 级别的临时目录"""
    data_dir = tmp_path_factory.mktemp("shared_data")

    # 创建多个测试共享的文件
    (data_dir / "users.json").write_text('[{"id":1,"name":"Alice"}]')
    (data_dir / "products.json").write_text('[{"id":1,"title":"Widget"}]')

    return data_dir

def test_read_users(shared_test_data):
    users = json.loads((shared_test_data / "users.json").read_text())
    assert len(users) == 1

def test_read_products(shared_test_data):
    products = json.loads((shared_test_data / "products.json").read_text())
    assert products[0]["title"] == "Widget"
```

### 5.5 request —— 测试上下文信息

`request` fixture 提供当前测试的元信息。

```python
@pytest.fixture
def debug_info(request):
    """根据测试信息动态生成资源"""
    test_name = request.node.name
    test_module = request.module.__name__
    print(f"正在运行: {test_module}::{test_name}")

    return {
        "test_name": test_name,
        "test_module": test_module,
        "fixture_scope": request.scope,
    }

def test_with_debug(debug_info):
    assert "test_with_debug" in debug_info["test_name"]
```

#### 结合 params 使用

```python
@pytest.fixture(params=["local", "s3"])
def storage_backend(request):
    """根据参数返回不同的存储后端"""
    if request.param == "local":
        return LocalStorage(base_path="/tmp/test_storage")
    else:
        return S3Storage(bucket="test-bucket")

def test_file_upload(storage_backend):
    """在 local 和 s3 两种后端上各运行一次"""
    storage_backend.upload("test.txt", b"hello")
    assert storage_backend.exists("test.txt")
```

---

## 六、conftest.py —— 共享 Fixture 的最佳实践

### 6.1 概念

`conftest.py` 是 pytest 的特殊文件，其中定义的 fixture 会自动被同级及子目录中的测试使用，无需 import。

### 6.2 项目结构示例

```
tests/
├── conftest.py           # 全局共享 fixture
├── unit/
│   ├── conftest.py       # 单元测试专用 fixture
│   ├── test_user.py
│   └── test_order.py
└── integration/
    ├── conftest.py       # 集成测试专用 fixture
    └── test_api.py
```

```python
# tests/conftest.py —— 全局
import pytest

@pytest.fixture(scope="session")
def app_config():
    return load_config("test.yaml")

@pytest.fixture
def random_suffix():
    import uuid
    return uuid.uuid4().hex[:8]

# tests/integration/conftest.py —— 集成测试专用
import pytest

@pytest.fixture(scope="module")
def api_client(app_config):
    client = APIClient(app_config["api_base_url"])
    yield client
    client.close()
```

---

## 七、综合实战：一个完整的测试套件

以下是一个模拟"用户管理模块"的完整测试套件，综合运用了上面所有知识点。

```python
# conftest.py
import pytest

# ---- 全局 session fixture ----
@pytest.fixture(scope="session")
def config():
    return {
        "db_url": "sqlite:///:memory:",
        "admin_email": "admin@test.com",
    }

# ---- 数据库 fixture 链 ----
@pytest.fixture(scope="session")
def db_engine(config):
    from sqlalchemy import create_engine
    engine = create_engine(config["db_url"])
    # 建表
    Base.metadata.create_all(engine)
    yield engine
    engine.dispose()

@pytest.fixture
def db(db_engine):
    from sqlalchemy.orm import sessionmaker
    Session = sessionmaker(bind=db_engine)
    session = Session()
    yield session
    session.rollback()
    session.close()

# ---- 自动计时 ----
@pytest.fixture(autouse=True)
def _timer(request):
    import time
    start = time.time()
    yield
    print(f"\n  [{request.node.name}] {time.time()-start:.3f}s")

# ---- 参数化存储后端 ----
@pytest.fixture(params=["memory", "file"], ids=["mem-store", "file-store"])
def user_repo(request, tmp_path):
    if request.param == "memory":
        return InMemoryUserRepository()
    else:
        return FileUserRepository(base_dir=tmp_path)
```

```python
# test_user_service.py
import pytest

class TestUserCreation:
    """用户创建相关测试"""

    def test_create_user_success(self, user_repo):
        user = user_repo.create(name="Alice", email="alice@test.com")
        assert user.id is not None
        assert user.name == "Alice"

    def test_create_duplicate_email_raises(self, user_repo):
        user_repo.create(name="Alice", email="dup@test.com")
        with pytest.raises(ValueError, match="邮箱已存在"):
            user_repo.create(name="Bob", email="dup@test.com")

    def test_create_with_empty_name(self, user_repo):
        with pytest.raises(ValueError, match="用户名不能为空"):
            user_repo.create(name="", email="a@b.com")

class TestUserQuery:
    """用户查询相关测试"""

    def test_find_by_id(self, user_repo):
        created = user_repo.create(name="Charlie", email="c@test.com")
        found = user_repo.find_by_id(created.id)
        assert found.name == "Charlie"

    def test_find_nonexistent_returns_none(self, user_repo):
        result = user_repo.find_by_id(99999)
        assert result is None

    def test_list_all(self, user_repo):
        user_repo.create(name="A", email="a@test.com")
        user_repo.create(name="B", email="b@test.com")
        users = user_repo.list_all()
        assert len(users) >= 2
```

运行结果中，每个测试用例在 `memory` 和 `file` 两种存储后端上各执行一次，共 12 个用例。

---

## 八、总结

| 主题 | 核心要点 |
|------|----------|
| 测试发现 | `test_*.py` + `test_` 前缀，可在 pytest.ini 中自定义 |
| 断言 | 原生 `assert` + `pytest.raises` + `pytest.warns` + `pytest.approx` |
| Fixture 基础 | `@pytest.fixture` + 参数注入，名称匹配 |
| scope | function / class / module / session，控制创建频率 |
| yield fixture | yield 前准备，yield 后清理 |
| autouse | 自动应用，无需声明参数 |
| 依赖链 | fixture 引用 fixture，pytest 自动解析拓扑顺序 |
| params | 一个 fixture 多组数据，测试自动展开 |
| 内置 fixture | `tmp_path`、`capsys`、`monkeypatch`、`request` 等开箱即用 |
| conftest.py | 分层共享 fixture，无需 import |

掌握 fixture 机制，就掌握了 pytest 的精髓。接下来可以进一步学习 marker、参数化（`@pytest.mark.parametrize`）、插件开发等进阶主题。
