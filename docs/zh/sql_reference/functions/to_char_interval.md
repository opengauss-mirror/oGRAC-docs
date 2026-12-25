# TO_CHAR (interval)

## 语法

```
TO_CHAR(interval)
```

## 用途

`TO_CHAR` 可将间隔值转换为字符串。

- `interval`：间隔表达式。

返回间隔的字符表示。`INTERVAL DAY TO SECOND` 显示日、时、分、秒和小数秒。`INTERVAL YEAR TO MONTH` 显示年和月。国家字符集写法见 [TO_NCHAR (interval)](to_nchar_interval.md)。

## 参数

- `interval`：间隔表达式。

## 返回值

返回间隔的字符表示。`INTERVAL DAY TO SECOND` 显示日、时、分、秒和小数秒。`INTERVAL YEAR TO MONTH` 显示年和月。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把间隔转换为字符串：

```sql
SELECT TO_CHAR(INTERVAL '1' DAY) FROM SYS_DUMMY;
SELECT TO_CHAR(INTERVAL '1-2' YEAR TO MONTH) FROM SYS_DUMMY;
SELECT TO_CHAR(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的间隔值转换成字符串：

```sql
CREATE TABLE tci_demo (id INT, d INTERVAL DAY TO SECOND);
INSERT INTO tci_demo VALUES (1, INTERVAL '1' DAY);
INSERT INTO tci_demo VALUES (2, INTERVAL '2' DAY);
SELECT id, TO_CHAR(d) FROM tci_demo ORDER BY id;
DROP TABLE tci_demo;
```

日秒间隔显示日、时、分、秒。年月间隔显示年和月。

下面的语句把年月间隔转换成字符串：

```sql
CREATE TABLE tci_f (id INT, d INTERVAL YEAR TO MONTH);
INSERT INTO tci_f VALUES (1, INTERVAL '1-2' YEAR TO MONTH);
INSERT INTO tci_f VALUES (2, INTERVAL '0-3' YEAR TO MONTH);
SELECT id, TO_CHAR(d) FROM tci_f ORDER BY id;
DROP TABLE tci_f;
```

下面的语句同时转换日秒间隔和年月间隔，并按转换结果过滤：

```sql
SELECT TO_CHAR(INTERVAL '1 02:03:04' DAY TO SECOND) FROM SYS_DUMMY;
SELECT TO_CHAR(INTERVAL '0-3' YEAR TO MONTH) FROM SYS_DUMMY;

CREATE TABLE tci_s (id INT, d INTERVAL DAY TO SECOND);
INSERT INTO tci_s VALUES (1, INTERVAL '1' DAY);
INSERT INTO tci_s VALUES (2, INTERVAL '2' DAY);
SELECT id FROM tci_s WHERE TO_CHAR(d) IS NOT NULL;
DROP TABLE tci_s;
```

