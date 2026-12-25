# TO_NCHAR (interval)

## 语法

```
TO_NCHAR(interval)
```

## 用途

`TO_NCHAR` 可将间隔值转换为国家字符集字符串。

- `interval`：间隔表达式。

返回间隔的国家字符集表示。`INTERVAL DAY TO SECOND` 显示日、时、分、秒和小数秒。`INTERVAL YEAR TO MONTH` 显示年和月。数据库字符集字符串写法见 [TO_CHAR (interval)](to_char_interval.md)。

## 参数

- `interval`：间隔表达式。

## 返回值

返回间隔的国家字符集表示。`INTERVAL DAY TO SECOND` 显示日、时、分、秒和小数秒。`INTERVAL YEAR TO MONTH` 显示年和月。

## 空值

`interval` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把间隔转换为国家字符集字符串：

```sql
SELECT TO_NCHAR(INTERVAL '1' DAY) FROM SYS_DUMMY;
SELECT TO_NCHAR(INTERVAL '1-2' YEAR TO MONTH) FROM SYS_DUMMY;
SELECT TO_NCHAR(INTERVAL '1 02:03:04' DAY TO SECOND) FROM SYS_DUMMY;
SELECT TO_NCHAR(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的间隔值转换成国家字符集字符串：

```sql
CREATE TABLE tni_demo (id INT, d INTERVAL DAY TO SECOND);
INSERT INTO tni_demo VALUES (1, INTERVAL '1' DAY);
INSERT INTO tni_demo VALUES (2, INTERVAL '2' DAY);
SELECT id, TO_NCHAR(d) FROM tni_demo ORDER BY id;
DROP TABLE tni_demo;
```

日秒间隔显示日、时、分、秒。年月间隔显示年和月。

下面的语句把年月间隔转换成国家字符集字符串：

```sql
CREATE TABLE tni_f (id INT, d INTERVAL YEAR TO MONTH);
INSERT INTO tni_f VALUES (1, INTERVAL '1-2' YEAR TO MONTH);
INSERT INTO tni_f VALUES (2, INTERVAL '0-3' YEAR TO MONTH);
SELECT id, TO_NCHAR(d) FROM tni_f ORDER BY id;
DROP TABLE tni_f;
```
