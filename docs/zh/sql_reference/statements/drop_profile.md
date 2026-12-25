# DROP PROFILE

## 用途

`DROP PROFILE` 删除概要文件。

## 前提条件

删除概要文件需要相应管理权限。概要文件必须已经存在。

## 语法

```
DROP PROFILE profile_name [CASCADE]
```

## 语义

### profile_name

要删除的概要文件名。仍被用户引用的概要文件不能直接删除。需要先把这些用户改到其他概要文件，或删除这些用户，或写出 `CASCADE`。

不能删除默认概要文件。删除概要文件不会删除用户。

### CASCADE

仍有用户引用该概要文件时，使用 `CASCADE` 删除。删除后，这些用户仍然保留。

### 事务

`DROP PROFILE` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除概要文件

下面的语句创建概要文件后删除：

```sql
CREATE PROFILE prof_drop LIMIT PASSWORD_MIN_LEN 8;
DROP PROFILE prof_drop;
```

### 仍被用户引用时不能删除

下面的语句把用户改到默认概要文件后再删除自定义概要文件：

```sql
CREATE PROFILE prof_used LIMIT PASSWORD_MIN_LEN 8;
CREATE USER prof_user IDENTIFIED BY ProfUser_123 PROFILE prof_used;
ALTER USER prof_user PROFILE DEFAULT;
DROP PROFILE prof_used;
DROP USER prof_user CASCADE;
```

## 使用限制

- 不能删除默认概要文件。
- 仍被用户引用的概要文件不能删除。
- 删除概要文件不会删除用户。

### 删除未被引用的概要文件

```sql
CREATE PROFILE prof_dropq LIMIT PASSWORD_MIN_LEN 8;
DROP PROFILE prof_dropq;
```

删除概要文件前，先确认没有用户仍引用该概要文件。仍被引用时，先把这些用户改到其他概要文件。

### 删除后可以重新创建同名概要文件

```sql
CREATE PROFILE prof_re LIMIT PASSWORD_MIN_LEN 8;
DROP PROFILE prof_re;
CREATE PROFILE prof_re LIMIT PASSWORD_MIN_LEN 10;
DROP PROFILE prof_re;
```

删除后，同名概要文件可以重新创建。重新创建时可以指定不同的限制项。

### 删除后确认概要文件已不存在

```sql
CREATE PROFILE prof_gone LIMIT PASSWORD_MIN_LEN 8;
DROP PROFILE prof_gone;
```

删除后，同名概要文件可以重新创建。仍被用户引用时，需要先改用户的概要文件。

### 重新创建时可以指定不同限制

```sql
CREATE PROFILE prof_gone4 LIMIT PASSWORD_MIN_LEN 8;
DROP PROFILE prof_gone4;
CREATE PROFILE prof_gone4 LIMIT PASSWORD_MIN_LEN 10;
DROP PROFILE prof_gone4;
```

删除概要文件不会删除用户。仍被用户引用时，需要先改这些用户的概要文件。

默认概要文件不能删除。删除前，先确认目标概要文件不是默认概要文件。

### 仍被引用的概要文件不能删除

删除概要文件前，先把引用该概要文件的用户改到其他概要文件。默认概要文件不能删除。

### 删除后可以重新创建并指定新限制

```sql
CREATE PROFILE prof_re7 LIMIT PASSWORD_MIN_LEN 8;
DROP PROFILE prof_re7;
CREATE PROFILE prof_re7 LIMIT PASSWORD_MIN_LEN 10;
DROP PROFILE prof_re7;
```

### 删除概要文件前确认没有用户引用

```sql
CREATE PROFILE prof_ok8 LIMIT PASSWORD_MIN_LEN 8;
DROP PROFILE prof_ok8;
```

### 仍被用户引用时使用 CASCADE

```sql
CREATE PROFILE prof_cas LIMIT FAILED_LOGIN_ATTEMPTS 3;
CREATE USER prof_cas_u IDENTIFIED BY Prof_cas_123 PROFILE prof_cas;
DROP PROFILE prof_cas CASCADE;
DROP USER prof_cas_u CASCADE;
```
