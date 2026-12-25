# MONTHS_BETWEEN

## 语法

```
MONTHS_BETWEEN(date1, date2)
```

## 用途

`MONTHS_BETWEEN` 返回两个日期之间的月数。

- `date1`、`date2`：日期表达式。

返回 `date1 - date2` 的月数。`date1` 晚于 `date2` 时返回正数，否则返回负数。两个日期都是月末，或日相同，结果为整数。

## 参数

- `date1`、`date2`：日期表达式。

## 返回值

返回 `date1 - date2` 的月数。`MONTHS_BETWEEN(DATE '2020-03-08', DATE '2020-01-08')` 返回 2。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回两个日期之间的月数：

```sql
SELECT MONTHS_BETWEEN(DATE '2020-03-08', DATE '2020-01-08') FROM SYS_DUMMY;
SELECT MONTHS_BETWEEN(DATE '2020-01-08', DATE '2020-03-08') FROM SYS_DUMMY;
SELECT MONTHS_BETWEEN(DATE '2020-03-08', NULL) FROM SYS_DUMMY;
```

下面的语句计算两个日期之间的月数：

```sql
CREATE TABLE mb_demo (id INT, d1 DATE, d2 DATE);
INSERT INTO mb_demo VALUES (1, DATE '2020-03-08', DATE '2020-01-08');
INSERT INTO mb_demo VALUES (2, DATE '2020-06-01', DATE '2020-03-01');
SELECT id, MONTHS_BETWEEN(d1, d2) FROM mb_demo ORDER BY id;
DROP TABLE mb_demo;
```

结果可以是小数。日期 1 晚于日期 2 时返回正数，否则返回负数。

下面的语句返回带小数的月数差，并按整数月数过滤：

```sql
CREATE TABLE mb_f (id INT, d1 DATE, d2 DATE);
INSERT INTO mb_f VALUES (1, DATE '2020-03-15', DATE '2020-01-08');
INSERT INTO mb_f VALUES (2, DATE '2020-06-01', DATE '2020-03-01');
SELECT id, MONTHS_BETWEEN(d1, d2) FROM mb_f ORDER BY id;
SELECT id FROM mb_f WHERE MONTHS_BETWEEN(d1, d2) >= 3 ORDER BY id;
DROP TABLE mb_f;
```

