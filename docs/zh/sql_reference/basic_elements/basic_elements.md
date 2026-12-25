# SQL 基本要素

编写 SQL 语句前，需要先了解语言的基本要素。这些要素出现在几乎所有语句中。

本章之后的各章分别说明：

- [数据类型](data_types.md)
- [数据类型比较规则](comparison_rules.md)
- [字面量](literals.md)
- [格式模型](format_models.md)
- [NULL](nulls.md)
- [注释](comments.md)
- [数据库对象](database_objects.md)
- [数据库对象名和限定符](database_object_names.md)
- [SQL 语句中模式对象及其部分的语法](schema_object_references.md)

对象名、字面量和关键字的书写规则见 [词法约定](../introduction/lexical_conventions.md)。

编写语句前，先确认数据类型、字面量、空值和对象名。这些规则决定同一条语句如何解释。

```sql
SELECT 1, 'A', DATE '2020-03-08' FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY WHERE dummy IS NOT NULL;
```
