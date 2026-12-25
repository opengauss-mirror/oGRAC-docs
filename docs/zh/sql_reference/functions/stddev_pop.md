# STDDEV_POP

## 语法

```
STDDEV_POP([DISTINCT | ALL] expr)
STDDEV_POP([DISTINCT | ALL] expr) OVER (analytic_clause)
```

## 用途

`STDDEV_POP` 返回总体标准差。它可以作为聚合函数，也可以作为分析函数。

- `DISTINCT`：先去掉重复值再计算总体标准差。
- `ALL`：保留重复值。省略 `DISTINCT` 和 `ALL` 时按 `ALL` 处理。
- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回总体标准差。计算时忽略 `NULL`。

## 参数

- `DISTINCT`：先去掉重复值再计算。
- `ALL`：保留重复值。省略时按 `ALL` 处理。
- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回总体标准差。

## 空值

计算时忽略 `NULL`。

## 聚合示例

下面的语句返回总体标准差：

```sql
SELECT STDDEV_POP(n)
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE stdp_demo (deptno INT, sal NUMBER);
INSERT INTO stdp_demo VALUES (10, 2500);
INSERT INTO stdp_demo VALUES (10, 5000);
INSERT INTO stdp_demo VALUES (30, 3000);
INSERT INTO stdp_demo VALUES (30, 1500);
SELECT STDDEV_POP(sal) FROM stdp_demo;
SELECT deptno, STDDEV_POP(sal) FROM stdp_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE stdp_demo;
```

下面的语句演示按组计算总体标准差：

```sql
CREATE TABLE sdp_g4 (deptno INT, sal NUMBER);
INSERT INTO sdp_g4 VALUES (10, 2500);
INSERT INTO sdp_g4 VALUES (10, 5000);
INSERT INTO sdp_g4 VALUES (30, 3000);
SELECT deptno, STDDEV_POP(sal) FROM sdp_g4 GROUP BY deptno ORDER BY deptno;
DROP TABLE sdp_g4;
```

```sql
SELECT STDDEV_POP(n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
```

下面的语句演示按全部行计算总体标准差：

```sql
CREATE TABLE sdp_n8 (sal NUMBER);
INSERT INTO sdp_n8 VALUES (1000);
INSERT INTO sdp_n8 VALUES (2000);
SELECT STDDEV_POP(sal) FROM sdp_n8;
DROP TABLE sdp_n8;
```

下面的语句用 `DISTINCT` 去掉重复值后再计算总体标准差：

```sql
CREATE TABLE sdp_dist (v INT);
INSERT INTO sdp_dist VALUES (1);
INSERT INTO sdp_dist VALUES (1);
INSERT INTO sdp_dist VALUES (2);
SELECT STDDEV_POP(v), STDDEV_POP(ALL v), STDDEV_POP(DISTINCT v) FROM sdp_dist;
DROP TABLE sdp_dist;
```

## 分析示例

下面的语句为每一行返回窗口内的总体标准差：

```sql
SELECT n, STDDEV_POP(n) OVER () AS stddev_pop_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE stdp_win (deptno INT, sal NUMBER);
INSERT INTO stdp_win VALUES (10, 2500);
INSERT INTO stdp_win VALUES (10, 5000);
INSERT INTO stdp_win VALUES (30, 3000);
INSERT INTO stdp_win VALUES (30, 1500);
SELECT deptno, sal, STDDEV_POP(sal) OVER (PARTITION BY deptno) AS stddev_sal
FROM stdp_win
ORDER BY deptno, sal;
DROP TABLE stdp_win;
```
