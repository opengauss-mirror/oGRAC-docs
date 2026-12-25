# MIN

## 语法

```
MIN([ DISTINCT | ALL ] expr)
MIN([ DISTINCT | ALL ] expr) OVER (analytic_clause)
```

## 用途

`MIN` 返回 `expr` 的最小值。它可以作为聚合函数，也可以作为分析函数。

- `expr`：数值、字符或日期时间表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回最小值。忽略 `NULL`。如果全部值为 `NULL`，返回 `NULL`。

字符比较按字符比较规则进行。详见 [数据类型比较规则](../basic_elements/comparison_rules.md)。

## 参数

- `expr`：数值、字符或日期时间表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回最小值。

## 空值

忽略 `NULL`。如果全部值为 `NULL`，返回 `NULL`。

## 聚合示例

下面的语句返回最小值：

```sql
SELECT MIN(1) FROM SYS_DUMMY;
SELECT MIN(ALL n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT MIN(DISTINCT n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT MIN(n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE min_demo (deptno INT, ename VARCHAR2(20), sal NUMBER);
INSERT INTO min_demo VALUES (10, 'CLARK', 2500);
INSERT INTO min_demo VALUES (10, 'KING', 5000);
INSERT INTO min_demo VALUES (30, 'BLAKE', 3000);
SELECT MIN(sal) FROM min_demo;
SELECT MIN(ename) FROM min_demo;
SELECT deptno, MIN(sal) FROM min_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE min_demo;
```

下面的语句演示按组计算最小值：

```sql
CREATE TABLE min_t4 (dept_id INT, salary NUMBER);
INSERT INTO min_t4 VALUES (10, 1000);
INSERT INTO min_t4 VALUES (10, 2000);
INSERT INTO min_t4 VALUES (20, 1500);
SELECT dept_id, MIN(salary) FROM min_t4 GROUP BY dept_id ORDER BY dept_id;
DROP TABLE min_t4;
```

下面的语句演示按全部行计算最小值：

```sql
CREATE TABLE min_n8 (salary NUMBER);
INSERT INTO min_n8 VALUES (1000);
INSERT INTO min_n8 VALUES (2000);
SELECT MIN(salary) FROM min_n8;
DROP TABLE min_n8;
```

## 分析示例

下面的语句为每一行返回窗口内的最小值：

```sql
SELECT n, MIN(n) OVER () AS min_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE min_win (deptno INT, sal NUMBER);
INSERT INTO min_win VALUES (10, 2500);
INSERT INTO min_win VALUES (10, 5000);
INSERT INTO min_win VALUES (30, 3000);
SELECT deptno, sal, MIN(sal) OVER (PARTITION BY deptno) AS min_sal
FROM min_win
ORDER BY deptno, sal;
DROP TABLE min_win;
```
