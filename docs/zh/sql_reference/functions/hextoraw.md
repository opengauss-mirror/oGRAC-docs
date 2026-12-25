# HEXTORAW

## 语法

```
HEXTORAW(char)
```

## 用途

`HEXTORAW` 将十六进制字符串转换为 `RAW`。

- `char`：十六进制字符表达式。

输入必须由十六进制数字组成。逆运算见 [RAWTOHEX](rawtohex.md)。也可以直接写十六进制字面量 `X'...'` 或 `0x...`，写法见 [字面量](../basic_elements/literals.md#十六进制字面量)。

## 参数

- `char`：十六进制字符表达式。

## 返回值

返回 `RAW`。`HEXTORAW('A1')` 得到一个字节的 `RAW` 值。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把十六进制字符串转换为 `RAW`：

```sql
SELECT HEXTORAW('A1') FROM SYS_DUMMY;
SELECT RAWTOHEX(HEXTORAW('A1')) FROM SYS_DUMMY;
SELECT HEXTORAW(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的十六进制字符串转换成 RAW：

```sql
CREATE TABLE htr_demo (id INT, h VARCHAR2(10));
INSERT INTO htr_demo VALUES (1, 'A1B2');
INSERT INTO htr_demo VALUES (2, 'FF');
SELECT id, HEXTORAW(h), RAWTOHEX(HEXTORAW(h)) FROM htr_demo ORDER BY id;
DROP TABLE htr_demo;
```

输入必须是偶数个十六进制字符。转换后再用 `RAWTOHEX` 可以核对往返结果。

下面的语句按往返转换后的十六进制文本过滤：

```sql
CREATE TABLE htr_f (id INT, h VARCHAR2(10));
INSERT INTO htr_f VALUES (1, 'A1B2');
INSERT INTO htr_f VALUES (2, 'FF');
SELECT id FROM htr_f WHERE RAWTOHEX(HEXTORAW(h)) = 'A1B2';
DROP TABLE htr_f;
```

