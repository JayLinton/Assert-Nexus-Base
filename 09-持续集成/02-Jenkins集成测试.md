# Jenkins 集成测试实战指南

> 面向测试工程师的 Jenkins 持续集成完整教程，涵盖从安装部署到 Pipeline 实战的全流程。

---

## 一、Jenkins 简介

Jenkins 是一个开源的自动化服务器，广泛用于持续集成（CI）和持续交付（CD）。对于测试工程师而言，Jenkins 可以帮助我们：

- 定时或事件驱动地自动执行测试用例
- 自动生成并展示测试报告（如 Allure）
- 构建失败时自动发送邮件通知
- 与代码仓库联动，实现提交即测试

---

## 二、Jenkins 安装（Docker 方式）

### 2.1 环境准备

确保服务器已安装 Docker 和 Docker Compose：

```bash
# 检查 Docker 版本
docker --version
docker compose version
```

### 2.2 使用 Docker Compose 部署 Jenkins

创建 `docker-compose.yml` 文件：

```yaml
version: '3.8'
services:
  jenkins:
    image: jenkins/jenkins:lts-jdk17
    container_name: jenkins
    restart: unless-stopped
    ports:
      - "8080:8080"     # Web 界面端口
      - "50000:50000"   # Agent 通信端口
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - JAVA_OPTS=-Djenkins.install.runSetupWizard=false
      - JENKINS_OPTS=--prefix=/

volumes:
  jenkins_home:
```

启动 Jenkins：

```bash
docker compose up -d
```

### 2.3 初始化配置

1. 获取初始管理员密码：

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

2. 浏览器访问 `http://<服务器IP>:8080`，输入密码完成初始化。

3. 安装推荐插件，或手动安装以下测试相关插件：
   - **Allure Jenkins Plugin** -- Allure 报告集成
   - **Email Extension Template Plugin** -- 邮件通知
   - **Pipeline** -- Pipeline 支持
   - **Git** / **GitHub Integration** -- 代码仓库集成
   - **HTML Publisher** -- HTML 报告发布
   - **Docker Pipeline** -- Pipeline 中使用 Docker

4. 创建管理员账号，配置 Jenkins URL。

### 2.4 全局工具配置

进入 **Manage Jenkins -> Tools**，配置以下工具：

- **JDK 安装**：指定 JDK 路径或勾选自动安装
- **Git**：确认 Git 路径正确
- **Allure Commandline**：勾选自动安装，选择版本（如 2.24.0）
- **Python**（如需）：配置 Python 解释器路径

---

## 三、创建 Job（自由风格项目）

### 3.1 创建步骤

1. 点击 **New Item**
2. 输入项目名称（如 `api-auto-test`）
3. 选择 **Freestyle project**，点击 OK

### 3.2 源码管理

在 **Source Code Management** 中选择 Git：

```
Repository URL: https://github.com/your-org/test-project.git
Credentials:    添加你的 GitHub 用户名和 Token
Branch Specifier: */main
```

### 3.3 构建触发器（Build Triggers）

Jenkins 提供多种触发方式，测试项目常用以下几种：

| 触发器 | 适用场景 | 配置说明 |
|--------|---------|---------|
| **定时构建** | 定时回归测试 | 使用 cron 表达式，如 `H 2 * * *`（每天凌晨2点） |
| **轮询 SCM** | 代码提交后自动触发 | 填写 `H/5 * * * *`（每5分钟检查一次） |
| **GitHub hook trigger** | 实时触发（推荐） | 配置 Webhook，push 即触发 |
| **Build after other projects** | 级联构建 | 部署完成后触发测试 |

**Cron 表达式语法**（Jenkins 的 5 字段格式）：

```
# 分 时 日 月 星期
H 2 * * *       # 每天凌晨 2 点（H 表示散列，避免同时触发）
H/5 * * * *     # 每 5 分钟轮询一次
H 8 * * 1-5     # 工作日早上 8 点
```

### 3.4 构建步骤（Build Steps）

在 **Build** 区域点击 **Add build step**，选择 **Execute shell**（Linux）或 **Execute Windows batch command**（Windows）。

**接口自动化测试示例**：

```bash
# 进入项目目录
cd $WORKSPACE

# 安装依赖
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

# 执行 pytest 测试，生成 Allure 结果文件
pytest tests/api/ \
    --alluredir=allure-results \
    --clean-alluredir \
    -v \
    --tb=short
```

### 3.5 构建后操作（Post-build Actions）

添加构建后操作：

1. **Allure Report**：填写 `Results` 路径为 `allure-results`
2. **Publish HTML reports**（备选方案）
3. **Editable Email Notification**：配置邮件通知

---

## 四、Allure 报告集成

### 4.1 安装配置

确保在全局工具中已安装 Allure Commandline。然后在 Job 中添加 **Allure Report** 构建后操作：

```
Path: allure-results
Report Path: allure-report（可选，默认即可）
JDK: 选择已配置的 JDK
```

### 4.2 效果

构建完成后，Jenkins 左侧导航栏会出现 **Allure Report** 图标，点击即可查看：

- 测试概览（通过率、失败数、跳过数）
- 按功能模块分类的测试套件
- 失败用例的详细堆栈信息和请求/响应数据
- 趋势图（多次构建的通过率变化）

---

## 五、邮件通知配置

### 5.1 全局配置

进入 **Manage Jenkins -> System -> Extended E-mail Notification**：

```
SMTP Server:     smtp.qq.com（或企业邮箱服务器）
SMTP Port:       465
Use SSL:         勾选
Credentials:     添加邮箱账号和授权码
Default Subject: [Jenkins] $PROJECT_NAME - Build # $BUILD_NUMBER - $BUILD_STATUS!
Default Content: 见下方模板
```

### 5.2 邮件内容模板

```html
<!DOCTYPE html>
<html>
<body>
    <h2>构建报告 - $PROJECT_NAME</h2>
    <table border="1" cellpadding="5" cellspacing="0">
        <tr><td><b>项目名称</b></td><td>$PROJECT_NAME</td></tr>
        <tr><td><b>构建编号</b></td><td>#$BUILD_NUMBER</td></tr>
        <tr><td><b>构建结果</b></td><td>$BUILD_STATUS</td></tr>
        <tr><td><b>构建时间</b></td><td>$BUILD_TIMESTAMP</td></tr>
        <tr><td><b>构建日志</b></td><td><a href="$BUILD_URL">点击查看</a></td></tr>
        <tr><td><b>测试报告</b></td><td><a href="${BUILD_URL}allure/">Allure Report</a></td></tr>
    </table>
    <hr/>
    <p>此邮件由 Jenkins 自动发送，请勿回复。</p>
</body>
</html>
```

### 5.3 Job 级别邮件配置

在 Job 的 **Post-build Actions** 中添加 **Editable Email Notification**：

```
Project Recipient List:  test-team@company.com, dev-lead@company.com
Content Type:            HTML (text/html)
Attach Build Log:        可选勾选
Trigger:                 添加 -> Failure - Any / Success / Unstable
```

---

## 六、Pipeline 语法

### 6.1 为什么用 Pipeline

相比自由风格项目，Pipeline 有以下优势：

- 流程即代码，版本可管理
- 支持复杂流程（并行、条件判断、人工审批）
- 可中断、可恢复
- 适合多环境部署测试

### 6.2 声明式 Pipeline 基础结构

```groovy
pipeline {
    agent any

    environment {
        ALLURE_HOME = tool name: 'allure', type: 'hudson.plugins.allure.pipeline.AllureStep'
        PYTHON_HOME = 'C:\\Python311'
    }

    parameters {
        string(name: 'TEST_ENV', defaultValue: 'staging', description: '测试环境')
        choice(name: 'TEST_SUITE', choices: ['api', 'ui', 'all'], description: '测试套件')
    }

    triggers {
        cron('H 2 * * *')
    }

    stages {
        stage('拉取代码') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/your-org/test-project.git',
                    credentialsId: 'github-token'
            }
        }

        stage('安装依赖') {
            steps {
                sh 'pip install -r requirements.txt'
            }
        }

        stage('执行测试') {
            steps {
                sh """
                    pytest tests/${TEST_SUITE}/ \
                        --alluredir=allure-results \
                        --clean-alluredir \
                        -v
                """
            }
        }

        stage('生成报告') {
            steps {
                allure includeProperties: false,
                       results: [[path: 'allure-results']]
            }
        }
    }

    post {
        success {
            emailext(
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: '构建成功！请查看 Allure 报告。',
                to: 'test-team@company.com'
            )
        }
        failure {
            emailext(
                subject: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: '构建失败，请及时处理。',
                to: 'test-team@company.com'
            )
        }
        always {
            cleanWs()  // 清理工作空间
        }
    }
}
```

### 6.3 关键指令说明

| 指令 | 说明 | 示例 |
|------|------|------|
| `agent` | 指定执行节点 | `agent any` / `agent { label 'linux' }` |
| `environment` | 定义环境变量 | `env: 'staging'` |
| `parameters` | 参数化构建 | `string` / `choice` / `booleanParam` |
| `stages` | 定义多个阶段 | 串行执行 |
| `parallel` | 并行执行阶段 | 同时跑 API 和 UI 测试 |
| `post` | 构建后动作 | `success` / `failure` / `always` |
| `when` | 条件执行 | `when { branch 'main' }` |
| `input` | 人工审批 | `input message: '确认部署？'` |

---

## 七、Jenkinsfile 编写

### 7.1 什么是 Jenkinsfile

Jenkinsfile 是将 Pipeline 定义放在项目根目录的文本文件，随代码一起版本管理。Jenkins 会自动识别并执行。

### 7.2 多分支流水线（Multibranch Pipeline）

创建方式：

1. 点击 **New Item** -> 输入名称 -> 选择 **Multibranch Pipeline**
2. 在 **Branch Sources** 中添加 Git 仓库地址
3. 设置 **Build Configuration** 为 `by Jenkinsfile`（默认）
4. 配置 **Scan Multibranch Pipeline Triggers**：勾选 `Periodically if not otherwise run`，间隔 1 分钟

Jenkins 会自动扫描所有分支，找到包含 `Jenkinsfile` 的分支并创建对应的子任务。

### 7.3 分支策略

```groovy
pipeline {
    agent any
    stages {
        stage('测试') {
            when {
                anyOf {
                    branch 'main'
                    branch 'release/*'
                    branch pattern: 'feature/JIRA-\\d+', comparator: 'REGEXP'
                }
            }
            steps {
                sh 'pytest --alluredir=allure-results'
            }
        }
        stage('部署测试环境') {
            when {
                branch 'main'
            }
            steps {
                sh 'echo "部署到测试环境..."'
            }
        }
        stage('人工审批') {
            when {
                branch 'main'
            }
            steps {
                input message: '测试通过，是否发布？'
            }
        }
    }
}
```

---

## 八、并行测试实战

当测试用例较多时，可以并行执行以缩短构建时间：

```groovy
pipeline {
    agent any
    stages {
        stage('并行测试') {
            parallel {
                stage('用户模块测试') {
                    steps {
                        sh 'pytest tests/api/test_user.py --alluredir=allure-results/user'
                    }
                }
                stage('订单模块测试') {
                    steps {
                        sh 'pytest tests/api/test_order.py --alluredir=allure-results/order'
                    }
                }
                stage('支付模块测试') {
                    steps {
                        sh 'pytest tests/api/test_payment.py --alluredir=allure-results/payment'
                    }
                }
            }
        }
        stage('合并报告') {
            steps {
                // 将多个目录的结果合并
                sh 'cp -r allure-results/order/* allure-results/'
                sh 'cp -r allure-results/payment/* allure-results/'
                allure results: [[path: 'allure-results']]
            }
        }
    }
}
```

---

## 九、实战：接口自动化测试的 Jenkins Pipeline

### 9.1 项目结构

```
api-test-project/
├── Jenkinsfile
├── requirements.txt
├── config/
│   ├── env_config.yaml        # 环境配置
│   └── test_data.yaml         # 测试数据
├── common/
│   ├── __init__.py
│   ├── api_client.py          # 封装的 HTTP 客户端
│   ├── logger.py              # 日志工具
│   └── assertions.py          # 自定义断言
├── tests/
│   ├── __init__.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── test_user_api.py
│   │   ├── test_order_api.py
│   │   └── test_payment_api.py
│   └── conftest.py            # pytest fixtures
└── pytest.ini
```

### 9.2 完整 Jenkinsfile

```groovy
pipeline {
    agent {
        label 'linux'  // 指定在 Linux 节点执行
    }

    environment {
        // 从 Jenkins 凭据中读取敏感信息
        API_TOKEN    = credentials('api-token-id')
        DB_PASSWORD  = credentials('db-password-id')
        // Allure 工具路径
        ALLURE_HOME  = tool name: 'allure-2.24.0', type: 'hudson.plugins.allure.pipeline.AllureStep'
    }

    parameters {
        choice(
            name: 'ENV',
            choices: ['staging', 'pre-production'],
            description: '选择测试环境'
        )
        choice(
            name: 'MODULE',
            choices: ['all', 'user', 'order', 'payment'],
            description: '选择测试模块'
        )
        booleanParam(
            name: 'PARALLEL',
            defaultValue: true,
            description: '是否并行执行'
        )
    }

    triggers {
        cron('H 2 * * 1-5')  // 工作日凌晨 2 点执行
    }

    options {
        timeout(time: 30, unit: 'MINUTES')  // 超时时间
        timestamps()                          // 日志加时间戳
        disableConcurrentBuilds()             // 禁止并发构建
    }

    stages {
        stage('准备环境') {
            steps {
                echo "测试环境: ${params.ENV}"
                echo "测试模块: ${params.MODULE}"
                echo "并行执行: ${params.PARALLEL}"

                // 拉取代码
                checkout scm

                // 创建 Python 虚拟环境
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
                '''
            }
        }

        stage('环境检查') {
            steps {
                sh '''
                    . venv/bin/activate
                    python -c "
import requests
r = requests.get('https://${ENV}.api.example.com/health', timeout=10)
assert r.status_code == 200, f'环境不可用: {r.status_code}'
print('环境健康检查通过')
"
                '''
            }
        }

        stage('执行测试') {
            when {
                expression { return params.MODULE == 'all' }
            }
            parallel {
                stage('用户模块') {
                    steps {
                        sh """
                            . venv/bin/activate
                            pytest tests/api/test_user_api.py \
                                --alluredir=allure-results/user \
                                --clean-alluredir \
                                --env=${ENV} \
                                -v --tb=short
                        """
                    }
                }
                stage('订单模块') {
                    steps {
                        sh """
                            . venv/bin/activate
                            pytest tests/api/test_order_api.py \
                                --alluredir=allure-results/order \
                                --clean-alluredir \
                                --env=${ENV} \
                                -v --tb=short
                        """
                    }
                }
                stage('支付模块') {
                    steps {
                        sh """
                            . venv/bin/activate
                            pytest tests/api/test_payment_api.py \
                                --alluredir=allure-results/payment \
                                --clean-alluredir \
                                --env=${ENV} \
                                -v --tb=short
                        """
                    }
                }
            }
        }

        stage('执行单模块测试') {
            when {
                expression { return params.MODULE != 'all' }
            }
            steps {
                sh """
                    . venv/bin/activate
                    pytest tests/api/test_${MODULE}_api.py \
                        --alluredir=allure-results \
                        --clean-alluredir \
                        --env=${ENV} \
                        -v --tb=short
                """
            }
        }

        stage('合并报告') {
            when {
                expression { return params.MODULE == 'all' }
            }
            steps {
                sh '''
                    mkdir -p allure-results/merged
                    for dir in allure-results/user allure-results/order allure-results/payment; do
                        if [ -d "$dir" ]; then
                            cp -r "$dir"/* allure-results/ 2>/dev/null || true
                        fi
                    done
                '''
            }
        }

        stage('生成 Allure 报告') {
            steps {
                allure(
                    includeProperties: false,
                    jdk: '',
                    results: [[path: 'allure-results']]
                )
            }
        }
    }

    post {
        success {
            script {
                def reportUrl = "${env.BUILD_URL}allure/"
                emailext(
                    subject: "[PASS] ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                    body: """
                        <h3 style="color:green;">接口自动化测试通过</h3>
                        <p>环境: ${params.ENV} | 模块: ${params.MODULE}</p>
                        <p>报告: <a href="${reportUrl}">查看 Allure 报告</a></p>
                    """,
                    to: 'test-team@company.com',
                    mimeType: 'text/html'
                )
            }
        }
        failure {
            script {
                def reportUrl = "${env.BUILD_URL}allure/"
                emailext(
                    subject: "[FAIL] ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                    body: """
                        <h3 style="color:red;">接口自动化测试失败，请及时处理！</h3>
                        <p>环境: ${params.ENV} | 模块: ${params.MODULE}</p>
                        <p>构建日志: <a href="${env.BUILD_URL}console">查看日志</a></p>
                        <p>报告: <a href="${reportUrl}">查看 Allure 报告</a></p>
                    """,
                    to: 'test-team@company.com, dev-lead@company.com',
                    mimeType: 'text/html'
                )
            }
        }
        always {
            cleanWs()  // 清理工作空间
        }
    }
}
```

### 9.3 pytest.ini 配置

```ini
[pytest]
testpaths = tests
addopts =
    -v
    --tb=short
    --strict-markers
markers =
    smoke: 冒烟测试
    regression: 回归测试
    api: 接口测试
```

### 9.4 conftest.py 示例

```python
import pytest
import yaml

def pytest_addoption(parser):
    parser.addoption("--env", action="store", default="staging", help="测试环境")

@pytest.fixture(scope="session")
def env_config(request):
    env = request.config.getoption("--env")
    with open(f"config/env_config.yaml", "r") as f:
        config = yaml.safe_load(f)
    return config.get(env, {})

@pytest.fixture(scope="session")
def base_url(env_config):
    return env_config.get("base_url")
```

### 9.5 执行与查看结果

1. 在 Jenkins 中打开项目，点击 **Build with Parameters**
2. 选择环境（staging / pre-production）和模块
3. 等待构建完成
4. 点击左侧 **Allure Report** 查看详细测试报告
5. 检查邮箱是否收到构建通知

---

## 十、常见问题与排查

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| Allure 命令找不到 | 全局工具未配置 | 在 Manage Jenkins -> Tools 中配置 Allure |
| 权限拒绝（Permission denied） | Docker 内 Jenkins 用户权限不足 | 挂载目录设置权限或使用 root 用户 |
| 邮件发送失败 | SMTP 配置错误 | 检查服务器地址、端口、SSL 设置和授权码 |
| Git 拉取超时 | 网络问题或仓库过大 | 配置 shallow clone：`git clone --depth 1` |
| Pipeline 语法错误 | Groovy 语法不熟 | 使用 Jenkins 的 **Pipeline Syntax** 生成器辅助 |
| Python 环境找不到 | 容器内未安装 Python | 使用自定义 Docker 镜像或在 agent 指定有 Python 的节点 |

---

## 十一、最佳实践

1. **Jenkinsfile 纳入版本管理**：将 Jenkinsfile 放在项目根目录，与测试代码一起管理
2. **敏感信息使用凭据管理**：密码、Token 等通过 Jenkins Credentials 存储，不要硬编码
3. **使用 `cleanWs()` 清理工作空间**：避免上次构建残留文件影响本次
4. **设置合理的超时时间**：防止测试卡死导致构建队列堵塞
5. **并行执行提升效率**：将独立模块的测试并行化
6. **邮件通知分级**：成功只通知测试组，失败同时抄送开发和负责人
7. **使用参数化构建**：方便在不同环境和模块间灵活切换
8. **定期归档旧构建**：在项目配置中设置保留最近 N 次构建，节省磁盘空间

---

## 参考资料

- [Jenkins 官方文档](https://www.jenkins.io/doc/)
- [Jenkins Pipeline 语法参考](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Allure Jenkins Plugin](https://plugins.jenkins.io/allure-jenkins-plugin/)
- [Pytest 官方文档](https://docs.pytest.org/)
