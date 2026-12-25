# INET_NTOA

## 语法

```
INET_NTOA(n)
```

## 用途

`INET_NTOA` 把整数转换成 IPv4 地址字符串。逆转换见 [INET_ATON](inet_aton.md)。

## 参数

- `n`：地址对应的整数。

## 返回值

返回 IPv4 地址字符串。`INET_NTOA(2130706433)` 返回 `127.0.0.1`。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把整数转成 IPv4 地址：

```sql
SELECT INET_NTOA(2130706433) FROM SYS_DUMMY;
SELECT INET_NTOA(INET_ATON('10.0.0.1')) FROM SYS_DUMMY;
SELECT INET_NTOA(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的整数转成地址：

```sql
CREATE TABLE intoa_demo (id INT, n NUMBER);
INSERT INTO intoa_demo VALUES (1, 2130706433);
INSERT INTO intoa_demo VALUES (2, 167772161);
SELECT id, INET_NTOA(n) FROM intoa_demo ORDER BY id;
DROP TABLE intoa_demo;
```

