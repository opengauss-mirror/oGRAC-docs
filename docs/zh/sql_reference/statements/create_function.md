# CREATE FUNCTION

## 用途

`CREATE FUNCTION` 创建函数。函数接收参数并返回一个值，可在 SQL 或 PL/SQL 中调用。

## 前提条件

在自己的模式中创建需要 `CREATE PROCEDURE`。在其他用户模式中创建需要 `CREATE ANY PROCEDURE`。引用其他对象时，函数所有者需要具备访问这些对象的权限。

## 语法

```
CREATE [OR REPLACE] FUNCTION [IF NOT EXISTS] [schema.]function_name
  [(parameter [IN | OUT | IN OUT] datatype [{ DEFAULT | := } expr] [, ...])]
  RETURN return_type
  { AS | IS }
  { plsql_block | LANGUAGE C language_c_clause }
/

language_c_clause ::=
  LIBRARY library_name NAME "symbol_name"
  | NAME "symbol_name" LIBRARY library_name
```

## 语义

### OR REPLACE

同名函数已存在时替换。省略时，函数已存在会报错。

### IF NOT EXISTS

函数已存在时不报错，也不替换。

### schema.function_name

函数名。省略 `schema` 时，函数创建在当前用户模式中。不要使用内置函数名，以免调用时产生歧义。见 [用户定义函数](../functions/user_defined_functions.md)。

### parameter

参数名和类型。省略模式时默认为 `IN`。`OUT` 和 `IN OUT` 参数用于向调用者返回额外结果。参数类型必须是内置数据类型，或已经存在的用户定义类型。

`IN` 参数可以写出默认值，写法为 `DEFAULT expr` 或 `:= expr`。调用时省略该参数，函数使用默认值。带默认值的参数应写在参数列表末尾。

### RETURN return_type

返回类型，必须指定。函数体必须通过 `RETURN` 语句返回该类型的值。

### AS | IS

引出函数体。二者等价。

### plsql_block

函数体是 PL/SQL 块，必须以单独一行的 `/` 结束。块结构见 PL/SQL 参考。

外部 C 函数写成 `LANGUAGE C`，并同时给出 `LIBRARY library_name` 和 `NAME "symbol_name"`。`LIBRARY` 与 `NAME` 的先后顺序可以互换。库对象必须已经存在，见 [CREATE LIBRARY](create_library.md)。`NAME` 是共享库中的符号名，必须用双引号括起。C 函数定义同样以单独一行的 `/` 结束，不要在 `NAME` 或 `LIBRARY` 后面写分号。

### 调用

函数可以出现在选择列表、`WHERE`、`INSERT` 的值列表和 PL/SQL 中。无参数函数调用时仍要写出一对圆括号。删除函数见 [DROP FUNCTION](drop_function.md)。

### 替换函数定义

更新函数定义时使用 `OR REPLACE` 重新创建函数。`OR REPLACE` 会替换函数体，已授予的 `EXECUTE` 权限继续有效。

## 示例

### 创建并调用函数

下面的语句创建函数并在查询中调用：

```sql
CREATE OR REPLACE FUNCTION f_demo RETURN INT AS
BEGIN
  RETURN 1;
END;
/
SELECT f_demo() FROM SYS_DUMMY;
DROP FUNCTION f_demo;
```

### 带参数的函数

```sql
CREATE OR REPLACE FUNCTION f_add(a INT, b INT) RETURN INT AS
BEGIN
  RETURN a + b;
END;
/
SELECT f_add(2, 3) FROM SYS_DUMMY;
CREATE OR REPLACE FUNCTION f_add(a INT, b INT) RETURN INT AS
BEGIN
  RETURN a + b + 1;
END;
/
SELECT f_add(2, 3) FROM SYS_DUMMY;
DROP FUNCTION f_add;
```

`OR REPLACE` 替换同名函数后，再次调用会执行新的函数体。

### 带默认值的参数

```sql
CREATE OR REPLACE FUNCTION f_def(a INT DEFAULT 1, b INT := 2) RETURN INT AS
BEGIN
  RETURN a + b;
END;
/
SELECT f_def() FROM SYS_DUMMY;
SELECT f_def(3) FROM SYS_DUMMY;
SELECT f_def(3, 4) FROM SYS_DUMMY;
DROP FUNCTION f_def;
```

省略参数时，函数使用声明中的默认值。`f_def()` 返回 3，`f_def(3)` 返回 5，`f_def(3, 4)` 返回 7。

### 带 OUT 和 IN OUT 参数的函数

```sql
CREATE OR REPLACE FUNCTION f_out(a IN INT, b OUT INT) RETURN INT AS
BEGIN
  b := a + 1;
  RETURN a;
END;
/
CREATE OR REPLACE FUNCTION f_inout(a IN OUT INT) RETURN INT AS
BEGIN
  a := a + 1;
  RETURN a;
END;
/
DROP FUNCTION f_out;
DROP FUNCTION f_inout;
```

`OUT` 和 `IN OUT` 参数用于向调用者返回额外结果。这类函数在 PL/SQL 中调用。

### 函数已存在时不报错

```sql
CREATE FUNCTION f_ine RETURN INT AS BEGIN RETURN 1; END;
/
CREATE FUNCTION IF NOT EXISTS f_ine RETURN INT AS BEGIN RETURN 2; END;
/
SELECT f_ine() FROM SYS_DUMMY;
DROP FUNCTION f_ine;
```

`IF NOT EXISTS` 在函数已存在时不替换原定义，因此调用仍返回 1。

### 函数必须返回值

函数定义必须写出 `RETURN` 类型，并且函数体必须返回该类型的值。创建后可以在 SQL 中调用。删除函数见 [DROP FUNCTION](drop_function.md)。

### 创建外部 C 函数

下面的语句先注册共享库，再创建映射到该库符号的 C 函数：

```sql
CREATE LIBRARY f_c_lib AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
CREATE OR REPLACE FUNCTION f_c_strlen(s VARCHAR2) RETURN INT AS
  LANGUAGE C NAME "strlen" LIBRARY f_c_lib
/
DROP FUNCTION f_c_strlen;
DROP LIBRARY f_c_lib;
```

### 创建函数后在查询中调用

```sql
CREATE OR REPLACE FUNCTION f_q7(n INT) RETURN INT AS
BEGIN
  RETURN n + 1;
END;
/
SELECT f_q7(1) FROM SYS_DUMMY;
DROP FUNCTION f_q7;
```

### 创建函数后删除

```sql
CREATE OR REPLACE FUNCTION f_ok8 RETURN INT AS
BEGIN
  RETURN 1;
END;
/
SELECT f_ok8() FROM SYS_DUMMY;
DROP FUNCTION f_ok8;
```

### 查询函数定义

函数名、对象类型和编译状态可以从 `MY_PROCEDURES` 读取。

```sql
CREATE OR REPLACE FUNCTION dict_f RETURN INT AS
BEGIN
  RETURN 1;
END;
/
SELECT OBJECT_NAME, OBJECT_TYPE, STATUS FROM MY_PROCEDURES WHERE OBJECT_NAME = 'DICT_F';
DROP FUNCTION dict_f;
```
