# SQL 查询和子查询

本章说明 SQL 查询和子查询。

本章包含下列部分：

- [关于查询和子查询](queries_about.md)
- [简单查询](queries_simple.md)
- [层次查询](queries_hierarchical.md)
- [集合查询](queries_set.md)
- [排序](queries_sorting.md)
- [连接](queries_joins.md)
- [子查询](queries_subqueries.md)
- [嵌套子查询的展开](queries_unnesting.md)
- [SYS_DUMMY](queries_sys_dummy.md)

查询可以读取表、视图、分区和子分区。分区和子分区可以按名称读取，也可以用 `PARTITION FOR` 或 `SUBPARTITION FOR` 按分区键取值读取。`PIVOT`、`UNPIVOT`、`JSON_TABLE` 和 `TABLE(CAST(...))` 的写法见 [SELECT](../statements/select.md)。

一条查询通常先取出行，再过滤、分组和排序。下面的语句从员工表中按部门统计工资：

```sql
CREATE TABLE q_intro (id INT, dept_id INT, salary NUMBER);
INSERT INTO q_intro VALUES (1, 10, 1000);
INSERT INTO q_intro VALUES (2, 10, 1500);
INSERT INTO q_intro VALUES (3, 20, 1200);
SELECT dept_id, AVG(salary) FROM q_intro GROUP BY dept_id ORDER BY dept_id;
DROP TABLE q_intro;
```
