# CREATE PROCEDURE

## 用途

`CREATE PROCEDURE` 创建存储过程。过程是一组可调用的 PL/SQL 语句，可以接收参数，但不像函数那样必须返回一个值。

## 前提条件

在自己的模式中创建需要 `CREATE PROCEDURE`。在其他用户模式中创建需要 `CREATE ANY PROCEDURE`。引用其他对象时，过程所有者需要具备访问这些对象的权限。

## 语法

```
CREATE [OR REPLACE] PROCEDURE [IF NOT EXISTS] [schema.]procedure_name
  [(parameter [IN | OUT | IN OUT] datatype [{ DEFAULT | := } expr] [, ...])]
  [AUTHID CURRENT_USER]
  { AS | IS }
  { plsql_block | LANGUAGE C language_c_clause }
/

language_c_clause ::=
  LIBRARY library_name NAME "symbol_name"
  | NAME "symbol_name" LIBRARY library_name
```

## 语义

### OR REPLACE

同名过程已存在时替换。省略时，过程已存在会报错。

### IF NOT EXISTS

过程已存在时不报错，也不替换。

### schema.procedure_name

过程名。省略 `schema` 时，过程创建在当前用户模式中。

### parameter

参数名、模式和类型。省略模式时默认为 `IN`。

- `IN`：调用者传入值，过程内只读。
- `OUT`：过程向调用者返回值。
- `IN OUT`：调用者传入值，过程可以修改后再返回。

`IN` 参数可以写出默认值，写法为 `DEFAULT expr` 或 `:= expr`。调用时省略该参数，过程使用默认值。带默认值的参数应写在参数列表末尾。

### AUTHID CURRENT_USER

以调用者权限执行。省略时，按定义者权限执行。调用以调用者权限执行的过程时，过程所有者需要具备调用者上的 `INHERIT PRIVILEGES`，或具备 `INHERIT ANY PRIVILEGES`。见 [GRANT](grant.md)。

### AS | IS

引出过程体。二者等价。

### plsql_block

过程体是 PL/SQL 块，必须以单独一行的 `/` 结束。块结构见 PL/SQL 参考。调用过程见 [CALL](call.md)。

外部 C 过程写成 `LANGUAGE C`，并同时给出 `LIBRARY library_name` 和 `NAME "symbol_name"`。`LIBRARY` 与 `NAME` 的先后顺序可以互换。库对象必须已经存在，见 [CREATE LIBRARY](create_library.md)。`NAME` 是共享库中的符号名，必须用双引号括起。C 过程定义同样以单独一行的 `/` 结束，不要在 `NAME` 或 `LIBRARY` 后面写分号。

### 替换过程定义

更新过程定义时使用 `OR REPLACE` 重新创建过程。

## 示例

### 创建存储过程

下面的语句创建一个空过程：

```sql
CREATE OR REPLACE PROCEDURE p_demo(x IN INT) AS
BEGIN
  NULL;
END;
/
DROP PROCEDURE p_demo;
```

### 创建并调用过程

```sql
CREATE OR REPLACE PROCEDURE p_call(x IN INT) AS
BEGIN
  NULL;
END;
/
CALL p_call(1);
DROP PROCEDURE p_call;
```

### 带默认值的参数

```sql
CREATE OR REPLACE PROCEDURE p_def(a INT DEFAULT 7) AS
BEGIN
  NULL;
END;
/
CALL p_def();
CALL p_def(3);
DROP PROCEDURE p_def;
```

省略参数时，过程使用声明中的默认值。

### 带 OUT 和 IN OUT 参数的过程

```sql
CREATE OR REPLACE PROCEDURE p_out(a IN INT, b OUT INT) AS
BEGIN
  b := a + 1;
END;
/
CREATE OR REPLACE PROCEDURE p_inout(a IN OUT INT) AS
BEGIN
  a := a + 1;
END;
/
DROP PROCEDURE p_out;
DROP PROCEDURE p_inout;
```

`OUT` 参数向调用者返回值。`IN OUT` 参数先接收调用者传入的值，过程可以修改后再返回。

`CALL` 用于调用过程。调用写法见 [CALL](call.md)。

### 以调用者权限创建过程

```sql
CREATE OR REPLACE PROCEDURE p_cu AUTHID CURRENT_USER IS
BEGIN
  NULL;
END;
/
CALL p_cu();
DROP PROCEDURE p_cu;
```

### 创建外部 C 过程

下面的语句先注册共享库，再创建映射到该库符号的 C 过程：

```sql
CREATE LIBRARY p_c_lib AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
CREATE OR REPLACE PROCEDURE p_c_strlen AS
  LANGUAGE C LIBRARY p_c_lib NAME "strlen"
/
DROP PROCEDURE p_c_strlen;
DROP LIBRARY p_c_lib;
```

### 过程已存在时不报错

```sql
CREATE OR REPLACE PROCEDURE p_ine(x IN INT) AS BEGIN NULL; END;
/
CREATE PROCEDURE IF NOT EXISTS p_ine(x IN INT) AS BEGIN NULL; END;
/
CALL p_ine(1);
DROP PROCEDURE p_ine;
```

`IF NOT EXISTS` 在过程已存在时不替换原定义。

### 带多个参数的过程

```sql
CREATE OR REPLACE PROCEDURE p_add(a IN INT, b IN INT) AS
BEGIN
  NULL;
END;
/
CALL p_add(2, 3);
DROP PROCEDURE p_add;
```

### 过程通过 CALL 调用

过程没有返回值。创建后使用 [CALL](call.md) 调用。删除过程见 [DROP PROCEDURE](drop_procedure.md)。

### 创建过程后调用

```sql
CREATE OR REPLACE PROCEDURE p_n7 AS
BEGIN
  NULL;
END;
/
CALL p_n7();
DROP PROCEDURE p_n7;
```

### 查询过程定义

过程名、对象类型和编译状态可以从 `MY_PROCEDURES` 读取。

```sql
CREATE OR REPLACE PROCEDURE dict_p AS
BEGIN
  NULL;
END;
/
SELECT OBJECT_NAME, OBJECT_TYPE, STATUS FROM MY_PROCEDURES WHERE OBJECT_NAME = 'DICT_P';
DROP PROCEDURE dict_p;
```

过程源码可以从 `MY_SOURCE` 读取。过程参数名、位置、方向和类型可以从 `MY_ARGUMENTS` 读取。

```sql
CREATE OR REPLACE PROCEDURE src_p(x IN INT) AS
BEGIN
  NULL;
END;
/
SELECT NAME, TYPE FROM MY_SOURCE WHERE NAME = 'SRC_P';
SELECT OBJECT_NAME, ARGUMENT_NAME, POSITION, IN_OUT, DATA_TYPE FROM MY_ARGUMENTS WHERE OBJECT_NAME = 'SRC_P' ORDER BY POSITION;
DROP PROCEDURE src_p;
```
