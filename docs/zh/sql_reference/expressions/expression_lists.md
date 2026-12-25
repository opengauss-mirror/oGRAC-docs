# 表达式列表

表达式列表由其他表达式组合而成。表达式列表可以出现在比较条件、成员条件以及查询和子查询的 `GROUP BY` 子句中。比较条件或成员条件中的表达式列表有时称为行值构造器。

## 条件中的表达式列表

成员条件中的表达式列表可以是：

- 一个或多个用逗号分隔的表达式
- 一组或多组表达式，每组包含相同个数的表达式

后一种写法中：

- 每组用括号括起
- 每组的表达式个数必须相同
- 每组的表达式个数必须与 `IN` 左侧的表达式个数一致

下面这些都是条件中合法的表达式列表：

```
(10, 20, 40)
('SCOTT', 'BLAKE', 'TAYLOR')
(('Guy', 'Himuro', 'GHIMURO'), ('Karen', 'Colmenares', 'KCOLMENA'))
```

```sql
SELECT 1 FROM SYS_DUMMY WHERE 2 IN (1, 2, 3);
SELECT 1 FROM SYS_DUMMY WHERE 'A' IN ('A', 'B', 'C');
SELECT 1 FROM SYS_DUMMY WHERE (1, 'A') IN ((1, 'A'), (2, 'B'));
```

第三例中，每一组都必须包含两个表达式，并且分别与 `IN` 左侧的两个表达式对应。成员条件的完整规则见 [IN 条件](../conditions/in_condition.md)。比较条件见 [比较条件](../conditions/comparison_conditions.md)。

`IN` 列表可以包含 1000 个以上的表达式。列表过长时，语句更难阅读，也更难维护。能改写成子查询时，优先使用子查询。

## GROUP BY 中的表达式列表

简单 `GROUP BY` 可以使用逗号分隔的表达式列表，也可以把整个列表放在括号中：

```sql
CREATE TABLE emp_demo (id INT, salary NUMBER);
INSERT INTO emp_demo VALUES (10, 1000);
INSERT INTO emp_demo VALUES (10, 1500);
SELECT id, MIN(salary), MAX(salary) FROM emp_demo GROUP BY id;
SELECT id, MIN(salary), MAX(salary) FROM emp_demo GROUP BY (id);
DROP TABLE emp_demo;
```

`ROLLUP`、`CUBE` 和 `GROUPING SETS` 可以在同一个 `GROUP BY` 中组合单列和成组表达式：

```sql
CREATE TABLE gs_demo (a INT, b INT, n INT);
INSERT INTO gs_demo VALUES (1, 10, 5);
INSERT INTO gs_demo VALUES (1, 20, 7);
INSERT INTO gs_demo VALUES (2, 10, 9);
SELECT a, b, SUM(n) FROM gs_demo GROUP BY GROUPING SETS ((a, b), (a), ());
SELECT a, b, SUM(n) FROM gs_demo GROUP BY ROLLUP (a, b);
DROP TABLE gs_demo;
```

`GROUPING SETS ((a, b), (a), ())` 分别按 `(a, b)`、按 `a`、以及按全部行聚合。空括号表示总计。

## 多列比较中的表达式列表

比较条件也可以使用表达式列表。下面的语句判断两列是否同时匹配：

```sql
CREATE TABLE el_demo (id INT, dept_id INT, name VARCHAR2(20));
INSERT INTO el_demo VALUES (1, 10, 'A');
INSERT INTO el_demo VALUES (2, 20, 'B');
SELECT id FROM el_demo WHERE (dept_id, name) IN ((10, 'A'), (30, 'C'));
DROP TABLE el_demo;
```

## 使用限制

- `IN` 右侧每一组的表达式个数必须与左侧一致。
- `GROUP BY` 可以使用逗号分隔的表达式列表，也可以把整个列表放在括号中。
- `ROLLUP`、`CUBE` 和 `GROUPING SETS` 可以组合单列和成组表达式。

## 在更新中使用表达式列表

表达式列表可以出现在多列赋值中。下面的语句用表达式列表同时更新两列：

```sql
CREATE TABLE el_upd (id INT, dept_id INT, name VARCHAR2(20));
INSERT INTO el_upd VALUES (1, 10, 'A');
UPDATE el_upd SET (dept_id, name) = (SELECT 20, 'B' FROM SYS_DUMMY) WHERE id = 1;
SELECT id, dept_id, name FROM el_upd;
DROP TABLE el_upd;
```
