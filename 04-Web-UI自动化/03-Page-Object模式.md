# Page Object 模式（PO模式）

## 一、什么是 Page Object 模式

Page Object 模式（简称 PO 模式）是 Selenium 官方推荐的一种 UI 自动化测试设计模式。它的核心思想非常简单：**把每一个页面看作一个对象，把页面上的元素和操作都封装到这个对象里面**。

用一个生活中的比喻来理解：

> 你去餐厅吃饭，你不需要知道厨师是怎么炒菜的、厨房里的锅碗瓢盆放在哪里。你只需要告诉服务员"我要一份宫保鸡丁"，服务员会帮你处理所有的细节。
>
> PO 模式也是一样——测试脚本不需要关心元素定位符是什么、按钮在页面的哪个位置，它只需要调用页面对象提供的方法就行了。

### PO 模式的基本结构

```
┌─────────────────────────────────────────────────┐
│                   测试用例层                       │
│  test_login.py / test_shopping.py                │
│  只关心：业务逻辑、断言、测试数据                    │
├─────────────────────────────────────────────────┤
│                   页面对象层                       │
│  LoginPage / HomePage / CartPage                 │
│  封装：元素定位、页面操作方法                        │
├─────────────────────────────────────────────────┤
│                   基础设施层                       │
│  浏览器驱动、等待机制、日志、截图                    │
└─────────────────────────────────────────────────┘
```

### 一个最简单的对比

**没有使用 PO 模式的代码：**

```python
# test_login_bad.py —— 定位符散落在测试用例中，难以维护
from selenium import webdriver
from selenium.webdriver.common.by import By

def test_login():
    driver = webdriver.Chrome()
    driver.get("https://example.com/login")
    driver.find_element(By.ID, "username").send_keys("admin")
    driver.find_element(By.ID, "password").send_keys("123456")
    driver.find_element(By.ID, "login-btn").click()
    assert "首页" in driver.title
    driver.quit()

def test_login_failed():
    driver = webdriver.Chrome()
    driver.get("https://example.com/login")
    driver.find_element(By.ID, "username").send_keys("wrong")     # 同样的定位符重复出现
    driver.find_element(By.ID, "password").send_keys("wrong")
    driver.find_element(By.ID, "login-btn").click()                # 如果 ID 改了，所有地方都要改
    assert "错误" in driver.page_source
    driver.quit()
```

**使用 PO 模式的代码：**

```python
# test_login_good.py —— 测试用例只关注业务逻辑
def test_login_success(login_page):
    login_page.login("admin", "123456")
    assert login_page.is_on_home_page()

def test_login_failed(login_page):
    login_page.login("wrong", "wrong")
    assert login_page.get_error_message() == "用户名或密码错误"
```

区别一目了然：PO 模式让测试用例变得简洁、可读，定位符的变更只需要修改页面对象，不影响测试用例。

---

## 二、为什么使用 PO 模式

### 1. 解决代码重复问题

在没有 PO 模式的项目中，定位符（如 `By.ID, "username"`）会散落在每个测试文件中。如果开发改了元素 ID，你可能需要修改几十个文件。PO 模式让定位符集中管理，修改一处即可。

### 2. 提高代码可读性

`login_page.login("admin", "123456")` 比一连串 `find_element` + `send_keys` + `click` 清晰得多。不懂代码的产品经理也能大致看懂测试用例在做什么。

### 3. 提高可维护性

页面结构变化时，只需要修改对应的 Page Object 类，测试用例层完全不需要改动。这是 PO 模式最大的价值。

### 4. 支持团队协作

不同测试工程师可以同时开发不同页面的 Page Object，互不冲突。页面对象就像团队之间的"接口契约"。

### 5. 支持代码复用

多个测试用例可以共享同一个页面对象的方法。比如登录操作，在下单流程、修改密码流程、查看订单流程中都会用到，写一次即可。

---

## 三、PO 模式的设计原则

### 原则一：页面对象不应该暴露内部实现

```python
# 错误做法：让测试用例直接操作元素
login_page.username_input.send_keys("admin")

# 正确做法：通过方法封装操作
login_page.input_username("admin")
# 或更简洁
login_page.login("admin", "123456")
```

### 原则二：页面对象的方法应该表达业务动作

```python
# 不好的命名：描述的是"怎么做"
def click_submit_button(self):
    ...

# 好的命名：描述的是"做什么"
def submit_order(self):
    ...
def login(self, username, password):
    ...
```

### 原则三：方法之间保持独立，不要在页面对象中做断言

```python
# 错误做法：页面对象里包含断言
def login_and_verify(self, username, password):
    self.input_username(username)
    self.input_password(password)
    self.click_login()
    assert "首页" in self.driver.title  # 断言不应该出现在页面对象中

# 正确做法：页面对象只返回结果，断言留给测试用例
def get_error_message(self):
    return self.driver.find_element(By.CLASS_NAME, "error-msg").text
```

### 原则四：页面对象的方法可以返回其他页面对象

```python
def login(self, username, password):
    self.input_username(username)
    self.input_password(password)
    self.click_login()
    return HomePage(self.driver)  # 登录成功后跳转到首页，返回首页对象
```

### 原则五：不要在一个页面对象中引用另一个页面的定位符

每个页面对象只管自己页面的元素。如果需要操作另一个页面，应该返回那个页面的对象。

---

## 四、用 Selenium 实现 PO 模式

### 4.1 项目目录结构

```
selenium_po_project/
├── pages/                      # 页面对象层
│   ├── __init__.py
│   ├── base_page.py           # 基类：所有页面共用的方法
│   ├── login_page.py          # 登录页面
│   ├── home_page.py           # 首页
│   └── cart_page.py           # 购物车页面
├── tests/                      # 测试用例层
│   ├── __init__.py
│   ├── conftest.py            # pytest fixture
│   ├── test_login.py          # 登录相关测试
│   └── test_cart.py           # 购物车相关测试
├── config/                     # 配置
│   └── config.py              # 全局配置（URL、超时时间等）
├── reports/                    # 测试报告输出目录
├── screenshots/                # 截图目录
├── conftest.py                 # 根目录 conftest
├── pytest.ini                  # pytest 配置
└── requirements.txt            # 依赖
```

### 4.2 基础设施层：BasePage 基类

基类是 PO 模式的核心。它封装了所有页面共用的操作：元素定位、点击、输入、等待、截图等。

```python
# pages/base_page.py
import logging
import time
from selenium.webdriver.remote.webdriver import WebDriver
from selenium.webdriver.remote.webelement import WebElement
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.common.exceptions import (
    TimeoutException,
    NoSuchElementException,
    ElementClickInterceptedException
)
from config.config import Config

# 配置日志
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)


class BasePage:
    """页面基类，封装所有页面共用的操作方法"""

    def __init__(self, driver: WebDriver):
        self.driver = driver
        self.wait = WebDriverWait(driver, Config.IMPLICIT_WAIT)
        self.timeout = Config.IMPLICIT_WAIT

    # ── 元素定位 ──────────────────────────────────────────────

    def find_element(self, locator: tuple) -> WebElement:
        """
        查找单个元素，带显式等待
        :param locator: 定位符元组，如 (By.ID, "username")
        :return: WebElement 对象
        """
        try:
            logger.info(f"查找元素: {locator}")
            element = self.wait.until(EC.presence_of_element_located(locator))
            return element
        except TimeoutException:
            logger.error(f"查找元素超时: {locator}")
            self.save_screenshot(f"find_element_timeout_{int(time.time())}")
            raise

    def find_elements(self, locator: tuple) -> list:
        """查找多个元素"""
        try:
            logger.info(f"查找多个元素: {locator}")
            elements = self.wait.until(EC.presence_of_all_elements_located(locator))
            return elements
        except TimeoutException:
            logger.warning(f"未找到匹配的元素列表: {locator}")
            return []

    def find_clickable_element(self, locator: tuple) -> WebElement:
        """查找可点击的元素"""
        try:
            element = self.wait.until(EC.element_to_be_clickable(locator))
            return element
        except TimeoutException:
            logger.error(f"元素不可点击: {locator}")
            self.save_screenshot(f"clickable_timeout_{int(time.time())}")
            raise

    # ── 基础操作 ──────────────────────────────────────────────

    def click(self, locator: tuple):
        """点击元素"""
        logger.info(f"点击元素: {locator}")
        element = self.find_clickable_element(locator)
        try:
            element.click()
        except ElementClickInterceptedException:
            # 如果被遮挡，尝试用 JavaScript 点击
            logger.warning(f"元素被遮挡，使用 JS 点击: {locator}")
            self.driver.execute_script("arguments[0].click();", element)

    def input_text(self, locator: tuple, text: str):
        """输入文本（先清空再输入）"""
        logger.info(f"输入文本到 {locator}: {text}")
        element = self.find_element(locator)
        element.clear()
        element.send_keys(text)

    def get_text(self, locator: tuple) -> str:
        """获取元素文本"""
        element = self.find_element(locator)
        text = element.text
        logger.info(f"获取文本 {locator}: {text}")
        return text

    def get_attribute(self, locator: tuple, attribute: str) -> str:
        """获取元素属性"""
        element = self.find_element(locator)
        value = element.get_attribute(attribute)
        logger.info(f"获取属性 {locator}.{attribute} = {value}")
        return value

    def is_element_visible(self, locator: tuple, timeout: int = 5) -> bool:
        """判断元素是否可见"""
        try:
            WebDriverWait(self.driver, timeout).until(
                EC.visibility_of_element_located(locator)
            )
            return True
        except TimeoutException:
            return False

    def is_element_present(self, locator: tuple, timeout: int = 5) -> bool:
        """判断元素是否存在（不要求可见）"""
        try:
            WebDriverWait(self.driver, timeout).until(
                EC.presence_of_element_located(locator)
            )
            return True
        except TimeoutException:
            return False

    # ── 页面操作 ──────────────────────────────────────────────

    def open_url(self, url: str):
        """打开指定 URL"""
        logger.info(f"打开 URL: {url}")
        self.driver.get(url)

    def get_current_url(self) -> str:
        """获取当前页面 URL"""
        return self.driver.current_url

    def get_title(self) -> str:
        """获取页面标题"""
        return self.driver.title

    def refresh_page(self):
        """刷新当前页面"""
        self.driver.refresh()

    def switch_to_new_window(self):
        """切换到新打开的窗口"""
        handles = self.driver.window_handles
        self.driver.switch_to.window(handles[-1])

    def execute_js(self, script: str, *args):
        """执行 JavaScript 代码"""
        return self.driver.execute_script(script, *args)

    def scroll_to_element(self, locator: tuple):
        """滚动到指定元素位置"""
        element = self.find_element(locator)
        self.driver.execute_script(
            "arguments[0].scrollIntoView({behavior: 'smooth', block: 'center'});",
            element
        )

    # ── 等待操作 ──────────────────────────────────────────────

    def wait_for_url_contains(self, text: str, timeout: int = None):
        """等待 URL 包含指定文本"""
        timeout = timeout or self.timeout
        WebDriverWait(self.driver, timeout).until(
            EC.url_contains(text)
        )

    def wait_for_title_contains(self, text: str, timeout: int = None):
        """等待标题包含指定文本"""
        timeout = timeout or self.timeout
        WebDriverWait(self.driver, timeout).until(
            EC.title_contains(text)
        )

    def wait_for_element_visible(self, locator: tuple, timeout: int = None):
        """等待元素可见"""
        timeout = timeout or self.timeout
        return WebDriverWait(self.driver, timeout).until(
            EC.visibility_of_element_located(locator)
        )

    def wait_for_element_invisible(self, locator: tuple, timeout: int = None):
        """等待元素消失"""
        timeout = timeout or self.timeout
        return WebDriverWait(self.driver, timeout).until(
            EC.invisibility_of_element_located(locator)
        )

    # ── 截图与调试 ──────────────────────────────────────────────

    def save_screenshot(self, name: str = None):
        """保存截图"""
        if name is None:
            name = f"screenshot_{int(time.time())}"
        path = f"screenshots/{name}.png"
        self.driver.save_screenshot(path)
        logger.info(f"截图已保存: {path}")
        return path

    # ── Select 下拉框操作 ──────────────────────────────────────

    def select_by_text(self, locator: tuple, text: str):
        """通过可见文本选择下拉框选项"""
        from selenium.webdriver.support.ui import Select
        element = self.find_element(locator)
        Select(element).select_by_visible_text(text)

    def select_by_value(self, locator: tuple, value: str):
        """通过 value 属性选择下拉框选项"""
        from selenium.webdriver.support.ui import Select
        element = self.find_element(locator)
        Select(element).select_by_value(value)
```

### 4.3 配置文件

```python
# config/config.py
class Config:
    """全局配置"""
    BASE_URL = "https://the-internet.herokuapp.com"
    IMPLICIT_WAIT = 10               # 元素等待超时时间（秒）
    BROWSER = "chrome"                # 浏览器类型：chrome / firefox / edge
    HEADLESS = False                  # 是否无头模式
    SCREENSHOT_ON_FAILURE = True      # 失败时自动截图
```

```python
# config/__init__.py
# 空文件
```

### 4.4 页面对象层：Login Page

我们以 Selenium 官方练习网站 `the-internet.herokuapp.com/login` 为例，这个网站有一个标准的登录页面。

```python
# pages/login_page.py
from selenium.webdriver.common.by import By
from pages.base_page import BasePage


class LoginPage(BasePage):
    """登录页面对象"""

    # ── 元素定位符（集中管理） ──────────────────────────────
    _USERNAME_INPUT = (By.ID, "username")
    _PASSWORD_INPUT = (By.ID, "password")
    _LOGIN_BUTTON = (By.CSS_SELECTOR, "button[type='submit']")
    _SUCCESS_MESSAGE = (By.CSS_SELECTOR, ".flash.success")
    _ERROR_MESSAGE = (By.CSS_SELECTOR, ".flash.error")
    _LOGOUT_LINK = (By.CSS_SELECTOR, "a[href='/logout']")

    # ── 页面地址 ──────────────────────────────────────────
    _URL = "/login"

    def __init__(self, driver):
        super().__init__(driver)

    def open(self):
        """打开登录页面"""
        from config.config import Config
        self.open_url(Config.BASE_URL + self._URL)
        return self

    def input_username(self, username: str):
        """输入用户名"""
        self.input_text(self._USERNAME_INPUT, username)
        return self  # 返回 self 支持链式调用

    def input_password(self, password: str):
        """输入密码"""
        self.input_text(self._PASSWORD_INPUT, password)
        return self

    def click_login(self):
        """点击登录按钮"""
        self.click(self._LOGIN_BUTTON)

    def login(self, username: str, password: str):
        """完整的登录操作（业务方法）"""
        self.input_username(username)
        self.input_password(password)
        self.click_login()

    def get_success_message(self) -> str:
        """获取成功提示信息"""
        if self.is_element_visible(self._SUCCESS_MESSAGE):
            return self.get_text(self._SUCCESS_MESSAGE)
        return ""

    def get_error_message(self) -> str:
        """获取错误提示信息"""
        if self.is_element_visible(self._ERROR_MESSAGE):
            return self.get_text(self._ERROR_MESSAGE)
        return ""

    def is_login_success(self) -> bool:
        """判断是否登录成功"""
        return self.is_element_present(self._SUCCESS_MESSAGE)

    def is_login_failed(self) -> bool:
        """判断是否登录失败"""
        return self.is_element_present(self._ERROR_MESSAGE)

    def is_on_login_page(self) -> bool:
        """判断是否在登录页面"""
        return "/login" in self.get_current_url()
```

### 4.5 页面对象层：Home Page

```python
# pages/home_page.py
from selenium.webdriver.common.by import By
from pages.base_page import BasePage


class HomePage(BasePage):
    """登录成功后的首页对象"""

    _WELCOME_TEXT = (By.CSS_SELECTOR, "h4.subheader")
    _LOGOUT_LINK = (By.CSS_SELECTOR, "a[href='/logout']")
    _SUCCESS_FLASH = (By.CSS_SELECTOR, ".flash.success")

    def get_welcome_text(self) -> str:
        """获取欢迎文本"""
        return self.get_text(self._WELCOME_TEXT)

    def click_logout(self):
        """点击退出登录"""
        self.click(self._LOGOUT_LINK)
        from pages.login_page import LoginPage
        return LoginPage(self.driver)  # 退出后返回登录页面对象

    def is_on_home_page(self) -> bool:
        """判断是否在首页"""
        return "/secure" in self.get_current_url()

    def get_flash_message(self) -> str:
        """获取页面顶部的 flash 消息"""
        return self.get_text(self._SUCCESS_FLASH)
```

### 4.6 测试用例层与 Fixture

```python
# tests/conftest.py
import pytest
from selenium import webdriver
from selenium.webdriver.chrome.service import Service as ChromeService
from webdriver_manager.chrome import ChromeDriverManager
from pages.login_page import LoginPage
from config.config import Config


@pytest.fixture(scope="function")
def driver():
    """创建浏览器驱动实例，每个测试函数执行一次"""
    options = webdriver.ChromeOptions()
    if Config.HEADLESS:
        options.add_argument("--headless")
    options.add_argument("--no-sandbox")
    options.add_argument("--disable-dev-shm-usage")

    _driver = webdriver.Chrome(service=ChromeService(ChromeDriverManager().install()),
                               options=options)
    _driver.maximize_window()
    _driver.implicitly_wait(Config.IMPLICIT_WAIT)

    yield _driver

    _driver.quit()


@pytest.fixture
def login_page(driver):
    """提供已打开的 LoginPage 实例"""
    page = LoginPage(driver)
    page.open()
    return page
```

```python
# tests/test_login.py
import pytest


class TestLogin:
    """登录功能测试"""

    def test_login_success(self, login_page):
        """测试正确的用户名和密码可以登录成功"""
        login_page.login("tomsmith", "SuperSecretPassword!")
        assert login_page.is_login_success(), "登录应该成功"
        assert "You logged into a secure area" in login_page.get_success_message()

    def test_login_with_wrong_username(self, login_page):
        """测试错误的用户名无法登录"""
        login_page.login("wronguser", "SuperSecretPassword!")
        assert login_page.is_login_failed(), "登录应该失败"
        assert "Your username is invalid" in login_page.get_error_message()

    def test_login_with_wrong_password(self, login_page):
        """测试错误的密码无法登录"""
        login_page.login("tomsmith", "wrongpassword")
        assert login_page.is_login_failed(), "登录应该失败"
        assert "Your password is invalid" in login_page.get_error_message()

    def test_login_with_empty_credentials(self, login_page):
        """测试空用户名和密码无法登录"""
        login_page.login("", "")
        assert login_page.is_login_failed()

    def test_login_then_logout(self, login_page):
        """测试登录后可以正常退出"""
        login_page.login("tomsmith", "SuperSecretPassword!")
        home_page = login_page  # 登录成功后仍在同一页对象上下文
        # 切换到首页对象
        from pages.home_page import HomePage
        home = HomePage(login_page.driver)
        assert home.is_on_home_page()

        # 执行退出
        login_again_page = home.click_logout()
        assert login_again_page.is_on_login_page()

    @pytest.mark.parametrize("username,password,expected_error", [
        ("", "123456", "Your username is invalid"),
        ("admin", "", "Your password is invalid"),
        ("", "", "Your username is invalid"),
    ])
    def test_login_parametrized(self, login_page, username, password, expected_error):
        """参数化测试：多种无效登录场景"""
        login_page.login(username, password)
        assert expected_error in login_page.get_error_message()
```

### 4.7 运行配置

```ini
# pytest.ini
[pytest]
testpaths = tests
markers =
    smoke: 冒烟测试
    regression: 回归测试
addopts = -v --tb=short --html=reports/report.html --self-contained-html
```

```
# requirements.txt
selenium>=4.15.0
webdriver-manager>=4.0.0
pytest>=7.4.0
pytest-html>=4.1.0
```

---

## 五、用 Playwright 实现 PO 模式

Playwright 是微软推出的新一代浏览器自动化工具，API 更现代、自动等待机制更智能。下面用 Playwright 实现同样的 PO 模式。

### 5.1 项目目录结构

```
playwright_po_project/
├── pages/                      # 页面对象层
│   ├── __init__.py
│   ├── base_page.py           # 基类
│   ├── login_page.py          # 登录页面
│   └── home_page.py           # 首页
├── tests/                      # 测试用例层
│   ├── __init__.py
│   ├── conftest.py            # pytest fixture
│   └── test_login.py          # 登录测试
├── config/
│   └── config.py
├── pytest.ini
└── requirements.txt
```

### 5.2 Playwright 基类

```python
# pages/base_page.py
import logging
from playwright.sync_api import Page, Locator, expect

logger = logging.getLogger(__name__)


class BasePage:
    """
    Playwright 页面基类

    Playwright 的 Page 对象已经内置了自动等待机制，
    所以基类比 Selenium 版本简洁很多。
    """

    def __init__(self, page: Page):
        self.page = page

    # ── 元素定位 ──────────────────────────────────────────────

    def locator(self, selector: str) -> Locator:
        """定位元素"""
        return self.page.locator(selector)

    def get_by_role(self, role: str, **kwargs) -> Locator:
        """通过 ARIA role 定位（推荐的语义化定位方式）"""
        return self.page.get_by_role(role, **kwargs)

    def get_by_text(self, text: str, **kwargs) -> Locator:
        """通过文本内容定位"""
        return self.page.get_by_text(text, **kwargs)

    def get_by_label(self, label: str) -> Locator:
        """通过 label 文本定位表单元素"""
        return self.page.get_by_label(label)

    def get_by_placeholder(self, placeholder: str) -> Locator:
        """通过 placeholder 定位"""
        return self.page.get_by_placeholder(placeholder)

    def get_by_test_id(self, test_id: str) -> Locator:
        """通过 data-testid 属性定位"""
        return self.page.get_by_test_id(test_id)

    # ── 基础操作 ──────────────────────────────────────────────

    def click(self, selector: str):
        """点击元素"""
        logger.info(f"点击: {selector}")
        self.page.locator(selector).click()

    def fill(self, selector: str, text: str):
        """填写输入框（Playwright 推荐用 fill 而非 send_keys）"""
        logger.info(f"填写 {selector}: {text}")
        self.page.locator(selector).fill(text)

    def get_text(self, selector: str) -> str:
        """获取元素文本"""
        return self.page.locator(selector).text_content()

    def is_visible(self, selector: str) -> bool:
        """判断元素是否可见"""
        return self.page.locator(selector).is_visible()

    # ── 页面操作 ──────────────────────────────────────────────

    def open_url(self, url: str):
        """打开 URL"""
        logger.info(f"打开: {url}")
        self.page.goto(url)

    def get_current_url(self) -> str:
        return self.page.url

    def get_title(self) -> str:
        return self.page.title()

    def wait_for_url(self, url_pattern: str, **kwargs):
        """等待 URL 匹配"""
        self.page.wait_for_url(url_pattern, **kwargs)

    def screenshot(self, name: str = "screenshot"):
        """截图"""
        path = f"screenshots/{name}.png"
        self.page.screenshot(path=path, full_page=True)
        logger.info(f"截图已保存: {path}")
        return path

    # ── 断言辅助（Playwright 内置 expect） ──────────────────────

    def expect_url_contains(self, text: str):
        """断言 URL 包含指定文本"""
        expect(self.page).to_have_url(f"*{text}*")

    def expect_title_contains(self, text: str):
        """断言标题包含指定文本"""
        expect(self.page).to_have_title(f"*{text}*")
```

### 5.3 Playwright Login Page

```python
# pages/login_page.py
from playwright.sync_api import Page, expect
from pages.base_page import BasePage
from config.config import Config


class LoginPage(BasePage):
    """Playwright 版登录页面对象"""

    # ── 元素定位（使用 CSS 选择器或语义化定位） ──────────────
    _USERNAME_INPUT = "#username"
    _PASSWORD_INPUT = "#password"
    _LOGIN_BUTTON = "button[type='submit']"
    _SUCCESS_MESSAGE = ".flash.success"
    _ERROR_MESSAGE = ".flash.error"

    _URL = "/login"

    def __init__(self, page: Page):
        super().__init__(page)

    def open(self) -> "LoginPage":
        """打开登录页面"""
        self.open_url(Config.BASE_URL + self._URL)
        return self

    def input_username(self, username: str) -> "LoginPage":
        """输入用户名"""
        self.fill(self._USERNAME_INPUT, username)
        return self

    def input_password(self, password: str) -> "LoginPage":
        """输入密码"""
        self.fill(self._PASSWORD_INPUT, password)
        return self

    def click_login(self):
        """点击登录按钮"""
        self.click(self._LOGIN_BUTTON)

    def login(self, username: str, password: str):
        """完整的登录操作"""
        self.input_username(username)
        self.input_password(password)
        self.click_login()

    def get_success_message(self) -> str:
        """获取成功消息"""
        if self.is_visible(self._SUCCESS_MESSAGE):
            return self.get_text(self._SUCCESS_MESSAGE)
        return ""

    def get_error_message(self) -> str:
        """获取错误消息"""
        if self.is_visible(self._ERROR_MESSAGE):
            return self.get_text(self._ERROR_MESSAGE)
        return ""

    # ── 使用 Playwright 的 expect 做断言 ──────────────────────

    def expect_login_success(self):
        """断言登录成功（使用 Playwright 内置断言）"""
        expect(self.page.locator(self._SUCCESS_MESSAGE)).to_be_visible()
        expect(self.page.locator(self._SUCCESS_MESSAGE)).to_contain_text(
            "You logged into a secure area"
        )

    def expect_login_failed(self, error_text: str = None):
        """断言登录失败"""
        expect(self.page.locator(self._ERROR_MESSAGE)).to_be_visible()
        if error_text:
            expect(self.page.locator(self._ERROR_MESSAGE)).to_contain_text(error_text)

    def expect_on_login_page(self):
        """断言在登录页面"""
        expect(self.page).to_have_url(f"*{self._URL}*")
```

### 5.4 Playwright Home Page

```python
# pages/home_page.py
from playwright.sync_api import Page, expect
from pages.base_page import BasePage


class HomePage(BasePage):
    """Playwright 版首页对象"""

    _WELCOME_TEXT = "h4.subheader"
    _LOGOUT_LINK = "a[href='/logout']"
    _SUCCESS_FLASH = ".flash.success"

    def __init__(self, page: Page):
        super().__init__(page)

    def get_welcome_text(self) -> str:
        return self.get_text(self._WELCOME_TEXT)

    def click_logout(self) -> "LoginPage":
        """点击退出，返回登录页面对象"""
        self.click(self._LOGOUT_LINK)
        from pages.login_page import LoginPage
        return LoginPage(self.page)

    def expect_on_home_page(self):
        """断言在首页"""
        expect(self.page).to_have_url("*secure*")

    def get_flash_message(self) -> str:
        return self.get_text(self._SUCCESS_FLASH)
```

### 5.5 Playwright 测试用例

```python
# tests/conftest.py
import pytest
from playwright.sync_api import sync_playwright, Page
from pages.login_page import LoginPage
from config.config import Config


@pytest.fixture(scope="function")
def page():
    """创建 Playwright 页面实例"""
    with sync_playwright() as p:
        browser = p.chromium.launch(headless=Config.HEADLESS)
        context = browser.new_context(
            viewport={"width": 1280, "height": 720}
        )
        _page = context.new_page()

        yield _page

        context.close()
        browser.close()


@pytest.fixture
def login_page(page: Page) -> LoginPage:
    """提供已打开的 LoginPage 实例"""
    page_obj = LoginPage(page)
    page_obj.open()
    return page_obj
```

```python
# tests/test_login.py
import pytest


class TestLogin:
    """Playwright 版登录功能测试"""

    def test_login_success(self, login_page: LoginPage):
        """测试正确凭据登录成功"""
        login_page.login("tomsmith", "SuperSecretPassword!")
        login_page.expect_login_success()

    def test_login_with_wrong_username(self, login_page: LoginPage):
        """测试错误用户名"""
        login_page.login("wronguser", "SuperSecretPassword!")
        login_page.expect_login_failed("Your username is invalid")

    def test_login_with_wrong_password(self, login_page: LoginPage):
        """测试错误密码"""
        login_page.login("tomsmith", "wrongpassword")
        login_page.expect_login_failed("Your password is invalid")

    def test_login_then_logout(self, login_page: LoginPage):
        """测试登录后退出"""
        login_page.login("tomsmith", "SuperSecretPassword!")
        login_page.expect_login_success()

        home = HomePage(login_page.page)
        home.expect_on_home_page()

        login_again = home.click_logout()
        login_again.expect_on_login_page()

    @pytest.mark.parametrize("username,password,expected_error", [
        ("", "123456", "Your username is invalid"),
        ("admin", "", "Your password is invalid"),
        ("", "", "Your username is invalid"),
    ])
    def test_login_parametrized(self, login_page, username, password, expected_error):
        """参数化测试"""
        login_page.login(username, password)
        login_page.expect_login_failed(expected_error)
```

```ini
# pytest.ini
[pytest]
testpaths = tests
addopts = -v --tb=short
```

```
# requirements.txt
playwright>=1.40.0
pytest>=7.4.0
```

安装后需要执行 `playwright install` 下载浏览器。

---

## 六、Selenium vs Playwright PO 模式对比

| 对比维度 | Selenium | Playwright |
|---------|----------|------------|
| 元素定位 | `find_element(By.ID, "x")` | `page.locator("#x")` |
| 自动等待 | 需要手动封装 `WebDriverWait` | 内置自动等待，点击/填写时自动等待元素可操作 |
| 基类复杂度 | 较高，需要封装等待、异常处理 | 较简洁，很多能力已内置 |
| 断言 | 需要配合 `assert` 或 pytest | 内置 `expect()` API，支持自动重试 |
| 截图 | `driver.save_screenshot()` | `page.screenshot()` |
| 并行执行 | 需要额外配置 | 通过 `pytest-xdist` 即可 |
| 定位策略 | 8种 By 类型 | CSS、XPath、语义化定位（role/text/label） |

**选择建议：**
- 如果项目已有 Selenium 积累，继续用 Selenium + PO 模式即可
- 如果从零开始，推荐 Playwright，API 更现代，自动等待减少大量样板代码
- 两者 PO 模式的设计思想完全一致，掌握一个后切换另一个非常容易

---

## 七、进阶：元素定位符集中管理方案

在大型项目中，可以把定位符从页面对象中独立出来，形成专门的定位符管理文件。这样做的好处是：当 UI 改版时，只需要修改定位符文件，页面对象的逻辑代码完全不需要动。

### 方案一：使用字典集中管理

```python
# locators/login_locators.py
from selenium.webdriver.common.by import By

LOGIN_PAGE = {
    "username_input":    (By.ID, "username"),
    "password_input":    (By.ID, "password"),
    "login_button":      (By.CSS_SELECTOR, "button[type='submit']"),
    "success_message":   (By.CSS_SELECTOR, ".flash.success"),
    "error_message":     (By.CSS_SELECTOR, ".flash.error"),
}

HOME_PAGE = {
    "welcome_text":      (By.CSS_SELECTOR, "h4.subheader"),
    "logout_link":       (By.CSS_SELECTOR, "a[href='/logout']"),
    "flash_message":     (By.CSS_SELECTOR, ".flash.success"),
}
```

### 方案二：使用 dataclass 管理（推荐）

```python
# locators/login_locators.py
from dataclasses import dataclass
from selenium.webdriver.common.by import By


@dataclass(frozen=True)
class LoginLocators:
    """登录页面定位符"""
    USERNAME_INPUT = (By.ID, "username")
    PASSWORD_INPUT = (By.ID, "password")
    LOGIN_BUTTON = (By.CSS_SELECTOR, "button[type='submit']")
    SUCCESS_MESSAGE = (By.CSS_SELECTOR, ".flash.success")
    ERROR_MESSAGE = (By.CSS_SELECTOR, ".flash.error")


@dataclass(frozen=True)
class HomeLocators:
    """首页定位符"""
    WELCOME_TEXT = (By.CSS_SELECTOR, "h4.subheader")
    LOGOUT_LINK = (By.CSS_SELECTOR, "a[href='/logout']")
    FLASH_MESSAGE = (By.CSS_SELECTOR, ".flash.success")
```

页面对象中引用：

```python
# pages/login_page.py
from locators.login_locators import LoginLocators as LOC


class LoginPage(BasePage):
    def input_username(self, username):
        self.input_text(LOC.USERNAME_INPUT, username)
        return self
```

---

## 八、完整的 PO 模式实战项目

下面给出一个完整的、可直接运行的项目，包含注册、登录、搜索商品、加入购物车、结算等流程。以一个模拟电商网站为例。

### 8.1 最终目录结构

```
ecommerce_auto_test/
│
├── config/
│   ├── __init__.py
│   └── config.py                 # 全局配置
│
├── locators/
│   ├── __init__.py
│   └── locators.py               # 所有页面定位符
│
├── pages/
│   ├── __init__.py
│   ├── base_page.py             # 基类
│   ├── login_page.py            # 登录页
│   ├── register_page.py         # 注册页
│   ├── home_page.py             # 首页
│   ├── search_page.py           # 搜索结果页
│   ├── product_page.py          # 商品详情页
│   └── cart_page.py             # 购物车页
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py              # fixture
│   ├── test_login.py            # 登录测试
│   ├── test_search.py           # 搜索测试
│   └── test_cart.py             # 购物车测试
│
├── screenshots/                  # 截图
├── reports/                      # 报告
├── pytest.ini
└── requirements.txt
```

### 8.2 全局配置

```python
# config/config.py

class Config:
    """项目全局配置"""
    # 被测网站地址
    BASE_URL = "https://the-internet.herokuapp.com"

    # 浏览器配置
    BROWSER = "chrome"
    HEADLESS = False

    # 超时配置（秒）
    IMPLICIT_WAIT = 10
    PAGE_LOAD_TIMEOUT = 30

    # 测试数据
    VALID_USERNAME = "tomsmith"
    VALID_PASSWORD = "SuperSecretPassword!"

    # 路径
    SCREENSHOT_DIR = "screenshots"
    REPORT_DIR = "reports"
```

### 8.3 定位符管理

```python
# locators/locators.py
from selenium.webdriver.common.by import By


class LoginLocators:
    USERNAME = (By.ID, "username")
    PASSWORD = (By.ID, "password")
    SUBMIT_BTN = (By.CSS_SELECTOR, "button[type='submit']")
    SUCCESS_MSG = (By.CSS_SELECTOR, ".flash.success")
    ERROR_MSG = (By.CSS_SELECTOR, ".flash.error")
    LOGOUT_LINK = (By.CSS_SELECTOR, "a[href='/logout']")


class HomeLocators:
    HEADER = (By.TAG_NAME, "h2")
    SUBHEADER = (By.CSS_SELECTOR, "h4.subheader")
    LOGOUT_LINK = (By.CSS_SELECTOR, "a[href='/logout']")
    SUCCESS_FLASH = (By.CSS_SELECTOR, ".flash.success")


class DropdownLocators:
    """下拉选择页面"""
    PAGE_LINK = (By.CSS_SELECTOR, "a[href='/dropdown']")
    DROPDOWN = (By.ID, "dropdown")


class TableLocators:
    """表格数据页面"""
    PAGE_LINK = (By.CSS_SELECTOR, "a[href='/tables']")
    TABLE = (By.ID, "table1")
    ROWS = (By.CSS_SELECTOR, "#table1 tbody tr")
    HEADERS = (By.CSS_SELECTOR, "#table1 thead th")


class DynamicLoadingLocators:
    """动态加载页面"""
    PAGE_LINK = (By.CSS_SELECTOR, "a[href='/dynamic_loading']")
    EXAMPLE1_LINK = (By.CSS_SELECTOR, "a[href='/dynamic_loading/1']")
    START_BUTTON = (By.CSS_SELECTOR, "#start button")
    LOADING_INDICATOR = (By.CSS_SELECTOR, "#loading")
    FINISHED_TEXT = (By.CSS_SELECTOR, "#finish h4")
```

### 8.4 基类（Selenium 版，完整增强版）

```python
# pages/base_page.py
import logging
import os
import time
from datetime import datetime
from selenium.webdriver.remote.webdriver import WebDriver
from selenium.webdriver.remote.webelement import WebElement
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.ui import Select
from selenium.common.exceptions import (
    TimeoutException,
    NoSuchElementException,
    ElementClickInterceptedException,
    StaleElementReferenceException,
)
from config.config import Config

logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")
logger = logging.getLogger("BasePage")


class BasePage:
    """页面对象基类"""

    def __init__(self, driver: WebDriver):
        self.driver = driver
        self.wait = WebDriverWait(
            driver,
            Config.IMPLICIT_WAIT,
            ignored_exceptions=[StaleElementReferenceException]
        )

    # ── 定位 ──────────────────────────────────────────────────

    def find(self, locator: tuple, timeout: int = None) -> WebElement:
        """查找元素（显式等待）"""
        _wait = WebDriverWait(self.driver, timeout or Config.IMPLICIT_WAIT)
        try:
            return _wait.until(EC.presence_of_element_located(locator))
        except TimeoutException:
            self._screenshot_on_error(f"find_timeout")
            raise NoSuchElementException(f"元素未找到: {locator}")

    def find_clickable(self, locator: tuple, timeout: int = None) -> WebElement:
        """查找可点击元素"""
        _wait = WebDriverWait(self.driver, timeout or Config.IMPLICIT_WAIT)
        try:
            return _wait.until(EC.element_to_be_clickable(locator))
        except TimeoutException:
            self._screenshot_on_error("clickable_timeout")
            raise

    def find_all(self, locator: tuple) -> list:
        """查找所有匹配元素"""
        try:
            WebDriverWait(self.driver, Config.IMPLICIT_WAIT).until(
                EC.presence_of_element_located(locator)
            )
            return self.driver.find_elements(*locator)
        except TimeoutException:
            return []

    # ── 操作 ──────────────────────────────────────────────────

    def click(self, locator: tuple):
        """点击"""
        el = self.find_clickable(locator)
        try:
            el.click()
        except ElementClickInterceptedException:
            self.js_click(locator)

    def js_click(self, locator: tuple):
        """JavaScript 点击（处理遮挡问题）"""
        el = self.find(locator)
        self.driver.execute_script("arguments[0].click();", el)

    def type_text(self, locator: tuple, text: str, clear_first: bool = True):
        """输入文本"""
        el = self.find(locator)
        if clear_first:
            el.clear()
        el.send_keys(text)

    def get_text(self, locator: tuple) -> str:
        """获取文本"""
        return self.find(locator).text

    def get_value(self, locator: tuple) -> str:
        """获取 input 的 value"""
        return self.find(locator).get_attribute("value")

    def get_attribute(self, locator: tuple, attr: str) -> str:
        return self.find(locator).get_attribute(attr)

    def select_dropdown_by_text(self, locator: tuple, text: str):
        """下拉框选择（按可见文本）"""
        Select(self.find(locator)).select_by_visible_text(text)

    def select_dropdown_by_value(self: tuple, locator: tuple, value: str):
        """下拉框选择（按 value）"""
        Select(self.find(locator)).select_by_value(value)

    # ── 判断 ──────────────────────────────────────────────────

    def is_displayed(self, locator: tuple, timeout: int = 5) -> bool:
        """元素是否可见"""
        try:
            WebDriverWait(self.driver, timeout).until(
                EC.visibility_of_element_located(locator)
            )
            return True
        except TimeoutException:
            return False

    def is_present(self, locator: tuple, timeout: int = 5) -> bool:
        """元素是否存在"""
        try:
            WebDriverWait(self.driver, timeout).until(
                EC.presence_of_element_located(locator)
            )
            return True
        except TimeoutException:
            return False

    def is_url_contains(self, text: str) -> bool:
        return text in self.driver.current_url

    # ── 等待 ──────────────────────────────────────────────────

    def wait_for_url_contains(self, text: str, timeout: int = None):
        WebDriverWait(self.driver, timeout or Config.IMPLICIT_WAIT).until(
            EC.url_contains(text)
        )

    def wait_for_text_in_element(self, locator: tuple, text: str, timeout: int = None):
        WebDriverWait(self.driver, timeout or Config.IMPLICIT_WAIT).until(
            EC.text_to_be_present_in_element(locator, text)
        )

    def wait_for_element_disappear(self, locator: tuple, timeout: int = None):
        WebDriverWait(self.driver, timeout or Config.IMPLICIT_WAIT).until(
            EC.invisibility_of_element_located(locator)
        )

    # ── 页面操作 ──────────────────────────────────────────────

    def open(self, url: str):
        self.driver.get(url)

    def current_url(self) -> str:
        return self.driver.current_url

    def title(self) -> str:
        return self.driver.title

    def scroll_to(self, locator: tuple):
        el = self.find(locator)
        self.driver.execute_script("arguments[0].scrollIntoView({block:'center'});", el)

    def scroll_to_bottom(self):
        self.driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")

    def js_execute(self, script: str, *args):
        return self.driver.execute_script(script, *args)

    def switch_to_new_tab(self):
        handles = self.driver.window_handles
        self.driver.switch_to.window(handles[-1])

    # ── 截图 ──────────────────────────────────────────────────

    def take_screenshot(self, name: str = None) -> str:
        if name is None:
            name = datetime.now().strftime("%Y%m%d_%H%M%S")
        os.makedirs(Config.SCREENSHOT_DIR, exist_ok=True)
        path = os.path.join(Config.SCREENSHOT_DIR, f"{name}.png")
        self.driver.save_screenshot(path)
        logger.info(f"截图: {path}")
        return path

    def _screenshot_on_error(self, prefix: str):
        """出错时自动截图"""
        try:
            self.take_screenshot(f"{prefix}_{int(time.time())}")
        except Exception:
            pass
```

### 8.5 页面对象：Login Page

```python
# pages/login_page.py
from pages.base_page import BasePage
from locators.locators import LoginLocators as LOC
from config.config import Config


class LoginPage(BasePage):
    """登录页面"""

    def open(self) -> "LoginPage":
        super().open(Config.BASE_URL + "/login")
        return self

    def enter_username(self, username: str) -> "LoginPage":
        self.type_text(LOC.USERNAME, username)
        return self

    def enter_password(self, password: str) -> "LoginPage":
        self.type_text(LOC.PASSWORD, password)
        return self

    def click_login(self):
        self.click(LOC.SUBMIT_BTN)

    def login(self, username: str, password: str):
        """业务方法：完整的登录流程"""
        self.enter_username(username)
        self.enter_password(password)
        self.click_login()

    def login_as_valid_user(self):
        """使用配置中的合法用户登录"""
        self.login(Config.VALID_USERNAME, Config.VALID_PASSWORD)

    def get_success_message(self) -> str:
        if self.is_displayed(LOC.SUCCESS_MSG):
            return self.get_text(LOC.SUCCESS_MSG)
        return ""

    def get_error_message(self) -> str:
        if self.is_displayed(LOC.ERROR_MSG):
            return self.get_text(LOC.ERROR_MSG)
        return ""

    def is_success(self) -> bool:
        return self.is_present(LOC.SUCCESS_MSG)

    def is_error(self) -> bool:
        return self.is_present(LOC.ERROR_MSG)

    def is_on_page(self) -> bool:
        return self.is_url_contains("/login")
```

### 8.6 页面对象：Home Page（含多种页面操作）

```python
# pages/home_page.py
from pages.base_page import BasePage
from locators.locators import HomeLocators as LOC
from pages.login_page import LoginPage


class HomePage(BasePage):
    """登录后的安全页面"""

    def get_header_text(self) -> str:
        return self.get_text(LOC.HEADER)

    def get_welcome_text(self) -> str:
        return self.get_text(LOC.SUBHEADER)

    def get_flash_message(self) -> str:
        return self.get_text(LOC.SUCCESS_FLASH)

    def is_on_page(self) -> bool:
        return self.is_url_contains("/secure")

    def click_logout(self) -> LoginPage:
        """退出登录，返回 LoginPage 对象"""
        self.click(LOC.LOGOUT_LINK)
        return LoginPage(self.driver)
```

### 8.7 页面对象：Dropdown Page

```python
# pages/dropdown_page.py
from pages.base_page import BasePage
from locators.locators import DropdownLocators as LOC
from config.config import Config


class DropdownPage(BasePage):
    """下拉选择页面"""

    def open(self) -> "DropdownPage":
        super().open(Config.BASE_URL + "/dropdown")
        return self

    def select_option(self, visible_text: str):
        """选择指定选项"""
        self.select_dropdown_by_text(LOC.DROPDOWN, visible_text)

    def get_selected_option_text(self) -> str:
        """获取当前选中的选项文本"""
        from selenium.webdriver.support.ui import Select
        dropdown = Select(self.find(LOC.DROPDOWN))
        return dropdown.first_selected_option.text

    def get_all_options(self) -> list:
        """获取所有选项文本"""
        from selenium.webdriver.support.ui import Select
        dropdown = Select(self.find(LOC.DROPDOWN))
        return [opt.text for opt in dropdown.options]

    def is_on_page(self) -> bool:
        return self.is_url_contains("/dropdown")
```

### 8.8 页面对象：Table Page

```python
# pages/table_page.py
from pages.base_page import BasePage
from locators.locators import TableLocators as LOC
from config.config import Config


class TablePage(BasePage):
    """数据表格页面"""

    def open(self) -> "TablePage":
        super().open(Config.BASE_URL + "/tables")
        return self

    def get_column_headers(self) -> list:
        """获取表头"""
        headers = self.find_all(LOC.HEADERS)
        return [h.text for h in headers]

    def get_row_count(self) -> int:
        """获取数据行数"""
        return len(self.find_all(LOC.ROWS))

    def get_row_data(self, row_index: int) -> dict:
        """获取指定行的数据（返回 {列名: 值} 的字典）"""
        headers = self.get_column_headers()
        rows = self.find_all(LOC.ROWS)
        cells = rows[row_index].find_elements("tag name", "td")
        return {headers[i]: cells[i].text for i in range(len(cells))}

    def get_all_data(self) -> list:
        """获取所有行数据"""
        count = self.get_row_count()
        return [self.get_row_data(i) for i in range(count)]

    def get_email_by_last_name(self, last_name: str) -> str:
        """根据姓氏查找邮箱（业务方法）"""
        for row_data in self.get_all_data():
            if row_data.get("Last Name") == last_name:
                return row_data.get("Email", "")
        return ""

    def is_on_page(self) -> bool:
        return self.is_url_contains("/tables")
```

### 8.9 页面对象：Dynamic Loading Page

```python
# pages/dynamic_loading_page.py
from pages.base_page import BasePage
from locators.locators import DynamicLoadingLocators as LOC
from config.config import Config


class DynamicLoadingPage(BasePage):
    """动态加载页面（演示等待异步元素）"""

    def open_example1(self) -> "DynamicLoadingPage":
        """打开示例1页面"""
        super().open(Config.BASE_URL + "/dynamic_loading/1")
        return self

    def click_start(self):
        """点击 Start 按钮"""
        self.click(LOC.START_BUTTON)

    def wait_for_loading_finish(self, timeout: int = 15):
        """等待加载完成"""
        self.wait_for_element_disappear(LOC.LOADING_INDICATOR, timeout=timeout)

    def get_finished_text(self) -> str:
        """获取加载完成后的文本"""
        self.wait_for_text_in_element(LOC.FINISHED_TEXT, "Hello World", timeout=15)
        return self.get_text(LOC.FINISHED_TEXT)

    def load_and_get_text(self) -> str:
        """业务方法：点击加载并获取结果"""
        self.click_start()
        return self.get_finished_text()
```

### 8.10 测试用例

```python
# tests/conftest.py
import pytest
from selenium import webdriver
from selenium.webdriver.chrome.service import Service as ChromeService
from webdriver_manager.chrome import ChromeDriverManager
from config.config import Config


@pytest.fixture(scope="function")
def driver():
    """每个测试函数独立的浏览器实例"""
    options = webdriver.ChromeOptions()
    if Config.HEADLESS:
        options.add_argument("--headless=new")
    options.add_argument("--no-sandbox")
    options.add_argument("--disable-dev-shm-usage")
    options.add_argument("--window-size=1920,1080")

    _driver = webdriver.Chrome(
        service=ChromeService(ChromeDriverManager().install()),
        options=options
    )
    _driver.implicitly_wait(Config.IMPLICIT_WAIT)
    _driver.set_page_load_timeout(Config.PAGE_LOAD_TIMEOUT)

    yield _driver

    _driver.quit()
```

```python
# tests/test_login.py
import pytest
from pages.login_page import LoginPage
from pages.home_page import HomePage
from config.config import Config


class TestLogin:
    """登录功能测试套件"""

    @pytest.fixture(autouse=True)
    def setup(self, driver):
        self.login_page = LoginPage(driver).open()

    def test_login_success(self):
        """正确凭据登录 → 成功消息"""
        self.login_page.login(Config.VALID_USERNAME, Config.VALID_PASSWORD)
        assert self.login_page.is_success()
        assert "You logged into a secure area" in self.login_page.get_success_message()

    def test_login_and_access_home(self):
        """登录成功 → 跳转到安全页面"""
        self.login_page.login(Config.VALID_USERNAME, Config.VALID_PASSWORD)
        home = HomePage(self.login_page.driver)
        assert home.is_on_page()
        assert "Welcome" in home.get_welcome_text()

    def test_login_then_logout(self):
        """登录 → 退出 → 回到登录页"""
        self.login_page.login(Config.VALID_USERNAME, Config.VALID_PASSWORD)
        home = HomePage(self.login_page.driver)
        login_again = home.click_logout()
        assert login_again.is_on_page()

    @pytest.mark.parametrize("user,pwd,expected", [
        ("wrong", Config.VALID_PASSWORD, "Your username is invalid"),
        (Config.VALID_USERNAME, "wrong", "Your password is invalid"),
        ("", "", "Your username is invalid"),
    ])
    def test_login_failure_scenarios(self, user, pwd, expected):
        """多种失败场景的参数化测试"""
        self.login_page.login(user, pwd)
        assert self.login_page.is_error()
        assert expected in self.login_page.get_error_message()
```

```python
# tests/test_dropdown.py
import pytest
from pages.dropdown_page import DropdownPage


class TestDropdown:
    """下拉框功能测试"""

    @pytest.fixture(autouse=True)
    def setup(self, driver):
        self.page = DropdownPage(driver).open()

    def test_get_all_options(self):
        """获取所有选项"""
        options = self.page.get_all_options()
        assert "Please select an option" in options
        assert "Option 1" in options
        assert "Option 2" in options

    def test_select_option_1(self):
        """选择 Option 1"""
        self.page.select_option("Option 1")
        assert self.page.get_selected_option_text().strip() == "Option 1"

    def test_select_option_2(self):
        """选择 Option 2"""
        self.page.select_option("Option 2")
        assert self.page.get_selected_option_text().strip() == "Option 2"
```

```python
# tests/test_table.py
import pytest
from pages.table_page import TablePage


class TestTable:
    """数据表格功能测试"""

    @pytest.fixture(autouse=True)
    def setup(self, driver):
        self.page = TablePage(driver).open()

    def test_table_headers(self):
        """验证表头"""
        headers = self.page.get_column_headers()
        assert "Last Name" in headers
        assert "First Name" in headers
        assert "Email" in headers

    def test_row_count(self):
        """验证行数"""
        assert self.page.get_row_count() == 4

    def test_get_row_data(self):
        """获取某一行数据"""
        row = self.page.get_row_data(0)
        assert "Last Name" in row
        assert row["Last Name"] != ""

    def test_find_email_by_last_name(self):
        """根据姓名查找邮箱（业务方法测试）"""
        # 先获取第一行数据，拿到 Last Name
        first_row = self.page.get_row_data(0)
        last_name = first_row["Last Name"]
        email = self.page.get_email_by_last_name(last_name)
        assert email == first_row["Email"]
```

```python
# tests/test_dynamic_loading.py
import pytest
from pages.dynamic_loading_page import DynamicLoadingPage


class TestDynamicLoading:
    """动态加载功能测试（演示等待机制）"""

    def test_load_hidden_element(self, driver):
        """测试隐藏元素加载"""
        page = DynamicLoadingPage(driver).open_example1()
        text = page.load_and_get_text()
        assert text == "Hello World!"
```

### 8.11 运行项目

```bash
# 安装依赖
pip install selenium webdriver-manager pytest pytest-html

# 运行全部测试
pytest

# 运行指定文件
pytest tests/test_login.py

# 运行指定用例
pytest tests/test_login.py::TestLogin::test_login_success

# 生成 HTML 报告
pytest --html=reports/report.html --self-contained-html

# 只运行冒烟测试
pytest -m smoke

# 显示详细输出
pytest -v

# 并行运行（需安装 pytest-xdist）
pytest -n auto
```

---

## 九、PO 模式的最佳实践总结

### 1. 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| 页面类名 | `XxxPage` | `LoginPage`, `CartPage` |
| 业务方法 | 动词 + 名词 | `login()`, `submit_order()` |
| 查询方法 | `get_xxx()` / `is_xxx()` | `get_error_message()`, `is_on_page()` |
| 定位符 | 大写下划线 | `_USERNAME_INPUT`, `_LOGIN_BTN` |

### 2. 方法返回值设计

```python
# 返回 self 支持链式调用（Fluent API）
def enter_username(self, username):
    self.type_text(LOC.USERNAME, username)
    return self

# 使用：login_page.enter_username("admin").enter_password("123").click_login()

# 页面跳转时返回目标页面对象
def click_login(self):
    self.click(LOC.LOGIN_BTN)
    return HomePage(self.driver)
```

### 3. 什么时候创建新的页面对象

- 页面 URL 发生了变化
- 页面的主要功能发生了变化
- 页面上的元素和操作与其他页面有明显区别
- 单个页面对象的代码超过 200 行时，考虑拆分

### 4. 常见错误

| 错误做法 | 正确做法 |
|---------|---------|
| 页面对象中写 `assert` | 只返回结果，断言写在测试用例中 |
| 定位符写在测试用例里 | 定位符集中在页面对象或 locators 文件中 |
| 一个页面对象超过 500 行 | 拆分为多个子页面对象 |
| 方法名写 `click_xxx_button` | 写 `submit_form` 等业务动作名 |
| 硬编码等待 `time.sleep(5)` | 使用显式等待或 Playwright 自动等待 |

---

## 十、总结

Page Object 模式是 UI 自动化测试中最基础、最重要的设计模式。核心要点：

1. **分层**：测试用例层与页面操作层分离，各司其职
2. **封装**：把元素定位和操作方法封装到页面对象中
3. **复用**：公共操作提取到基类，业务方法支持多用例复用
4. **集中**：定位符集中管理，变更时只改一处
5. **可读**：测试用例读起来像自然语言描述的操作步骤

无论使用 Selenium 还是 Playwright，PO 模式的思想都是一样的。掌握了这个模式，你的 UI 自动化项目就有了一个坚实的基础架构。
