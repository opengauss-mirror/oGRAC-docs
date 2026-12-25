# LEAST

## 语法

```
LEAST(expr [, expr]...)
```

## 用途

`LEAST` 返回参数列表中的最小值。参数可以是数值、字符或日期时间，但同一调用中的参数类型应兼容。

- `expr`：待比较的表达式，至少两个。后续参数会按第一个参数的类型进行转换。

返回最小值。任一参数为 `NULL` 时返回 `NULL`。

## 参数

- `expr`：待比较的表达式，至少两个。后续参数会按第一个参数的类型进行转换。

## 返回值

返回最小值。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回数值、字符和日期中的最小值：

```sql
SELECT LEAST(1, 3, 2) FROM SYS_DUMMY;
SELECT LEAST('b', 'a', 'c') FROM SYS_DUMMY;
SELECT LEAST(DATE '2020-03-08', DATE '2020-03-09') FROM SYS_DUMMY;
SELECT LEAST(1, NULL, 2) FROM SYS_DUMMY;
```

下面的语句返回每行两个数值中的较小值：

```sql
CREATE TABLE lt_demo (id INT, a NUMBER, b NUMBER);
INSERT INTO lt_demo VALUES (1, 10, 20);
INSERT INTO lt_demo VALUES (2, 30, 5);
INSERT INTO lt_demo VALUES (3, 7, NULL);
SELECT id, LEAST(a, b) FROM lt_demo ORDER BY id;
DROP TABLE lt_demo;
```

同一调用中的参数类型应兼容。任一参数为 `NULL` 时返回 `NULL`。

下面的语句按较小值过滤：

```sql
CREATE TABLE lt_f (id INT, a NUMBER, b NUMBER);
INSERT INTO lt_f VALUES (1, 10, 20);
INSERT INTO lt_f VALUES (2, 30, 5);
SELECT id FROM lt_f WHERE LEAST(a, b) <= 10 ORDER BY id;
DROP TABLE lt_f;
```

