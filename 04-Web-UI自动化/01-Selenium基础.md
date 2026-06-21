# Selenium 基础 -- Web UI 自动化入门

> **适用读者**：没有任何 UI 自动化经验的测试工程师。读完本文后，你将能够用 Selenium（以及 Playwright）独立编写完整的浏览器自动化脚本。

---

## 1. 为什么学 Web UI 自动化

在日常测试中，大量回归场景需要反复操作浏览器：登录、提交表单、验证页面元素。手工执行既耗时又容易遗漏。Web UI 自动化的核心价值是：

| 维度 | 手工测试 | UI 自动化 |
|------|---------|-----------|
| 回归速度 | 数小时 | 数分钟 |
| 一致性 | 受人为因素影响 | 完全一致 |
| 覆盖频率 | 每个版本 1-2 次 | 每次提交都跑 |
| 可追溯性 | 口头/截图 | 代码即用例 |

学习路径：**Selenium 基础 → 元素定位 → 等待策略 → 高级操作 → 框架搭建（pytest + Page Object）**。

---

## 2. 环境准备

### 2.1 安装 Python（如果尚未安装）

前往 https://www.python.org/downloads/ 下载 Python 3.9+，安装时勾选 "Add Python to PATH"。

验证：

```bash
python --version
# Python 3.11.4
```

### 2.2 安装 Selenium

```bash
pip install selenium
```

验证：

```bash
python -c "import selenium; print(selenium.__version__)"
# 4.21.0
```

### 2.3 安装 ChromeDriver（Selenium 4 新方式）

**Selenium 4.6+ 已内置 DriverManager**，绝大多数情况下你不需要手动下载 ChromeDriver。只需确保本机安装了 Chrome 浏览器，Selenium 会自动匹配版本。

```python
from selenium import webdriver

driver = webdriver.Chrome()  # 自动下载匹配的 ChromeDriver
driver.get("https://www.baidu.com")
print(driver.title)
driver.quit()
```

> **如果自动下载失败**（网络原因），可手动处理：
> 1. 查看 Chrome 版本：地址栏输入 `chrome://version`
> 2. 前往 https://googlechromelabs.github.io/chrome-for-testing/ 下载对应版本
> 3. 将 chromedriver.exe 放入系统 PATH 目录，或在代码中指定路径：
> ```python
> from selenium.webdriver.chrome.service import Service
> service = Service(executable_path=r"C:\tools\chromedriver.exe")
> driver = webdriver.Chrome(service=service)
> ```

---

## 3. 第一个 Selenium 脚本

```python
"""01_hello_selenium.py -- 打开百度并搜索"""
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
import time

# 1. 启动浏览器
driver = webdriver.Chrome()

# 2. 打开页面
driver.get("https://www.baidu.com")

# 3. 定位搜索框并输入关键词
search_box = driver.find_element(By.ID, "kw")
search_box.send_keys("Selenium 自动化测试")

# 4. 按回车搜索
search_box.send_keys(Keys.RETURN)

# 5. 等待结果加载
time.sleep(2)

# 6. 打印页面标题
print("页面标题:", driver.title)

# 7. 关闭浏览器
driver.quit()
```

运行：`python 01_hello_selenium.py`，你会看到 Chrome 自动打开、输入关键词、展示搜索结果、然后关闭。

---

## 4. 浏览器基础操作

### 4.1 启动与关闭

```python
from selenium import webdriver

# 启动（默认 Chrome）
driver = webdriver.Chrome()

# 常用选项
options = webdriver.ChromeOptions()
options.add_argument("--start-maximized")        # 最大化窗口
options.add_argument("--disable-notifications")  # 禁用通知
options.add_argument("--headless=new")           # 无头模式（不弹窗）
options.add_argument("--window-size=1920,1080")  # 指定窗口大小
options.add_experimental_option("excludeSwitches", ["enable-logging"])  # 隐藏日志

driver = webdriver.Chrome(options=options)

# 关闭
driver.close()   # 关闭当前标签页
driver.quit()    # 关闭整个浏览器（推荐）
```

### 4.2 页面导航

```python
driver.get("https://www.example.com")   # 打开 URL
driver.back()                            # 浏览器后退
driver.forward()                         # 浏览器前进
driver.refresh()                         # 刷新页面
print(driver.current_url)                # 当前 URL
print(driver.title)                      # 当前页面标题
```

### 4.3 窗口大小与全屏

```python
driver.set_window_size(1280, 720)
driver.maximize_window()
driver.minimize_window()
driver.fullscreen_window()
```

### 4.4 标签页管理

```python
# 获取所有窗口句柄
handles = driver.window_handles
print(f"共 {len(handles)} 个标签页")

# 切换到第二个标签页
driver.switch_to.window(handles[1])

# 打开新标签页（JavaScript）
driver.execute_script("window.open('https://www.example.com', '_blank');")
handles = driver.window_handles
driver.switch_to.window(handles[-1])  # 切换到最新标签页

# 关闭当前标签页，切回第一个
driver.close()
driver.switch_to.window(handles[0])
```

### 4.5 获取页面信息

```python
# 页面源码
html = driver.page_source

# Cookie
cookies = driver.get_cookies()
print(cookies)

# 执行 JS 获取页面高度
height = driver.execute_script("return document.body.scrollHeight")
```

---

## 5. 元素定位（核心重点）

元素定位是 UI 自动化的基石。Selenium 提供 8 种定位策略，通过 `find_element(By.xxx, "value")` 调用。

### 5.1 八种定位方式速查表

| 定位方式 | By 常量 | 示例 | 适用场景 |
|---------|---------|------|---------|
| ID | `By.ID` | `"kw"` | 最优先，唯一且稳定 |
| Name | `By.NAME` | `"wd"` | 表单元素常用 |
| Class Name | `By.CLASS_NAME` | `"s_ipt"` | 注意：只能写一个 class |
| Tag Name | `By.TAG_NAME` | `"input"` | 配合 find_elements 批量获取 |
| Link Text | `By.LINK_TEXT` | `"新闻"` | 精确匹配 `<a>` 标签文本 |
| Partial Link Text | `By.PARTIAL_LINK_TEXT` | `"新"` | 模糊匹配链接文本 |
| CSS Selector | `By.CSS_SELECTOR` | `"#kw"` / `".s_ipt"` | 推荐，语法强大 |
| XPath | `By.XPATH` | `"//input[@id='kw']"` | 最灵活，可向上/向下遍历 |

### 5.2 逐一举位方式详解

#### ID 定位（最推荐）

```python
from selenium.webdriver.common.by import By

element = driver.find_element(By.ID, "kw")
```

**前提**：元素必须有 `id` 属性，且页面中唯一。如果你的开发能给关键元素加 id，自动化维护成本会大幅降低。

#### Name 定位

```python
element = driver.find_element(By.NAME, "wd")
```

适用于表单元素（`<input>`, `<select>`, `<textarea>`）。

#### Class Name 定位

```python
element = driver.find_element(By.CLASS_NAME, "s_ipt")
```

**注意**：如果 class 有多个值（如 `class="s_ipt focus"`），只能写其中一个，否则报错。

#### Tag Name 定位

```python
# 获取页面上所有 <a> 标签
links = driver.find_elements(By.TAG_NAME, "a")
for link in links:
    print(link.text, link.get_attribute("href"))
```

单独使用 tag_name 定位不够精确，通常配合 `find_elements` 批量获取。

#### Link Text / Partial Link Text

```python
# 精确匹配
news_link = driver.find_element(By.LINK_TEXT, "新闻")

# 模糊匹配（包含即可）
news_link = driver.find_element(By.PARTIAL_LINK_TEXT, "新")
```

只能用于 `<a>` 标签。

#### CSS Selector（推荐）

CSS 选择器语法简洁，执行速度快，推荐优先使用。

```python
# 通过 id
element = driver.find_element(By.CSS_SELECTOR, "#kw")

# 通过 class
element = driver.find_element(By.CSS_SELECTOR, ".s_ipt")

# 通过属性
element = driver.find_element(By.CSS_SELECTOR, "input[name='wd']")

# 组合
element = driver.find_element(By.CSS_SELECTOR, "form#form input.s_ipt")

# 子元素
element = driver.find_element(By.CSS_SELECTOR, "div.result h3 a")

# 属性包含
element = driver.find_element(By.CSS_SELECTOR, "[class*='ipt']")

# 第 N 个子元素
element = driver.find_element(By.CSS_SELECTOR, "ul > li:nth-child(2)")
```

#### XPath（最灵活）

XPath 可以在 DOM 树中任意方向遍历，是定位"没有 id/class 的顽固元素"的终极武器。

```python
# 绝对路径（不推荐，脆弱）
element = driver.find_element(By.XPATH, "/html/body/div[1]/input")

# 相对路径（推荐）
element = driver.find_element(By.XPATH, "//input[@id='kw']")

# 属性匹配
element = driver.find_element(By.XPATH, "//input[@name='wd']")
element = driver.find_element(By.XPATH, "//a[contains(@href, 'news')]")

# 文本匹配
element = driver.find_element(By.XPATH, "//a[text()='新闻']")
element = driver.find_element(By.XPATH, "//a[contains(text(), '新')]")

# 父元素定位
element = driver.find_element(By.XPATH, "//input[@id='kw']/parent::form")

# 兄弟元素
element = driver.find_element(By.XPATH, "//input[@id='kw']/following-sibling::input")

# 逻辑组合
element = driver.find_element(By.XPATH, "//input[@type='text' and @name='wd']")

# 模糊匹配 class（class 含空格时常用）
element = driver.find_element(By.XPATH, "//div[contains(@class, 'result')]")
```

### 5.3 定位策略选择原则

```
优先级：ID > CSS Selector > XPath > 其他

建议：
1. 和开发沟通，关键元素加 id/name
2. 有 id 用 id，没有就用 CSS Selector
3. 需要向上遍历或复杂逻辑时用 XPath
4. 避免用绝对 XPath（/html/body/div[1]/...），一改就崩
```

### 5.4 find_element vs find_elements

```python
from selenium.webdriver.common.by import By

# find_element：返回第一个匹配元素，找不到抛异常
element = driver.find_element(By.CSS_SELECTOR, "h3")

# find_elements：返回列表，找不到返回空列表 []
elements = driver.find_elements(By.CSS_SELECTOR, "h3")
for el in elements:
    print(el.text)
```

---

## 6. 元素常用操作

### 6.1 点击（click）

```python
button = driver.find_element(By.ID, "su")
button.click()
```

### 6.2 输入文本（send_keys）

```python
input_box = driver.find_element(By.ID, "kw")
input_box.clear()                    # 先清空
input_box.send_keys("Hello World")   # 输入文本
input_box.send_keys(Keys.RETURN)     # 按回车
```

常用键盘按键：

```python
from selenium.webdriver.common.keys import Keys

input_box.send_keys(Keys.TAB)         # Tab
input_box.send_keys(Keys.ENTER)       # 回车
input_box.send_keys(Keys.CONTROL, 'a')  # Ctrl+A 全选
input_box.send_keys(Keys.CONTROL, 'c')  # Ctrl+C 复制
input_box.send_keys(Keys.ESCAPE)      # ESC
```

### 6.3 清空（clear）

```python
input_box.clear()
```

### 6.4 获取元素信息

```python
element = driver.find_element(By.ID, "kw")

# 文本内容（仅可见文本）
print(element.text)

# 属性值
print(element.get_attribute("value"))
print(element.get_attribute("href"))
print(element.get_attribute("class"))
print(element.get_attribute("outerHTML"))  # 整个元素 HTML

# CSS 值
print(element.value_of_css_property("color"))
print(element.value_of_css_property("font-size"))

# 元素状态
print(element.is_displayed())   # 是否可见
print(element.is_enabled())     # 是否可用
print(element.is_selected())    # 是否选中（checkbox/radio）

# 元素尺寸与位置
print(element.size)       # {'height': 40, 'width': 500}
print(element.location)   # {'x': 100, 'y': 200}
print(element.tag_name)   # 标签名，如 "input"
```

### 6.5 Playwright 对比写法

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=False)
    page = browser.new_page()
    page.goto("https://www.baidu.com")

    # 定位方式不同：直接用 CSS / text= / XPath
    page.fill("#kw", "Playwright 自动化测试")
    page.press("#kw", "Enter")
    page.wait_for_timeout(2000)
    print(page.title())

    browser.close()
```

Playwright 的定位语法更简洁，支持 `text=新闻`、`role=button[name="搜索"]` 等语义化定位。

---

## 7. 等待策略（至关重要）

Web 页面是异步加载的，元素不会瞬间出现。如果脚本比页面加载快，就会抛出 `NoSuchElementException`。等待策略是 UI 自动化稳定性的关键。

### 7.1 强制等待（time.sleep）

```python
import time
time.sleep(3)  # 固定等待 3 秒
```

**优点**：简单。**缺点**：浪费时间，不可靠（页面可能 3 秒还没加载完，也可能 0.5 秒就好了）。**只在调试时使用，正式代码中尽量避免**。

### 7.2 隐式等待（Implicit Wait）

```python
driver.implicitly_wait(10)  # 全局设置，最多等 10 秒
```

**原理**：调用 `find_element` 时，如果元素不存在，轮询查找，最多等 10 秒。一旦找到就立即返回。

**特点**：
- 全局生效，设置一次即可
- 只对 `find_element` / `find_elements` 生效
- 不影响其他操作（如 `click`、`text`）
- 如果 10 秒内仍找不到，抛出 `NoSuchElementException`

**建议**：可以设置一个较短的隐式等待（3-5 秒）作为兜底，但不要依赖它做主要等待。

### 7.3 显式等待（Explicit Wait）-- 推荐

显式等待是最精准、最推荐的等待方式。它等待的是**某个条件成立**，而非固定时间。

```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.by import By

# 最多等 10 秒，每 0.5 秒检查一次，直到条件成立
element = WebDriverWait(driver, 10, poll_frequency=0.5).until(
    EC.presence_of_element_located((By.ID, "content"))
)
```

#### 常用 expected_conditions

| 条件 | 含义 |
|------|------|
| `presence_of_element_located` | 元素出现在 DOM 中（不要求可见） |
| `visibility_of_element_located` | 元素可见（有宽高、不 display:none） |
| `element_to_be_clickable` | 元素可见且可点击（推荐用于按钮） |
| `text_to_be_present_in_element` | 元素内包含指定文本 |
| `title_contains` | 页面标题包含指定字符串 |
| `url_contains` | URL 包含指定字符串 |
| `alert_is_present` | 弹窗出现 |
| `frame_to_be_available_and_switch_to_it` | iframe 可用并切入 |
| `number_of_windows_to_be` | 窗口数量等于指定值 |
| `invisibility_of_element_located` | 元素消失（用于等待加载动画消失） |

#### 实战示例

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

driver = webdriver.Chrome()
driver.get("https://www.example.com/login")

wait = WebDriverWait(driver, 15)

# 等待用户名输入框可见
username_input = wait.until(
    EC.visibility_of_element_located((By.ID, "username"))
)
username_input.send_keys("admin")

# 等待密码输入框可见
password_input = wait.until(
    EC.visibility_of_element_located((By.ID, "password"))
)
password_input.send_keys("123456")

# 等待登录按钮可点击
login_btn = wait.until(
    EC.element_to_be_clickable((By.ID, "loginBtn"))
)
login_btn.click()

# 等待页面跳转，标题包含"首页"
wait.until(EC.title_contains("首页"))
print("登录成功，当前标题:", driver.title)

driver.quit()
```

#### 自定义等待条件

```python
# 等待元素的文本变为某个值
def text_is(locator, expected_text):
    def _predicate(driver):
        element = driver.find_element(*locator)
        if element.text == expected_text:
            return element
        return False
    return _predicate

wait = WebDriverWait(driver, 10)
result = wait.until(text_is((By.ID, "status"), "完成"))
```

### 7.4 等待策略总结

```
显式等待 > 隐式等待 > 强制等待

最佳实践：
1. 全局隐式等待设置 3-5 秒作为兜底
2. 关键操作使用显式等待，等待具体条件
3. 不要在正式代码中使用 time.sleep
4. 等待超时时间根据网络环境调整（线上环境可能更慢）
```

### 7.5 Playwright 的等待机制

Playwright 默认内置了自动等待，大多数操作会自动等待元素可操作：

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto("https://www.example.com")

    # Playwright 自动等待元素可见且可点击
    page.click("#loginBtn")

    # 显式等待某个选择器出现
    page.wait_for_selector("#dashboard", state="visible")

    # 等待网络空闲（所有请求完成）
    page.wait_for_load_state("networkidle")

    # 等待特定 URL
    page.wait_for_url("**/dashboard**")

    browser.close()
```

Playwright 的自动等待大大减少了显式等待代码，这是它相比 Selenium 的一大优势。

---

## 8. 高级元素处理

### 8.1 下拉框（Select）

HTML 中的 `<select>` 元素需要用 `Select` 类处理：

```html
<select id="city">
    <option value="beijing">北京</option>
    <option value="shanghai">上海</option>
    <option value="guangzhou">广州</option>
</select>
```

```python
from selenium.webdriver.support.ui import Select

# 定位 <select> 元素
select_element = driver.find_element(By.ID, "city")
select = Select(select_element)

# 方式一：按可见文本选择
select.select_by_visible_text("上海")

# 方式二：按 value 属性选择
select.select_by_value("shanghai")

# 方式三：按索引选择（从 0 开始）
select.select_by_index(1)

# 获取所有选项
options = select.options
for opt in options:
    print(opt.text, opt.get_attribute("value"))

# 获取当前选中项
selected = select.first_selected_option
print("当前选中:", selected.text)

# 取消选择（仅限多选下拉框）
select.deselect_all()
```

**如果不是标准 `<select>`，而是自定义下拉框（div/li 模拟的）**：

```python
# 点击下拉框触发选项列表
driver.find_element(By.CSS_SELECTOR, ".dropdown-trigger").click()

# 等待选项出现
WebDriverWait(driver, 5).until(
    EC.visibility_of_element_located((By.CSS_SELECTOR, ".dropdown-menu"))
)

# 点击目标选项
driver.find_element(By.XPATH, "//li[text()='北京']").click()
```

### 8.2 弹窗处理（Alert / Confirm / Prompt）

```python
# 触发弹窗后...
# 切换到弹窗
alert = driver.switch_to.alert

# 读取弹窗文本
print(alert.text)

# 接受（点击"确定"）
alert.accept()

# 取消（点击"取消"）
alert.dismiss()

# 输入文本（仅 Prompt 弹窗）
alert.send_keys("hello")

# 使用显式等待弹窗出现
alert = WebDriverWait(driver, 5).until(EC.alert_is_present())
alert.accept()
```

### 8.3 iframe 处理

iframe 是页面中的嵌套页面，必须先切入才能操作其中的元素。

```html
<iframe id="myFrame" src="inner.html"></iframe>
```

```python
# 方式一：通过 id/name 切入
driver.switch_to.frame("myFrame")

# 方式二：通过 index 切入（从 0 开始）
driver.switch_to.frame(0)

# 方式三：通过 WebElement 切入
iframe_el = driver.find_element(By.ID, "myFrame")
driver.switch_to.frame(iframe_el)

# 切入后即可正常操作 iframe 内的元素
driver.find_element(By.ID, "innerButton").click()

# 操作完毕，切回主文档
driver.switch_to.default_content()

# 切回上一层 iframe（嵌套 iframe 时用）
driver.switch_to.parent_frame()
```

**使用显式等待 iframe 可用**：

```python
WebDriverWait(driver, 10).until(
    EC.frame_to_be_available_and_switch_to_it((By.ID, "myFrame"))
)
# 之后直接操作 iframe 内元素
```

### 8.4 多窗口处理

```python
# 记录当前窗口
main_window = driver.current_handle

# 触发新窗口打开（如点击链接 target="_blank"）
driver.find_element(By.LINK_TEXT, "新窗口链接").click()

# 等待新窗口出现
WebDriverWait(driver, 10).until(EC.number_of_windows_to_be(2))

# 获取所有窗口句柄
all_handles = driver.window_handles

# 切换到新窗口
for handle in all_handles:
    if handle != main_window:
        driver.switch_to.window(handle)
        break

print("新窗口标题:", driver.title)
print("新窗口 URL:", driver.current_url)

# 在新窗口操作...
driver.find_element(By.ID, "someButton").click()

# 切回主窗口
driver.switch_to.window(main_window)

# 关闭新窗口再切回
driver.switch_to.window(all_handles[-1])
driver.close()
driver.switch_to.window(main_window)
```

### 8.5 鼠标操作（ActionChains）

```python
from selenium.webdriver.common.action_chains import ActionChains

element = driver.find_element(By.ID, "target")
actions = ActionChains(driver)

# 鼠标悬停
actions.move_to_element(element).perform()

# 右键
actions.context_click(element).perform()

# 双击
actions.double_click(element).perform()

# 拖拽
source = driver.find_element(By.ID, "drag")
target = driver.find_element(By.ID, "drop")
actions.drag_and_drop(source, target).perform()

# 链式操作
actions.move_to_element(element).click().perform()
```

### 8.6 文件上传

```python
# 方式一：send_keys（简单场景）
upload_input = driver.find_element(By.CSS_SELECTOR, "input[type='file']")
upload_input.send_keys(r"D:\test_files\photo.jpg")

# 方式二：非 input 元素上传，需借助 AutoIt / pyautogui 等工具
```

---

## 9. 截图

截图是 UI 自动化调试和失败留证的必备手段。

```python
# 整页截图
driver.save_screenshot("screenshot.png")

# 截图并保存到指定路径
driver.save_screenshot(r"D:\screenshots\login_page.png")

# 元素截图
element = driver.find_element(By.ID, "content")
element.screenshot("element.png")

# 截图为二进制数据（可用于嵌入报告）
png_data = driver.get_screenshot_as_png()
with open("screenshot.png", "wb") as f:
    f.write(png_data)

# Base64 格式
base64_data = driver.get_screenshot_as_base64()
```

**失败自动截图的装饰器**：

```python
import functools
import os
from datetime import datetime

def screenshot_on_failure(driver, save_dir="screenshots"):
    """装饰器：测试失败时自动截图"""
    os.makedirs(save_dir, exist_ok=True)
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            try:
                return func(*args, **kwargs)
            except Exception as e:
                timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
                filename = f"{func.__name__}_{timestamp}.png"
                filepath = os.path.join(save_dir, filename)
                driver.save_screenshot(filepath)
                print(f"截图已保存: {filepath}")
                raise
        return wrapper
    return decorator
```

**Playwright 截图**：

```python
page.screenshot(path="full_page.png", full_page=True)
page.locator("#content").screenshot(path="element.png")
```

---

## 10. 执行 JavaScript

当 Selenium 原生 API 无法完成某些操作时，可以通过 `execute_script` 执行 JavaScript。

### 10.1 基础用法

```python
# 执行简单 JS
driver.execute_script("alert('Hello!');")

# 获取返回值
title = driver.execute_script("return document.title;")
height = driver.execute_script("return document.body.scrollHeight;")
url = driver.execute_script("return window.location.href;")

# 传参
driver.execute_script("document.getElementById('kw').value = arguments[0];", "Selenium")
```

### 10.2 常见场景

```python
# 滚动到页面底部
driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")

# 滚动到指定元素
element = driver.find_element(By.ID, "footer")
driver.execute_script("arguments[0].scrollIntoView(true);", element)

# 移除元素属性（如 readonly）
driver.execute_script("arguments[0].removeAttribute('readonly');", element)

# 修改元素样式
driver.execute_script("arguments[0].style.border='3px solid red';", element)

# 点击被遮挡的元素
driver.execute_script("arguments[0].click();", element)

# 获取异步数据
result = driver.execute_async_script("""
    var callback = arguments[arguments.length - 1];
    setTimeout(function() {
        callback('异步结果');
    }, 2000);
""")
print(result)  # "异步结果"
```

### 10.3 Playwright 的 JavaScript 执行

```python
# 同步执行
title = page.evaluate("document.title")

# 带参数
page.evaluate("el => el.style.border = '3px solid red'", page.locator("#target").element_handle())

# 异步执行
result = page.evaluate("async () => { await fetch('/api/data'); return 'done'; }")
```

---

## 11. Selenium vs Playwright 对比

| 特性 | Selenium | Playwright |
|------|----------|------------|
| 自动等待 | 无，需手动设置 | 内置，开箱即用 |
| 安装复杂度 | 需配置 Driver | `playwright install` 一条命令 |
| 浏览器支持 | Chrome / Firefox / Safari / Edge | Chromium / Firefox / WebKit |
| 执行速度 | 较快 | 更快（CDP 协议直接通信） |
| API 风格 | 命令式 | 命令式 + 链式调用 |
| 社区成熟度 | 极高，资料丰富 | 快速增长中 |
| 录制工具 | Selenium IDE | `playwright codegen` |
| 并行执行 | 需配合 pytest-xdist | 原生支持 |

**Playwright 快速上手**：

```bash
pip install playwright
playwright install
```

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=False)
    context = browser.new_context(
        viewport={"width": 1280, "height": 720},
        locale="zh-CN"
    )
    page = context.new_page()
    page.goto("https://www.baidu.com")
    page.fill("#kw", "Playwright 测试")
    page.press("#kw", "Enter")
    page.wait_for_load_state("networkidle")
    print(page.title())

    # 录制模式（会打开浏览器和代码生成器）
    # 命令行：playwright codegen https://www.baidu.com

    browser.close()
```

---

## 12. 完整实战示例：百度搜索并验证结果

```python
"""
实战：百度搜索并验证结果
演示：元素定位、等待策略、断言、截图
"""
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import os

def test_baidu_search():
    # 配置
    options = webdriver.ChromeOptions()
    options.add_argument("--start-maximized")
    options.add_experimental_option("excludeSwitches", ["enable-logging"])
    driver = webdriver.Chrome(options=options)
    wait = WebDriverWait(driver, 10)

    try:
        # 1. 打开百度
        driver.get("https://www.baidu.com")

        # 2. 等待搜索框可见并输入
        search_box = wait.until(
            EC.visibility_of_element_located((By.ID, "kw"))
        )
        search_box.clear()
        search_box.send_keys("Python 自动化测试")

        # 3. 等待搜索按钮可点击并点击
        search_btn = wait.until(
            EC.element_to_be_clickable((By.ID, "su"))
        )
        search_btn.click()

        # 4. 等待搜索结果出现
        results = wait.until(
            EC.visibility_of_element_located((By.CSS_SELECTOR, "#content_left"))
        )

        # 5. 验证结果
        result_items = driver.find_elements(By.CSS_SELECTOR, "#content_left .result")
        print(f"搜索到 {len(result_items)} 条结果")
        assert len(result_items) > 0, "搜索结果不应为空"

        # 6. 打印前 3 条结果标题
        for i, item in enumerate(result_items[:3]):
            title = item.find_element(By.CSS_SELECTOR, "h3").text
            print(f"  结果 {i+1}: {title}")

        # 7. 截图
        os.makedirs("screenshots", exist_ok=True)
        driver.save_screenshot("screenshots/baidu_search_result.png")
        print("截图已保存")

        # 8. 验证标题包含关键词
        assert "Python" in driver.title or "自动化" in driver.title, \
            f"标题不含预期关键词: {driver.title}"
        print("测试通过！")

    except Exception as e:
        driver.save_screenshot("screenshots/baidu_search_error.png")
        print(f"测试失败: {e}")
        raise

    finally:
        driver.quit()

if __name__ == "__main__":
    test_baidu_search()
```

---

## 13. 常见问题与排错

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| `NoSuchElementException` | 元素未加载或定位错误 | 使用显式等待；检查定位表达式 |
| `ElementNotInteractableException` | 元素存在但不可交互 | 等待元素可点击；用 JS 点击 |
| `StaleElementReferenceException` | DOM 刷新导致元素失效 | 重新定位元素 |
| `TimeoutException` | 等待超时 | 增加等待时间；检查条件是否正确 |
| `ElementClickInterceptedException` | 元素被遮挡 | 滚动到元素；关闭遮挡层；用 JS 点击 |
| ChromeDriver 版本不匹配 | Chrome 自动更新 | 使用 Selenium 4 自动管理；或手动下载匹配版本 |

**调试技巧**：

```python
# 打印页面源码，检查元素是否存在
print(driver.page_source[:2000])

# 打印当前 URL，确认是否跳转
print(driver.current_url)

# 用 execute_script 高亮元素
driver.execute_script("arguments[0].style.border='3px solid red';", element)

# 暂停执行，手动检查浏览器
import pdb; pdb.set_trace()
```

---

## 14. 本章小结

| 知识点 | 要点 |
|--------|------|
| 环境搭建 | `pip install selenium`，Selenium 4 自动管理 ChromeDriver |
| 八种定位 | ID、Name、Class、Tag、LinkText、PartialLinkText、CSS、XPath |
| 核心操作 | click / send_keys / clear / text / get_attribute |
| 等待策略 | 隐式等待兜底 + 显式等待精准控制，避免 time.sleep |
| 高级处理 | Select 下拉框、Alert 弹窗、iframe 切入、多窗口切换 |
| 截图 | save_screenshot / element.screenshot |
| JS 执行 | execute_script 处理特殊场景 |
| Playwright | 自动等待、安装简便、API 简洁，建议作为 Selenium 的补充学习 |

**下一步**：学习 pytest 框架整合 Selenium，搭建 Page Object Model（POM）自动化框架，参见后续「框架搭建」章节。
