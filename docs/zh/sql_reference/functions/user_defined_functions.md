# 关于用户定义函数

可以用 PL/SQL 编写用户定义函数，提供 SQL 或内置 SQL 函数没有的功能。用户定义函数可以出现在 SQL 语句中任何允许表达式的位置。

例如，用户定义函数可用于：

- `SELECT` 的选择列表
- `WHERE` 条件
- `CONNECT BY`、`START WITH`、`ORDER BY` 和 `GROUP BY` 子句
- `INSERT` 的 `VALUES` 子句
- `UPDATE` 的 `SET` 子句
- `FROM` 中的 `TABLE(CAST(...))`，用于把返回集合类型的函数展开成关系行

```
schema.function(argument, argument, ...)
package.function(argument, argument, ...)
```

可选的表达式列表必须与函数或包中的参数匹配。

## 前提条件

用户定义函数必须先创建为顶层函数，或在包说明中声明，才能在 SQL 语句中按名称调用。

在 SQL 表达式中使用用户函数时，必须拥有该函数，或对该函数具备 `EXECUTE` 权限。查询用用户函数定义的视图时，需要对视图具备 `SELECT` 权限。从视图中选取数据时，不需要单独的 `EXECUTE` 权限。

在自己的模式中创建函数，需要 `CREATE PROCEDURE` 权限。在其他用户模式中创建函数，需要 `CREATE ANY PROCEDURE` 权限。

## 名称优先级

同一 SQL 语句中，无参数函数名如果与列名相同，列名优先。例如，当前模式中同时存在表 `new_emps` 的列 `new_sal` 和无参数函数 `new_sal` 时：

```sql
CREATE TABLE new_emps (new_sal NUMBER);
INSERT INTO new_emps VALUES (100);
CREATE OR REPLACE FUNCTION new_sal RETURN NUMBER IS
BEGIN
  RETURN 1;
END;
/
SELECT new_sal FROM new_emps;
SELECT new_emps.new_sal FROM new_emps;
SELECT SYS.new_sal FROM new_emps;
DROP FUNCTION new_sal;
DROP TABLE new_emps;
```

前两条查询中的 `new_sal` 引用列，返回 100。第三条用模式名限定后调用函数，返回 1。

合法的用户函数调用示例：

```
circle_area(radius)
payroll.tax_rate(empno)
my_function(a_column)
```

SQL 中调用用户定义函数时，可以使用位置参数、命名参数，或先写位置参数再写命名参数。详见 [函数表达式](../expressions/function_expressions.md)。

## 命名约定

如果只给出一个可选的模式名或包名，第一个标识符既可以是模式名，也可以是包名。例如，要判断 `PAYROLL.TAX_RATE` 中的 `PAYROLL` 是模式还是包，数据库按下列顺序查找：

1. 在当前模式中查找名为 `PAYROLL` 的包。

2. 如果没有找到该包，再查找名为 `PAYROLL` 的模式，以及该模式中的顶层函数 `TAX_RATE`。找不到则报错。

3. 如果在当前模式中找到了 `PAYROLL` 包，再在该包中查找 `TAX_RATE`。找不到则报错。

也可以通过为顶层函数定义的同义词引用该函数。

函数名遵循普通标识符规则。未加引号的名称按大写保存。不要使用保留字作为未加引号的函数名。不要用内置函数名创建用户定义函数。详见 [数据库对象名和限定符](../basic_elements/database_object_names.md)。

创建语法见 [CREATE FUNCTION](../statements/create_function.md)。删除函数见 [DROP FUNCTION](../statements/drop_function.md)。包中的函数见 [CREATE PACKAGE](../statements/create_package.md)。

```sql
CREATE OR REPLACE FUNCTION f_add(a INT, b INT) RETURN INT IS
BEGIN
  RETURN a + b;
END;
/
SELECT f_add(1, 2) FROM SYS_DUMMY;
SELECT f_add(a => 1, b => 2) FROM SYS_DUMMY;
DROP FUNCTION f_add;
```

## 调用前确认函数已经创建

用户定义函数需要先创建，再在 SQL 中调用。删除函数后，不能再按原名称调用。创建函数见 [CREATE FUNCTION](../statements/create_function.md)。

```sql
CREATE OR REPLACE FUNCTION udf_q RETURN INT AS BEGIN RETURN 1; END;
/
SELECT udf_q() FROM SYS_DUMMY;
DROP FUNCTION udf_q;
```

## 在 WHERE 中调用用户函数

```sql
CREATE OR REPLACE FUNCTION udf_gt4(n INT) RETURN INT AS
BEGIN
  RETURN n;
END;
/
CREATE TABLE udf_t4 (id INT);
INSERT INTO udf_t4 VALUES (1);
INSERT INTO udf_t4 VALUES (2);
SELECT id FROM udf_t4 WHERE udf_gt4(id) > 1;
DROP TABLE udf_t4;
DROP FUNCTION udf_gt4;
```

## 在选择列表中调用用户函数

```sql
CREATE OR REPLACE FUNCTION udf_ok8 RETURN INT AS
BEGIN
  RETURN 1;
END;
/
SELECT udf_ok8() FROM SYS_DUMMY;
DROP FUNCTION udf_ok8;
```
