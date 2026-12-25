# MAX

## 语法

```
MAX([ DISTINCT | ALL ] expr)
MAX([ DISTINCT | ALL ] expr) OVER (analytic_clause)
```

## 用途

`MAX` 返回 `expr` 的最大值。它可以作为聚合函数，也可以作为分析函数。

- `expr`：数值、字符或日期时间表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回最大值。忽略 `NULL`。如果全部值为 `NULL`，返回 `NULL`。

字符比较按字符比较规则进行。详见 [数据类型比较规则](../basic_elements/comparison_rules.md)。

## 参数

- `expr`：数值、字符或日期时间表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回最大值。

## 空值

忽略 `NULL`。如果全部值为 `NULL`，返回 `NULL`。

## 聚合示例

下面的语句返回最大值：

```sql
SELECT MAX(1) FROM SYS_DUMMY;
SELECT MAX(ALL n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT MAX(DISTINCT n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT MAX(n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE max_demo (deptno INT, ename VARCHAR2(20), sal NUMBER);
INSERT INTO max_demo VALUES (10, 'CLARK', 2500);
INSERT INTO max_demo VALUES (10, 'KING', 5000);
INSERT INTO max_demo VALUES (30, 'BLAKE', 3000);
SELECT MAX(sal) FROM max_demo;
SELECT MAX(ename) FROM max_demo;
SELECT deptno, MAX(sal) FROM max_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE max_demo;
```

下面的语句演示按组计算最大值：

```sql
CREATE TABLE max_t4 (dept_id INT, salary NUMBER);
INSERT INTO max_t4 VALUES (10, 1000);
INSERT INTO max_t4 VALUES (10, 2000);
INSERT INTO max_t4 VALUES (20, 1500);
SELECT dept_id, MAX(salary) FROM max_t4 GROUP BY dept_id ORDER BY dept_id;
DROP TABLE max_t4;
```

下面的语句演示按全部行计算最大值：

```sql
CREATE TABLE max_n8 (salary NUMBER);
INSERT INTO max_n8 VALUES (1000);
INSERT INTO max_n8 VALUES (2000);
SELECT MAX(salary) FROM max_n8;
DROP TABLE max_n8;
```

## 分析示例

下面的语句为每一行返回窗口内的最大值：

```sql
SELECT n, MAX(n) OVER () AS max_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE max_win (deptno INT, sal NUMBER);
INSERT INTO max_win VALUES (10, 2500);
INSERT INTO max_win VALUES (10, 5000);
INSERT INTO max_win VALUES (30, 3000);
SELECT deptno, sal, MAX(sal) OVER (PARTITION BY deptno) AS max_sal
FROM max_win
ORDER BY deptno, sal;
DROP TABLE max_win;
```
