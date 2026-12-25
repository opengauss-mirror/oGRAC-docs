# 子查询

## 用途

子查询用于回答多步问题。例如，要找出某个部门中的人员，可以先用子查询确定该部门，再用外层 `SELECT` 回答原问题。`FROM` 子句中的子查询也称为内联视图。内联视图中可以嵌套任意层子查询。`WHERE` 子句中的子查询也称为嵌套子查询。

子查询可以再包含子查询。`FROM` 子句中的内联视图可以继续嵌套。

子查询中的列如果与外层语句中的列同名，必须用表名或别名限定外层列。为便于阅读，子查询中的列也应使用表名、视图名或别名限定。

## 子查询类型

按返回结果，子查询可以分为三类：

- 标量子查询：返回单行单列，可以作为表达式使用。
- 单列子查询：返回一列多行，常用于 `IN`、`ANY`、`ALL`。
- 多列子查询：返回多列，常用于多列 `IN` 或内联视图。

按是否引用外层列，子查询可以分为两类：

- 不相关子查询：不引用外层语句中的列，通常先计算一次。
- 相关子查询：引用外层语句中的列，外层每处理一行，概念上重新计算一次。

## 相关子查询

嵌套子查询引用了上层父语句中的列时，数据库执行相关子查询。父语句可以是 `SELECT`、`UPDATE` 或 `DELETE`。概念上，父语句每处理一行，相关子查询计算一次。优化器可能把它改写成连接，或使用其他语义等价的写法。子查询中未限定的列，先在子查询列出的表中解析，再在父语句列出的表中解析。

相关子查询回答的问题依赖父语句当前处理行中的值。例如，可以用相关子查询找出工资高于本部门平均工资的人员。

```sql
CREATE TABLE sq_emp (id INT, dept_id INT, salary NUMBER);
INSERT INTO sq_emp VALUES (1, 10, 100);
INSERT INTO sq_emp VALUES (2, 10, 200);
INSERT INTO sq_emp VALUES (3, 20, 150);
SELECT id, salary
FROM sq_emp e
WHERE salary > (
  SELECT AVG(salary) FROM sq_emp WHERE dept_id = e.dept_id
);
DROP TABLE sq_emp;
```

## 使用位置

子查询可用于：

- 定义 `INSERT` 或 `CREATE TABLE AS` 要写入的行
- 定义视图要包含的行
- 为 `UPDATE` 提供新值
- 为 `SELECT`、`UPDATE`、`DELETE` 的 `WHERE`、`HAVING` 或 `START WITH` 提供条件值
- 作为外层查询要操作的表。把子查询放在包含查询的 `FROM` 子句中，用法与表名相同。`INSERT`、`UPDATE` 和 `DELETE` 也可以这样使用子查询。

标量子查询返回单行单列，是一种合法表达式。多数需要表达式的位置都可以使用标量子查询。详见 [标量子查询表达式](../expressions/scalar_subquery_expressions.md)。

```sql
SELECT dummy FROM SYS_DUMMY WHERE dummy IN (SELECT dummy FROM SYS_DUMMY);
SELECT (SELECT dummy FROM SYS_DUMMY) FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY d WHERE EXISTS (SELECT 1 FROM SYS_DUMMY WHERE dummy = d.dummy);
```

子查询也可以用在 `UPDATE`、`DELETE` 和 `HAVING` 中：

```sql
CREATE TABLE sq_dept (dept_id INT, dept_name VARCHAR2(20));
CREATE TABLE sq_emp2 (id INT, dept_id INT, salary NUMBER);
INSERT INTO sq_dept VALUES (10, 'ACCOUNTING');
INSERT INTO sq_dept VALUES (20, 'RESEARCH');
INSERT INTO sq_emp2 VALUES (1, 10, 100);
INSERT INTO sq_emp2 VALUES (2, 10, 200);
INSERT INTO sq_emp2 VALUES (3, 20, 150);
SELECT dept_name
FROM sq_dept
WHERE dept_id IN (SELECT dept_id FROM sq_emp2 WHERE salary >= 150);
SELECT dept_id, AVG(salary) AS avg_sal
FROM sq_emp2
GROUP BY dept_id
HAVING AVG(salary) >= (SELECT AVG(salary) FROM sq_emp2);
UPDATE sq_emp2
SET salary = salary + 10
WHERE dept_id = (SELECT dept_id FROM sq_dept WHERE dept_name = 'RESEARCH');
DELETE FROM sq_emp2
WHERE dept_id IN (SELECT dept_id FROM sq_dept WHERE dept_name = 'ACCOUNTING');
DROP TABLE sq_emp2;
DROP TABLE sq_dept;
```

## 内联视图

`FROM` 中的子查询必须有别名，也可以写成 `AS alias`。别名后面可以再写列别名清单。外层查询按别名引用内联视图的列。内联视图可以先过滤、分组或连接，再交给外层查询继续处理。

```sql
SELECT v.dummy
FROM (SELECT dummy FROM SYS_DUMMY) v;
SELECT v.x
FROM (SELECT dummy FROM SYS_DUMMY) v (x);

CREATE TABLE sq_emp3 (id INT, dept_id INT, salary NUMBER);
INSERT INTO sq_emp3 VALUES (1, 10, 100);
INSERT INTO sq_emp3 VALUES (2, 10, 200);
INSERT INTO sq_emp3 VALUES (3, 20, 150);
SELECT v.dept_id, v.avg_sal
FROM (
  SELECT dept_id, AVG(salary) AS avg_sal
  FROM sq_emp3
  GROUP BY dept_id
) v
WHERE v.avg_sal >= 150;
DROP TABLE sq_emp3;
```

## 命名子查询

命名子查询用 `WITH query_name AS (subquery)` 定义，主查询按名称引用。同一语句中可以定义多个命名子查询，后面的命名子查询可以引用前面已经定义的名称。

```sql
WITH q AS (SELECT dummy FROM SYS_DUMMY)
SELECT dummy FROM q;

CREATE TABLE sq_emp4 (id INT, dept_id INT, salary NUMBER);
INSERT INTO sq_emp4 VALUES (1, 10, 100);
INSERT INTO sq_emp4 VALUES (2, 10, 200);
INSERT INTO sq_emp4 VALUES (3, 20, 150);
WITH dept_avg AS (
  SELECT dept_id, AVG(salary) AS avg_sal
  FROM sq_emp4
  GROUP BY dept_id
)
SELECT e.id, e.salary, d.avg_sal
FROM sq_emp4 e, dept_avg d
WHERE e.dept_id = d.dept_id AND e.salary > d.avg_sal;
DROP TABLE sq_emp4;
```

嵌套子查询的展开见 [嵌套子查询的展开](queries_unnesting.md)。
