# 间隔表达式

间隔表达式的结果是 `INTERVAL YEAR TO MONTH` 或 `INTERVAL DAY TO SECOND`。

参与运算的日期时间表达式可以是 `DATE`、`TIMESTAMP`、`TIMESTAMP WITH TIME ZONE` 或 `TIMESTAMP WITH LOCAL TIME ZONE`。间隔字面量写法见 [字面量](../basic_elements/literals.md)。

## 得到间隔值的运算

| 运算 | 结果 |
| --- | --- |
| `TIMESTAMP - TIMESTAMP` | `INTERVAL DAY TO SECOND` |
| `TIMESTAMP - DATE` | `INTERVAL DAY TO SECOND` |
| `DATE - TIMESTAMP` | `INTERVAL DAY TO SECOND` |
| `INTERVAL + INTERVAL` | 同类间隔 |
| `INTERVAL - INTERVAL` | 同类间隔 |
| `INTERVAL * NUMBER` | 同类间隔 |
| `INTERVAL / NUMBER` | 同类间隔 |

两个 `DATE` 相减得到天数，结果是数值，不是间隔。

```sql
SELECT DATE '2020-03-08' - DATE '2020-03-07' FROM SYS_DUMMY;
```

## 示例

```sql
SELECT TIMESTAMP '2020-03-08 12:00:00' - TIMESTAMP '2020-03-07 12:00:00' FROM SYS_DUMMY;
SELECT SYSTIMESTAMP - TIMESTAMP '2020-03-07 12:00:00' FROM SYS_DUMMY;
SELECT SYSTIMESTAMP - SYSDATE FROM SYS_DUMMY;
SELECT DATE '2020-03-08' - TIMESTAMP '2020-03-07 00:00:00' FROM SYS_DUMMY;
SELECT INTERVAL '1' DAY + INTERVAL '2' DAY FROM SYS_DUMMY;
SELECT INTERVAL '3' DAY - INTERVAL '1' DAY FROM SYS_DUMMY;
SELECT INTERVAL '2' DAY * 3 FROM SYS_DUMMY;
SELECT INTERVAL '6' DAY / 2 FROM SYS_DUMMY;
SELECT INTERVAL '1-2' YEAR TO MONTH + INTERVAL '0-3' YEAR TO MONTH FROM SYS_DUMMY;
SELECT INTERVAL '1-2' YEAR TO MONTH * 2 FROM SYS_DUMMY;
```

`INTERVAL '1-2' YEAR TO MONTH + INTERVAL '0-3' YEAR TO MONTH` 的结果为 `+0001-05`。`INTERVAL '1-2' YEAR TO MONTH * 2` 的结果为 `+0002-04`。

间隔精度见 [日期时间和间隔数据类型](../basic_elements/data_types.md#日期时间和间隔数据类型)。查询返回的间隔值如果超出默认显示精度，应在读取时确认当前客户端的显示结果。

表中的时间戳列也可以相减得到间隔：

```sql
CREATE TABLE iv_demo (id INT, start_ts TIMESTAMP, end_ts TIMESTAMP);
INSERT INTO iv_demo VALUES (1, TIMESTAMP '2020-03-08 12:00:00', TIMESTAMP '2020-03-09 12:00:00');
INSERT INTO iv_demo VALUES (2, TIMESTAMP '2020-03-08 08:00:00', TIMESTAMP '2020-03-08 10:30:00');
SELECT id, end_ts - start_ts FROM iv_demo ORDER BY id;
DROP TABLE iv_demo;
```

间隔值可以再加到时间戳上，得到新的时间点：

```sql
CREATE TABLE iv_add (id INT, start_ts TIMESTAMP);
INSERT INTO iv_add VALUES (1, TIMESTAMP '2020-03-08 12:00:00');
SELECT id, start_ts + INTERVAL '1' DAY FROM iv_add;
DROP TABLE iv_add;
```

## 按间隔结果过滤

间隔值可以用于过滤。下面的语句返回持续时间不少于一天的行：

```sql
CREATE TABLE iv_f (id INT, start_ts TIMESTAMP, end_ts TIMESTAMP);
INSERT INTO iv_f VALUES (1, TIMESTAMP '2020-03-08 12:00:00', TIMESTAMP '2020-03-09 12:00:00');
INSERT INTO iv_f VALUES (2, TIMESTAMP '2020-03-08 08:00:00', TIMESTAMP '2020-03-08 10:30:00');
SELECT id FROM iv_f WHERE end_ts - start_ts >= INTERVAL '1' DAY;
DROP TABLE iv_f;
```

## 使用限制

- 两个 `DATE` 相减得到天数，结果是数值，不是间隔。
- 同类间隔可以相加、相减、乘除数值。
- 间隔可以加到日期时间值上，得到新的时间点。
- 查询返回的间隔值如果超出默认显示精度，应在读取时确认当前客户端的显示结果。

## 把间隔加到日期时间值上

```sql
SELECT TIMESTAMP '2020-03-08 12:00:00' + INTERVAL '1' DAY FROM SYS_DUMMY;
SELECT INTERVAL '2' DAY * 3 FROM SYS_DUMMY;
```

间隔可以加到日期时间值上，得到新的时间点。同类间隔可以乘除数值。

## 间隔加减

```sql
SELECT INTERVAL '3' DAY - INTERVAL '1' DAY FROM SYS_DUMMY;
SELECT INTERVAL '1' DAY + INTERVAL '2' DAY FROM SYS_DUMMY;
```

同类间隔可以相加、相减。两个 `DATE` 相减得到天数，结果是数值。
