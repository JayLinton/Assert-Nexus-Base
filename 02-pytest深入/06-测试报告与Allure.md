# 测试报告与 Allure

测试报告是测试执行结果的可视化呈现，一份好的测试报告能帮助团队快速了解测试覆盖情况、定位失败原因。pytest 生态中有两大主流报告方案：**pytest-html**（轻量内置）和 **Allure**（功能强大的专业级报告框架）。本文将从基础配置到高级定制，全面讲解这两种方案的使用。

---

## 一、pytest-html 基础配置与定制

### 1.1 安装与基本使用

`pytest-html` 是 pytest 官方推荐的 HTML 报告插件，安装简单、开箱即用。

```bash
pip install pytest-html
```

生成报告只需在运行 pytest 时加 `--html` 参数：

```bash
pytest --html=report.html
```

### 1.2 基础示例

创建文件 `test_basic_html.py`：

```python
# test_basic_html.py
import pytest

def test_login_success():
    """登录成功场景"""
    username = "admin"
    password = "123456"
    assert username == "admin"
    assert len(password) >= 6

def test_login_empty_password():
    """空密码场景"""
    password = ""
    assert len(password) == 0  # 故意失败的用例

def test_login_special_chars():
    """特殊字符用户名"""
    username = "admin@#$"
    assert "@" in username

@pytest.mark.parametrize("input_val,expected", [
    (1, 2),
    (2, 4),
    (3, 6),
    (4, 8),
])
def test_multiply_by_two(input_val, expected):
    """参数化测试"""
    assert input_val * 2 == expected
```

运行并生成报告：

```bash
pytest test_basic_html.py --html=report.html --self-contained-html
```

- `--self-contained-html`：将 CSS 样式内嵌到 HTML 文件中，方便单独分享报告文件。

### 1.3 报告定制：添加环境信息

在项目根目录创建 `conftest.py`，通过钩子函数注入环境信息：

```python
# conftest.py
def pytest_configure(config):
    """注入环境信息到报告中"""
    config._metadata["项目名称"] = "电商平台-用户模块"
    config._metadata["测试环境"] = "https://test.example.com"
    config._metadata["Python版本"] = "3.10.0"
    config._metadata["测试人员"] = "张三"
```

### 1.4 报告定制：添加额外信息到用例行

通过 `extras` 模块为每条用例附加截图、日志、链接等信息：

```python
# conftest.py
import pytest
import allure

@pytest.hookimpl(hookwrapper=True)
def pytest_runtest_makereport(item, call):
    outcome = yield
    report = outcome.get_result()
    extra = getattr(report, "extra", [])

    if report.when == "call":
        # 添加测试用例的描述
        extra.append(pytest_html.extras.text(
            item.function.__doc__,
            name="用例描述"
        ))
        # 添加日志信息
        extra.append(pytest_html.extras.text(
            f"执行耗时: {call.duration:.2f}秒",
            name="执行信息"
        ))
        report.extras = extra
```

### 1.5 报告定制：按用例名分组

```python
# conftest.py
def pytest_html_results_table_header(cells):
    """自定义表头"""
    cells.insert(2, "<th>模块</th>")
    cells.insert(3, "<th>优先级</th>")

def pytest_html_results_table_row(report, cells):
    """自定义每行数据"""
    cells.insert(2, f"<td>{getattr(report, 'module', '未分类')}</td>")
    cells.insert(3, f"<td>{getattr(report, 'priority', 'P1')}</td>")
```

### 1.6 pytest-html 的局限性

| 特性 | pytest-html | Allure |
|------|-------------|--------|
| 安装难度 | 简单 | 中等 |
| 报告美观度 | 一般 | 优秀 |
| 趋势分析 | 不支持 | 支持 |
| 分类管理 | 有限 | 强大 |
| CI 集成 | 简单 | 完善 |
| 截图/附件 | 手动处理 | 原生支持 |

当项目规模增大、需要更专业的报告时，就需要引入 Allure。

---

## 二、Allure 安装与配置

### 2.1 Allure 简介

Allure 是一个灵活的、轻量级的多语言测试报告工具，由 Yandex 团队开发。它能够生成美观、信息丰富的测试报告，支持：

- 测试用例分类（Epic / Feature / Story）
- 严重级别标记
- 步骤记录
- 附件（截图、日志、视频）
- 历史趋势分析
- 环境信息展示

### 2.2 安装 Allure

Allure 由两部分组成：

**1) pytest 插件（Python 端）：**

```bash
pip install allure-pytest
```

**2) Allure 命令行工具（用于生成报告）：**

Windows（推荐使用 scoop）：

```bash
scoop install allure
```

或者通过 npm：

```bash
npm install -g allure-commandline
```

macOS：

```bash
brew install allure
```

Linux：

```bash
sudo apt-add-repository ppa:qameta/allure
sudo apt-get update
sudo apt-get install allure
```

验证安装：

```bash
allure --version
```

### 2.3 生成 Allure 报告的基本流程

Allure 的工作分为两步：

```
第一步：运行测试，生成原始数据（JSON 格式的中间文件）
第二步：使用 allure 命令，将原始数据转换为 HTML 报告

┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│  pytest 执行  │ ──> │ allure-results/  │ ──> │ HTML 报告    │
│  测试用例     │     │ (JSON 中间文件)   │     │ (可视化展示)  │
└─────────────┘     └──────────────────┘     └─────────────┘
```

运行测试并生成 Allure 数据：

```bash
pytest --alluredir=allure-results
```

从数据生成 HTML 报告：

```bash
allure serve allure-results
```

或者生成静态报告文件：

```bash
allure generate allure-results -o allure-report --clean
```

参数说明：
- `allure-results`：存放测试原始数据的目录
- `allure-report`：生成的 HTML 报告输出目录
- `--clean`：清除旧报告

---

## 三、Allure 装饰器详解

Allure 提供了一套装饰器来组织和描述测试用例，这是 Allure 报告的核心能力。

### 3.1 层级结构：Epic > Feature > Story

Allure 用三层结构来组织测试用例，类似于"产品模块 > 功能模块 > 具体场景"：

```
Epic（史诗/产品线）
  └── Feature（功能模块）
        └── Story（用户故事/具体场景）
```

```python
# test_user_management.py
import allure

@allure.epic("电商平台")
@allure.feature("用户管理")
class TestUserManagement:

    @allure.story("用户注册")
    @allure.title("使用有效邮箱注册成功")
    def test_register_with_valid_email(self):
        """使用有效邮箱注册，应返回成功"""
        with allure.step("输入有效邮箱"):
            email = "test@example.com"
        with allure.step("输入密码"):
            password = "Secure@123"
        with allure.step("点击注册按钮"):
            result = {"success": True, "message": "注册成功"}
        with allure.step("验证注册结果"):
            assert result["success"] is True

    @allure.story("用户注册")
    @allure.title("使用已存在邮箱注册失败")
    def test_register_with_existing_email(self):
        """使用已注册邮箱注册，应返回失败"""
        with allure.step("输入已存在的邮箱"):
            email = "existing@example.com"
        with allure.step("尝试注册"):
            result = {"success": False, "message": "邮箱已存在"}
        with allure.step("验证错误提示"):
            assert "已存在" in result["message"]

    @allure.story("用户登录")
    @allure.title("正确凭据登录成功")
    def test_login_success(self):
        with allure.step("输入正确用户名和密码"):
            credentials = {"username": "admin", "password": "123456"}
        with allure.step("点击登录"):
            result = {"success": True}
        assert result["success"] is True

    @allure.story("用户登录")
    @allure.title("错误密码登录失败")
    def test_login_wrong_password(self):
        with allure.step("输入正确用户名"):
            username = "admin"
        with allure.step("输入错误密码"):
            password = "wrong_password"
        with allure.step("点击登录"):
            result = {"success": False, "message": "密码错误"}
        assert "错误" in result["message"]
```

在 Allure 报告中，这些用例会按照 **Epic > Feature > Story** 的层级自动归类展示。

### 3.2 严重级别：@allure.severity

Allure 定义了五个严重级别，从低到高：

| 级别 | 枚举值 | 含义 |
|------|--------|------|
| 阻塞 | `BLOCKER` | 阻塞其他功能，必须立即修复 |
| 严重 | `CRITICAL` | 核心功能受损 |
| 一般 | `NORMAL` | 常规缺陷（默认值） |
| 次要 | `MINOR` | 不影响主要功能 |
| 微小 | `TRIVIAL` | 文案、样式等小问题 |

```python
import allure

@allure.severity(allure.severity_level.BLOCKER)
def test_system_cannot_start():
    """系统无法启动 - 阻塞级别"""
    system_status = "down"
    assert system_status == "up"

@allure.severity(allure.severity_level.CRITICAL)
def test_payment_function_broken():
    """支付功能异常 - 严重级别"""
    payment_result = "failed"
    assert payment_result == "success"

@allure.severity(allure.severity_level.NORMAL)
def test_search_result_order():
    """搜索结果排序问题 - 一般级别"""
    results = [3, 1, 2]
    assert results == sorted(results)

@allure.severity(allure.severity_level.MINOR)
def test_avatar_display():
    """头像显示不清晰 - 次要级别"""
    avatar_quality = "low"
    assert avatar_quality == "high"

@allure.severity(allure.severity_level.TRIVIAL)
def test_page_footer_text():
    """页脚年份未更新 - 微小级别"""
    footer_text = "Copyright 2024"
    assert "2025" in footer_text
```

也可以在运行时按严重级别过滤：

```bash
# 只运行严重级别为 CRITICAL 及以上的用例
pytest --alluredir=allure-results --allure-severities=critical,blocker
```

### 3.3 测试步骤：@allure.step

`@allure.step` 既可以作为装饰器，也可以作为上下文管理器，用于记录测试的详细执行步骤。

**装饰器方式：**

```python
import allure

@allure.step("打开浏览器并访问登录页")
def open_login_page():
    return {"url": "https://example.com/login", "loaded": True}

@allure.step("输入用户名: {username}")
def input_username(username):
    return {"field": "username", "value": username}

@allure.step("输入密码")
def input_password(password):
    return {"field": "password", "value": "***"}

@allure.step("点击登录按钮")
def click_login():
    return {"clicked": True, "redirect": "/dashboard"}

@allure.step("验证页面标题为: {expected_title}")
def verify_page_title(expected_title):
    actual_title = "Dashboard - 电商平台"
    assert actual_title == expected_title

def test_login_flow():
    """完整的登录流程测试"""
    page = open_login_page()
    assert page["loaded"] is True
    input_username("admin")
    input_password("123456")
    result = click_login()
    assert result["redirect"] == "/dashboard"
    verify_page_title("Dashboard - 电商平台")
```

**上下文管理器方式（更灵活）：**

```python
import allure

def test_shopping_flow():
    """购物车完整流程测试"""
    with allure.step("步骤1: 浏览商品列表"):
        products = [
            {"id": 1, "name": "手机", "price": 2999},
            {"id": 2, "name": "耳机", "price": 299},
        ]
        assert len(products) > 0

    with allure.step("步骤2: 将手机加入购物车"):
        cart = []
        cart.append(products[0])
        allure.attach(f"购物车内容: {cart}", name="购物车状态")
        assert len(cart) == 1

    with allure.step("步骤3: 将耳机加入购物车"):
        cart.append(products[1])
        allure.attach(f"购物车内容: {cart}", name="购物车状态")
        assert len(cart) == 2

    with allure.step("步骤4: 验证购物车总价"):
        total = sum(item["price"] for item in cart)
        allure.attach(f"总价: {total} 元", name="价格计算")
        assert total == 3298

    with allure.step("步骤5: 提交订单"):
        order = {"items": cart, "total": total, "status": "created"}
        assert order["status"] == "created"
```

### 3.4 附件：allure.attach / allure.attach.file

附件功能可以在报告中附加截图、日志、请求/响应数据等关键信息。

```python
import allure
import json

def test_api_response():
    """API 响应测试"""
    # 模拟 API 响应
    response_data = {
        "code": 200,
        "data": {
            "user_id": 1001,
            "username": "testuser",
            "email": "test@example.com"
        },
        "message": "success"
    }

    with allure.step("发送登录请求"):
        request_info = "POST /api/login\nBody: {\"username\": \"testuser\", \"password\": \"***\"}"
        allure.attach(
            request_info,
            name="请求详情",
            attachment_type=allure.attachment_type.TEXT
        )

    with allure.step("验证响应状态码"):
        allure.attach(
            json.dumps(response_data, indent=2, ensure_ascii=False),
            name="响应数据 (JSON)",
            attachment_type=allure.attachment_type.JSON
        )
        assert response_data["code"] == 200

    with allure.step("附加 HTML 格式的报告片段"):
        html_content = """
        <h3>测试摘要</h3>
        <table border="1">
            <tr><td>用例数</td><td>10</td></tr>
            <tr><td>通过</td><td>9</td></tr>
            <tr><td>失败</td><td>1</td></tr>
        </table>
        """
        allure.attach(
            html_content,
            name="测试摘要",
            attachment_type=allure.attachment_type.HTML
        )

    with allure.step("附加截图文件（如果有）"):
        # 如果有截图文件，可以这样附加
        # allure.attach.file(
        #     "screenshots/test_result.png",
        #     name="测试截图",
        #     attachment_type=allure.attachment_type.PNG
        # )
        pass
```

### 3.5 动态标题与描述

```python
import allure

@allure.title("动态标题 - 用例 {param}")
@allure.description("这是一个动态描述的测试用例")
@allure.link("https://jira.example.com/browse/BUG-123", name="关联 JIRA 缺陷")
@allure.issue("https://jira.example.com/browse/BUG-456", name="关联 Issue")
@allure.testcase("https://testlink.example.com/case/789", name="测试用例链接")
def test_dynamic_title():
    """基础功能验证"""
    assert True
```

---

## 四、完整实战示例

### 4.1 项目结构

```
allure-demo/
├── conftest.py              # 全局配置
├── pytest.ini               # pytest 配置
├── test_api/                # API 测试目录
│   ├── __init__.py
│   ├── test_user_api.py     # 用户接口测试
│   └── test_order_api.py    # 订单接口测试
├── test_ui/                 # UI 测试目录
│   ├── __init__.py
│   └── test_login_page.py   # 登录页面测试
└── utils/                   # 工具模块
    ├── __init__.py
    └── api_client.py        # API 客户端封装
```

### 4.2 pytest.ini 配置

```ini
# pytest.ini
[pytest]
addopts =
    --alluredir=allure-results
    --clean-alluredir
    -v
markers =
    smoke: 冒烟测试
    regression: 回归测试
    api: API 测试
    ui: UI 测试
```

### 4.3 conftest.py 全局配置

```python
# conftest.py
import pytest
import allure
import json
from datetime import datetime

def pytest_configure(config):
    """注入环境信息"""
    config._metadata["项目"] = "电商平台"
    config._metadata["环境"] = "测试环境 (test.example.com)"
    config._metadata["Python"] = "3.10.0"
    config._metadata["执行时间"] = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

@pytest.fixture(autouse=True)
def log_test_info(request):
    """自动记录每个测试的元信息"""
    # 测试开始前
    allure.dynamic.tag(request.node.location[0])  # 文件名作为标签
    yield
    # 测试结束后
    pass

@pytest.fixture
def api_headers():
    """API 请求头"""
    return {
        "Content-Type": "application/json",
        "Authorization": "Bearer test-token-12345"
    }

@pytest.fixture
def base_url():
    """测试环境基础 URL"""
    return "https://test.example.com"
```

### 4.4 模拟 API 客户端

```python
# utils/api_client.py
import json
import allure

class MockAPIClient:
    """模拟 API 客户端（实际项目中替换为 requests/httpx）"""

    def __init__(self, base_url, headers=None):
        self.base_url = base_url
        self.headers = headers or {}

    @allure.step("发送 GET 请求: {path}")
    def get(self, path, params=None):
        # 模拟响应数据
        mock_responses = {
            "/api/users": {
                "code": 200,
                "data": [
                    {"id": 1, "name": "张三", "email": "zhangsan@test.com"},
                    {"id": 2, "name": "李四", "email": "lisi@test.com"},
                ]
            },
            "/api/users/1": {
                "code": 200,
                "data": {"id": 1, "name": "张三", "email": "zhangsan@test.com"}
            },
            "/api/orders": {
                "code": 200,
                "data": [
                    {"order_id": "ORD001", "status": "paid", "amount": 299.00},
                    {"order_id": "ORD002", "status": "pending", "amount": 599.00},
                ]
            }
        }
        response = mock_responses.get(path, {"code": 404, "message": "Not Found"})
        allure.attach(
            json.dumps(response, indent=2, ensure_ascii=False),
            name=f"GET {path} 响应",
            attachment_type=allure.attachment_type.JSON
        )
        return response

    @allure.step("发送 POST 请求: {path}")
    def post(self, path, data=None):
        mock_responses = {
            "/api/users": {
                "code": 201,
                "data": {"id": 3, "name": data.get("name", "新用户") if data else "新用户"},
                "message": "用户创建成功"
            },
            "/api/login": {
                "code": 200,
                "data": {"token": "eyJhbGciOiJIUzI1NiJ9..."},
                "message": "登录成功"
            }
        }
        request_body = json.dumps(data, indent=2, ensure_ascii=False) if data else "无请求体"
        allure.attach(
            f"请求地址: POST {self.base_url}{path}\n请求体:\n{request_body}",
            name="请求详情",
            attachment_type=allure.attachment_type.TEXT
        )
        response = mock_responses.get(path, {"code": 404, "message": "Not Found"})
        allure.attach(
            json.dumps(response, indent=2, ensure_ascii=False),
            name=f"POST {path} 响应",
            attachment_type=allure.attachment_type.JSON
        )
        return response
```

### 4.5 用户接口测试

```python
# test_api/test_user_api.py
import allure
import pytest
from utils.api_client import MockAPIClient


@allure.epic("电商平台")
@allure.feature("用户接口")
class TestUserAPI:

    @pytest.fixture(autouse=True)
    def setup(self, base_url, api_headers):
        self.client = MockAPIClient(base_url, api_headers)

    @allure.story("查询用户")
    @allure.title("获取用户列表")
    @allure.severity(allure.severity_level.CRITICAL)
    @allure.tag("smoke", "api")
    def test_get_user_list(self):
        """验证获取用户列表接口返回正确的数据结构"""
        with allure.step("调用用户列表接口"):
            response = self.client.get("/api/users")

        with allure.step("验证状态码为 200"):
            assert response["code"] == 200

        with allure.step("验证返回用户数据"):
            users = response["data"]
            assert len(users) > 0
            assert "name" in users[0]
            assert "email" in users[0]

    @allure.story("查询用户")
    @allure.title("根据 ID 获取用户详情")
    @allure.severity(allure.severity_level.NORMAL)
    @allure.tag("api")
    def test_get_user_by_id(self):
        """验证根据用户 ID 获取详情"""
        with allure.step("请求用户 ID=1 的详情"):
            response = self.client.get("/api/users/1")

        with allure.step("验证返回数据正确"):
            assert response["code"] == 200
            user = response["data"]
            assert user["id"] == 1
            assert user["name"] == "张三"

    @allure.story("创建用户")
    @allure.title("使用有效数据创建新用户")
    @allure.severity(allure.severity_level.CRITICAL)
    @allure.tag("smoke", "api")
    @allure.link("https://jira.example.com/browse/FEAT-100", name="需求文档")
    def test_create_user(self):
        """验证创建新用户接口"""
        user_data = {
            "name": "王五",
            "email": "wangwu@test.com",
            "phone": "13800138000"
        }

        with allure.step(f"发送创建请求: {user_data}"):
            response = self.client.post("/api/users", data=user_data)

        with allure.step("验证创建成功"):
            assert response["code"] == 201
            assert response["data"]["name"] == "王五"

    @allure.story("创建用户")
    @allure.title("使用重复邮箱创建用户失败")
    @allure.severity(allure.severity_level.NORMAL)
    @allure.tag("api", "regression")
    def test_create_user_duplicate_email(self):
        """验证使用已存在的邮箱创建用户应失败"""
        user_data = {
            "name": "重复用户",
            "email": "zhangsan@test.com"  # 已存在的邮箱
        }

        with allure.step("发送创建请求"):
            response = self.client.post("/api/users", data=user_data)

        with allure.step("验证返回错误"):
            # 模拟中统一返回 201，实际项目中应验证错误码
            allure.attach(
                "注意：Mock 客户端未模拟此场景，实际项目应返回 409 Conflict",
                name="测试备注",
                attachment_type=allure.attachment_type.TEXT
            )

    @allure.story("用户登录")
    @allure.title("正确凭据登录并获取 Token")
    @allure.severity(allure.severity_level.BLOCKER)
    @allure.tag("smoke", "api")
    def test_user_login(self):
        """验证登录接口返回有效 Token"""
        login_data = {
            "username": "admin",
            "password": "SecurePass123"
        }

        with allure.step("发送登录请求"):
            response = self.client.post("/api/login", data=login_data)

        with allure.step("验证登录成功"):
            assert response["code"] == 200

        with allure.step("验证返回 Token"):
            token = response["data"]["token"]
            assert len(token) > 0
            allure.attach(f"Token 前 20 字符: {token[:20]}...", name="Token 信息")
```

### 4.6 订单接口测试

```python
# test_api/test_order_api.py
import allure
import pytest
from utils.api_client import MockAPIClient


@allure.epic("电商平台")
@allure.feature("订单接口")
class TestOrderAPI:

    @pytest.fixture(autouse=True)
    def setup(self, base_url, api_headers):
        self.client = MockAPIClient(base_url, api_headers)

    @allure.story("查询订单")
    @allure.title("获取用户订单列表")
    @allure.severity(allure.severity_level.CRITICAL)
    @allure.tag("smoke", "api")
    def test_get_orders(self):
        """验证订单列表接口"""
        with allure.step("请求订单列表"):
            response = self.client.get("/api/orders")

        with allure.step("验证返回订单数据"):
            assert response["code"] == 200
            orders = response["data"]
            assert len(orders) >= 2

        with allure.step("验证订单字段完整性"):
            for order in orders:
                assert "order_id" in order
                assert "status" in order
                assert "amount" in order

    @allure.story("查询订单")
    @allure.title("订单状态枚举值验证")
    @allure.severity(allure.severity_level.NORMAL)
    @allure.tag("api", "regression")
    def test_order_status_values(self):
        """验证订单状态只有预定义的枚举值"""
        valid_statuses = {"pending", "paid", "shipped", "delivered", "cancelled"}

        with allure.step("获取订单列表"):
            response = self.client.get("/api/orders")

        with allure.step("验证每个订单状态在合法范围内"):
            for order in response["data"]:
                assert order["status"] in valid_statuses, \
                    f"订单 {order['order_id']} 状态 '{order['status']}' 不在合法值中"
```

### 4.7 运行与生成报告

```bash
# 运行全部测试并生成 Allure 数据
pytest --alluredir=allure-results --clean-alluredir -v

# 启动 Allure 报告服务（自动打开浏览器）
allure serve allure-results

# 或者生成静态报告
allure generate allure-results -o allure-report --clean
```

---

## 五、Allure 报告解读

### 5.1 报告核心模块

Allure 报告包含以下几个核心页面：

**Overview（概览页）：**
- **统计面板**：总用例数、通过/失败/跳过/中断的数量
- **严重级别分布**：按 BLOCKER / CRITICAL / NORMAL 等展示饼图
- **持续时间趋势**：历史运行耗时对比
- **环境信息**：显示配置的环境参数

**Behaviors（行为页）：**
- 按 Epic > Feature > Story 层级组织用例
- 最接近 BDD（行为驱动开发）的视图
- 适合产品经理和业务人员查看

**Packages（包视图）：**
- 按测试文件/模块组织用例
- 适合开发人员快速定位代码

**Graphs（图表页）：**
- 用例状态分布图
- 严重级别分布图
- 执行时长 Top 10
- 按 Feature 维度的通过率

**Timeline（时间线）：**
- 按执行时间顺序展示每个用例的耗时
- 便于发现性能瓶颈

### 5.2 关键指标解读

| 指标 | 含义 | 关注点 |
|------|------|--------|
| Pass Rate | 通过率 | 基线目标通常为 95%+ |
| Duration | 执行时长 | 排查超时和性能问题 |
| Broken | 中断数 | 环境或代码异常 |
| Skipped | 跳过数 | 被标记 skip 的用例 |
| Flaky | 不稳定用例 | 时而通过时而失败 |

---

## 六、CI/CD 中集成 Allure 报告

### 6.1 GitHub Actions 集成

创建 `.github/workflows/test.yml`：

```yaml
name: 测试执行与报告

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: 检出代码
        uses: actions/checkout@v4

      - name: 设置 Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.10'

      - name: 安装依赖
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install allure-pytest

      - name: 安装 Allure 命令行工具
        uses: simple-elf/allure-report-action@master
        with:
          allure_results: allure-results

      - name: 运行测试
        run: pytest --alluredir=allure-results

      - name: 生成 Allure 报告
        uses: simple-elf/allure-report-action@master
        if: always()
        with:
          allure_results: allure-results
          allure_report: allure-report

      - name: 上传报告产物
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: allure-report
          path: allure-report/

      - name: 部署报告到 GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        if: always()
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: allure-report
```

### 6.2 Jenkins 集成

**1) 安装 Jenkins 插件：**

在 Jenkins 管理页面安装 `Allure Jenkins Plugin`。

**2) 配置全局工具：**

Manage Jenkins > Global Tool Configuration > Allure Commandline：
- 勾选 "自动安装"
- 选择版本（如 2.24.0）

**3) Jenkinsfile 配置：**

```groovy
pipeline {
    agent any

    tools {
        allure 'allure-2.24.0'  // 对应全局工具中配置的名称
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'pip install -r requirements.txt'
                sh 'pip install allure-pytest'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'pytest --alluredir=allure-results'
            }
            post {
                always {
                    allure([
                        results: [[path: 'allure-results']],
                        reportBuildPolicy: 'ALWAYS'
                    ])
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
```

### 6.3 GitLab CI 集成

创建 `.gitlab-ci.yml`：

```yaml
stages:
  - test
  - report

variables:
  ALLURE_RESULTS: "allure-results"

test:
  stage: test
  image: python:3.10
  before_script:
    - pip install -r requirements.txt
    - pip install allure-pytest
  script:
    - pytest --alluredir=$ALLURE_RESULTS
  artifacts:
    when: always
    paths:
      - $ALLURE_RESULTS/
    expire_in: 30 days

pages:
  stage: report
  image: frankescobar/allure-docker-service
  script:
    - allure generate $ALLURE_RESULTS -o public --clean
  artifacts:
    paths:
      - public
  dependencies:
    - test
  only:
    - main
```

### 6.4 Allure Docker Service（团队共享方案）

使用 Docker 部署 Allure 服务，实现报告在线共享：

```bash
# 启动 Allure Docker 服务
docker run -d -p 5050:5050 \
  -v $(pwd)/allure-results:/app/allure-results \
  frankescobar/allure-docker-service
```

通过 API 上传测试结果：

```bash
curl -X POST "http://localhost:5050/send-results" \
  -H "Content-Type: multipart/form-data" \
  -F "allure_results=@./allure-results"
```

访问报告：

```
http://localhost:5050/allure-docker-service/projects/default/reports/latest/index.html
```

---

## 七、高级技巧

### 7.1 参数化用例的动态标题

```python
import allure
import pytest

@allure.feature("计算功能")
class TestCalculator:

    @pytest.mark.parametrize("a, b, expected", [
        pytest.param(1, 2, 3, id="正数相加"),
        pytest.param(-1, 1, 0, id="正负数相加"),
        pytest.param(0, 0, 0, id="零值相加"),
        pytest.param(100, 200, 300, id="大数相加"),
    ])
    @allure.title("加法运算: {a} + {b} = {expected}")
    def test_addition(self, a, b, expected):
        with allure.step(f"计算 {a} + {b}"):
            result = a + b
        with allure.step(f"验证结果等于 {expected}"):
            assert result == expected
```

### 7.2 条件跳过与预期失败

```python
import allure
import pytest
import sys

@allure.feature("平台兼容性")
class TestPlatformCompatibility:

    @allure.story("Windows 特有功能")
    @allure.severity(allure.severity_level.NORMAL)
    @pytest.mark.skipif(sys.platform != "win32", reason="仅 Windows 平台执行")
    def test_windows_registry(self):
        """仅在 Windows 上执行的注册表测试"""
        assert True

    @allure.story("已知缺陷")
    @allure.severity(allure.severity_level.MINOR)
    @allure.link("https://jira.example.com/browse/BUG-789", name="已知缺陷")
    @pytest.mark.xfail(reason="BUG-789: 该功能尚未修复")
    def test_known_bug(self):
        """已知缺陷的验证"""
        assert False  # 预期失败
```

### 7.3 用例之间的数据依赖（通过 fixture 实现）

```python
import allure
import pytest

@pytest.fixture(scope="module")
def auth_token():
    """获取认证 Token，整个模块共享"""
    with allure.step("执行登录获取 Token"):
        token = "mock-jwt-token-abc123"
        allure.attach(f"Token: {token}", name="认证信息")
        return token

@allure.feature("需要认证的接口")
class TestAuthenticatedAPI:

    @allure.story("个人中心")
    @allure.title("获取个人信息")
    def test_get_profile(self, auth_token):
        with allure.step(f"使用 Token 请求个人信息"):
            headers = {"Authorization": f"Bearer {auth_token}"}
            allure.attach(str(headers), name="请求头")
        with allure.step("验证返回用户信息"):
            assert auth_token is not None

    @allure.story("个人中心")
    @allure.title("修改个人信息")
    def test_update_profile(self, auth_token):
        with allure.step(f"使用 Token 修改信息"):
            assert len(auth_token) > 0
```

---

## 八、总结

### 核心要点回顾

| 知识点 | 关键内容 |
|--------|---------|
| pytest-html | 轻量报告，适合小项目快速使用 |
| Allure 安装 | Python 插件 + 命令行工具两步安装 |
| Allure 层级 | Epic > Feature > Story 三级分类 |
| 严重级别 | BLOCKER > CRITICAL > NORMAL > MINOR > TRIVIAL |
| 步骤记录 | `@allure.step` 装饰器或上下文管理器 |
| 附件功能 | `allure.attach()` 附加文本/JSON/HTML/截图 |
| CI 集成 | GitHub Actions / Jenkins / GitLab CI 各有方案 |

### 最佳实践建议

1. **层级规划先行**：在项目初期规划好 Epic / Feature / Story 的结构
2. **步骤记录关键操作**：不是每行代码都要记录，只记录有业务含义的步骤
3. **善用附件**：请求/响应数据、截图、日志都应附加到报告中
4. **合理设置严重级别**：优先运行 BLOCKER 和 CRITICAL 级别的用例
5. **CI 中保留历史**：配置 Allure 趋势图，观察测试质量变化
6. **报告定期归档**：在 CI 中将报告作为产物保留，便于回溯

掌握 Allure 报告的使用，是测试工程师从"能写用例"到"能交付专业测试成果"的重要一步。好的测试报告不仅展示结果，更传递质量信心。
