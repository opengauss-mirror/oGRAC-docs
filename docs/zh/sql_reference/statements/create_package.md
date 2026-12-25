# CREATE PACKAGE

## 用途

`CREATE PACKAGE` 创建或替换包规范。包规范声明对外可见的过程、函数、变量、常量和类型。包体实现这些声明，见 [CREATE PACKAGE BODY](create_package_body.md)。

包用于把相关子程序组织在一起，并隐藏内部实现。

## 前提条件

在自己的模式中创建需要 `CREATE PROCEDURE`。在其他用户模式中创建需要 `CREATE ANY PROCEDURE`。引用其他对象时，包所有者需要具备访问这些对象的权限。

## 语法

```
create_package ::=
  CREATE [OR REPLACE] PACKAGE [IF NOT EXISTS] [schema.]package_name { AS | IS }
    package_item [...]
  END [package_name];
  /

package_item ::=
  procedure_declaration
  | function_declaration
  | variable_declaration
  | cursor_declaration
  | type_declaration
  | exception_declaration

procedure_declaration ::=
  PROCEDURE procedure_name [( parameter [IN | OUT | IN OUT] datatype [{ DEFAULT | := } expr] [, ...] )];

function_declaration ::=
  FUNCTION function_name [( parameter [IN | OUT | IN OUT] datatype [{ DEFAULT | := } expr] [, ...] )]
    RETURN return_type;
```

## 语义

### OR REPLACE

同名包规范已存在时替换。替换规范后，已有包体可能失效，需要重新创建或编译包体。省略时，包已存在会报错。

### IF NOT EXISTS

包已存在时不报错，也不替换。

### schema.package_name

包名。省略 `schema` 时，包创建在当前用户模式中。同一模式中包名必须唯一。

### AS | IS

引出包规范。二者等价。

### package_item

对外可见的声明。可以声明：

- 过程或函数的签名
- 变量和常量
- 类型、游标和异常

只有规范、没有包体时，可以声明类型和变量。过程和函数需要包体才能执行。规范中声明的子程序，其实现必须出现在包体中，并且签名一致。`IN` 参数可以写出 `DEFAULT expr` 或 `:= expr`。

### END package_name

结束包规范。可以写出包名，也可以只写 `END`。

### 过程化文本

包规范必须以单独一行的 `/` 结束。更新包规范时使用 `OR REPLACE` 重新创建包规范。

## 示例

### 创建包规范

下面的语句创建包规范：

```sql
CREATE OR REPLACE PACKAGE pkg_demo AS
  FUNCTION f RETURN INT;
  PROCEDURE p(x IN INT);
END;
/
DROP PACKAGE pkg_demo;
```

### 包已存在时跳过创建

```sql
CREATE PACKAGE IF NOT EXISTS pkg_ine AS
  FUNCTION f RETURN INT;
END;
/
CREATE PACKAGE IF NOT EXISTS pkg_ine AS
  FUNCTION f RETURN INT;
END;
/
DROP PACKAGE pkg_ine;
```

只有规范、没有包体时，规范中的函数还不能调用。需要先创建包体，再按 `package_name.function_name` 调用。

### 创建规范、包体并调用

```sql
CREATE OR REPLACE PACKAGE pkg_use AS
  FUNCTION f RETURN INT;
  PROCEDURE p;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_use AS
  FUNCTION f RETURN INT AS BEGIN RETURN 1; END;
  PROCEDURE p AS BEGIN NULL; END;
END;
/
SELECT pkg_use.f() FROM SYS_DUMMY;
DROP PACKAGE pkg_use;
```

### 带参数的包函数和过程

```sql
CREATE OR REPLACE PACKAGE pkg_call AS
  FUNCTION f(x INT) RETURN INT;
  PROCEDURE p(x IN INT);
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_call AS
  FUNCTION f(x INT) RETURN INT AS BEGIN RETURN x + 1; END;
  PROCEDURE p(x IN INT) AS BEGIN NULL; END;
END;
/
SELECT pkg_call.f(2) FROM SYS_DUMMY;
CALL pkg_call.p(1);
DROP PACKAGE pkg_call;
```

包中的函数按 `package_name.function_name` 在 SQL 中调用。包中的过程用 `CALL` 调用。

### 带 OUT、IN OUT 和默认值的包声明

```sql
CREATE OR REPLACE PACKAGE pkg_out AS
  PROCEDURE p(a IN INT DEFAULT 1, b OUT INT);
  FUNCTION f(a IN INT, b IN OUT INT) RETURN INT;
END;
/
DROP PACKAGE pkg_out;
```

规范中的 `IN` 参数可以写出 `DEFAULT expr`。`OUT` 和 `IN OUT` 参数用于向调用者返回额外结果。过程和函数需要包体才能执行。

### 替换包规范后重新创建包体

```sql
CREATE OR REPLACE PACKAGE pkg_rep AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_rep AS
  FUNCTION f RETURN INT AS BEGIN RETURN 1; END;
END;
/
CREATE OR REPLACE PACKAGE pkg_rep AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_rep AS
  FUNCTION f RETURN INT AS BEGIN RETURN 2; END;
END;
/
SELECT pkg_rep.f() FROM SYS_DUMMY;
DROP PACKAGE pkg_rep;
```

替换包规范后，需要重新创建包体，再调用包中的函数。

### 查询包定义

包规范和包体的对象类型、状态可以从 `MY_OBJECTS` 读取。

```sql
CREATE OR REPLACE PACKAGE dict_pkg AS
  PROCEDURE p;
END;
/
CREATE OR REPLACE PACKAGE BODY dict_pkg AS
  PROCEDURE p AS
  BEGIN
    NULL;
  END;
END;
/
SELECT OBJECT_NAME, OBJECT_TYPE, STATUS FROM MY_OBJECTS WHERE OBJECT_NAME = 'DICT_PKG';
DROP PACKAGE dict_pkg;
```

包中的子程序可以从 `MY_PACKAGES` 读取。包规范和包体源码可以从 `MY_SOURCE` 读取。

```sql
CREATE OR REPLACE PACKAGE pkg_d AS
  PROCEDURE p;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_d AS
  PROCEDURE p AS BEGIN NULL; END;
END;
/
SELECT PACKAGE_NAME, OBJECT_NAME, OBJECT_TYPE FROM MY_PACKAGES WHERE PACKAGE_NAME = 'PKG_D';
SELECT NAME, TYPE FROM MY_SOURCE WHERE NAME = 'PKG_D';
DROP PACKAGE pkg_d;
```
