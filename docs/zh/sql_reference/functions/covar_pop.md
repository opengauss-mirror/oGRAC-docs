# COVAR_POP

## 语法

```
COVAR_POP(expr1, expr2)
COVAR_POP(expr1, expr2) OVER (analytic_clause)
```

## 用途

`COVAR_POP` 返回总体协方差。它可以作为聚合函数，也可以作为分析函数。

- `expr1`、`expr2`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回总体协方差。忽略任一参数为 `NULL` 的行。

## 参数

- `expr1`、`expr2`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回总体协方差。

## 空值

忽略任一参数为 `NULL` 的行。

## 聚合示例

下面的语句返回总体协方差：

```sql
SELECT COVAR_POP(x, y)
FROM (SELECT 1 AS x, 2 AS y FROM SYS_DUMMY UNION ALL SELECT 2, 4 FROM SYS_DUMMY);

CREATE TABLE covp_demo (deptno INT, sal NUMBER, comm NUMBER);
INSERT INTO covp_demo VALUES (10, 2500, 200);
INSERT INTO covp_demo VALUES (10, 5000, 400);
INSERT INTO covp_demo VALUES (30, 3000, 100);
INSERT INTO covp_demo VALUES (30, 1500, 50);
SELECT COVAR_POP(sal, comm) FROM covp_demo;
SELECT deptno, COVAR_POP(sal, comm) FROM covp_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE covp_demo;
```

下面的语句演示在 HAVING 中使用总体协方差：

```sql
CREATE TABLE covp_h4 (deptno INT, sal NUMBER, comm NUMBER);
INSERT INTO covp_h4 VALUES (10, 2500, 200);
INSERT INTO covp_h4 VALUES (10, 5000, 400);
INSERT INTO covp_h4 VALUES (30, 3000, 100);
INSERT INTO covp_h4 VALUES (30, 1500, 50);
SELECT deptno, COVAR_POP(sal, comm) FROM covp_h4 GROUP BY deptno HAVING COVAR_POP(sal, comm) IS NOT NULL ORDER BY deptno;
DROP TABLE covp_h4;
```

```sql
SELECT COVAR_POP(x, y) FROM (SELECT 1 AS x, 2 AS y FROM SYS_DUMMY UNION ALL SELECT 2, 4 FROM SYS_DUMMY);
```

下面的语句演示按全部有效行计算总体协方差：

```sql
CREATE TABLE covp_n8 (sal NUMBER, comm NUMBER);
INSERT INTO covp_n8 VALUES (2500, 200);
INSERT INTO covp_n8 VALUES (5000, 400);
SELECT COVAR_POP(sal, comm) FROM covp_n8;
DROP TABLE covp_n8;
```

## 分析示例

下面的语句为每一行返回窗口内的总体协方差：

```sql
SELECT x, y, COVAR_POP(x, y) OVER () AS covar
FROM (SELECT 1 AS x, 2 AS y FROM SYS_DUMMY UNION ALL SELECT 2, 4 FROM SYS_DUMMY);

CREATE TABLE covp_win (deptno INT, sal NUMBER, comm NUMBER);
INSERT INTO covp_win VALUES (10, 2500, 200);
INSERT INTO covp_win VALUES (10, 5000, 400);
INSERT INTO covp_win VALUES (30, 3000, 100);
INSERT INTO covp_win VALUES (30, 1500, 50);
SELECT deptno, sal, comm, COVAR_POP(sal, comm) OVER (PARTITION BY deptno) AS covar
FROM covp_win
ORDER BY deptno, sal;
DROP TABLE covp_win;
```
