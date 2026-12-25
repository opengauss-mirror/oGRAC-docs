# LAST_DAY

## 语法

```
LAST_DAY(date)
```

## 用途

`LAST_DAY` 返回指定日期所在月份的最后一天。

- `date`：日期表达式。

返回该月最后一天，时间部分与输入日期相同。`date` 为 `NULL` 时返回 `NULL`。

闰年 2 月返回 29 日，平年 2 月返回 28 日。

## 参数

- `date`：日期表达式。

## 返回值

返回该月最后一天，时间部分与输入日期相同。

## 空值

`date` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回指定月份的最后一天：

```sql
SELECT LAST_DAY(DATE '2020-02-01') FROM SYS_DUMMY;
SELECT LAST_DAY(DATE '2021-02-01') FROM SYS_DUMMY;
SELECT LAST_DAY(SYSDATE) FROM SYS_DUMMY;
SELECT LAST_DAY(NULL) FROM SYS_DUMMY;
```

下面的语句返回入职日期所在月的最后一天：

```sql
CREATE TABLE ld_demo (id INT, hire_date DATE);
INSERT INTO ld_demo VALUES (1, DATE '2020-02-08');
INSERT INTO ld_demo VALUES (2, DATE '2020-03-08');
SELECT id, LAST_DAY(hire_date) FROM ld_demo ORDER BY id;
DROP TABLE ld_demo;
```

下面的语句选出正好落在月末的日期：

```sql
CREATE TABLE ld_f (id INT, hire_date DATE);
INSERT INTO ld_f VALUES (1, DATE '2020-02-08');
INSERT INTO ld_f VALUES (2, DATE '2020-02-29');
SELECT id FROM ld_f WHERE hire_date = LAST_DAY(hire_date);
DROP TABLE ld_f;
```

下面的语句计算入职月最后一天与入职日期之间的天数：

```sql
CREATE TABLE ld_days (id INT, hire_date DATE);
INSERT INTO ld_days VALUES (1, DATE '2020-02-08');
INSERT INTO ld_days VALUES (2, DATE '2020-03-08');
SELECT id, LAST_DAY(hire_date) - hire_date AS days_to_end FROM ld_days ORDER BY id;
DROP TABLE ld_days;
```

