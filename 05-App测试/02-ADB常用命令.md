# ADB 常用命令

> ADB（Android Debug Bridge）是 Android 开发和测试中最核心的调试工具。作为 App 测试工程师，熟练掌握 ADB 命令是日常工作的基本功。本文按使用场景分类，提供可直接复制使用的命令和实际示例。

---

## 目录

- [1. ADB 安装与配置](#1-adb-安装与配置)
- [2. 设备管理](#2-设备管理)
- [3. 应用管理](#3-应用管理)
- [4. 文件操作](#4-文件操作)
- [5. 日志管理](#5-日志管理)
- [6. 截屏与录屏](#6-截屏与录屏)
- [7. 输入操作](#7-输入操作)
- [8. 性能监控](#8-性能监控)
- [9. 常用 Shell 命令](#9-常用-shell-命令)
- [10. 速查表](#10-速查表)

---

## 1. ADB 安装与配置

### 1.1 安装方式

**方式一：通过 Android SDK Platform-Tools 安装**

从官方下载页面获取：https://developer.android.com/tools/releases/platform-tools

```bash
# 解压后将目录添加到系统 PATH 环境变量
# Windows 示例：将 C:\platform-tools 添加到 Path
# macOS / Linux 示例：
export PATH=$PATH:/Users/yourname/platform-tools
```

**方式二：通过包管理器安装**

```bash
# macOS（Homebrew）
brew install android-platform-tools

# Ubuntu / Debian
sudo apt-get install android-tools-adb

# Windows（Chocolatey）
choco install adb

# Windows（Scoop）
scoop install adb
```

### 1.2 验证安装

```bash
adb version
# 预期输出类似：
# Android Debug Bridge version 1.0.41
# Version 34.0.4-10411341
```

### 1.3 配置环境变量（Windows 详细步骤）

1. 下载 Platform-Tools 并解压到 `C:\platform-tools`
2. 右键"此电脑" → 属性 → 高级系统设置 → 环境变量
3. 在"系统变量"中找到 `Path`，点击编辑
4. 新建，填入 `C:\platform-tools`
5. 重新打开命令行窗口，执行 `adb version` 验证

### 1.4 启动 ADB 服务

```bash
# 启动 ADB 守护进程（通常自动启动）
adb start-server

# 停止 ADB 服务
adb kill-server

# 查看 ADB 服务端口（默认 5037）
netstat -ano | findstr 5037
```

### 1.5 多设备指定

当连接多台设备时，需要通过 `-s` 参数指定目标设备：

```bash
# 先获取设备序列号
adb devices

# 对指定设备执行命令
adb -s <设备序列号> shell
adb -s emulator-5554 install app.apk
```

---

## 2. 设备管理

### 2.1 查看已连接设备

```bash
# 列出所有已连接设备
adb devices

# 输出示例：
# List of devices attached
# emulator-5554   device
# 192.168.1.100:5555  device

# 显示设备详细信息（包括离线设备）
adb devices -l
# 输出示例：
# emulator-5554          device product:sdk_gphone64_x86_64 model:sdk_gphone64_x86_64 transport_id:1
```

**设备状态说明：**

| 状态 | 含义 |
|------|------|
| `device` | 设备已连接，可正常使用 |
| `offline` | 设备离线，尝试重启 ADB 服务 |
| `unauthorized` | 设备未授权，请在手机上确认 USB 调试授权 |
| `no device` | 未检测到任何设备 |

### 2.2 USB 连接

```bash
# 确保手机开启了 USB 调试：
# 设置 → 关于手机 → 连续点击"版本号"7次开启开发者选项
# 设置 → 开发者选项 → 开启 USB 调试

# 连接后检查
adb devices
```

### 2.3 WiFi 无线连接

```bash
# 前置条件：手机和电脑在同一局域网，且先通过 USB 连接一次

# 步骤一：让设备监听 TCP/IP 连接（端口 5555）
adb tcpip 5555

# 步骤二：查看手机 IP 地址
adb shell ip addr show wlan0
# 或在手机 设置 → 关于手机 → 状态信息 中查看 IP

# 步骤三：通过 WiFi 连接
adb connect 192.168.1.100:5555
# 输出：connected to 192.168.1.100:5555

# 此后可拔掉 USB 线，继续使用 ADB 命令
adb devices
```

### 2.4 断开与重连

```bash
# 断开指定设备的无线连接
adb disconnect 192.168.1.100:5555

# 断开所有无线连接
adb disconnect

# 重新连接
adb connect 192.168.1.100:5555
```

### 2.5 获取设备信息

```bash
# 获取设备序列号
adb get-serialno

# 获取设备状态
adb get-state

# 获取设备型号
adb shell getprop ro.product.model

# 获取 Android 版本
adb shell getprop ro.build.version.release

# 获取 SDK 版本
adb shell getprop ro.build.version.sdk

# 获取设备品牌
adb shell getprop ro.product.brand

# 获取 IMEI（Android 10 以下）
adb shell service call iphonesubinfo 1

# 获取设备分辨率
adb shell wm size

# 获取屏幕密度
adb shell wm density
```

---

## 3. 应用管理

### 3.1 安装应用

```bash
# 基本安装
adb install app.apk

# 覆盖安装（保留数据）
adb install -r app.apk

# 允许降级安装
adb install -d app.apk

# 安装到 SD 卡
adb install -s app.apk

# 允许安装低版本 APK（测试用）
adb install -t app.apk

# 组合使用：覆盖 + 允许降级
adb install -r -d app.apk

# 批量安装当前目录下所有 APK
for f in *.apk; do adb install "$f"; done
```

### 3.2 卸载应用

```bash
# 基本卸载
adb uninstall com.example.app

# 卸载但保留数据和缓存
adb uninstall -k com.example.app
```

### 3.3 包管理器（pm）

```bash
# 列出所有已安装的包
adb shell pm list packages

# 过滤包含特定关键字的包
adb shell pm list packages | grep wechat
adb shell pm list packages com.tencent

# 列出第三方应用
adb shell pm list packages -3

# 列出系统应用
adb shell pm list packages -s

# 列出所有 APK 路径
adb shell pm list packages -f

# 列出包含指定组件的包
adb shell pm list packages -e   # 只列出已启用的包
adb shell pm list packages -d   # 只列出已禁用的包
```

### 3.4 启动应用

```bash
# 通过包名和 Activity 启动
adb shell am start -n com.example.app/.MainActivity

# 启动应用的指定 Activity
adb shell am start -n com.tencent.mm/.ui.LauncherUI

# 通过 Action 启动
adb shell am start -a android.intent.action.VIEW -d "https://www.example.com"

# 启动应用并传入 Intent 数据
adb shell am start -n com.example.app/.ShareActivity \
  --es "title" "测试标题" \
  --ei "count" 10
```

### 3.5 强制停止与清除数据

```bash
# 强制停止应用
adb shell am force-stop com.example.app

# 清除应用数据（等同于"清除存储"）
adb shell pm clear com.example.app
```

### 3.6 查看应用信息

```bash
# 查看应用详细信息
adb shell dumpsys package com.example.app

# 查看应用版本号
adb shell dumpsys package com.example.app | grep versionName

# 查看应用版本号和版本代码
adb shell dumpsys package com.example.app | grep -E "versionName|versionCode"

# 查看应用安装路径
adb shell pm path com.example.app

# 查看应用权限
adb shell dumpsys package com.example.app | grep permission

# 查看应用 Activity 列表
adb shell dumpsys package com.example.app | grep -A 5 "Activity"
```

---

## 4. 文件操作

### 4.1 推送文件到设备

```bash
# 将本地文件推送到设备
adb push local_file.txt /sdcard/

# 推送到指定目录
adb push report.pdf /sdcard/Documents/

# 推送整个文件夹
adb push ./test_data/ /sdcard/test_data/

# 推送并覆盖已存在文件
adb push -a local_file.txt /sdcard/

# 推送 APK 到设备后手动安装
adb push app.apk /sdcard/
adb shell pm install /sdcard/app.apk
```

### 4.2 从设备拉取文件

```bash
# 从设备拉取文件到本地
adb pull /sdcard/screenshot.png ./

# 拉取到指定本地目录
adb pull /sdcard/DCIM/ C:/Users/Photos/

# 拉取整个目录
adb pull /sdcard/Download/ ./download_backup/

# 拉取日志文件
adb pull /sdcard/log.txt ./logs/
```

### 4.3 常用设备路径

| 路径 | 说明 |
|------|------|
| `/sdcard/` 或 `/storage/emulated/0/` | 内部存储根目录 |
| `/sdcard/DCIM/` | 相册 / 相机照片 |
| `/sdcard/Download/` | 下载目录 |
| `/sdcard/Documents/` | 文档目录 |
| `/sdcard/Android/data/<包名>/` | 应用外部数据目录 |
| `/data/data/<包名>/` | 应用内部数据目录（需 root） |
| `/data/app/` | 已安装应用 APK 存放目录（需 root） |

---

## 5. 日志管理

### 5.1 logcat 基础

```bash
# 查看实时日志（持续输出）
adb logcat

# 清除已有日志缓冲区
adb logcat -c

# 清除日志后再查看
adb logcat -c && adb logcat

# 显示日志时间戳
adb logcat -v time

# 以线程时间格式显示
adb logcat -v threadtime

# 以长格式显示（包含全部元数据）
adb logcat -v long

# 显示最近 N 条日志
adb logcat -t 100
```

### 5.2 日志级别过滤

```bash
# 按级别过滤（从低到高：V D I W E F S）
adb logcat *:E           # 只显示 Error 及以上
adb logcat *:W           # 只显示 Warning 及以上
adb logcat *:I           # 只显示 Info 及以上

# 过滤指定 TAG 的日志
adb logcat -s MyApp:D

# 过滤多个 TAG
adb logcat -s MyApp:D AnotherTag:I

# 使用 grep 过滤关键字
adb logcat | grep "crash"
adb logcat | grep -i "exception"
adb logcat | grep -E "error|exception|crash"
```

### 5.3 日志保存到文件

```bash
# 将日志保存到文件
adb logcat > device_log.txt

# 保存并同时在终端显示
adb logcat | tee device_log.txt

# 保存指定时间段的日志（按 Ctrl+C 停止）
adb logcat -v time > log_$(date +%Y%m%d_%H%M%S).txt

# 导出内核日志
adb shell dmesg > kernel_log.txt
```

### 5.4 logcat 过滤表达式

```bash
# 格式：adb logcat TAG:LEVEL TAG:LEVEL *:S
# *:S 表示静默所有未指定的 TAG

# 只看 ActivityManager 的 Debug 级别日志
adb logcat ActivityManager:D *:S

# 只看自己的应用日志（假设 TAG 为 MyApp）
adb logcat -s MyApp:V

# 正则过滤（通过 grep 管道）
adb logcat -v time | grep -E "(MyApp|TestRunner)"
```

### 5.5 查看 ANR 日志

```bash
# ANR 日志文件路径
adb pull /data/anr/traces.txt ./

# 实时监控 ANR
adb logcat -s ActivityManager:E | grep ANR
```

---

## 6. 截屏与录屏

### 6.1 截屏

```bash
# 在设备上截屏并保存到设备
adb shell screencap /sdcard/screenshot.png

# 截屏并拉取到本地
adb shell screencap /sdcard/screenshot.png
adb pull /sdcard/screenshot.png ./

# 一步完成：截屏并保存到本地（使用 exec-out 避免换行符问题）
adb exec-out screencap -p > screenshot.png

# 脚本化：带时间戳的截图文件名
adb exec-out screencap -p > "screenshot_$(date +%Y%m%d_%H%M%S).png"
```

### 6.2 录屏

```bash
# 基本录屏（默认最长 180 秒，Ctrl+C 停止）
adb shell screenrecord /sdcard/demo.mp4

# 指定录制时长（秒）
adb shell screenrecord --time-limit 30 /sdcard/demo.mp4

# 指定分辨率
adb shell screenrecord --size 720x1280 /sdcard/demo.mp4

# 指定比特率（默认 4Mbps，降低可减小文件体积）
adb shell screenrecord --bit-rate 2000000 /sdcard/demo.mp4

# 录制完成后拉取到本地
adb shell screenrecord --time-limit 15 /sdcard/demo.mp4
adb pull /sdcard/demo.mp4 ./

# 脚本化：自动录制并拉取
adb shell screenrecord --time-limit 10 /sdcard/record.mp4 && \
adb pull /sdcard/record.mp4 ./ && \
adb shell rm /sdcard/record.mp4
```

> **注意：** `screenrecord` 不支持录制音频，不支持 Android 4.2 以下版本。

---

## 7. 输入操作

### 7.1 模拟点击

```bash
# 点击屏幕坐标 (x, y)
adb shell input tap 500 800

# 查看屏幕坐标（开启开发者选项中的"指针位置"）
# 设置 → 开发者选项 → 指针位置
```

### 7.2 模拟滑动

```bash
# 从 (x1, y1) 滑动到 (x2, y2)，持续时间 300 毫秒
adb shell input swipe 500 1500 500 500

# 上滑（适合滑动列表）
adb shell input swipe 500 1500 500 500 300

# 下滑
adb shell input swipe 500 500 500 1500 300

# 左滑
adb shell input swipe 800 800 200 800 300

# 右滑
adb shell input swipe 200 800 800 800 300

# 长按（在同一位置滑动，增大持续时间）
adb shell input swipe 500 800 500 800 2000
```

### 7.3 模拟按键

```bash
# 按下 Home 键
adb shell input keyevent KEYCODE_HOME
# 或使用数字代码
adb shell input keyevent 3

# 常用按键代码
adb shell input keyevent KEYCODE_BACK          # 返回键 (4)
adb shell input keyevent KEYCODE_HOME          # 主页键 (3)
adb shell input keyevent KEYCODE_APP_SWITCH    # 最近任务 (187)
adb shell input keyevent KEYCODE_POWER         # 电源键 (26)
adb shell input keyevent KEYCODE_VOLUME_UP     # 音量加 (24)
adb shell input keyevent KEYCODE_VOLUME_DOWN   # 音量减 (25)
adb shell input keyevent KEYCODE_MENU          # 菜单键 (82)
adb shell input keyevent KEYCODE_ENTER         # 回车键 (66)
adb shell input keyevent KEYCODE_DEL           # 删除键 (67)
adb shell input keyevent KEYCODE_TAB           # Tab 键 (61)
adb shell input keyevent KEYCODE_WAKEUP        # 唤醒屏幕 (224)
adb shell input keyevent KEYCODE_SLEEP         # 休眠 (223)
adb shell input keyevent KEYCODE_MEDIA_PLAY_PAUSE  # 播放/暂停 (85)
```

### 7.4 输入文本

```bash
# 输入英文文本（不支持中文）
adb shell input text "hello"

# 输入带空格的文本（需要转义）
adb shell input text "hello%sworld"
# %s 会被替换为空格

# 输入特殊字符
# %s = 空格, %d = 双引号, %% = 百分号
adb shell input text "test%stext"

# 输入中文（需借助 ADBKeyboard）
# 1. 安装 ADBKeyboard.apk
# 2. 设置为默认输入法
adb shell ime set com.android.adbkeyboard/.AdbIME
# 3. 使用 broadcast 输入中文
adb shell am broadcast -a ADB_INPUT_TEXT --es msg "你好世界"
```

### 7.5 组合操作示例

```bash
# 示例：打开微信并搜索
adb shell input keyevent KEYCODE_WAKEUP        # 唤醒屏幕
adb shell input swipe 500 1500 500 500          # 上滑解锁
adb shell am start -n com.tencent.mm/.ui.LauncherUI  # 打开微信
sleep 3                                         # 等待应用启动
adb shell input tap 500 150                     # 点击搜索框
sleep 1
adb shell input text "test"                     # 输入搜索内容
adb shell input keyevent KEYCODE_ENTER          # 按回车搜索
```

---

## 8. 性能监控

### 8.1 CPU 使用率

```bash
# 查看整体 CPU 使用情况
adb shell top -n 1

# 查看指定应用的 CPU 使用情况
adb shell top -n 1 | grep com.example.app

# 持续监控（每 2 秒刷新一次）
adb shell top -d 2

# 查看指定应用的详细 CPU 信息
adb shell dumpsys cpuinfo | grep com.example.app

# 查看 CPU 信息
adb shell cat /proc/cpuinfo
```

### 8.2 内存信息

```bash
# 查看应用内存详情
adb shell dumpsys meminfo com.example.app

# 关键字段说明：
# - Pss Total：实际物理内存占用
# - Private Dirty：私有脏页（应用独占且已修改）
# - Heap Size：堆大小
# - Heap Alloc：已分配堆
# - Heap Free：空闲堆

# 查看整体内存信息
adb shell cat /proc/meminfo

# 查看可用内存
adb shell cat /proc/meminfo | grep MemFree
```

### 8.3 帧率与 UI 性能

```bash
# 查看 SurfaceFlinger 帧率信息
adb shell dumpsys SurfaceFlinger --latency com.example.app

# 获取 GPU 渲染信息（需要在开发者选项中开启 GPU 渲染模式分析）
adb shell dumpsys gfxinfo com.example.app

# 重置帧率统计
adb shell dumpsys gfxinfo com.example.app reset

# 查看页面渲染时间
adb shell dumpsys gfxinfo com.example.app | grep -A 5 "Total frames"
```

### 8.4 电量监控

```bash
# 重置电池统计
adb shell dumpsys batterystats --reset

# 查看电池信息
adb shell dumpsys battery

# 获取电量消耗报告
adb shell dumpsys batterystats > batterystats.txt

# 模拟电池状态（测试低电量场景）
adb shell dumpsys battery set level 10   # 设置电量为 10%
adb shell dumpsys battery set status 3   # 设置为放电状态

# 恢复真实电池状态
adb shell dumpsys battery reset
```

### 8.5 网络信息

```bash
# 查看网络连接信息
adb shell dumpsys connectivity

# 查看 WiFi 信息
adb shell dumpsys wifi | grep "mWifiInfo"

# 查看 IP 地址
adb shell ip addr show wlan0

# 查看网络流量统计
adb shell cat /proc/net/xt_qtaguid/stats | grep com.example.app

# 查看指定应用的网络使用
adb shell cat /proc/$(adb shell pidof com.example.app)/net/tcp
```

### 8.6 启动时间

```bash
# 测量应用冷启动时间
adb shell am start -W com.example.app/.MainActivity

# 输出示例：
# Status: ok
# LaunchState: COLD
# Activity: com.example.app/.MainActivity
# TotalTime: 856        ← 从点击到完全渲染完成的时间（毫秒）
# WaitTime: 860         ← 包含系统处理时间

# 测量热启动时间
# 先启动应用，按 Home 返回，再执行：
adb shell am start -W com.example.app/.MainActivity
```

---

## 9. 常用 Shell 命令

### 9.1 设备系统信息

```bash
# 查看 Android 版本
adb shell getprop ro.build.version.release

# 查看 SDK 版本
adb shell getprop ro.build.version.sdk

# 查看设备型号
adb shell getprop ro.product.model

# 查看序列号
adb shell getprop ro.serialno

# 查看所有属性
adb shell getprop

# 查看系统运行时间
adb shell uptime

# 查看当前 Activity
adb shell dumpsys activity activities | grep mResumedActivity

# 查看当前前台应用包名
adb shell "dumpsys window | grep mCurrentFocus"
```

### 9.2 进程管理

```bash
# 查看所有进程
adb shell ps

# 查看指定应用进程
adb shell ps | grep com.example.app

# 查看进程 ID
adb shell pidof com.example.app

# 杀死进程
adb shell kill <pid>

# 杀死应用进程
adb shell am force-stop com.example.app
```

### 9.3 系统设置

```bash
# 修改屏幕亮度（0-255）
adb shell settings put system screen_brightness 128

# 设置屏幕超时时间（单位：毫秒，300000 = 5 分钟）
adb shell settings put system screen_off_timeout 600000

# 开启 / 关闭飞行模式
adb shell settings put global airplane_mode_on 1
adb shell am broadcast -a android.intent.action.AIRPLANE_MODE --ez state true

# 关闭飞行模式
adb shell settings put global airplane_mode_on 0
adb shell am broadcast -a android.intent.action.AIRPLANE_MODE --ez state false

# 开启 / 关闭 WiFi
adb shell svc wifi enable
adb shell svc wifi disable

# 设置系统语言（需要重启）
adb shell persist.sys.locale zh-CN
```

### 9.4 权限管理

```bash
# 查看应用已授予的权限
adb shell dumpsys package com.example.app | grep "permission"

# 授予运行时权限
adb shell pm grant com.example.app android.permission.READ_CONTACTS
adb shell pm grant com.example.app android.permission.CAMERA
adb shell pm grant com.example.app android.permission.ACCESS_FINE_LOCATION

# 撤销权限
adb shell pm revoke com.example.app android.permission.CAMERA
```

### 9.5 无障碍与调试

```bash
# 开启 / 关闭显示布局边界
adb shell setprop debug.layout true
adb shell setprop debug.layout false

# 开启严格模式闪烁
adb shell setprop debug.hwui.overdraw show

# 查看 Window 层级
adb shell dumpsys window windows
```

### 9.6 重启相关

```bash
# 正常重启
adb reboot

# 重启到 Recovery 模式
adb reboot recovery

# 重启到 Bootloader
adb reboot bootloader

# 关机
adb shell reboot -p
```

---

## 10. 速查表

### 设备管理

| 功能 | 命令 |
|------|------|
| 查看设备 | `adb devices` |
| 设备详情 | `adb devices -l` |
| WiFi 连接 | `adb connect <IP>:5555` |
| 断开连接 | `adb disconnect <IP>:5555` |
| 设备型号 | `adb shell getprop ro.product.model` |
| Android 版本 | `adb shell getprop ro.build.version.release` |
| 屏幕分辨率 | `adb shell wm size` |

### 应用管理

| 功能 | 命令 |
|------|------|
| 安装 APK | `adb install app.apk` |
| 覆盖安装 | `adb install -r app.apk` |
| 卸载应用 | `adb uninstall <包名>` |
| 列出第三方包 | `adb shell pm list packages -3` |
| 启动应用 | `adb shell am start -n <包名>/<Activity>` |
| 强制停止 | `adb shell am force-stop <包名>` |
| 清除数据 | `adb shell pm clear <包名>` |
| 启动时间 | `adb shell am start -W <包名>/<Activity>` |

### 文件操作

| 功能 | 命令 |
|------|------|
| 推送文件 | `adb push <本地路径> <设备路径>` |
| 拉取文件 | `adb pull <设备路径> <本地路径>` |
| 内部存储 | `/sdcard/` 或 `/storage/emulated/0/` |

### 日志

| 功能 | 命令 |
|------|------|
| 实时日志 | `adb logcat` |
| 清除日志 | `adb logcat -c` |
| 带时间戳 | `adb logcat -v time` |
| 只看错误 | `adb logcat *:E` |
| 按 TAG 过滤 | `adb logcat -s TAG:LEVEL` |
| 关键字过滤 | `adb logcat \| grep "keyword"` |
| 保存到文件 | `adb logcat > log.txt` |

### 截屏与录屏

| 功能 | 命令 |
|------|------|
| 截屏 | `adb exec-out screencap -p > shot.png` |
| 录屏 | `adb shell screenrecord /sdcard/demo.mp4` |
| 录屏限时 | `adb shell screenrecord --time-limit 30 /sdcard/demo.mp4` |

### 输入操作

| 功能 | 命令 |
|------|------|
| 点击 | `adb shell input tap <x> <y>` |
| 滑动 | `adb shell input swipe <x1> <y1> <x2> <y2>` |
| 返回键 | `adb shell input keyevent 4` |
| Home 键 | `adb shell input keyevent 3` |
| 输入文本 | `adb shell input text "text"` |

### 性能监控

| 功能 | 命令 |
|------|------|
| CPU 使用 | `adb shell top -n 1` |
| 内存详情 | `adb shell dumpsys meminfo <包名>` |
| 帧率信息 | `adb shell dumpsys gfxinfo <包名>` |
| 电池信息 | `adb shell dumpsys battery` |
| 网络信息 | `adb shell dumpsys connectivity` |

---

## 附录：常见问题排查

**Q: `adb devices` 显示 unauthorized**
A: 在手机弹出的"允许 USB 调试"对话框中点击"允许"。如未弹出，尝试：
```bash
adb kill-server
adb start-server
```
然后重新连接 USB 线。

**Q: `adb devices` 无设备显示**
A: 检查以下项目：
1. USB 线是否支持数据传输（非仅充电线）
2. 手机是否开启了 USB 调试
3. 是否安装了对应手机品牌的 USB 驱动
4. 尝试更换 USB 端口或数据线

**Q: `adb push` 报错 Permission denied**
A: 推送的目标目录可能需要 root 权限。尝试推送到 `/sdcard/` 目录，或使用 `adb root`（仅限 userdebug/eng 版本）。

**Q: `adb install` 报错 INSTALL_FAILED_ALREADY_EXISTS**
A: 使用覆盖安装：`adb install -r app.apk`，或先卸载再安装。

**Q: logcat 输出乱码或无输出**
A: 尝试以下方案：
```bash
adb kill-server
adb start-server
adb logcat -c
adb logcat
```

---

> **总结：** ADB 是 App 测试工程师最常用的工具之一。建议在日常测试中多加练习这些命令，将常用的命令组合编写为脚本，可以大幅提升测试效率。特别是在自动化测试、性能测试和问题复现场景中，ADB 命令的熟练使用是不可或缺的技能。
