# 分析函数

分析函数基于一组行计算聚合值。它们与聚合函数的差别在于，分析函数为每一组返回多行。这组行称为窗口，由 `OVER` 子句定义。对每一行，都可以定义一个滑动窗口。窗口决定计算当前行时使用哪些行。窗口大小可以按物理行数确定，也可以按逻辑区间确定。

分析函数是查询中除最终 `ORDER BY` 之外最后执行的操作。全部连接以及 `WHERE`、`GROUP BY`、`HAVING` 都在分析函数之前完成。因此，分析函数只能出现在选择列表或 `ORDER BY` 子句中。需要按分析函数结果过滤时，把分析函数放进子查询，再在外层过滤。

分析函数常用于计算累计、移动、居中和报表聚合。

## 语法

```
analytic_function(... [IGNORE NULLS]) OVER (
  [PARTITION BY expr [, ...]]
  [ORDER BY expr [ASC | DESC] [NULLS FIRST | NULLS LAST] [, ...]]
  [ROWS | RANGE window]
)
```

## 语义

### analytic_function

指定分析函数名。函数见下文列表。`FIRST_VALUE` 和 `LAST_VALUE` 可以在参数后写出 `IGNORE NULLS`，计算时跳过空值。

### PARTITION BY

`PARTITION BY` 按一个或多个表达式把查询结果分成互不影响的组。省略该子句时，整个结果集是一个窗口。同一查询中可以指定多个分析函数，分区键可以相同，也可以不同。

### ORDER BY

`ORDER BY` 指定分区内的顺序。排名函数和 `ROW_NUMBER` 通常需要该子句。可以按多个键排序，这对处理排名并列很有用。

窗口内排序值相同时：

- `CUME_DIST`、`DENSE_RANK`、`NTILE` 和 `RANK` 对并列行返回相同结果。

- `ROW_NUMBER` 即使并列也给每一行分配不同值。如果 `ORDER BY` 不能保证全序，处理顺序可能不确定。

分析函数中的 `ORDER BY` 必须使用表达式。不能使用 `SIBLINGS`，也不能使用列位置或列别名。升序默认 `ASC`。`NULLS FIRST` 和 `NULLS LAST` 指定空值排在前面还是后面。

分析函数按函数自己的 `ORDER BY` 处理行，但这不保证最终结果顺序。需要固定输出顺序时，使用查询的 `ORDER BY`。

### 窗口子句

部分分析函数允许窗口子句。`ROWS` 按物理行定义窗口，`RANGE` 按逻辑偏移定义窗口。未指定窗口子句且指定了 `ORDER BY` 时，默认窗口从分区第一行到当前行。

窗口可以写成下列形式：

```
{ ROWS | RANGE }
  { UNBOUNDED PRECEDING
  | CURRENT ROW
  | expr PRECEDING
  | expr FOLLOWING }
```

也可以指定起止两端：

```
{ ROWS | RANGE } BETWEEN start_point AND end_point
```

- `UNBOUNDED PRECEDING`：从分区第一行开始。

- `CURRENT ROW`：到当前行为止。

- `expr PRECEDING`：从当前行向前偏移。

- `expr FOLLOWING`：从当前行向后偏移。

不能在 `OVER` 子句的任何部分再嵌套分析函数。可以在子查询中计算一个分析函数，再在外层对结果计算另一个分析函数。

## 函数列表

- [AVG](avg.md)
- [COUNT](count.md)
- [MAX](max.md)
- [MIN](min.md)
- [SUM](sum.md)
- [CORR](corr.md)
- [COVAR_POP](covar_pop.md)
- [COVAR_SAMP](covar_samp.md)
- [STDDEV](stddev.md)
- [STDDEV_POP](stddev_pop.md)
- [STDDEV_SAMP](stddev_samp.md)
- [VAR_POP](var_pop.md)
- [VAR_SAMP](var_samp.md)
- [VARIANCE](variance.md)
- [LISTAGG](listagg.md)
- [CUME_DIST](cume_dist.md)
- [DENSE_RANK](dense_rank.md)
- [RANK](rank.md)
- [FIRST_VALUE](first_value.md)
- [LAST_VALUE](last_value.md)
- [LAG](lag.md)
- [LEAD](lead.md)
- [NTILE](ntile.md)
- [ROW_NUMBER](row_number.md)

## 示例

示例表见 [函数示例准备](setup_emp_func_demo.md)。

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

SELECT n, ROW_NUMBER() OVER (ORDER BY n) AS rn
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

SELECT deptno, ename, sal,
       AVG(sal) OVER (PARTITION BY deptno) AS dept_avg
FROM emp_func_demo;

SELECT deptno, ename, sal,
       RANK() OVER (PARTITION BY deptno ORDER BY sal DESC) AS rk
FROM emp_func_demo;

SELECT n, RANK() OVER (ORDER BY n ASC) AS rk
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

SELECT n, RANK() OVER (ORDER BY n DESC NULLS LAST) AS rk
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT NULL FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

SELECT n, SUM(n) OVER (ORDER BY n ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_sum
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 3 FROM SYS_DUMMY);

SELECT n, SUM(n) OVER (ORDER BY n RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS range_sum
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 3 FROM SYS_DUMMY);

SELECT n, SUM(n) OVER (ORDER BY n RANGE BETWEEN 1 PRECEDING AND 1 FOLLOWING) AS near_sum
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 3 FROM SYS_DUMMY);

SELECT n, FIRST_VALUE(n IGNORE NULLS) OVER (ORDER BY n NULLS FIRST) AS first_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT NULL FROM SYS_DUMMY);

SELECT n, LAST_VALUE(n IGNORE NULLS) OVER (ORDER BY n NULLS LAST ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT NULL FROM SYS_DUMMY);
DROP TABLE emp_func_demo;
```
