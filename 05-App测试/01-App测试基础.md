# App 测试基础

> 本文面向想系统学习 App 测试的工程师，从 App 测试与 Web 测试的本质差异出发，逐步覆盖测试要点、平台差异、常用工具链与设备管理方案。所有命令与代码均可直接复制使用。

---

## 一、App 测试与 Web 测试的区别

| 维度 | Web 测试 | App 测试 |
|------|----------|----------|
| 运行环境 | 浏览器（Chrome/Safari 等） | 移动操作系统（Android/iOS） |
| 安装与更新 | 无需安装，刷新即可 | 需下载安装包，涉及安装/卸载/升级流程 |
| 网络环境 | 通常较稳定（Wi-Fi/有线） | Wi-Fi、4G/5G、弱网、断网等多场景 |
| 中断场景 | 较少 | 来电、短信、低电量、系统弹窗、后台切换等 |
| 兼容性维度 | 浏览器 × 分辨率 | 设备型号 × OS 版本 × 分辨率 × 厂商定制 ROM |
| 性能指标 | 页面加载时间、JS 错误率 | CPU、内存、FPS、电量、流量、启动时间 |
| 权限管理 | 基本不涉及 | 相机、定位、存储、通讯录等系统权限 |
| 发布渠道 | 部署到服务器即生效 | 应用商店审核（尤其 iOS App Store） |

**核心结论：** App 测试比 Web 测试多出"设备维度"和"系统交互维度"，因此测试用例量通常是同类 Web 项目的 2-3 倍。

---

## 二、App 测试要点

### 2.1 安装测试

```text
测试场景：
- 全新安装（首次安装）
- 覆盖安装（已有旧版本，直接安装新版本）
- 存储空间不足时安装
- 安装过程中断（如断网、来电）后重新安装
- 不同渠道包（应用商店 / 官网下载 / 二维码扫描）
```

**关注点：**

- 安装包大小是否合理（一般 App 不超过 100MB）
- 安装进度是否正常显示
- 安装完成后是否自动启动
- 安装过程中杀进程后能否重新安装成功
- 是否正确创建桌面图标和快捷方式

### 2.2 卸载测试

```text
测试场景：
- 正常卸载
- 卸载后重新安装，验证数据是否完全清除
- 卸载过程中取消
- 应用运行中直接卸载
- 卸载后检查本地文件/数据库是否残留
```

**Android 检查残留命令：**

```bash
# 卸载前查看应用数据目录
adb shell ls /data/data/com.example.app/

# 卸载应用
adb uninstall com.example.app

# 卸载后检查是否残留
adb shell ls /data/data/com.example.app/ 2>&1
# 预期：No such file or directory

# 检查外部存储残留
adb shell ls /sdcard/Android/data/com.example.app/ 2>&1
```

### 2.3 升级测试

```text
测试场景：
- 正常升级（旧版 -> 新版）
- 跨版本升级（跳过中间版本，如 v1.0 -> v3.0）
- 降级安装（新版 -> 旧版，预期失败）
- 升级后用户数据完整性（登录状态、本地缓存、数据库迁移）
- 升级过程中断后恢复
```

**Android 覆盖安装命令：**

```bash
# 覆盖安装（保留数据）
adb install -r new_version.apk

# 查看当前安装版本
adb shell dumpsys package com.example.app | grep versionName

# 查看版本号（整数版本）
adb shell dumpsys package com.example.app | grep versionCode
```

### 2.4 中断测试

中断测试是 App 测试独有的核心场景：

```text
中断类型：
- 来电中断
- 短信 / 通知弹窗
- 低电量弹窗（电量低于 20% / 10%）
- 存储空间不足
- App 切换到后台再回到前台
- 多次快速切换前后台（压力测试）
- 锁屏后再解锁
- 系统升级弹窗
```

**模拟来电（Android）：**

```bash
# 使用 adb 模拟来电（需要 telephony 权限）
adb shell am start -a android.intent.action.CALL -d tel:10086

# 挂断电话
adb shell input keyevent KEYCODE_ENDCALL
```

**模拟 Home 键切换后台：**

```bash
# 按 Home 键（应用进入后台）
adb shell input keyevent KEYCODE_HOME

# 等待 3 秒后回到应用
sleep 3 && adb shell am start -n com.example.app/.MainActivity
```

### 2.5 网络切换测试

```text
测试场景：
- Wi-Fi <-> 移动数据切换
- 有网 -> 无网 -> 有网
- 弱网环境（高延迟、高丢包）
- 网络切换过程中正在进行的请求（如上传/下载）
- 代理 / VPN 环境
```

**使用 adb 模拟网络状态：**

```bash
# 关闭 Wi-Fi
adb shell svc wifi disable

# 开启 Wi-Fi
adb shell svc wifi enable

# 关闭移动数据
adb shell svc data disable

# 开启移动数据
adb shell svc data enable

# 开启飞行模式（Android 6.0+）
adb shell settings put global airplane_mode_on 1
adb shell am broadcast -a android.intent.action.AIRPLANE_MODE --ez state true

# 关闭飞行模式
adb shell settings put global airplane_mode_on 0
adb shell am broadcast -a android.intent.action.AIRPLANE_MODE --ez state false
```

**使用 Fiddler/Charles 模拟弱网详见下文工具章节。**

### 2.6 权限测试

```text
测试场景：
- 首次启动时权限弹窗处理（允许 / 拒绝）
- 拒绝权限后 App 功能降级是否合理
- 系统设置中手动关闭权限后 App 行为
- 再次请求权限时的流程
- 运行时权限（Android 6.0+ / iOS 所有版本）
```

**Android 权限管理命令：**

```bash
# 查看应用已授予的权限
adb shell dumpsys package com.example.app | grep "permission"

# 授予某项权限
adb shell pm grant com.example.app android.permission.CAMERA

# 撤销某项权限
adb shell pm revoke com.example.app android.permission.CAMERA

# 批量撤销所有运行时权限
adb shell pm revoke com.example.app android.permission.READ_CONTACTS
adb shell pm revoke com.example.app android.permission.ACCESS_FINE_LOCATION
adb shell pm revoke com.example.app android.permission.CAMERA
adb shell pm revoke com.example.app android.permission.WRITE_EXTERNAL_STORAGE
```

### 2.7 兼容性测试

```text
兼容性维度：
- 操作系统版本（Android 8.0 ~ 14 / iOS 14 ~ 17）
- 屏幕分辨率（720p / 1080p / 2K / 折叠屏）
- 厂商定制 ROM（MIUI / ColorOS / HarmonyOS / Flyme）
- 不同芯片架构（ARM / ARM64 / x86）
- 横竖屏切换
- 深色模式 / 浅色模式
- 不同语言 / 地区设置
- 不同字体大小（系统级放大）
```

**快速获取设备信息：**

```bash
# Android 版本
adb shell getprop ro.build.version.release

# SDK 版本
adb shell getprop ro.build.version.sdk

# 设备型号
adb shell getprop ro.product.model

# 屏幕分辨率
adb shell wm size

# 屏幕密度
adb shell wm density

# 当前语言
adb shell getprop persist.sys.language

# 是否深色模式（Android 10+）
adb shell settings get secure ui_night_mode
```

---

## 三、Android 与 iOS 测试差异

| 维度 | Android | iOS |
|------|---------|-----|
| 安装方式 | APK 直接安装，支持侧载 | IPA 通过 App Store / TestFlight / 企业证书 |
| 测试工具 | adb（原生）、Appium | Xcode Instruments、Appium |
| 真机调试 | 开启 USB 调试即可 | 需注册设备 UDID、签名证书 |
| 权限模型 | 运行时动态申请，可单独撤销 | 首次使用时申请，系统设置统一管理 |
| 后台机制 | 进程可常驻后台 | 严格后台限制，应用易被挂起/杀死 |
| 推送通知 | GCM/FCM、厂商通道 | APNs 统一通道 |
| 应用沙盒 | 相对宽松，可访问外部存储 | 严格沙盒，应用间数据隔离 |
| 版本分发 | 多渠道包（华为/小米/应用宝等） | 单一 App Store，审核严格 |
| 测试包安装 | `adb install xxx.apk` | TestFlight 邀请 / 企业签名 |

**iOS 测试特殊注意点：**

1. **证书与描述文件**：测试包需要 Provisioning Profile，设备 UDID 需加入开发者账号
2. **TestFlight 限制**：外部测试最多 10000 人，构建版本有效期 90 天
3. **iOS 无法直接访问应用沙盒**：需借助 Xcode -> Devices and Simulators 导出应用数据
4. **越狱设备**：不作为常规测试目标，但可验证越狱环境下的安全策略

---

## 四、App 测试常用工具

### 4.1 ADB (Android Debug Bridge)

ADB 是 Android 测试最核心的命令行工具，几乎所有操作的基础。

**常用命令速查表：**

```bash
# ==================== 设备管理 ====================
# 查看已连接设备
adb devices

# 连接远程设备（同一网络）
adb connect 192.168.1.100:5555

# 断开远程设备
adb disconnect 192.168.1.100:5555

# ==================== 应用管理 ====================
# 安装应用
adb install app.apk

# 覆盖安装（保留数据）
adb install -r app.apk

# 降级安装
adb install -d app.apk

# 卸载应用
adb uninstall com.example.app

# 清除应用数据（等同于在设置中清除缓存+数据）
adb shell pm clear com.example.app

# 启动应用
adb shell am start -n com.example.app/.MainActivity

# 强制停止应用
adb shell am force-stop com.example.app

# 查看前台 Activity
adb shell dumpsys activity activities | grep mResumedActivity

# ==================== 文件操作 ====================
# 推送文件到设备
adb push local_file.txt /sdcard/

# 从设备拉取文件
adb pull /sdcard/file.txt ./

# ==================== 日志 ====================
# 实时查看日志
adb logcat

# 过滤特定应用日志
adb logcat --pid=$(adb shell pidof com.example.app)

# 清除日志缓冲区
adb logcat -c

# 保存日志到文件
adb logcat -d > device_log.txt

# ==================== 截图与录屏 ====================
# 截图
adb shell screencap /sdcard/screenshot.png
adb pull /sdcard/screenshot.png ./

# 录屏（最长 180 秒）
adb shell screenrecord /sdcard/demo.mp4 --time-limit 30
adb pull /sdcard/demo.mp4 ./

# ==================== 性能数据 ====================
# 查看应用 CPU 使用率
adb shell top -n 1 | grep com.example.app

# 查看应用内存使用
adb shell dumpsys meminfo com.example.app

# 查看应用 FPS
adb shell dumpsys gfxinfo com.example.app

# 查看电量信息
adb shell dumpsys battery
```

### 4.2 Fiddler

Fiddler 是 Windows 平台上最常用的 HTTP/HTTPS 抓包工具。

**配置步骤：**

```text
1. 下载安装 Fiddler Classic（免费）或 Fiddler Everywhere
2. Tools -> Options -> HTTPS 勾选 "Decrypt HTTPS traffic"
3. Tools -> Options -> Connections 勾选 "Allow remote computers to connect"
   默认监听端口：8888
4. 手机设置代理：
   Wi-Fi 设置 -> 代理 -> 手动
   主机名：电脑 IP 地址
   端口：8888
5. 手机浏览器访问 http://电脑IP:8888 下载并安装 Fiddler 根证书
```

**弱网模拟（Fiddler Script）：**

```javascript
// 在 FiddlerScript 的 OnBeforeRequest 中添加
if (m_HostnameIs("api.example.com")) {
    // 模拟弱网：延迟 2000ms
    oSession["request-trickle-delay"]  = "2000";
    oSession["response-trickle-delay"] = "3000";
}
```

### 4.3 Charles

Charles 是 macOS 上首选的抓包工具（也有 Windows 版），界面更友好。

**配置步骤：**

```text
1. 下载安装 Charles（试用期 30 天，之后每次 30 分钟限制）
2. Proxy -> Proxy Settings 确认 HTTP Proxy 端口为 8888
3. Proxy -> SSL Proxying Settings -> 添加 *:443（抓取所有 HTTPS）
4. 手机配置代理：同 Fiddler 步骤 4
5. 手机访问 chls.pro/ssl 下载并安装 Charles 根证书
   iOS 需额外操作：设置 -> 通用 -> 关于本机 -> 证书信任设置 -> 启用
```

**Charles 常用功能：**

```text
- Throttle Settings（弱网模拟）：
  Proxy -> Throttle Settings -> 勾选 Enable Throttling
  Preset 选择 "3G" 或自定义带宽/延迟

- Map Remote（请求转发）：
  Tools -> Map Remote -> 将线上域名转发到测试环境

- Breakpoints（断点调试）：
  右键请求 -> Breakpoints -> 修改请求/响应后放行

- Map Local（本地 Mock）：
  右键请求 -> Map Local -> 指定本地 JSON 文件作为响应
```

### 4.4 工具对比总结

| 工具 | 平台 | 协议 | 弱网模拟 | 价格 |
|------|------|------|----------|------|
| Fiddler Classic | Windows | HTTP/HTTPS | 支持（脚本） | 免费 |
| Fiddler Everywhere | Win/Mac/Linux | HTTP/HTTPS | 支持（UI） | 付费 |
| Charles | Win/Mac/Linux | HTTP/HTTPS | 支持（UI） | 付费（$50） |
| mitmproxy | 全平台 | HTTP/HTTPS | 支持（脚本） | 免费开源 |
| Wireshark | 全平台 | 全协议 | 不支持 | 免费开源 |

---

## 五、测试设备管理

### 5.1 真机管理

**Android 真机连接：**

```bash
# 1. 手机开启"开发者选项" -> "USB 调试"
# 2. USB 线连接电脑，手机上点击"允许 USB 调试"

# 检查连接
adb devices
# 输出示例：
# List of devices attached
# a1b2c3d4    device
# 192.168.1.100:5555    device

# 查看设备详细信息
adb -s a1b2c3d4 shell getprop

# 多设备时指定设备执行命令
adb -s a1b2c3d4 shell pm list packages
```

**iOS 真机连接：**

```text
1. Mac 安装 Xcode
2. iPhone 通过 USB 连接 Mac
3. Xcode -> Window -> Devices and Simulators 查看设备
4. 获取设备 UDID：Xcode 中点击设备即可看到
5. 测试人员可通过 idevice_id 命令行获取：
```

```bash
# 安装 libimobiledevice（Mac）
brew install libimobiledevice

# 列出已连接的 iOS 设备
idevice_id -l

# 获取设备信息
ideviceinfo
```

### 5.2 模拟器管理

**Android 模拟器（AVD）：**

```bash
# 列出已安装的模拟器
emulator -list-avds

# 启动指定模拟器
emulator -avd Pixel_6_API_34

# 创建模拟器（命令行方式）
avdmanager create avd -n Test_Device -k "system-images;android-34;google_apis;x86_64"

# 常用模拟器方案（比 AVD 更流畅）：
# - Genymotion（付费，支持多设备模板）
# - 夜神模拟器 / 雷电模拟器（免费，适合游戏测试）
# - Android Studio AVD（官方，适合开发调试）
```

**iOS 模拟器：**

```bash
# 列出可用模拟器
xcrun simctl list devices

# 启动模拟器
xcrun simctl boot "iPhone 15 Pro"

# 安装 App 到模拟器
xcrun simctl install booted /path/to/app.app

# 启动应用
xcrun simctl launch booted com.example.app
```

### 5.3 设备实验室搭建建议

```text
最小设备矩阵（覆盖 80% 以上用户）：

Android 阵营：
├── 低端机：Redmi 系列（720p, Android 12）
├── 中端机：Redmi Note / OPPO A 系列（1080p, Android 13）
├── 高端机：小米 14 / 一加（2K, Android 14）
├── 华为：Mate/P 系列（HarmonyOS）
├── 三星：Galaxy S 系列（One UI）
└── 折叠屏：Galaxy Z Fold（可选）

iOS 阵营：
├── 旧机型：iPhone SE 2 / iPhone 11（小屏, iOS 16）
├── 主力机：iPhone 14 / 15（刘海/灵动岛, iOS 17）
├── 大屏：iPhone 15 Pro Max
└── iPad：iPad Air / iPad Pro（如支持 iPad）
```

---

## 六、云测平台介绍

当自有设备不足以覆盖兼容性测试矩阵时，云测平台提供了远程真机和自动化测试能力。

### 6.1 主流云测平台对比

| 平台 | 优势 | 免费额度 | 适用场景 |
|------|------|----------|----------|
| **Firebase Test Lab** | Google 官方，与 Android 生态深度集成 | 每天 10 次虚拟设备测试 | Android 兼容性测试 |
| **AWS Device Farm** | 企业级，支持自定义测试框架 | 首次 1000 分钟免费 | 企业级 CI/CD 集成 |
| **Sauce Labs** | 跨平台支持好，Appium 生态成熟 | 免费试用 | 跨平台自动化 |
| **BrowserStack App Live** | 远程手动调试体验好 | 免费试用 | 远程手动测试 |
| **华为云测试** | 华为真机，EMUI/HarmonyOS 覆盖 | 少量免费额度 | 华为机型适配 |
| **腾讯 WeTest** | 国内厂商覆盖全，中文支持 | 注册赠送额度 | 国产机型兼容性 |
| **阿里云 EMAS** | 与阿里移动研发流程集成 | 免费试用 | 阿里生态项目 |

### 6.2 Firebase Test Lab 快速上手

```bash
# 安装 Firebase CLI
npm install -g firebase-tools

# 登录
firebase login

# 运行 Android Instrumentation 测试（命令行）
gcloud firebase test android run \
  --type instrumentation \
  --app app-debug.apk \
  --test app-debug-androidTest.apk \
  --device model=Pixel7,version=34 \
  --device model=Samsung,version=31 \
  --timeout 30m

# 运行 Robo 测试（自动探索 UI）
gcloud firebase test android run \
  --type robo \
  --app app-release.apk \
  --device model=Pixel7,version=34 \
  --timeout 300s
```

### 6.3 云测平台集成 CI/CD 示例（GitHub Actions + Firebase）

```yaml
# .github/workflows/android-test.yml
name: Android Cloud Test

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Build debug APK
        run: ./gradlew assembleDebug assembleDebugAndroidTest

      - name: Set up Cloud SDK
        uses: google-github-actions/setup-gcloud@v2

      - name: Run Firebase Test Lab
        run: |
          gcloud firebase test android run \
            --type instrumentation \
            --app app/build/outputs/apk/debug/app-debug.apk \
            --test app/build/outputs/apk/androidTest/debug/app-debug-androidTest.apk \
            --device model=Pixel7,version=34 \
            --device model=redfin,version=30 \
            --results-dir test_results_${{ github.sha }}
```

---

## 七、App 测试 checklist（速查）

在每次版本发布前，使用以下 checklist 进行回归验证：

```text
□ 安装 / 卸载 / 覆盖升级流程正常
□ 核心功能回归（登录、支付、核心业务流程）
□ 权限弹窗交互正常（允许/拒绝均有合理处理）
□ 弱网 / 断网场景下的用户提示
□ 前后台切换不崩溃、不丢失状态
□ 来电 / 短信中断后恢复
□ 横竖屏切换（如适用）
□ 深色模式显示正常
□ 推送通知正常接收和点击跳转
□ 内存泄漏检测（长时间使用后无 OOM）
□ 边界场景：存储满、日期跨年、时区切换
□ 无障碍（Accessibility）基础检查
□ 安全：敏感数据不明文存储、HTTPS 通信、证书校验
```

---

> **下一篇：** [02-App自动化测试](./02-App自动化测试.md) -- 基于 Appium / UIAutomator2 / XCTest 的自动化测试实战。
