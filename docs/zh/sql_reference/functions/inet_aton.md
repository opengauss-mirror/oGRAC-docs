# INET_ATON

## 语法

```
INET_ATON(expr)
```

## 用途

`INET_ATON` 把 IPv4 地址字符串转换成整数。逆转换见 [INET_NTOA](inet_ntoa.md)。

## 参数

- `expr`：IPv4 地址字符串，例如 `'127.0.0.1'`。

## 返回值

返回地址对应的整数。`INET_ATON('127.0.0.1')` 返回 2130706433。

## 空值

`expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把 IPv4 地址转成整数：

```sql
SELECT INET_ATON('127.0.0.1') FROM SYS_DUMMY;
SELECT INET_ATON('0.0.0.0') FROM SYS_DUMMY;
SELECT INET_ATON(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的地址转成整数：

```sql
CREATE TABLE iat_demo (id INT, ip VARCHAR2(20));
INSERT INTO iat_demo VALUES (1, '127.0.0.1');
INSERT INTO iat_demo VALUES (2, '10.0.0.1');
SELECT id, INET_ATON(ip) FROM iat_demo ORDER BY id;
DROP TABLE iat_demo;
```

