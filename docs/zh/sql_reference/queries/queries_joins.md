# 连接

连接从两个或多个表、视图或子查询中组合行。`FROM` 中出现多个表时就会形成连接。两个表有同名列时，必须限定这些列名。

## 连接条件

大多数连接至少包含一个连接条件，写在 `FROM` 或 `WHERE` 中。连接条件比较分别来自两表的列。只有连接条件为真的行对才会进入结果。连接条件中的列不必出现在选择列表中。

连接三个或更多表时，数据库先按连接条件连接其中两表，再把结果与下一表连接，直到全部表进入结果。优化器根据连接条件、索引和统计信息决定连接顺序。

含连接条件的 `WHERE` 子句还可以包含只引用单表列的其他条件，用来进一步限制返回行。

```sql
CREATE TABLE j_dept (deptno INT, dname VARCHAR2(20));
CREATE TABLE j_emp (empno INT, deptno INT, name VARCHAR2(20));
CREATE TABLE j_sal (empno INT, sal INT);
INSERT INTO j_dept VALUES (10, 'ACCOUNTING');
INSERT INTO j_dept VALUES (20, 'RESEARCH');
INSERT INTO j_emp VALUES (1, 10, 'A');
INSERT INTO j_emp VALUES (2, 20, 'B');
INSERT INTO j_emp VALUES (3, 10, 'C');
INSERT INTO j_sal VALUES (1, 1000);
INSERT INTO j_sal VALUES (2, 2000);
SELECT e.name, d.dname, s.sal
FROM j_emp e, j_dept d, j_sal s
WHERE e.deptno = d.deptno AND e.empno = s.empno AND d.deptno = 10;
DROP TABLE j_sal;
DROP TABLE j_emp;
DROP TABLE j_dept;
```

## 等值连接

等值连接使用等号比较连接列。等值连接组合指定列上取值相等的行。

```sql
CREATE TABLE j_dept (deptno INT, dname VARCHAR2(20));
CREATE TABLE j_emp (empno INT, deptno INT, name VARCHAR2(20));
INSERT INTO j_dept VALUES (10, 'ACCOUNTING');
INSERT INTO j_dept VALUES (20, 'RESEARCH');
INSERT INTO j_emp VALUES (1, 10, 'A');
INSERT INTO j_emp VALUES (2, 20, 'B');
INSERT INTO j_emp VALUES (3, 10, 'C');
SELECT e.name, d.dname
FROM j_emp e, j_dept d
WHERE e.deptno = d.deptno;
DROP TABLE j_emp;
DROP TABLE j_dept;
```

## 带连接

带连接的连接条件不是等号，而是一个范围。一侧的值落在另一侧给出的上下界之间时，两行匹配。同一张表也可以同时作为范围的两侧。

```sql
CREATE TABLE bj_emp (id INT, sal INT);
CREATE TABLE bj_grade (lo INT, hi INT, grade VARCHAR2(2));
INSERT INTO bj_emp VALUES (1, 1500);
INSERT INTO bj_grade VALUES (1000, 2000, 'B');
SELECT e.id, g.grade
FROM bj_emp e, bj_grade g
WHERE e.sal BETWEEN g.lo AND g.hi;
DROP TABLE bj_emp;
DROP TABLE bj_grade;
```

## 自连接

自连接把一张表与自身连接。表在 `FROM` 中出现两次，并用别名区分。

```sql
CREATE TABLE q_emp_self (empno INT, deptno INT);
INSERT INTO q_emp_self VALUES (1, 10);
INSERT INTO q_emp_self VALUES (2, 10);
SELECT e1.empno, e2.empno
FROM q_emp_self e1, q_emp_self e2
WHERE e1.deptno = e2.deptno AND e1.empno < e2.empno;
DROP TABLE q_emp_self;
```

## 笛卡尔积

两个表没有连接条件时，返回笛卡尔积。每个左表行与每个右表行组合。笛卡尔积总会生成很多行，通常没有用处。例如，两张各有 100 行的表做笛卡尔积会得到 10000 行。除非确实需要，否则应始终写连接条件。`CROSS JOIN` 显式返回笛卡尔积。`JOIN` 或 `INNER JOIN` 省略 `ON` 时，也返回笛卡尔积。外连接必须写出 `ON`。

连接三个或更多表时，如果某一对表没有连接条件，优化器可能选择避免产生中间笛卡尔积的连接顺序。

```sql
CREATE TABLE j_dept (deptno INT, dname VARCHAR2(20));
CREATE TABLE j_emp (empno INT, deptno INT, name VARCHAR2(20));
INSERT INTO j_dept VALUES (10, 'ACCOUNTING');
INSERT INTO j_dept VALUES (20, 'RESEARCH');
INSERT INTO j_emp VALUES (1, 10, 'A');
INSERT INTO j_emp VALUES (2, 20, 'B');
INSERT INTO j_emp VALUES (3, 10, 'C');
SELECT e.name, d.dname FROM j_emp e CROSS JOIN j_dept d;
SELECT e.name, d.dname FROM j_emp e JOIN j_dept d;
DROP TABLE j_emp;
DROP TABLE j_dept;
```

## 内连接

内连接只返回满足连接条件的行。

```sql
CREATE TABLE q_dept (deptno INT, dname VARCHAR2(20));
CREATE TABLE q_emp (empno INT, deptno INT);
INSERT INTO q_dept VALUES (10, 'ACCOUNTING');
INSERT INTO q_emp VALUES (1, 10);
SELECT e.empno, d.dname
FROM q_emp e INNER JOIN q_dept d ON e.deptno = d.deptno;
DROP TABLE q_emp;
DROP TABLE q_dept;
```

## 外连接

外连接在内连接结果之外，还返回一侧或两侧没有匹配行的记录。没有匹配时，另一侧的列以 `NULL` 填充。

- 左外连接返回左表全部行。可以写成 `LEFT JOIN` 或 `LEFT OUTER JOIN`。
- 右外连接返回右表全部行。可以写成 `RIGHT JOIN` 或 `RIGHT OUTER JOIN`。
- 全外连接返回两表全部行。可以写成 `FULL JOIN` 或 `FULL OUTER JOIN`。

```sql
CREATE TABLE oj_a (id INT, name VARCHAR2(10), dept INT);
CREATE TABLE oj_b (id INT, val VARCHAR2(10), dept INT);
INSERT INTO oj_a VALUES (1, 'A', 10);
INSERT INTO oj_a VALUES (2, 'B', 20);
INSERT INTO oj_b VALUES (1, 'X', 10);
INSERT INTO oj_b VALUES (3, 'Y', 30);
SELECT a.id, a.name, b.val
FROM oj_a a LEFT JOIN oj_b b ON a.id = b.id
ORDER BY a.id;
SELECT a.id, b.id, b.val
FROM oj_a a RIGHT JOIN oj_b b ON a.id = b.id
ORDER BY b.id;
SELECT a.id, b.id, a.name, b.val
FROM oj_a a FULL JOIN oj_b b ON a.id = b.id
ORDER BY NVL(a.id, b.id);
```

左外连接返回左表全部行。`id = 2` 的左表行没有匹配，右表列显示为空。右外连接返回右表全部行。`id = 3` 的右表行没有匹配，左表列显示为空。全外连接同时保留两侧没有匹配的行。

`OUTER` 可以省略，也可以写出：

```sql
SELECT a.id, a.name, b.val
FROM oj_a a LEFT OUTER JOIN oj_b b ON a.id = b.id
ORDER BY a.id;
SELECT a.id, b.id, b.val
FROM oj_a a RIGHT OUTER JOIN oj_b b ON a.id = b.id
ORDER BY b.id;
SELECT a.id, b.id, a.name, b.val
FROM oj_a a FULL OUTER JOIN oj_b b ON a.id = b.id
ORDER BY NVL(a.id, b.id);
```

也可以在 `WHERE` 中使用 `(+)` 表示外连接。`(+)` 写在可选表的列上。

```sql
SELECT a.id, b.val
FROM oj_a a, oj_b b
WHERE a.id = b.id(+);
```

左外连接把 `(+)` 写在右表列上。右外连接把 `(+)` 写在左表列上：

```sql
SELECT a.id, b.val
FROM oj_a a, oj_b b
WHERE a.id(+) = b.id;
```

建议优先使用 `LEFT JOIN`、`RIGHT JOIN` 和 `FULL JOIN` 语法。使用 `(+)` 的外连接还受下列限制：

- 同一查询块不能同时使用 `(+)` 和 `FROM` 子句中的 `JOIN` 语法。
- 两表之间有多个连接条件时，每个条件中的可选表列都要写 `(+)`。漏写时，结果按内连接返回，并且不报错。
- 可选表列与常量比较时，也要给该列写 `(+)`。否则只返回内连接结果。
- 不能用 `(+)` 把一张表外连接到自身。自连接本身仍然合法，但需要使用表别名。
- 含 `(+)` 的条件不能与其他条件用 `OR` 组合。
- 含 `(+)` 的列不能用 `IN` 与表达式比较。

下面的语句因为漏写第二个 `(+)`，只返回匹配行：

```sql
SELECT a.id
FROM oj_a a, oj_b b
WHERE a.id = b.id(+) AND a.dept = b.dept;
```

两个条件都写 `(+)` 时，没有匹配的左表行也会返回：

```sql
SELECT a.id
FROM oj_a a, oj_b b
WHERE a.id = b.id(+) AND a.dept = b.dept(+);
```

可选表列与常量比较时，需要写成：

```sql
SELECT a.id, b.val
FROM oj_a a, oj_b b
WHERE a.id = b.id(+) AND b.dept(+) = 10;
```

```sql
DROP TABLE oj_a;
DROP TABLE oj_b;
```

## 反连接

反连接返回左表中在右表没有匹配的行。`NOT IN` 或 `NOT EXISTS` 可以实现反连接。`NOT IN` 遇到 `NULL` 时要特别小心，见 [IN 条件](../conditions/in_condition.md)。

子查询位于 `WHERE` 的 `OR` 分支上时，不能做反连接转换。

```sql
CREATE TABLE j_emp (empno INT, deptno INT, name VARCHAR2(20));
CREATE TABLE j_sal (empno INT, sal INT);
INSERT INTO j_emp VALUES (1, 10, 'A');
INSERT INTO j_emp VALUES (2, 20, 'B');
INSERT INTO j_emp VALUES (3, 10, 'C');
INSERT INTO j_sal VALUES (1, 1000);
INSERT INTO j_sal VALUES (2, 2000);
SELECT e.name FROM j_emp e WHERE NOT EXISTS (SELECT 1 FROM j_sal s WHERE s.empno = e.empno);
SELECT e.name FROM j_emp e WHERE e.empno NOT IN (SELECT empno FROM j_sal);
DROP TABLE j_sal;
DROP TABLE j_emp;
```

## 半连接

半连接返回左表中在右表存在匹配的行。右表有多行匹配时，左表行也不会重复返回。`EXISTS` 子查询可以实现半连接。

子查询位于 `WHERE` 的 `OR` 分支上时，不能做半连接转换。展开后的执行计划见 [嵌套子查询的展开](queries_unnesting.md)。

```sql
CREATE TABLE j_emp (empno INT, deptno INT, name VARCHAR2(20));
CREATE TABLE j_sal (empno INT, sal INT);
INSERT INTO j_emp VALUES (1, 10, 'A');
INSERT INTO j_emp VALUES (2, 20, 'B');
INSERT INTO j_emp VALUES (3, 10, 'C');
INSERT INTO j_sal VALUES (1, 1000);
INSERT INTO j_sal VALUES (2, 2000);
SELECT e.name FROM j_emp e WHERE EXISTS (SELECT 1 FROM j_sal s WHERE s.empno = e.empno);
SELECT e.name FROM j_emp e WHERE e.empno IN (SELECT empno FROM j_sal);
DROP TABLE j_sal;
DROP TABLE j_emp;
```

## 省略 ON 的内连接

`JOIN` 或 `INNER JOIN` 可以不写 `ON`。此时每一行左表记录与每一行右表记录组合，结果与笛卡尔积相同。需要按列匹配时，写出 `ON` 条件，或把条件写在 `WHERE` 中。

```sql
CREATE TABLE jn_emp (id INT, name VARCHAR2(10));
CREATE TABLE jn_dept (id INT, dept_name VARCHAR2(10));
INSERT INTO jn_emp VALUES (1, 'A');
INSERT INTO jn_dept VALUES (10, 'D1');
SELECT e.name, d.dept_name FROM jn_emp e INNER JOIN jn_dept d;
DROP TABLE jn_emp;
DROP TABLE jn_dept;
```
