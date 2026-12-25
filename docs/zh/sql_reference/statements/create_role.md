# CREATE ROLE

## 用途

`CREATE ROLE` 创建角色。角色是权限的集合，便于把一组系统权限或对象权限一次授予多个用户。

创建角色后，角色本身还不包含权限。需要先把权限授予角色，再把角色授予用户。

## 前提条件

- 执行者需要 `CREATE ROLE` 权限。
- 角色名不能与已有用户或角色重名。

## 语法

```
CREATE ROLE role_name
  [ { IDENTIFIED BY password [ENCRYPTED] | NOT IDENTIFIED } ]
```

## 语义

### role_name

角色名。角色名在数据库中必须唯一，不能与已有用户或角色重名。未加引号的名称按大写保存。

### IDENTIFIED BY password

为角色设置口令。启用该角色时需要提供口令。省略时创建不带口令的角色。明文口令长度为 8 到 64，需包含大写字母、小写字母、数字和特殊字符中的至少三类，并且不能与角色名或其倒序相同。

### ENCRYPTED

把角色口令按密文处理。写出该子句后，不再按明文口令检查长度和复杂度。该子句要求实例已打开密文口令能力。

### NOT IDENTIFIED

显式创建不带口令的角色。省略口令子句时，效果相同。

创建角色后，需要用 [GRANT](grant.md) 把权限授予角色，再把角色授予用户。角色授予后即可使用。删除角色见 [DROP ROLE](drop_role.md)。

### 事务

`CREATE ROLE` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 创建并删除角色

下面的语句创建角色后删除该角色：

```sql
CREATE ROLE role_demo;
DROP ROLE role_demo;
```

### 创建带口令的角色

```sql
CREATE ROLE role_pwd IDENTIFIED BY Role_123;
DROP ROLE role_pwd;
```

### 创建密文口令角色和不带口令角色

```sql
CREATE ROLE role_enc IDENTIFIED BY RoleEnc_123 ENCRYPTED;
DROP ROLE role_enc;
CREATE ROLE role_noid NOT IDENTIFIED;
DROP ROLE role_noid;
```

### 把角色授予用户

```sql
CREATE ROLE role_g;
CREATE USER role_u IDENTIFIED BY RoleUser_123;
GRANT CREATE SESSION TO role_u;
GRANT role_g TO role_u;
REVOKE role_g FROM role_u;
DROP USER role_u CASCADE;
DROP ROLE role_g;
```

### 查询角色和角色授予

角色可以从 `ADM_ROLES` 读取。角色授予可以从 `ADM_ROLE_PRIVS` 读取。

```sql
CREATE ROLE role_qv;
SELECT ROLE, PASSWORD_REQUIRED FROM ADM_ROLES WHERE ROLE = 'ROLE_QV';
CREATE USER role_qvu IDENTIFIED BY RoleQ_123;
GRANT role_qv TO role_qvu;
SELECT GRANTEE, GRANTED_ROLE FROM ADM_ROLE_PRIVS WHERE GRANTEE = 'ROLE_QVU';
REVOKE role_qv FROM role_qvu;
DROP USER role_qvu CASCADE;
DROP ROLE role_qv;
```

## 使用限制

- 角色名不能与已有用户或角色重名。
- 带口令角色的明文口令长度为 8 到 64，需包含大写字母、小写字母、数字和特殊字符中的至少三类。
- `ENCRYPTED` 要求实例已打开密文口令能力。
- 创建角色后，需要先把权限授予角色，再把角色授予用户。

### 把系统权限授予角色后再授予用户

```sql
CREATE ROLE role_q;
CREATE USER role_uq IDENTIFIED BY RoleUser_123;
GRANT CREATE SESSION TO role_q;
GRANT role_q TO role_uq;
REVOKE role_q FROM role_uq;
REVOKE CREATE SESSION FROM role_q;
DROP USER role_uq CASCADE;
DROP ROLE role_q;
```

### 创建角色后授予用户

```sql
CREATE ROLE role_q;
CREATE USER role_q_u IDENTIFIED BY RoleQ_123;
GRANT role_q TO role_q_u;
REVOKE role_q FROM role_q_u;
DROP USER role_q_u CASCADE;
DROP ROLE role_q;
```

角色本身不保存业务数据。用户被授予角色后，可以通过该角色使用角色上的权限。

### 角色口令和授权顺序

带口令的角色在启用时需要提供口令。不带口令的角色授予用户后即可使用。创建角色后，先把权限授予角色，再把角色授予用户。

```sql
CREATE ROLE role_ord4 IDENTIFIED BY RoleOrd_123;
GRANT CREATE SESSION TO role_ord4;
REVOKE CREATE SESSION FROM role_ord4;
DROP ROLE role_ord4;
```

### 角色是权限的集合

创建角色后，先把权限授予角色，再把角色授予用户。角色本身不保存业务数据。

### 创建角色后可以再次删除

```sql
CREATE ROLE role_re7;
DROP ROLE role_re7;
CREATE ROLE role_re7;
DROP ROLE role_re7;
```

### 创建带口令的角色后删除

```sql
CREATE ROLE role_pw8 IDENTIFIED BY RolePw_123;
DROP ROLE role_pw8;
```
