# HEX2BIN

## 语法

```
HEX2BIN(str)
```

## 用途

`HEX2BIN` 把十六进制字符串还原成二进制或字符值。输入可以使用 [BIN2HEX](bin2hex.md) 生成的格式，也可以写成 `0x` 开头的十六进制文本。

## 参数

- `str`：十六进制字符串。可以是 `BIN2HEX` 的返回值，也可以是 `0x4142` 这类文本。

## 返回值

返回还原后的值。`HEX2BIN(BIN2HEX('ab'))` 返回 `ab`。

## 空值

`str` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把十六进制字符串还原：

```sql
SELECT HEX2BIN(BIN2HEX('ab')) FROM SYS_DUMMY;
SELECT HEX2BIN(BIN2HEX('cd')) FROM SYS_DUMMY;
SELECT HEX2BIN('0x41') FROM SYS_DUMMY;
SELECT HEX2BIN(NULL) FROM SYS_DUMMY;
```

下面的语句把表中保存的十六进制文本还原：

```sql
CREATE TABLE h2b_demo (id INT, name VARCHAR2(20));
INSERT INTO h2b_demo VALUES (1, 'ab');
INSERT INTO h2b_demo VALUES (2, 'cd');
SELECT id, HEX2BIN(BIN2HEX(name)) FROM h2b_demo ORDER BY id;
DROP TABLE h2b_demo;
```

