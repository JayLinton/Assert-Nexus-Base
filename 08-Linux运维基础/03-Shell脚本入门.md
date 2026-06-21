# Shell 脚本入门

## 一、Shell 脚本基础

Shell 脚本是将一系列 Linux 命令写入文件，通过解释器逐行执行的程序。对于测试工程师来说，Shell 脚本是自动化测试、环境部署、日志管理的必备技能。

### 1.1 第一个 Shell 脚本

```bash
#!/bin/bash
# 这是一个简单的 Shell 脚本
echo "Hello, $(whoami)! 当前时间: $(date '+%Y-%m-%d %H:%M:%S')"
```

保存为 `hello.sh`，执行方式：

```bash
# 方式一：赋予执行权限后运行
chmod +x hello.sh
./hello.sh

# 方式二：使用 bash 直接执行
bash hello.sh

# 方式三：使用 source 执行（在当前 Shell 进程中运行）
source hello.sh
```

输出示例：

```
Hello, tester! 当前时间: 2026-06-18 14:30:00
```

> **说明：** `#!/bin/bash` 称为 Shebang，告诉系统用哪个解释器执行此脚本。`source` 执行与 `./` 执行的区别在于：`source` 在当前进程运行，变量会保留；`./` 会启动子进程，脚本结束后变量消失。

### 1.2 脚本的调试

```bash
# 开启调试模式，打印每一行执行的命令
bash -x script.sh

# 也可以在脚本内部开启/关闭调试
set -x    # 开启调试
# ...代码...
set +x    # 关闭调试
```

---

## 二、变量

### 2.1 变量定义与使用

```bash
#!/bin/bash
# 变量定义（等号两边不能有空格！）
NAME="test-server"
PORT=8080
IS_ACTIVE=true

# 使用变量
echo "服务名称: $NAME"
echo "端口号: ${PORT}"       # 花括号明确变量边界
echo "状态: $IS_ACTIVE"
```

输出：

```
服务名称: test-server
端口号: 8080
状态: true
```

### 2.2 变量的类型

```bash
#!/bin/bash
# 字符串（默认都是字符串）
STR="hello world"

# 整数运算
NUM1=10
NUM2=3
echo "加法: $(( NUM1 + NUM2 ))"      # 13
echo "乘法: $(( NUM1 * NUM2 ))"      # 30
echo "取余: $(( NUM1 % NUM2 ))"      # 1

# 也可以用 let 命令
let RESULT=NUM1+NUM2
echo "let 计算: $RESULT"              # 13
```

### 2.3 特殊变量

```bash
#!/bin/bash
echo "脚本名称: $0"
echo "第一个参数: $1"
echo "第二个参数: $2"
echo "所有参数: $@"
echo "参数个数: $#"
echo "上一个命令的返回值: $?"
echo "当前进程 PID: $$"
```

运行 `bash test.sh hello world`，输出：

```
脚本名称: test.sh
第一个参数: hello
第二个参数: world
所有参数: hello world
参数个数: 2
上一个命令的返回值: 0
当前进程 PID: 12345
```

### 2.4 命令替换与字符串操作

```bash
#!/bin/bash
# 命令替换：将命令输出赋给变量
TODAY=$(date '+%Y%m%d')
HOSTNAME=$(hostname)
FILE_COUNT=$(ls /tmp | wc -l)

echo "今天: $TODAY"
echo "主机: $HOSTNAME"
echo "/tmp 下文件数: $FILE_COUNT"

# 字符串长度
STR="hello"
echo "长度: ${#STR}"          # 5

# 字符串截取
echo "截取: ${STR:0:3}"       # hel

# 变量默认值
echo "${UNDEFINED_VAR:-默认值}"    # 如果变量未定义，使用默认值
```

---

## 三、条件判断

### 3.1 if 语句

```bash
#!/bin/bash
AGE=25

if [ $AGE -ge 18 ]; then
    echo "成年人"
elif [ $AGE -ge 12 ]; then
    echo "青少年"
else
    echo "儿童"
fi
```

输出：`成年人`

### 3.2 比较运算符

```bash
# 数值比较（在 [ ] 中使用）
# -eq  等于        -ne  不等于
# -gt  大于        -lt  小于
# -ge  大于等于    -le  小于等于

if [ 10 -gt 5 ]; then echo "10 > 5"; fi

# 字符串比较
STR="hello"
if [ "$STR" = "hello" ]; then echo "字符串相等"; fi
if [ -z "$STR" ]; then echo "字符串为空"; fi       # -z 判断是否为空
if [ -n "$STR" ]; then echo "字符串非空"; fi       # -n 判断是否非空

# 文件测试（测试工程师常用）
FILE="/etc/passwd"
if [ -f "$FILE" ]; then echo "文件存在"; fi         # -f 普通文件
if [ -d "/tmp" ]; then echo "目录存在"; fi          # -d 目录
if [ -r "$FILE" ]; then echo "文件可读"; fi         # -r 可读
if [ -w "$FILE" ]; then echo "文件可写"; fi         # -w 可写
if [ -x "/bin/ls" ]; then echo "文件可执行"; fi     # -x 可执行
if [ -s "$FILE" ]; then echo "文件非空"; fi         # -s 文件大小 > 0
```

### 3.3 逻辑运算

```bash
#!/bin/bash
PORT=8080

# && 与、|| 或
if [ $PORT -ge 80 ] && [ $PORT -le 1024 ]; then
    echo "特权端口范围"
fi

# 使用 -a（与）、-o（或）
if [ $PORT -ge 80 -a $PORT -le 65535 ]; then
    echo "合法端口"
fi

# [[ ]] 推荐写法，支持正则
STR="error_2024.log"
if [[ $STR =~ ^error.*\.log$ ]]; then
    echo "这是一个错误日志文件"
fi
```

### 3.4 case 语句

```bash
#!/bin/bash
ENV=$1

case "$ENV" in
    "dev")
        echo "环境: 开发环境"
        DB_HOST="192.168.1.100"
        ;;
    "test")
        echo "环境: 测试环境"
        DB_HOST="192.168.1.200"
        ;;
    "prod")
        echo "环境: 生产环境"
        DB_HOST="10.0.0.100"
        ;;
    *)
        echo "未知环境: $ENV"
        exit 1
        ;;
esac

echo "数据库地址: $DB_HOST"
```

运行 `bash env.sh test`，输出：

```
环境: 测试环境
数据库地址: 192.168.1.200
```

---

## 四、循环

### 4.1 for 循环

```bash
#!/bin/bash
# 基础 for 循环
for SERVER in web01 web02 web03; do
    echo "检查服务器: $SERVER"
done

# C 风格 for 循环
for ((i=1; i<=5; i++)); do
    echo "第 $i 次测试"
done

# 遍历文件
for FILE in /var/log/*.log; do
    if [ -f "$FILE" ]; then
        SIZE=$(du -sh "$FILE" | awk '{print $1}')
        echo "$FILE -> $SIZE"
    fi
done

# 遍历命令输出
for PID in $(ps -ef | grep java | grep -v grep | awk '{print $2}'); do
    echo "Java 进程 PID: $PID"
done
```

### 4.2 while 循环

```bash
#!/bin/bash
# 基础 while 循环
COUNT=1
while [ $COUNT -le 5 ]; do
    echo "循环次数: $COUNT"
    let COUNT++
done

# 读取文件逐行处理
while IFS= read -r LINE; do
    echo "读取: $LINE"
done < /etc/hosts

# 无限循环（常用于持续监控）
# while true; do
#     echo "$(date '+%H:%M:%S') - 服务运行中..."
#     sleep 10
# done
```

### 4.3 实用循环示例：批量 ping 检测

```bash
#!/bin/bash
# 批量检测服务器是否可达
SERVERS=("192.168.1.1" "192.168.1.2" "192.168.1.3" "10.0.0.1")

echo "==========================================="
echo " 服务器连通性检测 $(date '+%Y-%m-%d %H:%M')"
echo "==========================================="

for IP in "${SERVERS[@]}"; do
    if ping -c 1 -W 2 "$IP" &>/dev/null; then
        echo "[OK]   $IP 可达"
    else
        echo "[FAIL] $IP 不可达"
    fi
done
```

输出示例：

```
===========================================
 服务器连通性检测 2026-06-18 14:30
===========================================
[OK]   192.168.1.1 可达
[OK]   192.168.1.2 可达
[FAIL] 192.168.1.3 不可达
[OK]   10.0.0.1 可达
```

---

## 五、函数

### 5.1 函数定义与调用

```bash
#!/bin/bash
# 函数定义（推荐带 function 关键字，更清晰）
function log_info() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [INFO] $1"
}

function log_error() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [ERROR] $1" >&2
}

function check_service() {
    local SERVICE_NAME=$1    # local 声明局部变量
    local STATUS

    if systemctl is-active "$SERVICE_NAME" &>/dev/null; then
        STATUS="运行中"
    else
        STATUS="已停止"
    fi

    echo "$STATUS"
}

# 调用函数
log_info "脚本开始执行"
log_info "检查 nginx 状态: $(check_service nginx)"
log_error "连接数据库失败"
```

输出：

```
[2026-06-18 14:30:00] [INFO] 脚本开始执行
[2026-06-18 14:30:00] [INFO] 检查 nginx 状态: 运行中
[2026-06-18 14:30:00] [ERROR] 连接数据库失败
```

### 5.2 函数返回值

```bash
#!/bin/bash
# 返回状态码（0 成功，非 0 失败）
function is_port_used() {
    local PORT=$1
    if ss -tlnp | grep -q ":${PORT} "; then
        return 0    # 端口被占用
    else
        return 1    # 端口空闲
    fi
}

# 返回字符串（通过 echo 输出）
function get_free_port() {
    local PORT=8080
    while [ $PORT -le 9000 ]; do
        if ! ss -tlnp | grep -q ":${PORT} "; then
            echo $PORT
            return 0
        fi
        let PORT++
    done
    return 1
}

# 使用示例
if is_port_used 8080; then
    echo "端口 8080 已被占用"
    FREE_PORT=$(get_free_port)
    echo "可用端口: $FREE_PORT"
else
    echo "端口 8080 空闲"
fi
```

---

## 六、参数传递

### 6.1 位置参数

```bash
#!/bin/bash
# 接收参数并校验
SCRIPT_NAME=$0
ENV=$1
VERSION=$2

if [ $# -lt 2 ]; then
    echo "用法: $SCRIPT_NAME <环境> <版本>"
    echo "示例: $SCRIPT_NAME test v1.2.3"
    exit 1
fi

echo "部署环境: $ENV"
echo "版本号: $VERSION"
```

### 6.2 getopts 解析选项参数

```bash
#!/bin/bash
# 支持 -e test -v 1.0.0 -f 这样的选项风格
ENV=""
VERSION=""
FORCE=false

while getopts "e:v:f" opt; do
    case $opt in
        e) ENV="$OPTARG" ;;
        v) VERSION="$OPTARG" ;;
        f) FORCE=true ;;
        *) echo "未知选项: -$opt"; exit 1 ;;
    esac
done

echo "环境: $ENV"
echo "版本: $VERSION"
echo "强制部署: $FORCE"
```

运行示例：

```bash
bash deploy.sh -e test -v 1.0.0 -f
# 输出:
# 环境: test
# 版本: 1.0.0
# 强制部署: true
```

---

## 七、实战场景

### 7.1 自动化部署脚本

```bash
#!/bin/bash
# deploy.sh - 应用自动化部署脚本
# 用法: bash deploy.sh -e test -v 1.0.0

set -euo pipefail    # e:出错即停  u:未定义变量报错  o pipefail:管道错误即停

# ============ 配置区 ============
APP_NAME="myapp"
DEPLOY_DIR="/opt/apps"
BACKUP_DIR="/opt/backup"
LOG_FILE="/var/log/deploy_$(date '+%Y%m%d_%H%M%S').log"
# ================================

# 日志函数
function log() {
    local LEVEL=$1
    shift
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$LEVEL] $*" | tee -a "$LOG_FILE"
}

# 参数解析
ENV=""
VERSION=""
FORCE=false

while getopts "e:v:f" opt; do
    case $opt in
        e) ENV="$OPTARG" ;;
        v) VERSION="$OPTARG" ;;
        f) FORCE=true ;;
        *) echo "用法: $0 -e <环境> -v <版本> [-f]"; exit 1 ;;
    esac
done

if [ -z "$ENV" ] || [ -z "$VERSION" ]; then
    echo "错误: 环境和版本号不能为空"
    echo "用法: $0 -e <env> -v <version> [-f]"
    exit 1
fi

log "INFO" "========== 部署开始 =========="
log "INFO" "应用: $APP_NAME | 环境: $ENV | 版本: $VERSION"

# 步骤 1: 检查前置条件
log "INFO" "检查前置条件..."
for CMD in java docker curl; do
    if ! command -v "$CMD" &>/dev/null; then
        log "ERROR" "缺少依赖: $CMD"
        exit 1
    fi
done
log "INFO" "前置条件检查通过"

# 步骤 2: 备份旧版本
APP_PATH="$DEPLOY_DIR/$APP_NAME"
if [ -d "$APP_PATH" ]; then
    BACKUP_NAME="${APP_NAME}_$(date '+%Y%m%d%H%M%S').tar.gz"
    log "INFO" "备份旧版本到 $BACKUP_DIR/$BACKUP_NAME"
    mkdir -p "$BACKUP_DIR"
    tar -czf "$BACKUP_DIR/$BACKUP_NAME" -C "$DEPLOY_DIR" "$APP_NAME"
    log "INFO" "备份完成"
else
    log "INFO" "首次部署，跳过备份"
fi

# 步骤 3: 下载新版本（模拟）
log "INFO" "下载版本 $VERSION ..."
# wget -q "https://repo.example.com/${APP_NAME}-${VERSION}.tar.gz" -O /tmp/app.tar.gz
mkdir -p "$APP_PATH"
echo "$VERSION" > "$APP_PATH/version.txt"
log "INFO" "下载完成"

# 步骤 4: 重启服务
log "INFO" "重启服务..."
# systemctl restart $APP_NAME
sleep 2
log "INFO" "服务重启完成"

# 步骤 5: 健康检查
log "INFO" "执行健康检查..."
RETRY=0
MAX_RETRY=5
while [ $RETRY -lt $MAX_RETRY ]; do
    # curl -sf http://localhost:8080/health
    if true; then    # 模拟健康检查成功
        log "INFO" "健康检查通过"
        break
    fi
    let RETRY++
    log "WARN" "健康检查失败，重试 $RETRY/$MAX_RETRY"
    sleep 3
done

if [ $RETRY -eq $MAX_RETRY ]; then
    log "ERROR" "健康检查失败，准备回滚..."
    # 回滚逻辑...
    exit 1
fi

log "INFO" "========== 部署成功 =========="
log "INFO" "版本 $VERSION 已部署到 $ENV 环境"
```

### 7.2 日志清理脚本

```bash
#!/bin/bash
# cleanup_logs.sh - 清理过期日志文件
# 用法: bash cleanup_logs.sh [保留天数，默认7天]

set -euo pipefail

RETENTION_DAYS=${1:-7}
LOG_DIRS=("/var/log/app" "/opt/logs" "/tmp/test-reports")
TOTAL_FREED=0

echo "=========================================="
echo " 日志清理工具"
echo " 保留天数: $RETENTION_DAYS 天"
echo " 扫描目录: ${LOG_DIRS[*]}"
echo "=========================================="

for DIR in "${LOG_DIRS[@]}"; do
    if [ ! -d "$DIR" ]; then
        echo "[跳过] 目录不存在: $DIR"
        continue
    fi

    echo ""
    echo "--- 处理目录: $DIR ---"

    # 查找并统计过期文件
    FILE_COUNT=0
    FREED_SIZE=0

    while IFS= read -r FILE; do
        if [ -n "$FILE" ]; then
            SIZE=$(stat -c%s "$FILE" 2>/dev/null || echo 0)
            FREED_SIZE=$((FREED_SIZE + SIZE))
            rm -f "$FILE"
            let FILE_COUNT++
            echo "  删除: $(basename "$FILE") ($(numfmt --to=iec $SIZE))"
        fi
    done < <(find "$DIR" -type f \( -name "*.log" -o -name "*.log.*" -o -name "*.tmp" \) -mtime +$RETENTION_DAYS 2>/dev/null)

    if [ $FILE_COUNT -eq 0 ]; then
        echo "  没有找到过期文件"
    else
        echo "  共清理 $FILE_COUNT 个文件，释放 $(numfmt --to=iec $FREED_SIZE)"
        TOTAL_FREED=$((TOTAL_FREED + FREED_SIZE))
    fi
done

echo ""
echo "=========================================="
echo " 清理完成，共释放空间: $(numfmt --to=iec $TOTAL_FREED)"
echo "=========================================="
```

输出示例：

```
==========================================
 日志清理工具
 保留天数: 7 天
 扫描目录: /var/log/app /opt/logs /tmp/test-reports
==========================================

--- 处理目录: /var/log/app ---
  删除: app_20260601.log (12M)
  删除: app_20260602.log.gz (3.5M)
  共清理 2 个文件，释放 16M

--- 处理目录: /opt/logs ---
  没有找到过期文件

--- 处理目录: /tmp/test-reports ---
  删除: report_20260609.html (856K)
  共清理 1 个文件，释放 856K

==========================================
 清理完成，共释放空间: 17M
==========================================
```

### 7.3 批量执行测试脚本

```bash
#!/bin/bash
# run_tests.sh - 批量执行测试用例并生成报告
# 用法: bash run_tests.sh -d <测试目录> -t <测试类型> [-p 并行数]

set -uo pipefail    # 不用 -e，因为测试可能失败，但脚本要继续

# ============ 配置 ============
TEST_DIR=""
TEST_TYPE="all"
PARALLEL=1
REPORT_DIR="/tmp/test-reports/$(date '+%Y%m%d_%H%M%S')"
RESULTS_FILE="$REPORT_DIR/results.csv"
PASS_COUNT=0
FAIL_COUNT=0
SKIP_COUNT=0
START_TIME=$(date +%s)
# ==============================

# 参数解析
while getopts "d:t:p:" opt; do
    case $opt in
        d) TEST_DIR="$OPTARG" ;;
        t) TEST_TYPE="$OPTARG" ;;
        p) PARALLEL="$OPTARG" ;;
        *) echo "用法: $0 -d <测试目录> -t <类型> [-p 并行数]"; exit 1 ;;
    esac
done

if [ -z "$TEST_DIR" ] || [ ! -d "$TEST_DIR" ]; then
    echo "错误: 测试目录不存在或未指定"
    exit 1
fi

# 初始化报告
mkdir -p "$REPORT_DIR"
echo "用例,状态,耗时(秒),备注" > "$RESULTS_FILE"

echo "============================================"
echo " 测试执行器"
echo " 测试目录: $TEST_DIR"
echo " 测试类型: $TEST_TYPE"
echo " 并行数: $PARALLEL"
echo " 报告目录: $REPORT_DIR"
echo "============================================"

# 执行单个测试用例
function run_test() {
    local TEST_FILE=$1
    local TEST_NAME=$(basename "$TEST_FILE" .sh)
    local RESULT="PASS"
    local NOTE=""
    local TEST_START=$(date +%s)

    echo "[执行] $TEST_NAME ..."

    # 执行测试，捕获输出和退出码
    local OUTPUT
    OUTPUT=$(bash "$TEST_FILE" 2>&1)
    local EXIT_CODE=$?

    local TEST_END=$(date +%s)
    local DURATION=$((TEST_END - TEST_START))

    if [ $EXIT_CODE -eq 0 ]; then
        RESULT="PASS"
        let PASS_COUNT++
        echo "  [PASS] $TEST_NAME (${DURATION}s)"
    elif [ $EXIT_CODE -eq 77 ]; then
        RESULT="SKIP"
        NOTE="前置条件不满足"
        let SKIP_COUNT++
        echo "  [SKIP] $TEST_NAME - $NOTE"
    else
        RESULT="FAIL"
        NOTE="退出码: $EXIT_CODE"
        let FAIL_COUNT++
        echo "  [FAIL] $TEST_NAME (${DURATION}s) 退出码: $EXIT_CODE"
        # 将失败用例的输出保存到单独文件
        echo "$OUTPUT" > "$REPORT_DIR/${TEST_NAME}_failure.log"
    fi

    # 记录结果
    echo "$TEST_NAME,$RESULT,$DURATION,$NOTE" >> "$RESULTS_FILE"
}

# 查找并执行测试
TEST_FILES=()
while IFS= read -r FILE; do
    TEST_FILES+=("$FILE")
done < <(find "$TEST_DIR" -name "test_*.sh" -type f | sort)

TOTAL=${#TEST_FILES[@]}
echo "共发现 $TOTAL 个测试用例"
echo ""

CURRENT=0
for TEST_FILE in "${TEST_FILES[@]}"; do
    let CURRENT++
    echo "[$CURRENT/$TOTAL]"
    run_test "$TEST_FILE"
done

# 生成汇总
END_TIME=$(date +%s)
TOTAL_DURATION=$((END_TIME - START_TIME))

echo ""
echo "============================================"
echo " 测试结果汇总"
echo "============================================"
echo " 总用例数: $TOTAL"
echo " 通过: $PASS_COUNT"
echo " 失败: $FAIL_COUNT"
echo " 跳过: $SKIP_COUNT"
echo " 总耗时: ${TOTAL_DURATION}秒"
echo " 通过率: $(( PASS_COUNT * 100 / (TOTAL > 0 ? TOTAL : 1) ))%"
echo " 详细报告: $RESULTS_FILE"
echo "============================================"

# 根据结果设置退出码
if [ $FAIL_COUNT -gt 0 ]; then
    exit 1
fi
```

### 7.4 crontab 定时任务

#### 7.4.1 crontab 基本语法

```
# 分  时  日  月  周    命令
# *   *   *   *   *     command
# 0-59 0-23 1-31 1-12 0-7 (0和7都是周日)
```

常用示例：

```bash
# 编辑定时任务
crontab -e

# 查看当前定时任务
crontab -l
```

#### 7.4.2 常用定时任务配置

```bash
# 每天凌晨 2 点清理日志
0 2 * * * /opt/scripts/cleanup_logs.sh 7 >> /var/log/cleanup.log 2>&1

# 每小时执行一次健康检查
0 * * * * /opt/scripts/health_check.sh >> /var/log/health.log 2>&1

# 每周一到周五早上 9 点运行测试
0 9 * * 1-5 /opt/scripts/run_tests.sh -d /opt/tests -t regression >> /var/log/test.log 2>&1

# 每 5 分钟检查一次服务状态
*/5 * * * * /opt/scripts/check_service.sh

# 每月 1 号凌晨 3 点备份数据库
0 3 1 * * /opt/scripts/backup_db.sh >> /var/log/backup.log 2>&1

# 每天 18:00 发送测试报告
0 18 * * * /opt/scripts/send_report.sh
```

#### 7.4.3 定时任务管理脚本

```bash
#!/bin/bash
# manage_cron.sh - 定时任务管理工具

ACTION=$1

function show_cron() {
    echo "当前定时任务:"
    echo "-------------------------------------------"
    crontab -l 2>/dev/null || echo "(无定时任务)"
    echo "-------------------------------------------"
}

function add_cron() {
    local CRON_EXPR=$1
    local COMMAND=$2
    local COMMENT=$3

    # 先检查是否已存在
    if crontab -l 2>/dev/null | grep -q "$COMMAND"; then
        echo "任务已存在: $COMMAND"
        return 1
    fi

    # 追加新任务
    (crontab -l 2>/dev/null; echo "# $COMMENT"; echo "$CRON_EXPR $COMMAND") | crontab -
    echo "已添加: $CRON_EXPR $COMMAND"
}

function remove_cron() {
    local PATTERN=$1
    crontab -l 2>/dev/null | grep -v "$PATTERN" | crontab -
    echo "已移除匹配 '$PATTERN' 的任务"
}

case "$ACTION" in
    list)
        show_cron
        ;;
    add)
        add_cron "$2" "$3" "$4"
        ;;
    remove)
        remove_cron "$2"
        ;;
    *)
        echo "用法: $0 {list|add|remove}"
        echo "  list                 - 查看当前任务"
        echo "  add <cron> <cmd> <注释> - 添加任务"
        echo "  remove <关键字>       - 移除任务"
        echo ""
        echo "示例:"
        echo "  $0 add '0 2 * * *' '/opt/scripts/cleanup.sh' '日志清理'"
        echo "  $0 remove 'cleanup'"
        ;;
esac
```

#### 7.4.4 定时执行测试的完整方案

```bash
#!/bin/bash
# scheduled_test.sh - 定时测试执行器（配合 crontab 使用）
# crontab: 0 9 * * 1-5 /opt/scripts/scheduled_test.sh

set -euo pipefail

TEST_ENV="test"
REPORT_DIR="/opt/reports"
ALERT_EMAIL="tester@example.com"
TEST_SCRIPT="/opt/scripts/run_tests.sh"

TIMESTAMP=$(date '+%Y%m%d_%H%M%S')
LOG_FILE="/var/log/scheduled_test_${TIMESTAMP}.log"
REPORT_FILE="$REPORT_DIR/report_${TIMESTAMP}.html"

exec > >(tee -a "$LOG_FILE") 2>&1

echo "============================================"
echo " 定时测试执行 - $(date '+%Y-%m-%d %H:%M:%S')"
echo "============================================"

# 执行测试
set +e
bash "$TEST_SCRIPT" -d /opt/tests -t regression > "$REPORT_FILE"
TEST_RESULT=$?
set -e

# 根据结果发送通知
if [ $TEST_RESULT -eq 0 ]; then
    STATUS="通过"
    echo "所有测试通过"
else
    STATUS="失败"
    echo "存在失败的测试用例"

    # 发送告警邮件（需要配置 mailx）
    # echo "定时测试执行失败，请查看详情: $REPORT_FILE" | \
    #     mail -s "[告警] 自动化测试失败 - $(date '+%Y-%m-%d')" "$ALERT_EMAIL"
fi

# 清理 30 天前的旧报告
find "$REPORT_DIR" -name "report_*.html" -mtime +30 -delete
find /var/log -name "scheduled_test_*.log" -mtime +30 -delete

echo "============================================"
echo " 执行完毕 - 状态: $STATUS"
echo " 日志: $LOG_FILE"
echo " 报告: $REPORT_FILE"
echo "============================================"
```

配合 crontab 使用：

```bash
# 工作日每天早上 9 点执行回归测试
0 9 * * 1-5 /opt/scripts/scheduled_test.sh

# 每天凌晨 1 点执行全量测试
0 1 * * * TEST_ENV=test /opt/scripts/scheduled_test.sh
```

---

## 八、常用技巧速查

### 8.1 管道与重定向

```bash
# 标准输出重定向
echo "hello" > file.txt      # 覆盖写入
echo "world" >> file.txt     # 追加写入

# 错误重定向
command 2> error.log          # 错误输出到文件
command &> all.log            # 所有输出到文件
command 2>/dev/null           # 丢弃错误输出

# 管道组合
ps aux | grep nginx | grep -v grep | awk '{print $2}'
cat access.log | grep "ERROR" | sort | uniq -c | sort -rn | head -10
```

### 8.2 实用单行命令

```bash
# 批量替换文件内容
sed -i 's/old_value/new_value/g' config/*.yml

# 统计代码行数
find . -name "*.java" | xargs wc -l | sort -rn | head -10

# 批量重命名文件
for f in *.txt; do mv "$f" "${f%.txt}.md"; done

# 查找大文件
find / -type f -size +100M 2>/dev/null | head -20

# 监控日志实时输出
tail -f /var/log/app.log | grep --line-buffered "ERROR"

# JSON 处理（需要 jq）
echo '{"name":"test","age":25}' | jq '.name'
curl -s https://api.example.com/data | jq '.items[] | .id'
```

### 8.3 脚本编写的最佳实践

```bash
#!/bin/bash
# 1. 始终以 set -euo pipefail 开头（严格模式）
set -euo pipefail

# 2. 使用 shellcheck 检查脚本语法
#    安装: apt install shellcheck / yum install shellcheck
#    使用: shellcheck myscript.sh

# 3. 变量使用双引号防止空格问题
FILE="my file.txt"
cat "$FILE"           # 正确
# cat $FILE           # 错误，会被拆成两个参数

# 4. 使用 local 声明函数内变量
function my_func() {
    local result="value"
    echo "$result"
}

# 5. 使用 mktemp 创建临时文件
TMPFILE=$(mktemp)
trap "rm -f $TMPFILE" EXIT    # 脚本退出时自动清理

# 6. 复杂逻辑优先用 Python/Go，Shell 适合胶水层
```

---

## 九、快速参考表

| 场景 | 命令/写法 |
|------|-----------|
| 判断文件是否存在 | `[ -f "$FILE" ]` |
| 判断目录是否存在 | `[ -d "$DIR" ]` |
| 判断命令是否存在 | `command -v cmd` |
| 字符串比较 | `[ "$a" = "$b" ]` |
| 数值比较 | `[ $a -gt $b ]` |
| 正则匹配 | `[[ $str =~ ^pattern$ ]]` |
| 命令替换 | `$(command)` 或 `` `command` `` |
| 数组定义 | `ARR=(a b c)` |
| 数组遍历 | `for i in "${ARR[@]}"` |
| 退出脚本 | `exit 0` 成功 / `exit 1` 失败 |
| 捕获退出信号 | `trap 'cleanup' EXIT` |
| 读取用户输入 | `read -p "请输入: " VAR` |
