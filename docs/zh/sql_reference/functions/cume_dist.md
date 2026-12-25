# CUME_DIST

## 语法

```
CUME_DIST(expr [, expr]...) WITHIN GROUP (ORDER BY order_by_clause)
CUME_DIST() OVER ([query_partition_clause] order_by_clause)
```

## 用途

`CUME_DIST` 计算一组值中某个值的累积分布。返回值范围大于 0 且小于等于 1。并列值得到相同的累积分布值。它可以作为聚合函数，也可以作为分析函数。

该函数接受任何数值类型，或任何能隐式转换为数值类型的非数值类型。返回 `NUMBER`。

- 作为聚合函数时，`CUME_DIST` 计算假设行在聚合组中的相对位置。假设行由函数参数和对应的排序说明确定。计算时把该假设行插入待聚合的行组。函数参数在每个聚合组内都必须是常量表达式。参数个数必须与 `ORDER BY` 表达式个数相同，类型必须兼容。

- 作为分析函数时，`CUME_DIST` 计算当前行在窗口中的相对位置。按升序排列时，当前行的累积分布等于小于等于当前值的行数，除以窗口内的行数。

- `expr`：假设行的排序键。

- `order_by_clause`：集合或窗口的排序规则。

- `query_partition_clause`：分析形式的分区子句。详见 [分析函数](analytic_functions.md)。

## 参数

- `expr`：假设行的排序键。

- `order_by_clause`：集合或窗口的排序规则。

- `query_partition_clause`：分析形式的分区子句。详见 [分析函数](analytic_functions.md)。

## 返回值

返回值范围大于 0 且小于等于 1。返回 `NUMBER`。

## 空值

排序键为 `NULL` 时，该行按空值排序规则参与计算。

## 聚合示例

下面的语句计算假设行的累积分布：

```sql
SELECT CUME_DIST(2) WITHIN GROUP (ORDER BY n)
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
```

## 分析示例

下面的语句返回每一行在窗口内的累积分布：

```sql
SELECT n, CUME_DIST() OVER (ORDER BY n) AS cume_dist
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE cd_demo (deptno INT, sal NUMBER);
INSERT INTO cd_demo VALUES (10, 2500);
INSERT INTO cd_demo VALUES (10, 5000);
INSERT INTO cd_demo VALUES (30, 3000);
SELECT deptno, sal, CUME_DIST() OVER (PARTITION BY deptno ORDER BY sal) AS cume_dist
FROM cd_demo
ORDER BY deptno, sal;
DROP TABLE cd_demo;
```

下面的语句演示再次计算累积分布：

```sql
SELECT n, CUME_DIST() OVER (ORDER BY n) AS cd
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY)
ORDER BY n;
```

下面的语句演示按工资计算累积分布：

```sql
CREATE TABLE cd_t4 (id INT, salary NUMBER);
INSERT INTO cd_t4 VALUES (1, 1000);
INSERT INTO cd_t4 VALUES (2, 2000);
INSERT INTO cd_t4 VALUES (3, 2000);
SELECT id, salary, CUME_DIST() OVER (ORDER BY salary) AS cd FROM cd_t4 ORDER BY salary, id;
DROP TABLE cd_t4;
```

下面的语句演示并列值得到相同的累积分布：

```sql
CREATE TABLE cd_n8 (id INT, salary NUMBER);
INSERT INTO cd_n8 VALUES (1, 1000);
INSERT INTO cd_n8 VALUES (2, 2000);
INSERT INTO cd_n8 VALUES (3, 2000);
SELECT id, CUME_DIST() OVER (ORDER BY salary) AS cd FROM cd_n8 ORDER BY salary, id;
DROP TABLE cd_n8;
```
