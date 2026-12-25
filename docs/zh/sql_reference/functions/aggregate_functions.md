# 聚合函数

聚合函数基于一组行返回单行结果，不是基于单行计算。聚合函数可以出现在选择列表以及 `ORDER BY` 和 `HAVING` 子句中。它们通常与 `SELECT` 的 `GROUP BY` 子句一起使用。带 `GROUP BY` 的查询中，选择列表元素可以是聚合函数、`GROUP BY` 表达式、常量，或由这些成分组成的表达式。数据库对每一组行应用聚合函数，并为每一组返回一行。

省略 `GROUP BY` 时，选择列表中的聚合函数作用于查询表或视图中的全部行。`HAVING` 子句用聚合结果过滤分组，而不是按单行值过滤。

许多只接受一个参数的聚合函数支持下列子句：

- `DISTINCT`：只考虑参数表达式的不重复值。

- `ALL`：考虑全部值，包括重复值。

例如，对 1、1、1 和 3 求 `DISTINCT` 平均值得到 2，求 `ALL` 平均值得到 1.5。两者都不指定时，默认是 `ALL`。

除 `COUNT(*)`、`GROUPING` 和 `GROUPING_ID` 外，聚合函数忽略空值。可以在聚合函数参数中使用 `NVL`，为空值代入一个值。`COUNT` 从不返回空值，只返回数值或零。其余聚合函数在数据集没有行，或参数全部为 `NULL` 时，返回 `NULL`。

需要先按组聚合、再对聚合结果计算时，把内层聚合放进子查询，再在外层聚合。示例表见 [函数示例准备](setup_emp_func_demo.md)。

```sql
DROP TABLE IF EXISTS emp_func_demo;
CREATE TABLE emp_func_demo (
  empno INT,
  ename VARCHAR2(20),
  sal NUMBER,
  comm NUMBER,
  deptno INT,
  mgr INT
);
INSERT INTO emp_func_demo VALUES (1, 'KING', 5000, NULL, 10, NULL);
INSERT INTO emp_func_demo VALUES (2, 'BLAKE', 3000, 100, 30, 1);
INSERT INTO emp_func_demo VALUES (3, 'CLARK', 2500, 200, 10, 1);
SELECT AVG(max_sal)
FROM (
  SELECT MAX(sal) AS max_sal
  FROM emp_func_demo
  GROUP BY deptno
);
DROP TABLE emp_func_demo;
```

聚合函数如下：

- [APPROX_COUNT_DISTINCT](approx_count_distinct.md)
- [ARRAY_AGG](array_agg.md)
- [AVG](avg.md)
- [CORR](corr.md)
- [COUNT](count.md)
- [COVAR_POP](covar_pop.md)
- [COVAR_SAMP](covar_samp.md)
- [CUME_DIST](cume_dist.md)
- [DENSE_RANK](dense_rank.md)
- [GROUPING](grouping.md)
- [GROUPING_ID](grouping_id.md)
- [GROUP_CONCAT](group_concat.md)
- [LISTAGG](listagg.md)
- [MAX](max.md)
- [MEDIAN](median.md)
- [MIN](min.md)
- [RANK](rank.md)
- [STDDEV](stddev.md)
- [STDDEV_POP](stddev_pop.md)
- [STDDEV_SAMP](stddev_samp.md)
- [SUM](sum.md)
- [VAR_POP](var_pop.md)
- [VAR_SAMP](var_samp.md)
- [VARIANCE](variance.md)

同名函数带 `OVER` 子句时的写法，见对应函数页中的分析形式。

## 与分析函数的区别

聚合函数在没有 `OVER` 子句时，把多行收成一行或每组一行。同名分析函数带 `OVER` 子句时，为每一输入行返回结果。分析函数见 [分析函数](analytic_functions.md)。

`MEDIAN` 作为聚合函数使用。

## 示例

```sql
DROP TABLE IF EXISTS emp_func_demo;
CREATE TABLE emp_func_demo (
  empno INT,
  ename VARCHAR2(20),
  sal NUMBER,
  comm NUMBER,
  deptno INT,
  mgr INT
);
INSERT INTO emp_func_demo VALUES (1, 'KING', 5000, NULL, 10, NULL);
INSERT INTO emp_func_demo VALUES (2, 'BLAKE', 3000, 100, 30, 1);
INSERT INTO emp_func_demo VALUES (3, 'CLARK', 2500, 200, 10, 1);
SELECT COUNT(*), AVG(sal), MAX(sal), MIN(sal), SUM(sal) FROM emp_func_demo;
SELECT deptno, COUNT(*), AVG(sal) FROM emp_func_demo GROUP BY deptno;
SELECT AVG(DISTINCT sal) FROM emp_func_demo;
SELECT deptno, AVG(sal) FROM emp_func_demo GROUP BY deptno HAVING AVG(sal) > 2000;
DROP TABLE emp_func_demo;
```

## 聚合函数忽略空值

多数聚合函数忽略 `NULL`。`COUNT(*)` 统计全部行，`COUNT(expr)` 只统计表达式非空的行。

```sql
CREATE TABLE agg_n4 (id INT, sal NUMBER);
INSERT INTO agg_n4 VALUES (1, 1000);
INSERT INTO agg_n4 VALUES (2, NULL);
SELECT COUNT(*), COUNT(sal), SUM(sal), AVG(sal) FROM agg_n4;
DROP TABLE agg_n4;
```

## 聚合函数可以写在 HAVING 中

```sql
CREATE TABLE agg_h6 (dept_id INT, sal NUMBER);
INSERT INTO agg_h6 VALUES (10, 1000);
INSERT INTO agg_h6 VALUES (10, 2000);
SELECT dept_id, SUM(sal) FROM agg_h6 GROUP BY dept_id HAVING SUM(sal) >= 3000;
DROP TABLE agg_h6;
```

### 空值不计入 SUM、AVG 和 COUNT(expr)

```sql
CREATE TABLE agg_n7 (sal NUMBER);
INSERT INTO agg_n7 VALUES (1000);
INSERT INTO agg_n7 VALUES (NULL);
SELECT SUM(sal), AVG(sal), COUNT(sal) FROM agg_n7;
DROP TABLE agg_n7;
```
