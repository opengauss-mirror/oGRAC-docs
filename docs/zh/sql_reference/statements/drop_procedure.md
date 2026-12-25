# DROP PROCEDURE

## 用途

`DROP PROCEDURE` 删除存储过程。删除后，不能再调用该过程。

删除过程不会删除过程体中引用的表或其他对象。依赖该过程的调用方需要另行检查。

## 前提条件

- 删除自己的过程需要相应权限。
- 删除其他用户的过程需要更高权限。
- 过程必须已经存在，除非指定 `IF EXISTS`。

## 语法

```
DROP PROCEDURE [IF EXISTS] [schema.]procedure_name
```

## 语义

### IF EXISTS

过程不存在时不报错。省略时，过程不存在会报错。

### schema.procedure_name

要删除的过程。省略 `schema` 时，删除当前用户模式中的过程。

删除过程不会删除过程体中引用的表或其他对象。包中的过程不能用 `DROP PROCEDURE` 单独删除，需要修改或删除整个包。

### 事务

`DROP PROCEDURE` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除存储过程

下面的语句创建过程后删除该过程：

```sql
CREATE OR REPLACE PROCEDURE p_drop AS BEGIN NULL; END;
/
DROP PROCEDURE p_drop;
```

### 过程不存在时不报错

```sql
DROP PROCEDURE IF EXISTS p_missing;
```

### 删除后重新创建

删除过程后，可以用同一名称重新创建并再次调用：

```sql
CREATE OR REPLACE PROCEDURE p_drop AS BEGIN NULL; END;
/
DROP PROCEDURE p_drop;
CREATE OR REPLACE PROCEDURE p_drop AS BEGIN NULL; END;
/
DROP PROCEDURE p_drop;
```

## 使用限制

- 过程必须已经存在。
- 删除后，依赖该过程的其他过程或包可能失效。

### 删除后再次创建同名过程

```sql
CREATE OR REPLACE PROCEDURE p_dropq AS BEGIN NULL; END;
/
DROP PROCEDURE p_dropq;
CREATE OR REPLACE PROCEDURE p_dropq AS BEGIN NULL; END;
/
DROP PROCEDURE p_dropq;
```

### 删除后原表仍可查询

```sql
CREATE TABLE dp_q (id INT);
CREATE OR REPLACE PROCEDURE dp_q_p AS BEGIN NULL; END;
/
DROP PROCEDURE dp_q_p;
SELECT COUNT(*) FROM dp_q;
DROP TABLE dp_q;
```

删除过程不会删除过程体中引用过的表。需要继续调用时，重新创建该过程。

### 删除过程后不能再调用

```sql
CREATE OR REPLACE PROCEDURE p_gone4 AS
BEGIN
  NULL;
END;
/
CALL p_gone4();
DROP PROCEDURE p_gone4;
```

### 删除后可以重新创建同名过程

```sql
CREATE OR REPLACE PROCEDURE p_re7 AS
BEGIN
  NULL;
END;
/
DROP PROCEDURE p_re7;
CREATE OR REPLACE PROCEDURE p_re7 AS
BEGIN
  NULL;
END;
/
CALL p_re7();
DROP PROCEDURE p_re7;
```

### 删除过程后重新创建

```sql
CREATE OR REPLACE PROCEDURE p_dp8 AS
BEGIN
  NULL;
END;
/
DROP PROCEDURE p_dp8;
```
