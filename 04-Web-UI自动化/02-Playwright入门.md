# Playwright 入门

> 本文面向没有 UI 自动化经验的测试工程师，从零开始讲解 Playwright 的核心概念与用法。读完本文，你将能够使用 Playwright 编写、运行和调试 Web UI 自动化测试脚本。

---

## 一、Playwright 介绍

### 1.1 什么是 Playwright

Playwright 是微软开源的 Web 端到端测试框架，支持 Chromium（Chrome/Edge）、Firefox、WebKit（Safari）三大浏览器引擎。它的核心设计理念是：**自动化测试应该可靠、快速、易调试**。

与 Selenium 通过 WebDriver 协议驱动浏览器不同，Playwright 直接通过浏览器的 DevTools Protocol（CDP）和各浏览器原生的自动化通道与浏览器通信，这带来了更稳定的自动化体验。

### 1.2 Playwright 的主要特性

| 特性 | 说明 |
|------|------|
| 多浏览器支持 | Chromium、Firefox、WebKit，一套代码跑三套引擎 |
| 自动等待 | 操作前自动等待元素可交互，告别 `time.sleep` |
| 无头/有头模式 | 默认无头运行，调试时可切换为有头模式 |
| 网络拦截 | 可以拦截和修改网络请求/响应 |
| 代码生成器 | 录制操作自动生成测试代码 |
| Trace Viewer | 可视化调试工具，回放测试执行全过程 |
| 内置断言 | 提供 `expect` API，支持自动重试断言 |
| 并行执行 | 测试文件默认并行，速度更快 |

### 1.3 Playwright vs Selenium 对比

| 维度 | Playwright | Selenium |
|------|-----------|----------|
| 通信协议 | 原生 DevTools Protocol / 浏览器专用通道 | WebDriver 协议（W3C） |
| 自动等待 | 内置，所有操作自动等待元素就绪 | 需手动实现或使用 WebDriverWait |
| 浏览器支持 | Chromium、Firefox、WebKit | 更广泛，包括 IE 等旧浏览器 |
| 移动端测试 | 有限支持（模拟设备） | 通过 Appium 支持真机 |
| 语言支持 | Python、Java、JS/TS、C# | 几乎所有主流语言 |
| 生态成熟度 | 较新但增长迅速 | 非常成熟，社区庞大 |
| 上手难度 | 较低，API 设计现代 | 中等，配置较多 |
| 并行执行 | 内置支持 | 需要额外配置（Grid 等） |
| 网络拦截 | 原生支持，简单易用 | 需借助代理或第三方库 |
| 录制回放 | 内置 codegen | 需第三方工具（Selenium IDE） |
| 适用场景 | 现代 Web 应用的端到端测试 | 跨浏览器兼容性测试、遗留系统 |
| 移动端 | 仅模拟设备 | Appium 真机测试 |

**总结**：如果你的项目是现代 Web 应用，且不需要测试 IE 或真机移动端，Playwright 是更优选择。如果需要广泛的浏览器兼容性或移动端真机测试，Selenium + Appium 生态更成熟。

---

## 二、安装与环境配置

### 2.1 环境要求

- **Node.js** 18 或更高版本（推荐使用 LTS 版本）
- **操作系统**：Windows 10+、macOS 12+、Ubuntu 20.04+

### 2.2 安装步骤

```bash
# 1. 创建项目目录
mkdir my-playwright-project
cd my-playwright-project

# 2. 初始化 Node.js 项目
npm init -y

# 3. 安装 Playwright Test（推荐方式，包含测试运行器）
npm init playwright@latest
```

执行 `npm init playwright@latest` 后，安装向导会询问你几个问题：

```
✔ Do you want to use TypeScript or JavaScript? · TypeScript
✔ Where to put your end-to-end tests? · tests
✔ Add a GitHub Actions workflow? · false
✔ Install Playwright browsers? · true    # 建议选 true，自动下载浏览器
```

安装完成后，项目结构如下：

```
my-playwright-project/
├── node_modules/
├── package.json
├── playwright.config.ts       # Playwright 配置文件
└── tests/
    └── example.spec.ts        # 示例测试文件
```

### 2.3 手动安装浏览器

如果安装时跳过了浏览器下载，可以手动执行：

```bash
# 下载所有支持的浏览器
npx playwright install

# 只下载 Chromium
npx playwright install chromium

# 安装系统依赖（Linux 服务器环境）
npx playwright install-deps
```

---

## 三、浏览器启动与配置

### 3.1 配置文件详解

Playwright 的核心配置文件是项目根目录下的 `playwright.config.ts`（或 `.js`）：

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  // 测试文件所在目录
  testDir: './tests',

  // 单个测试的超时时间（毫秒），默认 30000
  timeout: 30000,

  // 断言的超时时间，默认 5000
  expect: { timeout: 5000 },

  // 是否允许 test.only 跳过其他测试（CI 中建议 false）
  forbidOnly: !!process.env.CI,

  // 失败重试次数（CI 中建议重试 2 次）
  retries: process.env.CI ? 2 : 0,

  // 并行工作线程数
  workers: process.env.CI ? 1 : undefined,

  // 测试报告格式
  reporter: 'html',

  // 所有测试共享的配置
  use: {
    // 基础 URL，之后访问时可以用相对路径
    baseURL: 'https://demo.playwright.dev/todomvc',

    // 失败时自动截图
    screenshot: 'only-on-failure',

    // 失败时录制 trace
    trace: 'on-first-retry',
  },

  // 浏览器项目配置——同一测试跑多个浏览器
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    // 模拟移动设备
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
  ],

  // 测试启动前启动本地开发服务器
  // webServer: {
  //   command: 'npm run dev',
  //   url: 'http://localhost:3000',
  //   reuseExistingServer: !process.env.CI,
  // },
});
```

### 3.2 浏览器启动选项

在配置文件的 `use` 字段或测试代码中，可以控制浏览器的行为：

```typescript
use: {
  // 浏览器视口大小
  viewport: { width: 1280, height: 720 },

  // 是否无头运行（默认 true）
  headless: true,

  // 慢动作模式（毫秒），调试时可设为 100
  launchOptions: {
    slowMo: 0,
    // 额外的 Chromium 启动参数
    args: ['--disable-gpu'],
  },

  // 是否忽略 HTTPS 证书错误
  ignoreHTTPSErrors: true,

  // 模拟地理位置
  geolocation: { longitude: 116.4, latitude: 39.9 },
  permissions: ['geolocation'],

  // 模拟语言环境
  locale: 'zh-CN',

  // 模拟时区
  timezoneId: 'Asia/Shanghai',

  // 设备缩放因子
  deviceScaleFactor: 2,

  // 是否模拟触摸事件
  hasTouch: false,
}
```

---

## 四、定位器（Locator）API

定位器是 Playwright 中定位页面元素的核心 API。与传统的 `findElement` 不同，定位器是**懒执行**的——只有在你真正对它执行操作时才会去页面上查找元素。

### 4.1 创建定位器

```typescript
import { test, expect } from '@playwright/test';

test('定位器示例', async ({ page }) => {
  await page.goto('https://demo.playwright.dev/todomvc');

  // ========== 按角色定位（推荐） ==========
  // 通过 ARIA 角色定位，最符合用户视角
  const textbox = page.getByRole('textbox', { name: 'What needs to be done?' });
  const button = page.getByRole('button', { name: 'Submit' });
  const link = page.getByRole('link', { name: '首页' });
  const checkbox = page.getByRole('checkbox', { name: '同意条款' });
  const heading = page.getByRole('heading', { name: '登录' });

  // ========== 按文本内容定位 ==========
  // 精确匹配
  const exactText = page.getByText('Welcome');
  // 正则匹配
  const regexText = page.getByText(/welcome/i);

  // ========== 按 Label 定位表单元素 ==========
  const emailInput = page.getByLabel('邮箱');
  const passwordInput = page.getByLabel('密码');

  // ========== 按 placeholder 定位 ==========
  const searchInput = page.getByPlaceholder('请输入搜索关键词');

  // ========== 按 alt 文本定位图片 ==========
  const logo = page.getByAltText('公司 Logo');

  // ========== 按 title 定位 ==========
  const tooltip = page.getByTitle('点击查看详情');

  // ========== 按测试 ID 定位 ==========
  // 需要开发在元素上添加 data-testid 属性
  const submitBtn = page.getByTestId('submit-button');

  // ========== CSS 选择器（不推荐，但有时必要） ==========
  const item = page.locator('.todo-item');

  // ========== XPath（不推荐） ==========
  const element = page.locator('xpath=//div[@class="content"]');
});
```

### 4.2 定位器过滤与链式操作

```typescript
test('定位器过滤', async ({ page }) => {
  await page.goto('https://demo.playwright.dev/todomvc');

  // 添加几个待办项
  await page.getByPlaceholder('What needs to be done?').fill('买菜');
  await page.getByPlaceholder('What needs to be done?').press('Enter');
  await page.getByPlaceholder('What needs to be done?').fill('写代码');
  await page.getByPlaceholder('What needs to be done?').press('Enter');
  await page.getByPlaceholder('What needs to be done?').fill('锻炼');
  await page.getByPlaceholder('What needs to be done?').press('Enter');

  // ---------- filter：在多个匹配中筛选 ----------
  // 按文本筛选
  const todoItems = page.getByTestId('todo-title');
  const codingItem = todoItems.filter({ hasText: '写代码' });

  // 按子元素筛选：找到包含某个子元素的父元素
  const row = page.locator('li').filter({ has: page.getByText('写代码') });

  // ---------- nth：按索引取第 N 个 ----------
  const secondItem = todoItems.nth(1);

  // ---------- first / last ----------
  const firstItem = todoItems.first();
  const lastItem = todoItems.last();

  // ---------- hasText / hasNotText ----------
  const matchingItems = page.locator('li').filter({ hasText: '买' });

  // ---------- 子定位器链式调用 ----------
  const label = page.locator('li').filter({ hasText: '写代码' }).locator('label');

  // ---------- 兄弟元素定位 ----------
  // 通过 CSS 选择器的兄弟组合
  const sibling = page.locator('li.completed + li');
});
```

### 4.3 定位器最佳实践

```typescript
// 好的做法——面向用户的定位方式
await page.getByRole('button', { name: '提交' }).click();
await page.getByLabel('用户名').fill('admin');
await page.getByText('登录成功').waitFor();

// 不好的做法——依赖实现细节的定位方式
await page.locator('#btn-submit').click();          // 依赖 id 命名
await page.locator('.login-form > div > input').fill('admin');  // 依赖 DOM 结构
await page.locator('//button[text()="提交"]').click();         // XPath 脆弱
```

**优先级排序**：`getByRole` > `getByLabel` > `getByPlaceholder` > `getByText` > `getByTestId` > CSS 选择器 > XPath。

---

## 五、自动等待机制

自动等待是 Playwright 最重要的特性之一。传统 Selenium 测试中，你需要频繁使用 `WebDriverWait` 或 `time.sleep` 来处理元素加载延迟，而 Playwright 的**每个操作都会自动等待**。

### 5.1 自动等待的行为

当你对定位器执行操作时（如 `.click()`），Playwright 会自动执行以下检查序列：

1. 等待元素附加到 DOM
2. 等待元素可见
3. 等待元素稳定（不在动画中）
4. 等待元素未被其他元素遮挡
5. 等待元素启用（非 disabled）

只有当所有条件都满足后，才会执行操作。如果超时（默认 30 秒），测试将失败。

```typescript
test('自动等待演示', async ({ page }) => {
  await page.goto('https://example.com');

  // Playwright 会自动等待按钮可见、可点击后再执行
  // 不需要任何 sleep 或 waitFor
  await page.getByRole('button', { name: '加载数据' }).click();

  // 同样，fill 会自动等待输入框可用
  await page.getByLabel('用户名').fill('admin');

  // expect 也会自动重试，直到断言为真或超时
  await expect(page.getByText('加载完成')).toBeVisible();
});
```

### 5.2 手动等待（仅在必要时使用）

```typescript
test('手动等待', async ({ page }) => {
  // 等待特定元素出现
  await page.getByText('加载完成').waitFor();

  // 等待元素消失
  await page.getByRole('progressbar').waitFor({ state: 'detached' });

  // 等待网络请求完成
  await page.waitForResponse(resp =>
    resp.url().includes('/api/data') && resp.status() === 200
  );

  // 等待页面导航完成
  await page.waitForURL('**/dashboard');

  // 等待特定条件（尽量避免使用）
  await page.waitForTimeout(2000);  // 最后手段，固定等待
});
```

### 5.3 expect 断言的自动重试

`expect` 配合定位器使用时，会自动重试直到条件满足：

```typescript
test('自动重试断言', async ({ page }) => {
  await page.goto('https://demo.playwright.dev/todomvc');

  // 以下断言会自动重试（默认 5 秒内）
  await expect(page).toHaveTitle(/Playwright/);
  await expect(page.getByText('Hello')).toBeVisible();
  await expect(page.getByRole('button')).toBeEnabled();
  await expect(page.locator('.count')).toHaveText('3 items left');
  await expect(page.getByLabel('邮箱')).toHaveValue('test@example.com');

  // 也可以自定义超时
  await expect(page.getByText('加载完成')).toBeVisible({ timeout: 10000 });

  // 反向断言
  await expect(page.getByText('错误信息')).not.toBeVisible();
});
```

---

## 六、常用操作

### 6.1 页面导航

```typescript
test('页面导航', async ({ page }) => {
  // 访问 URL（如果配置了 baseURL，可以写相对路径）
  await page.goto('https://example.com');

  // 带等待策略的导航
  await page.goto('https://example.com', { waitUntil: 'domcontentloaded' });
  // waitUntil 选项：'load' | 'domcontentloaded' | 'networkidle' | 'commit'

  // 前进/后退
  await page.goBack();
  await page.goForward();

  // 刷新页面
  await page.reload();
});
```

### 6.2 表单交互

```typescript
test('表单操作', async ({ page }) => {
  await page.goto('https://example.com/login');

  // 输入文本——自动清空后输入
  await page.getByLabel('用户名').fill('admin');

  // 逐字符输入（模拟真实打字）
  await page.getByLabel('密码').pressSequentially('password123', { delay: 100 });

  // 清空输入框
  await page.getByLabel('用户名').clear();

  // 按键操作
  await page.getByLabel('密码').press('Enter');
  await page.keyboard.press('Escape');

  // 选择下拉框
  await page.getByLabel('城市').selectOption('beijing');
  await page.getByLabel('城市').selectOption({ label: '北京' });
  await page.getByLabel('城市').selectOption({ index: 1 });

  // 勾选/取消勾选复选框
  await page.getByLabel('同意条款').check();
  await page.getByLabel('同意条款').uncheck();

  // 单选按钮
  await page.getByLabel('男').check();

  // 上传文件
  await page.getByLabel('上传头像').setInputFiles('photo.png');
  await page.getByLabel('上传文件').setInputFiles(['file1.pdf', 'file2.pdf']);

  // 文件对话框
  const fileChooserPromise = page.waitForEvent('filechooser');
  await page.getByText('选择文件').click();
  const fileChooser = await fileChooserPromise;
  await fileChooser.setFiles('document.pdf');
});
```

### 6.3 点击与交互

```typescript
test('点击与其他交互', async ({ page }) => {
  // 普通点击
  await page.getByRole('button', { name: '提交' }).click();

  // 双击
  await page.getByText('可编辑标题').dblclick();

  // 右键
  await page.locator('.item').click({ button: 'right' });

  // 按住 Shift 点击
  await page.getByText('选项A').click({ modifiers: ['Shift'] });

  // 悬停
  await page.getByText('更多').hover();

  // 拖拽
  await page.locator('#source').dragTo(page.locator('#target'));

  // 滚动到元素可见
  await page.locator('#footer').scrollIntoViewIfNeeded();
});
```

### 6.4 截图与断言

```typescript
test('截图与断言', async ({ page }) => {
  await page.goto('https://example.com');

  // 整页截图
  await page.screenshot({ path: 'full-page.png', fullPage: true });

  // 元素截图
  await page.locator('.card').screenshot({ path: 'card.png' });

  // ---- 常用断言 ----
  // 页面标题
  await expect(page).toHaveTitle(/Example/);
  await expect(page).toHaveURL(/example\.com/);

  // 元素可见性
  await expect(page.getByText('欢迎')).toBeVisible();
  await expect(page.getByText('加载中')).toBeHidden();

  // 元素文本
  await expect(page.locator('.count')).toHaveText('3');
  await expect(page.locator('.list')).toContainText(['苹果', '香蕉']);

  // 输入框值
  await expect(page.getByLabel('邮箱')).toHaveValue('test@test.com');

  // CSS 属性
  await expect(page.locator('.highlight')).toHaveCSS('color', 'rgb(255, 0, 0)');

  // class 属性
  await expect(page.locator('.btn')).toHaveClass(/active/);

  // 元素数量
  await expect(page.locator('.todo-item')).toHaveCount(5);

  // 元素状态
  await expect(page.getByRole('button')).toBeEnabled();
  await expect(page.getByRole('checkbox')).toBeChecked();
});
```

### 6.5 弹窗处理

```typescript
test('弹窗与对话框', async ({ page }) => {
  // JavaScript alert/confirm/prompt 对话框
  page.on('dialog', async dialog => {
    console.log(`弹窗类型: ${dialog.type()}, 消息: ${dialog.message()}`);
    await dialog.accept();  // 或 dialog.dismiss()
  });
  await page.getByRole('button', { name: '删除' }).click();

  // 新窗口/新标签页
  const [newPage] = await Promise.all([
    page.waitForEvent('popup'),
    page.getByText('在新窗口打开').click(),
  ]);
  await newPage.waitForLoadState();
  await expect(newPage).toHaveTitle(/新页面/);
});
```

### 6.6 iframe 处理

```typescript
test('iframe 操作', async ({ page }) => {
  await page.goto('https://example.com/with-iframe');

  // 通过 name 或 url 定位 iframe
  const frame = page.frameLocator('#my-iframe');

  // 在 iframe 内定位元素并操作
  await frame.getByRole('button', { name: '提交' }).click();
  await expect(frame.getByText('提交成功')).toBeVisible();

  // 嵌套 iframe
  const nestedFrame = frame.frameLocator('iframe[name="nested"]');
  await expect(nestedFrame.locator('.content')).toHaveText('嵌套内容');
});
```

---

## 七、Page Object 模式在 Playwright 中的实现

Page Object Model（POM）是 UI 自动化测试的经典设计模式。它将页面的定位器和操作封装到独立的类中，使测试代码更易维护。

### 7.1 创建 Page Object

```typescript
// pages/TodoPage.ts
import { type Page, type Locator, expect } from '@playwright/test';

export class TodoPage {
  // 页面对象持有 page 实例
  readonly page: Page;

  // 将所有定位器集中定义
  readonly inputBox: Locator;
  readonly todoItems: Locator;
  readonly todoCount: Locator;
  readonly clearCompletedButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.inputBox = page.getByPlaceholder('What needs to be done?');
    this.todoItems = page.getByTestId('todo-item');
    this.todoCount = page.locator('.todo-count');
    this.clearCompletedButton = page.getByText('Clear completed');
  }

  // 封装页面操作
  async goto() {
    await this.page.goto('https://demo.playwright.dev/todomvc');
  }

  async addToDo(text: string) {
    await this.inputBox.fill(text);
    await this.inputBox.press('Enter');
  }

  async removeToDo(text: string) {
    const todo = this.todoItems.filter({ hasText: text });
    await todo.hover();
    await todo.getByLabel('Delete').click();
  }

  async markAsCompleted(text: string) {
    const todo = this.todoItems.filter({ hasText: text });
    await todo.getByRole('checkbox').check();
  }

  async clearCompleted() {
    await this.clearCompletedButton.click();
  }

  // 封装验证逻辑
  async expectItems(count: number) {
    await expect(this.todoItems).toHaveCount(count);
  }

  async expectItemText(index: number, text: string) {
    await expect(this.todoItems.nth(index)).toHaveText(text);
  }

  async expectCountText(text: string) {
    await expect(this.todoCount).toHaveText(text);
  }
}
```

### 7.2 在测试中使用 Page Object

```typescript
// tests/todo.spec.ts
import { test, expect } from '@playwright/test';
import { TodoPage } from '../pages/TodoPage';

test.describe('待办事项管理', () => {
  let todoPage: TodoPage;

  test.beforeEach(async ({ page }) => {
    todoPage = new TodoPage(page);
    await todoPage.goto();
  });

  test('添加待办事项', async () => {
    await todoPage.addToDo('买牛奶');
    await todoPage.addToDo('写周报');
    await todoPage.expectItems(2);
    await todoPage.expectItemText(0, '买牛奶');
  });

  test('标记完成并清除', async () => {
    await todoPage.addToDo('任务A');
    await todoPage.addToDo('任务B');
    await todoPage.markAsCompleted('任务A');
    await todoPage.clearCompleted();
    await todoPage.expectItems(1);
    await todoPage.expectItemText(0, '任务B');
  });

  test('删除待办事项', async () => {
    await todoPage.addToDo('临时任务');
    await todoPage.removeToDo('临时任务');
    await todoPage.expectItems(0);
  });
});
```

### 7.3 Page Object 设计建议

- **一个页面（或一个功能区域）对应一个 Page Object**
- **定位器集中在构造函数中定义**，便于维护
- **方法名用业务语言**（如 `addToDo` 而不是 `fillInputAndPressEnter`）
- **返回 this 或新的 Page Object** 以支持链式调用
- **不要在 Page Object 中写断言**（验证逻辑可放在 helper 方法中，但断言留在测试里更清晰）

---

## 八、Playwright Test 框架

### 8.1 测试结构

```typescript
// tests/user-management.spec.ts
import { test, expect } from '@playwright/test';

// test.describe 将相关测试分组
test.describe('用户管理模块', () => {

  // 每个测试之前执行
  test.beforeEach(async ({ page }) => {
    await page.goto('https://example.com');
    await page.getByLabel('用户名').fill('admin');
    await page.getByLabel('密码').fill('123456');
    await page.getByRole('button', { name: '登录' }).click();
    await page.waitForURL('**/dashboard');
  });

  // 每个测试之后执行
  test.afterEach(async ({ page }) => {
    // 清理操作，如登出
    await page.getByRole('button', { name: '退出' }).click();
  });

  test('查看用户列表', async ({ page }) => {
    await page.getByRole('link', { name: '用户管理' }).click();
    await expect(page.getByRole('row')).toHaveCount(11); // 10 条数据 + 表头
  });

  test('新增用户', async ({ page }) => {
    await page.getByRole('link', { name: '用户管理' }).click();
    await page.getByRole('button', { name: '新增用户' }).click();
    await page.getByLabel('姓名').fill('张三');
    await page.getByLabel('邮箱').fill('zhangsan@test.com');
    await page.getByRole('button', { name: '保存' }).click();
    await expect(page.getByText('新增成功')).toBeVisible();
  });

  // 跳过某个测试
  test.skip('暂未实现的功能', async ({ page }) => {
    // ...
  });

  // 只有这个测试会运行（调试时使用）
  // test.only('调试中的测试', async ({ page }) => { ... });
});
```

### 8.2 测试夹具（Fixtures）

```typescript
// tests/fixtures.ts
import { test as base, expect } from '@playwright/test';
import { TodoPage } from '../pages/TodoPage';

// 定义自定义夹具
type MyFixtures = {
  todoPage: TodoPage;
  authToken: string;
};

// 扩展基础 test 对象
export const test = base.extend<MyFixtures>({
  // 自动创建 TodoPage 实例，测试中直接使用
  todoPage: async ({ page }, use) => {
    const todoPage = new TodoPage(page);
    await todoPage.goto();
    await use(todoPage);  // 测试用例执行时使用这个实例
    // use() 之后的代码在测试结束后执行（清理）
  },

  // 异步夹具：获取认证 token
  authToken: async ({ request }, use) => {
    const response = await request.post('https://api.example.com/login', {
      data: { username: 'admin', password: '123456' },
    });
    const { token } = await response.json();
    await use(token);
  },
});

export { expect };
```

```typescript
// tests/todo-with-fixtures.spec.ts
import { test, expect } from './fixtures';

// 使用自定义夹具——todoPage 自动注入
test('使用夹具的测试', async ({ todoPage }) => {
  await todoPage.addToDo('通过夹具注入');
  await todoPage.expectItems(1);
});

test('使用认证 token', async ({ authToken, request }) => {
  const response = await request.get('https://api.example.com/user/profile', {
    headers: { Authorization: `Bearer ${authToken}` },
  });
  expect(response.ok()).toBeTruthy();
});
```

### 8.3 标签与过滤

```typescript
// 使用标签分类
test('快速冒烟测试 @smoke', async ({ page }) => {
  // ...
});

test('完整的回归测试 @regression', async ({ page }) => {
  // ...
});

test('支付流程 @smoke @payment', async ({ page }) => {
  // ...
});
```

```bash
# 命令行中按标签过滤
npx playwright test --grep @smoke           # 运行含 @smoke 的测试
npx playwright test --grep-invert @slow     # 排除含 @slow 的测试
npx playwright test tests/login.spec.ts     # 只运行特定文件
npx playwright test -g "登录"               # 按测试标题过滤
```

### 8.4 运行与调试命令

```bash
# 运行所有测试
npx playwright test

# 有头模式运行（可以看到浏览器）
npx playwright test --headed

# 只运行 Chromium
npx playwright test --project=chromium

# 运行单个文件
npx playwright test tests/login.spec.ts

# 并行度控制
npx playwright test --workers=4

# 失败后停止
npx playwright test --max-failures=1

# 查看 HTML 测试报告
npx playwright show-report

# 调试模式（打开 Playwright Inspector）
npx playwright test --debug
```

---

## 九、代码生成器（codegen）

代码生成器是 Playwright 的录制工具，可以录制你的浏览器操作并自动生成测试代码。对于初学者来说，这是快速学习 Playwright API 的利器。

### 9.1 启动代码生成器

```bash
# 启动录制器并打开指定网站
npx playwright codegen https://example.com

# 保存到文件
npx playwright codegen https://example.com -o tests/generated.spec.ts

# 指定浏览器
npx playwright codegen --browser=firefox https://example.com

# 指定视口和设备
npx playwright codegen --device="iPhone 13" https://example.com
```

### 9.2 使用代码生成器

启动后，会打开两个窗口：

1. **浏览器窗口**——你在这里操作页面
2. **Playwright Inspector 窗口**——实时显示生成的代码

在浏览器中正常操作即可，Playwright Inspector 会自动生成对应的代码：

```typescript
// 自动生成的代码示例
import { test, expect } from '@playwright/test';

test('test', async ({ page }) => {
  await page.goto('https://example.com/');
  await page.getByRole('link', { name: 'More information...' }).click();
  await page.getByLabel('Username').fill('admin');
  await page.getByLabel('Password').fill('secret');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page.getByText('Welcome')).toBeVisible();
});
```

### 9.3 codegen 的实用技巧

- 在 Inspector 窗口中点击定位器旁边的按钮，可以在不同定位策略间切换
- 录制的代码通常需要**手动优化**——合并重复的导航、提取 Page Object 等
- codegen 非常适合**快速了解某个元素的定位方式**，但不建议直接用于维护测试套件

---

## 十、Trace Viewer 调试

Trace Viewer 是 Playwright 的可视化调试工具，可以回放测试执行的完整过程，包括每一步操作的截图、网络请求、控制台日志等。

### 10.1 配置 Trace 录集

```typescript
// playwright.config.ts
use: {
  // 可选值：
  // 'off'         - 不录制
  // 'on'          - 始终录制
  // 'retain-on-failure' - 成功时删除，失败时保留
  // 'on-first-retry'    - 仅在第一次重试时录制（推荐 CI 使用）
  trace: 'on-first-retry',
}
```

### 10.2 在测试代码中控制

```typescript
test('手动控制 trace', async ({ page, context }) => {
  // 开始录制
  await context.tracing.start({ screenshots: true, snapshots: true });

  await page.goto('https://example.com');
  await page.getByRole('button', { name: '操作' }).click();

  // 停止并保存 trace 文件
  await context.tracing.stop({ path: 'trace.zip' });
});
```

### 10.3 查看 Trace

```bash
# 打开 HTML 报告（其中包含 trace 链接）
npx playwright show-report

# 直接打开 trace 文件
npx playwright show-trace trace.zip
```

Trace Viewer 提供以下信息：

- **时间线视图**：每一步操作的时间线，点击可跳转
- **操作详情**：点击某个操作，可以看到：
  - 操作前后的截图对比
  - 使用的定位器
  - 操作的参数和返回值
  - 网络请求
  - 控制台日志
- **DOM 快照**：可以检查操作时的 DOM 状态
- **Source 代码**：定位到对应的测试源代码

### 10.4 调试技巧汇总

| 场景 | 方法 |
|------|------|
| 测试失败了，想看发生了什么 | 开启 `trace: 'retain-on-failure'`，用 Trace Viewer 回放 |
| 元素找不到，想确认定位器 | 用 `npx playwright test --debug` 打开 Inspector，用 Pick Locator 工具 |
| 想逐步执行测试 | 用 `npx playwright test --debug`，然后点 Step Over |
| 想看某个操作时的页面快照 | 在 Trace Viewer 中点击对应步骤 |
| 测试只在 CI 上失败 | CI 中开启 `trace: 'on-first-retry'`，下载 trace.zip 本地查看 |
| 想在代码中暂停 | 在测试代码中加入 `await page.pause()` |

---

## 十一、Playwright vs Selenium 综合对比

### 11.1 代码风格对比

**Selenium 写法：**
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import time

driver = webdriver.Chrome()
driver.get("https://example.com")

# 需要手动等待
wait = WebDriverWait(driver, 10)
username_input = wait.until(
    EC.visibility_of_element_located((By.ID, "username"))
)
username_input.send_keys("admin")

# 需要手动等待元素可点击
submit_btn = wait.until(
    EC.element_to_be_clickable((By.XPATH, "//button[text()='登录']"))
)
submit_btn.click()

# 验证需要手动等待
success_msg = wait.until(
    EC.visibility_of_element_located((By.CLASS_NAME, "success"))
)
assert "登录成功" in success_msg.text

driver.quit()
```

**Playwright 写法：**
```typescript
import { test, expect } from '@playwright/test';

test('登录测试', async ({ page }) => {
  await page.goto('https://example.com');

  // 自动等待，无需手动处理
  await page.getByLabel('用户名').fill('admin');
  await page.getByRole('button', { name: '登录' }).click();

  // 断言自动重试
  await expect(page.getByText('登录成功')).toBeVisible();
});
```

### 11.2 选择建议

**选择 Playwright 的场景：**
- 现代 Web 应用（SPA、React、Vue、Angular 等）
- 团队希望快速上手，减少等待和重试代码
- 需要跨浏览器测试（Chrome、Firefox、Safari）
- 需要网络拦截、API Mock 等高级功能
- 重视调试体验（Trace Viewer）

**选择 Selenium 的场景：**
- 需要支持 IE 等旧浏览器
- 需要移动端真机测试（配合 Appium）
- 已有大量 Selenium 测试资产，迁移成本高
- 团队对 Selenium 生态非常熟悉
- 需要多语言支持（如 Go、Ruby、Rust）

---

## 十二、快速上手实战

以下是一个完整的、可直接运行的示例，演示如何测试一个真实的待办事项应用：

```typescript
// tests/todo-complete.spec.ts
import { test, expect } from '@playwright/test';

test.describe('待办事项应用完整测试', () => {

  test.beforeEach(async ({ page }) => {
    await page.goto('https://demo.playwright.dev/todomvc');
  });

  test('添加三个待办事项并验证计数', async ({ page }) => {
    const input = page.getByPlaceholder('What needs to be done?');

    // 添加三个待办项
    const items = ['学习 Playwright', '写自动化测试', '提交代码'];
    for (const item of items) {
      await input.fill(item);
      await input.press('Enter');
    }

    // 验证列表中有 3 项
    await expect(page.getByTestId('todo-title')).toHaveCount(3);

    // 验证计数显示 "3 items left"
    await expect(page.locator('.todo-count')).toHaveText('3 items left');
  });

  test('标记完成并验证', async ({ page }) => {
    const input = page.getByPlaceholder('What needs to be done?');

    await input.fill('任务一');
    await input.press('Enter');
    await input.fill('任务二');
    await input.press('Enter');

    // 完成第一个任务
    const firstTodo = page.getByTestId('todo-item').first();
    await firstTodo.getByRole('checkbox').check();

    // 验证计数变为 1
    await expect(page.locator('.todo-count')).toHaveText('1 item left');

    // 验证已完成的项有 completed 样式
    await expect(firstTodo).toHaveClass(/completed/);
  });

  test('切换过滤视图', async ({ page }) => {
    const input = page.getByPlaceholder('What needs to be done?');

    // 添加两个任务，完成一个
    await input.fill('活跃任务');
    await input.press('Enter');
    await input.fill('已完成任务');
    await input.press('Enter');
    await page.getByTestId('todo-item').last().getByRole('checkbox').check();

    // 点击 Active 过滤
    await page.getByRole('link', { name: 'Active' }).click();
    await expect(page.getByTestId('todo-item')).toHaveCount(1);
    await expect(page.getByTestId('todo-title')).toHaveText('活跃任务');

    // 点击 Completed 过滤
    await page.getByRole('link', { name: 'Completed' }).click();
    await expect(page.getByTestId('todo-item')).toHaveCount(1);
    await expect(page.getByTestId('todo-title')).toHaveText('已完成任务');

    // 点击 All 恢复全部
    await page.getByRole('link', { name: 'All' }).click();
    await expect(page.getByTestId('todo-item')).toHaveCount(2);
  });

  test('删除待办事项', async ({ page }) => {
    const input = page.getByPlaceholder('What needs to be done?');

    await input.fill('要删除的任务');
    await input.press('Enter');

    // 悬停后点击删除按钮
    const todoItem = page.getByTestId('todo-item');
    await todoItem.hover();
    await todoItem.getByLabel('Delete').click();

    // 验证列表为空
    await expect(page.getByTestId('todo-item')).toHaveCount(0);
  });
});
```

运行这个测试：

```bash
npx playwright test tests/todo-complete.spec.ts --headed
```

---

## 十三、总结

Playwright 以其现代化的 API 设计、自动等待机制和强大的调试工具，大幅降低了 Web UI 自动化测试的编写和维护成本。核心要点回顾：

1. **定位器优先用 `getByRole`、`getByLabel` 等面向用户的定位方式**，避免依赖 DOM 实现细节
2. **信任自动等待**，不要使用 `waitForTimeout` 或 sleep
3. **使用 Page Object 模式**组织测试代码，保持可维护性
4. **善用 codegen 快速了解定位策略**，但要手动优化生成的代码
5. **善用 Trace Viewer 调试失败的测试**，比截图更有价值
6. **从 `playwright.config.ts` 统一管理**浏览器配置、超时、重试策略

下一步建议：选择一个你熟悉的项目页面，用 codegen 录制基本操作，然后手动重构为 Page Object 模式的测试用例。
