# FROM_TZ

## 语法

```
FROM_TZ(timestamp, time_zone)
```

## 用途

`FROM_TZ` 将时间戳和时区组合成带时区的时间戳。

- `timestamp`：不带时区的时间戳。

- `time_zone`：时区偏移，例如 `'08:00'`、`'+08:00'` 或 `'-05:00'`。

返回 `TIMESTAMP WITH TIME ZONE`。

## 参数

- `timestamp`：不带时区的时间戳。

- `time_zone`：时区偏移，例如 `'08:00'`、`'+08:00'` 或 `'-05:00'`。

## 返回值

返回 `TIMESTAMP WITH TIME ZONE`。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把时间戳和时区组合成带时区时间戳：

```sql
SELECT FROM_TZ(TIMESTAMP '2020-03-08 12:00:00', '08:00') FROM SYS_DUMMY;
SELECT FROM_TZ(TIMESTAMP '2020-03-08 12:00:00', NULL) FROM SYS_DUMMY;
SELECT FROM_TZ(TIMESTAMP '2020-03-08 12:00:00', '+00:00') FROM SYS_DUMMY;
SELECT FROM_TZ(TIMESTAMP '2020-03-08 12:00:00', '+08:00') FROM SYS_DUMMY;
SELECT FROM_TZ(TIMESTAMP '2020-03-08 12:00:00', '-05:00') FROM SYS_DUMMY;
```

下面的语句把表中的时间戳和固定时区组合成带时区时间戳：

```sql
CREATE TABLE ftz_demo (id INT, ts TIMESTAMP);
INSERT INTO ftz_demo VALUES (1, TIMESTAMP '2020-03-08 12:00:00');
INSERT INTO ftz_demo VALUES (2, TIMESTAMP '2020-03-08 18:30:00');
SELECT id, FROM_TZ(ts, '08:00') FROM ftz_demo ORDER BY id;
DROP TABLE ftz_demo;
```

时区可以写成 `08:00` 或 `+00:00`。组合后的值可以再用 [SYS_EXTRACT_UTC](sys_extract_utc.md) 转成 UTC 时间。

下面的语句按组合后的带时区时间戳过滤，并输出时区偏移：

```sql
CREATE TABLE ftz_f (id INT, ts TIMESTAMP);
INSERT INTO ftz_f VALUES (1, TIMESTAMP '2020-03-08 12:00:00');
INSERT INTO ftz_f VALUES (2, TIMESTAMP '2020-03-08 18:30:00');
SELECT id, TO_CHAR(FROM_TZ(ts, '+08:00'), 'YYYY-MM-DD HH24:MI:SS TZH:TZM') FROM ftz_f ORDER BY id;
SELECT id FROM ftz_f WHERE FROM_TZ(ts, '+08:00') IS NOT NULL;
DROP TABLE ftz_f;
```

下面的语句演示把表中的时间戳和时区组合：

```sql
CREATE TABLE ftz_t4 (id INT, ts TIMESTAMP);
INSERT INTO ftz_t4 VALUES (1, TIMESTAMP '2020-03-08 13:14:15');
SELECT id, FROM_TZ(ts, '+08:00') FROM ftz_t4;
DROP TABLE ftz_t4;
```

```sql
SELECT FROM_TZ(TIMESTAMP '2020-03-08 13:14:15', '+00:00') FROM SYS_DUMMY;
SELECT FROM_TZ(CAST(NULL AS TIMESTAMP), '+08:00') FROM SYS_DUMMY;
```

下面的语句演示组合后的带时区时间戳可以继续转换：

```sql
SELECT FROM_TZ(TIMESTAMP '2020-03-08 13:14:15', '+08:00') FROM SYS_DUMMY;
```

下面的语句演示不同时区偏移可以分别组合：

```sql
SELECT FROM_TZ(TIMESTAMP '2020-03-08 13:14:15', '+00:00') FROM SYS_DUMMY;
SELECT FROM_TZ(TIMESTAMP '2020-03-08 13:14:15', '+08:00') FROM SYS_DUMMY;
```
