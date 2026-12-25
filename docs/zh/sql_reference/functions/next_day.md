# NEXT_DAY

## 语法

```
NEXT_DAY(date, { char | n })
```

## 用途

`NEXT_DAY` 返回指定日期之后的下一个指定星期几。

- `date`：起始日期。

- `char`：星期名称，例如 `MONDAY` 或 `MON`。

- `n`：星期序号。`1` 表示星期日，`2` 表示星期一，依此类推，`7` 表示星期六。

返回下一个匹配日期。

## 参数

- `date`：起始日期。

- `char`：星期名称，例如 `MONDAY` 或 `MON`。

- `n`：星期序号。`1` 表示星期日，`2` 表示星期一，依此类推，`7` 表示星期六。

## 返回值

返回下一个匹配日期。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回指定日期之后的下一个星期一：

```sql
SELECT NEXT_DAY(DATE '2020-03-08', 'MONDAY') FROM SYS_DUMMY;
SELECT NEXT_DAY(DATE '2020-03-08', NULL) FROM SYS_DUMMY;
SELECT NEXT_DAY(DATE '2020-03-08', 'SUNDAY') FROM SYS_DUMMY;
SELECT NEXT_DAY(DATE '2020-03-08', 'MON') FROM SYS_DUMMY;
SELECT NEXT_DAY(DATE '2020-03-08', 'SUN') FROM SYS_DUMMY;
SELECT NEXT_DAY(DATE '2020-03-08', 1) FROM SYS_DUMMY;
SELECT NEXT_DAY(DATE '2020-03-08', 2) FROM SYS_DUMMY;
SELECT NEXT_DAY(DATE '2020-03-08', 7) FROM SYS_DUMMY;
```

下面的语句返回入职日期之后的下一个星期一：

```sql
CREATE TABLE nd_demo (id INT, hire_date DATE);
INSERT INTO nd_demo VALUES (1, DATE '2020-03-08');
INSERT INTO nd_demo VALUES (2, DATE '2020-03-09');
SELECT id, NEXT_DAY(hire_date, 'MONDAY') FROM nd_demo ORDER BY id;
DROP TABLE nd_demo;
```

返回值总是晚于输入日期。输入日期本身就是指定星期几时，返回再下一个该星期几。

下面的语句按下一个星期一过滤：

```sql
CREATE TABLE nd_f (id INT, hire_date DATE);
INSERT INTO nd_f VALUES (1, DATE '2020-03-08');
INSERT INTO nd_f VALUES (2, DATE '2020-03-09');
SELECT id FROM nd_f WHERE NEXT_DAY(hire_date, 'MONDAY') = DATE '2020-03-09';
DROP TABLE nd_f;
```

