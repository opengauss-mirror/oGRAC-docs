# ROUND (date)

## 语法

```
ROUND(date [, fmt])
```

## 用途

`ROUND` 将日期按指定格式元素舍入。

- `date`：日期表达式。

- `fmt`：舍入单位。省略时舍入到天。

返回舍入后的日期。

## 参数

- `date`：日期表达式。

- `fmt`：舍入单位。省略时舍入到天。可用 `CC`、`SCC`、`YYYY`、`YY`、`Q`、`MONTH`、`MM`、`WW`、`W`、`DDD`、`DD`、`DAY`、`DY`、`D`、`HH`、`HH24`、`MI`。

## 返回值

返回舍入后的日期。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把日期舍入到天：

```sql
SELECT ROUND(DATE '2020-03-08') FROM SYS_DUMMY;
SELECT ROUND(NULL) FROM SYS_DUMMY;
SELECT ROUND(DATE '2020-03-08', 'MM') FROM SYS_DUMMY;
```

下面的语句把日期四舍五入到月初：

```sql
CREATE TABLE rd_demo (id INT, hire_date DATE);
INSERT INTO rd_demo VALUES (1, DATE '2020-03-08');
INSERT INTO rd_demo VALUES (2, DATE '2020-03-20');
SELECT id, ROUND(hire_date, 'MONTH') FROM rd_demo ORDER BY id;
DROP TABLE rd_demo;
```

省略格式时，日期四舍五入到最近的一天。指定 `MONTH` 时，按月份四舍五入。指定 `YYYY` 时，按年份四舍五入。`2020-03-08` 舍入到 `2020-01-01`，`2020-08-08` 舍入到 `2021-01-01`。

下面的语句按年份舍入，并与截断结果对照：

```sql
SELECT ROUND(DATE '2020-03-08', 'YYYY') FROM SYS_DUMMY;
SELECT ROUND(DATE '2020-08-08', 'YYYY') FROM SYS_DUMMY;
SELECT TRUNC(DATE '2020-03-08', 'YYYY') FROM SYS_DUMMY;

CREATE TABLE rd_f (id INT, hire_date DATE);
INSERT INTO rd_f VALUES (1, DATE '2020-03-08');
INSERT INTO rd_f VALUES (2, DATE '2020-08-08');
SELECT id, ROUND(hire_date, 'YYYY') FROM rd_f ORDER BY id;
DROP TABLE rd_f;
```

省略格式或指定 `DD`、`DDD`、`DAY`、`DY`、`D` 时，日期舍入到天。时间戳在中午及以后会舍入到下一天。指定 `Q` 时，按季度舍入。指定 `WW` 时，按一年中的周舍入。指定 `W` 时，按一月中的周舍入。指定 `HH` 或 `HH24` 时，按小时舍入。指定 `MI` 时，按分钟舍入。指定 `CC` 或 `SCC` 时，按世纪舍入。

```sql
SELECT ROUND(DATE '2020-03-08') FROM SYS_DUMMY;
SELECT ROUND(DATE '2020-03-08', 'DD') FROM SYS_DUMMY;
SELECT ROUND(TIMESTAMP '2020-03-08 12:00:00') FROM SYS_DUMMY;
SELECT ROUND(DATE '2020-02-15', 'Q') FROM SYS_DUMMY;
SELECT ROUND(DATE '2020-02-16', 'Q') FROM SYS_DUMMY;
SELECT ROUND(DATE '2020-03-11', 'DAY') FROM SYS_DUMMY;
SELECT TRUNC(DATE '2020-03-11', 'DAY') FROM SYS_DUMMY;
SELECT ROUND(DATE '2020-03-08', 'WW') FROM SYS_DUMMY;
SELECT ROUND(DATE '2020-03-08', 'W') FROM SYS_DUMMY;
SELECT ROUND(DATE '2020-03-08', 'CC') FROM SYS_DUMMY;
SELECT ROUND(TIMESTAMP '2020-03-08 12:30:00', 'HH') FROM SYS_DUMMY;
SELECT ROUND(TIMESTAMP '2020-03-08 12:30:00', 'HH24') FROM SYS_DUMMY;
SELECT ROUND(TIMESTAMP '2020-03-08 12:30:00', 'MI') FROM SYS_DUMMY;
```

`2020-02-15` 舍入到 `2020-01-01`，`2020-02-16` 舍入到 `2020-04-01`。`2020-03-11` 按周舍入或截断后都落到 `2020-03-08`。

下面的语句演示按舍入后的日期过滤：

```sql
CREATE TABLE rd_f6 (id INT, hire_date DATE);
INSERT INTO rd_f6 VALUES (1, DATE '2020-03-08');
SELECT id, ROUND(hire_date) FROM rd_f6;
DROP TABLE rd_f6;
```
