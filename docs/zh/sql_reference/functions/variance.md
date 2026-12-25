# VARIANCE

## 语法

```
VARIANCE([ DISTINCT | ALL ] expr)
VARIANCE([ DISTINCT | ALL ] expr) OVER (analytic_clause)
```

## 用途

`VARIANCE` 返回 `expr` 的方差。它可以作为聚合函数，也可以作为分析函数。

- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回方差。计算时忽略 `NULL`。

如果指定 `DISTINCT`，分析形式只能使用 `analytic_clause` 中的分区子句。不能同时使用排序子句和窗口子句。

## 参数

- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回方差。

## 空值

计算时忽略 `NULL`。

## 聚合示例

下面的语句返回一组数值的方差：

```sql
SELECT VARIANCE(n)
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT VARIANCE(ALL n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT VARIANCE(DISTINCT n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 1 FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE var_demo (deptno INT, sal NUMBER);
INSERT INTO var_demo VALUES (10, 2500);
INSERT INTO var_demo VALUES (10, 5000);
INSERT INTO var_demo VALUES (30, 3000);
INSERT INTO var_demo VALUES (30, 1500);
SELECT VARIANCE(sal) FROM var_demo;
SELECT deptno, VARIANCE(sal) FROM var_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE var_demo;
```

下面的语句演示按组计算方差：

```sql
CREATE TABLE var_g4 (deptno INT, sal NUMBER);
INSERT INTO var_g4 VALUES (10, 2500);
INSERT INTO var_g4 VALUES (10, 5000);
INSERT INTO var_g4 VALUES (30, 3000);
SELECT deptno, VARIANCE(sal) FROM var_g4 GROUP BY deptno ORDER BY deptno;
DROP TABLE var_g4;
```

下面的语句演示按全部行计算方差：

```sql
CREATE TABLE var_f6 (sal NUMBER);
INSERT INTO var_f6 VALUES (1000);
INSERT INTO var_f6 VALUES (2000);
SELECT VARIANCE(sal) FROM var_f6;
DROP TABLE var_f6;
```

下面的语句演示空值不参与方差计算：

```sql
CREATE TABLE var_n8 (sal NUMBER);
INSERT INTO var_n8 VALUES (1000);
INSERT INTO var_n8 VALUES (NULL);
INSERT INTO var_n8 VALUES (2000);
SELECT VARIANCE(sal) FROM var_n8;
DROP TABLE var_n8;
```

## 分析示例

下面的语句为每一行返回窗口内的方差：

```sql
SELECT n, VARIANCE(n) OVER (ORDER BY n) AS variance_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE var_win (deptno INT, sal NUMBER);
INSERT INTO var_win VALUES (10, 2500);
INSERT INTO var_win VALUES (10, 5000);
INSERT INTO var_win VALUES (30, 3000);
INSERT INTO var_win VALUES (30, 1500);
SELECT deptno, sal, VARIANCE(sal) OVER (PARTITION BY deptno) AS variance_sal
FROM var_win
ORDER BY deptno, sal;
DROP TABLE var_win;
```
