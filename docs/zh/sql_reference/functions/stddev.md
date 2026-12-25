# STDDEV

## 语法

```
STDDEV([ DISTINCT | ALL ] expr)
STDDEV([ DISTINCT | ALL ] expr) OVER (analytic_clause)
```

## 用途

`STDDEV` 返回 `expr` 的标准差。它可以作为聚合函数，也可以作为分析函数。

- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回标准差。计算时忽略 `NULL`。

如果指定 `DISTINCT`，分析形式只能使用 `analytic_clause` 中的分区子句。不能同时使用排序子句和窗口子句。

## 参数

- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回标准差。

## 空值

计算时忽略 `NULL`。

## 聚合示例

下面的语句返回一组数值的标准差：

```sql
SELECT STDDEV(n)
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT STDDEV(ALL n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT STDDEV(DISTINCT n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 1 FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE std_demo (deptno INT, sal NUMBER);
INSERT INTO std_demo VALUES (10, 2500);
INSERT INTO std_demo VALUES (10, 5000);
INSERT INTO std_demo VALUES (30, 3000);
INSERT INTO std_demo VALUES (30, 1500);
SELECT STDDEV(sal) FROM std_demo;
SELECT deptno, STDDEV(sal) FROM std_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE std_demo;
```

下面的语句演示按组计算标准差：

```sql
CREATE TABLE sd_g4 (deptno INT, sal NUMBER);
INSERT INTO sd_g4 VALUES (10, 2500);
INSERT INTO sd_g4 VALUES (10, 5000);
INSERT INTO sd_g4 VALUES (30, 3000);
SELECT deptno, STDDEV(sal) FROM sd_g4 GROUP BY deptno ORDER BY deptno;
DROP TABLE sd_g4;
```

下面的语句演示全部值为空时返回空值：

```sql
SELECT STDDEV(CAST(NULL AS NUMBER)) FROM SYS_DUMMY;
```

下面的语句演示按组计算后再排序：

```sql
CREATE TABLE sd_n7 (deptno INT, sal NUMBER);
INSERT INTO sd_n7 VALUES (10, 2500);
INSERT INTO sd_n7 VALUES (10, 5000);
SELECT deptno, STDDEV(sal) FROM sd_n7 GROUP BY deptno ORDER BY deptno;
DROP TABLE sd_n7;
```

## 分析示例

下面的语句为每一行返回窗口内的标准差：

```sql
SELECT n, STDDEV(n) OVER () AS stddev_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE std_win (deptno INT, sal NUMBER);
INSERT INTO std_win VALUES (10, 2500);
INSERT INTO std_win VALUES (10, 5000);
INSERT INTO std_win VALUES (30, 3000);
INSERT INTO std_win VALUES (30, 1500);
SELECT deptno, sal, STDDEV(sal) OVER (PARTITION BY deptno) AS stddev_sal
FROM std_win
ORDER BY deptno, sal;
DROP TABLE std_win;
```
