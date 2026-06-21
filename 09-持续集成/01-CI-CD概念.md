# CI/CD 持续集成概念与实践

> 面向测试工程师的持续集成/持续交付/持续部署完整指南

---

## 一、什么是持续集成 / 持续交付 / 持续部署

### 1.1 持续集成（Continuous Integration，CI）

持续集成是一种开发实践：团队成员频繁地（通常每天多次）将代码合并到共享的主干分支，每次合并都会自动触发构建和测试流程，以便尽早发现集成错误。

**核心原则：**

- 所有开发者每天至少提交一次代码到主干
- 每次提交自动触发构建（编译）
- 构建后自动运行测试（单元测试、集成测试等）
- 构建失败时必须在最短时间内修复（通常要求 10 分钟内）

**对测试工程师的意义：**

- 测试脚本和测试用例随代码一起版本化管理
- 每次代码变更自动触发测试，无需人工介入
- 测试失败能快速定位到具体提交，缩小排查范围

### 1.2 持续交付（Continuous Delivery，CD）

持续交付是在持续集成基础上的延伸：确保代码在任何时候都处于可发布状态。通过自动化流程将构建产物部署到类生产环境（Staging），但生产环境的发布由人工决策触发。

**核心特点：**

- 代码合并后自动完成构建、测试、打包、部署到预发布环境
- 生产环境发布需要人工审批（一键发布）
- 随时具备向用户交付软件的能力

### 1.3 持续部署（Continuous Deployment）

持续部署是持续交付的进一步自动化：每一次通过所有测试的代码变更都会自动部署到生产环境，无需人工干预。

**核心特点：**

- 全自动化，从代码提交到生产部署无人工干预
- 对测试覆盖率和测试质量要求极高
- 适合成熟团队和高自动化程度的项目

### 1.4 三者关系

```
  持续集成 (CI)        持续交付 (CD)         持续部署
  ──────────────>  ──────────────>  ──────────────>
  代码 → 构建 → 测试    → 部署到预发布 → 人工发布    → 自动部署到生产
```

简单理解：

| 概念 | 自动化范围 | 生产发布方式 |
|------|-----------|-------------|
| 持续集成 | 代码提交 → 构建 → 测试 | 无 |
| 持续交付 | 代码提交 → 构建 → 测试 → 部署到预发布 | 人工触发 |
| 持续部署 | 代码提交 → 构建 → 测试 → 部署到生产 | 全自动 |

---

## 二、CI/CD 的价值

### 2.1 对团队的价值

**缩短反馈周期：** 传统模式下，测试人员可能在开发完成数天甚至数周后才能介入测试。CI/CD 让每次代码提交都触发测试，几分钟内就能反馈结果。

**降低集成风险：** 频率越高、每次变更越小，出问题时越容易定位。避免"大爆炸式集成"带来的高风险。

**提高发布信心：** 自动化测试覆盖了核心功能，团队对每次发布更有信心，敢于频繁发布。

**减少重复劳动：** 构建、测试、部署等重复性工作由流水线自动完成，测试人员可以将精力投入到更有价值的探索性测试和测试策略制定中。

### 2.2 对测试工程师的价值

| 传统模式 | CI/CD 模式 |
|---------|-----------|
| 手动触发测试 | 自动触发测试 |
| 测试结果靠邮件通知 | 测试结果实时推送（钉钉/飞书/Slack） |
| 环境搭建耗时 | 环境自动创建和销毁 |
| 缺陷定位困难 | 精确关联到具体提交 |
| 测试报告手动整理 | 测试报告自动生成和归档 |

### 2.3 量化价值示例

一个典型的团队在引入 CI/CD 后可能看到的变化：

- 构建时间：从手动 30 分钟 → 自动 5 分钟
- 测试频率：从每周 1 次 → 每次提交
- 缺陷发现时间：从发布前 2 周 → 提交后 10 分钟
- 环境准备时间：从 2 小时 → 5 分钟（自动化环境管理）

---

## 三、CI/CD 流水线的概念

### 3.1 什么是流水线（Pipeline）

CI/CD 流水线是一系列自动化步骤的有序组合，代码从提交到最终部署经历的每一个阶段都定义在流水线中。

### 3.2 典型流水线阶段

```
┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
│  代码    │──>│  构建    │──>│ 单元测试 │──>│ 集成测试 │──>│  部署    │──>│ 验收测试 │
│  提交    │   │ (Build) │   │ (Unit)  │   │(Integ.) │   │ (Deploy)│   │(Accept.)│
└─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘
```

**各阶段详解：**

**阶段 1：代码提交（Commit）**

- 开发者推送代码到版本控制系统（Git）
- 触发 webhook，通知 CI 服务器开始执行流水线

**阶段 2：构建（Build）**

- 编译代码（如 Java → Maven/Gradle，前端 → npm build）
- 检查依赖是否完整
- 生成构建产物（artifact）

**阶段 3：单元测试（Unit Test）**

- 运行单元测试套件
- 生成代码覆盖率报告
- 通常要求覆盖率不低于某个阈值（如 70%）

**阶段 4：集成测试（Integration Test）**

- 测试模块间的交互
- 可能需要数据库、消息队列等外部依赖
- 通常使用 Docker 容器提供测试环境

**阶段 5：部署（Deploy）**

- 将构建产物部署到目标环境
- 可能是 Staging 环境、预发布环境或生产环境

**阶段 6：验收测试 / 端到端测试（Acceptance / E2E Test）**

- 在真实或类真实环境中运行 UI 自动化测试
- 验证业务流程的正确性
- 性能测试、安全扫描等非功能测试也可在此阶段执行

### 3.3 流水线配置示例（概念性）

```yaml
# 简化的流水线定义（伪代码）
pipeline:
  stages:
    - build
    - unit-test
    - integration-test
    - deploy-staging
    - e2e-test
    - deploy-production  # 仅持续部署时自动执行

  build:
    script:
      - mvn clean package -DskipTests

  unit-test:
    script:
      - mvn test
    artifacts:
      - target/surefire-reports/
      - target/site/jacoco/

  integration-test:
    script:
      - docker-compose up -d
      - mvn verify -P integration
    after_script:
      - docker-compose down

  e2e-test:
    script:
      - cd tests/e2e
      - npm install
      - npx playwright test
    artifacts:
      - tests/e2e/reports/
```

### 3.4 流水线的关键特性

**并行执行：** 没有依赖关系的步骤可以并行运行，缩短总耗时。例如单元测试和代码风格检查可以同时进行。

**缓存机制：** 依赖包、构建中间产物可以缓存，避免每次从零开始。例如 Maven 的 `.m2` 目录、npm 的 `node_modules`。

**制品管理：** 构建产物（如 JAR 包、Docker 镜像）存储在制品仓库中，供后续阶段或环境使用。

**环境变量与密钥管理：** 数据库密码、API Key 等敏感信息通过 CI 平台的密钥管理功能注入，不硬编码在配置文件中。

---

## 四、测试在 CI/CD 中的位置

### 4.1 测试金字塔与 CI/CD

```
          /\
         /  \        E2E 测试（UI 自动化）
        /    \       - 运行慢、成本高、数量少
       /──────\
      /        \     集成测试（API/服务间测试）
     /          \    - 运行速度中等、数量适中
    /────────────\
   /              \  单元测试（函数/方法级测试）
  /                \ - 运行快、成本低、数量多
 /──────────────────\
```

在 CI/CD 流水线中，测试的安排遵循测试金字塔原则：

| 测试层级 | 执行阶段 | 执行频率 | 通过标准 |
|---------|---------|---------|---------|
| 单元测试 | 每次提交 | 极高 | 覆盖率 >= 70%，全部通过 |
| 集成测试 | 每次提交或定时 | 高 | 关键接口全部通过 |
| API 测试 | 合并到主干时 | 中等 | 核心 API 全部通过 |
| UI 自动化测试 | 部署到 Staging 后 | 中等 | 核心业务流程通过 |
| 性能测试 | 发布前 | 低 | 响应时间、吞吐量达标 |
| 安全扫描 | 合并到主干时 | 中等 | 无高危漏洞 |

### 4.2 测试工程师在 CI/CD 中的职责

**基础设施层：**

- 维护测试环境的 Docker 镜像和 docker-compose 配置
- 管理测试数据（测试数据工厂、数据库初始化脚本）
- 维护测试工具链（测试框架、报告工具）

**测试脚本层：**

- 编写和维护自动化测试脚本（单元测试、接口测试、UI 测试）
- 确保测试脚本的稳定性和可维护性
- 处理测试环境依赖（Mock 服务、测试替身）

**流水线层：**

- 配置测试阶段在流水线中的触发条件
- 设置测试质量门禁（Quality Gate）
- 监控测试执行结果，分析失败原因

**报告与度量层：**

- 配置测试报告自动生成和分发
- 收集和分析测试指标（通过率、覆盖率、耗时趋势）
- 建立测试质量看板

### 4.3 测试质量门禁（Quality Gate）

质量门禁是流水线中的检查点，只有满足预设条件才能继续执行后续阶段：

```yaml
# 质量门禁示例
quality_gates:
  unit_test:
    pass_rate: 100%          # 单元测试必须全部通过
    coverage_threshold: 70%   # 代码覆盖率不低于 70%
    max_duration: 5m          # 单元测试总耗时不超过 5 分钟

  integration_test:
    pass_rate: 100%
    max_duration: 15m

  e2e_test:
    critical_pass_rate: 100%  # 核心场景必须全部通过
    overall_pass_rate: 95%    # 总体通过率不低于 95%
```

---

## 五、常见 CI/CD 工具对比

### 5.1 Jenkins

**简介：** Jenkins 是最老牌、最成熟的开源 CI/CD 工具，Java 编写，插件生态极其丰富。

**特点：**

- 完全开源免费，社区庞大
- 超过 1800 个插件，几乎支持所有工具和平台
- 需要自行部署和维护服务器
- 支持分布式构建（Master-Agent 架构）
- 配置方式：Jenkinsfile（声明式/脚本式 Pipeline）或 Web UI

**Jenkinsfile 示例：**

```groovy
pipeline {
    agent any

    environment {
        JAVA_HOME = tool(name: 'JDK17', type: 'jdk')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/your-org/your-repo.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                    jacoco(execPattern: 'target/jacoco.exec')
                }
            }
        }

        stage('Integration Test') {
            steps {
                sh 'docker-compose -f docker-compose.test.yml up -d'
                sh 'mvn verify -P integration'
            }
            post {
                always {
                    sh 'docker-compose -f docker-compose.test.yml down'
                }
            }
        }

        stage('Deploy to Staging') {
            when {
                branch 'main'
            }
            steps {
                sh 'kubectl apply -f k8s/staging/'
            }
        }

        stage('E2E Test') {
            steps {
                dir('tests/e2e') {
                    sh 'npm install'
                    sh 'npx playwright test'
                }
            }
            post {
                always {
                    publishHTML(target: [
                        reportDir: 'tests/e2e/playwright-report',
                        reportFiles: 'index.html',
                        reportName: 'E2E Test Report'
                    ])
                }
            }
        }
    }

    post {
        failure {
            // 测试失败时发送通知
            slackSend(channel: '#ci-alerts', message: "Build FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}")
        }
        success {
            slackSend(channel: '#ci-alerts', message: "Build SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}")
        }
    }
}
```

**适用场景：** 企业内部部署、需要高度定制化、已有运维团队维护基础设施。

---

### 5.2 GitHub Actions

**简介：** GitHub 原生的 CI/CD 平台，与 GitHub 仓库深度集成，2019 年推出。

**特点：**

- 与 GitHub 无缝集成，配置简单
- 云端托管，无需维护服务器（也支持自托管 Runner）
- 丰富的 Marketplace，数千个可复用的 Action
- 支持矩阵构建（多版本、多平台并行测试）
- 免费额度：公共仓库无限，私有仓库每月 2000 分钟

**配置文件 `.github/workflows/ci.yml` 示例：**

```yaml
name: CI Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        java-version: [ 17, 21 ]

    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: testpass
          MYSQL_DATABASE: testdb
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=3

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK ${{ matrix.java-version }}
        uses: actions/setup-java@v4
        with:
          java-version: ${{ matrix.java-version }}
          distribution: 'temurin'
          cache: maven

      - name: Build
        run: mvn clean package -DskipTests

      - name: Unit Test
        run: mvn test

      - name: Upload Test Reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-reports-java${{ matrix.java-version }}
          path: target/surefire-reports/

      - name: Integration Test
        run: mvn verify -P integration
        env:
          SPRING_DATASOURCE_URL: jdbc:mysql://localhost:3306/testdb

  e2e-test:
    needs: build-and-test
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: tests/e2e/package-lock.json

      - name: Install dependencies
        working-directory: tests/e2e
        run: npm ci

      - name: Install Playwright browsers
        working-directory: tests/e2e
        run: npx playwright install --with-deps

      - name: Run E2E Tests
        working-directory: tests/e2e
        run: npx playwright test

      - name: Upload Playwright Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: tests/e2e/playwright-report/

  notify:
    needs: [ build-and-test, e2e-test ]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Notify on Failure
        if: needs.build-and-test.result == 'failure' || needs.e2e-test.result == 'failure'
        run: |
          curl -X POST "${{ secrets.WEBHOOK_URL }}" \
            -H 'Content-Type: application/json' \
            -d '{"msg_type":"text","content":{"text":"CI Pipeline FAILED for ${{ github.sha }}"}}'
```

**适用场景：** 使用 GitHub 托管代码的团队、开源项目、中小团队快速上手。

---

### 5.3 GitLab CI

**简介：** GitLab 内置的 CI/CD 平台，与 GitLab 代码仓库一体化，无需额外安装。

**特点：**

- 与 GitLab 深度集成，开箱即用
- 配置文件为 `.gitlab-ci.yml`，简洁直观
- 内置容器注册表（Container Registry）
- 支持 Auto DevOps（自动检测项目类型并配置流水线）
- 支持环境和部署管理

**配置文件 `.gitlab-ci.yml` 示例：**

```yaml
image: maven:3.9-eclipse-temurin-17

stages:
  - build
  - test
  - deploy

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository"

cache:
  paths:
    - .m2/repository/

build:
  stage: build
  script:
    - mvn clean package -DskipTests
  artifacts:
    paths:
      - target/*.jar

unit-test:
  stage: test
  script:
    - mvn test
  artifacts:
    when: always
    reports:
      junit: target/surefire-reports/TEST-*.xml
    paths:
      - target/site/jacoco/

integration-test:
  stage: test
  services:
    - name: mysql:8.0
      alias: test-db
      variables:
        MYSQL_ROOT_PASSWORD: testpass
        MYSQL_DATABASE: testdb
  script:
    - mvn verify -P integration
  variables:
    SPRING_DATASOURCE_URL: "jdbc:mysql://test-db:3306/testdb"

e2e-test:
  stage: test
  image: mcr.microsoft.com/playwright:v1.48.0-jammy
  script:
    - cd tests/e2e
    - npm ci
    - npx playwright test
  artifacts:
    when: always
    paths:
      - tests/e2e/playwright-report/

deploy-staging:
  stage: deploy
  script:
    - kubectl config use-context staging
    - kubectl apply -f k8s/staging/
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - main
  when: manual
```

**适用场景：** 使用 GitLab 托管代码的团队、需要一体化 DevOps 平台、企业内部部署 GitLab。

---

### 5.4 Travis CI

**简介：** 最早的云端 CI 服务之一，与 GitHub 集成紧密，开源项目曾广泛使用。

**特点：**

- 云端托管，配置简单
- 对开源项目免费
- 配置文件为 `.travis.yml`
- 支持多语言、多平台
- 近年使用率下降，逐渐被 GitHub Actions 替代

**配置文件 `.travis.yml` 示例：**

```yaml
language: java

jdk:
  - openjdk17

services:
  - docker
  - mysql

before_install:
  - mysql -e 'CREATE DATABASE testdb;'

script:
  - mvn clean verify

after_success:
  - bash <(curl -s https://codecov.io/bash)

notifications:
  email:
    on_failure: always
    on_success: change
```

**适用场景：** 简单的开源项目、快速验证想法、对 CI 需求不复杂的场景。

---

### 5.5 工具对比总结

| 对比维度 | Jenkins | GitHub Actions | GitLab CI | Travis CI |
|---------|---------|---------------|-----------|-----------|
| 部署方式 | 自托管 | 云端（可自托管 Runner） | 云端/自托管 | 云端 |
| 费用 | 免费（自付服务器） | 公共免费，私有按分钟计费 | 免费/付费版 | 开源免费 |
| 配置方式 | Jenkinsfile / Web UI | YAML | YAML | YAML |
| 学习曲线 | 较陡 | 平缓 | 平缓 | 平缓 |
| 插件生态 | 极其丰富（1800+） | 丰富（Marketplace） | 内置功能多 | 有限 |
| 并行构建 | 支持（Agent 架构） | 支持（矩阵策略） | 支持 | 有限 |
| 容器支持 | 插件支持 | 原生支持 | 原生支持 | 支持 |
| 社区活跃度 | 高 | 极高（增长最快） | 高 | 下降中 |
| 适合团队规模 | 中大型 | 小型到大型 | 小型到大型 | 小型 |

**选型建议：**

- **代码托管在 GitHub → 优先选择 GitHub Actions**，集成最自然，上手最快
- **代码托管在 GitLab → 优先选择 GitLab CI**，开箱即用，无需额外配置
- **需要高度定制化和复杂流水线 → 选择 Jenkins**，插件生态最完善
- **快速验证或简单项目 → Travis CI** 也可以考虑，但新项目建议优先前三者

---

## 六、测试工程师的 CI/CD 实践建议

### 6.1 从零开始的行动清单

1. **第一步：** 确保项目有基本的自动化测试（至少单元测试）
2. **第二步：** 选择 CI 工具，创建最简单的流水线（仅运行测试）
3. **第三步：** 添加测试报告生成和结果通知
4. **第四步：** 增加集成测试和 API 测试阶段
5. **第五步：** 添加质量门禁（覆盖率阈值、通过率要求）
6. **第六步：** 集成 UI 自动化测试和性能测试
7. **第七步：** 优化流水线速度（缓存、并行、分层测试）

### 6.2 常见陷阱与应对

| 陷阱 | 表现 | 应对方案 |
|------|------|---------|
| 测试太慢 | 流水线运行超过 30 分钟 | 分层执行：快速反馈层（单元测试）+ 完整验证层（E2E） |
| 测试不稳定 | 间歇性失败（Flaky Test） | 隔离不稳定的测试，添加重试机制，逐步修复根因 |
| 环境问题 | 测试在本地通过、CI 失败 | 使用容器化环境，确保本地和 CI 环境一致 |
| 忽视失败 | 红灯长期不修复 | 建立"红灯必须立即修复"的团队文化 |
| 测试覆盖率虚高 | 覆盖率高但实际质量差 | 关注关键路径覆盖，结合代码审查 |

### 6.3 流水线优化技巧

**缓存依赖：** 将 Maven 的 `.m2`、npm 的 `node_modules`、pip 的缓存等配置为缓存项，避免每次下载。

**并行化：** 无依赖的测试套件并行执行。例如按模块拆分测试，同时运行。

**分层测试策略：** Pull Request 阶段只运行快速测试（单元测试 + 关键接口测试），合并到主干后再运行完整测试套件。

**智能触发：** 只有相关文件变更时才触发特定测试。例如只修改了前端代码，跳过后端测试。

---

## 七、总结

CI/CD 不仅仅是一套工具，更是一种工程文化。对测试工程师而言，CI/CD 的核心价值在于：

- **将测试嵌入开发流程**，而非开发完成后的独立阶段
- **用自动化替代重复劳动**，释放测试人员的创造力
- **建立质量反馈的快速闭环**，让问题在产生的瞬间被发现
- **用数据驱动质量决策**，通过测试指标持续改进

掌握 CI/CD 的概念和实践，是现代测试工程师从"手动测试执行者"转型为"质量保障工程师"的关键一步。

---

> 下一篇：[02-Jenkins 实践指南](./02-Jenkins实践指南.md)
