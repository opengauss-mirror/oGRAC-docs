# LOCALTIMESTAMP

## 语法

```
LOCALTIMESTAMP [(fractional_seconds_precision)]
```

## 用途

`LOCALTIMESTAMP` 返回会话时区中的当前时间戳，不含时区信息。

返回 `TIMESTAMP`。可以写出小数秒精度，取值 0 到 6。带时区的会话时间戳见 [CURRENT_TIMESTAMP](current_timestamp.md)。

在同一条 SQL 语句中，`LOCALTIMESTAMP` 通常返回同一个值。

## 参数

- `fractional_seconds_precision`：小数秒精度，取值 0 到 6。省略时使用默认精度。

## 返回值

返回 `TIMESTAMP`，包含小数秒，不含时区。显示格式受会话时间戳格式参数影响。需要固定显示格式时，使用 `TO_CHAR`。

## 空值

该函数返回会话时区中的当前时间戳，不返回 `NULL`。

## 示例

下面的语句返回会话时区中的当前时间戳：

```sql
SELECT LOCALTIMESTAMP FROM SYS_DUMMY;
SELECT LOCALTIMESTAMP() FROM SYS_DUMMY;
SELECT LOCALTIMESTAMP(0) FROM SYS_DUMMY;
SELECT LOCALTIMESTAMP(3) FROM SYS_DUMMY;
SELECT LOCALTIMESTAMP(6) FROM SYS_DUMMY;
SELECT TO_CHAR(LOCALTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_CHAR(LOCALTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

下面的语句在查询表时返回本地时间戳：

```sql
CREATE TABLE lts_demo (id INT);
INSERT INTO lts_demo VALUES (1);
SELECT id, LOCALTIMESTAMP FROM lts_demo;
DROP TABLE lts_demo;
```

返回值不含时区。需要带时区的当前时间时，使用 [SYSTIMESTAMP](systimestamp.md)。

同一条语句中，`LOCALTIMESTAMP` 通常返回同一个值。

需要带小数秒的当前时间时，使用 [CURRENT_TIMESTAMP](current_timestamp.md)。

下面的语句把本地时间戳截断到天，并按固定格式显示：

```sql
CREATE TABLE lts_f (id INT);
INSERT INTO lts_f VALUES (1);
SELECT id, TO_CHAR(TRUNC(LOCALTIMESTAMP), 'YYYY-MM-DD') FROM lts_f;
DROP TABLE lts_f;
```

