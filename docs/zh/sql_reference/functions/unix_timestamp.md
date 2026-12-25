# UNIX_TIMESTAMP

## 语法

```
UNIX_TIMESTAMP([datetime])
```

## 用途

`UNIX_TIMESTAMP` 返回 Unix 时间戳，即从 `1970-01-01 00:00:00` UTC 起经过的秒数。省略参数时使用当前时间。

## 参数

- `datetime`：日期或时间戳表达式。省略时使用当前时间。

## 返回值

返回整数秒数。

## 空值

`datetime` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回 Unix 时间戳：

```sql
SELECT UNIX_TIMESTAMP() FROM SYS_DUMMY;
SELECT UNIX_TIMESTAMP(DATE '2020-03-08') FROM SYS_DUMMY;
SELECT UNIX_TIMESTAMP(TIMESTAMP '2020-03-08 12:00:00') FROM SYS_DUMMY;
SELECT UNIX_TIMESTAMP(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的日期转成 Unix 时间戳：

```sql
CREATE TABLE uts2_demo (id INT, dt DATE);
INSERT INTO uts2_demo VALUES (1, DATE '2020-03-08');
INSERT INTO uts2_demo VALUES (2, DATE '2020-03-09');
SELECT id, UNIX_TIMESTAMP(dt) FROM uts2_demo ORDER BY id;
DROP TABLE uts2_demo;
```

