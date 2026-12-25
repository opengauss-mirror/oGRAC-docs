# VAR_SAMP

## 语法

```
VAR_SAMP([DISTINCT | ALL] expr)
VAR_SAMP([DISTINCT | ALL] expr) OVER (analytic_clause)
```

## 用途

`VAR_SAMP` 返回样本方差。它可以作为聚合函数，也可以作为分析函数。

- `DISTINCT`：先去掉重复值再计算样本方差。
- `ALL`：保留重复值。省略 `DISTINCT` 和 `ALL` 时按 `ALL` 处理。
- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回样本方差。计算时忽略 `NULL`。

## 参数

- `DISTINCT`：先去掉重复值再计算。
- `ALL`：保留重复值。省略时按 `ALL` 处理。
- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回样本方差。

## 空值

计算时忽略 `NULL`。

## 聚合示例

下面的语句返回样本方差：

```sql
SELECT VAR_SAMP(n)
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE vars_demo (deptno INT, sal NUMBER);
INSERT INTO vars_demo VALUES (10, 2500);
INSERT INTO vars_demo VALUES (10, 5000);
INSERT INTO vars_demo VALUES (30, 3000);
INSERT INTO vars_demo VALUES (30, 1500);
SELECT VAR_SAMP(sal) FROM vars_demo;
SELECT deptno, VAR_SAMP(sal) FROM vars_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE vars_demo;
```

下面的语句演示按组计算样本方差：

```sql
CREATE TABLE vs_g4 (deptno INT, sal NUMBER);
INSERT INTO vs_g4 VALUES (10, 2500);
INSERT INTO vs_g4 VALUES (10, 5000);
INSERT INTO vs_g4 VALUES (30, 3000);
SELECT deptno, VAR_SAMP(sal) FROM vs_g4 GROUP BY deptno ORDER BY deptno;
DROP TABLE vs_g4;
```

```sql
SELECT VAR_SAMP(n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
```

下面的语句演示按全部行计算样本方差：

```sql
CREATE TABLE vs_n8 (sal NUMBER);
INSERT INTO vs_n8 VALUES (1000);
INSERT INTO vs_n8 VALUES (2000);
SELECT VAR_SAMP(sal) FROM vs_n8;
DROP TABLE vs_n8;
```

下面的语句用 `DISTINCT` 去掉重复值后再计算样本方差：

```sql
CREATE TABLE vs_dist (v INT);
INSERT INTO vs_dist VALUES (1);
INSERT INTO vs_dist VALUES (1);
INSERT INTO vs_dist VALUES (2);
SELECT VAR_SAMP(v), VAR_SAMP(ALL v), VAR_SAMP(DISTINCT v) FROM vs_dist;
DROP TABLE vs_dist;
```

## 分析示例

下面的语句为每一行返回窗口内的样本方差：

```sql
SELECT n, VAR_SAMP(n) OVER () AS var_samp_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE vars_win (deptno INT, sal NUMBER);
INSERT INTO vars_win VALUES (10, 2500);
INSERT INTO vars_win VALUES (10, 5000);
INSERT INTO vars_win VALUES (30, 3000);
INSERT INTO vars_win VALUES (30, 1500);
SELECT deptno, sal, VAR_SAMP(sal) OVER (PARTITION BY deptno) AS var_sal
FROM vars_win
ORDER BY deptno, sal;
DROP TABLE vars_win;
```
