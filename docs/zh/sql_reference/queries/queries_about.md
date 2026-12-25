# 关于查询和子查询

查询从一张或多张表、视图中检索数据。本参考把顶层 `SELECT` 称为查询，把嵌套在其他 SQL 语句中的查询称为子查询。

本章说明若干查询和子查询的类型及其用法。顶层语法见本章各节。全部子句的完整语法和语义见 [SELECT](../statements/select.md)。

## 查询

```
select ::=
  [with_clause]
  query_block
  [ { { UNION | INTERSECT | EXCEPT } [ALL] | MINUS } select ]
  [order_by_clause]
  [row_limiting_clause]
  [for_update_clause]
```

顶层查询可以包含命名子查询、查询块、集合操作、排序、行数限制和 `FOR UPDATE`。

一条查询按下列顺序处理：

1. 计算 `FROM` 和连接，得到候选行。
2. 用 `WHERE` 过滤行。
3. 按层次条件展开父子关系。
4. 分组并计算聚合。
5. 用 `HAVING` 过滤分组。
6. 计算选择列表。
7. 执行集合操作。
8. 排序并限制返回行数。

## 子查询

```
subquery ::=
  [with_clause]
  query_block
  [ { { UNION | INTERSECT | EXCEPT } [ALL] | MINUS } subquery ]
```

子查询是嵌在其他语句中的查询。它可以出现在 `FROM`、`WHERE`、`HAVING`、`START WITH`、`INSERT`、`UPDATE` 和 `CREATE TABLE AS` 等位置。详见 [子查询](queries_subqueries.md)。

子查询可以是相关的，也可以是不相关的。相关子查询引用外层语句中的列。不相关子查询不引用外层列，通常先计算一次。

## 查询块

```
query_block ::=
  SELECT [hint] [SQL_CALC_FOUND_ROWS] [DISTINCT] select_list
  FROM table_reference [, table_reference]...
  [where_clause]
  [hierarchical_query_clause]
  [group_by_clause]
  [HAVING condition]
```

查询块是 `SELECT` 语句的基本单位。它可以单独构成查询，也可以作为子查询或集合查询的一个分支。

`FROM` 中的数据源可以是表、视图、分区、子分区、内联视图、`JSON_TABLE`、`TABLE(CAST(...))`，也可以是经过 `PIVOT` 或 `UNPIVOT` 转置后的结果。分区和子分区可以按名称读取，也可以用 `PARTITION FOR` 或 `SUBPARTITION FOR` 按分区键取值读取。多个数据源之间用连接组合。

```sql
SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY WHERE dummy IN (SELECT dummy FROM SYS_DUMMY);

CREATE TABLE q_about (id INT, dept_id INT, salary NUMBER);
INSERT INTO q_about VALUES (1, 10, 100);
INSERT INTO q_about VALUES (2, 10, 200);
INSERT INTO q_about VALUES (3, 20, 150);
SELECT dept_id, AVG(salary) AS avg_sal
FROM q_about
WHERE salary IS NOT NULL
GROUP BY dept_id
HAVING AVG(salary) >= 150
ORDER BY dept_id;
DROP TABLE q_about;
```

## 查询类型

常见查询类型包括：

- 简单查询：从一张表或 `SYS_DUMMY` 中取行。见 [简单查询](queries_simple.md)。
- 连接查询：从多个数据源组合行。见 [连接](queries_joins.md)。
- 层次查询：按父子关系展开行。见 [层次查询](queries_hierarchical.md)。
- 集合查询：用 `UNION`、`INTERSECT`、`MINUS` 合并多个查询。见 [集合查询](queries_set.md)。
- 分组查询：按 `GROUP BY` 聚合后再过滤。

需要固定输出顺序时，在查询末尾写出 `ORDER BY`。见 [排序](queries_sorting.md)。

连接查询先组合多张表中的行，再按条件过滤和分组：

```sql
CREATE TABLE q_about (id INT, dept_id INT, salary NUMBER);
CREATE TABLE q_about_d (dept_id INT, dept_name VARCHAR2(20));
INSERT INTO q_about VALUES (1, 10, 100);
INSERT INTO q_about VALUES (2, 10, 200);
INSERT INTO q_about_d VALUES (10, 'A');
SELECT d.dept_name, AVG(e.salary)
FROM q_about e
JOIN q_about_d d ON e.dept_id = d.dept_id
GROUP BY d.dept_name;
DROP TABLE q_about;
DROP TABLE q_about_d;
```

集合查询把两个查询的结果合并。`UNION` 去掉重复行，`UNION ALL` 保留重复行。见 [集合查询](queries_set.md)。

```sql
SELECT dummy FROM SYS_DUMMY UNION SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY UNION ALL SELECT dummy FROM SYS_DUMMY;
```
