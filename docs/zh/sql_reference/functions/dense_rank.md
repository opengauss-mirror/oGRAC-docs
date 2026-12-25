# DENSE_RANK

## 语法

```
DENSE_RANK(expr [, expr]...) WITHIN GROUP (ORDER BY order_by_clause)
DENSE_RANK() OVER ([query_partition_clause] order_by_clause)
```

## 用途

`DENSE_RANK` 计算一组值中某个值的密集排名。相同值得到相同排名，后续排名不跳号。它可以作为聚合函数，也可以作为分析函数。

- 作为聚合函数时，`DENSE_RANK` 计算假设行相对于给定排序的密集排名。函数参数在每个聚合组内都必须是常量表达式。参数个数必须与 `ORDER BY` 表达式个数相同，类型必须兼容。

- 作为分析函数时，`DENSE_RANK` 按 `ORDER BY` 中的表达式，计算查询返回的每一行相对于其他行的密集排名。

- `expr`：假设行的排序键。

- `order_by_clause`：集合或窗口的排序规则。

- `query_partition_clause`：分析形式的分区子句。详见 [分析函数](analytic_functions.md)。

返回密集排名。

## 参数

- `expr`：假设行的排序键。

- `order_by_clause`：集合或窗口的排序规则。

- `query_partition_clause`：分析形式的分区子句。详见 [分析函数](analytic_functions.md)。

## 返回值

返回密集排名。

## 空值

排序键为 `NULL` 时，该行按空值排序规则参与计算。

## 聚合示例

下面的语句计算假设行的密集排名：

```sql
SELECT DENSE_RANK(2) WITHIN GROUP (ORDER BY n)
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
```

## 分析示例

下面的语句返回每一行在窗口内的密集排名：

```sql
SELECT n, DENSE_RANK() OVER (ORDER BY n) AS dense_rank
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE drank_demo (deptno INT, ename VARCHAR2(20), sal NUMBER);
INSERT INTO drank_demo VALUES (10, 'KING', 5000);
INSERT INTO drank_demo VALUES (10, 'CLARK', 2500);
INSERT INTO drank_demo VALUES (10, 'MILLER', 2500);
INSERT INTO drank_demo VALUES (30, 'BLAKE', 3000);
SELECT deptno, ename, sal,
       DENSE_RANK() OVER (PARTITION BY deptno ORDER BY sal DESC) AS dense_rank
FROM drank_demo
ORDER BY deptno, dense_rank, ename;
DROP TABLE drank_demo;
```

部门 10 中，`CLARK` 和 `MILLER` 工资相同，得到相同密集排名，后续排名不跳号。

下面的语句演示按工资计算密集排名：

```sql
CREATE TABLE dr_t4 (id INT, salary NUMBER);
INSERT INTO dr_t4 VALUES (1, 1000);
INSERT INTO dr_t4 VALUES (2, 2000);
INSERT INTO dr_t4 VALUES (3, 2000);
SELECT id, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rk FROM dr_t4 ORDER BY rk, id;
DROP TABLE dr_t4;
```

下面的语句演示并列值得到相同的密集排名：

```sql
CREATE TABLE dr_n7 (id INT, salary NUMBER);
INSERT INTO dr_n7 VALUES (1, 2000);
INSERT INTO dr_n7 VALUES (2, 2000);
INSERT INTO dr_n7 VALUES (3, 1000);
SELECT id, DENSE_RANK() OVER (ORDER BY salary DESC) AS rk FROM dr_n7 ORDER BY rk, id;
DROP TABLE dr_n7;
```
