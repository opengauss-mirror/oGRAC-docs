# TRUNC (date)

## 语法

```
TRUNC(date [, fmt])
```

## 用途

`TRUNC` 将日期按指定格式元素截断。

- `date`：日期表达式。

- `fmt`：截断单位。省略时截断到天。

返回截断后的日期。

## 参数

- `date`：日期表达式。

- `fmt`：截断单位。省略时截断到天。可用 `CC`、`SCC`、`YYYY`、`YY`、`Q`、`MONTH`、`MM`、`WW`、`W`、`DDD`、`DD`、`DAY`、`DY`、`D`、`HH`、`HH24`、`MI`。

## 返回值

返回截断后的日期。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把日期截断到天：

```sql
SELECT TRUNC(DATE '2020-03-08') FROM SYS_DUMMY;
SELECT TRUNC(NULL) FROM SYS_DUMMY;
SELECT TRUNC(DATE '2020-03-08', 'MM') FROM SYS_DUMMY;
```

下面的语句把日期截断到月初：

```sql
CREATE TABLE tdte_demo (id INT, hire_date DATE);
INSERT INTO tdte_demo VALUES (1, DATE '2020-03-08');
INSERT INTO tdte_demo VALUES (2, DATE '2020-03-20');
SELECT id, TRUNC(hire_date, 'MONTH') FROM tdte_demo ORDER BY id;
SELECT TRUNC(hire_date, 'MONTH') AS mon, COUNT(*) FROM tdte_demo GROUP BY TRUNC(hire_date, 'MONTH');
DROP TABLE tdte_demo;
```

下面的语句按截断到月初的结果过滤：

```sql
CREATE TABLE tdte_f (id INT, hire_date DATE);
INSERT INTO tdte_f VALUES (1, DATE '2020-03-08');
INSERT INTO tdte_f VALUES (2, DATE '2020-04-01');
SELECT id FROM tdte_f WHERE TRUNC(hire_date, 'MONTH') = DATE '2020-03-01';
DROP TABLE tdte_f;
```

指定 `YYYY` 时，日期截断到当年 1 月 1 日。下面的语句同时返回截断到年和截断到月的结果：

```sql
SELECT TRUNC(DATE '2020-03-08', 'YYYY') FROM SYS_DUMMY;
SELECT TRUNC(DATE '2020-03-08', 'MM') FROM SYS_DUMMY;
SELECT TRUNC(DATE '2020-03-08', 'DD') FROM SYS_DUMMY;

CREATE TABLE tdte_y (id INT, hire_date DATE);
INSERT INTO tdte_y VALUES (1, DATE '2020-03-08');
INSERT INTO tdte_y VALUES (2, DATE '2021-06-01');
SELECT id, TRUNC(hire_date, 'YYYY') FROM tdte_y ORDER BY id;
DROP TABLE tdte_y;
```

省略格式时，时间戳截断到当天零点。指定 `Q` 时，截断到季度首日。指定 `DAY`、`DY` 或 `D` 时，截断到当周起始日。指定 `WW` 时，截断到一年中的周起始日。指定 `W` 时，截断到一月中的周起始日。指定 `HH` 或 `HH24` 时，截断到小时。指定 `MI` 时，截断到分钟。指定 `CC` 或 `SCC` 时，截断到世纪首日。

```sql
SELECT TRUNC(TIMESTAMP '2020-03-08 12:34:56') FROM SYS_DUMMY;
SELECT TRUNC(DATE '2020-03-08', 'Q') FROM SYS_DUMMY;
SELECT TRUNC(DATE '2020-03-11', 'DAY') FROM SYS_DUMMY;
SELECT ROUND(DATE '2020-03-08', 'Q') FROM SYS_DUMMY;
SELECT TRUNC(DATE '2020-03-08', 'WW') FROM SYS_DUMMY;
SELECT TRUNC(DATE '2020-03-08', 'W') FROM SYS_DUMMY;
SELECT TRUNC(DATE '2020-03-08', 'CC') FROM SYS_DUMMY;
SELECT TRUNC(TIMESTAMP '2020-03-08 12:30:00', 'HH') FROM SYS_DUMMY;
SELECT TRUNC(TIMESTAMP '2020-03-08 12:30:00', 'HH24') FROM SYS_DUMMY;
SELECT TRUNC(TIMESTAMP '2020-03-08 12:30:00', 'MI') FROM SYS_DUMMY;
```

`2020-03-08` 截断到季度后得到 `2020-01-01`。同一天按季度舍入得到 `2020-04-01`。

下面的语句演示把日期截断到天：

```sql
SELECT TRUNC(DATE '2020-03-08') FROM SYS_DUMMY;
SELECT TRUNC(TIMESTAMP '2020-03-08 13:14:15') FROM SYS_DUMMY;
```
