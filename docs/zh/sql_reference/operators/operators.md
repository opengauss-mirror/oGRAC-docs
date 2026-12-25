# 操作符

操作符对数据项进行运算并返回结果。操作符可以出现在操作数之前、之后，或两个操作数之间。

本章描述非逻辑操作符。这类操作符本身不能单独作为查询或子查询中 `WHERE` 或 `HAVING` 的条件。逻辑操作符本身可以作为条件，见 [条件](../conditions/conditions.md)。

本章包含下列部分：

- [关于 SQL 操作符](about_sql_operators.md)
- [算术操作符](arithmetic_operators.md)
- [位操作符](bitwise_operators.md)
- [连接操作符](concatenation_operator.md)
- [层次查询操作符](hierarchical_query_operators.md)
- [集合操作符](set_operators.md)

`=`、`!=`、`<>`、`<`、`>`、`<=`、`>=` 用于条件。它们属于条件，不属于本章的非逻辑操作符。详见 [比较条件](../conditions/comparison_conditions.md)。

算术操作符用于数值计算，位操作符用于按位运算和移位，连接操作符用于拼接字符，层次查询操作符用于父子关系，集合操作符用于合并查询结果。

```sql
SELECT 1 + 2 * 3 FROM SYS_DUMMY;
SELECT 5 & 3 FROM SYS_DUMMY;
SELECT 'A' || 'B' FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY UNION SELECT dummy FROM SYS_DUMMY;
```
