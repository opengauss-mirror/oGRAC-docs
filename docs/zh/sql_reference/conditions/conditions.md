# 条件

条件由一个或多个表达式和逻辑操作符组成，结果为真、假或未知。

本章包含下列部分：

- [关于 SQL 条件](about_sql_conditions.md)
- [比较条件](comparison_conditions.md)
- [逻辑条件](logical_conditions.md)
- [模式匹配条件](pattern_matching_conditions.md)
- [空值条件](null_conditions.md)
- [JSON 条件](sql_json_conditions.md)
- [复合条件](compound_conditions.md)
- [BETWEEN 条件](between_condition.md)
- [EXISTS 条件](exists_condition.md)
- [IN 条件](in_condition.md)

条件写在 `WHERE` 或 `HAVING` 中，用来决定哪些行或分组进入结果。比较条件判断两个表达式的关系，逻辑条件组合多个判断，空值条件判断表达式是否为 `NULL`。

```sql
CREATE TABLE cond_intro (id INT, dept_id INT, salary NUMBER);
INSERT INTO cond_intro VALUES (1, 10, 1000);
INSERT INTO cond_intro VALUES (2, 20, NULL);
SELECT id FROM cond_intro WHERE dept_id = 10 AND salary IS NOT NULL;
DROP TABLE cond_intro;
```
