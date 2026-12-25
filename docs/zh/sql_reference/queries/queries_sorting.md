# 排序

## 排序键

使用 `ORDER BY` 排列查询结果。没有 `ORDER BY` 时，不保证多次执行同一查询会按相同顺序返回行。需要稳定顺序时，应显式写出 `ORDER BY`。

可以按列名、别名、表达式或选择列表位置排序。按位置排序适合选择列表表达式较长的情况，不必在 `ORDER BY` 中重复整个表达式。位置从 1 开始，对应选择列表中的第 n 项。

`ORDER BY` 中的列不必出现在选择列表中。需要按未选出的列排序时，可以直接写出该列名。

```sql
SELECT dummy FROM SYS_DUMMY ORDER BY dummy;
SELECT dummy, 1 AS n FROM SYS_DUMMY ORDER BY 2;
SELECT dummy AS d FROM SYS_DUMMY ORDER BY d;
```

## 排序方向

升序是默认方向，也可以显式写 `ASC`。降序写 `DESC`。多个排序键按书写顺序依次比较。前一个键相等时，再比较后一个键。

```sql
CREATE TABLE q_sort_dir (id INT, name VARCHAR2(20));
INSERT INTO q_sort_dir VALUES (2, 'B');
INSERT INTO q_sort_dir VALUES (1, 'A');
INSERT INTO q_sort_dir VALUES (3, 'A');
SELECT id, name FROM q_sort_dir ORDER BY name ASC, id DESC;
DROP TABLE q_sort_dir;
```

## 空值位置

`NULLS FIRST` 和 `NULLS LAST` 指定空值位置。升序时，省略该子句则空值排在后面。降序时，省略该子句则空值排在前面。

```sql
CREATE TABLE q_sort_demo (id INT, name VARCHAR2(20));
INSERT INTO q_sort_demo VALUES (2, 'B');
INSERT INTO q_sort_demo VALUES (1, NULL);
INSERT INTO q_sort_demo VALUES (3, 'A');
SELECT id, name FROM q_sort_demo ORDER BY name ASC NULLS LAST, id;
SELECT id, name FROM q_sort_demo ORDER BY 2 DESC NULLS FIRST;
DROP TABLE q_sort_demo;
```

字符排序默认按二进制规则进行。字符比较规则见 [数据类型比较规则](../basic_elements/comparison_rules.md)。

## 复合查询和层次查询

复合查询的 `ORDER BY` 必须使用位置或别名，并且只能出现在最后一个分支之后。选择列表中的表达式如果要在 `ORDER BY` 中引用，必须指定别名。详见 [集合查询](queries_set.md)。

层次查询中，普通 `ORDER BY` 会重排全部结果行，不再保持层次顺序。需要排列同一父行下的兄弟行时，使用 `ORDER SIBLINGS BY`。详见 [层次查询](queries_hierarchical.md)。

## 与行数限制一起使用

`ORDER BY` 与 `ROWNUM` 同时出现在同一层查询时，返回行不一定是排序后的前若干行。需要先排序再限制行数时，把排序放进子查询，或使用 `LIMIT`。详见 [ROWNUM 伪列](../pseudocolumns/rownum_pseudocolumn.md) 和 [SELECT](../statements/select.md)。

```sql
SELECT dummy FROM SYS_DUMMY ORDER BY dummy LIMIT 1;
```

## 按表达式排序

`ORDER BY` 可以按表达式排序，不必先把表达式放进选择列表。按位置排序时，位置必须落在选择列表范围内。

```sql
CREATE TABLE q_sort_expr (id INT, name VARCHAR2(20));
INSERT INTO q_sort_expr VALUES (2, 'bb');
INSERT INTO q_sort_expr VALUES (1, 'a');
SELECT name FROM q_sort_expr ORDER BY LENGTH(name), name;
SELECT name FROM q_sort_expr ORDER BY 1;
DROP TABLE q_sort_expr;
```

## 按未选出的列排序

`ORDER BY` 中的列不必出现在选择列表中。下面的语句只返回姓名，但按工资排序：

```sql
CREATE TABLE q_sort_hide (id INT, name VARCHAR2(20), salary NUMBER);
INSERT INTO q_sort_hide VALUES (1, 'A', 1500);
INSERT INTO q_sort_hide VALUES (2, 'B', 1000);
INSERT INTO q_sort_hide VALUES (3, 'C', 1200);
SELECT name FROM q_sort_hide ORDER BY salary;
DROP TABLE q_sort_hide;
```

## 先排序再限制行数

同一层查询中同时写 `ORDER BY` 和 `ROWNUM` 时，行号在排序前分配。需要先排序再取前若干行时，把排序放进子查询，或直接使用 `LIMIT`。

```sql
CREATE TABLE q_sort_top (id INT, salary NUMBER);
INSERT INTO q_sort_top VALUES (1, 1500);
INSERT INTO q_sort_top VALUES (2, 1000);
INSERT INTO q_sort_top VALUES (3, 1200);
SELECT id, salary FROM (
  SELECT id, salary FROM q_sort_top ORDER BY salary DESC
) WHERE ROWNUM <= 2;
SELECT id, salary FROM q_sort_top ORDER BY salary DESC LIMIT 2;
DROP TABLE q_sort_top;
```
