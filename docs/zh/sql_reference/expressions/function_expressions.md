# 函数表达式

任何内置 SQL 函数或用户定义函数都可以作为表达式。函数调用的结果类型由函数本身决定。

## 内置函数

一些合法的内置函数表达式：

```sql
SELECT LENGTH('BLAKE') FROM SYS_DUMMY;
SELECT ROUND(1234.567 * 43) FROM SYS_DUMMY;
SELECT SYSDATE FROM SYS_DUMMY;
SELECT ABS(-15), UPPER('abc') FROM SYS_DUMMY;
SELECT COUNT(*) FROM SYS_DUMMY;
```

单行函数对每一输入行返回一个结果。聚合函数对一组行返回一个结果。分析函数对窗口中的行返回结果。详见 [函数](../functions/index.md)。

无参数函数可以省略括号，例如 `SYSDATE`。有参数的函数必须写出参数列表。

参数为 `NULL` 时，除特别说明外，单行函数返回 `NULL`。聚合函数通常忽略 `NULL`，`COUNT(*)` 除外。

## 用户定义函数

用户定义函数表达式调用：

- 系统包中的函数
- 用户定义包中的函数，或独立的用户定义函数

```
circle_area(radius)
payroll.tax_rate(empno)
my_function(a_column)
schema.my_function(a_column)
```

未限定模式名时，数据库先在当前用户模式中查找函数。访问其他模式中的函数时，写成 `schema.function_name`。创建和调用规则见 [用户定义函数](../functions/user_defined_functions.md)。

SQL 中调用用户定义函数时，可以使用位置参数、命名参数，或先写位置参数再写命名参数。命名参数写成 `argument_name => value`。命名参数之后不能再写位置参数。参数声明了默认值时，调用可以省略对应实参。

```sql
CREATE OR REPLACE FUNCTION f_add(a INT, b INT) RETURN INT IS
BEGIN
  RETURN a + b;
END;
/
SELECT f_add(1, 2) FROM SYS_DUMMY;
SELECT f_add(a => 1, b => 2) FROM SYS_DUMMY;
SELECT f_add(1, b => 2) FROM SYS_DUMMY;
SELECT SYS.f_add(1, 2) FROM SYS_DUMMY;
DROP FUNCTION f_add;
```

内置函数在 SQL 中使用位置参数。

表查询中，函数表达式按每一行计算：

```sql
CREATE TABLE fx_demo (id INT, name VARCHAR2(20), salary NUMBER);
INSERT INTO fx_demo VALUES (1, 'smith', 1234.567);
INSERT INTO fx_demo VALUES (2, 'allen', 800);
SELECT id, UPPER(name), ROUND(salary), LENGTH(name) FROM fx_demo ORDER BY id;
DROP TABLE fx_demo;
```

## 限制

`REGEXP_LIKE` 用作条件，不作为选择列表中的函数表达式。需要在选择列表中显示匹配结果时，把它放进 `CASE`。详见 [模式匹配条件](../conditions/pattern_matching_conditions.md)。

函数表达式可以嵌套。内层函数的返回类型必须能作为外层函数的参数类型，或能按转换规则转换成该类型。

## 在过滤和排序中使用函数表达式

函数表达式可以出现在 `WHERE` 和 `ORDER BY` 中。下面的语句按大写姓名过滤，并按姓名长度排序：

```sql
CREATE TABLE fx_f (id INT, name VARCHAR2(20), salary NUMBER);
INSERT INTO fx_f VALUES (1, 'smith', 1234.567);
INSERT INTO fx_f VALUES (2, 'allen', 800);
SELECT id, name FROM fx_f WHERE UPPER(name) = 'SMITH';
SELECT id, name FROM fx_f ORDER BY LENGTH(name), id;
DROP TABLE fx_f;
```

## 使用限制

- 有参数的函数必须写出参数列表。
- 参数为 `NULL` 时，除特别说明外，单行函数返回 `NULL`。
- 聚合函数通常忽略 `NULL`，`COUNT(*)` 除外。
- `REGEXP_LIKE` 用作条件，不作为选择列表中的函数表达式。
