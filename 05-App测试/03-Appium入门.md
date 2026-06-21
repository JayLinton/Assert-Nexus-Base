# Appium 入门教程

> Appium 是当前最主流的开源移动应用自动化测试框架，支持 iOS、Android 和 Windows 平台，本文将系统介绍 Appium 的架构原理、环境搭建和核心使用方法。

---

## 一、Appium 架构原理

### 1.1 设计哲学

Appium 遵循以下核心设计理念：

- **跨平台**：同一套 API 支持 Android、iOS、Windows
- **多语言**：客户端支持 Java、Python、JavaScript、Ruby、C# 等
- **无需修改被测应用**：不需要重新编译或修改 App 源码
- **标准协议**：基于 W3C WebDriver 协议扩展

### 1.2 架构组成

```
┌─────────────────────────────────────────────────────────────┐
│                      测试脚本 (Python/Java/JS)                │
└─────────────────────────┬───────────────────────────────────┘
                          │ HTTP / JSON Wire Protocol
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    Appium Server (Node.js)                   │
│         ┌─────────────────────────────────────┐              │
│         │         路由层 (Route Handler)       │              │
│         └──────────────┬──────────────────────┘              │
│                        ▼                                     │
│         ┌─────────────────────────────────────┐              │
│         │       自动化引擎 (Automation Engine) │              │
│         │  - UiAutomator2 (Android)           │              │
│         │  - Espresso (Android)               │              │
│         │  - XCUITest (iOS)                   │              │
│         │  - WinAppDriver (Windows)           │              │
│         └──────────────┬──────────────────────┘              │
└────────────────────────┼─────────────────────────────────────┘
                         │
          ┌──────────────┴──────────────┐
          ▼                             ▼
    ┌──────────┐                  ┌──────────┐
    │ Android  │                  │   iOS    │
    │  设备/   │                  │  设备/   │
    │  模拟器  │                  │  模拟器  │
    └──────────┘                  └──────────┘
```

### 1.3 工作流程

1. 测试脚本通过 Appium Client 发送 HTTP 请求到 Appium Server
2. Server 解析请求，选择对应的自动化驱动
3. 驱动调用底层框架（如 UiAutomator2/XCUITest）执行操作
4. 底层框架与设备通信，完成实际的 UI 操作
5. 结果沿原路返回给测试脚本

---

## 二、环境搭建

### 2.1 安装 Appium Server

**方式一：Appium Desktop（推荐新手）**

从 [Appium GitHub Releases](https://github.com/appium/appium-desktop/releases) 下载安装包，图形界面操作简单。

**方式二：命令行安装（推荐 CI/CD）**

```bash
# 前置条件：安装 Node.js (>= 14.x)
# 下载地址：https://nodejs.org/

# 全局安装 Appium
npm install -g appium

# 验证安装
appium --version

# 启动 Appium Server（默认监听 4723 端口）
appium

# 指定端口启动
appium -p 4724

# 允许远程连接
appium -a 0.0.0.0 -p 4723
```

**方式三：安装 Appium 2.x（最新版本）**

```bash
# 安装 Appium 2.x
npm install -g appium@next

# 安装 UiAutomator2 驱动（Android 必装）
appium driver install uiautomator2

# 安装 XCUITest 驱动（iOS 必装）
appium driver install xcuitest

# 查看已安装的驱动
appium driver list --installed
```

### 2.2 Android 环境配置

```bash
# 1. 安装 JDK (>= 8)
# 下载地址：https://www.oracle.com/java/technologies/downloads/

# 2. 安装 Android SDK（推荐通过 Android Studio 安装）
# 下载地址：https://developer.android.com/studio

# 3. 配置环境变量（Windows 示例）
# ANDROID_HOME = C:\Users\{username}\AppData\Local\Android\Sdk
# JAVA_HOME = C:\Program Files\Java\jdk-{version}
# Path 中添加：
#   %ANDROID_HOME%\platform-tools
#   %ANDROID_HOME%\tools
#   %ANDROID_HOME%\tools\bin

# 4. 验证环境
adb version
adb devices
```

### 2.3 安装 Appium Python Client

```bash
# 安装 Appium Python Client
pip install Appium-Python-Client

# 推荐同时安装
pip install pytest
pip install allure-pytest

# 验证安装
python -c "import appium; print(appium.__version__)"
```

### 2.4 安装 Appium Inspector（元素定位工具）

从 [Appium Inspector Releases](https://github.com/appium/appium-inspector/releases) 下载安装。

配置 Remote Host: `127.0.0.1`，Remote Port: `4723`，Path: `/`。

---

## 三、Desired Capabilities 配置

Desired Capabilities 是一组键值对，用于告诉 Appium Server 如何与被测应用建立会话。

### 3.1 Android 常用配置

```python
from appium import webdriver

# Android 基础配置
android_caps = {
    # 基础配置
    "platformName": "Android",           # 平台名称
    "automationName": "UiAutomator2",    # 自动化引擎
    "deviceName": "emulator-5554",       # 设备名称（adb devices 获取）
    "platformVersion": "12",             # 系统版本

    # 应用配置
    "appPackage": "com.example.myapp",   # 应用包名
    "appActivity": ".MainActivity",      # 启动 Activity
    # 或者直接指定 APK 路径
    # "app": "/path/to/app.apk",

    # 可选配置
    "noReset": False,                    # 是否重置应用（False=每次重置）
    "newCommandTimeout": 60,             # 命令超时时间（秒）
    "autoGrantPermissions": True,        # 自动授予所有权限
    "unicodeKeyboard": True,             # 使用 Unicode 输入
    "resetKeyboard": True,               # 重置键盘
    "skipDeviceInitialization": False,   # 跳过设备初始化（加快启动）
    "skipServerInstallation": False,     # 跳过 Server 安装
    "dontStopAppOnReset": False,         # 重置时不停止应用
}

driver = webdriver.Remote("http://127.0.0.1:4723/wd/hub", android_caps)
```

### 3.2 iOS 常用配置

```python
# iOS 基础配置
ios_caps = {
    "platformName": "iOS",
    "automationName": "XCUITest",
    "deviceName": "iPhone 14",
    "platformVersion": "16.0",
    "udid": "00008020-001A12345678002E",  # 设备 UDID

    # 应用配置
    "bundleId": "com.example.myapp",     # iOS Bundle ID
    # 或者指定 IPA 路径
    # "app": "/path/to/app.ipa",

    # 可选配置
    "noReset": False,
    "newCommandTimeout": 60,
    "xcodeOrgId": "YOUR_TEAM_ID",        # 开发者团队 ID
    "xcodeSigningId": "iPhone Developer",
    "useNewWDA": False,                  # 是否重装 WDA
    "wdaStartupRetries": 4,             # WDA 启动重试次数
}

driver = webdriver.Remote("http://127.0.0.1:4723/wd/hub", ios_caps)
```

### 3.3 通过 Activity/Bundle 启动特定页面

```python
# Android - 启动特定 Activity
caps = {
    "platformName": "Android",
    "automationName": "UiAutomator2",
    "appPackage": "com.tencent.mm",
    "appActivity": ".ui.LauncherUI",     # 微信主界面
    "noReset": True,                     # 保留登录状态
}

# iOS - 通过 bundleId 启动
caps = {
    "platformName": "iOS",
    "automationName": "XCUITest",
    "bundleId": "com.tencent.xin",
    "udid": "auto",                      # 自动检测连接的设备
    "noReset": True,
}
```

### 3.4 获取 appPackage 和 appActivity

```bash
# 方法一：使用 adb（Android）
# 启动目标应用，然后执行：
adb shell dumpsys window | grep -E mCurrentFocus
# 输出示例：mCurrentFocus=Window{xxx com.example.myapp/.MainActivity}

# 方法二：使用 aapt
aapt dump badging app.apk | grep -E "package:|launchable-activity"

# 方法三：使用 apkanalyzer
apkanalyzer manifest print app.apk | grep -E "package=|activity"
```

---

## 四、元素定位

### 4.1 定位策略概览

| 定位方式 | Android | iOS | 说明 |
|---------|---------|-----|------|
| `id` | resource-id | accessibility identifier | 推荐首选 |
| `accessibility_id` | content-desc | accessibility identifier | 无障碍标识 |
| `class_name` | class | type | 类名定位 |
| `xpath` | xpath | xpath | 灵活但性能较差 |
| `css_selector` | 仅 WebView | 仅 WebView | WebView 中使用 |
| `-android uiautomator` | UiAutomator 选择器 | - | Android 专属，功能强大 |
| `-ios predicate string` | - | NSPredicate | iOS 专属 |
| `-ios class chain` | - | XCUIElement 查询 | iOS 专属 |

### 4.2 常用定位方式详解

```python
from appium.webdriver.common.appiumby import AppiumBy

# ========== 1. ID 定位（推荐）==========
# Android: resource-id
# iOS: accessibility identifier
element = driver.find_element(AppiumBy.ID, "com.example:id/btn_login")

# ========== 2. Accessibility ID 定位 ==========
# Android: content-desc 属性
# iOS: accessibility identifier
element = driver.find_element(AppiumBy.ACCESSIBILITY_ID, "登录按钮")

# ========== 3. Class Name 定位 ==========
# 返回第一个匹配的元素
element = driver.find_element(AppiumBy.CLASS_NAME, "android.widget.Button")

# 返回所有匹配的元素
elements = driver.find_elements(AppiumBy.CLASS_NAME, "android.widget.TextView")

# ========== 4. XPath 定位 ==========
# 绝对路径（不推荐，维护成本高）
element = driver.find_element(AppiumBy.XPATH, "/hierarchy/android.widget.FrameLayout/android.widget.LinearLayout")

# 相对路径（推荐）
element = driver.find_element(AppiumBy.XPATH, "//android.widget.Button[@text='登录']")

# 包含文本匹配
element = driver.find_element(AppiumBy.XPATH, "//*[contains(@text, '登')]")

# 组合条件
element = driver.find_element(AppiumBy.XPATH,
    "//android.widget.EditText[@resource-id='com.example:id/input_pwd' and @index='1']")

# 父子关系定位
element = driver.find_element(AppiumBy.XPATH,
    "//android.widget.TextView[@text='用户名']/following-sibling::android.widget.EditText")

# ========== 5. Android UiAutomator 定位 ==========
# 通过文本定位
element = driver.find_element(AppiumBy.ANDROID_UIAUTOMATOR,
    'new UiSelector().text("登录")')

# 包含文本
element = driver.find_element(AppiumBy.ANDROID_UIAUTOMATOR,
    'new UiSelector().textContains("登")')

# 通过 resource-id
element = driver.find_element(AppiumBy.ANDROID_UIAUTOMATOR,
    'new UiSelector().resourceId("com.example:id/btn_login")')

# 组合条件
element = driver.find_element(AppiumBy.ANDROID_UIAUTOMATOR,
    'new UiSelector().className("android.widget.Button").text("登录").index(0)')

# 滚动查找（在可滚动列表中查找）
element = driver.find_element(AppiumBy.ANDROID_UIAUTOMATOR,
    'new UiScrollable(new UiSelector().scrollable(true))'
    '.scrollIntoView(new UiSelector().text("目标文本"))')

# ========== 6. iOS Predicate 定位 ==========
element = driver.find_element(AppiumBy.IOS_PREDICATE,
    "type == 'XCUIElementTypeButton' AND label == '登录'")

# ========== 7. iOS Class Chain 定位 ==========
element = driver.find_element(AppiumBy.IOS_CLASS_CHAIN,
    "**/XCUIElementTypeButton[`label == '登录'`]")
```

### 4.3 定位辅助工具

**Appium Inspector 使用流程：**

1. 启动 Appium Server
2. 打开 Appium Inspector
3. 填写 Desired Capabilities
4. 点击 "Start Session"
5. 在页面元素树中点击目标元素
6. 查看元素属性，选择合适的定位方式

**ADB 辅助定位：**

```bash
# 导出当前页面的 UI 层级结构
adb shell uiautomator dump /sdcard/ui.xml
adb pull /sdcard/ui.xml .

# 查看当前 Activity
adb shell dumpsys activity activities | grep mResumedActivity

# 查看应用的 View 层级（需要开发者选项）
adb shell dumpsys activity top | grep -A 20 "View Hierarchy"
```

---

## 五、常用操作

### 5.1 基础交互操作

```python
from appium.webdriver.common.appiumby import AppiumBy
from appium.webdriver.common.touch_action import TouchAction
from selenium.webdriver.common.action_helper import ActionHelpers

# ========== 点击操作 ==========
# 点击元素
element = driver.find_element(AppiumBy.ID, "com.example:id/btn_submit")
element.click()

# ========== 输入操作 ==========
input_field = driver.find_element(AppiumBy.ID, "com.example:id/input_username")
input_field.clear()                    # 清空输入框
input_field.send_keys("testuser")      # 输入文本

# Android 专用：模拟按键
driver.press_keycode(66)  # 回车键
driver.press_keycode(4)   # 返回键

# ========== 文本操作 ==========
text = element.text                    # 获取元素文本
value = element.get_attribute("value") # 获取属性值

# ========== 元素状态检查 ==========
element.is_displayed()     # 是否可见
element.is_enabled()       # 是否可用
element.is_selected()      # 是否选中

# ========== 获取元素信息 ==========
element.size               # 获取尺寸 {'width': 100, 'height': 50}
element.location           # 获取位置 {'x': 10, 'y': 20}
element.rect               # 获取矩形 {'x': 10, 'y': 20, 'width': 100, 'height': 50}
```

### 5.2 滑动操作

```python
# ========== 基础滑动 ==========
# 获取屏幕尺寸
window_size = driver.get_window_size()
width = window_size['width']
height = window_size['height']

# 向上滑动（查看下方内容）
driver.swipe(width // 2, height * 3 // 4, width // 2, height // 4, 500)

# 向下滑动（查看上方内容）
driver.swipe(width // 2, height // 4, width // 2, height * 3 // 4, 500)

# 向左滑动
driver.swipe(width * 3 // 4, height // 2, width // 4, height // 2, 500)

# 向右滑动
driver.swipe(width // 4, height // 2, width * 3 // 4, height // 2, 500)

# ========== TouchAction 高级滑动 ==========
from appium.webdriver.common.touch_action import TouchAction

action = TouchAction(driver)

# 自定义滑动轨迹
action.press(x=width // 2, y=height * 3 // 4) \
       .wait(ms=300) \
       .move_to(x=width // 2, y=height // 4) \
       .release() \
       .perform()

# ========== 坐标点击 ==========
# 点击指定坐标
driver.tap([(width // 2, height // 2)], 100)

# 多点触控（如缩放操作）
driver.tap([(100, 200), (300, 400)], 100)
```

### 5.3 高级操作

```python
# ========== 长按操作 ==========
element = driver.find_element(AppiumBy.ID, "com.example:id/item")
action = TouchAction(driver)
action.long_press(element, duration=2000).release().perform()

# ========== 拖拽操作 ==========
source = driver.find_element(AppiumBy.ID, "com.example:id/drag_source")
target = driver.find_element(AppiumBy.ID, "com.example:id/drag_target")
action = TouchAction(driver)
action.long_press(source).move_to(target).release().perform()

# ========== 截图 ==========
driver.save_screenshot("screenshot.png")

# 元素截图
element = driver.find_element(AppiumBy.ID, "com.example:id/logo")
element.screenshot("element.png")

# ========== 获取页面源码 ==========
page_source = driver.page_source  # 返回 XML 格式的页面结构

# ========== 键盘操作 ==========
driver.hide_keyboard()              # 隐藏键盘
driver.is_keyboard_shown()          # 检查键盘是否显示

# ========== 应用操作 ==========
driver.background_app(5)            # 将应用放到后台 5 秒
driver.activate_app("com.example.otherapp")  # 激活其他应用
driver.terminate_app("com.example.myapp")    # 终止应用
driver.install_app("/path/to/app.apk")       # 安装应用
driver.remove_app("com.example.myapp")       # 卸载应用
driver.is_app_installed("com.example.myapp") # 检查应用是否安装

# ========== 上下文切换（WebView 测试用） ==========
contexts = driver.contexts          # 获取所有上下文
driver.switch_to.context(contexts[1])  # 切换到 WebView
driver.switch_to.context("NATIVE_APP") # 切换回原生
```

---

## 六、等待策略

### 6.1 显式等待（推荐）

```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from appium.webdriver.common.appiumby import AppiumBy
from selenium.common.exceptions import TimeoutException

# 创建等待对象（最长等待 10 秒，每 0.5 秒检查一次）
wait = WebDriverWait(driver, 10, poll_frequency=0.5)

# 等待元素可见
element = wait.until(
    EC.visibility_of_element_located((AppiumBy.ID, "com.example:id/title"))
)

# 等待元素存在（不一定可见）
element = wait.until(
    EC.presence_of_element_located((AppiumBy.ID, "com.example:id/title"))
)

# 等待元素可点击
element = wait.until(
    EC.element_to_be_clickable((AppiumBy.ID, "com.example:id/btn_submit"))
)

# 等待元素消失
wait.until(
    EC.invisibility_of_element_located((AppiumBy.ID, "com.example:id/loading"))
)

# 等待文本出现
wait.until(
    EC.text_to_be_present_in_element((AppiumBy.ID, "com.example:id/status"), "成功")
)

# 自定义等待条件
def element_has_text(driver, locator, text):
    element = driver.find_element(*locator)
    return element.text == text

wait.until(lambda d: element_has_text(d, (AppiumBy.ID, "result"), "完成"))

# 捕获超时异常
try:
    element = wait.until(
        EC.presence_of_element_located((AppiumBy.ID, "com.example:id/target"))
    )
except TimeoutException:
    print("等待超时：元素未找到")
```

### 6.2 隐式等待

```python
# 设置隐式等待（全局生效，影响所有 find_element 操作）
driver.implicitly_wait(10)  # 10 秒

# 之后所有的 find_element 调用都会自动等待最多 10 秒
element = driver.find_element(AppiumBy.ID, "com.example:id/title")
```

### 6.3 等待策略最佳实践

```python
# 推荐：显式等待 + 自定义工具函数
class WaitUtils:
    def __init__(self, driver, timeout=10):
        self.driver = driver
        self.wait = WebDriverWait(driver, timeout)

    def wait_for_element(self, by, value, timeout=None):
        """等待元素可见并返回"""
        wait = WebDriverWait(self.driver, timeout or 10)
        return wait.until(EC.visibility_of_element_located((by, value)))

    def wait_for_clickable(self, by, value, timeout=None):
        """等待元素可点击"""
        wait = WebDriverWait(self.driver, timeout or 10)
        return wait.until(EC.element_to_be_clickable((by, value)))

    def wait_for_text(self, by, value, text, timeout=None):
        """等待元素包含指定文本"""
        wait = WebDriverWait(self.driver, timeout or 10)
        wait.until(EC.text_to_be_present_in_element((by, value), text))

    def wait_and_click(self, by, value, timeout=None):
        """等待并点击元素"""
        element = self.wait_for_clickable(by, value, timeout)
        element.click()
        return element

# 使用示例
wait_utils = WaitUtils(driver, timeout=15)
wait_utils.wait_and_click(AppiumBy.ID, "com.example:id/btn_login")
```

**等待策略建议：**

- 优先使用**显式等待**，针对特定元素设置
- 隐式等待设置一次即可，建议 5-10 秒
- 避免使用 `time.sleep()`（硬等待），除非调试
- 生产代码中建议封装等待工具类

---

## 七、WebView 测试

### 7.1 WebView 测试前提

```python
# Android WebView 调试需要开启
# 在 App 代码中添加：WebView.setWebContentsDebuggingEnabled(true)

# 检查当前上下文
contexts = driver.contexts
print(contexts)
# 输出示例：['NATIVE_APP', 'WEBVIEW_com.example.myapp']
```

### 7.2 WebView 测试示例

```python
from appium import webdriver
from appium.webdriver.common.appiumby import AppiumBy
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

# Desired Capabilities 中添加 WebView 支持
caps = {
    "platformName": "Android",
    "automationName": "UiAutomator2",
    "appPackage": "com.example.hybrid",
    "appActivity": ".MainActivity",
    "autoWebview": False,                    # 不自动切换到 WebView
    "recreateChromeDriverSessions": True,    # 重建 Chrome 会话
    "nativeWebScreenshot": True,             # 原生截图
    # ChromeDriver 路径（可选，Appium 通常自动管理）
    # "chromedriverExecutable": "/path/to/chromedriver",
}

driver = webdriver.Remote("http://127.0.0.1:4723/wd/hub", caps)

# 步骤 1：在原生页面操作
driver.find_element(AppiumBy.ID, "com.example:id/open_webview").click()

# 步骤 2：等待 WebView 加载
wait = WebDriverWait(driver, 15)
wait.until(lambda d: len(d.contexts) > 1)

# 步骤 3：查看并切换上下文
contexts = driver.contexts
print(f"可用上下文: {contexts}")
# ['NATIVE_APP', 'WEBVIEW_com.example.hybrid']

# 切换到 WebView
driver.switch_to.context("WEBVIEW_com.example.hybrid")

# 步骤 4：在 WebView 中使用 Web 定位方式
driver.find_element(AppiumBy.CSS_SELECTOR, "#username").send_keys("test")
driver.find_element(AppiumBy.CSS_SELECTOR, "#password").send_keys("123456")
driver.find_element(AppiumBy.CSS_SELECTOR, ".btn-login").click()

# 也可以使用 XPath
driver.find_element(AppiumBy.XPATH, "//input[@name='email']").send_keys("test@example.com")

# 步骤 5：切换回原生上下文
driver.switch_to.context("NATIVE_APP")

# 继续原生操作
driver.find_element(AppiumBy.ID, "com.example:id/btn_back").click()
```

### 7.3 WebView 调试技巧

```bash
# Chrome 远程调试 WebView
# 1. 在 Chrome 浏览器中打开 chrome://inspect
# 2. 连接设备后可以看到 WebView 页面
# 3. 点击 "inspect" 进行调试

# 检查 ChromeDriver 版本兼容性
# https://chromedriver.chromium.org/downloads
```

---

## 八、真机与模拟器

### 8.1 Android 模拟器

```bash
# 使用 Android Emulator
# 1. 通过 Android Studio 创建 AVD (Android Virtual Device)
# 2. 启动模拟器
emulator -avd Pixel_4_API_31

# 使用 Genymotion（性能更好）
# 下载：https://www.genymotion.com/

# 使用 MuMu 模拟器（国内常用）
# 下载：https://mumu.163.com/
# 注意：需要开启 ADB 调试，通常端口为 7555
adb connect 127.0.0.1:7555

# 夜神模拟器
adb connect 127.0.0.1:62001

# 雷电模拟器
adb connect 127.0.0.1:5555
```

### 8.2 Android 真机配置

```bash
# 1. 开启开发者选项
# 设置 -> 关于手机 -> 连续点击"版本号" 7 次

# 2. 开启 USB 调试
# 设置 -> 开发者选项 -> USB 调试 -> 开启

# 3. 连接设备并验证
adb devices
# 输出示例：
# List of devices attached
# 1234567890ABCDEF    device

# 4. 如果显示 unauthorized，在手机上确认授权

# 5. 检查设备信息
adb shell getprop ro.build.version.release  # Android 版本
adb shell getprop ro.product.model          # 设备型号
```

### 8.3 iOS 模拟器

```bash
# 1. 安装 Xcode（仅 macOS）

# 2. 列出可用模拟器
xcrun simctl list devices

# 3. 启动模拟器
xcrun simctl boot "iPhone 14"

# 4. Desired Capabilities 配置
caps = {
    "platformName": "iOS",
    "automationName": "XCUITest",
    "deviceName": "iPhone 14",
    "platformVersion": "16.0",
    "app": "/path/to/app.app",  # 模拟器使用 .app 格式
}
```

### 8.4 iOS 真机配置

```bash
# 1. 获取设备 UDID
# 方法一：通过 Xcode -> Window -> Devices and Simulators
# 方法二：命令行
idevice_id -l

# 2. 配置 WebDriverAgent
# 使用 Appium 安装的 WDA 通常会自动签名
# 如需手动配置：
# 打开 /usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/
# WebDriverAgent/WebDriverAgent.xcodeproj
# 配置 Team 和 Bundle Identifier

# 3. Desired Capabilities
caps = {
    "platformName": "iOS",
    "automationName": "XCUITest",
    "deviceName": "iPhone",
    "udid": "00008020-001A12345678002E",
    "platformVersion": "16.0",
    "xcodeOrgId": "YOUR_TEAM_ID",
    "xcodeSigningId": "iPhone Developer",
    "app": "/path/to/app.ipa",  # 真机使用 .ipa 格式
    "useNewWDA": False,
    "wdaStartupRetries": 4,
    "iosInstallPause": 8000,
}
```

### 8.5 设备连接常见问题

```bash
# Android 连接问题排查
adb kill-server
adb start-server
adb devices

# 多设备时指定设备
adb -s 1234567890ABCDEF shell

# 检查设备连接状态
adb get-state

# 无线连接（需先 USB 连接一次）
adb tcpip 5555
adb connect 192.168.1.100:5555

# 查看设备日志
adb logcat | grep -i "appium"
```

---

## 九、完整示例项目

### 9.1 项目结构

```
appium-tests/
├── conftest.py          # pytest 配置和 fixtures
├── test_login.py        # 登录功能测试
├── test_search.py       # 搜索功能测试
├── utils/
│   ├── __init__.py
│   ├── driver_manager.py   # 驱动管理
│   └── wait_utils.py       # 等待工具
└── requirements.txt
```

### 9.2 核心代码

**requirements.txt：**

```
Appium-Python-Client>=2.9.0
pytest>=7.0.0
allure-pytest>=2.10.0
```

**utils/driver_manager.py：**

```python
from appium import webdriver
from appium.options import UiAutomator2Options

class DriverManager:
    _driver = None

    @classmethod
    def get_driver(cls, caps_dict=None):
        if cls._driver is None:
            options = UiAutomator2Options()
            if caps_dict:
                for key, value in caps_dict.items():
                    options.set_capability(key, value)
            cls._driver = webdriver.Remote(
                command_executor="http://127.0.0.1:4723",
                options=options
            )
        return cls._driver

    @classmethod
    def quit_driver(cls):
        if cls._driver:
            cls._driver.quit()
            cls._driver = None
```

**conftest.py：**

```python
import pytest
from utils.driver_manager import DriverManager

@pytest.fixture(scope="session")
def driver():
    caps = {
        "platformName": "Android",
        "automationName": "UiAutomator2",
        "deviceName": "emulator-5554",
        "appPackage": "com.example.myapp",
        "appActivity": ".MainActivity",
        "noReset": False,
        "autoGrantPermissions": True,
    }
    drv = DriverManager.get_driver(caps)
    drv.implicitly_wait(10)
    yield drv
    DriverManager.quit_driver()

@pytest.fixture(autouse=True)
def reset_app(driver):
    yield
    driver.terminate_app("com.example.myapp")
    driver.activate_app("com.example.myapp")
```

**test_login.py：**

```python
import pytest
from appium.webdriver.common.appiumby import AppiumBy
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class TestLogin:
    def test_login_success(self, driver):
        """测试登录成功"""
        wait = WebDriverWait(driver, 15)

        # 输入用户名
        username_input = wait.until(
            EC.visibility_of_element_located((AppiumBy.ID, "com.example:id/input_username"))
        )
        username_input.clear()
        username_input.send_keys("testuser")

        # 输入密码
        password_input = driver.find_element(AppiumBy.ID, "com.example:id/input_password")
        password_input.clear()
        password_input.send_keys("123456")

        # 点击登录
        driver.find_element(AppiumBy.ID, "com.example:id/btn_login").click()

        # 验证登录成功
        welcome_text = wait.until(
            EC.visibility_of_element_located((AppiumBy.ID, "com.example:id/tv_welcome"))
        )
        assert "欢迎" in welcome_text.text

    def test_login_empty_username(self, driver):
        """测试空用户名登录"""
        wait = WebDriverWait(driver, 10)

        # 留空用户名，输入密码
        driver.find_element(AppiumBy.ID, "com.example:id/input_password").send_keys("123456")
        driver.find_element(AppiumBy.ID, "com.example:id/btn_login").click()

        # 验证错误提示
        error_msg = wait.until(
            EC.visibility_of_element_located((AppiumBy.ID, "com.example:id/tv_error"))
        )
        assert "请输入用户名" in error_msg.text
```

### 9.3 运行测试

```bash
# 运行所有测试
pytest test_login.py -v

# 运行并生成 Allure 报告
pytest test_login.py --alluredir=./allure-results
allure serve ./allure-results

# 并行运行（需安装 pytest-xdist）
pytest -n 2 -v
```

---

## 十、常见问题与排查

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| `Could not find a connected Android device` | 设备未连接或 ADB 未识别 | 执行 `adb devices` 检查，重启 ADB |
| `Original error: Could not find package` | appPackage 配置错误 | 使用 `adb shell dumpsys window` 获取正确包名 |
| `UiAutomator2 server installation failed` | 设备权限或存储不足 | 清理设备存储，授予安装权限 |
| `Chromedriver version mismatch` | ChromeDriver 与 WebView 版本不匹配 | 指定匹配的 chromedriverExecutable 路径 |
| `SessionNotCreatedException` | Appium Server 未启动或版本不兼容 | 检查 Server 状态，更新 Appium 和 Client |
| 元素定位失败 | 元素属性变化或页面未加载完成 | 使用显式等待，检查元素属性是否正确 |
| iOS WebDriverAgent 启动失败 | 签名问题 | 在 Xcode 中手动配置签名 |

---

## 参考资源

- [Appium 官方文档](https://appium.io/docs/en/latest/)
- [Appium GitHub](https://github.com/appium/appium)
- [Appium Python Client 文档](https://github.com/appium/python-client)
- [UiAutomator2 文档](https://github.com/appium/appium-uiautomator2-driver)
- [Selenium Python 文档](https://www.selenium.dev/selenium/docs/api/py/)
