# CREATE PACKAGE BODY

## 用途

`CREATE PACKAGE BODY` 创建或替换包体。包体实现包规范中声明的过程和函数，也可以包含只在包内可见的私有对象。

包规范见 [CREATE PACKAGE](create_package.md)。

## 前提条件

在自己的模式中创建需要 `CREATE PROCEDURE`。在其他用户模式中创建需要 `CREATE ANY PROCEDURE`。包规范必须已经存在。

## 语法

```
create_package_body ::=
  CREATE [OR REPLACE] PACKAGE BODY [IF NOT EXISTS] [schema.]package_name { AS | IS }
    package_body_item [...]
    [BEGIN sequence_of_statements]
  END [package_name];
  /

package_body_item ::=
  procedure_definition
  | function_definition
  | variable_declaration
  | cursor_declaration
  | type_declaration
  | exception_declaration
```

## 语义

### OR REPLACE

同名包体已存在时替换。省略时，包体已存在会报错。

### IF NOT EXISTS

包体已存在时不报错，也不替换。

### schema.package_name

包名，必须与已创建的包规范同名。省略 `schema` 时，使用当前用户模式。

### AS | IS

引出包体。二者等价。

### package_body_item

包体实现。规范中声明的每个过程和函数都必须在包体中实现，签名必须一致。包体还可以声明只在包内可见的私有过程、函数和变量。这些私有对象不能从包外直接调用。

### BEGIN sequence_of_statements

初始化块。初始化块在会话第一次引用该包时执行。

### END package_name

结束包体。可以写出包名，也可以只写 `END`。

### 过程化文本

包体必须以单独一行的 `/` 结束。

### 删除包体

只删除包体、保留规范时，使用 [DROP PACKAGE BODY](drop_package_body.md)。删除整个包时，使用 [DROP PACKAGE](drop_package.md)。

## 示例

### 创建包规范和包体

下面的语句创建包规范、包体，并调用包中的函数：

```sql
CREATE OR REPLACE PACKAGE pkg_demo AS
  FUNCTION f RETURN INT;
  PROCEDURE p;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_demo AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 1;
  END;
  PROCEDURE p AS
  BEGIN
    NULL;
  END;
END;
/
SELECT pkg_demo.f() FROM SYS_DUMMY;
DROP PACKAGE pkg_demo;
```

### 包体已存在时跳过创建

```sql
CREATE OR REPLACE PACKAGE pkg_body_ine AS
  FUNCTION f RETURN INT;
END;
/
CREATE PACKAGE BODY IF NOT EXISTS pkg_body_ine AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 1;
  END;
END;
/
CREATE PACKAGE BODY IF NOT EXISTS pkg_body_ine AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 2;
  END;
END;
/
SELECT pkg_body_ine.f() FROM SYS_DUMMY;
DROP PACKAGE pkg_body_ine;
```

### 实现带参数的过程和函数

```sql
CREATE OR REPLACE PACKAGE pkg_body_arg AS
  FUNCTION f(x INT) RETURN INT;
  PROCEDURE p(x IN INT);
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_body_arg AS
  FUNCTION f(x INT) RETURN INT AS
  BEGIN
    RETURN x + 1;
  END;
  PROCEDURE p(x IN INT) AS
  BEGIN
    NULL;
  END;
END;
/
SELECT pkg_body_arg.f(2) FROM SYS_DUMMY;
CALL pkg_body_arg.p(1);
DROP PACKAGE pkg_body_arg;
```

包体中的签名必须与规范一致。替换包体时使用 `OR REPLACE`。

### 包体实现包说明中的子程序

包体必须实现包说明中声明的全部过程和函数。只删除包体时，包说明仍然保留。

### 创建包体后调用包函数

```sql
CREATE OR REPLACE PACKAGE pkg_ok8 AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_ok8 AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 1;
  END;
END;
/
SELECT pkg_ok8.f() FROM SYS_DUMMY;
DROP PACKAGE pkg_ok8;
```

### 查询包体定义

包体的对象类型和状态可以从 `MY_OBJECTS` 读取。包体源码可以从 `MY_SOURCE` 读取。

```sql
CREATE OR REPLACE PACKAGE pkg_body_d AS
  PROCEDURE p;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_body_d AS
  PROCEDURE p AS
  BEGIN
    NULL;
  END;
END;
/
SELECT OBJECT_NAME, OBJECT_TYPE, STATUS FROM MY_OBJECTS WHERE OBJECT_NAME = 'PKG_BODY_D';
SELECT NAME, TYPE FROM MY_SOURCE WHERE NAME = 'PKG_BODY_D';
DROP PACKAGE pkg_body_d;
```
