# SYS_EXTRACT_UTC

## 语法

```
SYS_EXTRACT_UTC(datetime)
```

## 用途

`SYS_EXTRACT_UTC` 从带时区的日期时间值中提取 UTC 时间。

- `datetime`：日期时间表达式。

返回不带时区的时间戳。会话时区见 [SESSIONTIMEZONE](sessiontimezone.md)。

## 参数

- `datetime`：日期时间表达式，通常是 `TIMESTAMP WITH TIME ZONE` 或 `TIMESTAMP WITH LOCAL TIME ZONE`。

## 返回值

返回不带时区的时间戳。

## 空值

`datetime` 必须是时间戳表达式。传入 `NULL` 且无法判断类型时报错。

## 示例

下面的语句提取 UTC 时间：

```sql
SELECT SYS_EXTRACT_UTC(SYSTIMESTAMP) FROM SYS_DUMMY;
SELECT TO_CHAR(SYS_EXTRACT_UTC(SYSTIMESTAMP), 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
SELECT SYS_EXTRACT_UTC(FROM_TZ(TIMESTAMP '2020-03-08 13:14:15', '+08:00')) FROM SYS_DUMMY;
```

下面的语句把表中的带时区时间戳转换成 UTC 时间：

```sql
CREATE TABLE seu_demo (id INT, ts TIMESTAMP WITH TIME ZONE);
INSERT INTO seu_demo VALUES (1, FROM_TZ(TIMESTAMP '2020-03-08 12:00:00', '08:00'));
INSERT INTO seu_demo VALUES (2, FROM_TZ(TIMESTAMP '2020-03-08 12:00:00', '+00:00'));
SELECT id, SYS_EXTRACT_UTC(ts) FROM seu_demo ORDER BY id;
DROP TABLE seu_demo;
```

输入通常是带时区的时间戳。返回不带时区的 UTC 时间。需要组合时区和时间戳时，先使用 [FROM_TZ](from_tz.md)。

下面的语句按固定格式显示转换后的 UTC 时间：

```sql
CREATE TABLE seu_f (id INT, ts TIMESTAMP WITH TIME ZONE);
INSERT INTO seu_f VALUES (1, FROM_TZ(TIMESTAMP '2020-03-08 12:00:00', '08:00'));
SELECT id, TO_CHAR(SYS_EXTRACT_UTC(ts), 'YYYY-MM-DD HH24:MI:SS') FROM seu_f;
DROP TABLE seu_f;
```

下面的语句演示提取 UTC 时间：

```sql
SELECT SYS_EXTRACT_UTC(FROM_TZ(TIMESTAMP '2020-03-08 13:14:15', '+08:00')) FROM SYS_DUMMY;
```
