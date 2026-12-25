# CORR

## 语法

```
CORR(expr1, expr2)
CORR(expr1, expr2) OVER (analytic_clause)
```

## 用途

`CORR` 返回两组数值的相关系数。它可以作为聚合函数，也可以作为分析函数。

- `expr1`、`expr2`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回相关系数。忽略任一参数为 `NULL` 的行。

## 参数

- `expr1`、`expr2`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回相关系数。

## 空值

忽略任一参数为 `NULL` 的行。

## 聚合示例

下面的语句返回两组数值的相关系数：

```sql
SELECT CORR(x, y)
FROM (SELECT 1 AS x, 2 AS y FROM SYS_DUMMY UNION ALL SELECT 2, 4 FROM SYS_DUMMY);

CREATE TABLE corr_demo (deptno INT, sal NUMBER, comm NUMBER);
INSERT INTO corr_demo VALUES (10, 2500, 200);
INSERT INTO corr_demo VALUES (10, 5000, 400);
INSERT INTO corr_demo VALUES (30, 3000, 100);
INSERT INTO corr_demo VALUES (30, 1500, NULL);
SELECT CORR(sal, comm) FROM corr_demo;
SELECT deptno, CORR(sal, comm) FROM corr_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE corr_demo;
```

`comm` 为空的行不参与计算。

下面的语句演示按组计算相关系数：

```sql
CREATE TABLE corr_g4 (deptno INT, sal NUMBER, comm NUMBER);
INSERT INTO corr_g4 VALUES (10, 2500, 200);
INSERT INTO corr_g4 VALUES (10, 5000, 400);
INSERT INTO corr_g4 VALUES (30, 3000, 100);
INSERT INTO corr_g4 VALUES (30, 1500, 50);
SELECT deptno, CORR(sal, comm) FROM corr_g4 GROUP BY deptno ORDER BY deptno;
DROP TABLE corr_g4;
```

下面的语句演示全部有效行一起计算相关系数：

```sql
CREATE TABLE corr_n7 (sal NUMBER, comm NUMBER);
INSERT INTO corr_n7 VALUES (2500, 200);
INSERT INTO corr_n7 VALUES (5000, 400);
SELECT CORR(sal, comm) FROM corr_n7;
DROP TABLE corr_n7;
```

## 分析示例

下面的语句为每一行返回窗口内的相关系数：

```sql
SELECT x, y, CORR(x, y) OVER () AS corr_xy
FROM (SELECT 1 AS x, 2 AS y FROM SYS_DUMMY UNION ALL SELECT 2, 4 FROM SYS_DUMMY);

CREATE TABLE corr_win (deptno INT, sal NUMBER, comm NUMBER);
INSERT INTO corr_win VALUES (10, 2500, 200);
INSERT INTO corr_win VALUES (10, 5000, 400);
INSERT INTO corr_win VALUES (30, 3000, 100);
INSERT INTO corr_win VALUES (30, 1500, 50);
SELECT deptno, sal, comm, CORR(sal, comm) OVER (PARTITION BY deptno) AS corr_sc
FROM corr_win
ORDER BY deptno, sal;
DROP TABLE corr_win;
```
