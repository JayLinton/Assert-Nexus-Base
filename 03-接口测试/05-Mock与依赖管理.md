# Mock与依赖管理

> 本文档面向有基础Python知识的测试工程师，系统讲解接口测试中Mock技术与依赖管理的核心方法，帮助你在测试中解耦外部依赖、管理接口间数据流转。

---

## 一、什么是Mock

### 1.1 Mock的概念

Mock（模拟）是一种测试技术，用一个"假对象"替代真实的依赖组件，使测试不依赖外部系统即可运行。

**为什么需要Mock？**

```
场景：测试"下单"接口，但"下单"依赖"库存查询"接口和"支付"接口

没有Mock的问题：
├── 库存服务挂了 → 测试跑不了
├── 支付服务要真实扣款 → 测试会污染数据
├── 第三方API有调用次数限制 → 测试成本高
└── 网络不稳定 → 测试结果不确定

有了Mock之后：
├── 模拟库存服务返回"有库存" → 测试可控
├── 模拟支付服务返回"支付成功" → 不会真实扣款
├── 不依赖第三方API → 测试免费
└── 不依赖网络 → 测试稳定
```

### 1.2 Mock的典型应用场景

| 场景 | 说明 | 示例 |
|------|------|------|
| 外部服务不可用 | 第三方API未就绪或不稳定 | 模拟支付宝回调 |
| 成本控制 | 第三方API按调用计费 | 模拟短信发送 |
| 难以构造的场景 | 网络超时、服务器500等异常 | 模拟超时响应 |
| 数据隔离 | 不想污染测试环境数据 | 模拟数据库写入 |
| 并发与幂等测试 | 需要精确控制响应 | 模拟重复订单 |

### 1.3 Mock的层次

```
┌─────────────────────────────────────┐
│         UI层（Selenium等）          │ ← 很少Mock
├─────────────────────────────────────┤
│         接口层（API测试）           │ ← 最常Mock
│   Mock HTTP请求、Mock外部服务       │
├─────────────────────────────────────┤
│         逻辑层（单元测试）          │ ← Mock依赖函数/类
│   Mock数据库、Mock文件IO            │
├─────────────────────────────────────┤
│         数据层（数据库）            │ ← Mock底层存储
└─────────────────────────────────────┘
```

---

## 二、unittest.mock详解

Python标准库`unittest.mock`是最基础的Mock工具，无需额外安装。

### 2.1 Mock对象基础

`Mock`对象在被访问任何属性或调用任何方法时都不会报错，而是返回一个新的Mock对象。

```python
from unittest.mock import Mock

# 创建Mock对象
mock_obj = Mock()

# 访问任意属性 - 不会报错，返回新的Mock
print(mock_obj.name)           # <Mock name='mock.name' id='...'>
print(mock_obj.config.host)    # <Mock name='mock.config.host' id='...'>

# 调用任意方法 - 不会报错，返回新的Mock
result = mock_obj.get_user(user_id=1)
print(result)                  # <Mock name='mock.get_user()' id='...'>

# 链式调用
result = mock_obj.api.users.get().json()
print(result)                  # <Mock name='mock.api.users.get().json()' id='...'>
```

### 2.2 配置Mock的返回值

```python
from unittest.mock import Mock

# ========== return_value: 配置调用返回值 ==========
mock_api = Mock()
mock_api.get_user.return_value = {
    "id": 1,
    "name": "张三",
    "email": "zhangsan@example.com"
}

result = mock_api.get_user(user_id=1)
print(result)  # {'id': 1, 'name': '张三', 'email': 'zhangsan@example.com'}

# ========== side_effect: 配置不同次调用返回不同值 ==========
mock_login = Mock()
mock_login.side_effect = [
    {"status": "success", "token": "abc123"},  # 第1次调用返回
    {"status": "fail", "msg": "密码错误"},      # 第2次调用返回
]

print(mock_login())  # {'status': 'success', 'token': 'abc123'}
print(mock_login())  # {'status': 'fail', 'msg': '密码错误'}

# ========== side_effect: 抛出异常 ==========
mock_request = Mock()
mock_request.side_effect = ConnectionError("连接超时")

try:
    mock_request()
except ConnectionError as e:
    print(f"捕获到异常: {e}")  # 捕获到异常: 连接超时
```

### 2.3 Mock的断言方法

Mock对象记录了所有调用信息，可以进行断言验证。

```python
from unittest.mock import Mock

mock_api = Mock()

# 调用方法
mock_api.get_user(user_id=1)
mock_api.get_user(user_id=2)
mock_api.delete_user(user_id=3)

# ========== 断言方法是否被调用 ==========
mock_api.get_user.assert_called()                   # 方法至少被调用了一次
mock_api.delete_user.assert_called_once()           # 方法只被调用了一次

# ========== 断言调用参数 ==========
mock_api.get_user.assert_called_with(user_id=2)     # 最后一次调用参数
mock_api.get_user.assert_any_call(user_id=1)        # 某次调用包含该参数

# ========== 断言调用次数 ==========
assert mock_api.get_user.call_count == 2            # 被调用了2次
assert mock_api.delete_user.call_count == 1

# ========== 查看调用历史 ==========
print(mock_api.get_user.call_args_list)
# [call(user_id=1), call(user_id=2)]

# ========== assert_not_called: 断言从未被调用 ==========
mock_api.update_user.assert_not_called()  # update_user从未被调用，通过
```

### 2.4 MagicMock

`MagicMock`是`Mock`的子类，支持Python的魔术方法（`__str__`、`__len__`、`__iter__`等）。

```python
from unittest.mock import MagicMock

# ========== Mock不支持魔术方法 ==========
mock_obj = Mock()
try:
    len(mock_obj)
except TypeError as e:
    print(f"Mock报错: {e}")  # Mock报错: object of type 'Mock' has no len()

# ========== MagicMock支持魔术方法 ==========
mock_list = MagicMock()
mock_list.__len__.return_value = 3
mock_list.__iter__.return_value = iter([1, 2, 3])

print(len(mock_list))        # 3
for item in mock_list:
    print(item, end=" ")     # 1 2 3

# ========== 模拟HTTP响应对象 ==========
mock_response = MagicMock()
mock_response.status_code = 200
mock_response.json.return_value = {"code": 0, "data": {"id": 1}}
mock_response.headers = {"Content-Type": "application/json"}
mock_response.text = '{"code": 0}'
mock_response.__bool__ = lambda self: True  # bool(mock_response) -> True

print(mock_response.status_code)  # 200
print(mock_response.json())       # {'code': 0, 'data': {'id': 1}}
print(mock_response.headers)      # {'Content-Type': 'application/json'}
```

### 2.5 patch装饰器

`patch`是Mock中最核心的功能，用于替换测试范围内的真实对象。

```python
# ========== 被测试的代码 ==========
# 文件: service/user_service.py

import requests

class UserService:
    BASE_URL = "https://api.example.com"

    def get_user(self, user_id):
        """通过HTTP请求获取用户信息"""
        response = requests.get(f"{self.BASE_URL}/users/{user_id}")
        response.raise_for_status()
        return response.json()

    def create_user(self, name, email):
        """通过HTTP请求创建用户"""
        payload = {"name": name, "email": email}
        response = requests.post(f"{self.BASE_URL}/users", json=payload)
        return response.status_code, response.json()
```

```python
# ========== 测试代码 ==========
# 文件: tests/test_user_service.py

import pytest
from unittest.mock import patch, Mock, MagicMock
from service.user_service import UserService


class TestUserService:
    """对UserService进行Mock测试"""

    def setup_method(self):
        self.service = UserService()

    # ---------- 使用 @patch 装饰器 ----------
    @patch("service.user_service.requests.get")
    def test_get_user_success(self, mock_get):
        """Mock GET请求，模拟成功返回"""
        # 配置Mock对象
        mock_response = MagicMock()
        mock_response.status_code = 200
        mock_response.json.return_value = {
            "id": 1,
            "name": "张三",
            "email": "zhangsan@example.com"
        }
        mock_response.raise_for_status = Mock()
        mock_get.return_value = mock_response

        # 执行测试
        result = self.service.get_user(1)

        # 断言结果
        assert result["id"] == 1
        assert result["name"] == "张三"

        # 断言请求被正确调用
        mock_get.assert_called_once_with("https://api.example.com/users/1")

    @patch("service.user_service.requests.get")
    def test_get_user_not_found(self, mock_get):
        """Mock GET请求，模拟404"""
        mock_response = MagicMock()
        mock_response.raise_for_status.side_effect = Exception("404 Not Found")
        mock_get.return_value = mock_response

        with pytest.raises(Exception, match="404 Not Found"):
            self.service.get_user(999)

    @patch("service.user_service.requests.post")
    def test_create_user(self, mock_post):
        """Mock POST请求，模拟创建用户"""
        mock_response = MagicMock()
        mock_response.status_code = 201
        mock_response.json.return_value = {
            "id": 100,
            "name": "李四",
            "email": "lisi@example.com"
        }
        mock_post.return_value = mock_response

        # 执行测试
        status_code, data = self.service.create_user("李四", "lisi@example.com")

        # 断言
        assert status_code == 201
        assert data["id"] == 100

        # 验证请求体
        mock_post.assert_called_once_with(
            "https://api.example.com/users",
            json={"name": "李四", "email": "lisi@example.com"}
        )
```

### 2.6 patch的多种使用方式

```python
from unittest.mock import patch, MagicMock

# ========== 方式1: 装饰器方式 ==========
@patch("module.ClassName.method")
def test_with_decorator(self, mock_method):
    mock_method.return_value = "mocked"
    # ...

# ========== 方式2: 上下文管理器方式 ==========
def test_with_context_manager(self):
    with patch("module.ClassName.method") as mock_method:
        mock_method.return_value = "mocked"
        # ...

# ========== 方式3: 手动start/stop ==========
def test_with_start_stop(self):
    mock_method = patch("module.ClassName.method")
    mock_method.start()   # 开始Mock
    # ...
    mock_method.stop()    # 停止Mock

# ========== 方式4: 同时Patch多个 ==========
@patch("module.requests.post")
@patch("module.requests.get")
def test_multiple_patches(self, mock_get, mock_post):
    # 注意：装饰器从下往上生效，参数顺序也是从下往上
    mock_get.return_value = MagicMock(status_code=200)
    mock_post.return_value = MagicMock(status_code=201)
    # ...
```

### 2.7 patch的路径规则（重要）

`patch`的第一个参数是对象的**使用路径**，不是定义路径。

```python
# 文件: utils/helper.py
# 这里定义了send_request函数

def send_request(url):
    return requests.get(url)

# 文件: service/order_service.py
# 这里导入并使用了send_request
from utils.helper import send_request

class OrderService:
    def create_order(self):
        return send_request("https://api.example.com/orders")

# ========== 错误写法 ==========
# @patch("utils.helper.send_request")  ← 如果要patch OrderService中的调用，这是错的！

# ========== 正确写法 ==========
# patch的对象是"谁在用它"，而不是"谁定义了它"
@patch("service.order_service.send_request")
def test_create_order(self, mock_send):
    mock_send.return_value = MagicMock(status_code=200)
    # ...
```

---

## 三、responses库Mock HTTP请求

`unittest.mock.patch`需要手动配置Mock对象，而`responses`库专门用于Mock `requests`库发起的HTTP请求，使用更简洁。

### 3.1 responses库安装与基础

```bash
pip install responses
```

```python
import requests
import responses
import json

# ========== 基础用法：装饰器方式 ==========
@responses.activate
def test_get_user():
    # 注册Mock响应
    responses.add(
        method=responses.GET,
        url="https://api.example.com/users/1",
        json={"id": 1, "name": "张三"},
        status=200
    )

    # 发起真实请求（实际被Mock拦截）
    resp = requests.get("https://api.example.com/users/1")

    assert resp.status_code == 200
    assert resp.json()["name"] == "张三"

test_get_user()  # 运行测试
```

### 3.2 Mock各种HTTP场景

```python
import requests
import responses

# ========== Mock POST请求 ==========
@responses.activate
def test_create_order():
    responses.add(
        method=responses.POST,
        url="https://api.example.com/orders",
        json={"order_id": "ORD20240101", "status": "created"},
        status=201,
        match=[  # 验证请求参数
            responses.matchers.json_params_matcher({
                "product_id": 100,
                "quantity": 2
            })
        ]
    )

    resp = requests.post(
        "https://api.example.com/orders",
        json={"product_id": 100, "quantity": 2}
    )

    assert resp.status_code == 201
    assert resp.json()["order_id"] == "ORD20240101"

# ========== Mock网络超时 ==========
@responses.activate
def test_request_timeout():
    responses.add(
        method=responses.GET,
        url="https://api.example.com/slow-api",
        body=ConnectionError("连接超时")
    )

    with pytest.raises(ConnectionError):
        requests.get("https://api.example.com/slow-api")

# ========== Mock不同状态码 ==========
@responses.activate
def test_various_status_codes():
    # 模拟401未授权
    responses.add(
        method=responses.GET,
        url="https://api.example.com/protected",
        json={"error": "Unauthorized"},
        status=401
    )

    # 模拟500服务器错误
    responses.add(
        method=responses.GET,
        url="https://api.example.com/error",
        json={"error": "Internal Server Error"},
        status=500
    )

    resp1 = requests.get("https://api.example.com/protected")
    assert resp1.status_code == 401

    resp2 = requests.get("https://api.example.com/error")
    assert resp2.status_code == 500

# ========== Mock自定义响应头 ==========
@responses.activate
def test_custom_headers():
    responses.add(
        method=responses.GET,
        url="https://api.example.com/data",
        json={"data": "test"},
        status=200,
        headers={
            "X-Request-Id": "req-12345",
            "X-Rate-Limit-Remaining": "99"
        }
    )

    resp = requests.get("https://api.example.com/data")
    assert resp.headers["X-Request-Id"] == "req-12345"

# ========== Mock响应体为文件 ==========
@responses.activate
def test_file_response():
    responses.add(
        method=responses.GET,
        url="https://api.example.com/export",
        body=b"file content bytes here",
        status=200,
        headers={"Content-Type": "application/octet-stream"}
    )

    resp = requests.get("https://api.example.com/export")
    assert resp.content == b"file content bytes here"
```

### 3.3 responses高级功能

```python
import responses
import requests

# ========== 按调用顺序返回不同响应（模拟轮询） ==========
@responses.activate
def test_polling_api():
    # 前两次返回"处理中"，第三次返回"完成"
    responses.add(
        method=responses.GET,
        url="https://api.example.com/task/1/status",
        json={"status": "processing"},
        status=200
    )
    responses.add(
        method=responses.GET,
        url="https://api.example.com/task/1/status",
        json={"status": "processing"},
        status=200
    )
    responses.add(
        method=responses.GET,
        url="https://api.example.com/task/1/status",
        json={"status": "completed", "result": "done"},
        status=200
    )

    url = "https://api.example.com/task/1/status"
    for _ in range(3):
        resp = requests.get(url)

    assert resp.json()["status"] == "completed"

# ========== 使用回调函数动态生成响应 ==========
@responses.activate
def test_dynamic_response():
    def request_callback(request):
        """根据请求参数动态返回"""
        # 从URL参数中提取user_id
        import urllib.parse
        params = urllib.parse.urlparse(request.url)
        # 自定义逻辑
        return (200, {}, '{"dynamic": true}')

    responses.add_callback(
        method=responses.GET,
        url="https://api.example.com/users",
        callback=request_callback
    )

    resp = requests.get("https://api.example.com/users")
    assert resp.json()["dynamic"] is True

# ========== 验证所有注册的Mock都被调用了 ==========
@responses.activate
def test_all_responses_used():
    responses.add(method=responses.GET, url="https://api.example.com/a", json={}, status=200)
    responses.add(method=responses.GET, url="https://api.example.com/b", json={}, status=200)

    requests.get("https://api.example.com/a")
    requests.get("https://api.example.com/b")

    # 断言所有注册的Mock都已调用
    assert len(responses.calls) == 2
```

### 3.4 集成pytest的完整示例

```python
# 文件: tests/test_api_with_mock.py

import pytest
import responses
import requests


class TestOrderAPI:
    """订单接口Mock测试"""

    BASE_URL = "https://api.example.com"

    @responses.activate
    def test_place_order_success(self):
        """测试下单成功"""
        responses.add(
            method=responses.POST,
            url=f"{self.BASE_URL}/orders",
            json={
                "code": 0,
                "data": {
                    "order_id": "ORD20240001",
                    "total_price": 199.00,
                    "status": "待支付"
                }
            },
            status=200
        )

        resp = requests.post(
            f"{self.BASE_URL}/orders",
            json={"product_id": 1, "quantity": 2}
        )

        result = resp.json()
        assert result["code"] == 0
        assert result["data"]["order_id"] == "ORD20240001"
        assert result["data"]["total_price"] == 199.00

    @responses.activate
    def test_place_order_insufficient_stock(self):
        """测试库存不足"""
        responses.add(
            method=responses.POST,
            url=f"{self.BASE_URL}/orders",
            json={
                "code": 1001,
                "msg": "库存不足"
            },
            status=200
        )

        resp = requests.post(
            f"{self.BASE_URL}/orders",
            json={"product_id": 999, "quantity": 9999}
        )

        result = resp.json()
        assert result["code"] == 1001
        assert "库存不足" in result["msg"]

    @responses.activate
    def test_place_order_server_error(self):
        """测试服务器异常"""
        responses.add(
            method=responses.POST,
            url=f"{self.BASE_URL}/orders",
            json={"error": "Internal Server Error"},
            status=500
        )

        resp = requests.post(
            f"{self.BASE_URL}/orders",
            json={"product_id": 1, "quantity": 1}
        )

        assert resp.status_code == 500
```

---

## 四、接口依赖管理

在实际的接口测试中，接口之间存在数据依赖关系。例如：登录获取Token -> 使用Token查询订单 -> 使用订单ID退款。如何管理这些依赖是接口测试的核心难点。

### 4.1 依赖关系的类型

```
常见的接口依赖关系：

1. 串行依赖（链式依赖）
   登录 → 获取Token → 查询用户 → 修改用户
   接口A的返回值直接作为接口B的输入参数

2. 并行依赖
   创建订单 → 支付订单
             → 取消订单
   一个接口的结果被多个后续接口依赖

3. 条件依赖
   查询库存 → 有库存 → 下单
            → 无库存 → 提示用户

4. 循环依赖
   轮询任务状态 → 未完成 → 继续轮询
               → 已完成 → 获取结果
```

### 4.2 使用变量传递实现依赖管理

最基础的方式：将上一个接口的返回值存到变量中，传给下一个接口。

```python
import requests
import pytest


class TestE2EOrderFlow:
    """端到端下单流程测试 - 变量传递方式"""

    BASE_URL = "https://api.example.com"

    def test_complete_order_flow(self):
        """完整的下单流程：登录 → 选商品 → 下单 → 支付 → 查订单"""

        # ===== 第1步：登录，获取Token =====
        login_resp = requests.post(
            f"{self.BASE_URL}/auth/login",
            json={"username": "testuser", "password": "Test@1234"}
        )
        assert login_resp.status_code == 200
        login_data = login_resp.json()
        token = login_data["data"]["token"]  # 提取Token
        assert token is not None

        # ===== 第2步：使用Token查询商品 =====
        headers = {"Authorization": f"Bearer {token}"}
        product_resp = requests.get(
            f"{self.BASE_URL}/products/100",
            headers=headers
        )
        assert product_resp.status_code == 200
        product = product_resp.json()["data"]
        product_id = product["id"]          # 提取商品ID
        price = product["price"]            # 提取价格

        # ===== 第3步：创建订单 =====
        order_resp = requests.post(
            f"{self.BASE_URL}/orders",
            headers=headers,
            json={
                "product_id": product_id,    # 依赖第2步
                "quantity": 1,
                "price": price               # 依赖第2步
            }
        )
        assert order_resp.status_code == 201
        order_data = order_resp.json()["data"]
        order_id = order_data["order_id"]   # 提取订单ID
        total_amount = order_data["total"]

        # ===== 第4步：支付订单 =====
        pay_resp = requests.post(
            f"{self.BASE_URL}/orders/{order_id}/pay",  # 依赖第3步
            headers=headers,
            json={
                "order_id": order_id,        # 依赖第3步
                "amount": total_amount,      # 依赖第3步
                "payment_method": "balance"
            }
        )
        assert pay_resp.status_code == 200
        assert pay_resp.json()["data"]["pay_status"] == "success"

        # ===== 第5步：查询订单状态 =====
        detail_resp = requests.get(
            f"{self.BASE_URL}/orders/{order_id}",  # 依赖第3步
            headers=headers
        )
        assert detail_resp.status_code == 200
        order_detail = detail_resp.json()["data"]
        assert order_detail["status"] == "已支付"
        assert order_detail["order_id"] == order_id
```

### 4.3 封装依赖管理类

对于复杂的依赖关系，封装一个专门的依赖管理器。

```python
import requests
from typing import Any, Optional


class DependencyManager:
    """
    接口依赖管理器

    功能：
    - 存储接口间需要传递的数据
    - 支持按名称存取
    - 支持链式调用
    """

    def __init__(self):
        self._store = {}

    def set(self, key: str, value: Any) -> "DependencyManager":
        """存储依赖数据"""
        self._store[key] = value
        return self

    def get(self, key: str, default: Any = None) -> Any:
        """获取依赖数据"""
        if key not in self._store:
            raise KeyError(f"依赖数据 '{key}' 不存在，当前已有: {list(self._store.keys())}")
        return self._store.get(key, default)

    def has(self, key: str) -> bool:
        """检查依赖数据是否存在"""
        return key in self._store

    def clear(self):
        """清空所有依赖数据"""
        self._store.clear()

    def __repr__(self):
        return f"DependencyManager({list(self._store.keys())})"


# ========== 使用示例 ==========
class TestWithDependencyManager:
    """使用依赖管理器的接口测试"""

    BASE_URL = "https://api.example.com"

    def setup_method(self):
        self.dep = DependencyManager()
        self.session = requests.Session()

    def teardown_method(self):
        self.session.close()

    def test_step1_login(self):
        """步骤1：登录"""
        resp = self.session.post(
            f"{self.BASE_URL}/auth/login",
            json={"username": "testuser", "password": "Test@1234"}
        )
        assert resp.status_code == 200
        data = resp.json()["data"]

        # 存储依赖数据
        self.dep.set("token", data["token"])
        self.dep.set("user_id", data["user_id"])

    def test_step2_create_order(self):
        """步骤2：创建订单（依赖step1的token）"""
        token = self.dep.get("token")  # 获取依赖数据

        resp = self.session.post(
            f"{self.BASE_URL}/orders",
            headers={"Authorization": f"Bearer {token}"},
            json={"product_id": 1, "quantity": 1}
        )
        assert resp.status_code == 201
        order_id = resp.json()["data"]["order_id"]

        # 存储新产生的依赖数据
        self.dep.set("order_id", order_id)

    def test_step3_pay_order(self):
        """步骤3：支付订单（依赖step1的token和step2的order_id）"""
        token = self.dep.get("token")
        order_id = self.dep.get("order_id")

        resp = self.session.post(
            f"{self.BASE_URL}/orders/{order_id}/pay",
            headers={"Authorization": f"Bearer {token}"},
            json={"order_id": order_id, "payment_method": "balance"}
        )
        assert resp.status_code == 200
```

### 4.4 使用conftest.py管理共享依赖（pytest方式）

pytest的fixture天然适合管理测试间的依赖关系。

```python
# 文件: conftest.py

import pytest
import requests


@pytest.fixture(scope="session")
def base_url():
    """测试环境的基础URL"""
    return "https://api.example.com"


@pytest.fixture(scope="session")
def admin_token(base_url):
    """
    获取管理员Token，整个测试会话只执行一次。
    所有需要登录态的测试都可以依赖这个fixture。
    """
    resp = requests.post(
        f"{base_url}/auth/login",
        json={"username": "admin", "password": "Admin@1234"}
    )
    assert resp.status_code == 200, f"登录失败: {resp.text}"
    token = resp.json()["data"]["token"]
    yield token
    # session结束时可以做清理（如注销）


@pytest.fixture(scope="session")
def auth_headers(admin_token):
    """带认证信息的请求头"""
    return {
        "Authorization": f"Bearer {admin_token}",
        "Content-Type": "application/json"
    }


@pytest.fixture
def created_order(base_url, auth_headers):
    """
    创建一个测试订单，测试结束后自动清理。
    每个使用此fixture的测试都会得到一个全新的订单。
    """
    # 前置：创建订单
    resp = requests.post(
        f"{base_url}/orders",
        headers=auth_headers,
        json={"product_id": 100, "quantity": 1}
    )
    assert resp.status_code == 201
    order = resp.json()["data"]

    yield order  # 将订单数据提供给测试

    # 后置：清理订单
    requests.delete(
        f"{base_url}/orders/{order['order_id']}",
        headers=auth_headers
    )


@pytest.fixture
def product_ids(base_url, auth_headers):
    """获取可用商品列表"""
    resp = requests.get(
        f"{base_url}/products",
        headers=auth_headers,
        params={"status": "on_sale", "limit": 5}
    )
    assert resp.status_code == 200
    products = resp.json()["data"]["list"]
    return [p["id"] for p in products]
```

```python
# 文件: tests/test_order_flow.py

import pytest


class TestOrderFlow:
    """使用fixture管理依赖的订单流程测试"""

    def test_query_order(self, auth_headers, created_order, base_url):
        """查询订单 - created_order fixture自动创建了订单"""
        import requests

        order_id = created_order["order_id"]

        resp = requests.get(
            f"{base_url}/orders/{order_id}",
            headers=auth_headers
        )
        assert resp.status_code == 200
        assert resp.json()["data"]["order_id"] == order_id

    def test_cancel_order(self, auth_headers, created_order, base_url):
        """取消订单 - 使用独立的created_order，不影响上一个测试"""
        import requests

        order_id = created_order["order_id"]

        resp = requests.post(
            f"{base_url}/orders/{order_id}/cancel",
            headers=auth_headers,
            json={"reason": "不想买了"}
        )
        assert resp.status_code == 200

    def test_create_order_with_products(self, auth_headers, product_ids, base_url):
        """使用商品列表创建订单"""
        import requests

        resp = requests.post(
            f"{base_url}/orders",
            headers=auth_headers,
            json={"product_id": product_ids[0], "quantity": 2}
        )
        assert resp.status_code == 201

    @pytest.mark.parametrize("quantity", [1, 5, 10])
    def test_order_quantities(self, auth_headers, product_ids, base_url, quantity):
        """参数化测试不同数量的下单"""
        import requests

        resp = requests.post(
            f"{base_url}/orders",
            headers=auth_headers,
            json={"product_id": product_ids[0], "quantity": quantity}
        )
        assert resp.status_code == 201
```

---

## 五、Token管理

Token是接口认证的核心，几乎所有业务接口都需要携带Token。Token管理的好坏直接影响测试的稳定性和效率。

### 5.1 Token的常见类型

| Token类型 | 说明 | 过期时间 | 特点 |
|-----------|------|----------|------|
| Session Token | 服务端生成的会话标识 | 30分钟-24小时 | 存储在服务端 |
| JWT (JSON Web Token) | 自包含的Token | 可配置 | 无需服务端存储 |
| OAuth2 Access Token | 第三方授权令牌 | 通常1-2小时 | 需要Refresh Token刷新 |
| API Key | 固定的接口密钥 | 长期有效 | 简单但安全性低 |

### 5.2 基础Token管理

```python
import requests
import time
from typing import Optional


class TokenManager:
    """
    Token管理器

    功能：
    - 自动获取Token
    - Token过期自动刷新
    - 线程安全
    """

    def __init__(self, base_url: str, username: str, password: str):
        self.base_url = base_url
        self.username = username
        self.password = password
        self._token: Optional[str] = None
        self._expire_time: float = 0

    def get_token(self) -> str:
        """获取有效的Token，如果过期则自动刷新"""
        if self._token is None or self._is_expired():
            self._refresh_token()
        return self._token

    def _is_expired(self) -> bool:
        """检查Token是否过期（提前60秒刷新）"""
        return time.time() >= (self._expire_time - 60)

    def _refresh_token(self):
        """重新获取Token"""
        resp = requests.post(
            f"{self.base_url}/auth/login",
            json={
                "username": self.username,
                "password": self.password
            }
        )
        resp.raise_for_status()

        data = resp.json()
        self._token = data["data"]["token"]
        # 假设Token有效期3600秒
        self._expire_time = time.time() + data["data"].get("expires_in", 3600)
        print(f"[TokenManager] Token已刷新，过期时间: {self._expire_time}")

    def invalidate(self):
        """强制使Token失效，下次调用会重新获取"""
        self._token = None
        self._expire_time = 0

    @property
    def auth_headers(self) -> dict:
        """返回带有Token的请求头"""
        return {
            "Authorization": f"Bearer {self.get_token()}",
            "Content-Type": "application/json"
        }


# ========== 使用示例 ==========
class TestWithTokenManager:
    """使用Token管理器的接口测试"""

    BASE_URL = "https://api.example.com"

    @classmethod
    def setup_class(cls):
        cls.token_mgr = TokenManager(
            base_url=cls.BASE_URL,
            username="testuser",
            password="Test@1234"
        )

    def test_api_call_1(self):
        resp = requests.get(
            f"{self.BASE_URL}/users/me",
            headers=self.token_mgr.auth_headers  # 自动携带Token
        )
        assert resp.status_code == 200

    def test_api_call_2(self):
        resp = requests.get(
            f"{self.BASE_URL}/orders",
            headers=self.token_mgr.auth_headers  # Token过期会自动刷新
        )
        assert resp.status_code == 200
```

### 5.3 集成pytest fixture的Token管理

```python
# 文件: conftest.py

import pytest
import requests
import time


class TokenManager:
    """Token管理器（精简版）"""

    def __init__(self, base_url, username, password):
        self.base_url = base_url
        self._cache = {}  # 缓存不同用户的Token

    def _login(self, username, password):
        resp = requests.post(
            f"{self.base_url}/auth/login",
            json={"username": username, "password": password}
        )
        resp.raise_for_status()
        data = resp.json()["data"]
        return {
            "token": data["token"],
            "expire": time.time() + data.get("expires_in", 3600)
        }

    def get_token(self, username, password):
        cache_key = username
        cached = self._cache.get(cache_key)

        if cached and time.time() < cached["expire"] - 60:
            return cached["token"]

        info = self._login(username, password)
        self._cache[cache_key] = info
        return info["token"]

    def get_headers(self, username, password):
        token = self.get_token(username, password)
        return {"Authorization": f"Bearer {token}"}


@pytest.fixture(scope="session")
def token_manager(base_url):
    """全局Token管理器"""
    return TokenManager(base_url)


@pytest.fixture
def user_headers(token_manager):
    """普通用户的认证头"""
    return token_manager.get_headers("testuser", "Test@1234")


@pytest.fixture
def admin_headers(token_manager):
    """管理员的认证头"""
    return token_manager.get_headers("admin", "Admin@1234")


# ========== 测试文件中使用 ==========
# def test_user_api(self, user_headers):
#     resp = requests.get(f"{BASE_URL}/profile", headers=user_headers)
#
# def test_admin_api(self, admin_headers):
#     resp = requests.get(f"{BASE_URL}/admin/users", headers=admin_headers)
```

### 5.4 JWT Token解析与验证

```python
import base64
import json
import time


def decode_jwt_payload(token: str) -> dict:
    """
    解析JWT的Payload部分（不验证签名，仅用于测试调试）

    JWT格式: header.payload.signature
    """
    # 去掉Bearer前缀
    if token.startswith("Bearer "):
        token = token[7:]

    # 分割Token
    parts = token.split(".")
    if len(parts) != 3:
        raise ValueError("无效的JWT格式")

    # 解码Payload（第二段）
    payload_b64 = parts[1]
    # 补齐Base64的padding
    padding = 4 - len(payload_b64) % 4
    if padding != 4:
        payload_b64 += "=" * padding

    payload_bytes = base64.urlsafe_b64decode(payload_b64)
    return json.loads(payload_bytes)


# ========== 使用示例 ==========
class TestJWTToken:
    """JWT Token相关测试"""

    def test_token_contains_correct_claims(self, admin_token):
        """验证Token中包含正确的声明"""
        payload = decode_jwt_payload(admin_token)

        assert "sub" in payload, "Token应包含sub(用户标识)"
        assert "exp" in payload, "Token应包含exp(过期时间)"
        assert "iat" in payload, "Token应包含iat(签发时间)"
        assert payload["exp"] > time.time(), "Token不应已过期"

    def test_token_role_is_admin(self, admin_token):
        """验证管理员Token的角色"""
        payload = decode_jwt_payload(admin_token)
        assert payload.get("role") == "admin"

    def test_different_users_get_different_tokens(self, user_headers, admin_headers):
        """不同用户应获取不同的Token"""
        user_token = user_headers["Authorization"].split(" ")[1]
        admin_token = admin_headers["Authorization"].split(" ")[1]

        user_payload = decode_jwt_payload(user_token)
        admin_payload = decode_jwt_payload(admin_token)

        assert user_payload["sub"] != admin_payload["sub"]
```

---

## 六、数据依赖管理

接口测试中除了Token依赖，还存在各种数据依赖关系，如创建的数据需要被后续测试使用或清理。

### 6.1 测试数据的生命周期

```
测试数据的典型生命周期：

准备阶段（Setup）     执行阶段（Test）     清理阶段（Teardown）
      │                    │                     │
  创建测试用户 ──────→ 使用用户下单 ──────→ 删除测试用户
  初始化商品   ──────→ 查询商品详情 ──────→ 恢复商品状态
  生成测试Token ─────→ 调用业务接口  ─────→ 注销Token
      │                    │                     │
      └─── 前置数据 ────→  └─── 测试验证 ────→  └─── 数据清理
```

### 6.2 pytest fixture实现数据依赖

```python
# 文件: conftest.py

import pytest
import requests
import uuid


@pytest.fixture
def test_user(base_url, admin_headers):
    """
    创建一个测试用户，测试结束后自动删除。
    使用uuid确保用户名唯一。
    """
    username = f"testuser_{uuid.uuid4().hex[:8]}"
    password = "Test@1234"
    user_data = {
        "username": username,
        "password": password,
        "email": f"{username}@test.com",
        "phone": "13800138000"
    }

    # 创建用户
    resp = requests.post(
        f"{base_url}/users",
        headers=admin_headers,
        json=user_data
    )
    assert resp.status_code == 201, f"创建测试用户失败: {resp.text}"
    user = resp.json()["data"]
    user["password"] = password  # 保存密码方便后续登录

    yield user  # 提供给测试使用

    # 清理：删除用户
    requests.delete(
        f"{base_url}/users/{user['id']}",
        headers=admin_headers
    )


@pytest.fixture
def test_products(base_url, admin_headers):
    """创建一批测试商品"""
    products = []
    for i in range(3):
        resp = requests.post(
            f"{base_url}/products",
            headers=admin_headers,
            json={
                "name": f"测试商品_{uuid.uuid4().hex[:6]}",
                "price": 99.00 + i,
                "stock": 100,
                "category": "测试分类"
            }
        )
        assert resp.status_code == 201
        products.append(resp.json()["data"])

    yield products

    # 清理
    for product in products:
        requests.delete(
            f"{base_url}/products/{product['id']}",
            headers=admin_headers
        )


@pytest.fixture
def test_order(base_url, test_user, test_products):
    """创建一个测试订单"""
    # 先用测试用户登录获取Token
    login_resp = requests.post(
        f"{base_url}/auth/login",
        json={"username": test_user["username"], "password": test_user["password"]}
    )
    token = login_resp.json()["data"]["token"]
    headers = {"Authorization": f"Bearer {token}"}

    # 创建订单
    order_resp = requests.post(
        f"{base_url}/orders",
        headers=headers,
        json={
            "product_id": test_products[0]["id"],
            "quantity": 1
        }
    )
    assert order_resp.status_code == 201
    order = order_resp.json()["data"]

    yield {"order": order, "headers": headers, "user": test_user}

    # 清理订单
    requests.delete(
        f"{base_url}/orders/{order['order_id']}",
        headers=headers
    )
```

```python
# 文件: tests/test_data_dependency.py

class TestOrderWithDependencies:
    """展示数据依赖管理的测试用例"""

    def test_create_order_success(self, test_order):
        """验证订单创建成功 - test_order fixture已处理所有依赖"""
        assert test_order["order"]["status"] == "待支付"
        assert test_order["order"]["order_id"] is not None

    def test_pay_order(self, base_url, test_order):
        """支付订单 - 依赖test_order fixture"""
        order_id = test_order["order"]["order_id"]
        headers = test_order["headers"]

        resp = requests.post(
            f"{base_url}/orders/{order_id}/pay",
            headers=headers,
            json={"payment_method": "balance"}
        )
        assert resp.status_code == 200

    def test_user_can_query_own_orders(self, base_url, test_order):
        """查询用户自己的订单"""
        headers = test_order["headers"]

        resp = requests.get(
            f"{base_url}/orders",
            headers=headers,
            params={"page": 1, "page_size": 10}
        )
        assert resp.status_code == 200
        orders = resp.json()["data"]["list"]
        assert len(orders) >= 1

    def test_multiple_users_isolation(self, base_url, admin_headers):
        """
        验证不同用户的数据隔离。
        每个用户有自己的fixture，数据互不影响。
        """
        # user1及其订单
        # user2及其订单
        # 验证user1看不到user2的订单
        pass
```

### 6.3 数据工厂模式

对于需要大量测试数据的场景，使用工厂模式批量生成。

```python
import uuid
import requests
from dataclasses import dataclass, field
from typing import List, Dict


@dataclass
class TestDataFactory:
    """
    测试数据工厂

    用于批量创建和管理测试数据，支持统一清理。
    """
    base_url: str
    auth_headers: dict
    _created_items: Dict[str, list] = field(default_factory=lambda: {
        "users": [],
        "products": [],
        "orders": []
    })

    def _request(self, method, path, **kwargs):
        url = f"{self.base_url}{path}"
        resp = getattr(requests, method)(url, headers=self.auth_headers, **kwargs)
        return resp

    # ========== 创建方法 ==========

    def create_user(self, username=None, **extra) -> dict:
        """创建用户并记录"""
        username = username or f"user_{uuid.uuid4().hex[:8]}"
        data = {
            "username": username,
            "password": "Test@1234",
            "email": f"{username}@test.com",
            **extra
        }
        resp = self._request("post", "/users", json=data)
        assert resp.status_code == 201, f"创建用户失败: {resp.text}"
        user = resp.json()["data"]
        self._created_items["users"].append(user["id"])
        return user

    def create_product(self, name=None, price=99.00, stock=100, **extra) -> dict:
        """创建商品并记录"""
        name = name or f"product_{uuid.uuid4().hex[:6]}"
        data = {"name": name, "price": price, "stock": stock, **extra}
        resp = self._request("post", "/products", json=data)
        assert resp.status_code == 201
        product = resp.json()["data"]
        self._created_items["products"].append(product["id"])
        return product

    def create_order(self, product_id: int, quantity: int = 1, **extra) -> dict:
        """创建订单并记录"""
        data = {"product_id": product_id, "quantity": quantity, **extra}
        resp = self._request("post", "/orders", json=data)
        assert resp.status_code == 201
        order = resp.json()["data"]
        self._created_items["orders"].append(order["order_id"])
        return order

    # ========== 批量创建 ==========

    def create_users_batch(self, count: int) -> List[dict]:
        """批量创建用户"""
        return [self.create_user() for _ in range(count)]

    def create_products_batch(self, count: int) -> List[dict]:
        """批量创建商品"""
        return [self.create_product() for _ in range(count)]

    # ========== 清理方法 ==========

    def cleanup(self):
        """清理所有创建的测试数据"""
        for order_id in reversed(self._created_items["orders"]):
            self._request("delete", f"/orders/{order_id}")
        for product_id in reversed(self._created_items["products"]):
            self._request("delete", f"/products/{product_id}")
        for user_id in reversed(self._created_items["users"]):
            self._request("delete", f"/users/{user_id}")

        self._created_items = {"users": [], "products": [], "orders": []}


# ========== pytest fixture集成 ==========
@pytest.fixture
def factory(base_url, admin_headers):
    """数据工厂fixture"""
    f = TestDataFactory(base_url=base_url, auth_headers=admin_headers)
    yield f
    f.cleanup()  # 测试结束后自动清理


# ========== 测试中使用 ==========
class TestWithFactory:

    def test_batch_order_creation(self, factory):
        """批量创建订单"""
        products = factory.create_products_batch(3)
        orders = []
        for product in products:
            order = factory.create_order(product_id=product["id"], quantity=2)
            orders.append(order)

        assert len(orders) == 3
        for order in orders:
            assert order["status"] == "待支付"

    def test_user_purchase_flow(self, factory, base_url):
        """用户购买流程"""
        user = factory.create_user()
        product = factory.create_product(price=199.00, stock=50)
        order = factory.create_order(product_id=product["id"], quantity=2)

        assert order["total"] == 398.00
        # factory会自动清理所有数据
```

### 6.4 接口依赖链的封装

将完整的业务流程封装为可复用的链式调用。

```python
import requests
from typing import Optional


class APIChain:
    """
    接口依赖链

    将多个有依赖关系的接口调用封装为一条链，
    上一步的输出自动成为下一步的输入。
    """

    def __init__(self, base_url: str):
        self.base_url = base_url
        self.session = requests.Session()
        self._results = {}   # 存储每一步的结果
        self._token = None

    def login(self, username: str, password: str) -> "APIChain":
        """步骤：登录"""
        resp = self.session.post(
            f"{self.base_url}/auth/login",
            json={"username": username, "password": password}
        )
        assert resp.status_code == 200, f"登录失败: {resp.text}"

        data = resp.json()["data"]
        self._token = data["token"]
        self.session.headers["Authorization"] = f"Bearer {self._token}"
        self._results["login"] = data
        return self  # 返回self支持链式调用

    def get_product(self, product_id: int) -> "APIChain":
        """步骤：获取商品"""
        resp = self.session.get(f"{self.base_url}/products/{product_id}")
        assert resp.status_code == 200
        self._results["product"] = resp.json()["data"]
        return self

    def create_order(self, quantity: int = 1) -> "APIChain":
        """步骤：创建订单（依赖get_product）"""
        product = self._results.get("product")
        assert product is not None, "请先调用get_product"

        resp = self.session.post(
            f"{self.base_url}/orders",
            json={
                "product_id": product["id"],
                "quantity": quantity,
                "price": product["price"]
            }
        )
        assert resp.status_code == 201
        self._results["order"] = resp.json()["data"]
        return self

    def pay_order(self, method: str = "balance") -> "APIChain":
        """步骤：支付订单（依赖create_order）"""
        order = self._results.get("order")
        assert order is not None, "请先调用create_order"

        resp = self.session.post(
            f"{self.base_url}/orders/{order['order_id']}/pay",
            json={"payment_method": method}
        )
        assert resp.status_code == 200
        self._results["payment"] = resp.json()["data"]
        return self

    def get_order_detail(self) -> "APIChain":
        """步骤：查询订单详情（依赖create_order）"""
        order = self._results.get("order")
        assert order is not None, "请先调用create_order"

        resp = self.session.get(
            f"{self.base_url}/orders/{order['order_id']}"
        )
        assert resp.status_code == 200
        self._results["order_detail"] = resp.json()["data"]
        return self

    def result(self, step: str = None):
        """获取结果"""
        if step:
            return self._results.get(step)
        return self._results

    def close(self):
        """关闭会话"""
        self.session.close()


# ========== 使用示例 ==========
class TestAPIChain:

    def test_complete_purchase_flow(self):
        """完整的购买流程 - 链式调用"""
        chain = APIChain("https://api.example.com")

        try:
            # 一行代码完成整个流程
            chain.login("testuser", "Test@1234") \
                 .get_product(100) \
                 .create_order(quantity=2) \
                 .pay_order(method="balance") \
                 .get_order_detail()

            # 验证最终结果
            detail = chain.result("order_detail")
            assert detail["status"] == "已支付"
            assert detail["payment"]["method"] == "balance"

            order = chain.result("order")
            assert order["quantity"] == 2

        finally:
            chain.close()

    def test_order_then_cancel(self):
        """下单后取消"""
        chain = APIChain("https://api.example.com")

        try:
            chain.login("testuser", "Test@1234") \
                 .get_product(100) \
                 .create_order(quantity=1)

            order_id = chain.result("order")["order_id"]
            chain.session.post(
                f"{chain.base_url}/orders/{order_id}/cancel",
                json={"reason": "不想买了"}
            )

            chain.get_order_detail()
            assert chain.result("order_detail")["status"] == "已取消"

        finally:
            chain.close()
```

---

## 七、综合实战：Mock + 依赖管理 + Token管理

将前面所学整合到一个完整的测试框架中。

```python
# 文件: tests/test_full_framework.py

import pytest
import responses
import requests
import time
from unittest.mock import patch, MagicMock


# ============================================================
# 被测试的业务代码
# ============================================================

class APIClient:
    """API客户端 - 被测试的类"""

    def __init__(self, base_url):
        self.base_url = base_url
        self.session = requests.Session()
        self._token = None

    def login(self, username, password):
        resp = self.session.post(
            f"{self.base_url}/auth/login",
            json={"username": username, "password": password}
        )
        resp.raise_for_status()
        data = resp.json()["data"]
        self._token = data["token"]
        self.session.headers["Authorization"] = f"Bearer {self._token}"
        return data

    def get_product(self, product_id):
        resp = self.session.get(f"{self.base_url}/products/{product_id}")
        resp.raise_for_status()
        return resp.json()["data"]

    def create_order(self, product_id, quantity):
        resp = self.session.post(
            f"{self.base_url}/orders",
            json={"product_id": product_id, "quantity": quantity}
        )
        resp.raise_for_status()
        return resp.json()["data"]

    def pay_order(self, order_id, amount):
        resp = self.session.post(
            f"{self.base_url}/orders/{order_id}/pay",
            json={"order_id": order_id, "amount": amount}
        )
        resp.raise_for_status()
        return resp.json()["data"]


# ============================================================
# Mock测试
# ============================================================

class TestAPIClientWithMock:
    """使用responses库Mock的API客户端测试"""

    BASE_URL = "https://api.example.com"

    def setup_method(self):
        self.client = APIClient(self.BASE_URL)

    @responses.activate
    def test_login_success(self):
        """测试登录成功"""
        responses.add(
            method=responses.POST,
            url=f"{self.BASE_URL}/auth/login",
            json={
                "code": 0,
                "data": {"token": "test-token-abc", "expires_in": 3600}
            },
            status=200
        )

        result = self.client.login("testuser", "Test@1234")
        assert result["token"] == "test-token-abc"
        assert self.client._token == "test-token-abc"

    @responses.activate
    def test_login_failure(self):
        """测试登录失败"""
        responses.add(
            method=responses.POST,
            url=f"{self.BASE_URL}/auth/login",
            json={"code": 1001, "msg": "用户名或密码错误"},
            status=401
        )

        with pytest.raises(requests.HTTPError):
            self.client.login("wrong", "wrong")

    @responses.activate
    def test_full_flow_with_mock(self):
        """完整流程Mock测试：登录 → 查询商品 → 下单 → 支付"""

        # Mock登录接口
        responses.add(
            method=responses.POST,
            url=f"{self.BASE_URL}/auth/login",
            json={
                "code": 0,
                "data": {"token": "mock-token", "expires_in": 3600}
            },
            status=200
        )

        # Mock查询商品接口
        responses.add(
            method=responses.GET,
            url=f"{self.BASE_URL}/products/100",
            json={
                "code": 0,
                "data": {"id": 100, "name": "测试商品", "price": 99.00, "stock": 50}
            },
            status=200
        )

        # Mock创建订单接口
        responses.add(
            method=responses.POST,
            url=f"{self.BASE_URL}/orders",
            json={
                "code": 0,
                "data": {
                    "order_id": "ORD-MOCK-001",
                    "total": 198.00,
                    "status": "待支付"
                }
            },
            status=201
        )

        # Mock支付接口
        responses.add(
            method=responses.POST,
            url=f"{self.BASE_URL}/orders/ORD-MOCK-001/pay",
            json={
                "code": 0,
                "data": {"pay_status": "success", "transaction_id": "TXN-001"}
            },
            status=200
        )

        # 执行完整流程
        login_data = self.client.login("testuser", "Test@1234")
        assert login_data["token"] == "mock-token"

        product = self.client.get_product(100)
        assert product["price"] == 99.00

        order = self.client.create_order(product_id=100, quantity=2)
        assert order["order_id"] == "ORD-MOCK-001"
        assert order["total"] == 198.00

        payment = self.client.pay_order("ORD-MOCK-001", 198.00)
        assert payment["pay_status"] == "success"

        # 验证所有Mock都被调用
        assert len(responses.calls) == 4
        # 验证Token在后续请求中被正确携带
        assert "Bearer mock-token" in responses.calls[1].request.headers["Authorization"]


# ============================================================
# 使用patch的测试
# ============================================================

class TestAPIClientWithPatch:
    """使用unittest.mock.patch的API客户端测试"""

    def setup_method(self):
        self.client = APIClient("https://api.example.com")

    @patch("requests.Session.post")
    def test_login_with_patch(self, mock_post):
        """使用patch Mock登录"""
        mock_response = MagicMock()
        mock_response.status_code = 200
        mock_response.raise_for_status = MagicMock()
        mock_response.json.return_value = {
            "code": 0,
            "data": {"token": "patch-token", "expires_in": 3600}
        }
        mock_post.return_value = mock_response

        result = self.client.login("testuser", "Test@1234")

        assert result["token"] == "patch-token"
        mock_post.assert_called_once_with(
            "https://api.example.com/auth/login",
            json={"username": "testuser", "password": "Test@1234"}
        )

    @patch("requests.Session.get")
    def test_get_product_with_patch(self, mock_get):
        """使用patch Mock获取商品"""
        mock_response = MagicMock()
        mock_response.status_code = 200
        mock_response.raise_for_status = MagicMock()
        mock_response.json.return_value = {
            "code": 0,
            "data": {"id": 1, "name": "Mock商品", "price": 50.0}
        }
        mock_get.return_value = mock_response

        product = self.client.get_product(1)

        assert product["name"] == "Mock商品"
        assert product["price"] == 50.0
```

---

## 八、最佳实践与常见问题

### 8.1 Mock的最佳实践

| 实践 | 说明 |
|------|------|
| Mock边界，不Mock内部逻辑 | Mock外部API调用，但不Mock被测函数的内部逻辑 |
| 验证调用参数 | 不只验证返回值，还要验证传给Mock的参数是否正确 |
| Mock异常场景 | 正常流程和异常流程都要测试（超时、500、401等） |
| 使用responses替代patch | 对HTTP请求的Mock，responses比patch更简洁 |
| fixture管理生命周期 | 用fixture管理Token、测试数据的创建和清理 |
| 避免过度Mock | 过度Mock会导致测试与真实行为脱节 |

### 8.2 常见问题排查

**问题1：patch后没生效**

```python
# 错误：patch的路径是定义处，而非使用处
@patch("utils.http_helper.send_request")  # 错！

# 正确：patch的路径是使用处
@patch("service.order_service.send_request")  # 对！
```

**问题2：responses未生效**

```python
# 确保装饰器正确
@responses.activate  # 必须有这个装饰器
def test_something():
    responses.add(...)
    # ...
```

**问题3：fixture作用域错误**

```python
# Token等全局资源用session级别
@pytest.fixture(scope="session")
def token():
    ...  # 整个测试会话只执行一次

# 每个测试需要独立数据的用function级别（默认）
@pytest.fixture  # scope="function"
def test_data():
    ...  # 每个测试都执行
```

**问题4：测试间数据污染**

```python
# 错误：在测试间共享可变数据
shared_data = {"counter": 0}

# 正确：每个测试使用独立的fixture
@pytest.fixture
def fresh_data():
    return {"counter": 0}
```

### 8.3 技术选型建议

| 场景 | 推荐方案 | 原因 |
|------|----------|------|
| Mock单个函数调用 | `unittest.mock.patch` | 标准库，无需安装 |
| Mock HTTP请求 | `responses` | 专为requests设计，语法简洁 |
| 接口依赖管理 | `pytest fixture` | 依赖关系清晰，自动管理生命周期 |
| Token管理 | 封装TokenManager类 | 自动刷新，多用户支持 |
| 测试数据管理 | 数据工厂 + fixture cleanup | 隔离性好，自动清理 |

---

## 总结

Mock与依赖管理是接口测试从"能跑"到"跑得稳"的关键技术：

- **Mock**解决的是外部依赖问题，让测试不依赖第三方服务
- **依赖管理**解决的是接口间数据流转问题，保证测试流程的连贯性
- **Token管理**是依赖管理中最常见的场景，直接影响测试的可执行性
- **数据管理**保证测试数据的隔离性和可清理性

核心原则：**Mock外部边界，管理内部依赖，自动清理数据**。
