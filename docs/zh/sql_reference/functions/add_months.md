# ADD_MONTHS

## 语法

```
ADD_MONTHS(date, integer)
```

## 用途

`ADD_MONTHS` 在日期上增加指定月数。月数为负数时，表示向前推若干月。

- `date`：日期表达式。

- `integer`：要增加的月数，可为负数。如果不是整数，先截成整数。

返回 `DATE`。如果输入日期是当月最后一天，或者结果月没有对应日，结果落在目标月的最后一天。例如，`2020-01-31` 加 1 个月得到 `2020-02-29`。

任一参数为 `NULL` 时返回 `NULL`。

## 参数

- `date`：日期表达式。

- `integer`：要增加的月数，可为负数。如果不是整数，先截成整数。

## 返回值

返回 `DATE`。如果输入日期是当月最后一天，或者结果月没有对应日，结果落在目标月的最后一天。例如，`2020-01-31` 加 1 个月得到 `2020-02-29`。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句在日期上加减月份：

```sql
SELECT ADD_MONTHS(DATE '2020-01-31', 1) FROM SYS_DUMMY;
SELECT ADD_MONTHS(DATE '2020-03-08', -1) FROM SYS_DUMMY;
SELECT ADD_MONTHS(SYSDATE, 2) FROM SYS_DUMMY;
```

下面的语句计算入职日期之后一个月和之前一个月的日期：

```sql
CREATE TABLE am_demo (id INT, hire_date DATE);
INSERT INTO am_demo VALUES (1, DATE '2020-01-31');
INSERT INTO am_demo VALUES (2, DATE '2020-03-08');
SELECT id, ADD_MONTHS(hire_date, 1), ADD_MONTHS(hire_date, -1) FROM am_demo ORDER BY id;
SELECT id FROM am_demo WHERE ADD_MONTHS(hire_date, 1) > DATE '2020-03-01';
DROP TABLE am_demo;
```

下面的语句把加月结果再取月末，并按结果过滤：

```sql
CREATE TABLE am_f (id INT, hire_date DATE);
INSERT INTO am_f VALUES (1, DATE '2020-01-31');
INSERT INTO am_f VALUES (2, DATE '2020-03-08');
SELECT id, LAST_DAY(ADD_MONTHS(hire_date, 1)) FROM am_f ORDER BY id;
SELECT id FROM am_f WHERE ADD_MONTHS(hire_date, 1) = DATE '2020-02-29';
DROP TABLE am_f;
```

下面的语句演示按加月结果过滤：

```sql
CREATE TABLE am_f4 (id INT, hire_date DATE);
INSERT INTO am_f4 VALUES (1, DATE '2020-01-31');
INSERT INTO am_f4 VALUES (2, DATE '2020-03-08');
SELECT id, ADD_MONTHS(hire_date, 1) FROM am_f4 ORDER BY id;
SELECT id FROM am_f4 WHERE ADD_MONTHS(hire_date, 1) >= DATE '2020-03-01';
DROP TABLE am_f4;
```

```sql
SELECT ADD_MONTHS(DATE '2020-01-31', 1) FROM SYS_DUMMY;
SELECT ADD_MONTHS(DATE '2020-03-31', -1) FROM SYS_DUMMY;
```

下面的语句演示一次加减多个月：

```sql
SELECT ADD_MONTHS(DATE '2020-03-08', 2) FROM SYS_DUMMY;
SELECT ADD_MONTHS(DATE '2020-03-08', -2) FROM SYS_DUMMY;
```

下面的语句演示加减月份后可以继续取月末：

```sql
SELECT LAST_DAY(ADD_MONTHS(DATE '2020-01-31', 1)) FROM SYS_DUMMY;
```
