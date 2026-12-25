# DROP PACKAGE

## 用途

`DROP PACKAGE` 删除包规范和包体。删除后，不能再调用该包中的过程和函数。

只删除包体、保留规范时，使用 [DROP PACKAGE BODY](drop_package_body.md)。

## 前提条件

- 删除自己的包需要相应权限。
- 删除其他用户的包需要更高权限。
- 包必须已经存在。

## 语法

```
DROP PACKAGE [IF EXISTS] [schema.]package_name
```

## 语义

### IF EXISTS

包不存在时不报错。省略时，包不存在会报错。

### schema.package_name

要删除的包。省略 `schema` 时，删除当前用户模式中的包。删除包会同时删除包规范和包体。省略 `IF EXISTS` 时，包不存在会报错。

删除包不会删除包中引用的表或其他对象。依赖该包的调用方需要另行检查。

### 事务

`DROP PACKAGE` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除包

下面的语句创建包后删除该包：

```sql
CREATE OR REPLACE PACKAGE pkg_drop AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_drop AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 1;
  END;
END;
/
SELECT pkg_drop.f() FROM SYS_DUMMY;
DROP PACKAGE pkg_drop;
```

删除后不能再调用 `pkg_drop.f`。只删除包体时，使用 [DROP PACKAGE BODY](drop_package_body.md)。

### 包不存在时不报错

```sql
DROP PACKAGE IF EXISTS pkg_missing;
```

### 删除带过程的包

```sql
CREATE OR REPLACE PACKAGE pkg_drop2 AS
  PROCEDURE p;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_drop2 AS
  PROCEDURE p AS BEGIN NULL; END;
END;
/
CALL pkg_drop2.p();
DROP PACKAGE pkg_drop2;
```

## 使用限制

- 包必须已经存在。
- 删除包时，包说明和包体一并删除。
- 删除后，依赖该包的过程和函数可能失效。

### 删除后再次创建同名包

```sql
CREATE OR REPLACE PACKAGE pkg_dropq AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_dropq AS
  FUNCTION f RETURN INT IS BEGIN RETURN 1; END;
END;
/
DROP PACKAGE pkg_dropq;
```

### 删除包后原表仍可查询

```sql
CREATE TABLE pkg_q (id INT);
CREATE OR REPLACE PACKAGE pkg_q_p AS PROCEDURE p; END;
/
CREATE OR REPLACE PACKAGE BODY pkg_q_p AS PROCEDURE p AS BEGIN NULL; END; END;
/
DROP PACKAGE pkg_q_p;
SELECT COUNT(*) FROM pkg_q;
DROP TABLE pkg_q;
```

### 删除包规范和包体

删除包后，不能再调用该包中的函数。

```sql
CREATE OR REPLACE PACKAGE pkg_gone4 AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_gone4 AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 1;
  END;
END;
/
DROP PACKAGE pkg_gone4;
```

### 删除包后不能再调用包函数

```sql
CREATE OR REPLACE PACKAGE pkg_dp8 AS
  FUNCTION f RETURN INT;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_dp8 AS
  FUNCTION f RETURN INT AS
  BEGIN
    RETURN 1;
  END;
END;
/
DROP PACKAGE pkg_dp8;
```
