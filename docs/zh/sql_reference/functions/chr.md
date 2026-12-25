# CHR

## 语法

```
CHR(n)
```

## 用途

`CHR` 返回数据库字符集中编码为 `n` 的字符。

`n` 必须是 0 到 127 之间的整数，或能转换为该范围整数的数值。超出该范围时报错。

## 参数

- `n`：字符编码，数值表达式。取值范围为 0 到 127。

## 返回值

返回编码对应的字符。`CHR(65)` 返回 `A`。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回编码 65 对应的字符：

```sql
SELECT CHR(65) FROM SYS_DUMMY;
SELECT CHR(0) FROM SYS_DUMMY;
SELECT CHR(127) FROM SYS_DUMMY;
SELECT CHR(NULL) FROM SYS_DUMMY;
SELECT ASCII(CHR(65)) FROM SYS_DUMMY;
```

下面的语句把表中的编码转换成字符：

```sql
CREATE TABLE chr_demo (id INT, n INT);
INSERT INTO chr_demo VALUES (1, 65);
INSERT INTO chr_demo VALUES (2, 66);
INSERT INTO chr_demo VALUES (3, NULL);
SELECT id, CHR(n), ASCII(CHR(n)) FROM chr_demo ORDER BY id;
DROP TABLE chr_demo;
```

编码超出 0 到 127 时报错。`CHR(65)` 返回 `A`，可用 `ASCII` 做往返核对。

下面的语句按转换后的字符过滤：

```sql
CREATE TABLE chr_f (id INT, n INT);
INSERT INTO chr_f VALUES (1, 65);
INSERT INTO chr_f VALUES (2, 66);
SELECT id FROM chr_f WHERE CHR(n) = 'A';
DROP TABLE chr_f;
```

