# BIN2HEX

## 语法

```
BIN2HEX(expr)
```

## 用途

`BIN2HEX` 把二进制或字符值转换成十六进制字符串。输出通常带 `0x` 前缀。逆转换见 [HEX2BIN](hex2bin.md)。

## 参数

- `expr`：二进制或字符表达式。

## 返回值

返回十六进制字符串。`BIN2HEX('ab')` 返回 `0x6162`。

## 空值

`expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符串转成十六进制：

```sql
SELECT BIN2HEX('ab') FROM SYS_DUMMY;
SELECT BIN2HEX('A') FROM SYS_DUMMY;
SELECT BIN2HEX(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的文本转成十六进制：

```sql
CREATE TABLE b2h_demo (id INT, name VARCHAR2(20));
INSERT INTO b2h_demo VALUES (1, 'ab');
INSERT INTO b2h_demo VALUES (2, 'cd');
SELECT id, BIN2HEX(name) FROM b2h_demo ORDER BY id;
DROP TABLE b2h_demo;
```

