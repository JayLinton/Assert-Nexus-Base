# Redis基础

## 1. Redis介绍

### 1.1 什么是Redis

Redis（Remote Dictionary Server）是一个开源的、基于内存的高性能键值对数据库。与传统的关系型数据库（如MySQL）不同，Redis属于NoSQL数据库，它将数据存储在内存中，因此读写速度极快，通常能达到每秒数万甚至数十万次操作。

Redis的核心特点：

- **基于内存**：数据存储在内存中，读写速度极快（微秒级别）
- **丰富的数据类型**：支持String、Hash、List、Set、ZSet等多种数据结构
- **持久化**：支持RDB和AOF两种持久化方式，数据可保存到磁盘
- **原子性操作**：所有操作都是原子性的，支持事务
- **支持主从复制**：可以实现数据的读写分离
- **支持发布/订阅**：可以实现消息队列功能

### 1.2 为什么测试工程师需要学习Redis

在现代Web应用架构中，Redis被广泛应用于以下场景，而这些场景与测试工作密切相关：

| 应用场景 | 说明 | 测试相关性 |
|---------|------|-----------|
| 会话缓存 | 存储用户Session信息 | 验证登录状态、会话超时 |
| 验证码存储 | 存储短信/邮件验证码 | 自动化测试中的验证码读取 |
| Token管理 | 存储JWT Token等认证信息 | 接口测试中的Token获取 |
| 数据缓存 | 缓存热点数据减少数据库压力 | 验证缓存一致性、缓存更新 |
| 排行榜 | 使用ZSet实现实时排行榜 | 功能测试中的数据验证 |
| 分布式锁 | 防止并发操作冲突 | 并发测试中的状态验证 |

### 1.3 Redis安装

**Windows安装（推荐使用WSL或Docker）：**

```bash
# 使用Docker安装（推荐）
docker run -d --name redis -p 6379:6379 redis:latest

# 设置密码
docker run -d --name redis -p 6379:6379 redis:latest redis-server --requirepass yourpassword
```

**Linux安装：**

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install redis-server

# 启动Redis服务
sudo systemctl start redis
sudo systemctl enable redis

# 连接Redis
redis-cli
# 如果设置了密码
redis-cli -a yourpassword
```

**连接测试：**

```bash
# 连接本地Redis
redis-cli

# 连接远程Redis
redis-cli -h 192.168.1.100 -p 6379 -a password

# 测试连接
127.0.0.1:6379> PING
PONG
```

---

## 2. Redis数据类型

Redis支持五种基本数据类型，每种类型都有其特定的使用场景。

### 2.1 String（字符串）

String是Redis最基本的类型，一个key对应一个value。String类型是二进制安全的，可以包含任何数据（如图片、序列化对象等）。

**内部编码**：
- int：整数值，8字节长整型
- embstr：长度小于等于44字节的字符串
- raw：长度大于44字节的字符串

**典型应用场景**：
- 缓存简单的键值对（如用户信息、配置项）
- 计数器（如页面访问量、点赞数）
- 分布式锁
- 存储验证码、Token

### 2.2 Hash（哈希）

Hash是一个键值对集合，适合存储对象。每个Hash可以存储2^32-1个键值对。

**内部编码**：
- ziplist：当字段数量小于hash-max-ziplist-entries且值小于hash-max-ziplist-value时使用
- hashtable：当上述条件不满足时使用

**典型应用场景**：
- 存储用户信息（如用户ID为key，用户属性为field）
- 存储商品信息
- 存储配置信息

### 2.3 List（列表）

List是一个字符串列表，按照插入顺序排序。可以从头部或尾部添加元素。

**内部编码**：
- ziplist：当元素数量小于list-max-ziplist-entries且值小于list-max-ziplist-value时使用
- linkedlist：当上述条件不满足时使用

**典型应用场景**：
- 消息队列
- 最新消息列表（如朋友圈、微博）
- 任务队列

### 2.4 Set（集合）

Set是字符串的无序集合，成员是唯一的，不能重复。

**内部编码**：
- intset：当元素都是整数且数量小于set-max-intset-entries时使用
- hashtable：当上述条件不满足时使用

**典型应用场景**：
- 标签系统
- 好友关系（共同好友、推荐好友）
- 去重（如IP去重统计UV）

### 2.5 ZSet（有序集合）

ZSet与Set类似，但每个成员都会关联一个分数（score），用于排序。

**内部编码**：
- ziplist：当元素数量小于zset-max-ziplist-entries且值小于zset-max-ziplist-value时使用
- skiplist：当上述条件不满足时使用

**典型应用场景**：
- 排行榜
- 带权重的任务队列
- 时间线（按时间戳排序）

---

## 3. Redis常用命令

### 3.1 Key操作命令

```bash
# 设置key
SET mykey "hello"
SET user:1:name "张三"

# 获取key
GET mykey

# 检查key是否存在
EXISTS mykey

# 删除key
DEL mykey

# 批量删除
DEL key1 key2 key3

# 设置过期时间（秒）
EXPIRE mykey 60

# 设置过期时间（毫秒）
PEXPIRE mykey 60000

# 查看剩余过期时间（秒），-1表示永不过期，-2表示key不存在
TTL mykey

# 查看key的数据类型
TYPE mykey

# 查找key（生产环境慎用，可能影响性能）
KEYS user:*          # 匹配所有以user:开头的key
KEYS *               # 匹配所有key

# 扫描key（推荐使用，不会阻塞服务）
SCAN 0 MATCH user:* COUNT 100

# 重命名key
RENAME oldkey newkey

# 设置key并返回旧值
GETSET mykey "newvalue"
```

### 3.2 String操作命令

```bash
# 设置值
SET name "张三"
SET age 25

# 获取值
GET name

# 设置多个key-value
MSET k1 "v1" k2 "v2" k3 "v3"

# 获取多个key-value
MGET k1 k2 k3

# 追加字符串
APPEND name " 同学"

# 获取字符串长度
STRLEN name

# 数字操作（自增/自减）
SET counter 100
INCR counter          # counter变为101
INCRBY counter 10     # counter变为111
DECR counter          # counter变为110
DECRBY counter 5      # counter变为105

# 浮点数自增
SET price 10.5
INCRBYFLOAT price 0.5  # price变为11.0

# 设置过期时间（原子操作）
SET verify_code "123456" EX 300    # 300秒后过期
SETEX verify_code 300 "123456"    # 等价写法

# 仅当key不存在时设置（常用于分布式锁）
SETNX lock "locked"

# 截取字符串
SET str "Hello World"
GETRANGE str 0 4      # 返回"Hello"

# 替换字符串
SETRANGE str 6 "Redis"  # str变为"Hello Redis"
```

### 3.3 Hash操作命令

```bash
# 设置单个字段
HSET user:1 name "张三"
HSET user:1 age 25
HSET user:1 email "zhangsan@example.com"

# 获取单个字段
HGET user:1 name

# 设置多个字段
HMSET user:2 name "李四" age 30 email "lisi@example.com"

# 获取多个字段
HMGET user:2 name age email

# 获取所有字段和值
HGETALL user:1

# 获取所有字段名
HKEYS user:1

# 获取所有值
HVALS user:1

# 检查字段是否存在
HEXISTS user:1 name

# 删除字段
HDEL user:1 email

# 获取字段数量
HLEN user:1

# 数字操作
HSET user:1 score 100
HINCRBY user:1 score 10    # score变为110
HINCRBYFLOAT user:1 score 0.5

# 仅当字段不存在时设置
HSETNX user:1 phone "13800138000"
```

### 3.4 List操作命令

```bash
# 从左侧插入
LPUSH mylist "a" "b" "c"    # 列表变为 c, b, a

# 从右侧插入
RPUSH mylist "d" "e"        # 列表变为 c, b, a, d, e

# 获取列表长度
LLEN mylist

# 获取指定范围的元素
LRANGE mylist 0 -1          # 获取所有元素
LRANGE mylist 0 2           # 获取前3个元素

# 获取指定位置的元素
LINDEX mylist 0

# 设置指定位置的值
LSET mylist 0 "x"

# 从左侧弹出
LPOP mylist

# 从右侧弹出
RPOP mylist

# 阻塞弹出（常用于消息队列）
BLPOP mylist 30    # 如果列表为空，最多等待30秒
BRPOP mylist 30

# 在指定元素前/后插入
LINSERT mylist BEFORE "b" "before_b"
LINSERT mylist AFTER "b" "after_b"

# 删除指定元素
LREM mylist 1 "a"           # 从左到右删除1个值为"a"的元素
LREM mylist -1 "a"          # 从右到左删除1个值为"a"的元素
LREM mylist 0 "a"           # 删除所有值为"a"的元素

# 裁剪列表（保留指定范围）
LTRIM mylist 0 2            # 只保留前3个元素
```

### 3.5 Set操作命令

```bash
# 添加元素
SADD myset "a" "b" "c" "d"

# 获取所有元素
SMEMBERS myset

# 获取集合大小
SCARD myset

# 检查元素是否存在
SISMEMBER myset "a"

# 删除元素
SREM myset "a"

# 随机获取元素
SRANDMEMBER myset 2    # 随机返回2个元素（不删除）
SPOP myset 1           # 随机弹出1个元素（删除）

# 集合运算
SADD set1 "a" "b" "c" "d"
SADD set2 "c" "d" "e" "f"

# 交集
SINTER set1 set2              # 返回 c, d
SINTERSTORE result set1 set2  # 将交集存储到result

# 并集
SUNION set1 set2              # 返回 a, b, c, d, e, f
SUNIONSTORE result set1 set2

# 差集
SDIFF set1 set2               # 返回 a, b
SDIFFSTORE result set1 set2

# 将元素从一个集合移动到另一个集合
SMOVE set1 set2 "a"
```

### 3.6 ZSet操作命令

```bash
# 添加元素（带分数）
ZADD rank 100 "张三"
ZADD rank 90 "李四"
ZADD rank 85 "王五"
ZADD rank 95 "赵六"

# 批量添加
ZADD rank 80 "钱七" 75 "孙八"

# 获取元素分数
ZSCORE rank "张三"

# 获取排名（从0开始，升序）
ZRANK rank "张三"

# 获取排名（降序）
ZREVRANK rank "张三"

# 获取集合大小
ZCARD rank

# 获取指定分数范围的元素数量
ZCOUNT rank 80 100

# 获取指定排名范围的元素（升序，带分数）
ZRANGE rank 0 -1 WITHSCORES

# 获取指定排名范围的元素（降序，带分数）
ZREVRANGE rank 0 -1 WITHSCORES

# 获取指定分数范围的元素
ZRANGEBYSCORE rank 80 100 WITHSCORES

# 获取指定分数范围的元素（不包含边界）
ZRANGEBYSCORE rank (80 (100

# 获取指定分数范围的元素（带分页）
ZRANGEBYSCORE rank 0 100 LIMIT 0 2

# 删除元素
ZREM rank "孙八"

# 删除指定排名范围的元素
ZREMRANGEBYRANK rank 0 1

# 删除指定分数范围的元素
ZREMRANGEBYSCORE rank 0 80

# 增加元素分数
ZINCRBY rank 5 "王五"

# 集合运算（并集，可指定权重和聚合方式）
ZADD zset1 1 "a" 2 "b" 3 "c"
ZADD zset2 1 "b" 2 "c" 3 "d"
ZUNIONSTORE result 2 zset1 zset2 WEIGHTS 1 2 AGGREGATE SUM
```

---

## 4. Python操作Redis（redis-py）

### 4.1 安装redis-py

```bash
pip install redis
```

### 4.2 基本连接

```python
import redis

# 方式一：直接连接
r = redis.Redis(
    host='localhost',
    port=6379,
    db=0,
    password='yourpassword',  # 如果没有密码可以不设置
    decode_responses=True     # 自动将字节解码为字符串
)

# 方式二：使用连接池（推荐，提高性能）
pool = redis.ConnectionPool(
    host='localhost',
    port=6379,
    db=0,
    password='yourpassword',
    decode_responses=True,
    max_connections=10
)
r = redis.Redis(connection_pool=pool)

# 测试连接
print(r.ping())  # 返回True表示连接成功
```

### 4.3 String操作

```python
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# 设置值
r.set('name', '张三')
r.set('age', 25)

# 设置带过期时间的值（秒）
r.setex('verify_code', 300, '123456')

# 仅当key不存在时设置
r.setnx('lock', 'locked')

# 获取值
name = r.get('name')
print(name)  # 输出：张三

# 批量操作
r.mset({'k1': 'v1', 'k2': 'v2', 'k3': 'v3'})
values = r.mget('k1', 'k2', 'k3')
print(values)  # 输出：['v1', 'v2', 'v3']

# 数字操作
r.set('counter', 100)
r.incr('counter')           # 101
r.incrby('counter', 10)     # 111
r.decr('counter')           # 110
r.decrby('counter', 5)      # 105

# 追加
r.append('name', ' 同学')

# 获取字符串长度
length = r.strlen('name')
print(length)
```

### 4.4 Hash操作

```python
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# 设置单个字段
r.hset('user:1', 'name', '张三')
r.hset('user:1', 'age', 25)

# 设置多个字段
r.hmset('user:2', {
    'name': '李四',
    'age': 30,
    'email': 'lisi@example.com'
})

# 获取单个字段
name = r.hget('user:1', 'name')
print(name)  # 输出：张三

# 获取多个字段
user_info = r.hmget('user:1', 'name', 'age')
print(user_info)  # 输出：['张三', '25']

# 获取所有字段和值
user_all = r.hgetall('user:1')
print(user_all)  # 输出：{'name': '张三', 'age': '25'}

# 检查字段是否存在
exists = r.hexists('user:1', 'name')
print(exists)  # 输出：True

# 删除字段
r.hdel('user:1', 'email')

# 获取字段数量
count = r.hlen('user:1')
print(count)

# 数字操作
r.hset('user:1', 'score', 100)
r.hincrby('user:1', 'score', 10)  # score变为110
```

### 4.5 List操作

```python
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# 从左侧插入
r.lpush('mylist', 'a', 'b', 'c')

# 从右侧插入
r.rpush('mylist', 'd', 'e')

# 获取列表长度
length = r.llen('mylist')
print(length)  # 输出：5

# 获取所有元素
items = r.lrange('mylist', 0, -1)
print(items)  # 输出：['c', 'b', 'a', 'd', 'e']

# 获取指定位置的元素
item = r.lindex('mylist', 0)
print(item)  # 输出：c

# 从左侧弹出
left = r.lpop('mylist')
print(left)  # 输出：c

# 从右侧弹出
right = r.rpop('mylist')
print(right)  # 输出：e

# 阻塞弹出（超时时间30秒）
result = r.blpop('mylist', timeout=30)

# 删除指定元素
r.lrem('mylist', 1, 'a')  # 删除1个值为'a'的元素
```

### 4.6 Set操作

```python
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# 添加元素
r.sadd('myset', 'a', 'b', 'c', 'd')

# 获取所有元素
members = r.smembers('myset')
print(members)  # 输出：{'a', 'b', 'c', 'd'}

# 获取集合大小
count = r.scard('myset')
print(count)  # 输出：4

# 检查元素是否存在
exists = r.sismember('myset', 'a')
print(exists)  # 输出：True

# 删除元素
r.srem('myset', 'a')

# 随机获取元素
random_members = r.srandmember('myset', 2)

# 随机弹出元素
popped = r.spop('myset', 1)

# 集合运算
r.sadd('set1', 'a', 'b', 'c', 'd')
r.sadd('set2', 'c', 'd', 'e', 'f')

# 交集
inter = r.sinter('set1', 'set2')
print(inter)  # 输出：{'c', 'd'}

# 并集
union = r.sunion('set1', 'set2')
print(union)  # 输出：{'a', 'b', 'c', 'd', 'e', 'f'}

# 差集
diff = r.sdiff('set1', 'set2')
print(diff)  # 输出：{'a', 'b'}

# 存储运算结果
r.sinterstore('result', 'set1', 'set2')
```

### 4.7 ZSet操作

```python
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# 添加元素（带分数）
r.zadd('rank', {
    '张三': 100,
    '李四': 90,
    '王五': 85,
    '赵六': 95
})

# 获取元素分数
score = r.zscore('rank', '张三')
print(score)  # 输出：100.0

# 获取排名（升序，从0开始）
rank = r.zrank('rank', '张三')
print(rank)

# 获取排名（降序）
rank = r.zrevrank('rank', '张三')
print(rank)

# 获取集合大小
count = r.zcard('rank')
print(count)  # 输出：4

# 获取指定分数范围的元素数量
count = r.zcount('rank', 80, 100)
print(count)  # 输出：4

# 获取所有元素（升序，带分数）
items = r.zrange('rank', 0, -1, withscores=True)
print(items)  # 输出：[('王五', 85.0), ('李四', 90.0), ('赵六', 95.0), ('张三', 100.0)]

# 获取所有元素（降序，带分数）
items = r.zrevrange('rank', 0, -1, withscores=True)
print(items)  # 输出：[('张三', 100.0), ('赵六', 95.0), ('李四', 90.0), ('王五', 85.0)]

# 获取指定分数范围的元素
items = r.zrangebyscore('rank', 80, 100, withscores=True)
print(items)

# 删除元素
r.zrem('rank', '王五')

# 增加元素分数
r.zincrby('rank', 5, '王五')
```

### 4.8 Pipeline批量操作

当需要执行多个命令时，使用Pipeline可以显著提高性能，因为它减少了网络往返次数。

```python
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# 不使用Pipeline（多次网络往返）
for i in range(1000):
    r.set(f'key:{i}', f'value:{i}')

# 使用Pipeline（一次网络往返）
pipe = r.pipeline(transaction=True)
for i in range(1000):
    pipe.set(f'key:{i}', f'value:{i}')
pipe.execute()  # 批量执行所有命令
```

### 4.9 事务操作

```python
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# 使用事务（MULTI/EXEC）
pipe = r.pipeline(transaction=True)
try:
    pipe.multi()
    pipe.set('key1', 'value1')
    pipe.set('key2', 'value2')
    pipe.incr('counter')
    results = pipe.execute()
    print(results)  # 输出：[True, True, 1]
except redis.WatchError:
    print("事务被中断，key被其他客户端修改")
```

---

## 5. Redis在测试中的应用

### 5.1 缓存验证

在接口测试中，经常需要验证缓存是否正确设置和更新。

```python
import redis
import requests
import time

class CacheValidator:
    """缓存验证工具类"""

    def __init__(self, redis_host='localhost', redis_port=6379, redis_password=None):
        self.r = redis.Redis(
            host=redis_host,
            port=redis_port,
            password=redis_password,
            decode_responses=True
        )

    def verify_cache_exists(self, cache_key, timeout=10):
        """验证缓存是否存在"""
        for i in range(timeout):
            if self.r.exists(cache_key):
                print(f"缓存已创建: {cache_key}")
                return True
            time.sleep(1)
        print(f"缓存未创建: {cache_key}")
        return False

    def verify_cache_value(self, cache_key, expected_value):
        """验证缓存值是否正确"""
        actual_value = self.r.get(cache_key)
        if actual_value == expected_value:
            print(f"缓存值正确: {cache_key} = {actual_value}")
            return True
        else:
            print(f"缓存值错误: {cache_key} 期望={expected_value}, 实际={actual_value}")
            return False

    def verify_cache_ttl(self, cache_key, expected_ttl, tolerance=5):
        """验证缓存过期时间"""
        actual_ttl = self.r.ttl(cache_key)
        if abs(actual_ttl - expected_ttl) <= tolerance:
            print(f"缓存TTL正确: {cache_key} TTL={actual_ttl}")
            return True
        else:
            print(f"缓存TTL错误: {cache_key} 期望={expected_ttl}, 实际={actual_ttl}")
            return False

    def verify_cache_cleared(self, cache_key, timeout=10):
        """验证缓存是否已清除"""
        for i in range(timeout):
            if not self.r.exists(cache_key):
                print(f"缓存已清除: {cache_key}")
                return True
            time.sleep(1)
        print(f"缓存未清除: {cache_key}")
        return False

    def clear_cache_pattern(self, pattern):
        """清除匹配模式的缓存"""
        keys = self.r.keys(pattern)
        if keys:
            self.r.delete(*keys)
            print(f"已清除 {len(keys)} 个缓存: {pattern}")
        else:
            print(f"未找到匹配的缓存: {pattern}")


# 使用示例
if __name__ == '__main__':
    validator = CacheValidator()

    # 模拟接口调用
    response = requests.get('http://api.example.com/user/1')

    # 验证缓存
    validator.verify_cache_exists('user:1:info')
    validator.verify_cache_value('user:1:name', '张三')
    validator.verify_cache_ttl('user:1:info', 3600)

    # 测试完成后清除缓存
    validator.clear_cache_pattern('user:1:*')
```

### 5.2 验证码读取

在自动化测试中，验证码是一个常见的障碍。如果测试环境的验证码存储在Redis中，我们可以直接读取。

```python
import redis
import re
import time

class CaptchaReader:
    """验证码读取工具类"""

    def __init__(self, redis_host='localhost', redis_port=6379, redis_password=None):
        self.r = redis.Redis(
            host=redis_host,
            port=redis_port,
            password=redis_password,
            decode_responses=True
        )

    def get_sms_code(self, phone, code_type='login'):
        """
        获取短信验证码

        Args:
            phone: 手机号
            code_type: 验证码类型（login/reset_pwd等）

        Returns:
            验证码字符串或None
        """
        # 常见的验证码存储key格式
        possible_keys = [
            f'sms:code:{phone}',
            f'sms:{phone}:{code_type}',
            f'verify:code:{phone}',
            f'captcha:{phone}',
            f'sms_code:{phone}',
            f'code:{phone}:{code_type}',
        ]

        for key in possible_keys:
            code = self.r.get(key)
            if code:
                print(f"找到验证码: key={key}, code={code}")
                return code

        print(f"未找到验证码: {phone}")
        return None

    def get_email_code(self, email, code_type='register'):
        """
        获取邮件验证码

        Args:
            email: 邮箱地址
            code_type: 验证码类型

        Returns:
            验证码字符串或None
        """
        possible_keys = [
            f'email:code:{email}',
            f'email:{email}:{code_type}',
            f'verify:email:{email}',
        ]

        for key in possible_keys:
            code = self.r.get(key)
            if code:
                print(f"找到验证码: key={key}, code={code}")
                return code

        print(f"未找到验证码: {email}")
        return None

    def wait_for_code(self, phone, code_type='login', timeout=30, interval=1):
        """
        等待验证码生成

        Args:
            phone: 手机号
            code_type: 验证码类型
            timeout: 超时时间（秒）
            interval: 轮询间隔（秒）

        Returns:
            验证码字符串或None
        """
        start_time = time.time()
        while time.time() - start_time < timeout:
            code = self.get_sms_code(phone, code_type)
            if code:
                return code
            time.sleep(interval)

        print(f"等待验证码超时: {phone}")
        return None

    def clear_code(self, phone, code_type='login'):
        """清除验证码"""
        possible_keys = [
            f'sms:code:{phone}',
            f'sms:{phone}:{code_type}',
            f'verify:code:{phone}',
            f'captcha:{phone}',
        ]

        for key in possible_keys:
            self.r.delete(key)

        print(f"已清除验证码: {phone}")


# 使用示例
if __name__ == '__main__':
    reader = CaptchaReader()

    # 发送验证码（调用接口）
    # requests.post('http://api.example.com/send-code', json={'phone': '13800138000'})

    # 从Redis读取验证码
    code = reader.wait_for_code('13800138000', timeout=10)
    if code:
        print(f"获取到验证码: {code}")
        # 使用验证码登录
        # requests.post('http://api.example.com/login', json={
        #     'phone': '13800138000',
        #     'code': code
        # })
```

### 5.3 Token管理

在接口测试中，Token是常见的认证方式。我们可以将Token存储在Redis中，方便管理和复用。

```python
import redis
import requests
import json

class TokenManager:
    """Token管理工具类"""

    def __init__(self, redis_host='localhost', redis_port=6379, redis_password=None):
        self.r = redis.Redis(
            host=redis_host,
            port=redis_port,
            password=redis_password,
            decode_responses=True
        )

    def get_token(self, user_id, token_type='access'):
        """
        从Redis获取Token

        Args:
            user_id: 用户ID
            token_type: Token类型（access/refresh）

        Returns:
            Token字符串或None
        """
        possible_keys = [
            f'token:{user_id}:{token_type}',
            f'user:{user_id}:token',
            f'auth:{user_id}',
            f'access_token:{user_id}',
            f'refresh_token:{user_id}',
        ]

        for key in possible_keys:
            token = self.r.get(key)
            if token:
                print(f"找到Token: key={key}")
                return token

        print(f"未找到Token: user_id={user_id}")
        return None

    def get_token_from_hash(self, user_id, field='access_token'):
        """从Hash结构获取Token"""
        possible_keys = [
            f'token:{user_id}',
            f'user:{user_id}:tokens',
            f'auth:{user_id}',
        ]

        for key in possible_keys:
            token = self.r.hget(key, field)
            if token:
                print(f"找到Token: key={key}, field={field}")
                return token

        print(f"未找到Token: user_id={user_id}, field={field}")
        return None

    def save_token(self, user_id, token, token_type='access', expire_time=7200):
        """保存Token到Redis"""
        key = f'token:{user_id}:{token_type}'
        self.r.setex(key, expire_time, token)
        print(f"Token已保存: {key}")

    def refresh_token(self, user_id, api_url, credentials):
        """
        刷新Token（当Token过期时自动刷新）

        Args:
            user_id: 用户ID
            api_url: Token刷新接口URL
            credentials: 登录凭证

        Returns:
            新的Token
        """
        # 尝试获取现有Token
        token = self.get_token(user_id)

        if not token:
            # Token不存在，重新登录获取
            response = requests.post(api_url, json=credentials)
            if response.status_code == 200:
                token_data = response.json()
                token = token_data.get('access_token')
                refresh = token_data.get('refresh_token')

                # 保存Token
                self.save_token(user_id, token, 'access', 7200)
                if refresh:
                    self.save_token(user_id, refresh, 'refresh', 604800)

                print(f"Token已刷新: user_id={user_id}")
            else:
                print(f"Token刷新失败: {response.status_code}")
                return None

        return token

    def clear_token(self, user_id):
        """清除用户的所有Token"""
        patterns = [
            f'token:{user_id}:*',
            f'user:{user_id}:token',
            f'auth:{user_id}',
            f'access_token:{user_id}',
            f'refresh_token:{user_id}',
        ]

        for pattern in patterns:
            keys = self.r.keys(pattern)
            if keys:
                self.r.delete(*keys)

        print(f"已清除Token: user_id={user_id}")


# 使用示例
if __name__ == '__main__':
    token_manager = TokenManager()

    # 方式一：直接从Redis获取Token
    token = token_manager.get_token('user123')
    if token:
        # 使用Token调用接口
        headers = {'Authorization': f'Bearer {token}'}
        response = requests.get('http://api.example.com/user/profile', headers=headers)
        print(response.json())

    # 方式二：自动刷新Token
    credentials = {
        'username': 'testuser',
        'password': 'testpass'
    }
    token = token_manager.refresh_token(
        'user123',
        'http://api.example.com/auth/login',
        credentials
    )
    if token:
        headers = {'Authorization': f'Bearer {token}'}
        response = requests.get('http://api.example.com/user/profile', headers=headers)
        print(response.json())
```

### 5.4 数据清理

在测试过程中，经常需要清理测试数据。Redis数据清理是其中重要的一环。

```python
import redis

class TestDataCleaner:
    """测试数据清理工具类"""

    def __init__(self, redis_host='localhost', redis_port=6379, redis_password=None):
        self.r = redis.Redis(
            host=redis_host,
            port=redis_port,
            password=redis_password,
            decode_responses=True
        )

    def clear_user_data(self, user_id):
        """清理用户相关的所有数据"""
        patterns = [
            f'user:{user_id}:*',
            f'token:{user_id}:*',
            f'session:{user_id}',
            f'cache:user:{user_id}:*',
            f'auth:{user_id}',
            f'verify:*:{user_id}',
            f'sms:*:{user_id}',
        ]

        total_cleared = 0
        for pattern in patterns:
            keys = self.r.keys(pattern)
            if keys:
                self.r.delete(*keys)
                total_cleared += len(keys)
                print(f"已清除 {len(keys)} 个key: {pattern}")

        print(f"用户数据清理完成: user_id={user_id}, 共清除 {total_cleared} 个key")

    def clear_test_data(self, prefix='test:'):
        """清理测试数据（按前缀）"""
        keys = self.r.keys(f'{prefix}*')
        if keys:
            self.r.delete(*keys)
            print(f"已清除 {len(keys)} 个测试数据key")
        else:
            print(f"未找到测试数据: {prefix}*")

    def clear_all_data(self, confirm=False):
        """清空所有数据（谨慎使用）"""
        if confirm:
            self.r.flushdb()
            print("已清空当前数据库的所有数据")
        else:
            print("警告：此操作将清空所有数据！请设置 confirm=True 确认操作")

    def get_key_count(self, pattern='*'):
        """获取key数量"""
        keys = self.r.keys(pattern)
        return len(keys)

    def get_memory_usage(self):
        """获取内存使用情况"""
        info = self.r.info('memory')
        return {
            'used_memory': info.get('used_memory_human'),
            'used_memory_peak': info.get('used_memory_peak_human'),
            'mem_fragmentation_ratio': info.get('mem_fragmentation_ratio')
        }


# 使用示例
if __name__ == '__main__':
    cleaner = TestDataCleaner()

    # 查看当前key数量
    print(f"当前key数量: {cleaner.get_key_count()}")

    # 清理指定用户数据
    cleaner.clear_user_data('user123')

    # 清理测试数据
    cleaner.clear_test_data('test:')

    # 查看内存使用
    memory = cleaner.get_memory_usage()
    print(f"内存使用: {memory}")
```

### 5.5 并发测试支持

Redis可以用于并发测试中的状态同步和数据一致性验证。

```python
import redis
import threading
import time

class ConcurrencyTestHelper:
    """并发测试辅助工具类"""

    def __init__(self, redis_host='localhost', redis_port=6379, redis_password=None):
        self.r = redis.Redis(
            host=redis_host,
            port=redis_port,
            password=redis_password,
            decode_responses=True
        )

    def acquire_lock(self, lock_name, timeout=10, retry_interval=0.1):
        """
        获取分布式锁

        Args:
            lock_name: 锁名称
            timeout: 超时时间（秒）
            retry_interval: 重试间隔（秒）

        Returns:
            是否获取成功
        """
        lock_key = f'lock:{lock_name}'
        end_time = time.time() + timeout

        while time.time() < end_time:
            if self.r.setnx(lock_key, '1'):
                self.r.expire(lock_key, int(timeout))
                print(f"获取锁成功: {lock_name}")
                return True
            time.sleep(retry_interval)

        print(f"获取锁超时: {lock_name}")
        return False

    def release_lock(self, lock_name):
        """释放分布式锁"""
        lock_key = f'lock:{lock_name}'
        self.r.delete(lock_key)
        print(f"释放锁: {lock_name}")

    def increment_counter(self, counter_name, amount=1):
        """原子计数器（用于统计并发请求数）"""
        return self.r.incrby(f'counter:{counter_name}', amount)

    def get_counter(self, counter_name):
        """获取计数器值"""
        value = self.r.get(f'counter:{counter_name}')
        return int(value) if value else 0

    def reset_counter(self, counter_name):
        """重置计数器"""
        self.r.delete(f'counter:{counter_name}')

    def record_request(self, request_id, status='success'):
        """记录请求状态"""
        key = f'request:{request_id}'
        self.r.hset(key, mapping={
            'status': status,
            'timestamp': time.time()
        })
        self.r.expire(key, 3600)  # 1小时后过期

    def get_request_status(self, request_id):
        """获取请求状态"""
        key = f'request:{request_id}'
        return self.r.hgetall(key)


# 使用示例：并发库存扣减测试
def test_concurrent_deduction(helper, stock_key, user_id):
    """模拟并发库存扣减"""
    # 获取锁
    if helper.acquire_lock(f'stock:{stock_key}'):
        try:
            # 检查库存
            stock = helper.r.get(stock_key)
            if stock and int(stock) > 0:
                # 扣减库存
                helper.r.decr(stock_key)
                helper.increment_counter('success_count')
                print(f"用户 {user_id} 扣减成功，剩余库存: {int(stock) - 1}")
            else:
                helper.increment_counter('fail_count')
                print(f"用户 {user_id} 扣减失败，库存不足")
        finally:
            # 释放锁
            helper.release_lock(f'stock:{stock_key}')
    else:
        helper.increment_counter('timeout_count')
        print(f"用户 {user_id} 获取锁超时")


if __name__ == '__main__':
    helper = ConcurrencyTestHelper()

    # 初始化库存
    helper.r.set('stock:product1', 10)

    # 模拟并发扣减
    threads = []
    for i in range(20):
        t = threading.Thread(
            target=test_concurrent_deduction,
            args=(helper, 'product1', f'user_{i}')
        )
        threads.append(t)
        t.start()

    # 等待所有线程完成
    for t in threads:
        t.join()

    # 输出统计结果
    print(f"\n扣减成功次数: {helper.get_counter('success_count')}")
    print(f"扣减失败次数: {helper.get_counter('fail_count')}")
    print(f"获取锁超时次数: {helper.get_counter('timeout_count')}")
    print(f"最终库存: {helper.r.get('stock:product1')}")
```

---

## 6. Redis可视化工具

### 6.1 常用可视化工具

| 工具名称 | 类型 | 特点 | 推荐指数 |
|---------|------|------|---------|
| RedisInsight | 官方工具 | 功能全面，支持监控和分析 | ★★★★★ |
| RedisDesktopManager | 桌面应用 | 界面美观，操作简单 | ★★★★☆ |
| AnotherRedisDesktopManager | 开源免费 | 轻量级，跨平台 | ★★★★☆ |
| Redis Commander | Web工具 | 基于Web，无需安装 | ★★★☆☆ |
| phpRedisAdmin | Web工具 | PHP实现，功能丰富 | ★★★☆☆ |

### 6.2 RedisInsight（推荐）

RedisInsight是Redis官方提供的免费可视化工具，功能最全面。

**安装方式：**

```bash
# 使用Docker运行
docker run -d --name redisinsight -p 8001:8001 redis/redisinsight:latest

# 访问 http://localhost:8001
```

**主要功能：**

1. **浏览器**：查看和编辑key，支持所有数据类型
2. **分析器**：实时监控Redis命令执行
3. **慢日志**：查看慢查询日志
4. **内存分析**：分析内存使用情况
5. **集群管理**：管理Redis集群
6. **命令行**：内置CLI工具

### 6.3 AnotherRedisDesktopManager

开源免费的Redis桌面管理工具，支持Windows、Mac、Linux。

**下载地址：** https://github.com/qishibo/AnotherRedisDesktopManager/releases

**使用步骤：**

1. 下载并安装对应操作系统的版本
2. 打开软件，点击"New Connection"
3. 填写连接信息：
   - Host: localhost（或远程服务器IP）
   - Port: 6379
   - Password: 密码（如果有）
4. 点击"Test Connection"测试连接
5. 连接成功后即可浏览和管理Redis数据

### 6.4 命令行工具

除了可视化工具，Redis自带的命令行工具也非常强大：

```bash
# 连接Redis
redis-cli

# 连接远程Redis
redis-cli -h 192.168.1.100 -p 6379 -a password

# 监控实时命令
redis-cli MONITOR

# 查看服务器信息
redis-cli INFO

# 查看慢查询日志
redis-cli SLOWLOG GET 10

# 查看客户端连接
redis-cli CLIENT LIST

# 查看key的内存使用
redis-cli MEMORY USAGE mykey

# 扫描key（生产环境推荐）
redis-cli --scan --pattern 'user:*'

# 查看key的过期时间
redis-cli TTL mykey

# 批量删除key（使用xargs）
redis-cli --scan --pattern 'test:*' | xargs redis-cli DEL
```

---

## 7. 最佳实践与注意事项

### 7.1 测试环境配置

```python
# test_config.py
import redis

class RedisConfig:
    """Redis配置类"""

    # 测试环境配置
    TEST = {
        'host': 'localhost',
        'port': 6379,
        'db': 1,  # 使用单独的数据库
        'password': None,
        'decode_responses': True,
        'socket_timeout': 5,
        'socket_connect_timeout': 5,
    }

    # 预发布环境配置
    STAGING = {
        'host': '192.168.1.100',
        'port': 6379,
        'db': 0,
        'password': 'staging_password',
        'decode_responses': True,
        'socket_timeout': 10,
        'socket_connect_timeout': 10,
    }

    @classmethod
    def get_connection(cls, env='test'):
        """获取Redis连接"""
        config = getattr(cls, env.upper(), cls.TEST)
        return redis.Redis(**config)
```

### 7.2 常见问题及解决方案

**问题1：连接超时**

```python
# 解决方案：设置超时时间和重试机制
import redis
from redis.retry import Retry
from redis.backoff import ExponentialBackoff

retry = Retry(ExponentialBackoff(), 3)
r = redis.Redis(
    host='localhost',
    port=6379,
    retry=retry,
    retry_on_timeout=True,
    socket_timeout=5,
    socket_connect_timeout=5
)
```

**问题2：内存溢出**

```python
# 解决方案：设置key的过期时间
r.setex('cache_key', 3600, 'value')  # 1小时后过期

# 批量设置过期时间
pipe = r.pipeline()
for key in r.keys('temp:*'):
    pipe.expire(key, 300)  # 5分钟后过期
pipe.execute()
```

**问题3：编码问题**

```python
# 解决方案：使用decode_responses=True
r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# 或者手动解码
value = r.get('key')
if isinstance(value, bytes):
    value = value.decode('utf-8')
```

### 7.3 性能优化建议

1. **使用连接池**：避免频繁创建和销毁连接
2. **使用Pipeline**：批量执行命令，减少网络往返
3. **避免使用KEYS命令**：生产环境使用SCAN替代
4. **合理设置过期时间**：避免内存无限增长
5. **使用合适的数据类型**：根据场景选择最优的数据类型
6. **避免大key**：单个key的value不要太大（建议小于10KB）
7. **使用批量操作**：MSET/MGET比多次SET/GET更高效

### 7.4 安全注意事项

1. **设置密码**：生产环境必须设置密码
2. **限制访问IP**：使用防火墙限制Redis端口的访问
3. **禁用危险命令**：在配置文件中禁用FLUSHALL、KEYS等命令
4. **使用SSL/TLS**：对敏感数据传输进行加密
5. **定期备份**：配置RDB或AOF持久化

```bash
# redis.conf安全配置
bind 127.0.0.1           # 只监听本地
requirepass yourpassword  # 设置密码
rename-command FLUSHALL ""  # 禁用FLUSHALL
rename-command FLUSHDB ""   # 禁用FLUSHDB
rename-command KEYS ""      # 禁用KEYS
```

---

## 8. 总结

本文档介绍了Redis的基础知识和在测试中的实际应用。对于测试工程师来说，掌握Redis的主要价值在于：

1. **接口测试**：读取验证码、Token管理、缓存验证
2. **自动化测试**：测试数据准备和清理、状态同步
3. **性能测试**：监控Redis性能指标、分析慢查询
4. **问题排查**：查看缓存数据、分析数据一致性

掌握这些技能，可以帮助测试工程师更高效地完成测试工作，提高测试覆盖率和质量。
