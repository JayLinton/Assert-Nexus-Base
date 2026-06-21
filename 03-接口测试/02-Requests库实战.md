# Python Requests 库实战

> 本文面向具备基础 Python 知识的测试工程师，系统讲解 Requests 库在接口测试中的实际应用。从安装配置到高级用法，再到封装通用 API 客户端类，帮助你快速上手接口自动化测试。

---

## 一、Requests 库简介

Requests 是 Python 中最流行的 HTTP 客户端库，由 Kenneth Reitz 于 2011 年创建。它的设计哲学是 **"HTTP for Humans"**——让 HTTP 请求变得简单、优雅、人性化。

在接口测试领域，Requests 几乎是事实上的标准工具。相比 Python 内置的 `urllib`，它具有以下优势：

- API 简洁直观，代码可读性强
- 自动处理编码、重定向、Cookie
- 原生支持 JSON、文件上传、会话管理
- 社区活跃，文档完善

---

## 二、安装与配置

### 2.1 安装

```bash
pip install requests
```

指定版本安装：

```bash
pip install requests==2.31.0
```

验证安装：

```python
import requests
print(requests.__version__)  # 输出版本号，如 2.31.0
```

### 2.2 推荐的辅助库

在实际接口测试中，通常还会配合以下库使用：

```bash
pip install requests-toolbelt   # 高级文件上传
pip install jsonschema          # JSON Schema 校验
pip install allure-pytest       # 测试报告
```

---

## 三、发起 HTTP 请求

Requests 为每种 HTTP 方法提供了对应的函数。所有请求函数的返回值都是一个 `Response` 对象。

### 3.1 GET 请求

GET 是最常见的请求方法，用于获取资源。

**基本用法：**

```python
import requests

response = requests.get("https://httpbin.org/get")
print(response.status_code)  # 200
print(response.text)         # 响应体文本
```

**带查询参数：**

```python
# 方式一：直接拼接 URL
response = requests.get("https://httpbin.org/get?name=tom&age=25")

# 方式二：使用 params 参数（推荐）
params = {
    "name": "tom",
    "age": 25,
    "tags": ["python", "testing"]  # 会自动编码为 tags=python&tags=testing
}
response = requests.get("https://httpbin.org/get", params=params)
print(response.url)  # 查看实际请求的 URL
```

**带请求头：**

```python
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)",
    "Accept": "application/json",
    "X-Custom-Header": "test-value"
}
response = requests.get("https://httpbin.org/get", headers=headers)
```

### 3.2 POST 请求

POST 用于提交数据，是接口测试中使用频率最高的方法。

**发送表单数据（Content-Type: application/x-www-form-urlencoded）：**

```python
data = {
    "username": "admin",
    "password": "123456"
}
response = requests.post("https://httpbin.org/post", data=data)
print(response.json())
```

**发送 JSON 数据（Content-Type: application/json）：**

```python
json_data = {
    "name": "张三",
    "age": 30,
    "skills": ["Python", "Java"]
}
response = requests.post("https://httpbin.org/post", json=json_data)
print(response.json())
```

**data 与 json 的区别：**

| 参数 | Content-Type | 数据格式 | 使用场景 |
|------|-------------|----------|----------|
| `data` | application/x-www-form-urlencoded 或 multipart/form-data | 表单键值对 | 传统表单提交 |
| `json` | application/json | JSON 字符串 | RESTful API |

```python
# 关键区别示例
import requests

# 使用 data，手动序列化 JSON（不推荐）
import json
response1 = requests.post(
    "https://httpbin.org/post",
    data=json.dumps({"key": "value"}),
    headers={"Content-Type": "application/json"}
)

# 使用 json，自动序列化（推荐）
response2 = requests.post(
    "https://httpbin.org/post",
    json={"key": "value"}
)
```

### 3.3 PUT 请求

PUT 用于更新资源（全量替换）。

```python
data = {
    "name": "李四",
    "age": 28
}
response = requests.put("https://httpbin.org/put", json=data)
print(response.status_code)
print(response.json())
```

### 3.4 DELETE 请求

DELETE 用于删除资源。

```python
response = requests.delete("https://httpbin.org/delete")
print(response.status_code)

# 带参数的 DELETE
response = requests.delete(
    "https://httpbin.org/delete",
    json={"id": 123}
)
```

### 3.5 PATCH 请求

PATCH 用于部分更新资源。

```python
# 只更新 age 字段
data = {"age": 35}
response = requests.patch("https://httpbin.org/patch", json=data)
```

### 3.6 HEAD 和 OPTIONS

```python
# HEAD：只获取响应头，不返回响应体（常用于检查资源是否存在）
response = requests.head("https://httpbin.org/get")
print(response.headers)

# OPTIONS：获取服务器支持的 HTTP 方法
response = requests.options("https://httpbin.org/get")
print(response.headers.get("Allow"))
```

---

## 四、请求参数详解

### 4.1 params — 查询参数

```python
params = {
    "page": 1,
    "size": 10,
    "keyword": "接口测试"
}
response = requests.get("https://httpbin.org/get", params=params)
# 实际 URL: https://httpbin.org/get?page=1&size=10&keyword=%E6%8E%A5%E5%8F%A3%E6%B5%8B%E8%AF%95
```

### 4.2 data — 表单数据

```python
# 表单数据
data = {"key1": "value1", "key2": "value2"}
response = requests.post("https://httpbin.org/post", data=data)

# 字符串形式的 data
response = requests.post(
    "https://httpbin.org/post",
    data="raw string data",
    headers={"Content-Type": "text/plain"}
)
```

### 4.3 json — JSON 数据

```python
json_data = {
    "user": {
        "name": "王五",
        "email": "wangwu@example.com",
        "address": {
            "city": "北京",
            "district": "朝阳区"
        }
    }
}
response = requests.post("https://httpbin.org/post", json=json_data)
```

### 4.4 files — 文件上传

**上传单个文件：**

```python
# 上传本地文件
with open("report.pdf", "rb") as f:
    response = requests.post(
        "https://httpbin.org/post",
        files={"file": f}
    )
```

**上传多个文件：**

```python
files = [
    ("files", ("file1.txt", open("file1.txt", "rb"), "text/plain")),
    ("files", ("file2.png", open("file2.png", "rb"), "image/png")),
]
response = requests.post("https://httpbin.org/post", files=files)
```

**文件与表单数据一起上传：**

```python
data = {"description": "测试文件"}
files = {"file": ("test.txt", open("test.txt", "rb"), "text/plain")}
response = requests.post(
    "https://httpbin.org/post",
    data=data,
    files=files
)
```

---

## 五、请求头设置

### 5.1 默认请求头

```python
import requests

# 查看 Requests 默认的请求头
r = requests.get("https://httpbin.org/get")
print(r.json()["headers"])
```

### 5.2 自定义请求头

```python
headers = {
    "User-Agent": "MyTestClient/1.0",
    "Accept": "application/json",
    "Accept-Language": "zh-CN,zh;q=0.9",
    "Authorization": "Bearer eyJhbGciOiJIUzI1NiJ9...",
    "X-Request-ID": "abc-123-def"
}
response = requests.get("https://httpbin.org/get", headers=headers)
```

### 5.3 使用 Session 设置全局请求头

```python
session = requests.Session()
session.headers.update({
    "User-Agent": "MyTestClient/1.0",
    "Accept": "application/json"
})
# 后续所有请求都会带上这些请求头
response = session.get("https://httpbin.org/get")
```

---

## 六、Cookie 处理

### 6.1 发送 Cookie

```python
# 方式一：通过 headers 发送
headers = {"Cookie": "session_id=abc123; token=xyz789"}
response = requests.get("https://httpbin.org/get", headers=headers)

# 方式二：通过 cookies 参数发送（推荐）
cookies = {
    "session_id": "abc123",
    "token": "xyz789"
}
response = requests.get("https://httpbin.org/get", cookies=cookies)
```

### 6.2 获取响应中的 Cookie

```python
response = requests.get("https://httpbin.org/cookies/set/session_id/abc123")

# 获取所有 Cookie
print(response.cookies)
# <Cookies[session_id='abc123']>

# 获取特定 Cookie
print(response.cookies.get("session_id"))  # abc123

# 转为字典
print(dict(response.cookies))
```

### 6.3 Cookie 的域名和路径

```python
from http.cookiejar import Cookie

response = requests.get("https://httpbin.org/cookies/set/token/abc")

for cookie in response.cookies:
    print(f"名称: {cookie.name}")
    print(f"值: {cookie.value}")
    print(f"域名: {cookie.domain}")
    print(f"路径: {cookie.path}")
    print(f"过期时间: {cookie.expires}")
```

---

## 七、Session 会话管理

Session 对象是接口测试中最核心的工具之一。它能够在多个请求之间自动维持 Cookie、请求头等状态，模拟浏览器的会话行为。

### 7.1 为什么需要 Session

```python
# 不使用 Session —— Cookie 不会自动传递
import requests

# 第一步：登录
login_resp = requests.post("https://httpbin.org/post", json={
    "username": "admin",
    "password": "123456"
})
# 服务器返回的 Cookie 存储在 login_resp.cookies 中

# 第二步：访问需要登录的接口 —— Cookie 丢失了！
profile_resp = requests.get("https://httpbin.org/get")
# 这里不会携带登录时获得的 Cookie
```

```python
# 使用 Session —— Cookie 自动维持
session = requests.Session()

# 第一步：登录，Cookie 自动保存到 session 中
login_resp = session.post("https://httpbin.org/post", json={
    "username": "admin",
    "password": "123456"
})

# 第二步：自动携带 Cookie
profile_resp = session.get("https://httpbin.org/get")
```

### 7.2 Session 高级配置

```python
session = requests.Session()

# 设置全局请求头
session.headers.update({
    "User-Agent": "MyTestClient/1.0",
    "Accept": "application/json"
})

# 设置全局认证
session.auth = ("username", "password")

# 设置全局超时（需配合适配器使用，见下文）
# 注意：Session 本身不支持 timeout 全局设置

# 发起请求
response = session.get("https://httpbin.org/get")
```

### 7.3 Session 与适配器（Adapter）

```python
from requests.adapters import HTTPAdapter

session = requests.Session()

# 创建适配器，设置重试策略
adapter = HTTPAdapter(
    max_retries=3,           # 最大重试次数
    pool_connections=10,     # 连接池大小
    pool_maxsize=10          # 最大连接数
)

# 为 HTTP 和 HTTPS 分别挂载适配器
session.mount("http://", adapter)
session.mount("https://", adapter)

response = session.get("https://httpbin.org/get")
```

### 7.4 使用 urllib3 Retry 实现精细重试

```python
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

retry_strategy = Retry(
    total=3,                    # 总重试次数
    backoff_factor=1,           # 重试间隔因子（1s, 2s, 4s...）
    status_forcelist=[429, 500, 502, 503, 504],  # 遇到这些状态码才重试
    allowed_methods=["HEAD", "GET", "OPTIONS", "POST"],  # 允许重试的方法
    raise_on_status=False       # 不在重试耗尽时抛出异常
)

adapter = HTTPAdapter(max_retries=retry_strategy)

session = requests.Session()
session.mount("http://", adapter)
session.mount("https://", adapter)

response = session.get("https://httpbin.org/status/500")
```

---

## 八、响应处理

### 8.1 响应对象属性总览

```python
response = requests.get("https://httpbin.org/get")

# 状态码
print(response.status_code)    # 200
print(response.ok)             # True（状态码 < 400 为 True）
print(response.reason)         # "OK"

# 响应头
print(response.headers)                # 完整响应头
print(response.headers["Content-Type"]) # 特定头信息
print(response.headers.get("X-Request-Id", "N/A"))

# 响应体
print(response.text)           # 字符串形式（自动解码）
print(response.content)        # 字节形式（二进制数据）
print(response.json())         # 解析为 Python 字典/列表

# 编码
print(response.encoding)       # 响应编码
response.encoding = "utf-8"    # 手动指定编码

# URL 信息
print(response.url)            # 最终请求的 URL（含重定向）
print(response.history)        # 重定向历史
print(response.elapsed)        # 请求耗时
print(response.request)        # 原始请求对象
```

### 8.2 status_code — 状态码判断

```python
response = requests.get("https://httpbin.org/get")

# 方式一：直接比较
if response.status_code == 200:
    print("请求成功")

# 方式二：使用 ok 属性（推荐）
if response.ok:
    print("请求成功")
else:
    print(f"请求失败: {response.status_code} {response.reason}")

# 方式三：raise_for_status() 抛出异常
try:
    response.raise_for_status()
except requests.exceptions.HTTPError as e:
    print(f"HTTP 错误: {e}")
```

**常见状态码速查：**

| 状态码 | 含义 | 说明 |
|--------|------|------|
| 200 | OK | 请求成功 |
| 201 | Created | 资源创建成功 |
| 204 | No Content | 成功但无返回体 |
| 301 | Moved Permanently | 永久重定向 |
| 302 | Found | 临时重定向 |
| 400 | Bad Request | 请求参数错误 |
| 401 | Unauthorized | 未认证 |
| 403 | Forbidden | 无权限 |
| 404 | Not Found | 资源不存在 |
| 405 | Method Not Allowed | HTTP 方法不允许 |
| 422 | Unprocessable Entity | 参数校验失败 |
| 429 | Too Many Requests | 请求频率过高 |
| 500 | Internal Server Error | 服务器内部错误 |
| 502 | Bad Gateway | 网关错误 |
| 503 | Service Unavailable | 服务不可用 |

### 8.3 headers — 响应头处理

```python
response = requests.get("https://httpbin.org/get")

# 响应头是大小写不敏感的字典
content_type = response.headers.get("Content-Type")
rate_limit = response.headers.get("X-Rate-Limit-Remaining", "未知")

# 遍历所有响应头
for key, value in response.headers.items():
    print(f"{key}: {value}")
```

### 8.4 text — 文本响应

```python
response = requests.get("https://httpbin.org/encoding/utf8")

# 自动解码为字符串
print(response.text)

# 手动指定编码
response.encoding = "utf-8"
print(response.text)

# 适用于：HTML 页面、纯文本、XML 等
```

### 8.5 json — JSON 解析

```python
response = requests.get("https://httpbin.org/json")

try:
    data = response.json()
    print(data)
    print(type(data))  # <class 'dict'>

    # 访问嵌套数据
    print(data["slideshow"]["title"])
except requests.exceptions.JSONDecodeError:
    print("响应不是有效的 JSON 格式")
```

### 8.6 content — 二进制内容

```python
# 下载图片
response = requests.get("https://httpbin.org/image/png")
with open("image.png", "wb") as f:
    f.write(response.content)

# 下载文件（大文件流式下载）
response = requests.get("https://httpbin.org/image/png", stream=True)
with open("image.png", "wb") as f:
    for chunk in response.iter_content(chunk_size=8192):
        f.write(chunk)
```

### 8.7 响应时间与性能

```python
response = requests.get("https://httpbin.org/delay/1")

# 请求耗时
print(response.elapsed)                    # 0:00:01.003xxx
print(response.elapsed.total_seconds())    # 1.003
print(response.elapsed.microseconds)       # 3xxx
```

---

## 九、超时设置

**不设置超时是非常危险的**——如果服务器不响应，程序可能永远挂起。

### 9.1 基本超时

```python
# timeout 参数：连接超时 + 读取超时（秒）
response = requests.get("https://httpbin.org/delay/5", timeout=3)
# 如果 3 秒内未完成，抛出 requests.exceptions.Timeout

# 分别设置连接超时和读取超时
response = requests.get(
    "https://httpbin.org/delay/5",
    timeout=(3, 10)   # 连接超时 3 秒，读取超时 10 秒
)
```

### 9.2 超时异常处理

```python
import requests

try:
    response = requests.get("https://httpbin.org/delay/10", timeout=3)
except requests.exceptions.Timeout:
    print("请求超时")
except requests.exceptions.ConnectionError:
    print("连接错误")
except requests.exceptions.RequestException as e:
    print(f"请求异常: {e}")
```

### 9.3 所有异常类型

```python
"""
Requests 异常层次：

RequestException
├── ConnectionError    — 网络连接失败
│   └── ProxyError     — 代理连接失败
├── Timeout            — 请求超时
│   ├── ConnectTimeout — 连接超时
│   └── ReadTimeout    — 读取超时
├── URLRequired        — URL 缺失
├── TooManyRedirects   — 重定向次数过多
└── HTTPError          — HTTP 错误状态码
"""
import requests

def safe_request(method, url, **kwargs):
    """带异常处理的安全请求"""
    kwargs.setdefault("timeout", 10)
    try:
        response = requests.request(method, url, **kwargs)
        response.raise_for_status()
        return response
    except requests.exceptions.Timeout:
        print(f"[超时] {method} {url}")
        raise
    except requests.exceptions.ConnectionError:
        print(f"[连接失败] {method} {url}")
        raise
    except requests.exceptions.HTTPError as e:
        print(f"[HTTP错误] {e.response.status_code} {url}")
        raise
    except requests.exceptions.RequestException as e:
        print(f"[请求异常] {e}")
        raise
```

---

## 十、代理设置

### 10.1 基本代理

```python
proxies = {
    "http": "http://10.10.1.10:3128",
    "https": "http://10.10.1.10:1080",
}
response = requests.get("https://httpbin.org/ip", proxies=proxies)
```

### 10.2 带认证的代理

```python
proxies = {
    "http": "http://user:password@10.10.1.10:3128",
    "https": "http://user:password@10.10.1.10:1080",
}
response = requests.get("https://httpbin.org/ip", proxies=proxies)
```

### 10.3 通过环境变量设置代理

```bash
export HTTP_PROXY="http://10.10.1.10:3128"
export HTTPS_PROXY="http://10.10.1.10:1080"
```

```python
# Requests 会自动读取环境变量中的代理设置
response = requests.get("https://httpbin.org/ip")
```

### 10.4 禁用代理

```python
# 忽略环境变量中的代理
response = requests.get("https://httpbin.org/ip", proxies={"http": None, "https": None})
```

---

## 十一、SSL 验证

### 11.1 默认行为

```python
# 默认会验证 SSL 证书
response = requests.get("https://httpbin.org/get")
print(response.status_code)
```

### 11.2 禁用 SSL 验证（仅用于测试环境）

```python
# 不推荐在生产环境使用
response = requests.get("https://self-signed.example.com", verify=False)
```

**消除 InsecureRequestWarning 警告：**

```python
import urllib3
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

response = requests.get("https://self-signed.example.com", verify=False)
```

### 11.3 指定 CA 证书

```python
# 使用自定义 CA 证书
response = requests.get("https://example.com", verify="/path/to/certfile")

# 或者使用 certifi 提供的证书
import certifi
response = requests.get("https://example.com", verify=certifi.where())
```

### 11.4 客户端证书（双向 TLS）

```python
# 提供客户端证书和密钥
response = requests.get(
    "https://example.com",
    cert=("/path/client.cert", "/path/client.key")
)

# 或者合并为一个文件
response = requests.get("https://example.com", cert="/path/client.pem")
```

---

## 十二、认证方式

### 12.1 Basic 认证

```python
from requests.auth import HTTPBasicAuth

# 方式一：显式使用 HTTPBasicAuth
response = requests.get(
    "https://httpbin.org/basic-auth/admin/123456",
    auth=HTTPBasicAuth("admin", "123456")
)

# 方式二：使用元组（等价写法）
response = requests.get(
    "https://httpbin.org/basic-auth/admin/123456",
    auth=("admin", "123456")
)
```

### 12.2 Digest 认证

```python
from requests.auth import HTTPDigestAuth

response = requests.get(
    "https://httpbin.org/digest-auth/auth/admin/123456",
    auth=HTTPDigestAuth("admin", "123456")
)
```

### 12.3 Bearer Token 认证

```python
token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

# 方式一：手动设置 Authorization 头
headers = {"Authorization": f"Bearer {token}"}
response = requests.get("https://httpbin.org/get", headers=headers)

# 方式二：使用 Session 统一设置
session = requests.Session()
session.headers.update({"Authorization": f"Bearer {token}"})
response = session.get("https://httpbin.org/get")
```

### 12.4 API Key 认证

```python
# API Key 放在请求头中
headers = {"X-API-Key": "your-api-key-here"}
response = requests.get("https://httpbin.org/get", headers=headers)

# API Key 放在查询参数中
params = {"api_key": "your-api-key-here"}
response = requests.get("https://httpbin.org/get", params=params)
```

### 12.5 OAuth 1.0

```bash
pip install requests-oauthlib
```

```python
from requests_oauthlib import OAuth1

auth = OAuth1(
    client_key="your_client_key",
    client_secret="your_client_secret",
    resource_owner_key="your_resource_owner_key",
    resource_owner_secret="your_resource_owner_secret"
)
response = requests.get("https://api.example.com/resource", auth=auth)
```

---

## 十三、封装通用 APIClient 类

在实际项目中，直接使用 Requests 的原生 API 会导致大量重复代码。封装一个通用的 APIClient 类，能够统一管理请求、日志、异常处理，是接口自动化框架的基础。

### 13.1 完整实现

```python
"""
api_client.py
通用 API 客户端封装，适用于接口自动化测试
"""

import json
import time
import logging
from typing import Any, Optional, Dict, Union
from functools import wraps

import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry


def setup_logger(name: str = "APIClient", level: int = logging.DEBUG) -> logging.Logger:
    """配置日志记录器"""
    logger = logging.getLogger(name)

    if not logger.handlers:
        logger.setLevel(level)

        # 控制台处理器
        console_handler = logging.StreamHandler()
        console_handler.setLevel(logging.INFO)

        # 文件处理器
        file_handler = logging.FileHandler(
            "api_test.log", encoding="utf-8", mode="a"
        )
        file_handler.setLevel(logging.DEBUG)

        # 日志格式
        formatter = logging.Formatter(
            fmt="%(asctime)s | %(levelname)-8s | %(name)s | %(message)s",
            datefmt="%Y-%m-%d %H:%M:%S"
        )
        console_handler.setFormatter(formatter)
        file_handler.setFormatter(formatter)

        logger.addHandler(console_handler)
        logger.addHandler(file_handler)

    return logger


class APIClient:
    """
    通用 API 客户端

    功能特性：
    - 统一的请求方法封装
    - 自动日志记录（请求/响应详情）
    - 可配置的重试策略
    - 全局超时设置
    - 全局请求头管理
    - 认证信息管理
    - 响应断言辅助方法

    使用示例：
        client = APIClient(base_url="https://api.example.com")
        response = client.get("/users", params={"page": 1})
        client.assert_status(response, 200)
    """

    def __init__(
        self,
        base_url: str = "",
        headers: Optional[Dict[str, str]] = None,
        auth: Optional[tuple] = None,
        timeout: Union[int, tuple] = 30,
        max_retries: int = 3,
        verify_ssl: bool = True,
        proxies: Optional[Dict[str, str]] = None,
        log_level: int = logging.DEBUG
    ):
        """
        初始化 API 客户端

        Args:
            base_url: API 基础 URL，后续请求路径会自动拼接
            headers: 全局请求头
            auth: 认证信息，如 ("username", "password")
            timeout: 请求超时时间（秒），可以是单个值或 (连接超时, 读取超时) 元组
            max_retries: 最大重试次数
            verify_ssl: 是否验证 SSL 证书
            proxies: 代理配置
            log_level: 日志级别
        """
        self.base_url = base_url.rstrip("/")
        self.timeout = timeout
        self.verify_ssl = verify_ssl
        self.proxies = proxies
        self.logger = setup_logger(level=log_level)

        # 创建 Session
        self.session = requests.Session()

        # 设置全局请求头
        default_headers = {
            "User-Agent": "APIClient/1.0",
            "Accept": "application/json",
        }
        if headers:
            default_headers.update(headers)
        self.session.headers.update(default_headers)

        # 设置认证
        if auth:
            self.session.auth = auth

        # 设置重试策略
        retry_strategy = Retry(
            total=max_retries,
            backoff_factor=0.5,
            status_forcelist=[429, 500, 502, 503, 504],
            allowed_methods=["HEAD", "GET", "OPTIONS", "POST", "PUT", "DELETE"],
            raise_on_status=False
        )
        adapter = HTTPAdapter(
            max_retries=retry_strategy,
            pool_connections=10,
            pool_maxsize=10
        )
        self.session.mount("http://", adapter)
        self.session.mount("https://", adapter)

        self.logger.info(f"APIClient 初始化完成 | base_url={self.base_url}")

    def _build_url(self, endpoint: str) -> str:
        """拼接完整 URL"""
        if endpoint.startswith(("http://", "https://")):
            return endpoint
        return f"{self.base_url}/{endpoint.lstrip('/')}"

    def _log_request(self, method: str, url: str, **kwargs):
        """记录请求日志"""
        self.logger.info(f">>> {method} {url}")
        if "params" in kwargs:
            self.logger.debug(f"    Params: {kwargs['params']}")
        if "json" in kwargs:
            self.logger.debug(f"    JSON Body: {json.dumps(kwargs['json'], ensure_ascii=False)}")
        if "data" in kwargs:
            self.logger.debug(f"    Form Data: {kwargs['data']}")
        if "headers" in kwargs:
            self.logger.debug(f"    Extra Headers: {kwargs['headers']}")

    def _log_response(self, response: requests.Response, elapsed: float):
        """记录响应日志"""
        status = response.status_code
        level = logging.INFO if status < 400 else logging.WARNING

        self.logger.log(
            level,
            f"<<< {status} {response.reason} | {elapsed:.3f}s | {response.url}"
        )

        # 记录响应体（截断过长的内容）
        try:
            body = response.json()
            body_str = json.dumps(body, ensure_ascii=False, indent=2)
            if len(body_str) > 2000:
                body_str = body_str[:2000] + "\n... (truncated)"
            self.logger.debug(f"    Response Body:\n{body_str}")
        except (json.JSONDecodeError, ValueError):
            text = response.text[:500] if response.text else "(empty)"
            self.logger.debug(f"    Response Text: {text}")

    def request(
        self,
        method: str,
        endpoint: str,
        headers: Optional[Dict] = None,
        params: Optional[Dict] = None,
        data: Optional[Any] = None,
        json_data: Optional[Dict] = None,
        files: Optional[Any] = None,
        timeout: Optional[Union[int, tuple]] = None,
        auth: Optional[tuple] = None,
        **kwargs
    ) -> requests.Response:
        """
        发送 HTTP 请求

        Args:
            method: HTTP 方法（GET/POST/PUT/DELETE/PATCH）
            endpoint: 请求路径（相对路径或完整 URL）
            headers: 额外请求头（会合并到全局请求头）
            params: 查询参数
            data: 表单数据
            json_data: JSON 数据
            files: 文件数据
            timeout: 超时时间（覆盖全局设置）
            auth: 认证信息（覆盖全局设置）

        Returns:
            requests.Response 对象
        """
        url = self._build_url(endpoint)
        request_timeout = timeout or self.timeout

        request_kwargs = {
            "headers": headers,
            "params": params,
            "data": data,
            "json": json_data,
            "files": files,
            "timeout": request_timeout,
            "verify": self.verify_ssl,
            "proxies": self.proxies,
        }
        if auth:
            request_kwargs["auth"] = auth

        # 移除 None 值
        request_kwargs = {k: v for k, v in request_kwargs.items() if v is not None}

        self._log_request(method.upper(), url, **request_kwargs)

        start_time = time.time()
        try:
            response = self.session.request(method, url, **request_kwargs)
            elapsed = time.time() - start_time
            self._log_response(response, elapsed)
            return response
        except requests.exceptions.Timeout:
            elapsed = time.time() - start_time
            self.logger.error(f"!!! TIMEOUT | {method.upper()} {url} | {elapsed:.3f}s")
            raise
        except requests.exceptions.ConnectionError:
            self.logger.error(f"!!! CONNECTION ERROR | {method.upper()} {url}")
            raise
        except requests.exceptions.RequestException as e:
            self.logger.error(f"!!! REQUEST ERROR | {method.upper()} {url} | {e}")
            raise

    def get(self, endpoint: str, **kwargs) -> requests.Response:
        """发送 GET 请求"""
        return self.request("GET", endpoint, **kwargs)

    def post(self, endpoint: str, **kwargs) -> requests.Response:
        """发送 POST 请求"""
        return self.request("POST", endpoint, **kwargs)

    def put(self, endpoint: str, **kwargs) -> requests.Response:
        """发送 PUT 请求"""
        return self.request("PUT", endpoint, **kwargs)

    def delete(self, endpoint: str, **kwargs) -> requests.Response:
        """发送 DELETE 请求"""
        return self.request("DELETE", endpoint, **kwargs)

    def patch(self, endpoint: str, **kwargs) -> requests.Response:
        """发送 PATCH 请求"""
        return self.request("PATCH", endpoint, **kwargs)

    # ==================== 断言辅助方法 ====================

    def assert_status(self, response: requests.Response, expected: int) -> None:
        """断言状态码"""
        actual = response.status_code
        if actual != expected:
            self.logger.error(
                f"状态码断言失败: 期望 {expected}, 实际 {actual}"
            )
            raise AssertionError(
                f"Expected status {expected}, got {actual}. "
                f"URL: {response.url}"
            )
        self.logger.info(f"状态码断言通过: {actual}")

    def assert_json_field(
        self,
        response: requests.Response,
        field_path: str,
        expected_value: Any
    ) -> None:
        """
        断言 JSON 响应中的字段值

        Args:
            response: Response 对象
            field_path: 字段路径，如 "data.user.name" 或 "code"
            expected_value: 期望值
        """
        data = response.json()
        keys = field_path.split(".")
        current = data

        for key in keys:
            if isinstance(current, dict):
                current = current.get(key)
            elif isinstance(current, list) and key.isdigit():
                current = current[int(key)]
            else:
                raise AssertionError(f"字段路径不存在: {field_path}")

        if current != expected_value:
            self.logger.error(
                f"字段断言失败: {field_path} | 期望 {expected_value}, 实际 {current}"
            )
            raise AssertionError(
                f"Field '{field_path}': expected {expected_value}, got {current}"
            )
        self.logger.info(f"字段断言通过: {field_path} = {expected_value}")

    def assert_json_contains(
        self,
        response: requests.Response,
        expected_keys: list
    ) -> None:
        """断言 JSON 响应包含指定的键"""
        data = response.json()
        for key in expected_keys:
            if key not in data:
                raise AssertionError(f"响应中缺少字段: {key}")
        self.logger.info(f"字段包含断言通过: {expected_keys}")

    def assert_response_time(
        self,
        response: requests.Response,
        max_seconds: float
    ) -> None:
        """断言响应时间"""
        actual = response.elapsed.total_seconds()
        if actual > max_seconds:
            self.logger.warning(
                f"响应时间断言失败: {actual:.3f}s > {max_seconds}s"
            )
            raise AssertionError(
                f"Response time {actual:.3f}s exceeded limit {max_seconds}s"
            )
        self.logger.info(f"响应时间断言通过: {actual:.3f}s <= {max_seconds}s")

    # ==================== 工具方法 ====================

    def set_auth_token(self, token: str, scheme: str = "Bearer") -> None:
        """设置认证 Token"""
        self.session.headers["Authorization"] = f"{scheme} {token}"
        self.logger.info(f"已设置认证 Token: {scheme} ***")

    def set_header(self, key: str, value: str) -> None:
        """设置单个请求头"""
        self.session.headers[key] = value
        self.logger.debug(f"设置请求头: {key}={value}")

    def remove_header(self, key: str) -> None:
        """移除请求头"""
        self.session.headers.pop(key, None)
        self.logger.debug(f"移除请求头: {key}")

    def close(self) -> None:
        """关闭客户端，释放资源"""
        self.session.close()
        self.logger.info("APIClient 已关闭")

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.close()
        return False

    def __repr__(self):
        return f"APIClient(base_url='{self.base_url}')"
```

### 13.2 使用示例

```python
"""api_client_demo.py — APIClient 使用演示"""

from api_client import APIClient


def demo_basic_usage():
    """基本用法演示"""
    with APIClient(base_url="https://httpbin.org") as client:
        # GET 请求
        resp = client.get("/get", params={"name": "张三", "age": 25})
        client.assert_status(resp, 200)

        # POST JSON
        resp = client.post("/post", json_data={
            "username": "admin",
            "password": "123456"
        })
        client.assert_status(resp, 200)

        # PUT
        resp = client.put("/put", json_data={"name": "更新后"})
        client.assert_status(resp, 200)

        # DELETE
        resp = client.delete("/delete")
        client.assert_status(resp, 200)


def demo_auth_flow():
    """认证流程演示"""
    with APIClient(base_url="https://httpbin.org") as client:
        # 登录并获取 Token
        login_resp = client.post("/post", json_data={
            "username": "admin",
            "password": "123456"
        })
        # 模拟从响应中提取 Token
        # token = login_resp.json()["data"]["token"]
        # client.set_auth_token(token)

        # 使用 Token 访问接口
        client.set_auth_token("fake-jwt-token-here")
        resp = client.get("/get")
        client.assert_status(resp, 200)


def demo_assertions():
    """断言演示"""
    with APIClient(base_url="https://httpbin.org") as client:
        resp = client.get("/get")

        # 状态码断言
        client.assert_status(resp, 200)

        # 响应时间断言（不超过 5 秒）
        client.assert_response_time(resp, 5.0)

        # JSON 字段断言
        client.assert_json_field(resp, "url", "https://httpbin.org/get")

        # 字段包含断言
        client.assert_json_contains(resp, ["url", "headers", "args"])


def demo_custom_config():
    """自定义配置演示"""
    client = APIClient(
        base_url="https://httpbin.org",
        headers={"X-Custom-Header": "test"},
        auth=("user", "pass"),
        timeout=(5, 30),       # 连接超时 5 秒，读取超时 30 秒
        max_retries=3,
        verify_ssl=True,
        proxies=None
    )

    resp = client.get("/get")
    client.assert_status(resp, 200)
    client.close()


if __name__ == "__main__":
    demo_basic_usage()
    demo_auth_flow()
    demo_assertions()
    demo_custom_config()
```

### 13.3 运行效果

运行上述代码后，控制台输出类似：

```
2026-06-18 10:00:00 | INFO     | APIClient | APIClient 初始化完成 | base_url=https://httpbin.org
2026-06-18 10:00:00 | INFO     | APIClient | >>> GET https://httpbin.org/get
2026-06-18 10:00:00 | DEBUG    | APIClient |     Params: {'name': '张三', 'age': 25}
2026-06-18 10:00:01 | INFO     | APIClient | <<< 200 OK | 0.523s | https://httpbin.org/get
2026-06-18 10:00:01 | INFO     | APIClient | 状态码断言通过: 200
```

同时，`api_test.log` 文件中会记录完整的请求和响应详情，便于问题排查。

---

## 十四、实战技巧

### 14.1 数据驱动测试

```python
import pytest
from api_client import APIClient

# 测试数据
test_data = [
    {"username": "admin", "password": "123456", "expected_code": 200},
    {"username": "admin", "password": "wrong",  "expected_code": 401},
    {"username": "",      "password": "123456",  "expected_code": 400},
    {"username": "admin", "password": "",        "expected_code": 400},
]

@pytest.fixture
def api():
    client = APIClient(base_url="https://api.example.com")
    yield client
    client.close()

@pytest.mark.parametrize("case", test_data, ids=[
    "正确账号密码",
    "错误密码",
    "空用户名",
    "空密码"
])
def test_login(api, case):
    resp = api.post("/auth/login", json_data={
        "username": case["username"],
        "password": case["password"]
    })
    api.assert_status(resp, case["expected_code"])
```

### 14.2 接口依赖处理

```python
class TestUserManagement:
    """用户管理接口测试"""

    @pytest.fixture(autouse=True)
    def setup(self):
        self.client = APIClient(base_url="https://api.example.com")
        # 登录获取 Token
        login_resp = self.client.post("/auth/login", json_data={
            "username": "admin", "password": "123456"
        })
        token = login_resp.json()["data"]["token"]
        self.client.set_auth_token(token)
        yield
        self.client.close()

    def test_create_and_delete_user(self):
        """创建用户后删除，验证完整流程"""
        # 创建
        create_resp = self.client.post("/users", json_data={
            "name": "测试用户",
            "email": "test@example.com"
        })
        self.client.assert_status(create_resp, 201)
        user_id = create_resp.json()["data"]["id"]

        # 查询
        get_resp = self.client.get(f"/users/{user_id}")
        self.client.assert_status(get_resp, 200)
        self.client.assert_json_field(get_resp, "data.name", "测试用户")

        # 删除
        del_resp = self.client.delete(f"/users/{user_id}")
        self.client.assert_status(del_resp, 200)

        # 验证已删除
        get_resp = self.client.get(f"/users/{user_id}")
        self.client.assert_status(get_resp, 404)
```

### 14.3 与 Allure 报告集成

```python
import allure
from api_client import APIClient

@allure.feature("用户管理")
@allure.story("用户查询")
def test_get_user():
    with APIClient(base_url="https://api.example.com") as client:
        with allure.step("发送 GET 请求"):
            resp = client.get("/users/1")

        with allure.step("验证状态码"):
            client.assert_status(resp, 200)

        with allure.step("验证响应数据"):
            data = resp.json()
            assert "name" in data

        # 将响应体附加到报告
        allure.attach(
            resp.text,
            name="响应体",
            attachment_type=allure.attachment_type.JSON
        )
```

---

## 十五、常见问题与解决方案

### 15.1 编码问题

```python
# 中文乱码
response = requests.get("https://example.com")
response.encoding = "utf-8"  # 手动指定编码
print(response.text)
```

### 15.2 证书问题

```python
# 测试环境跳过 SSL 验证
import urllib3
urllib3.disable_warnings()
response = requests.get("https://internal-api.test.com", verify=False)
```

### 15.3 重定向控制

```python
# 禁止自动重定向
response = requests.get("https://httpbin.org/redirect/3", allow_redirects=False)
print(response.status_code)  # 302
print(response.headers["Location"])
```

### 15.4 大文件下载

```python
def download_file(url: str, save_path: str):
    """流式下载大文件"""
    with requests.get(url, stream=True, timeout=60) as r:
        r.raise_for_status()
        total_size = int(r.headers.get("content-length", 0))
        downloaded = 0

        with open(save_path, "wb") as f:
            for chunk in r.iter_content(chunk_size=8192):
                f.write(chunk)
                downloaded += len(chunk)
                if total_size:
                    progress = downloaded / total_size * 100
                    print(f"\r下载进度: {progress:.1f}%", end="")

    print(f"\n文件已保存到: {save_path}")
```

---

## 十六、总结

| 场景 | 推荐方案 |
|------|---------|
| 简单请求 | `requests.get/post` 直接调用 |
| 需要维持登录状态 | `requests.Session` |
| 生产级接口测试 | 封装 `APIClient` 类 |
| 重试机制 | `HTTPAdapter` + `urllib3.Retry` |
| 大文件下载 | `stream=True` + `iter_content` |
| 认证管理 | Session + `set_auth_token` |
| 日志追踪 | logging 模块，请求/响应双向记录 |

掌握 Requests 库是接口自动化测试的基石。本文从基础用法到高级封装，覆盖了日常测试工作中 95% 以上的场景。建议在实际项目中优先使用封装好的 `APIClient` 类，既能统一规范，又能大幅提高测试脚本的可维护性。

---

> **下一篇：** [接口自动化框架设计](./03-接口自动化框架设计.md) — 基于 APIClient 构建完整的接口自动化测试框架。
