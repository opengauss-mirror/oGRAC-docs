# REVOKE

## 用途

使用 `REVOKE` 收回：

- 用户或角色上的系统权限
- 用户或角色上的角色
- 用户或角色上某个对象的对象权限
- 用户上的 `INHERIT PRIVILEGES`

`REVOKE` 只能收回先前由 `GRANT` 直接授予的权限或角色。授予语句见 [GRANT](grant.md)。

## 前提条件

收回系统权限时，执行者需拥有该权限且带 `ADMIN OPTION`，或拥有 `GRANT ANY PRIVILEGE`。

收回角色时，执行者需拥有该角色且带 `ADMIN OPTION`，或为该角色创建者，或拥有 `GRANT ANY ROLE`。

收回对象权限时，执行者需先前把该对象权限授予对方，或拥有相应的管理权限。

## 语法

```
revoke_system_privileges ::=
  REVOKE { system_privilege | role_name } [, ...]
    FROM grantee [, ...]

revoke_object_privileges ::=
  REVOKE { object_privilege | ALL [PRIVILEGES] } [, ...]
    ON [schema_name.]object_name
    FROM grantee [, ...]

revoke_directory_privilege ::=
  REVOKE READ ON DIRECTORY directory_name
    FROM grantee [, ...]

revoke_user_privilege ::=
  REVOKE INHERIT PRIVILEGES ON USER user_name
    FROM grantee [, ...]
```

## 语义

### system_privilege

要收回的系统权限。从用户收回后，该用户立即不能再使用该权限。从角色收回后，已启用该角色的用户立即不能再通过该角色使用该权限。

如果用户还通过其他角色拥有同一系统权限，收回其中一个来源后，用户仍可能通过其余来源继续使用该权限。

### role_name

要收回的角色。收回后，用户不能再启用该角色，也不能再使用仅通过该角色获得的权限。

### ON object_name

指定要收回对象权限的对象。省略 `schema_name` 时，使用当前用户模式中的对象。

### object_privilege

要收回的对象权限。收回后，被授权者立即不能再使用该权限。对象权限名与 [GRANT](grant.md) 中列出的对象权限相同。

### ALL [PRIVILEGES]

收回当前用户曾授予对方的该对象上的全部对象权限。如果没有可收回的权限，语句成功但不做任何操作。

### INHERIT PRIVILEGES

`REVOKE INHERIT PRIVILEGES ON USER user_name FROM grantee` 收回先前授予的用户继承权限。收回后，被授权者不能再在调用该用户的过程、函数或触发器时继承该用户的权限。授予见 [GRANT](grant.md)。

### grantee

被收回权限或角色的用户或角色。可以一次从多个被授权者收回。被授权者也可以写成 `PUBLIC`，收回先前授予全部用户的权限或角色。

### 收回后的行为

收回后，被授权者不再拥有对应权限。通过角色间接获得的权限不会被这条语句直接收回。已转授出去的对象权限是否级联收回，取决于授权方式。

`REVOKE` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 收回系统权限

下面的语句授予会话权限后再收回：

```sql
CREATE USER revoke_u IDENTIFIED BY RevokeUser_123;
GRANT CREATE SESSION TO revoke_u;
REVOKE CREATE SESSION FROM revoke_u;
DROP USER revoke_u CASCADE;
```

### 收回对象权限

下面的语句授予表权限后再收回：

```sql
CREATE USER revoke_u2 IDENTIFIED BY RevokeUser_123;
CREATE TABLE revoke_t (id INT);
GRANT SELECT, INSERT ON revoke_t TO revoke_u2;
REVOKE SELECT, INSERT ON revoke_t FROM revoke_u2;
DROP TABLE revoke_t;
DROP USER revoke_u2 CASCADE;
```

下面的语句一次收回表上已经授出的全部对象权限：

```sql
CREATE USER u_rvall IDENTIFIED BY RevAll_123;
CREATE TABLE t_rvall (id INT);
GRANT SELECT, INSERT ON t_rvall TO u_rvall;
REVOKE ALL ON t_rvall FROM u_rvall;
DROP TABLE t_rvall;
DROP USER u_rvall CASCADE;
```

`REVOKE ALL` 与 `REVOKE ALL PRIVILEGES` 等价。

下面的语句把表权限授予 `PUBLIC` 后再收回：

```sql
CREATE TABLE revoke_pub_t (id INT);
GRANT SELECT ON revoke_pub_t TO PUBLIC;
REVOKE SELECT ON revoke_pub_t FROM PUBLIC;
DROP TABLE revoke_pub_t;
```

下面的语句授予目录对象上的 `READ` 后再收回：

```sql
CREATE DIRECTORY revoke_dir AS '/data/tmp/dir_grant_ograc';
CREATE USER revoke_dir_u IDENTIFIED BY RevokeDir_123;
GRANT READ ON DIRECTORY revoke_dir TO revoke_dir_u;
REVOKE READ ON DIRECTORY revoke_dir FROM revoke_dir_u;
DROP USER revoke_dir_u CASCADE;
DROP DIRECTORY revoke_dir;
```

下面的语句授予用户上的 `INHERIT PRIVILEGES` 后再收回：

```sql
CREATE USER revoke_inh_a IDENTIFIED BY RevokeInh_123;
CREATE USER revoke_inh_b IDENTIFIED BY RevokeInh_123;
GRANT INHERIT PRIVILEGES ON USER revoke_inh_a TO revoke_inh_b;
REVOKE INHERIT PRIVILEGES ON USER revoke_inh_a FROM revoke_inh_b;
DROP USER revoke_inh_b CASCADE;
DROP USER revoke_inh_a CASCADE;
```

### 收回带转授选项的对象权限

收回对象所有者直接授予的权限后，被授权者不能再使用该权限。下面的语句先授予带转授选项的 `SELECT`，再收回：

```sql
CREATE USER revoke_obj IDENTIFIED BY RevokeObj_123;
CREATE TABLE revoke_opt_t (id INT);
GRANT SELECT ON revoke_opt_t TO revoke_obj WITH GRANT OPTION;
REVOKE SELECT ON revoke_opt_t FROM revoke_obj;
DROP TABLE revoke_opt_t;
DROP USER revoke_obj CASCADE;
```

### 收回角色

收回角色后，用户不能再启用该角色，也不能再使用仅通过该角色获得的权限。

```sql
CREATE USER revoke_r IDENTIFIED BY RevokeR_123;
CREATE ROLE revoke_role;
GRANT CREATE SESSION TO revoke_role;
GRANT revoke_role TO revoke_r;
REVOKE revoke_role FROM revoke_r;
REVOKE CREATE SESSION FROM revoke_role;
DROP USER revoke_r CASCADE;
DROP ROLE revoke_role;
```

先收回用户上的角色，再收回角色上的系统权限。角色删除前，确认已经不再需要该角色。

### 一次从多个用户收回对象权限

```sql
CREATE USER revoke_m1 IDENTIFIED BY RevokeM1_123;
CREATE USER revoke_m2 IDENTIFIED BY RevokeM2_123;
CREATE TABLE revoke_m_t (id INT);
GRANT SELECT ON revoke_m_t TO revoke_m1, revoke_m2;
REVOKE SELECT ON revoke_m_t FROM revoke_m1, revoke_m2;
DROP TABLE revoke_m_t;
DROP USER revoke_m1 CASCADE;
DROP USER revoke_m2 CASCADE;
```

同一条语句可以从多个被授权者收回同一组对象权限。

### 使用限制

- `REVOKE` 只能收回先前由 `GRANT` 直接授予的权限或角色。
- 通过角色间接获得的权限不会被对象权限收回语句直接收回。
- 如果用户还通过其他角色拥有同一系统权限，收回其中一个来源后，用户仍可能通过其余来源继续使用该权限。
- `REVOKE` 属于 DDL，成功后隐式提交当前事务。
