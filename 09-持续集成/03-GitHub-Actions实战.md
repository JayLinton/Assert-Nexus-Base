# GitHub Actions 实战教程

> 面向测试工程师的 GitHub Actions 持续集成完全指南

---

## 一、GitHub Actions 概述

GitHub Actions 是 GitHub 官方提供的 CI/CD 平台，允许开发者在代码仓库中直接定义自动化工作流。对于测试工程师而言，GitHub Actions 的核心价值在于：

- **零基础设施成本**：无需自建 Jenkins 服务器，GitHub 提供免费的运行环境
- **与代码仓库深度集成**：代码推送即触发测试，PR 合并前自动校验
- **丰富的生态市场**：`marketplace` 中有超过 10,000 个现成的 Action 可直接使用
- **支持多平台运行**：Ubuntu、Windows、macOS 均可作为执行环境
- **支持矩阵策略**：一次配置，多版本、多平台并行测试

### 核心概念

| 概念 | 说明 |
|------|------|
| **Workflow** | 一个自动化流程，定义在 `.github/workflows/` 目录下的 YAML 文件中 |
| **Event** | 触发 Workflow 的事件，如 push、pull_request、schedule 等 |
| **Job** | Workflow 中的一个任务单元，包含多个 Step |
| **Step** | Job 中的单个步骤，可以运行命令或调用 Action |
| **Action** | 可复用的步骤单元，可来自 Marketplace 或自定义 |
| **Runner** | 执行 Job 的服务器，GitHub 提供托管 Runner，也可自建 |

### 文件结构

```
your-repo/
├── .github/
│   └── workflows/
│       ├── ci.yml              # 主 CI 工作流
│       ├── test-report.yml     # 测试报告工作流
│       └── deploy.yml          # 部署工作流
├── tests/
│   ├── conftest.py
│   └── test_login.py
├── pytest.ini
└── requirements.txt
```

---

## 二、Workflow 语法详解

### 2.1 基本结构

```yaml
# .github/workflows/ci.yml

# 工作流名称，显示在 GitHub Actions 页面
name: 自动化测试流水线

# 触发条件（后续章节详解）
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

# 环境变量（全局）
env:
  PYTHON_VERSION: "3.11"
  REPORT_DIR: ./reports

# 任务定义
jobs:
  test:
    # 运行环境
    runs-on: ubuntu-latest

    # 执行步骤
    steps:
      - name: 检出代码
        uses: actions/checkout@v4

      - name: 运行测试
        run: pytest --alluredir=./allure-results
```

### 2.2 name

```yaml
name: 自动化测试流水线
```

Workflow 的名称，会显示在仓库的 Actions 标签页中。建议使用有意义的中文名称，方便团队成员识别。

### 2.3 run-name

```yaml
# 动态命名，显示在 Actions 运行列表中
run-name: "${{ github.actor }} 触发的测试 #${{ github.run_number }}"
```

### 2.4 defaults

```yaml
# 为所有 Job 设置默认值
defaults:
  run:
    shell: bash           # 默认 Shell
    working-directory: ./tests  # 默认工作目录
```

---

## 三、触发器（Triggers）

触发器定义了 Workflow 在什么条件下执行。以下是测试工程师最常用的触发器。

### 3.1 push 触发

```yaml
on:
  push:
    branches:
      - main
      - develop
      - 'feature/**'      # 所有 feature 分支
    paths:
      - 'src/**'          # src 目录有变更才触发
      - 'tests/**'
      - 'requirements.txt'
    paths-ignore:
      - '*.md'            # 忽略文档变更
      - 'docs/**'
```

### 3.2 pull_request 触发

```yaml
on:
  pull_request:
    branches: [ main ]
    types: [ opened, synchronize, reopened ]
    # opened    - 新建 PR
    # synchronize - PR 有新提交
    # reopened  - 重新打开 PR
```

### 3.3 定时触发（Cron）

```yaml
on:
  schedule:
    # 每天凌晨 2 点执行（UTC 时间，北京时间需 -8）
    - cron: '0 18 * * *'    # UTC 18:00 = 北京时间 02:00
    # 每周一到周五上午 9 点
    - cron: '0 1 * * 1-5'   # UTC 01:00 = 北京时间 09:00
```

**Cron 表达式格式**：

```
┌─────────── 分钟 (0-59)
│ ┌─────────── 小时 (0-23)
│ │ ┌─────────── 日 (1-31)
│ │ │ ┌─────────── 月 (1-12)
│ │ │ │ ┌─────────── 星期 (0-6, 0=周日)
│ │ │ │ │
* * * * *
```

### 3.4 手动触发

```yaml
on:
  workflow_dispatch:
    inputs:
      test_suite:
        description: '要执行的测试套件'
        required: true
        default: 'smoke'
        type: choice
        options:
          - smoke
          - regression
          - api
          - ui
      environment:
        description: '测试环境'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production
```

手动触发后，可以在 GitHub Actions 页面选择参数：

```
Actions -> 选择 Workflow -> Run workflow -> 选择参数 -> Run
```

### 3.5 多触发器组合

```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 18 * * *'
  workflow_dispatch:
```

### 3.6 事件过滤

```yaml
on:
  push:
    branches:
      - main
    tags:
      - 'v*'              # 推送 v 开头的 tag 时触发
  pull_request:
    branches:
      - main
    paths:
      - 'tests/**'        # 只有测试文件变更才触发
```

---

## 四、Jobs 与 Steps

### 4.1 Job 基础配置

```yaml
jobs:
  unit-test:
    name: 单元测试
    runs-on: ubuntu-latest
    timeout-minutes: 30     # 超时时间

    steps:
      - name: 检出代码
        uses: actions/checkout@v4

      - name: 设置 Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: 安装依赖
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: 运行单元测试
        run: pytest tests/unit/ -v --tb=short
```

### 4.2 多 Job 依赖关系

```yaml
jobs:
  # Job 1: 代码检查
  lint:
    name: 代码质量检查
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: |
          pip install flake8 mypy
          flake8 src/ --max-line-length=120
          mypy src/ --ignore-missing-imports

  # Job 2: 单元测试（依赖 lint）
  unit-test:
    name: 单元测试
    needs: lint              # 等 lint 成功后才执行
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: |
          pip install -r requirements.txt
          pytest tests/unit/ -v

  # Job 3: 集成测试（依赖 unit-test）
  integration-test:
    name: 集成测试
    needs: unit-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pytest tests/integration/ -v

  # Job 4: 生成报告（依赖所有测试）
  report:
    name: 生成测试报告
    needs: [unit-test, integration-test]
    if: always()             # 无论前置 Job 成功与否都执行
    runs-on: ubuntu-latest
    steps:
      - name: 合并报告
        run: echo "合并所有测试报告"
```

**依赖关系图**：

```
lint --> unit-test --> integration-test
          |               |
          +-------+-------+
                  |
                  v
               report
```

### 4.3 Step 类型

**运行命令**：

```yaml
- name: 运行测试
  run: |
    echo "开始执行测试"
    pytest -v
    echo "测试完成"
  working-directory: ./tests
  continue-on-error: false    # 失败时是否继续
```

**调用 Action**：

```yaml
- name: 检出代码
  uses: actions/checkout@v4
  with:
    fetch-depth: 0            # 获取完整 git 历史
```

**条件执行**：

```yaml
- name: 仅在 main 分支执行
  if: github.ref == 'refs/heads/main'
  run: echo "当前在 main 分支"

- name: 仅在 PR 时执行
  if: github.event_name == 'pull_request'
  run: echo "这是一个 Pull Request"

- name: 仅在 Windows 上执行
  if: runner.os == 'Windows'
  run: dir
```

### 4.4 Step 之间传递数据

```yaml
steps:
  - name: 获取版本号
    id: version
    run: |
      VERSION=$(cat version.txt)
      echo "version=$VERSION" >> $GITHUB_OUTPUT

  - name: 使用版本号
    run: echo "当前版本是 ${{ steps.version.outputs.version }}"
```

### 4.5 缓存依赖

```yaml
- name: 缓存 pip 依赖
  uses: actions/cache@v4
  with:
    path: ~/.cache/pip
    key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}
    restore-keys: |
      ${{ runner.os }}-pip-

- name: 缓存 Node 依赖
  uses: actions/cache@v4
  with:
    path: node_modules
    key: ${{ runner.os }}-node-${{ hashFiles('package-lock.json') }}
```

---

## 五、常用 Actions

### 5.1 代码检出

```yaml
- uses: actions/checkout@v4
  with:
    repository: owner/repo    # 检出其他仓库
    ref: develop              # 指定分支
    token: ${{ secrets.GITHUB_TOKEN }}
    fetch-depth: 0            # 完整历史（用于版本号计算）
    submodules: true          # 检出子模块
```

### 5.2 语言环境设置

```yaml
# Python
- uses: actions/setup-python@v5
  with:
    python-version: '3.11'
    cache: 'pip'              # 内置 pip 缓存

# Node.js
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'

# Java（Selenium/Appium 需要）
- uses: actions/setup-java@v4
  with:
    distribution: 'temurin'
    java-version: '17'
```

### 5.3 测试报告相关

```yaml
# Allure 报告
- uses: simple-elf/allure-report-action@master
  if: always()
  with:
    allure_results: allure-results
    allure_report: allure-report

# 测试报告发布到 GitHub Pages
- uses: peaceiris/actions-gh-pages@v4
  if: always()
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    publish_dir: allure-report
```

### 5.4 通知相关

```yaml
# Slack 通知
- uses: 8398a7/action-slack@v3
  if: always()
  with:
    status: ${{ job.status }}
    fields: repo,message,commit,author
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}

# 邮件通知
- uses: dawidd6/action-send-mail@v3
  with:
    server_address: smtp.gmail.com
    server_port: 465
    username: ${{ secrets.MAIL_USERNAME }}
    password: ${{ secrets.MAIL_PASSWORD }}
    subject: 测试报告 - ${{ github.repository }}
    to: team@example.com
    body: 测试已完成，请查看报告。
```

### 5.5 工件上传与下载

```yaml
# 上传测试结果
- uses: actions/upload-artifact@v4
  if: always()
  with:
    name: test-results
    path: |
      allure-results/
      reports/
    retention-days: 30        # 保留 30 天

# 在后续 Job 中下载
- uses: actions/download-artifact@v4
  with:
    name: test-results
    path: ./downloaded-artifacts
```

---

## 六、环境变量与 Secrets

### 6.1 环境变量层级

```yaml
# 1. Workflow 级别（全局）
env:
  GLOBAL_VAR: "全局变量"

jobs:
  test:
    # 2. Job 级别
    env:
      JOB_VAR: "Job 级别变量"

    steps:
      # 3. Step 级别
      - name: 测试步骤
        env:
          STEP_VAR: "Step 级别变量"
        run: |
          echo "全局: $GLOBAL_VAR"
          echo "Job: $JOB_VAR"
          echo "Step: $STEP_VAR"
```

**优先级**：Step > Job > Workflow（同名变量覆盖）

### 6.2 预定义环境变量

```yaml
steps:
  - name: 打印上下文信息
    run: |
      echo "仓库: ${{ github.repository }}"          # owner/repo
      echo "分支: ${{ github.ref }}"                  # refs/heads/main
      echo "分支名: ${{ github.ref_name }}"           # main
      echo "提交: ${{ github.sha }}"                  # 完整 commit hash
      echo "短提交: ${{ github.event.after }}"        # 短 hash
      echo "触发事件: ${{ github.event_name }}"       # push
      echo "触发者: ${{ github.actor }}"              # 用户名
      echo "运行编号: ${{ github.run_number }}"       # 递增编号
      echo "运行ID: ${{ github.run_id }}"             # 唯一 ID
      echo "工作空间: ${{ github.workspace }}"        # 工作目录路径
```

### 6.3 Secrets 配置

**设置 Secrets**：

```
仓库页面 -> Settings -> Secrets and variables -> Actions -> New repository secret
```

**使用 Secrets**：

```yaml
env:
  # 数据库连接
  DB_HOST: ${{ secrets.DB_HOST }}
  DB_PASSWORD: ${{ secrets.DB_PASSWORD }}

  # API 密钥
  API_KEY: ${{ secrets.API_KEY }}
  API_SECRET: ${{ secrets.API_SECRET }}

  # 第三方服务
  SAUCE_LABS_KEY: ${{ secrets.SAUCE_LABS_KEY }}
  BROWSERSTACK_USER: ${{ secrets.BROWSERSTACK_USER }}

steps:
  - name: 运行测试
    env:
      TEST_USER: ${{ secrets.TEST_USER }}
      TEST_PASSWORD: ${{ secrets.TEST_PASSWORD }}
    run: pytest -v
```

### 6.4 环境（Environments）

可以在 Settings 中创建不同环境，每个环境可以有不同的变量和保护规则：

```
Settings -> Environments -> New environment
```

```yaml
jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.example.com
    steps:
      - run: echo "部署到 staging"

  deploy-production:
    runs-on: ubuntu-latest
    needs: deploy-staging
    environment:
      name: production
      url: https://production.example.com
    steps:
      - run: echo "部署到 production"
```

---

## 七、矩阵策略（Matrix Strategy）

矩阵策略允许你用一套配置同时在多个维度上运行测试，非常适合做兼容性测试。

### 7.1 基础矩阵

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        python-version: ['3.9', '3.10', '3.11', '3.12']

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: pytest -v
```

上面的配置会生成 **3 x 4 = 12** 个并行任务。

### 7.2 矩阵包含与排除

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    python-version: ['3.9', '3.11']
    browser: [chrome, firefox]

    # 排除特定组合
    exclude:
      - os: windows-latest
        browser: firefox

    # 包含额外组合
    include:
      - os: macos-latest
        python-version: '3.11'
        browser: safari
```

### 7.3 矩阵失败策略

```yaml
strategy:
  # fail-fast: true（默认）- 一个失败就取消所有
  # fail-fast: false - 全部运行完毕
  fail-fast: false

  # max-parallel: 最大并行数
  max-parallel: 4

  matrix:
    os: [ubuntu-latest, windows-latest]
    python-version: ['3.9', '3.11']
```

### 7.4 命名矩阵 Job

```yaml
jobs:
  test:
    name: "测试 Python${{ matrix.python-version }} on ${{ matrix.os }}"
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        python-version: ['3.9', '3.11']
```

---

## 八、Allure 报告发布

Allure 是测试工程师最常用的报告工具之一。以下是完整的 Allure 报告集成方案。

### 8.1 完整配置

```yaml
name: 测试执行与报告

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

permissions:
  contents: write
  pages: write
  id-token: write

jobs:
  test:
    name: 执行测试
    runs-on: ubuntu-latest

    steps:
      - name: 检出代码
        uses: actions/checkout@v4

      - name: 设置 Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'

      - name: 安装依赖
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install allure-pytest

      - name: 执行测试
        if: always()
        run: |
          pytest tests/ \
            --alluredir=allure-results \
            --clean-alluredir \
            -v \
            --tb=short

      - name: 上传 Allure 结果
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: allure-results
          path: allure-results
          retention-days: 30

      - name: 生成 Allure 报告
        uses: simple-elf/allure-report-action@master
        if: always()
        with:
          allure_results: allure-results
          allure_report: allure-report

      - name: 上传 Allure 报告
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: allure-report
          path: allure-report
          retention-days: 30

      - name: 部署报告到 GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        if: always()
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: allure-report
          destination_dir: allure
```

### 8.2 报告访问

部署完成后，报告可通过以下 URL 访问：

```
https://<username>.github.io/<repository>/allure/
```

### 8.3 Allure 历史趋势

要在报告中显示历史趋势图，需要额外配置：

```yaml
      - name: 下载历史报告
        uses: actions/checkout@v4
        if: always()
        continue-on-error: true
        with:
          ref: gh-pages
          path: gh-pages

      - name: 复制历史数据
        if: always()
        run: |
          mkdir -p allure-report/history
          if [ -d "gh-pages/allure/history" ]; then
            cp -r gh-pages/allure/history allure-report/history
          fi

      - name: 生成报告（含历史）
        uses: simple-elf/allure-report-action@master
        if: always()
        with:
          allure_results: allure-results
          allure_report: allure-report
          allure_history: allure-history
```

---

## 九、实战：配置自动化测试的 GitHub Actions 流水线

以下是一个完整的、可直接使用的测试流水线配置，涵盖代码检查、多环境测试、报告生成和通知。

### 9.1 完整 Workflow 文件

```yaml
# .github/workflows/test-pipeline.yml

name: 自动化测试流水线

run-name: "${{ github.actor }} 触发测试 #${{ github.run_number }}"

# ============================================================
# 触发条件
# ============================================================
on:
  push:
    branches: [ main, develop ]
    paths:
      - 'src/**'
      - 'tests/**'
      - 'requirements.txt'
      - 'pytest.ini'
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 18 * * 1-5'   # 工作日每天北京时间凌晨 2 点
  workflow_dispatch:
    inputs:
      test_suite:
        description: '测试套件'
        required: true
        default: 'all'
        type: choice
        options:
          - all
          - smoke
          - regression
          - api

# ============================================================
# 全局环境变量
# ============================================================
env:
  PYTHON_VERSION: "3.11"
  ALLURE_RESULTS: allure-results
  ALLURE_REPORT: allure-report

# ============================================================
# 权限设置
# ============================================================
permissions:
  contents: write
  pages: write
  id-token: write
  checks: write
  pull-requests: write

# ============================================================
# 任务定义
# ============================================================
jobs:

  # ----------------------------------------------------------
  # Job 1: 代码质量检查
  # ----------------------------------------------------------
  code-quality:
    name: 代码质量检查
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: 检出代码
        uses: actions/checkout@v4

      - name: 设置 Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION }}
          cache: 'pip'

      - name: 安装检查工具
        run: |
          pip install flake8 black isort mypy

      - name: flake8 代码检查
        run: flake8 src/ tests/ --max-line-length=120 --ignore=E501,W503

      - name: black 格式检查
        run: black --check src/ tests/

      - name: isort 导入排序检查
        run: isort --check-only src/ tests/

  # ----------------------------------------------------------
  # Job 2: 单元测试（矩阵策略）
  # ----------------------------------------------------------
  unit-test:
    name: "单元测试 Python${{ matrix.python-version }} / ${{ matrix.os }}"
    needs: code-quality
    runs-on: ${{ matrix.os }}
    timeout-minutes: 20

    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest]
        python-version: ['3.9', '3.10', '3.11', '3.12']

    steps:
      - name: 检出代码
        uses: actions/checkout@v4

      - name: 设置 Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: 'pip'

      - name: 安装依赖
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install allure-pytest pytest-html pytest-xdist

      - name: 执行单元测试
        env:
          TEST_ENV: ci
        run: |
          pytest tests/unit/ \
            --alluredir=${{ env.ALLURE_RESULTS }} \
            --clean-alluredir \
            -n auto \
            -v \
            --tb=short \
            --junitxml=reports/unit-results.xml

      - name: 上传测试结果
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: unit-results-${{ matrix.os }}-py${{ matrix.python-version }}
          path: |
            ${{ env.ALLURE_RESULTS }}
            reports/
          retention-days: 30

  # ----------------------------------------------------------
  # Job 3: 集成测试
  # ----------------------------------------------------------
  integration-test:
    name: 集成测试
    needs: unit-test
    runs-on: ubuntu-latest
    timeout-minutes: 30

    # 数据库服务
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test123
          POSTGRES_DB: testdb
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      redis:
        image: redis:7
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - name: 检出代码
        uses: actions/checkout@v4

      - name: 设置 Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION }}
          cache: 'pip'

      - name: 安装依赖
        run: |
          pip install -r requirements.txt
          pip install allure-pytest

      - name: 执行集成测试
        env:
          DATABASE_URL: postgresql://test:test123@localhost:5432/testdb
          REDIS_URL: redis://localhost:6379/0
          TEST_ENV: ci
        run: |
          pytest tests/integration/ \
            --alluredir=${{ env.ALLURE_RESULTS }} \
            --clean-alluredir \
            -v \
            --tb=long

      - name: 上传测试结果
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: integration-results
          path: ${{ env.ALLURE_RESULTS }}
          retention-days: 30

  # ----------------------------------------------------------
  # Job 4: API 测试
  # ----------------------------------------------------------
  api-test:
    name: API 测试
    needs: code-quality
    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      - name: 检出代码
        uses: actions/checkout@v4

      - name: 设置 Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION }}
          cache: 'pip'

      - name: 安装依赖
        run: |
          pip install -r requirements.txt
          pip install allure-pytest requests

      - name: 执行 API 测试
        env:
          API_BASE_URL: ${{ secrets.API_BASE_URL }}
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: |
          pytest tests/api/ \
            --alluredir=${{ env.ALLURE_RESULTS }} \
            --clean-alluredir \
            -v

      - name: 上传测试结果
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: api-results
          path: ${{ env.ALLURE_RESULTS }}
          retention-days: 30

  # ----------------------------------------------------------
  # Job 5: 生成 Allure 报告
  # ----------------------------------------------------------
  report:
    name: 生成 Allure 报告
    needs: [unit-test, integration-test, api-test]
    if: always()
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: 检出代码（获取 gh-pages 分支）
        uses: actions/checkout@v4
        with:
          ref: gh-pages
          path: gh-pages
        continue-on-error: true

      - name: 下载所有测试结果
        uses: actions/download-artifact@v4
        with:
          path: downloaded-artifacts
        continue-on-error: true

      - name: 合并测试结果
        run: |
          mkdir -p ${{ env.ALLURE_RESULTS }}
          for dir in downloaded-artifacts/*/; do
            if [ -d "${dir}${{ env.ALLURE_RESULTS }}" ]; then
              cp -r "${dir}${{ env.ALLURE_RESULTS }}"/* ${{ env.ALLURE_RESULTS }}/ || true
            fi
          done
          echo "合并后的结果文件数: $(ls -1 ${{ env.ALLURE_RESULTS }} | wc -l)"

      - name: 复制历史数据
        run: |
          mkdir -p allure-history
          if [ -d "gh-pages/allure-history/history" ]; then
            cp -r gh-pages/allure-history/history allure-history/history
          fi

      - name: 生成 Allure 报告
        uses: simple-elf/allure-report-action@master
        with:
          allure_results: ${{ env.ALLURE_RESULTS }}
          allure_report: ${{ env.ALLURE_REPORT }}
          allure_history: allure-history

      - name: 部署报告到 GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: allure-history
          destination_dir: allure-history
          keep_files: true

      - name: 上传报告
        uses: actions/upload-artifact@v4
        with:
          name: allure-report
          path: ${{ env.ALLURE_REPORT }}
          retention-days: 30

  # ----------------------------------------------------------
  # Job 6: 发送通知
  # ----------------------------------------------------------
  notify:
    name: 发送通知
    needs: [code-quality, unit-test, integration-test, api-test, report]
    if: always()
    runs-on: ubuntu-latest

    steps:
      - name: 构建通知内容
        id: notify-content
        run: |
          STATUS="✅ 通过"
          if [ "${{ needs.unit-test.result }}" != "success" ] || \
             [ "${{ needs.integration-test.result }}" != "success" ] || \
             [ "${{ needs.api-test.result }}" != "success" ]; then
            STATUS="❌ 失败"
          fi

          echo "status=$STATUS" >> $GITHUB_OUTPUT

          REPORT_URL="https://${{ github.actor }}.github.io/${{ github.event.repository.name }}/allure-history/"
          echo "report_url=$REPORT_URL" >> $GITHUB_OUTPUT

      - name: GitHub Issue 通知
        if: steps.notify-content.outputs.status == '❌ 失败'
        uses: actions/github-script@v7
        with:
          script: |
            const title = `⚠️ 测试失败 - ${context.repo.repo} #${context.runNumber}`;
            const body = [
              `## 测试结果通知`,
              ``,
              `| 项目 | 结果 |`,
              `|------|------|`,
              `| 代码检查 | ${{ needs.code-quality.result }} |`,
              `| 单元测试 | ${{ needs.unit-test.result }} |`,
              `| 集成测试 | ${{ needs.integration-test.result }} |`,
              `| API 测试 | ${{ needs.api-test.result }} |`,
              ``,
              `**触发者**: @${{ github.actor }}`,
              `**分支**: ${{ github.ref_name }}`,
              `**查看报告**: ${{ steps.notify-content.outputs.report_url }}`,
            ].join('\n');

            await github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: title,
              body: body,
              labels: ['bug', 'test-failure']
            });
```

### 9.2 项目依赖文件示例

```txt
# requirements.txt
pytest>=7.4.0
pytest-html>=4.0.0
pytest-xdist>=3.3.0
allure-pytest>=2.13.0
requests>=2.31.0
flake8>=6.1.0
black>=23.9.0
isort>=5.12.0
```

### 9.3 pytest 配置文件

```ini
# pytest.ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts =
    -v
    --strict-markers
    --tb=short
    --alluredir=allure-results
markers =
    smoke: 冒烟测试
    regression: 回归测试
    api: API 测试
    ui: UI 测试
    slow: 慢速测试
```

---

## 十、调试与排错

### 10.1 开启调试日志

在仓库 Settings -> Secrets 中添加：

```
ACTIONS_STEP_DEBUG = true
ACTIONS_RUNNER_DEBUG = true
```

### 10.2 本地调试

使用 `act` 工具在本地模拟 GitHub Actions：

```bash
# 安装 act
brew install act          # macOS
choco install act-cli     # Windows

# 运行默认事件
act

# 指定事件
act push
act pull_request
act workflow_dispatch

# 指定 Job
act -j unit-test

# 使用特定镜像
act -P ubuntu-latest=catthehacker/ubuntu:act-latest
```

### 10.3 常见问题排查

**问题 1：Secrets 值为空**

```yaml
# 错误：在 fork 的 PR 中 secrets 不可用
- run: echo ${{ secrets.MY_SECRET }}

# 解决：检查是否为 fork PR
- name: 检查 secrets
  if: ${{ secrets.MY_SECRET != '' }}
  run: echo "Secret 已配置"
```

**问题 2：矩阵中某个组合失败**

```yaml
# 设置 fail-fast: false 保证所有组合都执行
strategy:
  fail-fast: false
  matrix:
    os: [ubuntu-latest, windows-latest]
```

**问题 3：缓存未生效**

```yaml
# 确保 key 包含依赖文件的 hash
- uses: actions/cache@v4
  with:
    path: ~/.cache/pip
    key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}
```

**问题 4：超时问题**

```yaml
# 设置合理的超时时间
jobs:
  test:
    timeout-minutes: 30    # Job 级别超时

    steps:
      - name: 长时间运行的测试
        timeout-minutes: 20  # Step 级别超时
        run: pytest tests/slow/
```

---

## 十一、最佳实践总结

### 11.1 Workflow 设计原则

| 原则 | 说明 |
|------|------|
| **快速反馈** | 先运行快速的 lint 和单元测试，再运行慢速的集成测试 |
| **失败快速** | 使用 `fail-fast: true` 在首次失败时停止 |
| **并行执行** | 不同类型的测试并行运行，缩短总时间 |
| **缓存依赖** | 缓存 pip、npm 等依赖，加速安装过程 |
| **最小权限** | 只申请必要的 `permissions` |
| **安全存储** | 敏感信息使用 `secrets`，不要硬编码 |

### 11.2 测试策略建议

```
代码提交
  |
  v
[代码质量检查] ──── flake8 / black / mypy
  |  (1-2 分钟)
  v
[单元测试] ──────── pytest + 矩阵策略
  |  (5-10 分钟)
  v
[集成测试] ──────── 带数据库/Redis 服务
  |  (10-20 分钟)
  v
[API 测试] ──────── 接口自动化
  |  (5-10 分钟)
  v
[生成报告] ──────── Allure + GitHub Pages
  |
  v
[发送通知] ──────── 失败时通知团队
```

### 11.3 安全注意事项

1. **永远不要在代码中硬编码密码或密钥**
2. **定期轮换 Secrets**
3. **限制 Actions 来源**：在 Settings 中设置 `Allowed actions`
4. **审核第三方 Actions**：使用 `uses: owner/repo@sha` 锁定版本
5. **fork PR 的 Secrets 不可用**：需要特殊处理

```yaml
# 锁定 Action 版本（更安全）
- uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11  # v4.1.1
```

---

## 十二、参考资源

- [GitHub Actions 官方文档](https://docs.github.com/en/actions)
- [GitHub Actions Marketplace](https://github.com/marketplace?type=actions)
- [Allure 报告官方文档](https://docs.qameta.io/allure/)
- [act - 本地 GitHub Actions 运行器](https://github.com/nektos/act)
- [GitHub Actions 语法参考](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions)
