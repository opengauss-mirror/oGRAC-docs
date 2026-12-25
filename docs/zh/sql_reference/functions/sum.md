# SUM

## 语法

```
SUM([ DISTINCT | ALL ] expr)
SUM([ DISTINCT | ALL ] expr) OVER (analytic_clause)
```

## 用途

`SUM` 返回 `expr` 的总和。它可以作为聚合函数，也可以作为分析函数。

- `DISTINCT`：只对不重复值求和。

- `ALL`：对全部值求和，是默认值。

- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回总和。计算时忽略 `NULL`。如果全部值为 `NULL`，返回 `NULL`。没有选中行时也返回 `NULL`。

如果指定 `DISTINCT`，分析形式只能使用 `analytic_clause` 中的分区子句。不能同时使用排序子句和窗口子句。

## 参数

- `DISTINCT`：只对不重复值求和。

- `ALL`：对全部值求和，是默认值。

- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回 `expr` 的总和。

## 空值

计算时忽略 `NULL`。如果全部值为 `NULL`，返回 `NULL`。没有选中行时也返回 `NULL`。

## 聚合示例

下面的语句计算总和，并忽略空值：

```sql
SELECT SUM(1) FROM SYS_DUMMY;
SELECT SUM(ALL 1) FROM SYS_DUMMY;
SELECT SUM(DISTINCT n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 1 FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT SUM(sal) FROM (
  SELECT 5000 AS sal FROM SYS_DUMMY
  UNION ALL
  SELECT 3000 FROM SYS_DUMMY
  UNION ALL
  SELECT NULL FROM SYS_DUMMY
);

CREATE TABLE sum_demo (deptno INT, sal NUMBER);
INSERT INTO sum_demo VALUES (10, 5000);
INSERT INTO sum_demo VALUES (10, 2500);
INSERT INTO sum_demo VALUES (30, 3000);
INSERT INTO sum_demo VALUES (30, NULL);
SELECT SUM(sal) FROM sum_demo;
SELECT deptno, SUM(sal) FROM sum_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE sum_demo;
```

下面的语句演示按全部行计算总和：

```sql
CREATE TABLE sum_n8 (salary NUMBER);
INSERT INTO sum_n8 VALUES (1000);
INSERT INTO sum_n8 VALUES (2000);
SELECT SUM(salary) FROM sum_n8;
DROP TABLE sum_n8;
```

## 分析示例

下面的语句为每一行返回窗口内的总和：

```sql
SELECT n, SUM(n) OVER () AS sum_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE sum_win (deptno INT, sal NUMBER);
INSERT INTO sum_win VALUES (10, 5000);
INSERT INTO sum_win VALUES (10, 2500);
INSERT INTO sum_win VALUES (30, 3000);
SELECT deptno, sal,
       SUM(sal) OVER (PARTITION BY deptno ORDER BY sal) AS run_sal
FROM sum_win
ORDER BY deptno, sal;
DROP TABLE sum_win;
```
