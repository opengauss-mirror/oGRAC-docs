# DROP PACKAGE BODY

## 用途

`DROP PACKAGE BODY` 删除包体，保留包规范。

## 前提条件

删除自己的包体需要相应权限。删除其他用户的包体需要更高权限。包体必须已经存在。

## 语法

```
DROP PACKAGE BODY [IF EXISTS] [schema.]package_name
```

## 语义

### IF EXISTS

包体不存在时不报错。省略时，包体不存在会报错。

### schema.package_name

要删除包体的包名。省略 `schema` 时，删除当前用户模式中的包体。

删除包体后，包规范仍然存在。规范中声明的变量和类型仍可引用，但规范中声明的过程和函数在重新创建包体之前不能执行。

删除整个包时，使用 [DROP PACKAGE](drop_package.md)。

## 示例

### 删除包体

下面的语句创建包规范和包体后，只删除包体：

```sql
CREATE OR REPLACE PACKAGE pkg_body_demo AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_body_demo AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 1;
  END;
END;
/
DROP PACKAGE BODY pkg_body_demo;
DROP PACKAGE pkg_body_demo;
```

### 包体不存在时不报错

```sql
DROP PACKAGE BODY IF EXISTS pkg_body_missing;
```

### 删除包体后重新创建

删除包体后，包规范仍然存在，规范中的函数暂时不能调用。重新创建包体后可以再次调用：

```sql
CREATE OR REPLACE PACKAGE pkg_body_demo AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_body_demo AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 1;
  END;
END;
/
SELECT pkg_body_demo.f() FROM SYS_DUMMY;
DROP PACKAGE BODY pkg_body_demo;
CREATE OR REPLACE PACKAGE BODY pkg_body_demo AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 2;
  END;
END;
/
SELECT pkg_body_demo.f() FROM SYS_DUMMY;
DROP PACKAGE pkg_body_demo;
```

## 使用限制

- 包体必须已经存在。
- 删除包体后，包说明仍保留。
- 再次创建包体后，可以继续调用包中的过程或函数。

### 删除包体后再重建包体

```sql
CREATE OR REPLACE PACKAGE pkg_bodyq AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_bodyq AS
  FUNCTION f RETURN INT IS BEGIN RETURN 1; END;
END;
/
DROP PACKAGE BODY pkg_bodyq;
CREATE OR REPLACE PACKAGE BODY pkg_bodyq AS
  FUNCTION f RETURN INT IS BEGIN RETURN 2; END;
END;
/
SELECT pkg_bodyq.f() FROM SYS_DUMMY;
DROP PACKAGE pkg_bodyq;
```

### 删除包体后包说明仍可保留

```sql
CREATE OR REPLACE PACKAGE pkg_body4 AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_body4 AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 1;
  END;
END;
/
DROP PACKAGE BODY pkg_body4;
DROP PACKAGE pkg_body4;
```

### 删除包体后删除包说明

```sql
CREATE OR REPLACE PACKAGE pkg_db8 AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_db8 AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 1;
  END;
END;
/
DROP PACKAGE BODY pkg_db8;
DROP PACKAGE pkg_db8;
```
