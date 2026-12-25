# VAR_POP

## 语法

```
VAR_POP([DISTINCT | ALL] expr)
VAR_POP([DISTINCT | ALL] expr) OVER (analytic_clause)
```

## 用途

`VAR_POP` 返回总体方差。它可以作为聚合函数，也可以作为分析函数。

- `DISTINCT`：先去掉重复值再计算总体方差。
- `ALL`：保留重复值。省略 `DISTINCT` 和 `ALL` 时按 `ALL` 处理。
- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回总体方差。计算时忽略 `NULL`。

## 参数

- `DISTINCT`：先去掉重复值再计算。
- `ALL`：保留重复值。省略时按 `ALL` 处理。
- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回总体方差。

## 空值

计算时忽略 `NULL`。

## 聚合示例

下面的语句返回总体方差：

```sql
SELECT VAR_POP(n)
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE varp_demo (deptno INT, sal NUMBER);
INSERT INTO varp_demo VALUES (10, 2500);
INSERT INTO varp_demo VALUES (10, 5000);
INSERT INTO varp_demo VALUES (30, 3000);
INSERT INTO varp_demo VALUES (30, 1500);
SELECT VAR_POP(sal) FROM varp_demo;
SELECT deptno, VAR_POP(sal) FROM varp_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE varp_demo;
```

下面的语句演示按组计算总体方差：

```sql
CREATE TABLE vp_g4 (deptno INT, sal NUMBER);
INSERT INTO vp_g4 VALUES (10, 2500);
INSERT INTO vp_g4 VALUES (10, 5000);
INSERT INTO vp_g4 VALUES (30, 3000);
SELECT deptno, VAR_POP(sal) FROM vp_g4 GROUP BY deptno ORDER BY deptno;
DROP TABLE vp_g4;
```

```sql
SELECT VAR_POP(n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
```

下面的语句演示按全部行计算总体方差：

```sql
CREATE TABLE vp_n8 (sal NUMBER);
INSERT INTO vp_n8 VALUES (1000);
INSERT INTO vp_n8 VALUES (2000);
SELECT VAR_POP(sal) FROM vp_n8;
DROP TABLE vp_n8;
```

下面的语句用 `DISTINCT` 去掉重复值后再计算总体方差：

```sql
CREATE TABLE vp_dist (v INT);
INSERT INTO vp_dist VALUES (1);
INSERT INTO vp_dist VALUES (1);
INSERT INTO vp_dist VALUES (2);
SELECT VAR_POP(v), VAR_POP(ALL v), VAR_POP(DISTINCT v) FROM vp_dist;
DROP TABLE vp_dist;
```

## 分析示例

下面的语句为每一行返回窗口内的总体方差：

```sql
SELECT n, VAR_POP(n) OVER () AS var_pop_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE varp_win (deptno INT, sal NUMBER);
INSERT INTO varp_win VALUES (10, 2500);
INSERT INTO varp_win VALUES (10, 5000);
INSERT INTO varp_win VALUES (30, 3000);
INSERT INTO varp_win VALUES (30, 1500);
SELECT deptno, sal, VAR_POP(sal) OVER (PARTITION BY deptno) AS var_sal
FROM varp_win
ORDER BY deptno, sal;
DROP TABLE varp_win;
```
