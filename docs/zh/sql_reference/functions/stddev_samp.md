# STDDEV_SAMP

## 语法

```
STDDEV_SAMP([DISTINCT | ALL] expr)
STDDEV_SAMP([DISTINCT | ALL] expr) OVER (analytic_clause)
```

## 用途

`STDDEV_SAMP` 返回样本标准差。它可以作为聚合函数，也可以作为分析函数。

- `DISTINCT`：先去掉重复值再计算样本标准差。
- `ALL`：保留重复值。省略 `DISTINCT` 和 `ALL` 时按 `ALL` 处理。
- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回样本标准差。计算时忽略 `NULL`。

## 参数

- `DISTINCT`：先去掉重复值再计算。
- `ALL`：保留重复值。省略时按 `ALL` 处理。
- `expr`：数值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回样本标准差。

## 空值

计算时忽略 `NULL`。

## 聚合示例

下面的语句返回样本标准差：

```sql
SELECT STDDEV_SAMP(n)
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE stds_demo (deptno INT, sal NUMBER);
INSERT INTO stds_demo VALUES (10, 2500);
INSERT INTO stds_demo VALUES (10, 5000);
INSERT INTO stds_demo VALUES (30, 3000);
INSERT INTO stds_demo VALUES (30, 1500);
SELECT STDDEV_SAMP(sal) FROM stds_demo;
SELECT deptno, STDDEV_SAMP(sal) FROM stds_demo GROUP BY deptno ORDER BY deptno;
DROP TABLE stds_demo;
```

下面的语句演示按组计算样本标准差：

```sql
CREATE TABLE sds_g4 (deptno INT, sal NUMBER);
INSERT INTO sds_g4 VALUES (10, 2500);
INSERT INTO sds_g4 VALUES (10, 5000);
INSERT INTO sds_g4 VALUES (30, 3000);
SELECT deptno, STDDEV_SAMP(sal) FROM sds_g4 GROUP BY deptno ORDER BY deptno;
DROP TABLE sds_g4;
```

```sql
SELECT STDDEV_SAMP(n) FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
```

下面的语句演示按全部行计算样本标准差：

```sql
CREATE TABLE sds_n8 (sal NUMBER);
INSERT INTO sds_n8 VALUES (1000);
INSERT INTO sds_n8 VALUES (2000);
SELECT STDDEV_SAMP(sal) FROM sds_n8;
DROP TABLE sds_n8;
```

下面的语句用 `DISTINCT` 去掉重复值后再计算样本标准差：

```sql
CREATE TABLE sds_dist (v INT);
INSERT INTO sds_dist VALUES (1);
INSERT INTO sds_dist VALUES (1);
INSERT INTO sds_dist VALUES (2);
SELECT STDDEV_SAMP(v), STDDEV_SAMP(ALL v), STDDEV_SAMP(DISTINCT v) FROM sds_dist;
DROP TABLE sds_dist;
```

## 分析示例

下面的语句为每一行返回窗口内的样本标准差：

```sql
SELECT n, STDDEV_SAMP(n) OVER () AS stddev_samp_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE stds_win (deptno INT, sal NUMBER);
INSERT INTO stds_win VALUES (10, 2500);
INSERT INTO stds_win VALUES (10, 5000);
INSERT INTO stds_win VALUES (30, 3000);
INSERT INTO stds_win VALUES (30, 1500);
SELECT deptno, sal, STDDEV_SAMP(sal) OVER (PARTITION BY deptno) AS stddev_sal
FROM stds_win
ORDER BY deptno, sal;
DROP TABLE stds_win;
```
