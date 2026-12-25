# DROP USER

## 用途

`DROP USER` 删除数据库用户及其同名模式。

## 前提条件

执行者需要 `DROP USER` 权限。不能删除当前正在使用的用户，也不能删除 `SYS`。

## 语法

```
DROP USER [IF EXISTS] user_name [CASCADE]
```

## 语义

### IF EXISTS

用户不存在时不报错。省略时，用户不存在会报错。

### user_name

要删除的用户名。

### CASCADE

同时删除该用户拥有的对象，以及这些对象上的依赖关系。用户仍拥有对象且未指定 `CASCADE` 时，删除失败。

删除用户后，该用户被授予的权限和角色一并失效。其他用户对象上引用该用户对象的同义词或视图需要另行检查。

### 事务

`DROP USER` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除用户

下面的语句创建用户后删除该用户：

```sql
CREATE USER du_demo IDENTIFIED BY DropUser_123;
DROP USER du_demo CASCADE;
```

### 用户不存在时不报错

```sql
DROP USER IF EXISTS du_missing;
```

### 删除仍拥有对象的用户

用户仍拥有表时，使用 `CASCADE` 一并删除这些对象：

```sql
CREATE USER du_own IDENTIFIED BY DropUser_123;
CREATE TABLE du_own.du_own_t (id INT);
DROP USER du_own CASCADE;
```

## 使用限制

- 用户必须已经存在。
- 用户仍拥有对象时，需要 `CASCADE` 一并删除这些对象。
- 不能删除当前会话正在使用的用户，也不能删除 `SYS`。
- 永久用户只能由 `SYS` 删除。

### 删除没有业务对象的用户

```sql
CREATE USER du_q IDENTIFIED BY DropUser_123;
DROP USER du_q;
```

没有业务对象的用户可以直接删除。用户仍拥有表或其他对象时，需要写出 `CASCADE`。

### 删除用户后同名模式不再可用

删除用户后，该用户拥有的对象随 `CASCADE` 一并删除。下面的语句创建用户和表，再删除该用户：

```sql
CREATE USER du_sch IDENTIFIED BY DropUser_123;
CREATE TABLE du_sch.du_sch_t (id INT);
INSERT INTO du_sch.du_sch_t VALUES (1);
DROP USER du_sch CASCADE;
```

删除后，不能再按该用户模式访问原先的表。需要保留表数据时，先把数据迁到其他模式。

### CASCADE 与不带 CASCADE

用户没有业务对象时，可以直接删除。用户仍拥有表时，需要写出 `CASCADE`。

```sql
CREATE USER user_plain4 IDENTIFIED BY UserPlain_123;
DROP USER user_plain4;
```

### 删除后同名用户可以重新创建

```sql
CREATE USER user_plain4b IDENTIFIED BY UserPlain_123;
DROP USER user_plain4b;
CREATE USER user_plain4b IDENTIFIED BY UserPlain_123;
DROP USER user_plain4b;
```

### 用户仍拥有对象时使用 CASCADE

用户没有业务对象时，可以直接删除。用户仍拥有表或其他对象时，需要写出 `CASCADE`。

### 删除用户后可以重新创建同名用户

```sql
CREATE USER user_re7 IDENTIFIED BY UserRe_123;
DROP USER user_re7;
CREATE USER user_re7 IDENTIFIED BY UserRe_123;
DROP USER user_re7;
```

### 删除后同名用户不再存在

```sql
CREATE USER user_ok8c IDENTIFIED BY UserOk_123;
DROP USER user_ok8c;
```
