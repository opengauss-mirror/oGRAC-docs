# GREATEST

## 语法

```
GREATEST(expr [, expr]...)
```

## 用途

`GREATEST` 返回参数列表中的最大值。参数可以是数值、字符或日期时间，但同一调用中的参数类型应兼容。

- `expr`：待比较的表达式，至少两个。后续参数会按第一个参数的类型进行转换。

返回最大值。比较规则见 [数据类型比较规则](../basic_elements/comparison_rules.md)。任一参数为 `NULL` 时返回 `NULL`。

## 参数

- `expr`：待比较的表达式，至少两个。后续参数会按第一个参数的类型进行转换。

## 返回值

返回最大值。比较规则见 [数据类型比较规则](../basic_elements/comparison_rules.md)。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回数值、字符和日期中的最大值：

```sql
SELECT GREATEST(1, 3, 2) FROM SYS_DUMMY;
SELECT GREATEST('a', 'c', 'b') FROM SYS_DUMMY;
SELECT GREATEST(DATE '2020-03-08', DATE '2020-03-09') FROM SYS_DUMMY;
SELECT GREATEST(1, NULL, 2) FROM SYS_DUMMY;
```

下面的语句返回每行两个数值中的较大值：

```sql
CREATE TABLE gt_demo (id INT, a NUMBER, b NUMBER);
INSERT INTO gt_demo VALUES (1, 10, 20);
INSERT INTO gt_demo VALUES (2, 30, 5);
INSERT INTO gt_demo VALUES (3, 7, NULL);
SELECT id, GREATEST(a, b) FROM gt_demo ORDER BY id;
DROP TABLE gt_demo;
```

同一调用中的参数类型应兼容。字符比较按字符比较规则进行。

下面的语句按较大值过滤：

```sql
CREATE TABLE gt_f (id INT, a NUMBER, b NUMBER);
INSERT INTO gt_f VALUES (1, 10, 20);
INSERT INTO gt_f VALUES (2, 30, 5);
SELECT id FROM gt_f WHERE GREATEST(a, b) >= 20 ORDER BY id;
DROP TABLE gt_f;
```

