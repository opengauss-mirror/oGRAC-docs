# 标量子查询表达式

标量子查询返回单行单列。该值就是子查询选择列表项的值。子查询返回 0 行时，结果为 `NULL`。子查询返回多于一行时，语句报错。

标量子查询必须放在自己的括号中。即使外层语法已经带有括号，例如作为内置函数的参数，标量子查询仍要再加一层括号。

```sql
SELECT (SELECT 1 FROM SYS_DUMMY) FROM SYS_DUMMY;
SELECT (SELECT 1 FROM SYS_DUMMY WHERE 1 = 2) FROM SYS_DUMMY;
SELECT dummy, (SELECT COUNT(*) FROM SYS_DUMMY) FROM SYS_DUMMY;
SELECT 1 FROM SYS_DUMMY WHERE 1 = (SELECT 1 FROM SYS_DUMMY);
SELECT NVL((SELECT 1 FROM SYS_DUMMY), 0) FROM SYS_DUMMY;
SELECT NVL((SELECT 1 FROM SYS_DUMMY WHERE 1 = 2), 0) FROM SYS_DUMMY;
```

第二条查询返回空值。`NVL` 示例中，子查询没有返回行时，外层得到 `0`。

相关标量子查询可以引用外层查询的列。概念上，外层每处理一行，相关子查询计算一次。

```sql
CREATE TABLE emp_demo (id INT, n INT);
INSERT INTO emp_demo VALUES (1, 10);
INSERT INTO emp_demo VALUES (1, 20);
SELECT id, (SELECT MAX(n) FROM emp_demo x WHERE x.id = emp_demo.id) AS max_n
FROM emp_demo;
DROP TABLE emp_demo;
```

标量子查询可以出现在选择列表、`WHERE`、`HAVING`、`ORDER BY` 以及函数参数中。

```sql
SELECT dummy FROM SYS_DUMMY ORDER BY (SELECT 1 FROM SYS_DUMMY);
SELECT dummy FROM SYS_DUMMY HAVING (SELECT COUNT(*) FROM SYS_DUMMY) = 1;

CREATE TABLE sqx_emp (id INT, dept_id INT, salary NUMBER);
INSERT INTO sqx_emp VALUES (1, 10, 100);
INSERT INTO sqx_emp VALUES (2, 10, 200);
INSERT INTO sqx_emp VALUES (3, 20, 150);
SELECT id, salary
FROM sqx_emp
WHERE salary > (SELECT AVG(salary) FROM sqx_emp);
SELECT dept_id
FROM sqx_emp
GROUP BY dept_id
HAVING AVG(salary) > (SELECT MIN(salary) FROM sqx_emp);
DROP TABLE sqx_emp;
```

## 限制

标量子查询不能用作列默认值，不能出现在 `CHECK` 约束中，不能出现在 `GROUP BY` 子句中，也不能作为函数索引表达式。

把标量子查询写进列默认值或 `CHECK` 约束时，语句报错。子查询的一般用法见 [子查询](../queries/queries_subqueries.md)。

下面的语句在选择列表和 `WHERE` 中同时使用标量子查询：

```sql
CREATE TABLE sqx_f (id INT, salary NUMBER);
INSERT INTO sqx_f VALUES (1, 100);
INSERT INTO sqx_f VALUES (2, 200);
SELECT id, (SELECT MAX(salary) FROM sqx_f) AS max_sal FROM sqx_f ORDER BY id;
SELECT id FROM sqx_f WHERE salary = (SELECT MAX(salary) FROM sqx_f);
DROP TABLE sqx_f;
```

## 在更新中使用标量子查询

标量子查询也可以出现在 `UPDATE` 的 `SET` 子句中。下面的语句把工资更新为当前最大值：

```sql
CREATE TABLE sqx_upd (id INT, salary NUMBER);
INSERT INTO sqx_upd VALUES (1, 100);
INSERT INTO sqx_upd VALUES (2, 200);
UPDATE sqx_upd SET salary = (SELECT MAX(salary) FROM sqx_upd) WHERE id = 1;
SELECT id, salary FROM sqx_upd ORDER BY id;
DROP TABLE sqx_upd;
```

## 返回零行时的结果

```sql
CREATE TABLE sqx_z (id INT, salary NUMBER);
INSERT INTO sqx_z VALUES (1, 100);
SELECT id, (SELECT MAX(salary) FROM sqx_z WHERE id = 9) AS max_sal FROM sqx_z;
DROP TABLE sqx_z;
```

标量子查询返回 0 行时，结果为 `NULL`。返回多于一行时报错。
