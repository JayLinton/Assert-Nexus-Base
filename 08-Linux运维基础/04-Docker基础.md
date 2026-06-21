# Docker基础教程

> 面向测试工程师的Docker实战指南，覆盖日常测试工作中最常用的Docker操作。

---

## 一、Docker概念与原理

### 1.1 什么是Docker

Docker是一个开源的容器化平台，它将应用程序及其依赖打包到一个轻量级、可移植的容器中运行。对于测试工程师来说，Docker最大的价值在于：

- **环境一致性**：开发、测试、生产环境完全相同，消除"我机器上能跑"的问题
- **快速搭建**：几秒钟启动一个MySQL/Redis/应用服务，无需繁琐安装
- **隔离性**：多个测试环境互不干扰，用完即删
- **可复现**：测试环境可以版本化管理，随时还原到某个状态

### 1.2 核心概念

| 概念 | 说明 | 类比 |
|------|------|------|
| **镜像(Image)** | 只读的模板，包含运行应用所需的一切 | 类似于安装光盘/ISO文件 |
| **容器(Container)** | 镜像的运行实例 | 类似于用光盘装好的系统 |
| **Dockerfile** | 构建镜像的脚本文件 | 类似于自动装机脚本 |
| **仓库(Registry)** | 存储和分发镜像的服务 | 类似于应用商店 |

### 1.3 Docker架构简述

```
┌─────────────────────────────────────┐
│           Docker Client             │
│         (docker命令行工具)            │
└──────────────┬──────────────────────┘
               │ REST API
┌──────────────▼──────────────────────┐
│          Docker Daemon              │
│        (dockerd守护进程)             │
│  ┌───────────┐  ┌────────────────┐  │
│  │  镜像管理  │  │   容器运行时    │  │
│  └───────────┘  └────────────────┘  │
└─────────────────────────────────────┘
```

---

## 二、Docker安装

### 2.1 CentOS/RHEL安装

```bash
# 卸载旧版本（如有）
sudo yum remove -y docker docker-client docker-client-latest \
    docker-common docker-latest docker-latest-logrotate \
    docker-logrotate docker-engine

# 安装依赖
sudo yum install -y yum-utils

# 添加Docker官方仓库
sudo yum-config-manager --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

# 安装Docker
sudo yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 启动Docker并设置开机自启
sudo systemctl start docker
sudo systemctl enable docker

# 将当前用户加入docker组（免sudo执行docker命令）
sudo usermod -aG docker $USER
# 注意：需要重新登录才能生效

# 验证安装
docker --version
```

输出示例：
```
Docker version 24.0.7, build afdd53b
```

### 2.2 Ubuntu/Debian安装

```bash
# 更新包索引
sudo apt-get update

# 安装依赖
sudo apt-get install -y ca-certificates curl gnupg

# 添加Docker官方GPG密钥
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 添加仓库
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
    https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 安装Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 启动并设置开机自启
sudo systemctl start docker
sudo systemctl enable docker

# 验证
sudo docker run hello-world
```

输出示例：
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

### 2.3 配置镜像加速器（国内环境必备）

```bash
# 创建或编辑daemon配置文件
sudo tee /etc/docker/daemon.json <<-'EOF'
{
    "registry-mirrors": [
        "https://mirror.ccs.tencentyun.com",
        "https://registry.docker-cn.com"
    ],
    "log-driver": "json-file",
    "log-opts": {
        "max-size": "100m",
        "max-file": "3"
    }
}
EOF

# 重载配置并重启Docker
sudo systemctl daemon-reload
sudo systemctl restart docker

# 验证配置
docker info | grep -A 5 "Registry Mirrors"
```

输出示例：
```
 Registry Mirrors:
  https://mirror.ccs.tencentyun.com/
  https://registry.docker-cn.com/
```

---

## 三、镜像管理

### 3.1 拉取镜像 (pull)

```bash
# 拉取最新版本
docker pull mysql

# 指定版本标签
docker pull mysql:8.0

# 拉取指定仓库的镜像
docker pull redis:7.0-alpine

# 从私有仓库拉取
docker pull registry.example.com/myapp:1.0
```

输出示例：
```
8.0: Pulling from library/mysql
Digest: sha256:abcdef1234567890...
Status: Downloaded newer image for mysql:8.0
docker.io/library/mysql:8.0
```

### 3.2 查看本地镜像

```bash
# 列出本地所有镜像
docker images
```

输出示例：
```
REPOSITORY   TAG            IMAGE ID       CREATED        SIZE
mysql        8.0            3218b38490ce   2 weeks ago    516MB
redis        7.0-alpine     0f12d1d9741f   3 weeks ago    32MB
nginx        latest         605c77e624dd   1 month ago    141MB
```

```bash
# 只显示镜像ID
docker images -q

# 显示包括中间层镜像
docker images -a

# 过滤镜像
docker images --filter "dangling=true"   # 显示悬空镜像
docker images --filter "before=mysql:8.0"
```

### 3.3 构建镜像 (build)

```bash
# 在Dockerfile所在目录构建
docker build -t myapp:1.0 .

# 指定Dockerfile路径
docker build -t myapp:1.0 -f /path/to/Dockerfile .

# 带构建参数
docker build -t myapp:1.0 --build-arg VERSION=1.0 .

# 不使用缓存重新构建
docker build -t myapp:1.0 --no-cache .
```

输出示例：
```
[+] Building 12.5s (8/8) FINISHED
 => [internal] load build definition from Dockerfile          0.0s
 => [internal] load .dockerignore                             0.0s
 => [internal] load metadata for docker.io/library/python:3.9 1.2s
 => [1/4] FROM docker.io/library/python:3.9@sha256:abc...     0.0s
 => [2/4] WORKDIR /app                                        0.1s
 => [3/4] COPY requirements.txt .                             0.0s
 => [4/4] RUN pip install -r requirements.txt                 8.5s
 => exporting to image                                        2.6s
 => => naming to docker.io/library/myapp:1.0                  0.0s
```

### 3.4 镜像导出与导入 (save/load)

当服务器无法访问外网时，可以通过文件传输镜像：

```bash
# 导出镜像为tar文件
docker save -o mysql-8.0.tar mysql:8.0
docker save -o images-bundle.tar mysql:8.0 redis:7.0-alpine nginx:latest

# 查看导出文件
ls -lh mysql-8.0.tar
```

输出示例：
```
-rw------- 1 root root 516M Jun 18 10:30 mysql-8.0.tar
```

```bash
# 在目标机器上导入镜像
docker load -i mysql-8.0.tar
```

输出示例：
```
Loaded image: mysql:8.0
```

```bash
# 验证导入成功
docker images | grep mysql
```

### 3.5 镜像推送 (push)

```bash
# 登录私有仓库
docker login registry.example.com

# 给镜像打标签
docker tag myapp:1.0 registry.example.com/test/myapp:1.0

# 推送镜像
docker push registry.example.com/test/myapp:1.0
```

### 3.6 删除镜像

```bash
# 删除指定镜像
docker rmi mysql:8.0

# 强制删除（有容器使用中）
docker rmi -f mysql:8.0

# 删除所有未使用镜像
docker image prune -a

# 删除悬空镜像（无标签）
docker image prune
```

---

## 四、容器管理

### 4.1 创建与运行容器 (run)

```bash
# 最基本的运行
docker run hello-world

# 后台运行（最常用）
docker run -d --name my-nginx nginx

# 前台运行（调试时使用，Ctrl+C停止）
docker run --rm -it ubuntu:22.04 /bin/bash

# 端口映射：宿主机端口:容器端口
docker run -d --name web -p 8080:80 nginx

# 环境变量
docker run -d --name mysql-test \
    -e MYSQL_ROOT_PASSWORD=123456 \
    -e MYSQL_DATABASE=testdb \
    -p 3306:3306 \
    mysql:8.0

# 挂载数据卷
docker run -d --name mysql-test \
    -e MYSQL_ROOT_PASSWORD=123456 \
    -v /data/mysql:/var/lib/mysql \
    -p 3306:3306 \
    mysql:8.0

# 限制资源
docker run -d --name my-app \
    --memory=512m \
    --cpus=1.5 \
    -p 8080:8080 \
    myapp:1.0

# 设置自动重启策略
docker run -d --name my-app \
    --restart=always \
    -p 8080:8080 \
    myapp:1.0
```

常用`run`参数速查：

| 参数 | 说明 |
|------|------|
| `-d` | 后台运行 |
| `--name` | 容器命名 |
| `-p 宿主机:容器` | 端口映射 |
| `-e KEY=VALUE` | 设置环境变量 |
| `-v 宿主机:容器` | 挂载目录 |
| `-it` | 交互式终端 |
| `--rm` | 停止后自动删除 |
| `--restart` | 重启策略（always/unless-stopped/no） |
| `--memory` / `-m` | 内存限制 |
| `--cpus` | CPU限制 |
| `--network` | 指定网络 |

### 4.2 查看容器

```bash
# 查看正在运行的容器
docker ps
```

输出示例：
```
CONTAINER ID   IMAGE        COMMAND                  CREATED         STATUS         PORTS                               NAMES
a1b2c3d4e5f6   mysql:8.0    "docker-entrypoint.s…"   5 minutes ago   Up 5 minutes   0.0.0.0:3306->3306/tcp, 33060/tcp   mysql-test
f6e5d4c3b2a1   nginx        "/docker-entrypoint.…"   10 minutes ago  Up 10 minutes  0.0.0.0:8080->80/tcp                web
```

```bash
# 查看所有容器（包括已停止的）
docker ps -a

# 只显示容器ID
docker ps -q

# 查看容器大小
docker ps -s

# 过滤容器
docker ps --filter "status=exited"
docker ps --filter "name=mysql"
docker ps --filter "ancestor=mysql:8.0"
```

### 4.3 进入容器 (exec)

```bash
# 进入容器的交互式shell（最常用）
docker exec -it mysql-test /bin/bash

# 以root用户进入
docker exec -it -u root mysql-test /bin/bash

# 执行单条命令（不进入容器）
docker exec mysql-test cat /etc/hostname
docker exec mysql-test ls /var/lib/mysql

# 在MySQL容器中执行SQL
docker exec -it mysql-test mysql -uroot -p123456 -e "SHOW DATABASES;"
```

输出示例：
```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| testdb             |
+--------------------+
```

```bash
# 在Redis容器中执行命令
docker exec redis-test redis-cli PING
```

输出示例：
```
PONG
```

### 4.4 查看日志 (logs)

```bash
# 查看容器全部日志
docker logs mysql-test

# 实时跟踪日志（类似tail -f）
docker logs -f mysql-test

# 查看最后100行
docker logs --tail 100 mysql-test

# 显示时间戳
docker logs -t mysql-test

# 查看指定时间之后的日志
docker logs --since "2024-01-01T10:00:00" mysql-test

# 查看最近5分钟的日志
docker logs --since 5m mysql-test

# 组合使用：实时查看最后50行并显示时间戳
docker logs -f --tail 50 -t mysql-test
```

### 4.5 停止容器 (stop)

```bash
# 停止指定容器
docker stop mysql-test

# 停止多个容器
docker stop mysql-test redis-test web

# 停止所有运行中的容器
docker stop $(docker ps -q)

# 设置超时时间（默认10秒）
docker stop -t 30 mysql-test

# 强制停止（类似kill -9）
docker kill mysql-test
```

### 4.6 启动与重启容器

```bash
# 启动已停止的容器
docker start mysql-test

# 重启容器
docker restart mysql-test

# 暂停/恢复容器（冻结进程）
docker pause mysql-test
docker unpause mysql-test
```

### 4.7 删除容器 (rm)

```bash
# 删除已停止的容器
docker rm mysql-test

# 强制删除运行中的容器
docker rm -f mysql-test

# 删除所有已停止的容器
docker container prune

# 删除所有容器（慎用）
docker rm -f $(docker ps -aq)
```

### 4.8 容器与宿主机文件交互

```bash
# 从宿主机复制文件到容器
docker cp /local/file.txt mysql-test:/tmp/file.txt

# 从容器复制文件到宿主机
docker cp mysql-test:/var/log/mysql/error.log ./mysql-error.log

# 复制整个目录
docker cp ./config/ mysql-test:/app/config/
```

### 4.9 查看容器详细信息

```bash
# 查看容器详细信息（JSON格式）
docker inspect mysql-test

# 提取特定信息
docker inspect --format='{{.NetworkSettings.IPAddress}}' mysql-test
docker inspect --format='{{.State.Status}}' mysql-test
docker inspect --format='{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println}}{{end}}' mysql-test

# 查看容器资源使用情况（实时）
docker stats

# 只看一次快照
docker stats --no-stream
```

输出示例：
```
CONTAINER ID   NAME         CPU %   MEM USAGE / LIMIT   MEM %   NET I/O         BLOCK I/O       PIDS
a1b2c3d4e5f6   mysql-test   0.15%   156MiB / 512MiB     30.47%  1.2kB / 648B    25.8MB / 0B     38
f6e5d4c3b2a1   web          0.00%   2.5MiB / 512MiB     0.49%   648B / 0B       8.19MB / 0B     3
```

---

## 五、Dockerfile编写

Dockerfile是定义镜像构建过程的文本文件，每条指令构建一层。

### 5.1 常用指令详解

```dockerfile
# 基础镜像
FROM python:3.9-slim

# 维护者信息
LABEL maintainer="tester@example.com"

# 设置工作目录
WORKDIR /app

# 复制文件到镜像
COPY requirements.txt .
COPY src/ ./src/

# ADD指令（支持URL和自动解压tar）
ADD https://example.com/file.tar.gz /tmp/
ADD app.tar.gz /app/

# 执行构建命令
RUN apt-get update && \
    apt-get install -y --no-install-recommends gcc && \
    rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir -r requirements.txt

# 设置环境变量
ENV APP_ENV=test
ENV PYTHONUNBUFFERED=1

# 声明容器运行时的端口
EXPOSE 8080

# 挂载点
VOLUME ["/data"]

# 设置容器启动命令
CMD ["python", "src/main.py"]

# ENTRYPOINT（与CMD配合，CMD作为默认参数）
ENTRYPOINT ["python"]
CMD ["src/main.py"]

# HEALTHCHECK健康检查
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# 构建阶段用户
RUN useradd -m appuser
USER appuser
```

### 5.2 实战：Python应用Dockerfile

```dockerfile
# 文件名：Dockerfile
FROM python:3.9-slim

WORKDIR /app

# 先复制依赖文件（利用缓存层）
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

# 再复制应用代码
COPY . .

# 创建非root用户运行
RUN useradd -m -r appuser && chown -R appuser /app
USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/health')" || exit 1

CMD ["python", "app.py"]
```

### 5.3 实战：Java应用Dockerfile（多阶段构建）

```dockerfile
# 构建阶段
FROM maven:3.8-openjdk-11 AS builder
WORKDIR /build
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn package -DskipTests -B

# 运行阶段（最终镜像更小）
FROM openjdk:11-jre-slim
WORKDIR /app
COPY --from=builder /build/target/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

### 5.4 .dockerignore文件

与`.gitignore`类似，排除不需要复制到镜像中的文件：

```
# .dockerignore
.git
.gitignore
*.md
*.log
__pycache__
.pytest_cache
.env
node_modules
venv
.idea
.vscode
test-reports/
```

---

## 六、数据卷（Volumes）

数据卷解决了容器删除后数据丢失的问题，是测试环境中持久化数据的关键。

### 6.1 数据卷类型

```bash
# 1. 命名数据卷（推荐，Docker管理）
docker volume create mysql-data
docker run -d --name mysql-test \
    -v mysql-data:/var/lib/mysql \
    -e MYSQL_ROOT_PASSWORD=123456 \
    mysql:8.0

# 2. 绑定挂载（直接映射宿主机目录）
docker run -d --name mysql-test \
    -v /data/mysql:/var/lib/mysql \
    -e MYSQL_ROOT_PASSWORD=123456 \
    mysql:8.0

# 3. 只读挂载
docker run -d --name my-app \
    -v /app/config:/app/config:ro \
    myapp:1.0
```

### 6.2 数据卷管理

```bash
# 列出所有数据卷
docker volume ls
```

输出示例：
```
DRIVER    VOLUME NAME
local     mysql-data
local     redis-data
```

```bash
# 查看数据卷详情
docker volume inspect mysql-data
```

输出示例：
```json
[
    {
        "CreatedAt": "2024-01-15T10:30:00Z",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/mysql-data/_data",
        "Name": "mysql-data",
        "Options": {},
        "Scope": "local"
    }
]
```

```bash
# 删除数据卷
docker volume rm mysql-data

# 删除所有未使用的数据卷
docker volume prune
```

### 6.3 数据备份与恢复

```bash
# 备份数据卷（通过临时容器）
docker run --rm \
    -v mysql-data:/data \
    -v $(pwd):/backup \
    alpine \
    tar czf /backup/mysql-backup-$(date +%Y%m%d).tar.gz -C /data .

# 恢复数据卷
docker run --rm \
    -v mysql-data:/data \
    -v $(pwd):/backup \
    alpine \
    tar xzf /backup/mysql-backup-20240115.tar.gz -C /data
```

---

## 七、Docker网络

### 7.1 网络类型

```bash
# 查看现有网络
docker network ls
```

输出示例：
```
NETWORK ID     NAME      DRIVER    SCOPE
a1b2c3d4e5f6   bridge    bridge    local
f6e5d4c3b2a1   host      host      local
1a2b3c4d5e6f   none      null      local
```

| 网络类型 | 说明 | 使用场景 |
|----------|------|----------|
| bridge | 默认网络，容器间通过虚拟网桥通信 | 单机多容器通信 |
| host | 容器直接使用宿主机网络 | 需要高性能网络 |
| none | 无网络 | 安全隔离场景 |
| overlay | 跨主机容器通信 | Docker Swarm集群 |

### 7.2 创建自定义网络

```bash
# 创建自定义桥接网络
docker network create test-net

# 创建指定子网的网络
docker network create --subnet=172.20.0.0/16 --gateway=172.20.0.1 test-net

# 使用自定义网络运行容器
docker run -d --name mysql --network test-net \
    -e MYSQL_ROOT_PASSWORD=123456 mysql:8.0

docker run -d --name app --network test-net \
    -p 8080:8080 myapp:1.0

# 在自定义网络中，容器可以直接通过容器名访问彼此
# app容器中可以直接使用 mysql:3306 连接数据库
```

### 7.3 网络管理

```bash
# 查看网络详情
docker network inspect test-net

# 将运行中的容器连接到网络
docker network connect test-net my-container

# 断开网络连接
docker network disconnect test-net my-container

# 删除网络
docker network rm test-net

# 删除所有未使用的网络
docker network prune
```

### 7.4 容器间通信示例

```bash
# 创建测试网络
docker network create app-test-net

# 启动MySQL
docker run -d --name test-mysql \
    --network app-test-net \
    -e MYSQL_ROOT_PASSWORD=123456 \
    -e MYSQL_DATABASE=testdb \
    mysql:8.0

# 启动Redis
docker run -d --name test-redis \
    --network app-test-net \
    redis:7.0-alpine

# 启动应用（通过容器名访问MySQL和Redis）
docker run -d --name test-app \
    --network app-test-net \
    -e DB_HOST=test-mysql \
    -e DB_PORT=3306 \
    -e REDIS_HOST=test-redis \
    -e REDIS_PORT=6379 \
    -p 8080:8080 \
    myapp:1.0
```

---

## 八、Docker Compose基础

Docker Compose用于定义和运行多容器应用，通过一个YAML文件管理所有服务。

### 8.1 安装docker-compose

```bash
# 新版Docker已内置compose插件，直接使用：
docker compose version

# 如果是独立安装的老版本
# 方式1：pip安装
pip install docker-compose

# 方式2：二进制安装
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
    -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```

### 8.2 docker-compose.yml编写

```yaml
# docker-compose.yml - 测试环境示例
version: "3.8"

services:
  # MySQL服务
  mysql:
    image: mysql:8.0
    container_name: test-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: "123456"
      MYSQL_DATABASE: testdb
      MYSQL_USER: testuser
      MYSQL_PASSWORD: "testpass"
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
      - ./init-sql:/docker-entrypoint-initdb.d  # 初始化SQL脚本
    networks:
      - test-net
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis服务
  redis:
    image: redis:7.0-alpine
    container_name: test-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - test-net
    command: redis-server --appendonly yes --requirepass "redis123"

  # 应用服务
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: test-app
    restart: unless-stopped
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_started
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      DB_USER: testuser
      DB_PASSWORD: "testpass"
      DB_NAME: testdb
      REDIS_HOST: redis
      REDIS_PORT: 6379
      REDIS_PASSWORD: "redis123"
    ports:
      - "8080:8080"
    networks:
      - test-net

  # Nginx反向代理
  nginx:
    image: nginx:latest
    container_name: test-nginx
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - app
    networks:
      - test-net

# 定义数据卷
volumes:
  mysql-data:
  redis-data:

# 定义网络
networks:
  test-net:
    driver: bridge
```

### 8.3 Docker Compose常用命令

```bash
# 启动所有服务（后台运行）
docker compose up -d

# 查看运行中的服务
docker compose ps
```

输出示例：
```
NAME                IMAGE               COMMAND                  SERVICE             CREATED             STATUS                    PORTS
test-mysql          mysql:8.0           "docker-entrypoint.s…"   mysql               2 minutes ago       Up 2 minutes (healthy)    0.0.0.0:3306->3306/tcp
test-redis          redis:7.0-alpine    "redis-server --appe…"   redis               2 minutes ago       Up 2 minutes              0.0.0.0:6379->6379/tcp
test-app            myapp:1.0           "python app.py"          app                 2 minutes ago       Up 2 minutes              0.0.0.0:8080->8080/tcp
test-nginx          nginx:latest        "/docker-entrypoint.…"   nginx               2 minutes ago       Up 2 minutes              0.0.0.0:80->80/tcp
```

```bash
# 查看日志
docker compose logs -f            # 所有服务日志
docker compose logs -f app        # 指定服务日志
docker compose logs --tail 50 mysql

# 停止所有服务
docker compose stop

# 停止并删除容器、网络
docker compose down

# 停止并删除容器、网络、数据卷（慎用！数据会丢失）
docker compose down -v

# 重新构建镜像并启动
docker compose up -d --build

# 只重建某个服务
docker compose up -d --build app

# 进入某个服务的容器
docker compose exec mysql bash
docker compose exec redis redis-cli

# 查看服务资源占用
docker compose top

# 扩展服务实例数
docker compose up -d --scale app=3
```

### 8.4 多环境配置

```bash
# docker-compose.yml（基础配置）
# docker-compose.dev.yml（开发环境覆盖）
# docker-compose.test.yml（测试环境覆盖）

# 使用测试环境配置启动
docker compose -f docker-compose.yml -f docker-compose.test.yml up -d
```

`docker-compose.test.yml`示例：
```yaml
version: "3.8"

services:
  app:
    environment:
      APP_ENV: test
      LOG_LEVEL: debug
    volumes:
      - ./test-reports:/app/reports

  mysql:
    ports:
      - "3307:3306"  # 避免端口冲突
```

---

## 九、测试场景实战

### 9.1 搭建完整的Web测试环境

项目目录结构：
```
test-env/
├── docker-compose.yml
├── init-sql/
│   └── init.sql
├── nginx.conf
└── test-data/
    └── test-data.json
```

`init-sql/init.sql`（数据库初始化脚本）：
```sql
CREATE TABLE IF NOT EXISTS users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO users (username, email) VALUES
    ('testuser1', 'test1@example.com'),
    ('testuser2', 'test2@example.com'),
    ('admin', 'admin@example.com');
```

`docker-compose.yml`：
```yaml
version: "3.8"

services:
  mysql:
    image: mysql:8.0
    container_name: webtest-mysql
    environment:
      MYSQL_ROOT_PASSWORD: "root123"
      MYSQL_DATABASE: webapp
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
      - ./init-sql:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 3s
      retries: 10

  redis:
    image: redis:7.0-alpine
    container_name: webtest-redis
    ports:
      - "6379:6379"

  app:
    image: your-app:latest
    container_name: webtest-app
    depends_on:
      mysql:
        condition: service_healthy
    environment:
      SPRING_DATASOURCE_URL: "jdbc:mysql://mysql:3306/webapp"
      SPRING_REDIS_HOST: redis
    ports:
      - "8080:8080"

volumes:
  mysql-data:
```

启动测试环境：
```bash
cd test-env/
docker compose up -d
docker compose ps
```

### 9.2 在Docker中运行自动化测试

```bash
# 运行Python pytest测试
docker run --rm \
    --network test-net \
    -v $(pwd)/tests:/app/tests \
    -v $(pwd)/test-reports:/app/reports \
    -e BASE_URL=http://test-app:8080 \
    python:3.9-slim \
    bash -c "pip install pytest requests && pytest tests/ --html=reports/report.html -v"
```

```bash
# 运行Selenium UI自动化测试
docker run --rm \
    --network test-net \
    -v $(pwd)/tests:/tests \
    -v $(pwd)/test-reports:/reports \
    -e SELENIUM_HUB_URL=http://selenium-hub:4444/wd/hub \
    -e BASE_URL=http://test-app:8080 \
    python:3.9-slim \
    bash -c "pip install selenium pytest && pytest tests/test_ui.py -v"
```

```bash
# 使用Selenium Grid运行UI测试
# 先启动Selenium Grid
docker compose -f selenium-grid-compose.yml up -d

# selenium-grid-compose.yml内容
version: "3.8"
services:
  selenium-hub:
    image: selenium/hub:latest
    ports:
      - "4444:4444"

  chrome:
    image: selenium/node-chrome:latest
    depends_on:
      - selenium-hub
    environment:
      SE_EVENT_BUS_HOST: selenium-hub
      SE_EVENT_BUS_PUBLISH_PORT: 4442
      SE_EVENT_BUS_SUBSCRIBE_PORT: 4443

  firefox:
    image: selenium/node-firefox:latest
    depends_on:
      - selenium-hub
    environment:
      SE_EVENT_BUS_HOST: selenium-hub
      SE_EVENT_BUS_PUBLISH_PORT: 4442
      SE_EVENT_BUS_SUBSCRIBE_PORT: 4443
```

### 9.3 性能测试环境

```bash
# 使用JMeter进行性能测试
docker run --rm \
    --network test-net \
    -v $(pwd)/jmeter:/jmeter \
    -v $(pwd)/results:/results \
    justb4/jmeter \
    -n \
    -t /jmeter/test-plan.jmx \
    -l /results/results.jtl \
    -e -o /results/report \
    -Jhost=test-app \
    -Jport=8080 \
    -Jthreads=100 \
    -Jduration=300
```

### 9.4 快速搭建常用测试工具

```bash
# 搭建GitLab（代码仓库）
docker run -d --name gitlab \
    -p 80:80 -p 443:443 -p 2222:22 \
    -v /data/gitlab/config:/etc/gitlab \
    -v /data/gitlab/logs:/var/log/gitlab \
    -v /data/gitlab/data:/var/opt/gitlab \
    --shm-size=256m \
    gitlab/gitlab-ce:latest

# 搭建Jenkins（CI/CD）
docker run -d --name jenkins \
    -p 8080:8080 -p 50000:50000 \
    -v jenkins-data:/var/jenkins_home \
    jenkins/jenkins:lts

# 搭建SonarQube（代码质量）
docker run -d --name sonarqube \
    -p 9000:9000 \
    -v sonarqube-data:/opt/sonarqube/data \
    -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
    sonarqube:latest

# 搭建Portainer（Docker可视化管理）
docker run -d --name portainer \
    -p 9000:9000 \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v portainer-data:/data \
    portainer/portainer-ce:latest
```

---

## 十、常用操作速查表

### 10.1 日常运维命令

```bash
# 查看Docker系统信息
docker system df              # 查看磁盘使用
docker system prune -a        # 清理所有未使用的资源（镜像、容器、网络）
docker system info            # 查看系统信息

# 批量操作
docker stop $(docker ps -q)                    # 停止所有容器
docker rm $(docker ps -aq)                     # 删除所有容器
docker rmi $(docker images -q)                 # 删除所有镜像
docker volume rm $(docker volume ls -q)        # 删除所有数据卷
```

### 10.2 排障命令

```bash
# 容器启动失败排查
docker logs <container>       # 查看日志
docker inspect <container>    # 查看详细配置
docker events                 # 实时查看Docker事件

# 进入容器排查（容器已停止时）
docker commit <container> debug-image           # 将停止的容器保存为镜像
docker run -it debug-image /bin/bash            # 从该镜像启动新容器排查

# 网络排查
docker network inspect <network>               # 查看网络配置
docker exec <container> ping <other-container>  # 测试容器间连通性
docker exec <container> cat /etc/hosts          # 查看容器hosts文件
```

---

## 十一、最佳实践

### 镜像优化

- 选择合适的基础镜像：`alpine` > `slim` > `full`
- 利用多阶段构建减小镜像体积
- 合并RUN指令减少层数
- 合理安排COPY顺序，充分利用构建缓存
- 使用`.dockerignore`排除无关文件

### 安全建议

- 不要在镜像中存储密码、密钥等敏感信息，使用环境变量或Docker Secrets
- 使用非root用户运行容器
- 定期更新基础镜像以修复安全漏洞
- 限制容器资源（CPU、内存）
- 使用只读文件系统（`--read-only`）

### 测试环境管理建议

- 使用Docker Compose统一管理测试环境
- 为不同项目使用不同的Docker网络，避免干扰
- 重要数据使用命名数据卷，定期备份
- 使用`--restart=unless-stopped`保证测试环境自动恢复
- 镜像版本使用具体标签，避免使用`latest`
- 编写环境搭建脚本，实现一键部署测试环境

---

> 本文档涵盖了测试工程师日常工作中最常用的Docker操作。建议结合实际项目练习，逐步掌握容器化测试环境的搭建与管理。
