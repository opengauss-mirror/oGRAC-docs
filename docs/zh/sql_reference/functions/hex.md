# HEX

## 语法

```
HEX(expr)
```

## 用途

`HEX` 把数值或字符串转换成十六进制字符串。数值按十六进制表示。字符串按每个字节的十六进制编码输出。

## 参数

- `expr`：数值或字符表达式。

## 返回值

返回十六进制字符串。`HEX(10)` 返回 `A`。`HEX('abc')` 返回 `616263`。

## 空值

`expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把数值和字符串转成十六进制：

```sql
SELECT HEX(10) FROM SYS_DUMMY;
SELECT HEX('abc') FROM SYS_DUMMY;
SELECT HEX(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的文本转成十六进制：

```sql
CREATE TABLE hex_demo (id INT, name VARCHAR2(20));
INSERT INTO hex_demo VALUES (1, 'ab');
INSERT INTO hex_demo VALUES (2, 'cd');
SELECT id, HEX(name) FROM hex_demo ORDER BY id;
DROP TABLE hex_demo;
```

