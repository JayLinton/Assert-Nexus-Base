# MySQL 必知必会

> 面向测试工程师的 MySQL 实战指南。掌握这些内容足以应对日常测试工作中的数据库验证、数据构造、接口联调等场景。

---

## 一、MySQL 安装（Docker 方式）

Docker 是最省心的安装方式，一条命令即可启动，不污染本机环境。

### 1.1 拉取镜像并启动容器

```bash
# 拉取 MySQL 8.0 镜像
docker pull mysql:8.0

# 启动容器
# -d          后台运行
# -p          端口映射（宿主机3307:容器3306）
# --name      容器名称
# -e          设置环境变量（root密码）
# -v          数据持久化到宿主机目录
docker run -d \
  --name mysql-test \
  -p 3307:3306 \
  -e MYSQL_ROOT_PASSWORD=root123 \
  -v /opt/mysql-data:/var/lib/mysql \
  mysql:8.0 \
  --default-authentication-plugin=mysql_native_password
```

### 1.2 验证容器运行状态

```bash
# 查看容器状态
docker ps | grep mysql-test

# 查看启动日志
docker logs mysql-test

# 进入容器内部的 MySQL 命令行
docker exec -it mysql-test mysql -uroot -proot123
```

### 1.3 常用容器管理命令

```bash
docker stop mysql-test     # 停止
docker start mysql-test    # 启动
docker restart mysql-test  # 重启
docker rm -f mysql-test    # 强制删除容器
```

---

## 二、连接数据库

### 2.1 命令行连接

```bash
# 连接本地 MySQL（默认端口3306）
mysql -uroot -proot123

# 连接指定主机和端口（Docker映射到3307）
mysql -h 127.0.0.1 -P 3307 -uroot -proot123

# 连接后直接指定数据库
mysql -h 127.0.0.1 -P 3307 -uroot -proot123 -D testdb
```

### 2.2 Python 连接（测试脚本常用）

```bash
pip install pymysql
```

```python
import pymysql

conn = pymysql.connect(
    host='127.0.0.1',
    port=3307,
    user='root',
    password='root123',
    database='testdb',
    charset='utf8mb4'
)
cursor = conn.cursor()
cursor.execute("SELECT VERSION()")
print(cursor.fetchone())  # ('8.0.x',)
cursor.close()
conn.close()
```

### 2.3 图形化工具

| 工具         | 说明                         |
| ------------ | ---------------------------- |
| Navicat      | 功能全面，付费               |
| DBeaver      | 开源免费，支持多种数据库     |
| MySQL Workbench | 官方出品，免费            |
| DataGrip     | JetBrains 系列，付费         |

---

## 三、测试环境建库建表（准备练习数据）

后续所有示例均基于以下测试数据，请先执行。

```sql
-- 创建测试数据库
CREATE DATABASE IF NOT EXISTS testdb DEFAULT CHARSET utf8mb4;
USE testdb;

-- 用户表
CREATE TABLE IF NOT EXISTS users (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    username    VARCHAR(50)  NOT NULL,
    email       VARCHAR(100) NOT NULL,
    age         INT,
    city        VARCHAR(50),
    created_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 订单表
CREATE TABLE IF NOT EXISTS orders (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    user_id     INT NOT NULL,
    product     VARCHAR(100) NOT NULL,
    amount      DECIMAL(10,2) NOT NULL,
    status      VARCHAR(20) DEFAULT 'pending',
    order_date  DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- 插入测试数据
INSERT INTO users (username, email, age, city) VALUES
('zhangsan', 'zhangsan@test.com', 28, 'Beijing'),
('lisi',     'lisi@test.com',     32, 'Shanghai'),
('wangwu',   'wangwu@test.com',   25, 'Beijing'),
('zhaoliu',  'zhaoliu@test.com',  35, 'Guangzhou'),
('sunqi',    'sunqi@test.com',    22, 'Shanghai'),
('zhouba',   'zhouba@test.com',   30, 'Shenzhen'),
('wujiu',    'wujiu@test.com',    27, 'Beijing'),
('zhengshi', 'zhengshi@test.com', 40, 'Hangzhou');

INSERT INTO orders (user_id, product, amount, status, order_date) VALUES
(1, 'iPhone 15',     5999.00, 'paid',    '2026-01-10 09:30:00'),
(1, 'AirPods Pro',   1899.00, 'paid',    '2026-02-15 14:20:00'),
(2, 'MacBook Pro',   14999.00,'paid',    '2026-01-20 10:00:00'),
(3, 'iPad Air',      4799.00, 'pending', '2026-03-01 08:15:00'),
(3, 'Apple Watch',   2999.00, 'paid',    '2026-03-05 16:45:00'),
(4, 'iPhone 15',     5999.00, 'refunded','2026-02-28 11:30:00'),
(5, 'AirPods Pro',   1899.00, 'paid',    '2026-04-01 09:00:00'),
(6, 'MacBook Air',   8999.00, 'paid',    '2026-03-15 13:20:00'),
(7, 'iPhone 15',     5999.00, 'pending', '2026-04-10 15:30:00'),
(8, 'iPad Pro',      6799.00, 'paid',    '2026-01-25 10:45:00'),
(1, 'MacBook Air',   8999.00, 'paid',    '2026-05-01 09:10:00'),
(2, 'Apple Watch',   2999.00, 'pending', '2026-05-10 14:00:00');
```

---

## 四、基本查询（SELECT / WHERE / ORDER BY / LIMIT）

### 4.1 SELECT 基础

```sql
-- 查询所有列
SELECT * FROM users;

-- 查询指定列
SELECT username, email, city FROM users;

-- 别名：让结果列名更易读（测试报告中常用）
SELECT
    username  AS 用户名,
    email     AS 邮箱,
    city      AS 城市
FROM users;

-- 去重：查看有哪些城市
SELECT DISTINCT city FROM users;

-- 计算列：展示订单的折扣价（测试数据核对场景）
SELECT
    product,
    amount           AS 原价,
    amount * 0.8     AS 折后价
FROM orders;
```

### 4.2 WHERE 条件过滤

```sql
-- 等值查询：查找北京的用户
SELECT * FROM users WHERE city = 'Beijing';

-- 不等条件：年龄大于30的用户
SELECT * FROM users WHERE age > 30;

-- 范围查询：年龄在25到35之间
SELECT * FROM users WHERE age BETWEEN 25 AND 35;

-- IN 集合：北京或上海的用户
SELECT * FROM users WHERE city IN ('Beijing', 'Shanghai');

-- LIKE 模糊匹配：邮箱以 test.com 结尾
SELECT * FROM users WHERE email LIKE '%@test.com';

-- LIKE 模糊匹配：用户名以 zhang 开头
SELECT * FROM users WHERE username LIKE 'zhang%';

-- IS NULL / IS NOT NULL
SELECT * FROM users WHERE age IS NULL;

-- 多条件组合（AND / OR）
SELECT * FROM users
WHERE city = 'Beijing' AND age >= 28;

SELECT * FROM users
WHERE city = 'Beijing' OR city = 'Shanghai';

-- NOT 取反：不是北京的用户
SELECT * FROM users WHERE NOT city = 'Beijing';

-- 测试场景：查找状态为 pending 的待处理订单
SELECT * FROM orders WHERE status = 'pending';

-- 测试场景：查找金额大于5000的已支付订单
SELECT * FROM orders
WHERE amount > 5000 AND status = 'paid';
```

### 4.3 ORDER BY 排序

```sql
-- 按年龄升序（默认ASC）
SELECT * FROM users ORDER BY age;

-- 按年龄降序
SELECT * FROM users ORDER BY age DESC;

-- 多字段排序：先按城市升序，再按年龄降序
SELECT * FROM users ORDER BY city ASC, age DESC;

-- 测试场景：按订单金额降序，快速定位大额订单
SELECT * FROM orders ORDER BY amount DESC;

-- 测试场景：按下单时间排序，确认数据的时间顺序
SELECT * FROM orders ORDER BY order_date DESC;
```

### 4.4 LIMIT 分页

```sql
-- 只取前3条
SELECT * FROM users LIMIT 3;

-- 分页：跳过前3条，取3条（第2页，每页3条）
SELECT * FROM users LIMIT 3 OFFSET 3;

-- 简写语法：LIMIT offset, count
SELECT * FROM users LIMIT 3, 3;

-- 测试场景：验证分页接口返回的数据是否正确
-- 假设接口返回第1页，每页5条
SELECT * FROM orders ORDER BY id LIMIT 5 OFFSET 0;
-- 第2页
SELECT * FROM orders ORDER BY id LIMIT 5 OFFSET 5;

-- 测试场景：取金额最高的1条订单
SELECT * FROM orders ORDER BY amount DESC LIMIT 1;
```

---

## 五、聚合函数（COUNT / SUM / AVG / MAX / MIN / GROUP BY / HAVING）

### 5.1 常用聚合函数

```sql
-- COUNT：统计用户总数
SELECT COUNT(*) AS 用户总数 FROM users;

-- COUNT：统计已支付订单数
SELECT COUNT(*) AS 已支付订单数 FROM orders WHERE status = 'paid';

-- SUM：计算所有已支付订单的总金额
SELECT SUM(amount) AS 总金额 FROM orders WHERE status = 'paid';

-- AVG：计算平均订单金额
SELECT AVG(amount) AS 平均金额 FROM orders;

-- MAX / MIN：最大和最小订单金额
SELECT MAX(amount) AS 最高金额, MIN(amount) AS 最低金额 FROM orders;

-- 测试场景：接口返回的统计数据与SQL结果比对
-- 验证接口返回的 totalAmount 字段
SELECT SUM(amount) AS totalAmount FROM orders WHERE status = 'paid';
-- 验证接口返回的 orderCount 字段
SELECT COUNT(*) AS orderCount FROM orders WHERE user_id = 1;
```

### 5.2 GROUP BY 分组

```sql
-- 按城市统计用户数量
SELECT city, COUNT(*) AS 用户数 FROM users GROUP BY city;

-- 按订单状态统计订单数量和总金额
SELECT
    status,
    COUNT(*)    AS 订单数,
    SUM(amount) AS 总金额
FROM orders
GROUP BY status;

-- 按用户统计订单数和消费总额
SELECT
    user_id,
    COUNT(*)    AS 订单数,
    SUM(amount) AS 消费总额
FROM orders
GROUP BY user_id;

-- 按用户和状态分组
SELECT
    user_id,
    status,
    COUNT(*) AS 订单数
FROM orders
GROUP BY user_id, status;
```

### 5.3 HAVING 过滤分组结果

```sql
-- 找出订单数 >= 2 的用户（HAVING 在 GROUP BY 之后过滤）
SELECT
    user_id,
    COUNT(*)    AS 订单数,
    SUM(amount) AS 消费总额
FROM orders
GROUP BY user_id
HAVING COUNT(*) >= 2;

-- 找出消费总额超过 8000 的用户
SELECT
    user_id,
    SUM(amount) AS 消费总额
FROM orders
WHERE status = 'paid'
GROUP BY user_id
HAVING SUM(amount) > 8000;

-- WHERE 与 HAVING 的区别
-- WHERE  ：分组前过滤行（不能用聚合函数）
-- HAVING ：分组后过滤组（可以用聚合函数）

-- 测试场景：验证"消费排行榜"接口
-- 前端展示消费TOP3用户
SELECT
    user_id,
    SUM(amount) AS total_spent
FROM orders
WHERE status = 'paid'
GROUP BY user_id
ORDER BY total_spent DESC
LIMIT 3;
```

---

## 六、多表查询（JOIN / 子查询）

### 6.1 JOIN 连接查询

```sql
-- INNER JOIN（内连接）：只返回两表都匹配的行
-- 查询订单及对应的用户名
SELECT
    o.id         AS 订单ID,
    u.username   AS 用户名,
    o.product    AS 商品,
    o.amount     AS 金额,
    o.status     AS 状态
FROM orders o
INNER JOIN users u ON o.user_id = u.id;

-- LEFT JOIN（左连接）：返回左表全部行，右表无匹配则为NULL
-- 查询所有用户及其订单（包括没有订单的用户）
SELECT
    u.username,
    o.id         AS order_id,
    o.product
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;

-- 测试场景：找出没有任何订单的用户（数据完整性检查）
SELECT u.username
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.id IS NULL;

-- RIGHT JOIN（右连接）：返回右表全部行
-- 本例中与 INNER JOIN 结果一致（外键约束保证了订单必须有对应用户）
SELECT
    u.username,
    o.product,
    o.amount
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;

-- 多表 JOIN：查询订单详情，同时关联用户信息
SELECT
    u.username,
    u.city,
    o.product,
    o.amount,
    o.status,
    o.order_date
FROM orders o
INNER JOIN users u ON o.user_id = u.id
WHERE o.status = 'paid'
ORDER BY o.amount DESC;

-- 测试场景：验证"我的订单"页面数据
-- 接口返回某用户的订单列表，用SQL比对
SELECT
    o.id,
    o.product,
    o.amount,
    o.status,
    o.order_date
FROM orders o
WHERE o.user_id = 1
ORDER BY o.order_date DESC;
```

### 6.2 子查询

```sql
-- 标量子查询：查找金额高于平均值的订单
SELECT * FROM orders
WHERE amount > (SELECT AVG(amount) FROM orders);

-- IN 子查询：查找在北京且有订单的用户
SELECT * FROM users
WHERE city = 'Beijing'
  AND id IN (SELECT DISTINCT user_id FROM orders);

-- NOT IN 子查询：查找没有订单的用户
SELECT * FROM users
WHERE id NOT IN (SELECT DISTINCT user_id FROM orders);

-- EXISTS 子查询：等价于 IN，但大数据量时性能更好
SELECT * FROM users u
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
);

-- 派生表（FROM 子查询）：先聚合再关联
SELECT
    u.username,
    t.订单数,
    t.消费总额
FROM (
    SELECT user_id, COUNT(*) AS 订单数, SUM(amount) AS 消费总额
    FROM orders
    GROUP BY user_id
) t
INNER JOIN users u ON t.user_id = u.id
ORDER BY t.消费总额 DESC;

-- 测试场景：找出消费金额最高的用户是谁
SELECT username FROM users
WHERE id = (
    SELECT user_id FROM orders
    WHERE status = 'paid'
    GROUP BY user_id
    ORDER BY SUM(amount) DESC
    LIMIT 1
);
```

---

## 七、数据操作（INSERT / UPDATE / DELETE）

> **重要提示**：在生产环境执行写操作前，务必先用 SELECT 确认影响范围，或在事务中执行后 ROLLBACK 验证。

### 7.1 INSERT 插入数据

```sql
-- 插入单条数据
INSERT INTO users (username, email, age, city)
VALUES ('newuser', 'newuser@test.com', 26, 'Chengdu');

-- 插入多条数据
INSERT INTO users (username, email, age, city) VALUES
('test01', 'test01@test.com', 23, 'Wuhan'),
('test02', 'test02@test.com', 31, 'Nanjing');

-- INSERT ... SELECT：从查询结果插入
-- 将北京用户复制到一个临时表
CREATE TABLE IF NOT EXISTS users_beijing AS
SELECT * FROM users WHERE city = 'Beijing';

-- 测试场景：构造测试数据
INSERT INTO orders (user_id, product, amount, status)
VALUES (1, 'Test Product', 99.99, 'pending');
```

### 7.2 UPDATE 更新数据

```sql
-- 更新单条记录
UPDATE users SET age = 29 WHERE username = 'zhangsan';

-- 更新多条记录
UPDATE users SET city = 'Beijing' WHERE city IN ('Shanghai', 'Guangzhou');

-- 基于条件更新订单状态
UPDATE orders SET status = 'paid' WHERE id = 4;

-- 测试场景：模拟订单状态流转
-- pending -> paid -> shipped -> completed
UPDATE orders SET status = 'paid' WHERE id = 7;

-- 测试场景：批量修改测试数据
UPDATE orders SET amount = amount * 0.9 WHERE status = 'pending';
```

### 7.3 DELETE 删除数据

```sql
-- 删除指定记录
DELETE FROM users WHERE username = 'newuser';

-- 删除符合条件的记录
DELETE FROM orders WHERE status = 'refunded';

-- 清空表数据（保留表结构，重置自增ID）
TRUNCATE TABLE users_beijing;

-- 测试场景：测试前清理脏数据
DELETE FROM orders WHERE user_id = 999;
```

### 7.4 安全操作习惯

```sql
-- 习惯1：先用 SELECT 确认要操作的数据范围
SELECT * FROM orders WHERE status = 'refunded';  -- 先看
DELETE FROM orders WHERE status = 'refunded';     -- 再删

-- 习惯2：用事务包裹危险操作
START TRANSACTION;
UPDATE orders SET status = 'paid' WHERE user_id = 1;
-- 检查结果是否正确
SELECT * FROM orders WHERE user_id = 1;
-- 正确则提交，否则回滚
COMMIT;   -- 或 ROLLBACK;

-- 习惯3：开启安全模式（防止不带WHERE的UPDATE/DELETE）
SET SQL_SAFE_UPDATES = 1;
```

---

## 八、表结构操作（CREATE / ALTER / DROP）

### 8.1 CREATE 创建表

```sql
-- 创建完整的用户操作日志表
CREATE TABLE IF NOT EXISTS user_logs (
    id          BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id     INT NOT NULL,
    action      VARCHAR(50)  NOT NULL COMMENT '操作类型：login/logout/order',
    detail      TEXT         COMMENT '操作详情',
    ip_address  VARCHAR(45)  COMMENT 'IPv4/IPv6',
    created_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户操作日志表';
```

### 8.2 ALTER 修改表结构

```sql
-- 添加字段
ALTER TABLE users ADD COLUMN phone VARCHAR(20) AFTER email;

-- 修改字段类型
ALTER TABLE users MODIFY COLUMN phone VARCHAR(30);

-- 修改字段名
ALTER TABLE users CHANGE COLUMN phone mobile VARCHAR(30);

-- 删除字段
ALTER TABLE users DROP COLUMN mobile;

-- 添加索引
ALTER TABLE users ADD INDEX idx_city (city);

-- 删除索引
ALTER TABLE users DROP INDEX idx_city;

-- 添加唯一约束
ALTER TABLE users ADD UNIQUE INDEX uk_email (email);

-- 修改表名
-- ALTER TABLE user_logs RENAME TO audit_logs;
```

### 8.3 DROP 删除表

```sql
-- 删除表（谨慎操作）
DROP TABLE IF EXISTS users_beijing;

-- 测试场景：测试结束后清理临时表
DROP TABLE IF EXISTS temp_test_data;
```

### 8.4 查看表结构信息

```sql
-- 查看建表语句
SHOW CREATE TABLE users\G

-- 查看表字段信息
DESC users;

-- 查看表的索引
SHOW INDEX FROM users;

-- 查看当前数据库所有表
SHOW TABLES;
```

---

## 九、索引基础

索引是数据库性能优化的核心。作为测试工程师，理解索引有助于分析慢查询、验证接口性能。

### 9.1 索引类型

| 类型           | 说明                                   | 适用场景           |
| -------------- | -------------------------------------- | ------------------ |
| 主键索引       | PRIMARY KEY，每张表只能有一个          | 唯一标识记录       |
| 唯一索引       | UNIQUE INDEX，值不能重复               | 邮箱、手机号等     |
| 普通索引       | INDEX，加速查询，允许重复值            | 频繁作为查询条件   |
| 组合索引       | 多列组合的索引                         | 多条件联合查询     |
| 全文索引       | FULLTEXT INDEX，用于文本搜索           | 文章内容搜索       |

### 9.2 创建索引

```sql
-- 普通索引
CREATE INDEX idx_city ON users(city);

-- 唯一索引
CREATE UNIQUE INDEX uk_email ON users(email);

-- 组合索引（最左前缀原则）
-- 索引 (city, age) 可以被以下查询使用：
--   WHERE city = 'Beijing'
--   WHERE city = 'Beijing' AND age > 25
-- 不能被以下查询使用：
--   WHERE age > 25  （跳过了最左列 city）
CREATE INDEX idx_city_age ON users(city, age);

-- 在建表时创建索引
CREATE TABLE products (
    id       INT PRIMARY KEY AUTO_INCREMENT,
    name     VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    price    DECIMAL(10,2),
    INDEX idx_category (category),
    INDEX idx_name_category (name, category)
);
```

### 9.3 EXPLAIN 查看执行计划

```sql
-- 查看查询是否命中索引
EXPLAIN SELECT * FROM users WHERE city = 'Beijing';

-- 关注字段：
-- type  ：ALL(全表扫描) < index < range < ref < eq_ref < const
-- key   ：实际使用的索引名，NULL 表示没用索引
-- rows  ：预估扫描行数，越小越好
-- Extra ：Using index(覆盖索引)、Using filesort(文件排序，需优化)

-- 对比：不走索引 vs 走索引
EXPLAIN SELECT * FROM users WHERE city = 'Beijing';       -- 走索引
EXPLAIN SELECT * FROM users WHERE age > 25;               -- 可能不走索引
EXPLAIN SELECT * FROM users WHERE city = 'Beijing' AND age > 25; -- 走组合索引
```

### 9.4 索引使用注意事项

```sql
-- 注意1：函数操作会导致索引失效
-- 错误写法（索引失效）
SELECT * FROM users WHERE YEAR(created_at) = 2026;
-- 正确写法
SELECT * FROM users WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01';

-- 注意2：LIKE 以通配符开头会导致索引失效
-- 索引失效
SELECT * FROM users WHERE username LIKE '%zhang%';
-- 可以走索引
SELECT * FROM users WHERE username LIKE 'zhang%';

-- 注意3：类型不匹配会导致索引失效
-- phone 是 VARCHAR，传数字会导致隐式转换
-- 索引失效
SELECT * FROM users WHERE phone = 13800138000;
-- 走索引
SELECT * FROM users WHERE phone = '13800138000';

-- 注意4：OR 条件中有一个字段没有索引，则整个条件不走索引
```

---

## 十、事务基础

事务保证一组操作要么全部成功，要么全部失败，是数据一致性的重要保障。

### 10.1 事务的 ACID 特性

| 特性             | 说明                                           |
| ---------------- | ---------------------------------------------- |
| 原子性（Atomicity）   | 事务中的操作要么全部完成，要么全部不完成     |
| 一致性（Consistency） | 事务前后数据保持一致状态                     |
| 隔离性（Isolation）   | 多个事务并发执行时互不干扰                   |
| 持久性（Durability）  | 事务提交后数据永久保存                       |

### 10.2 基本事务操作

```sql
-- 开启事务
START TRANSACTION;

-- 执行一系列操作
-- 场景：用户下单扣库存（简化版）
INSERT INTO orders (user_id, product, amount, status)
VALUES (1, 'MacBook Pro', 14999.00, 'pending');

-- 检查结果
SELECT * FROM orders WHERE user_id = 1 ORDER BY id DESC LIMIT 1;

-- 确认无误，提交事务
COMMIT;

-- 如果发现数据有误，回滚事务
-- ROLLBACK;
```

### 10.3 事务回滚示例

```sql
-- 场景：模拟转账操作（A给B转100元）
-- 假设有账户表
CREATE TABLE IF NOT EXISTS accounts (
    id      INT PRIMARY KEY AUTO_INCREMENT,
    name    VARCHAR(50) NOT NULL,
    balance DECIMAL(10,2) NOT NULL DEFAULT 0
);

INSERT INTO accounts (name, balance) VALUES
('Account A', 1000.00),
('Account B', 500.00);

-- 正常转账流程
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE name = 'Account A';
UPDATE accounts SET balance = balance + 100 WHERE name = 'Account B';
-- 验证结果
SELECT * FROM accounts;
COMMIT;

-- 异常回滚流程
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE name = 'Account A';
-- 发现异常，回滚所有操作
ROLLBACK;
-- 验证：余额未变化
SELECT * FROM accounts;
```

### 10.4 保存点（SAVEPOINT）

```sql
-- 场景：批量操作中部分失败时回滚到指定节点
START TRANSACTION;

INSERT INTO orders (user_id, product, amount, status)
VALUES (1, 'Product A', 100.00, 'pending');
SAVEPOINT sp1;

INSERT INTO orders (user_id, product, amount, status)
VALUES (1, 'Product B', 200.00, 'pending');
SAVEPOINT sp2;

INSERT INTO orders (user_id, product, amount, status)
VALUES (1, 'Product C', -50.00, 'pending');  -- 金额异常

-- 回滚到 sp2，保留前两条订单
ROLLBACK TO sp2;

-- 提交剩余操作
COMMIT;
```

### 10.5 事务隔离级别

```sql
-- 查看当前隔离级别
SELECT @@transaction_isolation;

-- MySQL 默认隔离级别：REPEATABLE READ（可重复读）
-- 四种隔离级别（从低到高）：
-- READ UNCOMMITTED  读未提交（可能出现脏读）
-- READ COMMITTED    读提交  （可能出现不可重复读）
-- REPEATABLE READ   可重复读（MySQL默认，可能出现幻读）
-- SERIALIZABLE      串行化  （最安全，性能最差）

-- 设置隔离级别（当前会话）
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- 测试场景：验证并发场景下的数据一致性
-- 会话1                          -- 会话2
START TRANSACTION;               START TRANSACTION;
SELECT balance FROM accounts;    --
WHERE name = 'Account A';       UPDATE accounts SET balance = 0
-- 看到1000                       WHERE name = 'Account A';
                                 COMMIT;
SELECT balance FROM accounts;    --
WHERE name = 'Account A';       --
-- REPEATABLE READ 下仍看到1000   --
COMMIT;                          --
```

---

## 十一、常用 SQL 技巧（测试场景）

### 11.1 数据验证常用查询

```sql
-- 检查数据是否重复
SELECT username, COUNT(*) AS cnt
FROM users
GROUP BY username
HAVING cnt > 1;

-- 检查外键关联完整性（孤儿数据）
SELECT o.id, o.user_id
FROM orders o
LEFT JOIN users u ON o.user_id = u.id
WHERE u.id IS NULL;

-- 检查必填字段是否有空值
SELECT * FROM users WHERE username IS NULL OR email IS NULL;

-- 统计某字段的值分布
SELECT status, COUNT(*) AS cnt
FROM orders
GROUP BY status
ORDER BY cnt DESC;
```

### 11.2 测试数据构造

```sql
-- 批量插入测试数据（利用存储过程）
DELIMITER //
CREATE PROCEDURE generate_test_orders(IN num INT)
BEGIN
    DECLARE i INT DEFAULT 0;
    WHILE i < num DO
        INSERT INTO orders (user_id, product, amount, status)
        VALUES (
            FLOOR(1 + RAND() * 8),
            CONCAT('Product_', FLOOR(RAND() * 100)),
            ROUND(RAND() * 10000, 2),
            ELT(FLOOR(1 + RAND() * 3), 'pending', 'paid', 'refunded')
        );
        SET i = i + 1;
    END WHILE;
END //
DELIMITER ;

-- 调用：生成100条测试订单
CALL generate_test_orders(100);
```

### 11.3 常用系统函数

```sql
-- 当前时间
SELECT NOW();

-- 日期格式化
SELECT DATE_FORMAT(order_date, '%Y-%m-%d') AS 日期 FROM orders;

-- 字符串拼接
SELECT CONCAT(username, ' - ', city) AS 用户信息 FROM users;

-- 条件判断
SELECT
    product,
    amount,
    CASE
        WHEN amount >= 10000 THEN '高价'
        WHEN amount >= 5000  THEN '中价'
        ELSE '低价'
    END AS 价格区间
FROM orders;

-- IFNULL：处理空值
SELECT username, IFNULL(age, 0) AS age FROM users;
```

---

## 十二、速查表

### SQL 执行顺序

```
FROM        -- 确定数据来源
JOIN        -- 连接表
WHERE       -- 行级过滤
GROUP BY    -- 分组
HAVING      -- 组级过滤
SELECT      -- 选择列
DISTINCT    -- 去重
ORDER BY    -- 排序
LIMIT       -- 分页
```

### 常用数据类型

| 类型          | 说明                     | 示例                     |
| ------------- | ------------------------ | ------------------------ |
| INT           | 整数                     | id, age, quantity        |
| BIGINT        | 大整数                   | 日志ID、雪花ID           |
| DECIMAL(M,D)  | 精确小数                 | 金额 amount              |
| VARCHAR(N)    | 变长字符串               | 用户名、邮箱             |
| TEXT          | 长文本                   | 日志详情、备注           |
| DATETIME      | 日期时间                 | created_at, order_date   |
| DATE          | 日期                     | birthday                 |
| TINYINT       | 小整数（常用于状态标记） | is_deleted, status       |
| ENUM          | 枚举                     | gender: 'M','F'          |

### 运算符速查

| 类别     | 运算符                                      |
| -------- | ------------------------------------------- |
| 比较     | `=`, `!=`, `<>`, `>`, `<`, `>=`, `<=`      |
| 范围     | `BETWEEN ... AND ...`, `IN (...)`, `NOT IN` |
| 模糊     | `LIKE '%abc'`, `LIKE 'abc%'`               |
| 空值     | `IS NULL`, `IS NOT NULL`                    |
| 逻辑     | `AND`, `OR`, `NOT`                          |
| 存在     | `EXISTS`, `NOT EXISTS`                      |

---

> **总结**：作为测试工程师，SQL 的核心使用场景包括：(1) 通过查询验证接口返回数据的正确性；(2) 构造测试数据；(3) 分析慢查询和性能问题；(4) 排查线上数据异常。熟练掌握以上内容即可覆盖绝大多数测试场景。
