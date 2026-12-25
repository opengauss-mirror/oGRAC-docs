# NCHR

## 语法

```
NCHR(n)
```

## 用途

`NCHR` 返回国家字符集中编码为 `n` 的字符。

- `n`：字符编码。

数据库字符集中的对应函数是 [CHR](chr.md)。

## 参数

- `n`：字符编码。

## 返回值

返回对应字符。`NCHR(65)` 返回 `A`。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回编码对应的国家字符：

```sql
SELECT NCHR(65) FROM SYS_DUMMY;
SELECT NCHR(66) FROM SYS_DUMMY;
SELECT NCHR(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的编码转换成国家字符集字符：

```sql
CREATE TABLE nchr_demo (id INT, n INT);
INSERT INTO nchr_demo VALUES (1, 65);
INSERT INTO nchr_demo VALUES (2, 66);
SELECT id, NCHR(n) FROM nchr_demo ORDER BY id;
DROP TABLE nchr_demo;
```

`NCHR(65)` 返回国家字符集中的 `A`。数据库字符集中的对应函数是 [CHR](chr.md)。

下面的语句把国家字符再用于拼接：

```sql
CREATE TABLE nchr_f (id INT, n INT);
INSERT INTO nchr_f VALUES (1, 65);
INSERT INTO nchr_f VALUES (2, 66);
SELECT id, NCHR(n) || NCHR(n) FROM nchr_f ORDER BY id;
DROP TABLE nchr_f;
```

