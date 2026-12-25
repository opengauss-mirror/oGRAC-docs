# SQL 简介

SQL 是应用程序和用户访问数据库的语句集合。应用程序和客户端工具可以不直接暴露 SQL，但执行用户请求时仍要向数据库发送 SQL。本章给出阅读本参考前需要了解的背景。

本章包含下列主题：

- [SQL 的历史](history_of_sql.md)
- [SQL 标准](sql_standards_overview.md)
- [词法约定](lexical_conventions.md)
- [巴科斯范式语法](sql_syntax_formats.md)
- 语句类型
- [SQL 基本要素](../basic_elements/basic_elements.md)

## 语句类型

SQL 语句按功能分为数据定义、数据操纵、事务控制、会话控制和系统控制。各类语句的清单和事务行为见 [语句类型](../statements/types_of_sql_statements.md)。

## 阅读建议

先阅读 [SQL 基本要素](../basic_elements/basic_elements.md)，再查阅对应语句页。语句页的组织方式见 [语句章的组织方式](../statements/statement_chapter_organization.md)。语法记号见 [巴科斯范式语法](sql_syntax_formats.md)。示例默认在 A 兼容模式下执行，并使用 `SYS_DUMMY`。

查阅函数时，先看 [单行函数](../functions/single_row_functions.md)、[聚合函数](../functions/aggregate_functions.md) 和 [分析函数](../functions/analytic_functions.md)，再打开对应函数页。查阅查询写法时，见 [SQL 查询和子查询](../queries/queries.md)。查阅条件写法时，见 [条件](../conditions/conditions.md)。查阅公共 DDL 子句时，见 [公共 DDL 子句](../common_ddl_clauses/common_ddl_clauses.md)。查阅伪列时，见 [伪列](../pseudocolumns/pseudocolumns.md)。查阅操作符和表达式时，见 [操作符](../operators/operators.md) 和 [表达式](../expressions/expressions.md)。

编写语句前，先确认对象名、字面量、空值和数据类型。这些规则决定同一条语句如何解释。对象命名见 [数据库对象名和限定符](../basic_elements/database_object_names.md)。空值规则见 [NULL](../basic_elements/nulls.md)。字面量写法见 [字面量](../basic_elements/literals.md)。数据类型见 [数据类型](../basic_elements/data_types.md)。

一条查询通常依次完成取数、过滤、分组、排序。下面的语句从 `SYS_DUMMY` 读取一行，并用条件决定是否返回：

```sql
SELECT dummy FROM SYS_DUMMY;
SELECT UPPER('abc') FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY WHERE dummy = 'X';
SELECT dummy FROM SYS_DUMMY WHERE dummy = 'Y';
```

对业务表，同样先取出行，再按条件过滤：

```sql
CREATE TABLE intro_emp (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO intro_emp VALUES (1, 'A', 10);
INSERT INTO intro_emp VALUES (2, 'B', 20);
SELECT name FROM intro_emp WHERE dept_id = 10;
SELECT dept_id, COUNT(*) FROM intro_emp GROUP BY dept_id ORDER BY dept_id;
DROP TABLE intro_emp;
```

插入、更新和删除属于数据操纵语句。对象创建和删除属于数据定义语句。事务提交和回滚见 [COMMIT](../statements/commit.md) 和 [ROLLBACK](../statements/rollback.md)。

下面的语句依次插入、更新和删除一行，用来对照三类数据操纵语句：

```sql
CREATE TABLE intro_dml (id INT, name VARCHAR2(20));
INSERT INTO intro_dml VALUES (1, 'A');
UPDATE intro_dml SET name = 'A1' WHERE id = 1;
SELECT name FROM intro_dml WHERE id = 1;
DELETE FROM intro_dml WHERE id = 1;
DROP TABLE intro_dml;
```

## 从哪里继续阅读

确认语句类型后，按任务打开对应章节。查询写法见 [SQL 查询和子查询](../queries/queries.md)。过滤写法见 [条件](../conditions/conditions.md)。计算写法见 [表达式](../expressions/expressions.md) 和 [函数](../functions/index.md)。对象定义见 [SQL 语句](../statements/statements.md)。

```sql
CREATE TABLE intro_q (id INT, name VARCHAR2(20));
INSERT INTO intro_q VALUES (1, 'A');
SELECT UPPER(name) FROM intro_q WHERE id = 1;
DROP TABLE intro_q;
```

同一条查询也可以同时使用过滤、函数和排序。编写语句前，先确认对象名和空值规则，再查阅对应语句页。对象命名见 [数据库对象名和限定符](../basic_elements/database_object_names.md)。
