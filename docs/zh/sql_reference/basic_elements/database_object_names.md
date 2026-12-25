# 数据库对象名和限定符

有些数据库对象由可以命名或必须命名的部分组成，例如表或视图中的列、表的分区、表上的完整性约束，以及包中的过程和函数。本章说明：

- 数据库对象和对象位置限定符的命名规则
- 数据库对象和限定符的命名示例
- 数据库对象和限定符的命名建议

系统隐式生成的对象名可能使用内部前缀。自定义对象名应避免与系统对象冲突。

## 数据库对象命名规则

每个数据库对象都有名称。在 SQL 语句中，对象名可以写成加引号的标识符，也可以写成未加引号的标识符。

- 加引号的标识符以双引号开始和结束。用加引号的标识符命名模式对象后，以后引用该对象时也必须带上双引号。
- 未加引号的标识符两侧没有标点。

两种写法都可以用来命名数据库对象。未加引号的标识符不区分大小写，数据库按大写保存。加引号的标识符区分大小写。`DV_USER_PARAMETERS` 中的 `UPPER_CASE_TABLE_NAMES` 为 `TRUE` 时，未加引号的表名按大写保存。

```sql
SELECT NAME, VALUE FROM DV_USER_PARAMETERS WHERE NAME = 'UPPER_CASE_TABLE_NAMES';
```

```sql
CREATE TABLE employees (id INT);
CREATE TABLE "employees" (id INT);
SELECT table_name FROM my_tables WHERE table_name IN ('EMPLOYEES', 'employees');
DROP TABLE employees;
DROP TABLE "employees";
```

`employees` 保存为 `EMPLOYEES`。`"employees"` 按原样保存。二者可以同时存在。

下列规则同时适用于加引号和未加引号的标识符，除非另有说明。

1. 标识符长度为 1 到 64。`CREATE TABLE` 使用 64 个字符的名称可以成功，使用 65 个字符的名称会报对象名过长。由多个部分组成、中间用句点分隔的名称，每一部分都可以达到该上限。

2. 未加引号的标识符不能使用 SQL 保留字。加引号的标识符可以使用保留字，但不建议这样做。

```sql
CREATE TABLE "SELECT" (id INT);
DROP TABLE "SELECT";
```

`CREATE TABLE select (id INT)` 会报语法错误。

3. SQL 中还有一些具有特殊含义的单词，例如数据类型名、函数名、`SYS_DUMMY` 和关键字。这些单词不是保留字，但数据库会在特定位置按特殊方式使用它们。把它们用作对象名或对象部分名时，语句可能更难阅读，也可能得到非预期结果。不要用内置函数名作为模式对象名或用户定义函数名。数据类型见 [数据类型](data_types.md)。函数见 [函数](../functions/index.md)。`SYS_DUMMY` 见 [从 SYS_DUMMY 表查询](../queries/queries_sys_dummy.md)。

4. 未加引号的标识符可以以字母或下划线开头。未加引号的标识符不能以数字开头。加引号的标识符可以以数字开头。

```sql
CREATE TABLE _t (id INT);
CREATE TABLE "1t" (id INT);
DROP TABLE _t;
DROP TABLE "1t";
```

`CREATE TABLE 1t (id INT)` 会报语法错误。

5. 未加引号的标识符只能包含数据库字符集中的字母、数字，以及下划线 `_`、美元符号 `$` 和井号 `#`。

```sql
CREATE TABLE t_name (id INT);
CREATE TABLE t$name (id INT);
CREATE TABLE t#name (id INT);
DROP TABLE t_name;
DROP TABLE t$name;
DROP TABLE t#name;
```

加引号的标识符可以包含空格和其他标点。加引号和未加引号的标识符都不能包含双引号本身。

6. 同一命名空间内，不能有两个同名对象。下列模式对象共享一个命名空间：

- 表
- 视图
- 序列
- 私有同义词
- 独立过程
- 独立函数
- 包
- 用户定义类型

因此，同一模式中不能创建同名的表和视图，也不能创建同名的表和序列。

下列模式对象各自使用独立命名空间：

- 索引
- 约束
- 触发器

因此，同一模式中的表和索引可以同名。

```sql
CREATE TABLE ns_t (id INT);
CREATE INDEX ns_t ON ns_t (id);
CREATE VIEW v_ns AS SELECT id FROM ns_t;
DROP VIEW v_ns;
DROP INDEX ns_t;
DROP TABLE ns_t;
```

`CREATE VIEW ns_t AS SELECT 1 AS id FROM SYS_DUMMY` 在表 `ns_t` 已存在时会报对象已存在。

每个模式都有自己的命名空间。不同模式中的两张表可以同名。

下列非模式对象也各自使用独立命名空间，这些命名空间覆盖整个数据库：

- 用户
- 角色
- 表空间
- 公共同义词

7. 未加引号的标识符不区分大小写。加引号后，下列名称可以表示同一命名空间中的不同对象：

```
"employees"
"Employees"
"EMPLOYEES"
```

未加引号的 `employees`、`EMPLOYEES` 和加引号的 `"EMPLOYEES"` 表示同一个名称，不能在同一命名空间中同时用于不同对象。

8. 同一张表或视图中的列不能同名。不同表或视图中的列可以同名。

9. 同一包中的过程或函数可以同名，只要参数个数或参数类型不同。这种写法称为重载。

## 模式对象命名示例

下列名称符合上一节的规则：

```
last_name
horse
hr.hire_date
"EVEN THIS & THAT!"
a_very_long_and_valid_name
```

## 模式对象命名建议

- 使用完整、可读、可发音的名称，或公认的缩写。
- 使用一致的命名规则。
- 同一实体或属性在不同表中使用相同名称。

命名时要在简短易用和含义清楚之间取得平衡。拿不准时，优先选择含义更清楚的名称。例如，`payment_due_date` 比 `pmdd` 更容易理解。

一致的命名规则有助于理解各表在应用中的作用。例如，财务应用中的表名都可以以 `fin_` 开头。

同一事物在不同表中应使用相同列名。例如，员工表和部门表中的部门编号列都可以命名为 `department_id`。

## SQL 保留字

未加引号的标识符不能使用保留字。加引号后可以使用保留字，但不建议这样做。`CREATE TABLE select (id INT)` 会报语法错误。`CREATE TABLE "SELECT" (id INT)` 可以成功。

当前 A 兼容模式下，下列单词是保留字：

`ALL`、`ALTER`、`ANALYSE`、`ANALYZE`、`AND`、`ANY`、`ARRAY`、`AS`、`ASC`、`ASYMMETRIC`、`AUTHID`、`CASE`、`CHAR`、`CHECK`、`COLLATE`、`COLUMN`、`CONSTRAINT`、`CREATE`、`CRMODE`、`CUMULATIVE`、`CURRENT_CATALOG`、`CURRENT_ROLE`、`CURRENT_TIME`、`DB`、`DECIMAL`、`DEFAULT`、`DELETE`、`DESC`、`DISTINCT`、`DO`、`ELSE`、`END`、`EXCEPT`、`EXCLUDED`、`EXISTS`、`FALSE`、`FETCH`、`FOR`、`FROM`、`GRANT`、`GROUP`、`GROUPPARENT`、`HAVING`、`IMCSTORED`、`IN`、`INDEX`、`INITIALLY`、`INSERT`、`INTEGER`、`INTERSECT`、`INTO`、`IS`、`LESS`、`LEVEL`、`LIBRARY`、`LIMIT`、`LOCALTIME`、`MINUS`、`MODIFY`、`NOCYCLE`、`NOT`、`NULL`、`NUMBER`、`ON`、`ONLINE`、`ONLY`、`OR`、`ORDER`、`PERFORMANCE`、`PLACING`、`PRIOR`、`PROCEDURE`、`REFERENCES`、`REJECT`、`RETURNING`、`ROWID`、`ROWNUM`、`ROWSCN`、`SELECT`、`SELF`、`SESSION_USER`、`SHARE_MEMORY`、`SHRINK`、`SOME`、`SYMMETRIC`、`SYSBACKUP`、`SYSDATE`、`SYSDBA`、`SYSOPER`、`TABLE`、`THEN`、`TO`、`TRUE`、`UNIMCSTORED`、`UNION`、`UPDATE`、`USER`、`USING`、`VALUES`、`VARCHAR`、`VARCHAR2`、`VARIADIC`、`VERIFY`、`VIEW`、`WHEN`、`WHERE`、`WINDOW`、`WITH`

非保留关键字可以用作未加引号的对象名，但可能降低可读性。例如 `ACCESS` 可以作为表名。数据类型名、函数名和 `SYS_DUMMY` 即使不是保留字，也不宜用作对象名。
