# 表达式

本章说明如何把值、操作符和函数组合成表达式。

本章包含下列部分：

- [关于 SQL 表达式](about_sql_expressions.md)
- [简单表达式](simple_expressions.md)
- [复合表达式](compound_expressions.md)
- [CASE 表达式](case_expressions.md)
- [列表达式](column_expressions.md)
- [日期时间表达式](datetime_expressions.md)
- [函数表达式](function_expressions.md)
- [间隔表达式](interval_expressions.md)
- [标量子查询表达式](scalar_subquery_expressions.md)
- [表达式列表](expression_lists.md)

表达式可以是列、常量、函数、算术运算、`CASE` 或标量子查询。选择列表、`WHERE`、`SET` 和 `VALUES` 中都可以出现表达式。

```sql
SELECT 2 * 2, UPPER('abc') FROM SYS_DUMMY;
CREATE TABLE expr_intro (id INT, name VARCHAR2(20));
INSERT INTO expr_intro VALUES (1, 'smith');
UPDATE expr_intro SET name = UPPER(name) WHERE id = 1;
SELECT name FROM expr_intro;
DROP TABLE expr_intro;
```
