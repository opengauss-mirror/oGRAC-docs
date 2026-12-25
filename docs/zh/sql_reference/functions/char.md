# CHAR

## 语法

```
CHAR(n)
```

## 用途

`CHAR` 返回数据库字符集中编码为 `n` 的字符。它与 [CHR](chr.md) 使用同一套编码规则。`n` 必须是 0 到 127 之间的整数。

## 参数

- `n`：字符编码，数值表达式。取值范围为 0 到 127。

## 返回值

返回编码对应的字符。`CHAR(65)` 返回 `A`。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回编码对应的字符：

```sql
SELECT CHAR(65) FROM SYS_DUMMY;
SELECT CHAR(66) FROM SYS_DUMMY;
SELECT CHAR(NULL) FROM SYS_DUMMY;
SELECT ASCII(CHAR(65)) FROM SYS_DUMMY;
```

下面的语句把表中的编码转换成字符：

```sql
CREATE TABLE char_demo (id INT, code INT);
INSERT INTO char_demo VALUES (1, 65);
INSERT INTO char_demo VALUES (2, 66);
SELECT id, CHAR(code) FROM char_demo ORDER BY id;
DROP TABLE char_demo;
```

