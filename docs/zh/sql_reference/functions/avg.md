# AVG

## 语法

```
AVG([ DISTINCT | ALL ] expr)
AVG([ DISTINCT | ALL ] expr) OVER (analytic_clause)
```

## 用途

`AVG` 返回 `expr` 的平均值。它可以作为聚合函数，也可以作为分析函数。

该函数接受任何数值类型，或任何能隐式转换为数值类型的非数值类型。返回类型与参数的数值类型相同。

- `DISTINCT`：只对不重复值求平均。

- `ALL`：对全部值求平均，是默认值。

- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

计算时忽略 `NULL`。如果全部值为 `NULL`，返回 `NULL`。

如果指定 `DISTINCT`，分析形式只能使用 `analytic_clause` 中的分区子句。不能同时使用排序子句和窗口子句。

## 参数

- `DISTINCT`：只对不重复值求平均。

- `ALL`：对全部值求平均，是默认值。

- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

`AVG` 返回 `expr` 的平均值。返回类型与参数的数值类型相同。

## 空值

计算时忽略 `NULL`。如果全部值为 `NULL`，返回 `NULL`。

## 聚合示例

下面的语句计算平均值，并演示 `DISTINCT`：

```sql
SELECT AVG(sal) FROM (
  SELECT 5000 AS sal FROM SYS_DUMMY
  UNION ALL
  SELECT 3000 FROM SYS_DUMMY
);
SELECT AVG(DISTINCT sal) FROM (
  SELECT 100 AS sal FROM SYS_DUMMY
  UNION ALL
  SELECT 100 FROM SYS_DUMMY
  UNION ALL
  SELECT 200 FROM SYS_DUMMY
);

CREATE TABLE avg_demo (deptno INT, sal NUMBER);
INSERT INTO avg_demo VALUES (10, 5000);
INSERT INTO avg_demo VALUES (10, 2500);
INSERT INTO avg_demo VALUES (30, 3000);
INSERT INTO avg_demo VALUES (30, 3000);
INSERT INTO avg_demo VALUES (30, NULL);
SELECT AVG(sal) FROM avg_demo;
SELECT AVG(ALL sal) FROM avg_demo;
SELECT AVG(DISTINCT sal) FROM avg_demo;
SELECT deptno, AVG(sal) FROM avg_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE avg_demo;
```

`AVG(sal)` 忽略空值。`AVG(DISTINCT sal)` 先去掉重复工资再求平均。

下面的语句演示分组后再计算平均值：

```sql
CREATE TABLE avg_g4 (deptno INT, sal NUMBER);
INSERT INTO avg_g4 VALUES (10, 5000);
INSERT INTO avg_g4 VALUES (10, 2500);
INSERT INTO avg_g4 VALUES (30, 3000);
SELECT deptno, AVG(sal) FROM avg_g4 GROUP BY deptno ORDER BY deptno;
DROP TABLE avg_g4;
```

下面的语句演示去掉重复值后再求平均：

```sql
CREATE TABLE avg_d8 (sal NUMBER);
INSERT INTO avg_d8 VALUES (100);
INSERT INTO avg_d8 VALUES (100);
INSERT INTO avg_d8 VALUES (200);
SELECT AVG(DISTINCT sal) FROM avg_d8;
DROP TABLE avg_d8;
```

## 分析示例

下面的语句为每一行返回窗口内的平均值：

```sql
SELECT n, AVG(n) OVER () AS avg_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE avg_win (deptno INT, sal NUMBER);
INSERT INTO avg_win VALUES (10, 5000);
INSERT INTO avg_win VALUES (10, 2500);
INSERT INTO avg_win VALUES (30, 3000);
SELECT deptno, sal, AVG(sal) OVER (PARTITION BY deptno) AS avg_sal
FROM avg_win
ORDER BY deptno, sal;
DROP TABLE avg_win;
```
