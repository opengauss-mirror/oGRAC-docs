# UNHEX

## 语法

```
UNHEX(str)
```

## 用途

`UNHEX` 把十六进制字符串还原成对应字节序列。输入长度应为偶数，并且只包含十六进制字符。

## 参数

- `str`：十六进制字符串。

## 返回值

返回还原后的字符串。`UNHEX('6162')` 返回 `ab`。

## 空值

`str` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把十六进制字符串还原：

```sql
SELECT UNHEX('6162') FROM SYS_DUMMY;
SELECT UNHEX(HEX('ab')) FROM SYS_DUMMY;
SELECT UNHEX(NULL) FROM SYS_DUMMY;
```

下面的语句把表中保存的十六进制文本还原：

```sql
CREATE TABLE unhex_demo (id INT, h VARCHAR2(20));
INSERT INTO unhex_demo VALUES (1, '6162');
INSERT INTO unhex_demo VALUES (2, '6364');
SELECT id, UNHEX(h) FROM unhex_demo ORDER BY id;
DROP TABLE unhex_demo;
```

