# App专项测试

## 目录

- [1. 性能测试](#1-性能测试)
  - [1.1 CPU测试](#11-cpu测试)
  - [1.2 内存测试](#12-内存测试)
  - [1.3 流量测试](#13-流量测试)
  - [1.4 电量测试](#14-电量测试)
  - [1.5 FPS测试](#15-fps测试)
  - [1.6 启动时间测试](#16-启动时间测试)
- [2. 稳定性测试](#2-稳定性测试)
  - [2.1 Monkey测试](#21-monkey测试)
  - [2.2 MonkeyRunner测试](#22-monkeyrunner测试)
- [3. 弱网测试](#3-弱网测试)
  - [3.1 Charles模拟弱网](#31-charles模拟弱网)
  - [3.2 Fiddler模拟弱网](#32-fiddler模拟弱网)
- [4. 兼容性测试](#4-兼容性测试)
  - [4.1 兼容性测试策略](#41-兼容性测试策略)
  - [4.2 云测试平台](#42-云测试平台)
- [5. 安全测试](#5-安全测试)
  - [5.1 安全测试基础](#51-安全测试基础)
  - [5.2 常用安全测试工具](#52-常用安全测试工具)

---

## 1. 性能测试

App性能测试是评估应用在各种条件下运行表现的关键环节。主要关注CPU、内存、流量、电量、FPS和启动时间等核心指标。

### 1.1 CPU测试

**测试目标**：监控App运行时的CPU占用率，识别CPU密集型操作和潜在的性能瓶颈。

**工具：adb + top命令**

```bash
# 查看设备上指定App的CPU占用
adb shell top -d 1 | grep <package_name>

# 示例：监控微信的CPU占用
adb shell top -d 1 | grep com.tencent.mm

# 获取更详细的CPU信息
adb shell dumpsys cpuinfo | grep <package_name>
```

**工具：Android Studio Profiler**

1. 打开Android Studio，连接设备
2. 点击 `View > Tool Windows > Profiler`
3. 选择要监控的进程
4. 查看CPU实时曲线图

**判断标准**：

| 场景 | CPU占用率 | 评估 |
|------|-----------|------|
| 空闲状态 | < 5% | 正常 |
| 普通操作 | 10%-30% | 正常 |
| 复杂计算 | 30%-60% | 可接受 |
| 持续高负载 | > 80% | 异常，需优化 |

**常见问题**：
- CPU持续高占用：可能存在死循环、频繁GC或后台服务异常
- CPU突然飙升：可能是大量数据处理、图片解码或网络请求

### 1.2 内存测试

**测试目标**：监控App内存使用情况，检测内存泄漏和过度内存消耗。

**工具：adb + dumpsys meminfo**

```bash
# 查看指定App的内存详情
adb shell dumpsys meminfo <package_name>

# 示例
adb shell dumpsys meminfo com.example.myapp

# 持续监控内存变化（每2秒刷新一次）
adb shell "while true; do dumpsys meminfo com.example.myapp | grep 'TOTAL PSS'; sleep 2; done"
```

**输出示例**：
```
                   Pss  Private  Private  SwapPss      Rss
                 Total    Dirty    Clean    Dirty    Total
                ------   ------   ------   ------   ------  
  Native Heap    15240    15200       0        0    16340
  Dalvik Heap     8360     8320       0        0     9280
        Stack       68       68       0        0       68
       ...
    TOTAL PSS    25680    24560      48       0    28640
```

**工具：LeakCanary（开发阶段集成）**

在 `build.gradle` 中添加依赖：
```gradle
dependencies {
    debugImplementation 'com.squareup.leakcanary:leakcanary-android:2.12'
}
```

**判断标准**：

| 指标 | 正常范围 | 说明 |
|------|----------|------|
| 占用内存 | < 200MB | 根据应用类型调整 |
| 内存增长 | 稳定，无持续增长 | 持续增长可能是内存泄漏 |
| Native Heap | 稳定 | 持续增长需排查JNI代码 |
| Dalvik Heap | 稳定 | 持续增长需排查Java对象泄漏 |

**内存泄漏检测流程**：
1. 启动App，执行基本操作
2. 记录初始内存值
3. 重复执行某个操作（如打开/关闭页面）10次
4. 强制GC：`adb shell kill -10 <pid>`
5. 再次记录内存值
6. 对比前后内存差异，如果持续增长则可能存在泄漏

### 1.3 流量测试

**测试目标**：监控App的网络流量消耗，识别异常流量和优化空间。

**工具：adb + netstats**

```bash
# 查看App的网络流量统计
adb shell cat /proc/net/xt_qtaguid/stats | grep <uid>

# 获取App的UID
adb shell dumpsys package <package_name> | grep userId=

# 查看流量汇总（Android 6.0+）
adb shell dumpsys netstats detail | grep <uid>

# 实时监控网络流量
adb shell "cat /proc/net/dev"
```

**工具：Android Studio Network Profiler**

1. 打开Profiler，选择Network标签
2. 实时查看网络请求和数据传输量
3. 分析请求详情（URL、大小、耗时）

**工具：tcpdump抓包分析**

```bash
# 在设备上抓包
adb shell tcpdump -i any -s 0 -w /sdcard/capture.pcap

# 拉取到本地分析
adb pull /sdcard/capture.pcap .

# 用Wireshark打开分析
```

**判断标准**：

| 场景 | 流量消耗 | 评估 |
|------|----------|------|
| 首次启动 | < 5MB | 正常 |
| 日常使用（每小时） | < 10MB | 正常 |
| 图片/视频浏览 | 根据内容大小 | 需有缓存机制 |
| 后台待机（每小时） | < 100KB | 正常 |

**优化建议**：
- 启用数据压缩（GZIP）
- 实现合理的缓存策略
- 使用WebP等高效图片格式
- 减少不必要的轮询请求

### 1.4 电量测试

**测试目标**：评估App对设备电量的消耗，识别耗电异常行为。

**工具：adb + batterystats**

```bash
# 重置电池统计
adb shell dumpsys batterystats --reset

# 执行测试操作后，查看电量统计
adb shell dumpsys batterystats <package_name>

# 查看电量消耗汇总
adb shell dumpsys batterystats --charged

# 使用Battery Historian生成可视化报告
adb bugreport > bugreport.zip
# 上传到 https://bathist.ef.lc/ 分析
```

**工具：Power Monitor（硬件工具）**

使用Monsoon Power Monitor等硬件设备直接测量设备功耗。

**判断标准**：

| 场景 | 电量消耗 | 评估 |
|------|----------|------|
| 前台活跃使用（每小时） | < 5% | 正常 |
| 后台待机（每小时） | < 0.5% | 正常 |
| GPS导航（每小时） | < 15% | 正常 |
| 视频播放（每小时） | < 10% | 正常 |

**常见耗电问题**：
- 频繁唤醒CPU（WakeLock未释放）
- 持续使用GPS定位
- 后台频繁网络请求
- 未优化的动画和计算

### 1.5 FPS测试

**测试目标**：监控App的帧率，确保界面流畅度。

**工具：adb + dumpsys gfxinfo**

```bash
# 重置帧率统计
adb shell dumpsys gfxinfo <package_name> reset

# 执行操作后，获取帧率数据
adb shell dumpsys gfxinfo <package_name>

# 关注"Total frames rendered"和"Janky frames"
```

**输出示例**：
```
Total frames rendered: 1200
Janky frames: 36 (3.00%)
50th percentile: 5ms
90th percentile: 12ms
95th percentile: 16ms
99th percentile: 32ms
```

**工具：adb shell service call SurfaceFlinger**

```bash
# 实时查看帧率
adb shell service call SurfaceFlinger 1013
```

**判断标准**：

| 指标 | 目标值 | 说明 |
|------|--------|------|
| 平均帧率 | >= 55 FPS | 理想60 FPS |
| 卡顿帧比例 | < 5% | Janky frames占比 |
| 90%帧渲染时间 | < 16ms | 60FPS对应16.67ms |
| 99%帧渲染时间 | < 32ms | 避免严重卡顿 |

**优化建议**：
- 避免在主线程执行耗时操作
- 减少布局层级和过度绘制
- 使用硬件加速
- 优化图片加载和解码

### 1.6 启动时间测试

**测试目标**：测量App的冷启动、热启动时间，优化用户首次体验。

**工具：adb + am start**

```bash
# 冷启动测试（先强制停止App）
adb shell am force-stop <package_name>
adb shell am start -W <package_name>/<activity_name>

# 输出示例：
# Status: ok
# LaunchState: COLD
# Activity: com.example.myapp/.MainActivity
# TotalTime: 1250
# WaitTime: 1280

# 热启动测试（按Home键后再次打开）
adb shell input keyevent KEYCODE_HOME
sleep 2
adb shell am start -W <package_name>/<activity_name>
```

**批量测试脚本**：
```bash
#!/bin/bash
# cold_start_test.sh
PACKAGE="com.example.myapp"
ACTIVITY="com.example.myapp.MainActivity"
TOTAL=0
COUNT=10

for i in $(seq 1 $COUNT); do
    adb shell am force-stop $PACKAGE
    sleep 2
    RESULT=$(adb shell am start -W $PACKAGE/$ACTIVITY | grep TotalTime)
    TIME=$(echo $RESULT | grep -oE '[0-9]+')
    echo "第${i}次冷启动: ${TIME}ms"
    TOTAL=$((TOTAL + TIME))
    sleep 3
done

echo "平均冷启动时间: $((TOTAL / COUNT))ms"
```

**判断标准**：

| 启动类型 | 目标时间 | 可接受时间 | 说明 |
|----------|----------|------------|------|
| 冷启动 | < 1s | < 2s | 首次打开应用 |
| 温启动 | < 500ms | < 1s | 进程存在，Activity重建 |
| 热启动 | < 200ms | < 500ms | Activity在栈中 |

**优化建议**：
- 延迟初始化非必要组件
- 使用启动窗口（Splash Screen）优化感知
- 减少Application.onCreate()耗时
- 使用异步加载和懒加载策略

---

## 2. 稳定性测试

稳定性测试通过随机操作和长时间运行来发现App的崩溃和异常。

### 2.1 Monkey测试

Monkey是Android提供的命令行工具，用于生成伪随机用户事件流进行压力测试。

**基本命令**：
```bash
# 基本用法：发送10000个随机事件
adb shell monkey -p <package_name> -v 10000

# 完整参数示例
adb shell monkey \
    -p com.example.myapp \
    --throttle 300 \
    --pct-touch 40 \
    --pct-motion 25 \
    --pct-trackball 15 \
    --pct-nav 10 \
    --pct-majornav 5 \
    --pct-syskeys 5 \
    -s 12345 \
    --ignore-crashes \
    --ignore-timeouts \
    --monitor-native-crashes \
    -v -v -v \
    50000 \
    > monkey_log.txt 2>&1
```

**参数说明**：

| 参数 | 说明 |
|------|------|
| `-p` | 指定测试的包名 |
| `--throttle` | 事件间隔时间（毫秒） |
| `--pct-touch` | 触摸事件百分比 |
| `--pct-motion` | 滑动事件百分比 |
| `--pct-trackball` | 轨迹球事件百分比 |
| `--pct-nav` | 基本导航事件百分比 |
| `--pct-majornav` | 主要导航事件百分比 |
| `--pct-syskeys` | 系统按键事件百分比 |
| `-s` | 随机种子（可复现测试） |
| `--ignore-crashes` | 忽略崩溃继续执行 |
| `--ignore-timeouts` | 忽略超时继续执行 |
| `-v` | 日志详细程度（最多3个） |

**日志分析**：
```bash
# 查找崩溃信息
grep -i "crash\|exception\|ANR" monkey_log.txt

# 查找常见问题
grep -i "error\|fatal\|died" monkey_log.txt
```

**判断标准**：
- 无Crash（崩溃）
- 无ANR（Application Not Responding）
- 无内存泄漏（长时间运行后内存稳定）
- 无功能异常

### 2.2 MonkeyRunner测试

MonkeyRunner是Python API，可以编写更复杂的自动化测试脚本。

**基础脚本**：
```python
# monkeyrunner_test.py
from com.android.monkeyrunner import MonkeyRunner, MonkeyDevice, MonkeyImage

# 连接设备
device = MonkeyRunner.waitForConnection(5, "emulator-5554")

# 安装应用
device.installPackage("app-debug.apk")

# 启动应用
package = "com.example.myapp"
activity = "com.example.myapp.MainActivity"
runComponent = package + "/" + activity
device.startActivity(component=runComponent)

# 等待应用启动
MonkeyRunner.sleep(3)

# 执行触摸操作
device.touch(540, 960, MonkeyDevice.DOWN_AND_UP)
MonkeyRunner.sleep(1)

# 执行滑动操作
device.drag((540, 1500), (540, 500), 0.5, 10)
MonkeyRunner.sleep(1)

# 输入文本
device.type("Hello MonkeyRunner")
MonkeyRunner.sleep(1)

# 按键操作
device.press("KEYCODE_BACK", MonkeyDevice.DOWN_AND_UP)
MonkeyRunner.sleep(1)

# 截图并保存
result = device.takeSnapshot()
result.writeToFile("screenshot.png", "png")

# 对比截图
expected = MonkeyRunner.loadImageFromFile("expected.png")
if result.sameAs(expected, 0.9):
    print("截图匹配通过")
else:
    print("截图匹配失败")

print("测试完成")
```

**执行脚本**：
```bash
monkeyrunner monkeyrunner_test.py
```

**循环压力测试脚本**：
```python
# monkeyrunner_stress.py
from com.android.monkeyrunner import MonkeyRunner, MonkeyDevice
import random

device = MonkeyRunner.waitForConnection(5)
package = "com.example.myapp"

# 启动应用
device.startActivity(component=package + "/.MainActivity")
MonkeyRunner.sleep(3)

# 循环执行随机操作
for i in range(100):
    action = random.choice(["touch", "drag", "press", "type"])
    
    if action == "touch":
        x = random.randint(100, 980)
        y = random.randint(200, 1700)
        device.touch(x, y, MonkeyDevice.DOWN_AND_UP)
    elif action == "drag":
        x1 = random.randint(100, 980)
        y1 = random.randint(200, 800)
        x2 = random.randint(100, 980)
        y2 = random.randint(800, 1700)
        device.drag((x1, y1), (x2, y2), 0.5, 10)
    elif action == "press":
        key = random.choice(["KEYCODE_BACK", "KEYCODE_MENU", "KEYCODE_HOME"])
        device.press(key, MonkeyDevice.DOWN_AND_UP)
        if key == "KEYCODE_HOME":
            MonkeyRunner.sleep(1)
            device.startActivity(component=package + "/.MainActivity")
    elif action == "type":
        device.type("test" + str(random.randint(1, 1000)))
    
    MonkeyRunner.sleep(1)
    print(f"Step {i+1}/100 completed")

print("压力测试完成")
```

---

## 3. 弱网测试

弱网测试模拟用户在网络不稳定环境下的使用体验，确保App在各种网络条件下都能正常工作。

### 3.1 Charles模拟弱网

**安装配置**：

1. 下载安装Charles：https://www.charlesproxy.com/
2. 配置手机代理：
   - 手机和电脑连接同一WiFi
   - 手机WiFi设置代理为电脑IP:8888
3. 安装Charles证书（HTTPS抓包需要）

**弱网模拟设置**：

1. 菜单：`Proxy > Throttle Settings`
2. 勾选 `Enable Throttling`
3. 选择预设或自定义配置

**预设网络参数**：

| 网络类型 | 带宽 | 延迟 | 丢包率 |
|----------|------|------|--------|
| 3G | 780 kbps | 100ms | 1% |
| 4G | 5 Mbps | 50ms | 0.5% |
| 2G (EDGE) | 240 kbps | 300ms | 2% |
| 弱WiFi | 1 Mbps | 200ms | 3% |

**自定义配置**：
```
Bandwidth (带宽): 512 kbps
Utilisation (利用率): 80%
Latency (延迟): 200ms
MTU (最大传输单元): 1500 bytes
Reliability (可靠性): 80%
Stability (稳定性): 90%
Unstable Rate (不稳定速率): 10 kbps
```

**只针对特定域名限速**：
1. 在Throttle Settings中选择 `Only for selected hosts`
2. 添加需要限速的域名

### 3.2 Fiddler模拟弱网

**安装配置**：

1. 下载安装Fiddler：https://www.telerik.com/fiddler
2. 配置手机代理：手机IP:8888
3. 启用HTTPS解密：`Tools > Options > HTTPS > Decrypt HTTPS traffic`

**弱网模拟设置**：

1. 菜单：`Rules > Customize Rules`
2. 打开Fiddler ScriptEditor
3. 修改 `OnBeforeRequest` 函数：

```javascript
// 在OnBeforeRequest函数中添加
if (m_SimulateModem) {
    // 请求延迟（毫秒）
    oSession["request-trickle-delay"] = "300";
    // 响应延迟（毫秒）
    oSession["response-trickle-delay"] = "150";
}
```

4. 菜单：`Rules > Performance > Simulate Modem Speeds` 启用

**自定义弱网参数**：
```javascript
// 更精细的弱网模拟
if (m_SimulateModem) {
    // 根据不同URL设置不同延迟
    if (oSession.uriContains("api/login")) {
        oSession["request-trickle-delay"] = "500";
        oSession["response-trickle-delay"] = "1000";
    } else if (oSession.uriContains("api/upload")) {
        oSession["request-trickle-delay"] = "200";
        oSession["response-trickle-delay"] = "3000";
    } else {
        oSession["request-trickle-delay"] = "100";
        oSession["response-trickle-delay"] = "200";
    }
}
```

**弱网测试场景**：

| 测试场景 | 测试要点 |
|----------|----------|
| 弱网登录 | 超时处理、重试机制、loading提示 |
| 弱网加载列表 | 分页加载、缓存显示、错误提示 |
| 弱网上传图片 | 断点续传、进度提示、失败重试 |
| 弱网切换 | 4G切换WiFi、WiFi断开回落4G |
| 无网恢复 | 断网后恢复网络的数据同步 |

**判断标准**：
- 有明确的loading状态提示
- 超时后有友好的错误提示和重试按钮
- 不出现ANR（无响应）
- 关键操作有重试机制
- 数据不丢失、不重复

---

## 4. 兼容性测试

### 4.1 兼容性测试策略

**测试维度**：

**1. 设备兼容性**

| 维度 | 测试要点 |
|------|----------|
| 屏幕尺寸 | 小屏(5")、中屏(6")、大屏(6.7"+)、折叠屏 |
| 屏幕分辨率 | 720p、1080p、1440p、2K |
| 屏幕密度 | ldpi、mdpi、hdpi、xhdpi、xxhdpi |
| 厂商ROM | MIUI、EMUI、ColorOS、OriginOS、原生Android |

**2. 系统版本兼容性**

```bash
# 查看当前设备Android版本
adb shell getprop ro.build.version.sdk

# 主流测试版本覆盖（截至2024年）
# Android 8.0 (API 26) - 约5%
# Android 9.0 (API 28) - 约8%
# Android 10 (API 29) - 约12%
# Android 11 (API 30) - 约18%
# Android 12 (API 31) - 约22%
# Android 13 (API 33) - 约25%
# Android 14 (API 34) - 约10%
```

**3. 网络兼容性**

| 网络类型 | 测试要点 |
|----------|----------|
| WiFi | 2.4GHz、5GHz |
| 4G/5G | 各运营商 |
| 弱网 | 信号差的环境 |
| 网络切换 | WiFi与移动数据切换 |

**测试用例设计**：
```markdown
## 兼容性测试检查清单

### 安装/启动
- [ ] 各Android版本正常安装
- [ ] 各分辨率正常启动
- [ ] 启动后UI正常显示

### UI适配
- [ ] 文字不截断、不溢出
- [ ] 图片不变形
- [ ] 按钮可正常点击
- [ ] 弹窗居中显示
- [ ] 横竖屏切换正常

### 功能兼容
- [ ] 相机功能正常
- [ ] 定位功能正常
- [ ] 推送通知正常
- [ ] 第三方登录正常
- [ ] 支付功能正常
```

### 4.2 云测试平台

**主流云测试平台**：

| 平台 | 特点 | 网址 |
|------|------|------|
| Firebase Test Lab | Google官方，集成度高 | https://firebase.google.com/docs/test-lab |
| AWS Device Farm | 设备丰富，支持自动化 | https://aws.amazon.com/device-farm/ |
| BrowserStack | 跨平台，支持Web和App | https://www.browserstack.com/ |
| Sauce Labs | 企业级，CI/CD集成好 | https://saucelabs.com/ |
| WeTest | 腾讯出品，国内访问快 | https://wetest.qq.com/ |
| Testin | 国内主流，设备齐全 | https://www.testin.cn/ |

**Firebase Test Lab使用示例**：
```bash
# 安装gcloud CLI后执行

# 基础测试
gcloud firebase test android run \
    --type instrumentation \
    --app app-debug.apk \
    --test app-debug-androidTest.apk \
    --device model=Pixel6,version=33

# 多设备测试
gcloud firebase test android run \
    --type instrumentation \
    --app app-debug.apk \
    --test app-debug-androidTest.apk \
    --device model=Pixel6,version=33 \
    --device model=SamsungGalaxyS21,version=31 \
    --device model=Pixel4,version=29

# Robo测试（自动探索）
gcloud firebase test android run \
    --type robo \
    --app app-debug.apk \
    --device model=Pixel6,version=33
```

---

## 5. 安全测试

### 5.1 安全测试基础

**测试要点**：

**1. 数据存储安全**

```bash
# 检查SharedPreferences是否加密
adb shell run-as <package_name> cat /data/data/<package_name>/shared_prefs/*.xml

# 检查数据库是否加密
adb shell run-as <package_name> sqlite3 /data/data/<package_name>/databases/*.db ".dump"

# 检查本地文件存储
adb shell run-as <package_name> ls -la /data/data/<package_name>/files/
```

**2. 网络通信安全**

```bash
# 使用tcpdump抓包检查是否使用HTTPS
adb shell tcpdump -i any -s 0 -w /sdcard/capture.pcap

# 检查证书固定（Certificate Pinning）
# 使用Charles尝试中间人攻击，如果成功则说明没有证书固定
```

**3. 组件安全**

```bash
# 检查Activity导出情况
adb shell dumpsys package <package_name> | grep -A 5 "Activity Resolver Table"

# 检查不必要的组件导出
aapt dump xmltree app-debug.apk AndroidManifest.xml | grep "exported"

# 测试Intent注入
adb shell am start -n <package_name>/<exported_activity> --es "test" "injection"
```

**4. 权限安全**

```bash
# 查看App申请的权限
adb shell dumpsys package <package_name> | grep "permission"

# 检查运行时权限
adb shell pm list permissions -g <package_name>
```

**安全测试检查清单**：
```markdown
## 移动应用安全测试清单

### 数据存储
- [ ] 敏感数据不以明文存储
- [ ] SharedPreferences敏感数据已加密
- [ ] 数据库敏感字段已加密
- [ ] 日志不包含敏感信息
- [ ] 剪贴板敏感数据及时清除

### 网络通信
- [ ] 全部使用HTTPS
- [ ] 实现证书固定
- [ ] 不在URL中传递敏感参数
- [ ] 请求响应不泄露服务器信息

### 认证授权
- [ ] 密码强度要求
- [ ] 登录失败次数限制
- [ ] Token有效期合理
- [ ] 会话超时处理
- [ ] 敏感操作二次验证

### 代码安全
- [ ] 代码已混淆
- [ ] 无硬编码密钥
- [ ] 无调试代码残留
- [ ] WebView安全配置
```

### 5.2 常用安全测试工具

**1. MobSF (Mobile Security Framework)**

```bash
# 使用Docker安装MobSF
docker pull opensecurity/mobsf
docker run -it -p 8000:8000 opensecurity/mobsf

# 访问 http://localhost:8000
# 上传APK进行自动化安全扫描
```

MobSF能检测：
- 代码漏洞
- 权限滥用
- 硬编码密钥
- 不安全的API调用
- 组件导出风险

**2. APKTool（反编译）**

```bash
# 安装APKTool
# 下载：https://ibotpeaches.github.io/Apktool/

# 反编译APK
apktool d app-debug.apk -o output_dir

# 查看AndroidManifest.xml
cat output_dir/AndroidManifest.xml

# 重新打包
apktool b output_dir -o repackaged.apk
```

**3. drozer（安全测试框架）**

```bash
# 安装drozer
pip install drozer

# 连接设备
adb forward tcp:31415 tcp:31415
drozer console connect

# 列出所有包
run app.package.list

# 查看包信息
run app.package.info -a com.example.myapp

# 检查攻击面
run app.package.attacksurface com.example.myapp

# 查看导出的Activity
run app.activity.info -a com.example.myapp

# 测试SQL注入
run scanner.provider.injection -a com.example.myapp
```

**4. Objection（运行时安全测试）**

```bash
# 安装Objection
pip install objection

# 启动应用并注入Frida
objection -g com.example.myapp explore

# 查看SharedPreferences
android hooking list classes | grep SharedPreferences

# 绕过SSL Pinning
android sslpinning disable

# 监控文件访问
android hooking watch class_method java.io.FileInputStream.read --dump-args
```

**5. QARK（Quick Android Review Kit）**

```bash
# 安装QARK
pip install qark

# 扫描APK
qark --apk app-debug.apk

# 扫描源码
qark --java /path/to/source

# 查看报告
# 报告生成在/qark_report目录
```

---

## 6. 总结与最佳实践

### 6.1 测试流程建议

```
单元测试 → 功能测试 → 专项测试 → 兼容性测试 → 回归测试
    ↓           ↓           ↓            ↓            ↓
  开发阶段    测试阶段    性能优化    发布前验证    上线前确认
```

### 6.2 专项测试优先级

| 优先级 | 测试类型 | 原因 |
|--------|----------|------|
| P0 | 启动时间 | 直接影响用户第一印象 |
| P0 | Crash稳定性 | 影响基本可用性 |
| P1 | 内存/CPU | 影响用户体验和设备续航 |
| P1 | 兼容性 | 影响用户覆盖范围 |
| P2 | 流量/电量 | 影响用户使用成本 |
| P2 | 安全测试 | 保护用户数据和隐私 |

### 6.3 持续集成建议

```yaml
# Jenkins Pipeline示例
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh './gradlew assembleDebug'
            }
        }
        stage('Unit Test') {
            steps {
                sh './gradlew test'
            }
        }
        stage('Performance Test') {
            steps {
                sh 'bash scripts/performance_test.sh'
            }
        }
        stage('Monkey Test') {
            steps {
                sh 'adb shell monkey -p com.example.app -v 10000'
            }
        }
        stage('Security Scan') {
            steps {
                sh 'mobsf --scan app-debug.apk'
            }
        }
    }
}
```

### 6.4 测试报告模板

```markdown
# App专项测试报告

## 测试概要
- 测试版本：v1.2.0
- 测试时间：2024-01-15
- 测试设备：Pixel 6 (Android 13)

## 性能测试结果
| 指标 | 结果 | 标准 | 状态 |
|------|------|------|------|
| 冷启动时间 | 1.2s | < 2s | ✅通过 |
| 内存占用 | 156MB | < 200MB | ✅通过 |
| CPU占用 | 25% | < 30% | ✅通过 |
| FPS | 58 | >= 55 | ✅通过 |

## 稳定性测试结果
- Monkey测试：50000次随机事件，0崩溃
- 长时间运行：24小时无异常

## 兼容性测试结果
- 覆盖设备：10款
- 通过率：100%

## 遗留问题
- 无

## 结论
本次专项测试全部通过，建议发布。
```

---

## 参考资源

- [Android官方性能测试指南](https://developer.android.com/topic/performance)
- [OWASP Mobile Security Testing Guide](https://owasp.org/www-project-mobile-security-testing-guide/)
- [Android Debug Bridge (ADB)文档](https://developer.android.com/studio/command-line/adb)
- [Firebase Test Lab文档](https://firebase.google.com/docs/test-lab)
