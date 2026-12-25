# DROP FUNCTION

## 用途

`DROP FUNCTION` 从数据库中删除用户定义函数。删除后，依赖该函数的表达式和子程序调用会失败。

删除函数不会删除函数体中引用的表或其他对象。需要保留这些对象时，只需删除函数本身。

## 前提条件

- 删除自己的函数，需要相应权限。
- 删除其他用户的函数，需要 `DROP ANY PROCEDURE` 或同等权限。
- 函数必须已经存在，除非指定 `IF EXISTS`。

## 语法

```
DROP FUNCTION [IF EXISTS] [schema.]function_name
```

## 语义

### IF EXISTS

函数不存在时不报错。省略时，函数不存在会报错。

### schema.function_name

要删除的函数。省略 `schema` 时，删除当前用户模式中的函数。

### 删除结果

删除函数会同时删除其定义。删除函数不会删除函数体中引用的表或其他对象。

包中的函数不能用 `DROP FUNCTION` 单独删除，需要修改或删除整个包。依赖该函数的视图、触发器和其他子程序需要另行检查。

### 事务

`DROP FUNCTION` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除函数

下面的语句创建函数后删除该函数：

```sql
CREATE OR REPLACE FUNCTION f_drop RETURN INT
AS
BEGIN
  RETURN 1;
END;
/
SELECT f_drop() FROM SYS_DUMMY;
DROP FUNCTION f_drop;
```

### 函数不存在时不报错

```sql
DROP FUNCTION IF EXISTS f_missing;
```

## 使用限制

- 函数必须已经存在。
- 删除后，依赖该函数的视图、过程和包可能失效。

### 删除后再次创建同名函数

```sql
CREATE OR REPLACE FUNCTION f_dropq RETURN INT IS BEGIN RETURN 1; END;
/
SELECT f_dropq() FROM SYS_DUMMY;
DROP FUNCTION f_dropq;
CREATE OR REPLACE FUNCTION f_dropq RETURN INT IS BEGIN RETURN 2; END;
/
SELECT f_dropq() FROM SYS_DUMMY;
DROP FUNCTION f_dropq;
```

重新创建同名函数后，调用方按新定义执行。删除函数不会删除函数体中引用的表。

### 删除后原表仍可查询

```sql
CREATE TABLE df_q (id INT);
CREATE OR REPLACE FUNCTION df_q_f RETURN INT AS BEGIN RETURN 1; END;
/
DROP FUNCTION df_q_f;
SELECT COUNT(*) FROM df_q;
DROP TABLE df_q;
```

删除函数不会删除函数体中引用过的表。需要继续调用时，重新创建该函数。

### 删除函数后不能再调用

```sql
CREATE OR REPLACE FUNCTION f_gone4 RETURN INT AS
BEGIN
  RETURN 1;
END;
/
SELECT f_gone4() FROM SYS_DUMMY;
DROP FUNCTION f_gone4;
```

### 删除后可以重新创建同名函数

```sql
CREATE OR REPLACE FUNCTION f_re7 RETURN INT AS
BEGIN
  RETURN 1;
END;
/
DROP FUNCTION f_re7;
CREATE OR REPLACE FUNCTION f_re7 RETURN INT AS
BEGIN
  RETURN 2;
END;
/
SELECT f_re7() FROM SYS_DUMMY;
DROP FUNCTION f_re7;
```

### 删除函数后重新创建

```sql
CREATE OR REPLACE FUNCTION f_dp8 RETURN INT AS
BEGIN
  RETURN 1;
END;
/
DROP FUNCTION f_dp8;
```
