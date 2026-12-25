# 日期时间表达式

日期时间表达式的结果是日期时间类型的值，包括 `DATE`、`TIMESTAMP`、`TIMESTAMP WITH TIME ZONE` 和 `TIMESTAMP WITH LOCAL TIME ZONE`。

日期时间值可以与数值天数或间隔组合。数值在日期运算中表示天数。字段含义和类型说明见 [日期时间和间隔数据类型](../basic_elements/data_types.md#日期时间和间隔数据类型)。

## 得到日期时间值的运算

| 运算 | 结果 |
| --- | --- |
| `DATE + NUMBER` | `DATE` |
| `DATE - NUMBER` | `DATE` |
| `DATE + INTERVAL` | `DATE` |
| `DATE - INTERVAL` | `DATE` |
| `TIMESTAMP + NUMBER` | `TIMESTAMP` |
| `TIMESTAMP - NUMBER` | `TIMESTAMP` |
| `TIMESTAMP + INTERVAL` | `TIMESTAMP` |
| `TIMESTAMP - INTERVAL` | `TIMESTAMP` |

两个日期时间值相减得到的是间隔或天数，不是日期时间表达式。这类运算见 [间隔表达式](interval_expressions.md)。

日期时间值不能相乘或相除。

## 示例

```sql
SELECT SYSDATE + 1 FROM SYS_DUMMY;
SELECT DATE '2020-03-08' + 1 FROM SYS_DUMMY;
SELECT DATE '2020-03-08' - 1 FROM SYS_DUMMY;
SELECT DATE '2020-03-08' + INTERVAL '1' DAY FROM SYS_DUMMY;
SELECT DATE '2020-03-08' - INTERVAL '1' DAY FROM SYS_DUMMY;
SELECT DATE '2020-03-08' + INTERVAL '1 02:03:04' DAY TO SECOND FROM SYS_DUMMY;
SELECT DATE '2020-03-08' + INTERVAL '1-2' YEAR TO MONTH FROM SYS_DUMMY;
SELECT DATE '2020-03-08' - INTERVAL '1-2' YEAR TO MONTH FROM SYS_DUMMY;
SELECT TIMESTAMP '2020-03-08 12:00:00' + 1 FROM SYS_DUMMY;
SELECT TIMESTAMP '2020-03-08 12:00:00' + INTERVAL '1' DAY FROM SYS_DUMMY;
SELECT DATE '2020-01-31' + INTERVAL '1' MONTH FROM SYS_DUMMY;
```

日期加减月份时，结果按目标月份的实际天数调整。给 `2020-01-31` 加 1 个月，结果为 `2020-02-29`。

需要按时区组合时间戳时，使用 [FROM_TZ](../functions/from_tz.md)。

```sql
SELECT FROM_TZ(TIMESTAMP '2020-03-08 12:00:00', '08:00') FROM SYS_DUMMY;
```

表中的日期列也可以参与同样的运算：

```sql
CREATE TABLE dt_demo (id INT, hire_date DATE);
INSERT INTO dt_demo VALUES (1, DATE '2020-03-08');
INSERT INTO dt_demo VALUES (2, DATE '2020-03-31');
SELECT id, hire_date + 1, hire_date + INTERVAL '1' MONTH FROM dt_demo ORDER BY id;
DROP TABLE dt_demo;
```

下面的语句按日期运算结果过滤：

```sql
CREATE TABLE dt_f (id INT, hire_date DATE);
INSERT INTO dt_f VALUES (1, DATE '2020-03-08');
INSERT INTO dt_f VALUES (2, DATE '2020-03-31');
SELECT id FROM dt_f WHERE hire_date + 1 = DATE '2020-03-09';
SELECT id, hire_date - INTERVAL '1' DAY FROM dt_f ORDER BY id;
DROP TABLE dt_f;
```

## 按日期运算结果排序

日期加减后的结果可以用于排序。下面的语句按入职日期加一天后的结果排序：

```sql
CREATE TABLE dt_ord (id INT, hire_date DATE);
INSERT INTO dt_ord VALUES (1, DATE '2020-03-08');
INSERT INTO dt_ord VALUES (2, DATE '2020-03-01');
SELECT id, hire_date + 1 FROM dt_ord ORDER BY hire_date + 1;
DROP TABLE dt_ord;
```

## 使用限制

- 日期时间值不能相乘或相除。
- 日期加减数值时，数值表示天数。
- 两个日期时间值相减得到间隔或天数，不是日期时间表达式。
- 日期加减月份时，结果按目标月份的实际天数调整。

## 日期加减月份

```sql
SELECT ADD_MONTHS(DATE '2020-01-31', 1) FROM SYS_DUMMY;
SELECT DATE '2020-03-08' + 1 FROM SYS_DUMMY;
```

日期加减数值时，数值表示天数。日期加减月份时，结果按目标月份的实际天数调整。
