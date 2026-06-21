# Locust - Python 性能测试完全指南

> 本文面向没有性能测试经验的工程师，从零开始掌握 Locust 的核心概念与实战技能。

---

## 一、Locust 简介

### 1.1 什么是 Locust

Locust 是一款开源的负载测试工具，使用 Python 语言编写测试脚本。与 JMeter 的 GUI 配置方式不同，Locust 完全基于代码定义用户行为，这使得它：

- **灵活**：可以用 Python 的全部能力编写复杂的测试逻辑
- **可维护**：测试脚本就是代码，可以版本管理、代码复用
- **轻量**：基于协程（gevent），单机可模拟数千并发用户
- **实时监控**：内置 Web UI，实时查看性能指标

### 1.2 Locust vs JMeter 对比

| 对比维度 | Locust | JMeter |
|---------|--------|--------|
| 脚本语言 | Python | GUI 配置 + Groovy/BeanShell |
| 学习曲线 | 低（会 Python 即可） | 中等（需熟悉 GUI 和各种元件） |
| 并发模型 | 协程（gevent） | 线程 |
| 单机并发能力 | 高（协程轻量） | 中等（线程开销大） |
| 脚本维护 | 代码版本管理，方便 | JMX 文件，XML 格式，维护困难 |
| 分布式支持 | 原生支持，简单 | 支持，但配置较复杂 |
| 协议支持 | HTTP 为主（可扩展） | 丰富（HTTP、JDBC、FTP、SMTP 等） |
| 监控界面 | 内置 Web UI | 插件丰富（Grafana 等） |
| 适用场景 | Web API 压测、自定义场景 | 多协议复杂场景、企业级测试 |

**选择建议**：
- 如果你的团队熟悉 Python，主要测试 Web/REST API，优先选 Locust
- 如果需要测试多种协议（数据库、消息队列等），或企业有现成 JMeter 基础设施，选 JMeter

---

## 二、环境安装

### 2.1 安装 Locust

```bash
# 推荐使用 pip 安装
pip install locust

# 验证安装
locust --version
```

### 2.2 创建第一个测试文件

在项目目录下创建 `locustfile.py`（这是 Locust 默认识别的文件名）：

```python
from locust import HttpUser, task

class HelloWorldUser(HttpUser):
    @task
    def hello(self):
        self.client.get("/hello")
```

启动测试：

```bash
locust
```

打开浏览器访问 `http://localhost:8089` 即可看到 Web UI。

---

## 三、核心概念详解

### 3.1 HttpUser —— 虚拟用户

`HttpUser` 是 Locust 的核心类，代表一个虚拟用户。每个虚拟用户在独立的协程中运行，拥有自己的 HTTP 客户端会话。

```python
from locust import HttpUser, task, between

class MyUser(HttpUser):
    # 用户执行完任务后等待 1~5 秒再执行下一轮
    wait_time = between(1, 5)

    # 目标主机（也可以在命令行 --host 指定）
    host = "https://api.example.com"

    @task
    def my_task(self):
        self.client.get("/api/data")
```

**关键属性**：
- `host`：目标服务器地址
- `wait_time`：任务之间的等待时间
- `client`：HTTP 客户端（requests.Session 实例），用于发送请求

### 3.2 Task —— 用户行为

用 `@task` 装饰器标记方法，定义虚拟用户执行的操作：

```python
from locust import HttpUser, task, between

class ApiUser(HttpUser):
    wait_time = between(1, 3)

    @task(3)  # 权重为 3，被执行概率是 task(1) 的 3 倍
    def get_users(self):
        self.client.get("/api/users")

    @task(1)  # 权重为 1
    def create_user(self):
        self.client.post("/api/users", json={
            "name": "test_user",
            "email": "test@example.com"
        })
```

**权重（weight）**：`@task(3)` 中的数字表示权重。Locust 随机选择下一个执行的任务时，权重越高的任务被选中的概率越大。上例中 `get_users` 被执行的概率为 75%，`create_user` 为 25%。

### 3.3 Tag —— 任务标签

Tag 用于对任务分组，可以在运行时选择性地执行某些任务：

```python
from locust import HttpUser, task, tag

class MyUser(HttpUser):

    @tag('smoke', 'read')
    @task
    def get_users(self):
        self.client.get("/api/users")

    @tag('smoke', 'write')
    @task
    def create_user(self):
        self.client.post("/api/users", json={"name": "test"})

    @tag('heavy')
    @task
    def export_report(self):
        self.client.get("/api/reports/export")
```

命令行使用 Tag 过滤：

```bash
# 只执行带 'smoke' 标签的任务
locust --tags smoke

# 排除带 'heavy' 标签的任务
locust --exclude-tags heavy

# 组合使用
locust --tags read --tags write
```

### 3.4 wait_time —— 等待策略

```python
from locust import between, constant, constant_throughput

# 随机等待 1~5 秒
wait_time = between(1, 5)

# 固定等待 3 秒
wait_time = constant(3)

# 固定吞吐量：每个用户每秒执行 2 次请求（自动调节等待时间）
wait_time = constant_throughput(2)
```

---

## 四、请求与断言

### 4.1 发送请求

Locust 的 `self.client` 是一个 `requests.Session` 对象，支持所有 HTTP 方法：

```python
class ApiUser(HttpUser):
    @task
    def api_operations(self):
        # GET 请求
        response = self.client.get("/api/users/1")

        # POST 请求
        self.client.post("/api/users", json={
            "name": "张三",
            "email": "zhangsan@example.com"
        })

        # PUT 请求
        self.client.put("/api/users/1", json={
            "name": "张三（已更新）"
        })

        # DELETE 请求
        self.client.delete("/api/users/1")

        # 带请求头
        self.client.get("/api/protected", headers={
            "Authorization": "Bearer my-token"
        })

        # 带查询参数
        self.client.get("/api/users", params={
            "page": 1,
            "size": 10
        })
```

### 4.2 响应断言

Locust 默认只根据 HTTP 状态码判断成功/失败。需要手动检查响应内容时：

```python
class ApiUser(HttpUser):
    @task
    def check_api(self):
        # 方式一：使用 catch_response 捕获响应
        with self.client.get("/api/users", catch_response=True) as response:
            if response.status_code == 200:
                data = response.json()
                if data.get("total", 0) > 0:
                    response.success()  # 标记为成功
                else:
                    response.failure("返回数据为空")  # 标记为失败
            else:
                response.failure(f"状态码异常: {response.status_code}")

        # 方式二：使用 name 参数自定义请求名称
        self.client.get(
            "/api/users?page=1",
            name="/api/users [分页查询]"  # 统计时合并同类请求
        )
```

### 4.3 响应处理与数据提取

```python
import json
from locust import HttpUser, task

class DataDrivenUser(HttpUser):

    @task
    def login_then_query(self):
        # 登录获取 token
        login_resp = self.client.post("/api/login", json={
            "username": "admin",
            "password": "123456"
        })

        if login_resp.status_code == 200:
            token = login_resp.json().get("token")
            # 使用 token 访问受保护接口
            self.client.get(
                "/api/profile",
                headers={"Authorization": f"Bearer {token}"}
            )
```

---

## 五、事件处理：on_start / on_stop

每个虚拟用户的生命周期中，`on_start` 在用户启动时执行一次，`on_stop` 在用户停止时执行一次。常用于登录/登出、初始化/清理操作。

```python
from locust import HttpUser, task, between

class AuthenticatedUser(HttpUser):
    wait_time = between(1, 3)
    token = None

    def on_start(self):
        """用户启动时执行登录"""
        response = self.client.post("/api/login", json={
            "username": "testuser",
            "password": "password123"
        })
        if response.status_code == 200:
            self.token = response.json().get("token")
            self.client.headers.update({
                "Authorization": f"Bearer {self.token}"
            })
            print("登录成功")
        else:
            print(f"登录失败: {response.status_code}")
            self.environment.runner.quit()  # 停止测试

    def on_stop(self):
        """用户停止时执行登出"""
        if self.token:
            self.client.post("/api/logout")
            print("已登出")

    @task(3)
    def get_profile(self):
        self.client.get("/api/profile")

    @task(1)
    def get_orders(self):
        self.client.get("/api/orders")
```

**执行顺序**：
1. Locust 创建虚拟用户实例
2. 执行 `on_start()`
3. 循环执行 `@task` 标记的任务（每次任务间等待 `wait_time`）
4. 测试结束时执行 `on_stop()`

---

## 六、TaskSet 嵌套

`TaskSet` 允许将任务组织成层次结构，模拟用户在不同页面/场景中的行为流程。

### 6.1 基本 TaskSet

```python
from locust import HttpUser, TaskSet, task, between

class BrowseProducts(TaskSet):
    """浏览商品任务集"""

    @task(3)
    def list_products(self):
        self.client.get("/api/products")

    @task(1)
    def product_detail(self):
        self.client.get("/api/products/1")

    @task(1)
    def stop(self):
        self.interrupt()  # 退出当前 TaskSet，回到父级

class ShoppingCart(TaskSet):
    """购物车任务集"""

    @task(2)
    def add_to_cart(self):
        self.client.post("/api/cart", json={
            "product_id": 1,
            "quantity": 1
        })

    @task(1)
    def view_cart(self):
        self.client.get("/api/cart")

    @task(1)
    def checkout(self):
        self.client.post("/api/orders")

    @task(1)
    def stop(self):
        self.interrupt()

class EcommerceUser(HttpUser):
    """电商用户，按权重选择进入不同任务集"""
    wait_time = between(2, 5)

    tasks = {
        BrowseProducts: 5,  # 50% 概率进入浏览任务集
        ShoppingCart: 3,    # 30% 概率进入购物车任务集
    }

    @task(2)
    def homepage(self):
        """20% 概率直接访问首页"""
        self.client.get("/")
```

### 6.2 TaskSet 嵌套

```python
class SearchFlow(TaskSet):
    """搜索流程"""

    @task
    def search(self):
        self.client.get("/api/search?q=phone")

    @task
    def stop(self):
        self.interrupt()

class ProductBrowsing(TaskSet):
    """商品浏览，包含搜索子流程"""
    tasks = {SearchFlow: 1}

    @task(3)
    def browse_category(self):
        self.client.get("/api/categories/1/products")

    @task(1)
    def stop(self):
        self.interrupt()

class ShoppingUser(HttpUser):
    tasks = [ProductBrowsing]
```

**注意事项**：
- `interrupt()` 用于退出当前 TaskSet，返回上层
- TaskSet 中可以访问 `self.user` 获取父 User 实例
- 避免过深的嵌套，一般 2~3 层即可

---

## 七、分布式运行

当单机无法模拟足够多的用户时，可以使用 Locust 的分布式模式。

### 7.1 Master-Worker 架构

```
┌─────────────┐
│   Master     │  负责分发任务、汇总数据、提供 Web UI
│  (1台)       │
└──────┬───────┘
       │
  ┌────┴────┬────────┬──────────┐
  │         │        │          │
Worker   Worker   Worker   Worker
 (1台)   (1台)    (1台)    (1台)
```

### 7.2 启动分布式

```bash
# 在 Master 节点启动（启动 Web UI 和分发控制）
locust --master

# 在每个 Worker 节点启动（连接到 Master）
locust --worker --master-host=192.168.1.100

# Worker 默认连接 Master 的 5557 和 5558 端口
# 如需自定义端口
locust --worker --master-host=192.168.1.100 --master-port=5557
```

### 7.3 使用 Docker 分布式运行

```yaml
# docker-compose.yml
version: '3'
services:
  master:
    image: locustio/locust
    ports:
      - "8089:8089"
    volumes:
      - ./:/mnt/locust
    command: -f /mnt/locust/locustfile.py --master

  worker:
    image: locustio/locust
    volumes:
      - ./:/mnt/locust
    command: -f /mnt/locust/locustfile.py --worker --master-host=master
    deploy:
      replicas: 4  # 启动 4 个 Worker
```

---

## 八、Web UI 监控

### 8.1 访问 Web UI

启动 Locust 后访问 `http://localhost:8089`：

**启动页面**：
- Number of users：模拟的用户总数
- Ramp up：每秒启动的用户数
- Host：目标服务器地址

### 8.2 监控指标

| 指标 | 说明 |
|------|------|
| Type | 请求类型（GET/POST 等） |
| Name | 请求名称 |
| Requests | 请求总数 |
| Fails | 失败数 |
| Median (ms) | 响应时间中位数 |
| 90%ile (ms) | 90% 请求的响应时间 |
| 95%ile (ms) | 95% 请求的响应时间 |
| 99%ile (ms) | 99% 请求的响应时间 |
| Average (ms) | 平均响应时间 |
| Min/Max (ms) | 最小/最大响应时间 |
| Content Size | 响应体大小 |
| RPS | 每秒请求数（吞吐量） |

### 8.3 其他页面

- **Charts**：实时图表，展示 RPS 和响应时间趋势
- **Failures**：失败请求详情
- **Exceptions**：异常堆栈信息
- **Download Data**：下载 CSV 格式的测试报告

---

## 九、命令行参数

### 9.1 常用参数

```bash
locust -f locustfile.py \
    --host=https://api.example.com \
    --users=100 \              # 最大并发用户数
    --spawn-rate=10 \          # 每秒启动用户数
    --run-time=5m \            # 运行 5 分钟后自动停止
    --headless \               # 无头模式（不启动 Web UI）
    --csv=results \            # 输出 CSV 结果文件
    --html=report.html \       # 生成 HTML 报告
    --loglevel=INFO            # 日志级别
```

### 9.2 完整参数表

```bash
# 基本选项
-f FILE, --locustfile FILE    指定测试文件（默认 locustfile.py）
-H HOST, --host HOST          目标主机地址
-u NUM, --users NUM           最大并发用户数
-r RATE, --spawn-rate RATE     用户生成速率（每秒）
-t TIME, --run-time TIME       运行时间（如 10s, 5m, 1h）

# 运行模式
--headless                     无头模式
--master                       以 Master 模式启动
--worker                       以 Worker 模式启动
--master-host HOST             Master 地址
--master-port PORT             Master 端口

# 输出
--csv PREFIX                   CSV 输出文件前缀
--html FILE                    HTML 报告文件
--json                         JSON 格式输出

# 标签过滤
--tags TAG [TAG ...]           只运行指定标签的任务
--exclude-tags TAG [TAG ...]   排除指定标签的任务

# 其他
--loglevel LEVEL               日志级别（DEBUG/INFO/WARNING/ERROR）
--logfile FILE                 日志输出文件
--stop-timeout TIMEOUT         停止超时时间
```

### 9.3 无头模式运行（CI/CD 集成）

```bash
# 运行 100 个用户，每秒启动 10 个，持续 5 分钟
locust -f locustfile.py \
    --host=https://api.example.com \
    --users=100 \
    --spawn-rate=10 \
    --run-time=5m \
    --headless \
    --csv=results \
    --html=report.html

# 输出三个 CSV 文件：
# results_stats.csv    - 统计摘要
# results_stats_history.csv - 历史数据
# results_failures.csv - 失败详情
```

---

## 十、实战：对用户接口进行压力测试

### 10.1 测试目标

对一个 RESTful 用户管理 API 进行压力测试，评估系统在高并发下的性能表现。

**被测接口**：

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/users` | GET | 获取用户列表 |
| `/api/users/{id}` | GET | 获取单个用户 |
| `/api/users` | POST | 创建用户 |
| `/api/users/{id}` | PUT | 更新用户 |

### 10.2 测试脚本

```python
"""
locustfile.py - 用户接口压力测试脚本
"""
import random
import json
from locust import HttpUser, TaskSet, task, tag, between, events

# ==================== 任务集定义 ====================

class UserReadTasks(TaskSet):
    """用户读取操作"""

    @tag('read', 'smoke')
    @task(5)
    def list_users(self):
        """获取用户列表"""
        self.client.get(
            "/api/users",
            params={"page": random.randint(1, 10), "size": 20},
            name="/api/users?page=*&size=20"
        )

    @tag('read', 'smoke')
    @task(3)
    def get_user_detail(self):
        """获取单个用户详情"""
        user_id = random.randint(1, 1000)
        self.client.get(
            f"/api/users/{user_id}",
            name="/api/users/[id]"
        )

    @task(1)
    def stop_browsing(self):
        self.interrupt()

class UserWriteTasks(TaskSet):
    """用户写入操作"""

    @tag('write')
    @task(3)
    def create_user(self):
        """创建用户"""
        payload = {
            "name": f"user_{random.randint(10000, 99999)}",
            "email": f"user_{random.randint(10000, 99999)}@test.com",
            "age": random.randint(18, 65)
        }
        with self.client.post(
            "/api/users",
            json=payload,
            name="/api/users [POST]",
            catch_response=True
        ) as response:
            if response.status_code == 201:
                response.success()
            elif response.status_code == 409:
                response.failure("用户已存在")
            else:
                response.failure(f"创建失败: {response.status_code}")

    @tag('write')
    @task(2)
    def update_user(self):
        """更新用户"""
        user_id = random.randint(1, 1000)
        payload = {"name": f"updated_{random.randint(10000, 99999)}"}
        self.client.put(
            f"/api/users/{user_id}",
            json=payload,
            name="/api/users/[id] [PUT]"
        )

    @task(1)
    def stop_writing(self):
        self.interrupt()

# ==================== 用户定义 ====================

class WebsiteUser(HttpUser):
    """
    模拟真实用户行为：
    - 80% 的时间在浏览（读取）
    - 20% 的时间在操作（写入）
    """
    host = "http://localhost:8000"
    wait_time = between(1, 3)

    tasks = {
        UserReadTasks: 4,   # 80% 读操作
        UserWriteTasks: 1,  # 20% 写操作
    }

    def on_start(self):
        """用户启动时模拟登录"""
        response = self.client.post("/api/login", json={
            "username": "testuser",
            "password": "testpass123"
        })
        if response.status_code == 200:
            token = response.json().get("token", "")
            self.client.headers.update({
                "Authorization": f"Bearer {token}"
            })

# ==================== 事件钩子 ====================

@events.request.add_listener
def on_request(request_type, name, response_time, response_length,
               response, context, exception, **kwargs):
    """记录慢请求（响应时间 > 2 秒）"""
    if response_time > 2000:
        print(f"[慢请求] {name} 耗时 {response_time:.0f}ms")

@events.test_start.add_listener
def on_test_start(environment, **kwargs):
    """测试开始时打印信息"""
    print("=" * 50)
    print("压力测试开始")
    print(f"目标: {environment.host}")
    print("=" * 50)

@events.test_stop.add_listener
def on_test_stop(environment, **kwargs):
    """测试结束时打印信息"""
    print("=" * 50)
    print("压力测试结束")
    print("=" * 50)
```

### 10.3 执行测试

```bash
# 阶段一：冒烟测试（少量用户验证脚本正确性）
locust -f locustfile.py \
    --host=http://localhost:8000 \
    --users=5 \
    --spawn-rate=1 \
    --run-time=1m \
    --headless \
    --tags smoke \
    --csv=smoke_test

# 阶段二：负载测试（逐步增加用户）
locust -f locustfile.py \
    --host=http://localhost:8000 \
    --users=100 \
    --spawn-rate=10 \
    --run-time=5m \
    --headless \
    --csv=load_test \
    --html=load_report.html

# 阶段三：压力测试（高并发）
locust -f locustfile.py \
    --host=http://localhost:8000 \
    --users=500 \
    --spawn-rate=50 \
    --run-time=10m \
    --headless \
    --csv=stress_test \
    --html=stress_report.html
```

### 10.4 分析测试结果

**关注指标**：

| 指标 | 健康范围 | 警告阈值 |
|------|---------|---------|
| RPS（吞吐量） | 随用户增加而线性增长 | 增长放缓或下降 |
| 平均响应时间 | < 500ms | > 1000ms |
| 95% 响应时间 | < 1000ms | > 2000ms |
| 错误率 | < 1% | > 5% |
| RPS 拐点 | - | RPS 不再增长时的用户数 |

**性能拐点判断**：
- 当并发用户增加但 RPS 不再提升时，系统达到瓶颈
- 响应时间随用户数指数增长时，系统已过载
- 错误率突增时的用户数即为系统极限

### 10.5 结果输出示例

CSV 文件 `load_test_stats.csv` 内容示例：

```
"Type","Name","Request Count","Failure Count","Median Response Time","Average Response Time","Min Response Time","Max Response Time","Average Content Size","Requests/s","Failures/s","50%","95%","99%","Total Request Count","Total Failure Count"
"GET","/api/users?page=*&size=20",1523,2,45,67,12,890,1024,25.4,0.03,45,180,450,1523,2
"GET","/api/users/[id]",915,0,32,48,8,560,512,15.3,0.0,32,120,320,915,0
"POST","/api/users [POST]",189,5,120,156,45,1200,256,3.2,0.08,120,450,890,189,5
"PUT","/api/users/[id] [PUT]",126,1,98,134,38,980,128,2.1,0.02,98,380,750,126,1
```

---

## 十一、高级技巧

### 11.1 自定义负载形状（Load Shape）

通过 `LoadTestShape` 控制用户数的动态变化，模拟真实流量曲线：

```python
from locust import HttpUser, task, between
from locust import LoadTestShape

class MyUser(HttpUser):
    wait_time = between(1, 2)

    @task
    def my_task(self):
        self.client.get("/")

# 自定义负载形状
class StepLoadShape(LoadTestShape):
    """
    阶梯式负载：
    - 0~60s:   10 用户
    - 60~120s: 50 用户
    - 120~180s: 100 用户
    - 180~240s: 200 用户
    - 240s+:   测试结束
    """
    stages = [
        {"duration": 60,  "users": 10,  "spawn_rate": 5},
        {"duration": 120, "users": 50,  "spawn_rate": 10},
        {"duration": 180, "users": 100, "spawn_rate": 20},
        {"duration": 240, "users": 200, "spawn_rate": 25},
    ]

    def tick(self):
        run_time = self.get_run_time()
        for stage in self.stages:
            if run_time < stage["duration"]:
                tick_data = (stage["users"], stage["spawn_rate"])
                return tick_data
        return None  # 返回 None 结束测试
```

### 11.2 数据驱动测试

从文件读取测试数据：

```python
import csv
import random
from locust import HttpUser, task, between

# 预加载测试数据
with open("test_users.csv", "r") as f:
    reader = csv.DictReader(f)
    TEST_USERS = list(reader)

class DataDrivenUser(HttpUser):
    wait_time = between(1, 3)

    def on_start(self):
        # 每个虚拟用户随机选择一个测试账号
        self.test_user = random.choice(TEST_USERS)
        self.client.post("/api/login", json={
            "username": self.test_user["username"],
            "password": self.test_user["password"]
        })

    @task
    def get_profile(self):
        self.client.get(f"/api/users/{self.test_user['id']}")
```

### 11.3 自定义事件统计

```python
from locust import HttpUser, task, events
import time

class MyUser(HttpUser):
    @task
    def custom_metric_task(self):
        start_time = time.time()
        # 执行一些自定义逻辑
        response = self.client.get("/api/data")
        processing_time = (time.time() - start_time) * 1000

        # 发送自定义事件
        events.request.fire(
            request_type="CUSTOM",
            name="data_processing",
            response_time=processing_time,
            response_length=len(response.content),
            response=response,
            exception=None,
        )
```

---

## 十二、常见问题与最佳实践

### 12.1 常见问题

**Q1: 测试机 CPU 已满但 RPS 很低？**

检查是否在请求回调中做了 CPU 密集操作（如大量 JSON 解析）。考虑将 Worker 分布到多台机器。

**Q2: 报错 "Too many open files"？**

Linux 下需要调大文件描述符限制：
```bash
ulimit -n 65536
```

**Q3: 如何测试需要认证的接口？**

在 `on_start()` 中登录并保存 token，后续请求自动携带。

**Q4: 如何模拟不同的用户角色？**

创建多个 User 类，设置不同的权重：
```python
class AdminUser(HttpUser):
    weight = 1  # 10% 管理员
    # ...

class NormalUser(HttpUser):
    weight = 9  # 90% 普通用户
    # ...
```

### 12.2 最佳实践

1. **先小后大**：先用少量用户验证脚本正确性，再逐步增加负载
2. **独立环境**：压测环境与开发/生产环境隔离
3. **监控服务端**：压测时同步监控服务器 CPU、内存、IO 等指标
4. **设置思考时间**：`wait_time` 模拟真实用户行为，避免不切实际的请求速率
5. **使用 Tag**：便于分阶段执行不同类型的测试
6. **结果持久化**：使用 `--csv` 和 `--html` 保存结果，便于对比分析
7. **CI/CD 集成**：在流水线中加入性能测试门禁

---

## 十三、Locust 与 JMeter 选型指南

### 13.1 选 Locust 的场景

- 团队 Python 技术栈，追求脚本可维护性
- 主要测试 HTTP/REST API
- 需要自定义复杂的用户行为逻辑
- 希望轻量级部署，快速上手
- 需要灵活的分布式扩展

### 13.2 选 JMeter 的场景

- 需要测试多种协议（JDBC、FTP、SMTP、WebSocket 等）
- 团队习惯 GUI 操作
- 企业已有 JMeter 基础设施和经验积累
- 需要与 BeanShell/JSR223 脚本深度集成
- 需要丰富的第三方插件支持

### 13.3 结合使用

实际项目中两者可以互补：
- Locust 用于开发阶段的快速 API 验证
- JMeter 用于正式的、多协议的系统级性能测试
- 两者结果可以交叉验证，提高测试可信度

---

## 总结

| 章节 | 核心知识点 |
|------|-----------|
| 安装 | `pip install locust`，默认文件 `locustfile.py` |
| HttpUser | 虚拟用户基类，包含 `client`、`wait_time`、`host` |
| Task | `@task(weight)` 定义任务及权重 |
| Tag | `@tag('name')` 标签分组，命令行 `--tags` 过滤 |
| 请求与断言 | `self.client` 发请求，`catch_response=True` 自定义断言 |
| 事件处理 | `on_start()` 登录初始化，`on_stop()` 清理资源 |
| TaskSet | 组织复杂业务流程，`interrupt()` 返回父级 |
| 分布式 | `--master` / `--worker`，Docker 部署 |
| Web UI | 实时监控 RPS、响应时间、错误率 |
| 无头模式 | `--headless --csv --html` 用于 CI/CD |

掌握 Locust 后，你可以用纯 Python 代码构建灵活、可维护的性能测试脚本，无论是日常的接口性能验证还是正式的压力测试，都能得心应手。
