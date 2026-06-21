# HTTP协议基础

> 本文档面向有基础Python知识的测试工程师，系统讲解HTTP协议核心概念，为接口测试打下坚实基础。

---

## 一、HTTP协议概述

### 1.1 什么是HTTP

HTTP（HyperText Transfer Protocol，超文本传输协议）是互联网上应用最广泛的网络协议，用于客户端和服务器之间的数据传输。它是**无状态**、**无连接**的请求-响应协议。

**核心特点：**
- **无状态**：服务器不会记住之前的请求，每次请求都是独立的
- **无连接**：每次请求处理完成后即断开连接（HTTP/1.1引入keep-alive优化）
- **基于TCP**：HTTP协议建立在TCP协议之上
- **明文传输**：HTTP本身是明文的，HTTPS通过TLS/SSL加密

### 1.2 HTTP通信模型

```
客户端（浏览器/Postman/Python）          服务器（API服务）
        |                                        |
        |  ------- HTTP请求（Request） ------->  |
        |                                        |
        |  <------ HTTP响应（Response） --------  |
        |                                        |
```

### 1.3 HTTP消息结构

**请求消息结构：**
```
请求行（Method URL HTTP版本）
请求头（Headers）
空行
请求体（Body）—— 可选
```

**响应消息结构：**
```
状态行（HTTP版本 状态码 状态描述）
响应头（Headers）
空行
响应体（Body）
```

---

## 二、HTTP请求方法

HTTP定义了多种请求方法，每种方法有不同的语义。

### 2.1 常用请求方法详解

| 方法 | 语义 | 幂等性 | 安全性 | 典型用途 |
|------|------|--------|--------|----------|
| GET | 获取资源 | 是 | 是 | 查询数据 |
| POST | 创建资源 | 否 | 否 | 提交数据、创建资源 |
| PUT | 替换资源 | 是 | 否 | 全量更新 |
| PATCH | 部分更新 | 否 | 否 | 局部修改 |
| DELETE | 删除资源 | 是 | 否 | 删除数据 |
| HEAD | 获取响应头 | 是 | 是 | 检查资源是否存在 |
| OPTIONS | 查询支持的方法 | 是 | 是 | CORS预检请求 |

**关键概念：**
- **幂等性**：同一请求执行多次，效果与执行一次相同
- **安全性**：请求不会修改服务器资源

### 2.2 GET请求

GET是最常用的请求方法，用于从服务器获取资源。

```python
import requests

# GET请求示例 - 获取用户列表
response = requests.get('https://jsonplaceholder.typicode.com/users')

print(f"状态码: {response.status_code}")
print(f"响应内容: {response.json()[:2]}")  # 只显示前2条

# 带查询参数的GET请求
params = {
    'userId': 1,
    '_limit': 5
}
response = requests.get(
    'https://jsonplaceholder.typicode.com/posts',
    params=params
)
print(f"URL: {response.url}")
print(f"返回{len(response.json())}条数据")
```

### 2.3 POST请求

POST用于向服务器提交数据，通常用于创建新资源。

```python
import requests

# POST请求示例 - 创建新文章
data = {
    'title': '测试文章标题',
    'body': '这是一篇测试文章的内容',
    'userId': 1
}

response = requests.post(
    'https://jsonplaceholder.typicode.com/posts',
    json=data  # 使用json参数自动设置Content-Type为application/json
)

print(f"状态码: {response.status_code}")
print(f"创建成功，返回ID: {response.json().get('id')}")
print(f"响应内容: {response.json()}")
```

### 2.4 PUT请求

PUT用于替换资源，需要提供完整的资源数据。

```python
import requests

# PUT请求示例 - 更新文章（全量替换）
update_data = {
    'id': 1,
    'title': '更新后的标题',
    'body': '更新后的内容',
    'userId': 1
}

response = requests.put(
    'https://jsonplaceholder.typicode.com/posts/1',
    json=update_data
)

print(f"状态码: {response.status_code}")
print(f"更新后的内容: {response.json()}")
```

### 2.5 PATCH请求

PATCH用于部分更新资源，只需提供要修改的字段。

```python
import requests

# PATCH请求示例 - 部分更新文章
partial_data = {
    'title': '只更新标题'
}

response = requests.patch(
    'https://jsonplaceholder.typicode.com/posts/1',
    json=partial_data
)

print(f"状态码: {response.status_code}")
print(f"更新后的内容: {response.json()}")
```

### 2.6 DELETE请求

DELETE用于删除指定资源。

```python
import requests

# DELETE请求示例 - 删除文章
response = requests.delete(
    'https://jsonplaceholder.typicode.com/posts/1'
)

print(f"状态码: {response.status_code}")
print(f"响应内容: {response.json()}")  # jsonplaceholder返回空对象
```

---

## 三、HTTP状态码详解

状态码用于表示HTTP请求的处理结果，由三位数字组成。

### 3.1 状态码分类

| 类别 | 范围 | 含义 |
|------|------|------|
| 1xx | 100-199 | 信息性状态码 |
| 2xx | 200-299 | 成功 |
| 3xx | 300-399 | 重定向 |
| 4xx | 400-499 | 客户端错误 |
| 5xx | 500-599 | 服务器错误 |

### 3.2 常用状态码详解

**2xx 成功：**

| 状态码 | 名称 | 说明 |
|--------|------|------|
| 200 | OK | 请求成功 |
| 201 | Created | 资源创建成功 |
| 204 | No Content | 成功但无返回内容（常用于DELETE） |

**3xx 重定向：**

| 状态码 | 名称 | 说明 |
|--------|------|------|
| 301 | Moved Permanently | 永久重定向 |
| 302 | Found | 临时重定向 |
| 304 | Not Modified | 资源未修改，使用缓存 |

**4xx 客户端错误：**

| 状态码 | 名称 | 说明 |
|--------|------|------|
| 400 | Bad Request | 请求参数错误 |
| 401 | Unauthorized | 未认证（需要登录） |
| 403 | Forbidden | 无权限访问 |
| 404 | Not Found | 资源不存在 |
| 405 | Method Not Allowed | 请求方法不支持 |
| 422 | Unprocessable Entity | 参数格式正确但语义错误 |
| 429 | Too Many Requests | 请求过于频繁（限流） |

**5xx 服务器错误：**

| 状态码 | 名称 | 说明 |
|--------|------|------|
| 500 | Internal Server Error | 服务器内部错误 |
| 502 | Bad Gateway | 网关错误 |
| 503 | Service Unavailable | 服务不可用 |
| 504 | Gateway Timeout | 网关超时 |

### 3.3 状态码断言示例

```python
import requests

def test_get_user_success():
    """测试获取用户成功"""
    response = requests.get('https://jsonplaceholder.typicode.com/users/1')
    
    # 断言状态码
    assert response.status_code == 200, f"期望200，实际{response.status_code}"
    
    # 断言响应内容
    data = response.json()
    assert 'id' in data, "响应应包含id字段"
    assert data['id'] == 1, "用户ID应为1"
    print("测试通过：获取用户成功")

def test_user_not_found():
    """测试用户不存在"""
    response = requests.get('https://jsonplaceholder.typicode.com/users/99999')
    
    # jsonplaceholder对不存在的资源返回404
    assert response.status_code == 404, f"期望404，实际{response.status_code}"
    print("测试通过：用户不存在返回404")

# 运行测试
test_get_user_success()
test_user_not_found()
```

---

## 四、请求头与响应头

HTTP头字段用于传递请求和响应的元数据。

### 4.1 常用请求头

| 头字段 | 说明 | 示例值 |
|--------|------|--------|
| Content-Type | 请求体格式 | application/json |
| Authorization | 认证信息 | Bearer token123 |
| Cookie | Cookie数据 | session=abc123 |
| User-Agent | 客户端信息 | Mozilla/5.0... |
| Accept | 接受的响应格式 | application/json |
| Referer | 来源页面URL | https://example.com |

### 4.2 常用响应头

| 头字段 | 说明 | 示例值 |
|--------|------|--------|
| Content-Type | 响应体格式 | application/json; charset=utf-8 |
| Set-Cookie | 设置Cookie | session=abc; Path=/ |
| Cache-Control | 缓存策略 | no-cache |
| X-Request-Id | 请求追踪ID | uuid-string |

### 4.3 自定义请求头示例

```python
import requests

# 设置自定义请求头
headers = {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer my-token-123',
    'X-Custom-Header': 'custom-value',
    'User-Agent': 'MyTestClient/1.0'
}

response = requests.get(
    'https://httpbin.org/get',
    headers=headers
)

print("请求头验证:")
print(response.json()['headers'])
```

### 4.4 响应头读取示例

```python
import requests

response = requests.get('https://jsonplaceholder.typicode.com/posts/1')

# 读取响应头
print("Content-Type:", response.headers.get('Content-Type'))
print("Server:", response.headers.get('Server'))
print("所有响应头:")
for key, value in response.headers.items():
    print(f"  {key}: {value}")
```

---

## 五、请求体格式

不同的Content-Type对应不同的请求体格式。

### 5.1 常见请求体格式

| Content-Type | 格式 | 适用场景 |
|--------------|------|----------|
| application/json | JSON字符串 | RESTful API（最常用） |
| application/x-www-form-urlencoded | key=value&key2=value2 | HTML表单提交 |
| multipart/form-data | 边界分隔的多部分数据 | 文件上传 |
| application/xml | XML字符串 | 传统企业接口 |
| text/plain | 纯文本 | 简单文本传输 |

### 5.2 JSON格式

```python
import requests
import json

# 方法1：使用json参数（推荐）
data = {
    'name': '张三',
    'age': 25,
    'skills': ['Python', 'Testing']
}

response = requests.post(
    'https://httpbin.org/post',
    json=data  # 自动设置Content-Type为application/json
)
print("JSON请求响应:", response.json()['json'])

# 方法2：手动序列化
headers = {'Content-Type': 'application/json'}
response = requests.post(
    'https://httpbin.org/post',
    data=json.dumps(data),
    headers=headers
)
print("手动JSON:", response.json()['json'])
```

### 5.3 表单格式（x-www-form-urlencoded）

```python
import requests

# 表单数据
form_data = {
    'username': 'testuser',
    'password': '123456'
}

# 使用data参数发送表单数据
response = requests.post(
    'https://httpbin.org/post',
    data=form_data  # 自动设置Content-Type为application/x-www-form-urlencoded
)

print("表单数据:", response.json()['form'])
print("Content-Type:", response.json()['headers']['Content-Type'])
```

### 5.4 文件上传（multipart/form-data）

```python
import requests

# 文件上传
files = {
    'file': ('test.txt', '这是文件内容', 'text/plain')
}

# 额外的表单字段
data = {
    'description': '测试文件'
}

response = requests.post(
    'https://httpbin.org/post',
    files=files,
    data=data
)

print("上传的文件:", response.json()['files'])
print("表单字段:", response.json()['form'])
```

### 5.5 XML格式

```python
import requests

xml_data = """<?xml version="1.0" encoding="UTF-8"?>
<user>
    <name>张三</name>
    <age>25</age>
</user>"""

headers = {'Content-Type': 'application/xml'}

response = requests.post(
    'https://httpbin.org/post',
    data=xml_data,
    headers=headers
)

print("XML数据已发送")
print("Content-Type:", response.json()['headers']['Content-Type'])
```

---

## 六、HTTPS协议

### 6.1 HTTPS原理

HTTPS = HTTP + TLS/SSL，通过加密保证数据传输安全。

**HTTPS握手过程：**
1. 客户端发起HTTPS请求
2. 服务器返回证书（含公钥）
3. 客户端验证证书有效性
4. 客户端生成随机密钥，用公钥加密发送
5. 服务器用私钥解密，获得随机密钥
6. 双方使用随机密钥进行对称加密通信

### 6.2 Python中处理HTTPS

```python
import requests

# 默认情况下requests会验证SSL证书
response = requests.get('https://www.baidu.com')
print(f"HTTPS请求成功，状态码: {response.status_code}")

# 跳过SSL验证（仅用于测试环境，生产环境不推荐）
response = requests.get(
    'https://self-signed.example.com',
    verify=False  # 跳过证书验证
)

# 使用自定义证书
response = requests.get(
    'https://api.example.com',
    verify='/path/to/certificate.pem'  # 指定证书路径
)

# 客户端证书认证（双向TLS）
response = requests.get(
    'https://api.example.com',
    cert=('/path/to/client.crt', '/path/to/client.key')
)
```

### 6.3 SSL证书验证

```python
import requests
from requests.exceptions import SSLError

def test_https_connection():
    """测试HTTPS连接"""
    try:
        response = requests.get('https://expired.badssl.com/', timeout=5)
        print(f"连接成功: {response.status_code}")
    except SSLError as e:
        print(f"SSL证书错误: {e}")
    except requests.exceptions.RequestException as e:
        print(f"请求错误: {e}")

test_https_connection()
```

---

## 七、Session与Cookie

### 7.1 Cookie机制

Cookie是服务器发送到浏览器并保存在本地的小型数据片段，用于维持状态。

**Cookie工作流程：**
1. 服务器通过`Set-Cookie`响应头设置Cookie
2. 浏览器保存Cookie
3. 后续请求自动携带Cookie（通过`Cookie`请求头）

```python
import requests

# 查看响应中的Cookie
response = requests.get('https://httpbin.org/cookies/set/session_id/abc123')
print("响应Cookies:", response.cookies.get_dict())

# 手动设置Cookie
cookies = {'session_id': 'abc123', 'user': 'testuser'}
response = requests.get(
    'https://httpbin.org/cookies',
    cookies=cookies
)
print("发送的Cookies:", response.json()['cookies'])
```

### 7.2 Session对象

Session用于跨请求保持某些参数（如Cookie、认证信息）。

```python
import requests

# 创建Session对象
session = requests.Session()

# 设置Session级别的headers
session.headers.update({
    'User-Agent': 'MyTestClient/1.0',
    'Accept': 'application/json'
})

# 登录（获取Cookie）
login_data = {
    'username': 'testuser',
    'password': 'password123'
}
login_response = session.post('https://httpbin.org/post', data=login_data)
print(f"登录后Cookie: {session.cookies.get_dict()}")

# 后续请求自动携带Cookie
profile_response = session.get('https://httpbin.org/get')
print("请求已自动携带Session信息")

# 关闭Session
session.close()
```

### 7.3 Session在测试中的应用

```python
import requests

class APIClient:
    """API测试客户端，封装Session管理"""
    
    def __init__(self, base_url):
        self.base_url = base_url
        self.session = requests.Session()
        self.session.headers.update({
            'Content-Type': 'application/json'
        })
    
    def login(self, username, password):
        """登录并保持会话"""
        response = self.session.post(
            f'{self.base_url}/login',
            json={'username': username, 'password': password}
        )
        if response.status_code == 200:
            token = response.json().get('token')
            self.session.headers['Authorization'] = f'Bearer {token}'
            return True
        return False
    
    def get(self, path, **kwargs):
        return self.session.get(f'{self.base_url}{path}', **kwargs)
    
    def post(self, path, **kwargs):
        return self.session.post(f'{self.base_url}{path}', **kwargs)
    
    def close(self):
        self.session.close()

# 使用示例
# client = APIClient('https://api.example.com')
# client.login('admin', 'password')
# response = client.get('/users')
```

---

## 八、RESTful API规范

### 8.1 RESTful原则

REST（Representational State Transfer）是一种架构风格，核心原则：

1. **资源导向**：每个URL代表一种资源
2. **统一接口**：使用标准HTTP方法操作资源
3. **无状态**：每个请求包含所有必要信息
4. **可缓存**：响应明确标识是否可缓存
5. **分层系统**：客户端无需了解中间层

### 8.2 RESTful URL设计规范

```
# 资源使用名词复数
GET    /api/v1/users          # 获取用户列表
GET    /api/v1/users/123      # 获取单个用户
POST   /api/v1/users          # 创建用户
PUT    /api/v1/users/123      # 更新用户（全量）
PATCH  /api/v1/users/123      # 更新用户（部分）
DELETE /api/v1/users/123      # 删除用户

# 子资源
GET    /api/v1/users/123/posts     # 获取用户的文章
POST   /api/v1/users/123/posts     # 为用户创建文章

# 过滤和分页
GET    /api/v1/users?status=active&page=1&limit=10

# 版本控制
GET    /api/v1/users    # 版本1
GET    /api/v2/users    # 版本2
```

### 8.3 RESTful API测试示例

```python
import requests

BASE_URL = 'https://jsonplaceholder.typicode.com'

def test_restful_crud():
    """RESTful CRUD操作测试"""
    
    # 1. CREATE - 创建资源
    print("=== CREATE ===")
    create_response = requests.post(f'{BASE_URL}/posts', json={
        'title': '新文章',
        'body': '文章内容',
        'userId': 1
    })
    print(f"创建状态码: {create_response.status_code}")
    new_post_id = create_response.json().get('id')
    print(f"新资源ID: {new_post_id}")
    
    # 2. READ - 读取资源
    print("\n=== READ ===")
    read_response = requests.get(f'{BASE_URL}/posts/1')
    print(f"读取状态码: {read_response.status_code}")
    print(f"文章标题: {read_response.json().get('title')}")
    
    # 3. UPDATE - 更新资源
    print("\n=== UPDATE ===")
    update_response = requests.put(f'{BASE_URL}/posts/1', json={
        'id': 1,
        'title': '更新后的标题',
        'body': '更新后的内容',
        'userId': 1
    })
    print(f"更新状态码: {update_response.status_code}")
    
    # 4. DELETE - 删除资源
    print("\n=== DELETE ===")
    delete_response = requests.delete(f'{BASE_URL}/posts/1')
    print(f"删除状态码: {delete_response.status_code}")

test_restful_crud()
```

### 8.4 RESTful响应格式规范

```python
# 标准响应格式
{
    "code": 200,           # 业务状态码
    "message": "success",  # 状态描述
    "data": {              # 业务数据
        "id": 1,
        "name": "张三"
    }
}

# 列表响应格式
{
    "code": 200,
    "message": "success",
    "data": {
        "items": [...],      # 数据列表
        "total": 100,        # 总数
        "page": 1,           # 当前页
        "limit": 10          # 每页数量
    }
}

# 错误响应格式
{
    "code": 400,
    "message": "参数错误",
    "errors": [
        {"field": "email", "message": "邮箱格式不正确"}
    ]
}
```

---

## 九、接口文档阅读（Swagger/OpenAPI）

### 9.1 Swagger/OpenAPI简介

Swagger（现称OpenAPI）是API描述规范，用于定义接口的请求和响应格式。

**OpenAPI文档结构：**
```yaml
openapi: 3.0.0
info:
  title: 用户管理API
  version: 1.0.0
  
paths:
  /users:
    get:
      summary: 获取用户列表
      parameters:
        - name: page
          in: query
          schema:
            type: integer
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/User'
```

### 9.2 读取Swagger文档

```python
import requests
import json

def read_swagger_docs(swagger_url):
    """读取Swagger文档"""
    response = requests.get(swagger_url)
    docs = response.json()
    
    print(f"API标题: {docs.get('info', {}).get('title')}")
    print(f"API版本: {docs.get('info', {}).get('version')}")
    print(f"基础URL: {docs.get('host', 'N/A')}")
    
    # 遍历所有接口
    print("\n接口列表:")
    for path, methods in docs.get('paths', {}).items():
        for method, details in methods.items():
            if method in ['get', 'post', 'put', 'delete', 'patch']:
                print(f"  {method.upper():8} {path:30} - {details.get('summary', 'N/A')}")
    
    return docs

# 读取公开的Swagger文档
# swagger_docs = read_swagger_docs('https://petstore.swagger.io/v2/swagger.json')
```

### 9.3 根据Swagger文档生成测试

```python
import requests

class SwaggerTestGenerator:
    """根据Swagger文档自动生成测试用例"""
    
    def __init__(self, swagger_url):
        self.swagger_url = swagger_url
        self.docs = None
        self.base_url = None
    
    def load_docs(self):
        """加载Swagger文档"""
        response = requests.get(self.swagger_url)
        self.docs = response.json()
        self.base_url = f"https://{self.docs.get('host', '')}{self.docs.get('basePath', '')}"
    
    def get_endpoints(self):
        """获取所有接口端点"""
        endpoints = []
        for path, methods in self.docs.get('paths', {}).items():
            for method, details in methods.items():
                if method in ['get', 'post', 'put', 'delete', 'patch']:
                    endpoints.append({
                        'path': path,
                        'method': method.upper(),
                        'summary': details.get('summary', ''),
                        'parameters': details.get('parameters', [])
                    })
        return endpoints
    
    def generate_test(self, endpoint):
        """为单个接口生成测试代码"""
        method = endpoint['method']
        path = endpoint['path']
        
        # 处理路径参数
        import re
        path_params = re.findall(r'\{(\w+)\}', path)
        
        test_code = f"""
def test_{method.lower()}_{path.replace('/', '_').replace('{', '').replace('}', '')}():
    \"\"\"测试 {endpoint['summary']}\"\"\"
    url = f"{{BASE_URL}}{path}"
"""
        
        # 如果有路径参数，添加示例值
        if path_params:
            for param in path_params:
                test_code += f"    url = url.replace('{{{param}}}', '1')\n"
        
        test_code += f"""
    response = requests.{method.lower()}(url)
    assert response.status_code in [200, 201], f"请求失败: {{response.status_code}}"
    print(f"测试通过: {method} {path}")
"""
        return test_code

# 使用示例
# generator = SwaggerTestGenerator('https://petstore.swagger.io/v2/swagger.json')
# generator.load_docs()
# endpoints = generator.get_endpoints()
# for ep in endpoints[:3]:  # 只测试前3个
#     print(generator.generate_test(ep))
```

### 9.4 在线Swagger UI

访问Swagger UI界面查看和测试API：
- Petstore示例: https://petstore.swagger.io/
- 在Swagger UI中可以直接"Try it out"测试接口

---

## 十、综合实战：完整接口测试示例

### 10.1 使用httpbin.org进行全方法测试

```python
import requests
import json

def comprehensive_http_test():
    """综合HTTP测试示例"""
    base_url = 'https://httpbin.org'
    
    print("=" * 60)
    print("HTTP协议综合测试")
    print("=" * 60)
    
    # 1. GET请求
    print("\n1. GET请求测试")
    response = requests.get(f'{base_url}/get', params={'key': 'value'})
    print(f"   状态码: {response.status_code}")
    print(f"   参数: {response.json()['args']}")
    
    # 2. POST请求（JSON）
    print("\n2. POST请求测试（JSON）")
    response = requests.post(f'{base_url}/post', json={'name': '测试'})
    print(f"   状态码: {response.status_code}")
    print(f"   JSON数据: {response.json()['json']}")
    
    # 3. POST请求（表单）
    print("\n3. POST请求测试（表单）")
    response = requests.post(f'{base_url}/post', data={'username': 'test'})
    print(f"   状态码: {response.status_code}")
    print(f"   表单数据: {response.json()['form']}")
    
    # 4. PUT请求
    print("\n4. PUT请求测试")
    response = requests.put(f'{base_url}/put', json={'id': 1, 'name': '更新'})
    print(f"   状态码: {response.status_code}")
    
    # 5. DELETE请求
    print("\n5. DELETE请求测试")
    response = requests.delete(f'{base_url}/delete')
    print(f"   状态码: {response.status_code}")
    
    # 6. PATCH请求
    print("\n6. PATCH请求测试")
    response = requests.patch(f'{base_url}/patch', json={'name': '部分更新'})
    print(f"   状态码: {response.status_code}")
    
    # 7. 自定义Headers
    print("\n7. 自定义Headers测试")
    headers = {'X-Custom-Header': 'test-value'}
    response = requests.get(f'{base_url}/headers', headers=headers)
    print(f"   状态码: {response.status_code}")
    print(f"   自定义头: {response.json()['headers'].get('X-Custom-Header')}")
    
    # 8. 响应头测试
    print("\n8. 响应头测试")
    response = requests.get(f'{base_url}/response-headers', params={'X-Test': 'value'})
    print(f"   状态码: {response.status_code}")
    print(f"   自定义响应头: {response.headers.get('X-Test')}")
    
    # 9. 延迟响应测试
    print("\n9. 延迟响应测试（超时处理）")
    try:
        response = requests.get(f'{base_url}/delay/2', timeout=3)
        print(f"   状态码: {response.status_code}")
    except requests.Timeout:
        print("   请求超时")
    
    # 10. 状态码测试
    print("\n10. 状态码测试")
    for code in [200, 201, 400, 404, 500]:
        response = requests.get(f'{base_url}/status/{code}')
        print(f"   请求状态码{code}: 实际返回{response.status_code}")
    
    print("\n" + "=" * 60)
    print("测试完成!")
    print("=" * 60)

comprehensive_http_test()
```

### 10.2 RESTful API完整测试类

```python
import requests
import json
from typing import Dict, Any, Optional

class APITestClient:
    """API测试客户端"""
    
    def __init__(self, base_url: str):
        self.base_url = base_url.rstrip('/')
        self.session = requests.Session()
        self.session.headers.update({
            'Content-Type': 'application/json',
            'Accept': 'application/json'
        })
    
    def request(self, method: str, path: str, **kwargs) -> requests.Response:
        """发送请求"""
        url = f"{self.base_url}{path}"
        response = self.session.request(method, url, **kwargs)
        return response
    
    def get(self, path: str, params: Optional[Dict] = None) -> requests.Response:
        return self.request('GET', path, params=params)
    
    def post(self, path: str, data: Optional[Dict] = None) -> requests.Response:
        return self.request('POST', path, json=data)
    
    def put(self, path: str, data: Optional[Dict] = None) -> requests.Response:
        return self.request('PUT', path, json=data)
    
    def patch(self, path: str, data: Optional[Dict] = None) -> requests.Response:
        return self.request('PATCH', path, json=data)
    
    def delete(self, path: str) -> requests.Response:
        return self.request('DELETE', path)


class TestUserAPI:
    """用户API测试"""
    
    def __init__(self):
        self.client = APITestClient('https://jsonplaceholder.typicode.com')
        self.created_user_id = None
    
    def test_create_user(self):
        """测试创建用户"""
        print("测试: 创建用户")
        data = {
            'name': '测试用户',
            'username': 'testuser',
            'email': 'test@example.com'
        }
        response = self.client.post('/users', data)
        
        assert response.status_code == 201, f"创建失败: {response.status_code}"
        result = response.json()
        assert 'id' in result, "响应应包含id"
        self.created_user_id = result['id']
        print(f"  ✓ 创建成功，ID: {self.created_user_id}")
    
    def test_get_user(self):
        """测试获取用户"""
        print("测试: 获取用户")
        response = self.client.get('/users/1')
        
        assert response.status_code == 200, f"获取失败: {response.status_code}"
        user = response.json()
        assert user['id'] == 1
        assert 'name' in user
        assert 'email' in user
        print(f"  ✓ 获取成功: {user['name']}")
    
    def test_get_users_list(self):
        """测试获取用户列表"""
        print("测试: 获取用户列表")
        response = self.client.get('/users')
        
        assert response.status_code == 200
        users = response.json()
        assert isinstance(users, list)
        assert len(users) > 0
        print(f"  ✓ 获取成功，共{len(users)}个用户")
    
    def test_update_user(self):
        """测试更新用户"""
        print("测试: 更新用户")
        data = {
            'name': '更新后的名字',
            'email': 'updated@example.com'
        }
        response = self.client.put('/users/1', data)
        
        assert response.status_code == 200
        result = response.json()
        assert result['name'] == data['name']
        print(f"  ✓ 更新成功")
    
    def test_delete_user(self):
        """测试删除用户"""
        print("测试: 删除用户")
        response = self.client.delete('/users/1')
        
        assert response.status_code == 200
        print(f"  ✓ 删除成功")
    
    def run_all_tests(self):
        """运行所有测试"""
        print("=" * 50)
        print("用户API测试套件")
        print("=" * 50)
        
        self.test_get_users_list()
        self.test_get_user()
        self.test_create_user()
        self.test_update_user()
        self.test_delete_user()
        
        print("=" * 50)
        print("所有测试通过!")
        print("=" * 50)


# 运行测试
if __name__ == '__main__':
    test_suite = TestUserAPI()
    test_suite.run_all_tests()
```

---

## 十一、常见问题与最佳实践

### 11.1 常见问题

**Q1: 如何处理HTTPS证书验证错误？**
```python
# 临时方案（仅测试环境）
requests.get(url, verify=False)

# 抑制警告
import urllib3
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
```

**Q2: 如何设置请求超时？**
```python
# 连接超时和读取超时
requests.get(url, timeout=(3.05, 27))  # (连接超时, 读取超时)

# 单一超时值
requests.get(url, timeout=10)
```

**Q3: 如何处理重定向？**
```python
# 禁止自动重定向
requests.get(url, allow_redirects=False)

# 查看重定向历史
response = requests.get(url)
print(response.history)  # 重定向链
```

### 11.2 最佳实践

1. **始终设置超时**：避免请求无限等待
2. **使用Session**：复用连接，提高性能
3. **验证响应**：不仅检查状态码，还要验证响应内容
4. **错误处理**：捕获并处理各种异常
5. **日志记录**：记录请求和响应信息便于调试
6. **环境隔离**：测试环境和生产环境配置分离

```python
import requests
import logging

# 配置日志
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def safe_request(method, url, **kwargs):
    """安全的请求封装"""
    try:
        # 设置默认超时
        kwargs.setdefault('timeout', 10)
        
        logger.info(f"发送请求: {method} {url}")
        response = requests.request(method, url, **kwargs)
        logger.info(f"响应状态: {response.status_code}")
        
        return response
        
    except requests.Timeout:
        logger.error(f"请求超时: {url}")
        raise
    except requests.ConnectionError:
        logger.error(f"连接错误: {url}")
        raise
    except requests.RequestException as e:
        logger.error(f"请求异常: {e}")
        raise

# 使用示例
response = safe_request('GET', 'https://api.example.com/users')
```

---

## 十二、总结

### 核心知识点回顾

1. **HTTP请求方法**：GET/POST/PUT/DELETE/PATCH各有用途
2. **状态码**：2xx成功、4xx客户端错误、5xx服务器错误
3. **请求头/响应头**：传递元数据，如Content-Type、Authorization
4. **请求体格式**：JSON最常用，还有form-data、xml等
5. **HTTPS**：加密传输，注意证书验证
6. **Session/Cookie**：维持状态，Session基于Cookie
7. **RESTful规范**：资源导向、统一接口、无状态
8. **Swagger/OpenAPI**：接口文档标准，可自动生成测试

### 下一步学习

- 深入学习Requests库高级用法
- 学习接口自动化测试框架设计
- 掌握pytest进行接口测试
- 学习Mock技术模拟接口响应

---

> **参考资料**
> - [MDN HTTP文档](https://developer.mozilla.org/zh-CN/docs/Web/HTTP)
> - [Requests官方文档](https://docs.python-requests.org/)
> - [OpenAPI规范](https://swagger.io/specification/)
> - [RESTful API设计指南](https://restfulapi.net/)
