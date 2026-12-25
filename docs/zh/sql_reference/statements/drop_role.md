# DROP ROLE

## 用途

`DROP ROLE` 删除角色。删除角色后，已授予该角色的用户不再拥有该角色，也不能再使用仅通过该角色获得的权限。

用户通过其他角色或直接授权获得的权限不受影响。

## 前提条件

- 删除角色需要相应权限。
- 角色必须已经存在。

## 语法

```
DROP ROLE role_name
```

## 语义

### role_name

要删除的角色名。角色不存在时报错。

删除角色后，已授予该角色的用户不再拥有该角色。仅通过该角色获得的权限随之失效。角色本身不保存业务数据。

### 事务

`DROP ROLE` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除角色

下面的语句创建角色后删除该角色：

```sql
CREATE ROLE role_drop;
DROP ROLE role_drop;
```

### 删除已授予用户的角色

```sql
CREATE ROLE role_grant;
CREATE USER role_user IDENTIFIED BY RoleUser_123;
GRANT role_grant TO role_user;
DROP ROLE role_grant;
DROP USER role_user CASCADE;
```

### 删除已授予另一个角色的角色

```sql
CREATE ROLE role_a;
CREATE ROLE role_b;
GRANT role_a TO role_b;
DROP ROLE role_a;
DROP ROLE role_b;
```

## 使用限制

- 角色必须已经存在。
- 删除角色后，已授予该角色的用户不再拥有该角色上的权限。
- 删除角色不会删除用户。

### 收回角色后再删除

```sql
CREATE ROLE role_dropq;
CREATE USER role_dropu IDENTIFIED BY RoleUser_123;
GRANT role_dropq TO role_dropu;
REVOKE role_dropq FROM role_dropu;
DROP ROLE role_dropq;
DROP USER role_dropu CASCADE;
```

收回角色后再删除，可以先确认该角色已经不再授予任何用户。删除角色不会删除用户本身。

### 删除角色后用户仍然存在

```sql
CREATE ROLE role_keep;
CREATE USER role_keep_u IDENTIFIED BY RoleUser_123;
GRANT role_keep TO role_keep_u;
DROP ROLE role_keep;
DROP USER role_keep_u CASCADE;
```

删除角色不会删除用户。用户通过其他角色或直接授权获得的权限不受影响。

### 删除仍授予用户的角色

删除角色后，已经被授予该角色的用户仍然存在。

```sql
CREATE ROLE role_gone4;
CREATE USER role_gone4_u IDENTIFIED BY RoleGone_123;
GRANT role_gone4 TO role_gone4_u;
DROP ROLE role_gone4;
DROP USER role_gone4_u CASCADE;
```

### 删除角色不会收回用户的其他权限

用户通过直接授权或其他角色获得的权限，不会因为删除某一个角色而失效。删除角色后，该用户仍然可以登录，前提是该用户仍具备 `CREATE SESSION`。

### 删除角色不删除用户

删除角色不会删除已经被授予该角色的用户。用户通过其他角色或直接授权获得的权限不受影响。

### 删除后可以重新创建同名角色

```sql
CREATE ROLE role_re7b;
DROP ROLE role_re7b;
CREATE ROLE role_re7b;
DROP ROLE role_re7b;
```

### 删除角色后可以重新创建

```sql
CREATE ROLE role_ok8;
DROP ROLE role_ok8;
```
