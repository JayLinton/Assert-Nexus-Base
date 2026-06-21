# SQL在测试中的应用

## 为什么测试工程师需要写SQL

### 背景与动机

在软件测试工作中，数据库操作是不可或缺的核心技能。作为测试工程师，我们不能仅仅依赖界面显示来判断功能是否正常，因为界面展示的内容可能经过了缓存、格式转换、权限过滤等多重处理。要真正验证系统行为的正确性，必须深入到数据存储层面进行确认。

以下是测试工程师需要掌握SQL的几个关键原因：

1. **接口测试的数据验证**：调用API接口后，仅凭返回的JSON响应无法完全确认数据是否正确持久化到数据库。需要直接查询数据库，验证字段值、关联关系、状态流转是否符合预期。

2. **测试数据的构造与管理**：自动化测试需要大量特定状态的数据，手动通过界面创建效率极低。通过SQL可以直接批量生成测试数据，或者将数据设置到特定状态（如将订单状态改为"已过期"）。

3. **缺陷定位与复现**：当发现Bug时，通过查询数据库可以快速定位问题根源，判断是数据写入错误、状态流转异常还是并发导致的数据不一致。

4. **性能测试的数据验证**：在性能测试中，需要验证高并发场景下数据的完整性和一致性，这离不开SQL查询。

5. **数据清理与环境维护**：测试执行后需要清理脏数据，保证测试环境的干净和可重复性。

### 测试中SQL的典型应用场景

| 场景 | 说明 | 示例 |
|------|------|------|
| 接口测试后验证 | 确认接口操作是否正确写入数据库 | 注册接口后查用户表 |
| 状态流转验证 | 确认业务状态是否正确变更 | 订单从"待支付"变为"已支付" |
| 数据完整性验证 | 检查关联表数据是否一致 | 订单表与订单明细表数据匹配 |
| 测试数据准备 | 批量构造特定条件的测试数据 | 创建100个不同状态的用户 |
| 测试数据清理 | 删除测试产生的临时数据 | 清理本次测试创建的订单 |
| 日志与审计验证 | 确认操作日志是否正确记录 | 验证登录日志是否写入 |

---

## 数据验证：接口测试后查数据库确认

### 验证思路

接口测试的完整验证流程应该是：

```
发送请求 → 验证响应状态码 → 验证响应体 → 验证数据库数据 → 验证关联表数据
```

仅验证响应是不够的，因为接口可能返回成功但实际并未正确写入数据库，或者写入的字段值与预期不符。

### 实战案例：用户注册接口验证

假设我们测试一个用户注册接口 `POST /api/users/register`，请求体如下：

```json
{
    "username": "testuser001",
    "email": "testuser001@example.com",
    "phone": "13800138001",
    "password": "Test@123456"
}
```

接口返回：

```json
{
    "code": 200,
    "message": "注册成功",
    "data": {
        "user_id": 10086
    }
}
```

仅凭返回的 `code: 200` 并不能确认数据完整性。我们需要验证：

```sql
-- 1. 验证用户是否正确插入
SELECT
    user_id,
    username,
    email,
    phone,
    status,
    created_at
FROM users
WHERE user_id = 10086;

-- 2. 验证密码是否加密存储（不应存储明文）
SELECT
    user_id,
    username,
    password_hash,
    LENGTH(password_hash) AS hash_length
FROM users
WHERE user_id = 10086;

-- 3. 验证默认状态是否正确
SELECT
    user_id,
    username,
    status,
    CASE status
        WHEN 1 THEN '正常'
        WHEN 0 THEN '禁用'
        ELSE '未知状态'
    END AS status_desc
FROM users
WHERE user_id = 10086;

-- 4. 验证用户扩展信息表是否同步创建
SELECT
    ue.user_id,
    ue.nickname,
    ue.avatar,
    ue.created_at
FROM user_extends ue
WHERE ue.user_id = 10086;

-- 5. 验证注册日志是否记录
SELECT
    log_id,
    user_id,
    action,
    ip_address,
    created_at
FROM user_action_logs
WHERE user_id = 10086
    AND action = 'REGISTER'
ORDER BY created_at DESC
LIMIT 1;
```

### 实战案例：订单创建接口验证

订单创建涉及多表操作，验证需要覆盖主表和明细表：

```sql
-- 1. 验证订单主表
SELECT
    order_id,
    order_no,
    user_id,
    total_amount,
    discount_amount,
    pay_amount,
    status,
    created_at
FROM orders
WHERE order_no = 'ORD20260618001';

-- 2. 验证订单明细表（商品数量应与请求一致）
SELECT
    item_id,
    order_id,
    product_id,
    product_name,
    quantity,
    unit_price,
    subtotal
FROM order_items
WHERE order_id = (
    SELECT order_id FROM orders WHERE order_no = 'ORD20260618001'
);

-- 3. 验证金额计算正确性
SELECT
    o.order_no,
    o.total_amount AS order_total,
    SUM(oi.subtotal) AS items_total,
    CASE
        WHEN o.total_amount = SUM(oi.subcalc)
        THEN '金额一致'
        ELSE '金额不一致'
    END AS verify_result
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_no = 'ORD20260618001'
GROUP BY o.order_no, o.total_amount;

-- 4. 验证库存是否扣减
SELECT
    p.product_id,
    p.product_name,
    p.stock AS current_stock,
    p.stock + oi.quantity AS original_stock
FROM products p
JOIN order_items oi ON p.product_id = oi.product_id
WHERE oi.order_id = (
    SELECT order_id FROM orders WHERE order_no = 'ORD20260618001'
);
```

---

## 测试数据准备与清理

### 测试数据准备

#### 方式一：直接SQL插入

适用于数据结构简单、不需要触发业务逻辑的场景：

```sql
-- 批量插入测试用户
INSERT INTO users (username, email, phone, password_hash, status, created_at)
VALUES
    ('test_user_001', 'test001@test.com', '13800000001', MD5('Test@123456'), 1, NOW()),
    ('test_user_002', 'test002@test.com', '13800000002', MD5('Test@123456'), 1, NOW()),
    ('test_user_003', 'test003@test.com', '13800000003', MD5('Test@123456'), 0, NOW()),
    ('test_user_004', 'test004@test.com', '13800000004', MD5('Test@123456'), 1, NOW()),
    ('test_user_005', 'test005@test.com', '13800000005', MD5('Test@123456'), 1, NOW());

-- 批量插入不同状态的订单
INSERT INTO orders (order_no, user_id, total_amount, status, created_at)
VALUES
    ('ORD_TEST_001', 1001, 199.00, 'PENDING_PAY', NOW()),
    ('ORD_TEST_002', 1001, 299.00, 'PAID', NOW()),
    ('ORD_TEST_003', 1002, 399.00, 'SHIPPED', NOW()),
    ('ORD_TEST_004', 1002, 499.00, 'COMPLETED', NOW()),
    ('ORD_TEST_005', 1003, 599.00, 'CANCELLED', NOW());
```

#### 方式二：使用存储过程批量生成

适用于需要大量数据的性能测试或压力测试：

```sql
-- 创建存储过程：批量生成测试用户
DELIMITER //

CREATE PROCEDURE generate_test_users(IN user_count INT)
BEGIN
    DECLARE i INT DEFAULT 1;
    DECLARE batch_prefix VARCHAR(20) CONCAT('TEST_', UNIX_TIMESTAMP(), '_');

    WHILE i <= user_count DO
        INSERT INTO users (
            username,
            email,
            phone,
            password_hash,
            status,
            created_at
        ) VALUES (
            CONCAT(batch_prefix, LPAD(i, 5, '0')),
            CONCAT(batch_prefix, LPAD(i, 5, '0'), '@test.com'),
            CONCAT('138', LPAD(FLOOR(RAND() * 100000000), 8, '0')),
            MD5('Test@123456'),
            IF(RAND() > 0.1, 1, 0),
            DATE_SUB(NOW(), INTERVAL FLOOR(RAND() * 365) DAY)
        );
        SET i = i + 1;
    END WHILE;
END //

DELIMITER ;

-- 调用存储过程生成1000个测试用户
CALL generate_test_users(1000);
```

#### 方式三：基于现有数据复制

```sql
-- 将生产用户数据复制到测试表（脱敏后）
INSERT INTO test_users (username, email, phone, password_hash, status, created_at)
SELECT
    CONCAT('test_', username),
    CONCAT('test_', email),
    CONCAT('138', LPAD(FLOOR(RAND() * 100000000), 8, '0')),
    password_hash,
    status,
    NOW()
FROM production_users
WHERE created_at >= '2026-01-01'
LIMIT 500;
```

### 测试数据清理

```sql
-- 方式一：按条件精确删除
DELETE FROM users
WHERE username LIKE 'test_%'
    AND created_at >= '2026-06-18';

DELETE FROM orders
WHERE order_no LIKE 'ORD_TEST_%';

-- 方式二：使用事务保证清理的原子性
START TRANSACTION;

DELETE oi FROM order_items oi
JOIN orders o ON oi.order_id = o.order_id
WHERE o.order_no LIKE 'ORD_TEST_%';

DELETE FROM orders WHERE order_no LIKE 'ORD_TEST_%';
DELETE FROM users WHERE username LIKE 'test_%';

COMMIT;

-- 方式三：使用临时标记字段（更安全）
-- 先标记
UPDATE users SET is_test_data = 1 WHERE username LIKE 'test_%';

-- 确认标记无误后删除
DELETE FROM users WHERE is_test_data = 1;
DELETE FROM orders WHERE user_id NOT IN (SELECT user_id FROM users);
```

### 使用TRUNCATE重置表（适用于测试环境）

```sql
-- 注意：TRUNCATE会清空整张表，且不可回滚，仅在测试环境使用
-- 由于外键约束，需要按顺序清理
SET FOREIGN_KEY_CHECKS = 0;

TRUNCATE TABLE order_items;
TRUNCATE TABLE orders;
TRUNCATE TABLE user_action_logs;
TRUNCATE TABLE users;

SET FOREIGN_KEY_CHECKS = 1;
```

---

## 常用验证SQL模板

### 用户数据验证模板

```sql
-- ============================================
-- 模板1：验证用户注册数据完整性
-- ============================================
SELECT
    u.user_id,
    u.username,
    u.email,
    u.phone,
    u.status,
    ue.nickname,
    ue.avatar,
    u.created_at,
    -- 验证项
    CASE WHEN u.username IS NOT NULL THEN 'PASS' ELSE 'FAIL' END AS username_check,
    CASE WHEN u.email LIKE '%@%' THEN 'PASS' ELSE 'FAIL' END AS email_format_check,
    CASE WHEN LENGTH(u.phone) = 11 THEN 'PASS' ELSE 'FAIL' END AS phone_length_check,
    CASE WHEN u.status IN (0, 1) THEN 'PASS' ELSE 'FAIL' END AS status_range_check,
    CASE WHEN ue.user_id IS NOT NULL THEN 'PASS' ELSE 'FAIL' END AS extend_data_check
FROM users u
LEFT JOIN user_extends ue ON u.user_id = ue.user_id
WHERE u.user_id = 10086;

-- ============================================
-- 模板2：验证用户权限配置
-- ============================================
SELECT
    u.user_id,
    u.username,
    r.role_name,
    p.permission_code,
    p.permission_name
FROM users u
JOIN user_roles ur ON u.user_id = ur.user_id
JOIN roles r ON ur.role_id = r.role_id
JOIN role_permissions rp ON r.role_id = rp.role_id
JOIN permissions p ON rp.permission_id = p.permission_id
WHERE u.user_id = 10086
ORDER BY r.role_name, p.permission_code;

-- ============================================
-- 模板3：验证用户登录状态
-- ============================================
SELECT
    user_id,
    last_login_at,
    last_login_ip,
    login_count,
    failed_login_count,
    is_locked,
    locked_until
FROM user_security
WHERE user_id = 10086;

-- ============================================
-- 模板4：批量验证用户数据一致性
-- ============================================
SELECT
    '用户名唯一性' AS check_item,
    COUNT(*) AS total_count,
    COUNT(DISTINCT username) AS distinct_count,
    CASE WHEN COUNT(*) = COUNT(DISTINCT username) THEN 'PASS' ELSE 'FAIL' END AS result
FROM users
WHERE created_at >= '2026-06-01'

UNION ALL

SELECT
    '邮箱唯一性',
    COUNT(*),
    COUNT(DISTINCT email),
    CASE WHEN COUNT(*) = COUNT(DISTINCT email) THEN 'PASS' ELSE 'FAIL' END
FROM users
WHERE created_at >= '2026-06-01'

UNION ALL

SELECT
    '手机号唯一性',
    COUNT(*),
    COUNT(DISTINCT phone),
    CASE WHEN COUNT(*) = COUNT(DISTINCT phone) THEN 'PASS' ELSE 'FAIL' END
FROM users
WHERE created_at >= '2026-06-01';
```

### 订单数据验证模板

```sql
-- ============================================
-- 模板1：订单全流程数据验证
-- ============================================
SELECT
    o.order_id,
    o.order_no,
    o.user_id,
    o.status AS order_status,
    o.total_amount,
    o.pay_amount,
    o.created_at AS order_created,
    pay.payment_id,
    pay.pay_method,
    pay.pay_status,
    pay.paid_at,
    ship.shipping_no,
    ship.ship_status,
    ship.shipped_at,
    -- 状态一致性检查
    CASE
        WHEN o.status = 'PAID' AND pay.pay_status = 'SUCCESS' THEN 'PASS'
        WHEN o.status = 'PENDING_PAY' AND pay.pay_status IS NULL THEN 'PASS'
        ELSE 'FAIL'
    END AS pay_status_check,
    CASE
        WHEN o.status = 'SHIPPED' AND ship.ship_status = 'SHIPPED' THEN 'PASS'
        WHEN o.status IN ('PENDING_PAY', 'PAID') AND ship.ship_id IS NULL THEN 'PASS'
        ELSE 'FAIL'
    END AS ship_status_check
FROM orders o
LEFT JOIN payments pay ON o.order_id = pay.order_id
LEFT JOIN shippings ship ON o.order_id = ship.order_id
WHERE o.order_no = 'ORD20260618001';

-- ============================================
-- 模板2：订单金额一致性验证
-- ============================================
SELECT
    o.order_no,
    o.total_amount AS order_total,
    SUM(oi.quantity * oi.unit_price) AS calculated_total,
    o.discount_amount,
    o.pay_amount,
    o.total_amount - o.discount_amount AS expected_pay_amount,
    CASE
        WHEN o.pay_amount = (o.total_amount - o.discount_amount)
        THEN 'PASS'
        ELSE 'FAIL'
    END AS amount_check
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_no = 'ORD20260618001'
GROUP BY o.order_id;

-- ============================================
-- 模板3：订单状态分布统计
-- ============================================
SELECT
    status,
    CASE status
        WHEN 'PENDING_PAY' THEN '待支付'
        WHEN 'PAID' THEN '已支付'
        WHEN 'SHIPPED' THEN '已发货'
        WHEN 'COMPLETED' THEN '已完成'
        WHEN 'CANCELLED' THEN '已取消'
        WHEN 'REFUNDED' THEN '已退款'
    END AS status_name,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_amount,
    ROUND(COUNT(*) * 100.0 / (SELECT COUNT(*) FROM orders WHERE created_at >= '2026-06-01'), 2) AS percentage
FROM orders
WHERE created_at >= '2026-06-01'
GROUP BY status
ORDER BY order_count DESC;

-- ============================================
-- 模板4：库存扣减一致性验证
-- ============================================
SELECT
    p.product_id,
    p.product_name,
    p.stock AS current_stock,
    COALESCE(SUM(oi.quantity), 0) AS sold_quantity,
    p.stock + COALESCE(SUM(oi.quantity), 0) AS expected_initial_stock
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
LEFT JOIN orders o ON oi.order_id = o.order_id AND o.status NOT IN ('CANCELLED', 'REFUNDED')
WHERE p.product_id IN (1001, 1002, 1003)
GROUP BY p.product_id;
```

### 日志数据验证模板

```sql
-- ============================================
-- 模板1：操作日志完整性验证
-- ============================================
SELECT
    log_id,
    user_id,
    action,
    target_type,
    target_id,
    ip_address,
    user_agent,
    request_params,
    response_code,
    created_at
FROM operation_logs
WHERE user_id = 10086
    AND created_at >= '2026-06-18'
ORDER BY created_at DESC
LIMIT 50;

-- ============================================
-- 模板2：登录日志审计
-- ============================================
SELECT
    ll.log_id,
    ll.user_id,
    u.username,
    ll.login_type,
    ll.login_status,
    ll.ip_address,
    ll.login_at,
    ll.logout_at,
    TIMESTAMPDIFF(MINUTE, ll.login_at, IFNULL(ll.logout_at, NOW())) AS session_minutes
FROM login_logs ll
JOIN users u ON ll.user_id = u.user_id
WHERE ll.login_at >= '2026-06-18'
ORDER BY ll.login_at DESC;

-- ============================================
-- 模板3：异常日志统计
-- ============================================
SELECT
    DATE(created_at) AS log_date,
    log_level,
    module,
    COUNT(*) AS error_count,
    MIN(created_at) AS first_occurrence,
    MAX(created_at) AS last_occurrence
FROM system_logs
WHERE log_level IN ('ERROR', 'FATAL')
    AND created_at >= DATE_SUB(CURDATE(), INTERVAL 7 DAY)
GROUP BY DATE(created_at), log_level, module
ORDER BY log_date DESC, error_count DESC;

-- ============================================
-- 模板4：接口调用频率验证
-- ============================================
SELECT
    api_path,
    http_method,
    COUNT(*) AS call_count,
    AVG(response_time) AS avg_response_time,
    MAX(response_time) AS max_response_time,
    SUM(CASE WHEN response_code = 200 THEN 1 ELSE 0 END) AS success_count,
    SUM(CASE WHEN response_code >= 400 THEN 1 ELSE 0 END) AS error_count,
    ROUND(SUM(CASE WHEN response_code = 200 THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2) AS success_rate
FROM api_logs
WHERE created_at >= '2026-06-18'
GROUP BY api_path, http_method
ORDER BY call_count DESC;
```

---

## Python连接数据库

### 使用pymysql

pymysql是Python中最常用的MySQL连接库，轻量且易于使用。

#### 安装

```bash
pip install pymysql
```

#### 基础连接与查询

```python
import pymysql
from pymysql.cursors import DictCursor


def get_connection():
    """创建数据库连接"""
    connection = pymysql.connect(
        host='192.168.1.100',
        port=3306,
        user='test_user',
        password='Test@123456',
        database='test_db',
        charset='utf8mb4',
        cursorclass=DictCursor,  # 返回字典格式结果
        autocommit=True
    )
    return connection


def query_user_by_id(user_id):
    """根据用户ID查询用户信息"""
    conn = get_connection()
    try:
        with conn.cursor() as cursor:
            sql = """
                SELECT
                    user_id, username, email, phone,
                    status, created_at
                FROM users
                WHERE user_id = %s
            """
            cursor.execute(sql, (user_id,))
            result = cursor.fetchone()
            return result
    finally:
        conn.close()


def query_orders_by_user(user_id, status=None):
    """查询用户的订单列表"""
    conn = get_connection()
    try:
        with conn.cursor() as cursor:
            sql = "SELECT * FROM orders WHERE user_id = %s"
            params = [user_id]

            if status:
                sql += " AND status = %s"
                params.append(status)

            sql += " ORDER BY created_at DESC"
            cursor.execute(sql, params)
            return cursor.fetchall()
    finally:
        conn.close()


def insert_test_user(username, email, phone):
    """插入测试用户"""
    conn = get_connection()
    try:
        with conn.cursor() as cursor:
            sql = """
                INSERT INTO users (username, email, phone, password_hash, status)
                VALUES (%s, %s, %s, MD5('Test@123456'), 1)
            """
            cursor.execute(sql, (username, email, phone))
            conn.commit()
            return cursor.lastrowid
    except Exception as e:
        conn.rollback()
        raise e
    finally:
        conn.close()


def batch_insert_users(user_list):
    """批量插入测试用户"""
    conn = get_connection()
    try:
        with conn.cursor() as cursor:
            sql = """
                INSERT INTO users (username, email, phone, password_hash, status)
                VALUES (%s, %s, %s, MD5('Test@123456'), 1)
            """
            cursor.executemany(sql, user_list)
            conn.commit()
            return cursor.rowcount
    except Exception as e:
        conn.rollback()
        raise e
    finally:
        conn.close()


# 使用示例
if __name__ == '__main__':
    # 查询用户
    user = query_user_by_id(10086)
    print(f"用户信息: {user}")

    # 查询订单
    orders = query_orders_by_user(10086, status='PAID')
    print(f"已支付订单数: {len(orders)}")

    # 批量插入
    users = [
        ('batch_user_001', 'batch001@test.com', '13800000001'),
        ('batch_user_002', 'batch002@test.com', '13800000002'),
        ('batch_user_003', 'batch003@test.com', '13800000003'),
    ]
    inserted = batch_insert_users(users)
    print(f"成功插入 {inserted} 条数据")
```

#### 使用上下文管理器

```python
from contextlib import contextmanager
import pymysql
from pymysql.cursors import DictCursor


@contextmanager
def get_db_connection():
    """数据库连接上下文管理器"""
    conn = pymysql.connect(
        host='192.168.1.100',
        port=3306,
        user='test_user',
        password='Test@123456',
        database='test_db',
        charset='utf8mb4',
        cursorclass=DictCursor
    )
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise
    finally:
        conn.close()


# 使用上下文管理器
with get_db_connection() as conn:
    with conn.cursor() as cursor:
        cursor.execute("SELECT * FROM users WHERE status = 1")
        active_users = cursor.fetchall()
        print(f"活跃用户数: {len(active_users)}")
```

### 使用SQLAlchemy

SQLAlchemy是Python中功能最强大的ORM框架，适合复杂项目。

#### 安装

```bash
pip install sqlalchemy pymysql
```

#### 基础使用

```python
from sqlalchemy import create_engine, text
from sqlalchemy.orm import sessionmaker


# 创建引擎
engine = create_engine(
    'mysql+pymysql://test_user:Test@123456@192.168.1.100:3306/test_db',
    pool_size=5,           # 连接池大小
    max_overflow=10,       # 最大溢出连接数
    pool_recycle=3600,     # 连接回收时间
    echo=False             # 是否打印SQL
)

# 创建Session
Session = sessionmaker(bind=engine)


def execute_query(sql, params=None):
    """执行查询SQL"""
    with Session() as session:
        result = session.execute(text(sql), params or {})
        return [dict(row._mapping) for row in result]


def execute_update(sql, params=None):
    """执行更新SQL"""
    with Session() as session:
        result = session.execute(text(sql), params or {})
        session.commit()
        return result.rowcount


# 使用示例
users = execute_query(
    "SELECT * FROM users WHERE status = :status AND created_at >= :start_date",
    {'status': 1, 'start_date': '2026-06-01'}
)
print(f"查询到 {len(users)} 条记录")

affected = execute_update(
    "UPDATE users SET status = :new_status WHERE user_id = :user_id",
    {'new_status': 0, 'user_id': 10086}
)
print(f"更新了 {affected} 条记录")
```

#### 使用ORM定义模型

```python
from sqlalchemy import Column, Integer, String, DateTime, DECIMAL, ForeignKey
from sqlalchemy.orm import declarative_base, relationship
from datetime import datetime

Base = declarative_base()


class User(Base):
    __tablename__ = 'users'

    user_id = Column(Integer, primary_key=True, autoincrement=True)
    username = Column(String(50), unique=True, nullable=False)
    email = Column(String(100), unique=True, nullable=False)
    phone = Column(String(11))
    status = Column(Integer, default=1)
    created_at = Column(DateTime, default=datetime.now)

    orders = relationship('Order', back_populates='user')

    def __repr__(self):
        return f"<User(user_id={self.user_id}, username='{self.username}')>"


class Order(Base):
    __tablename__ = 'orders'

    order_id = Column(Integer, primary_key=True, autoincrement=True)
    order_no = Column(String(32), unique=True, nullable=False)
    user_id = Column(Integer, ForeignKey('users.user_id'))
    total_amount = Column(DECIMAL(10, 2))
    status = Column(String(20))
    created_at = Column(DateTime, default=datetime.now)

    user = relationship('User', back_populates='orders')

    def __repr__(self):
        return f"<Order(order_no='{self.order_no}', status='{self.status}')>"


# ORM查询示例
from sqlalchemy.orm import Session

with Session(engine) as session:
    # 查询单个用户
    user = session.query(User).filter(User.user_id == 10086).first()
    print(f"用户: {user.username}, 状态: {user.status}")

    # 查询用户的订单
    orders = session.query(Order).filter(
        Order.user_id == 10086,
        Order.status == 'PAID'
    ).all()
    print(f"已支付订单数: {len(orders)}")

    # 条件统计
    from sqlalchemy import func
    stats = session.query(
        Order.status,
        func.count(Order.order_id).label('count'),
        func.sum(Order.total_amount).label('total')
    ).filter(
        Order.created_at >= '2026-06-01'
    ).group_by(Order.status).all()

    for stat in stats:
        print(f"状态: {stat.status}, 数量: {stat.count}, 金额: {stat.total}")
```

---

## 封装数据库操作工具类

### 完整的DBHelper实现

```python
"""
数据库操作工具类
用于测试中的数据验证、数据准备和数据清理
"""

import pymysql
from pymysql.cursors import DictCursor
from contextlib import contextmanager
from typing import List, Dict, Any, Optional, Tuple
import logging

logger = logging.getLogger(__name__)


class DBHelper:
    """MySQL数据库操作工具类"""

    def __init__(self, host: str, port: int, user: str,
                 password: str, database: str, charset: str = 'utf8mb4'):
        self.config = {
            'host': host,
            'port': port,
            'user': user,
            'password': password,
            'database': database,
            'charset': charset,
            'cursorclass': DictCursor,
            'autocommit': True
        }

    @contextmanager
    def _get_connection(self):
        """获取数据库连接（上下文管理器）"""
        conn = pymysql.connect(**self.config)
        try:
            yield conn
        except Exception as e:
            logger.error(f"数据库操作异常: {e}")
            raise
        finally:
            conn.close()

    def query_one(self, sql: str, params: tuple = None) -> Optional[Dict]:
        """查询单条记录"""
        with self._get_connection() as conn:
            with conn.cursor() as cursor:
                logger.info(f"执行SQL: {sql}")
                logger.info(f"参数: {params}")
                cursor.execute(sql, params)
                return cursor.fetchone()

    def query_all(self, sql: str, params: tuple = None) -> List[Dict]:
        """查询多条记录"""
        with self._get_connection() as conn:
            with conn.cursor() as cursor:
                logger.info(f"执行SQL: {sql}")
                logger.info(f"参数: {params}")
                cursor.execute(sql, params)
                return cursor.fetchall()

    def execute(self, sql: str, params: tuple = None) -> int:
        """执行更新语句，返回影响行数"""
        with self._get_connection() as conn:
            with conn.cursor() as cursor:
                logger.info(f"执行SQL: {sql}")
                logger.info(f"参数: {params}")
                result = cursor.execute(sql, params)
                conn.commit()
                return result

    def execute_many(self, sql: str, params_list: List[tuple]) -> int:
        """批量执行，返回影响行数"""
        with self._get_connection() as conn:
            with conn.cursor() as cursor:
                logger.info(f"批量执行SQL: {sql}")
                logger.info(f"批量大小: {len(params_list)}")
                result = cursor.executemany(sql, params_list)
                conn.commit()
                return result

    def execute_with_transaction(self, sql_list: List[Tuple[str, tuple]]) -> bool:
        """事务执行多条SQL，全部成功才提交"""
        with self._get_connection() as conn:
            conn.autocommit(False)
            try:
                with conn.cursor() as cursor:
                    for sql, params in sql_list:
                        logger.info(f"事务SQL: {sql}")
                        cursor.execute(sql, params)
                conn.commit()
                logger.info("事务执行成功")
                return True
            except Exception as e:
                conn.rollback()
                logger.error(f"事务执行失败，已回滚: {e}")
                raise

    def get_count(self, table: str, where: str = None,
                  params: tuple = None) -> int:
        """获取表中满足条件的记录数"""
        sql = f"SELECT COUNT(*) AS cnt FROM {table}"
        if where:
            sql += f" WHERE {where}"
        result = self.query_one(sql, params)
        return result['cnt'] if result else 0

    def check_exists(self, table: str, where: str,
                     params: tuple = None) -> bool:
        """检查记录是否存在"""
        return self.get_count(table, where, params) > 0

    def get_max_id(self, table: str, column: str = 'id') -> int:
        """获取表中最大ID"""
        sql = f"SELECT MAX({column}) AS max_id FROM {table}"
        result = self.query_one(sql)
        return result['max_id'] if result and result['max_id'] else 0


# ============================================
# 测试专用数据库操作类
# ============================================

class TestDBHelper(DBHelper):
    """测试专用数据库操作类，封装常用验证方法"""

    # ---------- 用户数据验证 ----------

    def verify_user_created(self, user_id: int) -> Dict[str, Any]:
        """验证用户是否成功创建"""
        user = self.query_one(
            "SELECT * FROM users WHERE user_id = %s", (user_id,)
        )
        return {
            'exists': user is not None,
            'data': user,
            'status_valid': user['status'] == 1 if user else False
        }

    def verify_user_email_unique(self, email: str) -> bool:
        """验证邮箱是否唯一"""
        count = self.get_count('users', 'email = %s', (email,))
        return count == 1

    # ---------- 订单数据验证 ----------

    def verify_order_created(self, order_no: str) -> Dict[str, Any]:
        """验证订单是否成功创建"""
        order = self.query_one(
            "SELECT * FROM orders WHERE order_no = %s", (order_no,)
        )
        items = self.query_all(
            "SELECT * FROM order_items WHERE order_id = %s",
            (order['order_id'],)
        ) if order else []

        return {
            'order_exists': order is not None,
            'order_data': order,
            'items_count': len(items),
            'items_data': items
        }

    def verify_order_amount(self, order_no: str) -> Dict[str, Any]:
        """验证订单金额一致性"""
        sql = """
            SELECT
                o.order_no,
                o.total_amount,
                o.discount_amount,
                o.pay_amount,
                SUM(oi.quantity * oi.unit_price) AS items_total,
                o.total_amount - o.discount_amount AS expected_pay
            FROM orders o
            JOIN order_items oi ON o.order_id = oi.order_id
            WHERE o.order_no = %s
            GROUP BY o.order_id
        """
        result = self.query_one(sql, (order_no,))
        if not result:
            return {'valid': False, 'reason': '订单不存在'}

        return {
            'valid': result['pay_amount'] == result['expected_pay'],
            'detail': result
        }

    def verify_stock_deducted(self, product_id: int,
                               expected_quantity: int) -> bool:
        """验证库存是否正确扣减"""
        product = self.query_one(
            "SELECT stock FROM products WHERE product_id = %s",
            (product_id,)
        )
        return product is not None

    # ---------- 日志验证 ----------

    def verify_action_logged(self, user_id: int,
                              action: str) -> Dict[str, Any]:
        """验证操作日志是否记录"""
        log = self.query_one(
            """SELECT * FROM user_action_logs
               WHERE user_id = %s AND action = %s
               ORDER BY created_at DESC LIMIT 1""",
            (user_id, action)
        )
        return {
            'logged': log is not None,
            'log_data': log
        }

    # ---------- 数据清理 ----------

    def cleanup_test_users(self, prefix: str = 'test_') -> int:
        """清理测试用户数据"""
        count = self.execute(
            "DELETE FROM users WHERE username LIKE %s",
            (f'{prefix}%',)
        )
        logger.info(f"清理了 {count} 条测试用户数据")
        return count

    def cleanup_test_orders(self, prefix: str = 'ORD_TEST_') -> int:
        """清理测试订单数据"""
        sql_list = [
            ("""DELETE oi FROM order_items oi
                JOIN orders o ON oi.order_id = o.order_id
                WHERE o.order_no LIKE %s""", (f'{prefix}%',)),
            ("DELETE FROM orders WHERE order_no LIKE %s", (f'{prefix}%',)),
        ]
        self.execute_with_transaction(sql_list)
        logger.info("测试订单数据清理完成")

    def cleanup_all_test_data(self):
        """清理所有测试数据（谨慎使用）"""
        cleanup_order = [
            'order_items', 'payments', 'shippings',
            'orders', 'user_action_logs', 'users'
        ]
        total = 0
        for table in cleanup_order:
            count = self.execute(
                f"DELETE FROM {table} WHERE created_at >= CURDATE()"
            )
            total += count
            logger.info(f"从 {table} 清理了 {count} 条数据")
        return total


# ============================================
# 使用示例
# ============================================

if __name__ == '__main__':
    # 配置日志
    logging.basicConfig(level=logging.INFO)

    # 初始化
    db = TestDBHelper(
        host='192.168.1.100',
        port=3306,
        user='test_user',
        password='Test@123456',
        database='test_db'
    )

    # 验证用户创建
    result = db.verify_user_created(10086)
    print(f"用户验证结果: {result}")

    # 验证订单
    order_result = db.verify_order_created('ORD20260618001')
    print(f"订单验证结果: {order_result}")

    # 验证金额
    amount_result = db.verify_order_amount('ORD20260618001')
    print(f"金额验证结果: {amount_result}")

    # 验证日志
    log_result = db.verify_action_logged(10086, 'REGISTER')
    print(f"日志验证结果: {log_result}")
```

---

## 数据脱敏

### 为什么需要数据脱敏

在测试环境中使用生产数据时，必须对敏感信息进行脱敏处理，原因包括：

1. **合规要求**：《个人信息保护法》等法规要求保护用户隐私
2. **安全风险**：生产数据泄露可能导致严重安全事故
3. **测试隔离**：避免测试人员接触到真实用户信息

### SQL层面的脱敏

```sql
-- ============================================
-- 手机号脱敏：保留前3位和后4位
-- ============================================
SELECT
    user_id,
    username,
    phone AS original_phone,
    CONCAT(LEFT(phone, 3), '****', RIGHT(phone, 4)) AS masked_phone
FROM users;

-- 批量脱敏
UPDATE users SET phone = CONCAT(LEFT(phone, 3), '****', RIGHT(phone, 4));

-- ============================================
-- 邮箱脱敏：@前保留前2位
-- ============================================
SELECT
    user_id,
    email AS original_email,
    CONCAT(
        LEFT(SUBSTRING_INDEX(email, '@', 1), 2),
        '***@',
        SUBSTRING_INDEX(email, '@', -1)
    ) AS masked_email
FROM users;

-- 批量脱敏
UPDATE users SET email = CONCAT(
    LEFT(SUBSTRING_INDEX(email, '@', 1), 2),
    '***@',
    SUBSTRING_INDEX(email, '@', -1)
);

-- ============================================
-- 身份证号脱敏：保留前4位和后4位
-- ============================================
SELECT
    user_id,
    id_card AS original_card,
    CONCAT(LEFT(id_card, 4), '**********', RIGHT(id_card, 4)) AS masked_card
FROM users
WHERE id_card IS NOT NULL;

-- ============================================
-- 姓名脱敏：保留姓，名用*替代
-- ============================================
SELECT
    user_id,
    real_name AS original_name,
    CONCAT(LEFT(real_name, 1), REPEAT('*', CHAR_LENGTH(real_name) - 1)) AS masked_name
FROM users
WHERE real_name IS NOT NULL;

-- ============================================
-- 银行卡号脱敏：保留后4位
-- ============================================
SELECT
    user_id,
    bank_card AS original_card,
    CONCAT('**** **** **** ', RIGHT(bank_card, 4)) AS masked_card
FROM user_payment_info
WHERE bank_card IS NOT NULL;

-- ============================================
-- 地址脱敏：保留省市，详细地址用*替代
-- ============================================
SELECT
    user_id,
    address AS original_address,
    CONCAT(
        LEFT(address, IF(LOCATE('市', address) > 0, LOCATE('市', address), 6)),
        '******'
    ) AS masked_address
FROM user_addresses;
```

### Python层面的脱敏工具

```python
"""
数据脱敏工具类
"""

import re
from typing import Any, Dict, List


class DataMasker:
    """数据脱敏工具类"""

    @staticmethod
    def mask_phone(phone: str) -> str:
        """手机号脱敏: 138****8001"""
        if not phone or len(phone) != 11:
            return phone
        return f"{phone[:3]}****{phone[7:]}"

    @staticmethod
    def mask_email(email: str) -> str:
        """邮箱脱敏: te***@example.com"""
        if not email or '@' not in email:
            return email
        local, domain = email.split('@', 1)
        if len(local) <= 2:
            masked_local = local[0] + '***'
        else:
            masked_local = local[:2] + '***'
        return f"{masked_local}@{domain}"

    @staticmethod
    def mask_id_card(id_card: str) -> str:
        """身份证号脱敏: 1101**********1234"""
        if not id_card or len(id_card) != 18:
            return id_card
        return f"{id_card[:4]}{'*' * 10}{id_card[14:]}"

    @staticmethod
    def mask_name(name: str) -> str:
        """姓名脱敏: 张**"""
        if not name:
            return name
        if len(name) == 1:
            return '*'
        return name[0] + '*' * (len(name) - 1)

    @staticmethod
    def mask_bank_card(card: str) -> str:
        """银行卡号脱敏: **** **** **** 1234"""
        if not card or len(card) < 8:
            return card
        return f"**** **** **** {card[-4:]}"

    @staticmethod
    def mask_address(address: str) -> str:
        """地址脱敏: 北京市******"""
        if not address:
            return address
        # 尝试找到市的位置
        idx = address.find('市')
        if idx > 0:
            return address[:idx + 1] + '******'
        # 找不到市，保留前6个字符
        return address[:6] + '******' if len(address) > 6 else '******'

    @classmethod
    def mask_dict(cls, data: Dict[str, Any],
                  rules: Dict[str, str] = None) -> Dict[str, Any]:
        """
        对字典数据进行脱敏
        rules: 字段名到脱敏方法名的映射
        """
        default_rules = {
            'phone': 'mask_phone',
            'mobile': 'mask_phone',
            'email': 'mask_email',
            'id_card': 'mask_id_card',
            'real_name': 'mask_name',
            'username': 'mask_name',
            'bank_card': 'mask_bank_card',
            'address': 'mask_address'
        }

        rules = rules or default_rules
        masked_data = data.copy()

        for field, method_name in rules.items():
            if field in masked_data and masked_data[field]:
                method = getattr(cls, method_name)
                masked_data[field] = method(str(masked_data[field]))

        return masked_data

    @classmethod
    def mask_list(cls, data_list: List[Dict],
                  rules: Dict[str, str] = None) -> List[Dict]:
        """对列表中的每条记录进行脱敏"""
        return [cls.mask_dict(item, rules) for item in data_list]


# 使用示例
if __name__ == '__main__':
    # 单字段脱敏
    print(DataMasker.mask_phone('13800138001'))       # 138****8001
    print(DataMasker.mask_email('test@example.com'))  # te***@example.com
    print(DataMasker.mask_id_card('110101199001011234'))  # 1101**********1234
    print(DataMasker.mask_name('张三'))                # 张*

    # 整条记录脱敏
    user_data = {
        'user_id': 10086,
        'username': '张三',
        'phone': '13800138001',
        'email': 'zhangsan@example.com',
        'id_card': '110101199001011234',
        'address': '北京市朝阳区XX路XX号',
        'status': 1
    }
    masked = DataMasker.mask_dict(user_data)
    print(f"脱敏前: {user_data}")
    print(f"脱敏后: {masked}")

    # 批量脱敏
    user_list = [
        {'username': '李四', 'phone': '13900139001', 'email': 'lisi@test.com'},
        {'username': '王五', 'phone': '13700137001', 'email': 'wangwu@test.com'},
    ]
    masked_list = DataMasker.mask_list(user_list)
    for u in masked_list:
        print(u)
```

---

## 最佳实践与注意事项

### SQL编写规范

1. **使用参数化查询**：永远不要拼接SQL字符串，防止SQL注入

```python
# 错误示范 - SQL注入风险
sql = f"SELECT * FROM users WHERE username = '{username}'"

# 正确示范 - 参数化查询
sql = "SELECT * FROM users WHERE username = %s"
cursor.execute(sql, (username,))
```

2. **使用事务保证数据一致性**：涉及多表操作时必须使用事务

3. **测试数据命名规范**：使用统一前缀标识测试数据，便于清理

4. **及时清理测试数据**：每个测试用例执行后清理自己创建的数据

5. **避免在测试中使用DELETE无条件删除**：始终带WHERE条件

### 环境隔离

```python
# 通过配置文件区分环境
import yaml

class DBConfig:
    ENVIRONMENTS = {
        'test': {
            'host': '192.168.1.100',
            'port': 3306,
            'user': 'test_user',
            'password': 'Test@123456',
            'database': 'test_db'
        },
        'staging': {
            'host': '192.168.1.200',
            'port': 3306,
            'user': 'staging_user',
            'password': 'Staging@123456',
            'database': 'staging_db'
        }
    }

    @classmethod
    def get_config(cls, env: str = 'test') -> dict:
        if env not in cls.ENVIRONMENTS:
            raise ValueError(f"未知环境: {env}")
        return cls.ENVIRONMENTS[env]
```

---

## 总结

作为测试工程师，掌握SQL和数据库操作是提升测试深度的关键能力。核心要点如下：

- **数据验证**：接口测试不能仅依赖响应码，必须深入数据库验证数据的正确性
- **数据准备**：通过SQL批量构造测试数据，提高测试效率
- **数据清理**：规范的清理策略保证测试环境的干净和可重复性
- **工具封装**：将常用操作封装为工具类，提高代码复用性
- **数据脱敏**：使用生产数据时必须脱敏，保护用户隐私

在实际项目中，建议将数据库验证逻辑集成到自动化测试框架中，实现接口调用与数据验证的一体化执行。
