# Postman 与 JMeter 接口测试

## 学习目标

- 掌握 Postman 的核心功能：环境变量、脚本编写、批量执行与命令行运行
- 掌握 JMeter 的核心功能：HTTP 请求、断言、关联、参数化与 CSV 数据驱动
- 理解 Postman / JMeter / Python 代码三种接口测试方式的优劣，能在实际项目中合理选型

---

## 第一部分：Postman 接口测试

### 1.1 Postman 简介

Postman 是一款流行的 API 开发与测试工具，提供图形化界面，支持发送 HTTP 请求、编写测试脚本、管理测试集合。它适合接口调试、探索性测试以及中小规模的接口自动化。

**安装方式：** 前往 [https://www.postman.com/downloads/](https://www.postman.com/downloads/) 下载桌面版即可。

### 1.2 环境变量（Environment Variables）

在实际项目中，接口的域名、端口、Token 等信息会随环境切换（开发、测试、生产）。Postman 通过环境变量机制解决这个问题。

**创建环境：**

1. 点击右上角 "Environment" -> "Create Environment"
2. 命名为 `TestEnv`，添加以下变量：

| 变量名            | 初始值 (Initial Value)        | 当前值 (Current Value)        |
| ----------------- | ----------------------------- | ----------------------------- |
| `base_url`        | `http://localhost:8080`       | `http://localhost:8080`       |
| `admin_token`     | `your_token_here`             | `your_token_here`             |
| `user_id`         | `1001`                        | `1001`                        |

**在请求中使用变量：**

```
GET {{base_url}}/api/users/{{user_id}}

Headers:
  Authorization: Bearer {{admin_token}}
```

双花括号 `{{variable_name}}` 是 Postman 的变量引用语法。发送请求时，Postman 会自动替换为当前环境中的值。

**通过脚本设置变量：**

```javascript
// 在 Tests 或 Pre-request Script 中设置
pm.environment.set("user_id", "2002");

// 获取变量值
let token = pm.environment.get("admin_token");

// 设置全局变量（所有环境共享）
pm.globals.set("global_var", "some_value");

// 清除变量
pm.environment.unset("user_id");
```

### 1.3 Pre-request Script（前置脚本）

Pre-request Script 在请求发送之前执行，常用于：准备测试数据、生成签名、计算时间戳、动态设置请求参数。

**示例：生成带时间戳的请求头**

```javascript
// 生成当前时间戳（毫秒）
let timestamp = new Date().getTime();
pm.environment.set("timestamp", timestamp.toString());

// 生成随机字符串作为 nonce
let nonce = Math.random().toString(36).substring(2, 15);
pm.environment.set("nonce", nonce);

// 拼接签名字符串（假设接口需要 HMAC 签名）
let signStr = `app_id=myapp&timestamp=${timestamp}&nonce=${nonce}`;
// 注意：Postman 内置的 crypto-js 库可以用于 HMAC 计算
// let CryptoJS = require('crypto-js');
// let signature = CryptoJS.HmacSHA256(signStr, "secret_key").toString();
// pm.environment.set("signature", signature);

console.log("Pre-request: timestamp =", timestamp, "nonce =", nonce);
```

**示例：从上一个接口的响应中提取数据作为下一个接口的输入**

```javascript
// 假设前置请求已经执行，此处检查变量是否存在
let userId = pm.environment.get("created_user_id");
if (!userId) {
    console.warn("Warning: created_user_id is not set. Please run the create user request first.");
}
```

### 1.4 Tests 脚本（断言与后置处理）

Tests 脚本在请求收到响应后执行，用于验证响应结果和提取数据。

**示例：完整的断言集合**

```javascript
// ========== 状态码断言 ==========
pm.test("状态码为 200", function () {
    pm.response.to.have.status(200);
});

pm.test("状态码在 2xx 范围", function () {
    pm.response.to.be.success;  // 2xx
});

// ========== 响应体断言 ==========
pm.test("响应体包含特定字段", function () {
    let jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("code");
    pm.expect(jsonData).to.have.property("data");
    pm.expect(jsonData).to.have.property("message");
});

pm.test("业务状态码为 0（成功）", function () {
    let jsonData = pm.response.json();
    pm.expect(jsonData.code).to.eql(0);
});

pm.test("返回的用户列表不为空", function () {
    let jsonData = pm.response.json();
    pm.expect(jsonData.data).to.be.an("array");
    pm.expect(jsonData.data.length).to.be.above(0);
});

pm.test("第一个用户的名称正确", function () {
    let jsonData = pm.response.json();
    pm.expect(jsonData.data[0].name).to.eql("张三");
});

// ========== 响应头断言 ==========
pm.test("响应头包含 Content-Type", function () {
    pm.response.to.have.header("Content-Type", "application/json");
});

// ========== 响应时间断言 ==========
pm.test("响应时间小于 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// ========== 响应体字符串匹配 ==========
pm.test("响应体包含 success 关键字", function () {
    pm.expect(pm.response.text()).to.include("success");
});

pm.test("响应体匹配正则表达式", function () {
    pm.expect(pm.response.text()).to.match(/"code"\s*:\s*\d+/);
});

// ========== 提取数据供后续请求使用 ==========
// 从响应中提取 user_id 并保存到环境变量
let jsonData = pm.response.json();
if (jsonData.data && jsonData.data.id) {
    pm.environment.set("created_user_id", jsonData.data.id.toString());
    console.log("提取到 user_id:", jsonData.data.id);
}
```

### 1.5 Collection Runner（集合运行器）

Collection Runner 允许批量执行一个 Collection 中的所有请求，并生成测试报告。

**操作步骤：**

1. 将相关请求组织到一个 Collection 中（如 `用户管理接口`）
2. 点击 Collection 旁边的 "..." -> "Run collection"
3. 在 Runner 界面中配置：
   - **Iterations：** 执行轮次（默认 1，数据驱动时设为数据行数）
   - **Delay：** 请求间隔（毫秒），避免过快被限流
   - **Data：** 上传 CSV 或 JSON 数据文件（用于数据驱动）
   - **Save responses：** 是否保存响应体
4. 点击 "Run" 开始执行

**CSV 数据驱动示例：**

准备 `users.csv` 文件：

```csv
username,password,expected_code
admin,admin123,0
testuser,test456,0
invalid_user,wrong,1001
```

在请求的 Body 中引用 CSV 数据：

```json
{
    "username": "{{username}}",
    "password": "{{password}}"
}
```

在 Tests 中使用 CSV 数据进行断言：

```javascript
pm.test("业务状态码符合预期", function () {
    let jsonData = pm.response.json();
    // data 是 CSV 文件中的列名，通过 pm.iterationData.get() 获取
    let expectedCode = parseInt(pm.iterationData.get("expected_code"));
    pm.expect(jsonData.code).to.eql(expectedCode);
});
```

### 1.6 Newman 命令行运行

Newman 是 Postman 的命令行工具，可以在没有 GUI 的环境中运行 Postman 集合，适用于 CI/CD 集成。

**安装 Newman：**

```bash
npm install -g newman
```

**导出 Collection：**

在 Postman 中，点击 Collection -> "..." -> "Export"，保存为 `user_api_collection.json`。

**导出 Environment：**

点击 Environment -> "..." -> "Export"，保存为 `test_environment.json`。

**基本运行命令：**

```bash
# 运行集合
newman run user_api_collection.json -e test_environment.json

# 指定迭代次数
newman run user_api_collection.json -e test_environment.json -n 3

# 使用 CSV 数据文件
newman run user_api_collection.json -e test_environment.json -d users.csv

# 设置请求间隔（毫秒）
newman run user_api_collection.json -e test_environment.json --delay-request 1000

# 禁用 SSL 验证
newman run user_api_collection.json --insecure

# 设置超时（毫秒）
newman run user_api_collection.json --timeout-request 5000 --timeout-script 10000
```

**生成 HTML 报告：**

```bash
# 先安装 HTML 报告插件
npm install -g newman-reporter-htmlextra

# 运行并生成报告
newman run user_api_collection.json \
    -e test_environment.json \
    -r htmlextra \
    --reporter-htmlextra-export report.html \
    --reporter-htmlextra-title "用户管理接口测试报告" \
    --reporter-htmlextra-browserTitle "API Test Report"
```

**生成 JUnit XML 报告（可集成到 Jenkins）：**

```bash
newman run user_api_collection.json \
    -e test_environment.json \
    -r junit \
    --reporter-junit-export results/junit-report.xml
```

**在 CI/CD 中的典型用法（Shell 脚本封装）：**

```bash
#!/bin/bash
# run_api_tests.sh

COLLECTION="postman/user_api_collection.json"
ENVIRONMENT="postman/test_environment.json"
REPORT_DIR="reports"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

mkdir -p "$REPORT_DIR"

echo "=== 开始执行接口自动化测试 ==="
echo "时间: $(date)"

newman run "$COLLECTION" \
    -e "$ENVIRONMENT" \
    -n 1 \
    --delay-request 200 \
    -r cli,htmlextra,junit \
    --reporter-htmlextra-export "$REPORT_DIR/api_report_${TIMESTAMP}.html" \
    --reporter-junit-export "$REPORT_DIR/junit_${TIMESTAMP}.xml" \
    --suppress-exit-code

EXIT_CODE=$?

echo "=== 测试完成，退出码: $EXIT_CODE ==="
echo "报告路径: $REPORT_DIR/api_report_${TIMESTAMP}.html"

exit $EXIT_CODE
```

---

## 第二部分：JMeter 接口测试

### 2.1 JMeter 简介

Apache JMeter 是一款开源的性能与功能测试工具，最初为 Web 应用压力测试设计，现在广泛用于接口测试。它通过图形化界面构建测试计划，支持丰富的插件生态。

**安装步骤：**

1. 确保已安装 JDK 8 或以上版本
2. 前往 [https://jmeter.apache.org/download_jmeter.cgi](https://jmeter.apache.org/download_jmeter.cgi) 下载二进制包
3. 解压后运行 `bin/jmeter.bat`（Windows）或 `bin/jmeter.sh`（Linux/Mac）

**重要提示：** JMeter 的 GUI 模式用于调试和设计测试计划，实际执行压测或批量测试时应使用命令行模式。

### 2.2 HTTP 请求配置

**测试计划结构：**

```
测试计划 (Test Plan)
├── 线程组 (Thread Group)
│   ├── HTTP 请求默认值 (HTTP Request Defaults)
│   ├── HTTP 信息头管理器 (HTTP Header Manager)
│   ├── HTTP 请求 - 登录
│   │   ├── JSON 断言 (JSON Assertion)
│   │   └── 正则表达式提取器 (Regex Extractor)
│   ├── HTTP 请求 - 查询用户
│   │   └── JSON 断言
│   └── HTTP 请求 - 修改用户
│       └── JSON 断言
└── 查看结果树 (View Results Tree)
```

**HTTP 请求默认值（避免重复配置）：**

添加路径：线程组 -> 添加 -> 配置元件 -> HTTP 请求默认值

| 字段     | 值                            |
| -------- | ----------------------------- |
| 协议     | `http`                        |
| 服务器名 | `localhost`                   |
| 端口     | `8080`                        |
| Content-Type | `application/json`        |

**HTTP 请求配置：**

添加路径：线程组 -> 添加 -> 取样器 -> HTTP 请求

```
方法: POST
路径: /api/users/login
Body Data:
{
    "username": "admin",
    "password": "admin123"
}
```

**HTTP 信息头管理器：**

添加路径：线程组 -> 添加 -> 配置元件 -> HTTP 信息头管理器

| 名称             | 值                   |
| ---------------- | -------------------- |
| `Content-Type`   | `application/json`   |
| `Authorization`  | `Bearer ${token}`    |

### 2.3 断言（Assertions）

断言用于验证响应是否符合预期，是接口测试的核心。

**响应断言（Response Assertion）：**

添加路径：HTTP 请求 -> 添加 -> 断言 -> 响应断言

| 配置项       | 值                          |
| ------------ | --------------------------- |
| 测试字段     | 响应文本 (Response Text)    |
| 模式匹配规则 | 包含 (Contains)             |
| 测试模式     | `"code":0`                  |

可选的匹配规则：
- **Contains：** 包含指定文本
- **Matches：** 正则完全匹配
- **Equals：** 完全相等
- **Substring：** 子字符串（与 Contains 类似）
- **Not：** 取反

**JSON 断言（JSON Assertion）：**

添加路径：HTTP 请求 -> 添加 -> 断言 -> JSON 断言

| 配置项             | 值                |
| ------------------ | ----------------- |
| Assert JSON Path   | `$.code`          |
| Expected Value     | `0`               |
| Additionally Assert Value | 勾选      |
| Match as Regular Expression | 不勾选  |

常用 JSON Path 示例：

```
$.code                          → 根节点的 code 字段
$.data.name                     → data 对象下的 name 字段
$.data[0].id                    → data 数组第一个元素的 id
$.data.length()                 → data 数组长度
$.data[?(@.status=='active')]   → data 中 status 为 active 的元素
```

**持续时间断言（Duration Assertion）：**

添加路径：HTTP 请求 -> 添加 -> 断言 -> 持续时间断言

| 配置项           | 值       |
| ---------------- | -------- |
| 持续时间（毫秒） | `500`    |

确保响应时间在 500ms 以内，否则断言失败。

**大小断言（Size Assertion）：**

验证响应体大小在合理范围内。

| 配置项         | 值      |
| -------------- | ------- |
| 响应字段       | 完整响应 |
| 类型           | <=      |
| 大小（字节）   | `10240` |

### 2.4 关联（Correlation）

关联是指从上一个请求的响应中提取数据，传递给下一个请求使用。这是接口测试中最常见的需求之一。

**方式一：正则表达式提取器（Regular Expression Extractor）**

添加路径：HTTP 请求 -> 添加 -> 后置处理器 -> 正则表达式提取器

| 配置项         | 值                                  |
| -------------- | ----------------------------------- |
| 引用名称       | `token`                             |
| 正则表达式     | `"token"\s*:\s*"(.+?)"`            |
| 模板           | `$1$`                               |
| 匹配数字       | `0`（随机）/ `1`（第一个）          |
| 默认值         | `NOT_FOUND`                         |

正则表达式说明：
- `(.+?)` 是捕获组，`$1$` 表示引用第一个捕获组
- `.+?` 非贪婪匹配，避免匹配过多内容
- `\s*` 匹配任意空白字符

测试正则：可以在 "查看结果树" 中选择某个结果，点击 "RegExp Tester" 标签测试正则表达式是否正确。

**方式二：JSON 提取器（JSON Extractor）—— 推荐**

添加路径：HTTP 请求 -> 添加 -> 后置处理器 -> JSON 提取器

| 配置项         | 值                   |
| -------------- | -------------------- |
| 变量名称       | `token`              |
| JSON Path 表达式 | `$.data.token`     |
| 匹配数字       | `0`                  |
| 默认值         | `NOT_FOUND`          |
| Compute concatenation | 不勾选        |

多个变量同时提取：

| 变量名称   | JSON Path 表达式       | 匹配数字 |
| ---------- | ---------------------- | -------- |
| `user_id`  | `$.data.id`            | `0`      |
| `username` | `$.data.name`          | `0`      |
| `role`     | `$.data.roles[0]`      | `0`      |

**在后续请求中使用提取的变量：**

在 HTTP 请求中使用 `${变量名}` 语法引用：

```
GET /api/users/${user_id}

Headers:
  Authorization: Bearer ${token}
```

**完整示例：登录后查询用户**

```
请求1 - 登录:
  POST /api/users/login
  Body: {"username": "admin", "password": "admin123"}
  后置处理器 - JSON 提取器:
    变量: token, 表达式: $.data.token

请求2 - 查询用户详情:
  GET /api/users/1001
  Header: Authorization: Bearer ${token}
  断言: JSON 断言 $.code == 0
```

### 2.5 参数化

JMeter 支持多种参数化方式。

**方式一：用户定义的变量（User Defined Variables）**

添加路径：线程组 -> 添加 -> 配置元件 -> 用户定义的变量

| 名称       | 值                     |
| ---------- | ---------------------- |
| `base_url` | `localhost`            |
| `port`     | `8080`                 |
| `username` | `admin`                |

**方式二：函数助手（Function Helper）**

JMeter 内置了大量函数，通过菜单 "工具" -> "函数助手对话框" 可以生成函数调用字符串。

常用函数：

```
${__RandomString(10,abcdefghijklmnopqrstuvwxyz)}  → 随机字符串
${__Random(1000,9999)}                            → 随机数字
${__time(yyyy-MM-dd HH:mm:ss)}                   → 当前时间
${__timeShift(yyyy-MM-dd,,P1D)}                   → 一天后的日期
${__UUID}                                         → 生成 UUID
${__threadNum}                                    → 当前线程号
${__iterationNum}                                 → 当前迭代号
```

在请求中使用：

```json
{
    "username": "testuser_${__Random(1000,9999)}",
    "email": "user_${__RandomString(5,abc)}@test.com",
    "create_time": "${__time(yyyy-MM-dd HH:mm:ss)}"
}
```

**方式三：CSV Data Set Config（数据驱动）—— 重点**

这是 JMeter 最常用的数据驱动方式，将测试数据存储在 CSV 文件中，运行时逐行读取。

### 2.6 CSV Data Set Config 详解

**准备 CSV 文件 `test_users.csv`：**

```csv
username,password,expected_code,expected_msg
admin,admin123,0,success
testuser,test456,0,success
invalid_user,wrongpwd,1001,用户名或密码错误
,admin123,1002,用户名不能为空
admin,,1003,密码不能为空
```

**配置 CSV Data Set Config：**

添加路径：线程组 -> 添加 -> 配置元件 -> CSV Data Set Config

| 配置项             | 值                                          |
| ------------------ | ------------------------------------------- |
| Filename           | `test_data/test_users.csv`                  |
| File Encoding      | `UTF-8`                                     |
| Variable Names     | `username,password,expected_code,expected_msg` |
| Delimiter          | `,`                                         |
| Allow Quoted Data? | `True`（允许带引号的数据）                  |
| Recycle on EOF?    | `False`（数据用完后不再循环）               |
| Stop Thread on EOF?| `True`（数据用完后停止线程）                |
| Sharing Mode       | `All threads`（所有线程共享）               |

**在请求中引用 CSV 变量：**

```json
// HTTP 请求 Body
{
    "username": "${username}",
    "password": "${password}"
}
```

**在断言中引用 CSV 变量：**

JSON 断言配置：

| 配置项             | 值                    |
| ------------------ | --------------------- |
| JSON Path          | `$.code`              |
| Expected Value     | `${expected_code}`    |

响应断言配置：

| 配置项       | 值                    |
| ------------ | --------------------- |
| 测试字段     | 响应文本              |
| 匹配规则     | Contains              |
| 测试模式     | `${expected_msg}`     |

**线程组配置配合 CSV：**

| 配置项           | 值                          |
| ---------------- | --------------------------- |
| 线程数           | `1`（串行执行每一行数据）   |
| 循环次数         | `Forever` 或足够大的数字    |
| 调度器           | 不勾选                      |

### 2.7 JMeter 命令行运行

**基本命令：**

```bash
# 非 GUI 模式运行
jmeter -n -t test_plan.jmx -l results/result.jtl

# 指定日志文件
jmeter -n -t test_plan.jmx -l results/result.jtl -j results/jmeter.log

# 设置全局属性（覆盖测试计划中的变量）
jmeter -n -t test_plan.jmx -l results/result.jtl -Jbase_url=192.168.1.100 -Jport=9090

# 生成 HTML 报告
jmeter -n -t test_plan.jmx -l results/result.jtl -e -o results/html_report/
```

参数说明：
- `-n`：非 GUI 模式
- `-t`：测试计划文件路径
- `-l`：结果文件路径
- `-e`：在负载测试后生成报告
- `-o`：报告输出目录（必须为空目录或不存在的目录）
- `-J`：设置 Java 系统属性（可在测试计划中通过 `${__P(property_name)}` 引用）

**在测试计划中引用命令行参数：**

```
服务器名称: ${__P(base_url,localhost)}
端口: ${__P(port,8080)}
```

第二个参数是默认值，当命令行未传入时使用。

**Shell 脚本封装：**

```bash
#!/bin/bash
# run_jmeter_tests.sh

JMETER_HOME="/opt/apache-jmeter-5.6"
TEST_PLAN="jmeter/test_plan.jmx"
RESULTS_DIR="results"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

mkdir -p "$RESULTS_DIR/$TIMESTAMP"

echo "=== 开始 JMeter 接口测试 ==="
$JMETER_HOME/bin/jmeter -n \
    -t "$TEST_PLAN" \
    -l "$RESULTS_DIR/$TIMESTAMP/result.jtl" \
    -j "$RESULTS_DIR/$TIMESTAMP/jmeter.log" \
    -e -o "$RESULTS_DIR/$TIMESTAMP/html_report" \
    -Jbase_url=localhost \
    -Jport=8080

echo "=== 测试完成 ==="
echo "HTML 报告: $RESULTS_DIR/$TIMESTAMP/html_report/index.html"
```

### 2.8 JMeter 接口测试实战：用户管理 CRUD

下面是一个完整的用户管理接口测试示例。

**测试计划结构：**

```
测试计划
├── HTTP 请求默认值 (base_url: localhost, port: 8080)
├── HTTP 信息头管理器 (Content-Type: application/json)
├── 线程组 - 用户管理接口测试
│   ├── CSV Data Set Config (test_users.csv)
│   │
│   ├── 1. 创建用户
│   │   ├── HTTP 请求: POST /api/users
│   │   │   Body: {"name":"${name}","email":"${email}"}
│   │   ├── JSON 断言: $.code == 0
│   │   ├── JSON 断言: $.data.id 存在
│   │   └── JSON 提取器: user_id = $.data.id
│   │
│   ├── 2. 查询用户
│   │   ├── HTTP 请求: GET /api/users/${user_id}
│   │   ├── 响应断言: 包含 ${name}
│   │   └── JSON 断言: $.code == 0
│   │
│   ├── 3. 修改用户
│   │   ├── HTTP 请求: PUT /api/users/${user_id}
│   │   │   Body: {"name":"${name}_updated"}
│   │   └── JSON 断言: $.code == 0
│   │
│   └── 4. 删除用户
│       ├── HTTP 请求: DELETE /api/users/${user_id}
│       └── JSON 断言: $.code == 0
│
└── 监听器
    ├── 查看结果树
    ├── 汇总报告 (Summary Report)
    └── 聚合报告 (Aggregate Report)
```

**CSV 文件 `test_users.csv`：**

```csv
name,email
张三,zhangsan@test.com
李四,lisi@test.com
王五,wangwu@test.com
```

**JMeter 测试计划 XML（可直接导入）关键节点说明：**

JMeter 的 `.jmx` 文件是 XML 格式，以下展示关键配置节点的结构（了解即可，通常通过 GUI 操作）：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<jmeterTestPlan version="1.2">
  <hashTree>
    <TestPlan guiclass="TestPlanGui" testclass="TestPlan" testname="用户管理接口测试">
      <elementProp name="TestPlan.user_defined_variables" elementType="Arguments"/>
    </TestPlan>
    <hashTree>
      <ThreadGroup guiclass="ThreadGroupGui" testclass="ThreadGroup" testname="用户管理线程组">
        <stringProp name="ThreadGroup.num_threads">1</stringProp>
        <stringProp name="ThreadGroup.ramp_time">1</stringProp>
        <boolProp name="ThreadGroup.scheduler">false</boolProp>
        <stringProp name="ThreadGroup.duration"></stringProp>
        <stringProp name="ThreadGroup.loops">-1</stringProp>
      </ThreadGroup>
      <hashTree>
        <!-- CSV Data Set Config -->
        <CSVDataSet guiclass="TestBeanGUI" testclass="CSVDataSet" testname="CSV 用户数据">
          <stringProp name="filename">test_data/test_users.csv</stringProp>
          <stringProp name="fileEncoding">UTF-8</stringProp>
          <stringProp name="variableNames">name,email</stringProp>
          <stringProp name="delimiter">,</stringProp>
          <boolProp name="quotedData">true</boolProp>
          <boolProp name="recycle">false</boolProp>
          <boolProp name="stopThread">true</boolProp>
          <stringProp name="shareMode">shareMode.all</stringProp>
        </CSVDataSet>

        <!-- HTTP 请求 - 创建用户 -->
        <HTTPSamplerProxy guiclass="HttpTestSampleGui" testclass="HTTPSamplerProxy" testname="1. 创建用户">
          <stringProp name="HTTPSampler.domain">localhost</stringProp>
          <stringProp name="HTTPSampler.port">8080</stringProp>
          <stringProp name="HTTPSampler.path">/api/users</stringProp>
          <stringProp name="HTTPSampler.method">POST</stringProp>
          <boolProp name="HTTPSampler.postBodyRaw">true</boolProp>
          <elementProp name="HTTPsampler.Arguments" elementType="Arguments">
            <collectionProp name="Arguments.arguments">
              <elementProp name="" elementType="HTTPArgument">
                <stringProp name="Argument.value">{"name":"${name}","email":"${email}"}</stringProp>
              </elementProp>
            </collectionProp>
          </elementProp>
        </HTTPSamplerProxy>
        <hashTree>
          <!-- JSON 断言 -->
          <JSONPathAssertion guiclass="JSONPathAssertionGui" testclass="JSONPathAssertion" testname="断言业务状态码">
            <stringProp name="JSON_PATH">$.code</stringProp>
            <stringProp name="EXPECTED_VALUE">0</stringProp>
            <boolProp name="JSONVALIDATION">true</boolProp>
          </JSONPathAssertion>
          <!-- JSON 提取器 -->
          <JSONPostProcessor guiclass="TestBeanGUI" testclass="JSONPostProcessor" testname="提取用户ID">
            <stringProp name="referenceNames">user_id</stringProp>
            <stringProp name="jsonPathExprs">$.data.id</stringProp>
            <stringProp name="match_numbers">0</stringProp>
            <stringProp name="defaultValues">NOT_FOUND</stringProp>
          </JSONPostProcessor>
        </hashTree>
      </hashTree>
    </hashTree>
  </hashTree>
</jmeterTestPlan>
```

---

## 第三部分：Postman / JMeter / Python 代码 三种方式对比

### 3.1 综合对比表

| 维度             | Postman                    | JMeter                      | Python 代码                |
| ---------------- | -------------------------- | --------------------------- | -------------------------- |
| **上手难度**     | 低，图形化界面友好         | 中等，概念较多              | 较高，需要编程基础         |
| **学习曲线**     | 平缓                       | 中等                        | 较陡（需掌握框架）         |
| **适用场景**     | 接口调试、探索性测试       | 接口功能测试、性能测试      | 复杂业务逻辑、深度集成     |
| **数据驱动**     | CSV/JSON 文件、Runner      | CSV Data Set Config 非常成熟 | 完全灵活，任意数据源       |
| **断言能力**     | JavaScript 断言，够用      | 多种断言器，较全面          | 任意复杂断言逻辑           |
| **关联能力**     | 脚本提取 + 环境变量        | 正则/JSON 提取器            | 代码自由处理               |
| **CI/CD 集成**   | Newman 命令行              | JMeter 命令行               | pytest 直接集成            |
| **报告**         | Newman HTML 报告           | JMeter HTML 报告            | Allure / HTML 报告         |
| **性能测试**     | 不支持                     | 核心能力                    | 需借助 Locust 等库         |
| **维护成本**     | 中等（集合膨胀后难管理）   | 中等（XML 文件不易维护）    | 低（代码结构化管理）       |
| **团队协作**     | Postman Cloud（收费）      | 文件版本控制                | Git 版本控制               |
| **扩展性**       | 有限（依赖插件）           | 插件丰富                    | 无限（Python 生态）        |
| **跨平台**       | 桌面端 + Web               | Java 跨平台                 | 完全跨平台                 |
| **费用**         | 免费版功能有限，团队版收费 | 完全免费开源                | 完全免费                   |

### 3.2 各方式适用场景详解

**Postman 最佳适用场景：**

1. **接口开发阶段的快速调试：** 开发人员或测试人员需要快速验证某个接口是否正常工作，Postman 的图形化界面最为便捷。
2. **探索性测试：** 在不了解接口的情况下，通过 Postman 逐步探索接口行为。
3. **简单的回归测试：** 接口数量不多（几十个以内），逻辑相对简单，用 Collection Runner 或 Newman 即可覆盖。
4. **团队共享接口文档：** Postman Collection 本身可以作为接口文档使用。
5. **非技术人员参与测试：** 产品、运营等角色可以通过 Postman 简单地调用接口验证数据。

**JMeter 最佳适用场景：**

1. **接口功能测试与性能测试并行：** 同一套测试计划既能做功能验证，又能做压力测试。
2. **大量数据驱动测试：** CSV Data Set Config 处理大规模数据驱动非常成熟。
3. **需要复杂关联的场景：** 多接口有数据依赖时，正则提取器和 JSON 提取器配合使用。
4. **非 GUI 批量执行：** 命令行模式适合在服务器上无人值守运行。
5. **需要模拟多用户并发：** 线程组可以轻松配置并发用户数、循环次数、启动时间等。

**Python 代码最佳适用场景：**

1. **复杂业务逻辑测试：** 需要条件判断、循环、动态生成数据等复杂逻辑。
2. **深度系统集成：** 需要操作数据库验证数据、调用消息队列、操作文件系统等。
3. **长期维护的自动化项目：** 代码结构化管理，易于重构和扩展。
4. **团队有较强开发能力：** 测试工程师具备 Python 编程能力，能够编写和维护代码框架。
5. **定制化需求：** 自定义报告、特殊认证逻辑、自定义协议等。
6. **与持续集成深度集成：** pytest + Jenkins/GitHub Actions 的集成非常成熟。

### 3.3 选型建议

```
                          需求分析
                             │
                 ┌───────────┼───────────┐
                 ▼           ▼           ▼
            快速调试     功能+性能    复杂业务
            探索性测试   数据驱动     深度集成
                 │           │           │
                 ▼           ▼           ▼
             Postman      JMeter     Python 代码
            (Newman)    (命令行)     (pytest+requests)
```

**实际项目中的混合策略：**

在很多团队中，三种方式并不是非此即彼的关系，而是根据不同的测试阶段和目标混合使用：

1. **开发阶段：** 用 Postman 进行接口调试和探索
2. **测试阶段：** 用 JMeter 做接口功能测试和数据驱动测试
3. **回归阶段：** 用 Python 代码（pytest + requests）构建稳定的自动化回归测试套件
4. **发布阶段：** 用 JMeter 做性能冒烟测试

### 3.4 三种方式的代码对比

**同一个接口测试的三种实现方式对比：**

**场景：** 测试登录接口 `POST /api/users/login`，验证登录成功后返回 token。

**Postman 实现（Tests 脚本）：**

```javascript
pm.test("登录成功", function () {
    pm.response.to.have.status(200);

    let jsonData = pm.response.json();
    pm.expect(jsonData.code).to.eql(0);
    pm.expect(jsonData.data.token).to.be.a("string");
    pm.expect(jsonData.data.token.length).to.be.above(0);

    // 提取 token 供后续请求使用
    pm.environment.set("token", jsonData.data.token);
});
```

**JMeter 实现（组合配置）：**

```
HTTP 请求:
  POST /api/users/login
  Body: {"username":"${username}","password":"${password}"}

JSON 断言: $.code == 0

正则提取器: 引用名=token, 正则="token":"(.+?)"

响应断言: 响应文本包含 "token"
```

**Python 代码实现（pytest + requests）：**

```python
import pytest
import requests

BASE_URL = "http://localhost:8080"

class TestUserLogin:

    def test_login_success(self):
        """测试登录成功后返回有效 token"""
        payload = {
            "username": "admin",
            "password": "admin123"
        }
        response = requests.post(
            f"{BASE_URL}/api/users/login",
            json=payload
        )

        # 状态码断言
        assert response.status_code == 200

        data = response.json()

        # 业务状态码断言
        assert data["code"] == 0, f"期望 code=0, 实际 code={data['code']}"

        # token 存在且非空
        token = data["data"]["token"]
        assert isinstance(token, str), "token 应为字符串"
        assert len(token) > 0, "token 不应为空"

        return token  # 供后续测试使用

    @pytest.mark.parametrize("username,password,expected_code", [
        ("admin", "admin123", 0),
        ("testuser", "test456", 0),
        ("invalid_user", "wrongpwd", 1001),
        ("", "admin123", 1002),
        ("admin", "", 1003),
    ])
    def test_login_data_driven(self, username, password, expected_code):
        """数据驱动的登录测试"""
        payload = {
            "username": username,
            "password": password
        }
        response = requests.post(
            f"{BASE_URL}/api/users/login",
            json=payload
        )

        assert response.status_code == 200
        data = response.json()
        assert data["code"] == expected_code, \
            f"用户 {username}: 期望 code={expected_code}, 实际 code={data['code']}"
```

从上面的对比可以看出：
- **Postman** 最简洁，适合快速验证
- **JMeter** 通过配置组合实现，适合批量执行
- **Python 代码** 最灵活，可以实现任意复杂的逻辑

---

## 第四部分：实战练习

### 练习 1：Postman 练习

1. 创建一个 Collection，包含以下请求：
   - 用户登录（POST /api/users/login）
   - 查询用户列表（GET /api/users）
   - 创建用户（POST /api/users）
   - 查询单个用户（GET /api/users/{id}）
   - 修改用户（PUT /api/users/{id}）
   - 删除用户（DELETE /api/users/{id}）
2. 为每个请求添加 Tests 断言脚本
3. 实现请求间的关联（登录后提取 token，创建用户后提取 id）
4. 使用 Collection Runner 批量执行
5. 使用 Newman 命令行执行并生成 HTML 报告

### 练习 2：JMeter 练习

1. 创建测试计划，包含上述 CRUD 接口的测试
2. 配置 JSON 提取器实现接口间关联
3. 使用 CSV Data Set Config 实现数据驱动
4. 为每个请求添加 JSON 断言
5. 使用命令行模式执行并生成 HTML 报告

### 练习 3：对比练习

1. 选择同一个接口场景，分别用 Postman、JMeter、Python 三种方式实现
2. 记录每种方式的实现时间、代码/配置量、易用性感受
3. 总结各自的优缺点，形成个人的选型标准

---

## 常见问题与排错

### Postman 常见问题

**Q: 环境变量设置了但请求中没有生效？**
A: 确认右上角已选择了正确的 Environment。变量引用使用双花括号 `{{var_name}}`，而不是单花括号。

**Q: Newman 执行结果与 Postman 中不一致？**
A: 检查导出的 Environment 文件中 Current Value 是否包含正确的值。Postman 导出时只会包含 Initial Value，Current Value 需要手动设置后重新导出。

**Q: Pre-request Script 中无法使用某些 Node.js 模块？**
A: Postman 内置了有限的 Node.js 模块（如 `crypto-js`、`lodash` 等）。不支持的模块需要通过 Postman Sandbox 的方式引入。

### JMeter 常见问题

**Q: 中文乱码？**
A: 在 CSV Data Set Config 中设置 File Encoding 为 `UTF-8`。在 HTTP 请求中确保 Content-Type 包含 `charset=UTF-8`。

**Q: JSON 提取器提取不到值？**
A: 在 "查看结果树" 中检查响应体的实际格式。使用 JSON Path Tester（查看结果树 -> JSON Path Tester）测试 JSON Path 表达式是否正确。

**Q: 命令行执行报 "OOM"（内存溢出）？**
A: 修改 `bin/jmeter.sh` 或 `bin/jmeter.bat` 中的 JVM 参数：

```bash
# jmeter.sh
HEAP="-Xms512m -Xmx2g"
```

**Q: CSV 数据用完后测试没有停止？**
A: 确认 CSV Data Set Config 中 `Recycle on EOF?` 设置为 `False`，`Stop Thread on EOF?` 设置为 `True`。

---

## 总结

| 选择建议       | 推荐工具                     |
| -------------- | ---------------------------- |
| 快速调试接口   | Postman                      |
| 探索性测试     | Postman                      |
| 接口功能测试   | JMeter 或 Python             |
| 数据驱动测试   | JMeter 或 Python（pytest参数化） |
| 性能测试       | JMeter                       |
| CI/CD 集成     | Newman / JMeter 命令行 / pytest |
| 长期自动化维护 | Python 代码（pytest + requests） |
| 团队协作       | Git + Python（最灵活）       |

接口测试工具没有绝对的好坏，关键是根据项目实际情况和团队技术栈选择合适的工具。建议测试工程师三种工具都掌握基本使用，在实际项目中灵活组合运用。
