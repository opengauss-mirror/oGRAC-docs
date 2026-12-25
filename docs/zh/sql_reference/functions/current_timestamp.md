# CURRENT_TIMESTAMP

## 语法

```
CURRENT_TIMESTAMP [(fractional_seconds_precision)]
```

## 用途

`CURRENT_TIMESTAMP` 返回会话时区中的当前时间戳。

返回带时区的时间戳，包含小数秒。可以写出小数秒精度，取值 0 到 6。不含时区的会话时间戳见 [LOCALTIMESTAMP](localtimestamp.md)。数据库服务器当前时间戳见 [SYSTIMESTAMP](systimestamp.md)。

在同一条 SQL 语句中，`CURRENT_TIMESTAMP` 通常返回同一个值。

## 参数

- `fractional_seconds_precision`：小数秒精度，取值 0 到 6。省略时使用默认精度。

## 返回值

返回带时区的时间戳。显示格式受会话时间戳格式参数影响。需要固定显示格式时，使用 `TO_CHAR`。

## 空值

该函数返回会话时区中的当前时间戳，不返回 `NULL`。

## 示例

下面的语句返回会话时区中的当前时间戳：

```sql
SELECT CURRENT_TIMESTAMP FROM SYS_DUMMY;
SELECT CURRENT_TIMESTAMP() FROM SYS_DUMMY;
SELECT CURRENT_TIMESTAMP(0) FROM SYS_DUMMY;
SELECT CURRENT_TIMESTAMP(3) FROM SYS_DUMMY;
SELECT CURRENT_TIMESTAMP(6) FROM SYS_DUMMY;
SELECT TO_CHAR(CURRENT_TIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_CHAR(CURRENT_TIMESTAMP, 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

下面的语句把当前会话时间戳和表中的行一起返回：

```sql
CREATE TABLE cts_demo (id INT, hire_date DATE);
INSERT INTO cts_demo VALUES (1, DATE '2020-03-08');
SELECT id, CURRENT_TIMESTAMP FROM cts_demo;
DROP TABLE cts_demo;
```

返回值包含小数秒。需要固定显示格式时，使用 `TO_CHAR`。

同一条语句中，`CURRENT_TIMESTAMP` 通常返回同一个值。

需要不含时区的本地时间时，使用 [LOCALTIMESTAMP](localtimestamp.md)。

下面的语句按固定格式显示当前会话时间戳，并确认表中的行都能取到该值：

```sql
CREATE TABLE cts_f (id INT);
INSERT INTO cts_f VALUES (1);
SELECT id, TO_CHAR(CURRENT_TIMESTAMP, 'YYYY-MM-DD HH24:MI:SS') FROM cts_f;
SELECT id FROM cts_f WHERE CURRENT_TIMESTAMP IS NOT NULL;
DROP TABLE cts_f;
```

