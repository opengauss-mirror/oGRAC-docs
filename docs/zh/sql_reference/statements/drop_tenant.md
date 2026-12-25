# DROP TENANT

## 用途

`DROP TENANT` 删除租户。

删除租户不会自动删除该租户曾经使用的表空间。表空间中的对象需要另行检查。

## 前提条件

- 删除租户需要相应管理权限。
- 确认租户无业务依赖后再删除。
- 租户必须已经存在。

## 语法

```
DROP TENANT [IF EXISTS] tenant_name [CASCADE]
```

## 语义

### IF EXISTS

租户不存在时不报错。省略时，租户不存在会报错。

### tenant_name

要删除的租户名。省略 `IF EXISTS` 时，租户不存在会报错。

### CASCADE

级联删除租户及其相关对象。

删除租户不会自动删除该租户曾经使用的表空间。表空间中的对象需要另行检查。修改租户见 [ALTER TENANT](alter_tenant.md)。

### 事务

`DROP TENANT` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除租户

下面的语句创建租户后删除该租户。删除租户不会删除 `USERS` 表空间：

```sql
CREATE TENANT tenant_demo TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_demo;
```

### 租户不存在时不报错

```sql
DROP TENANT IF EXISTS tenant_missing;
```

### 级联删除租户

```sql
CREATE TENANT tenant_casc TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_casc CASCADE;
```

### 修改后再删除

租户增加表空间后仍可删除。删除租户不会删除 `USERS` 或 `TEMP2`：

```sql
CREATE TENANT tenant_demo TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
ALTER TENANT tenant_demo ADD TABLESPACES (TEMP2);
DROP TENANT tenant_demo;
```

## 使用限制

- 租户必须已经存在。
- 删除租户不会删除表空间。
- 仍有用户属于该租户时，需要先处理这些用户。

### 创建租户后立即删除

```sql
CREATE TENANT tenant_dropq TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_dropq;
```

删除租户后，`USERS` 表空间仍然保留。需要继续使用该表空间时，不必重新创建。

### 删除后可以重新创建同名租户

```sql
CREATE TENANT tenant_re TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_re;
CREATE TENANT tenant_re TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_re;
```

删除租户后，`USERS` 表空间仍然保留。需要再次使用同一租户名时，可以重新创建。

### 删除租户后表空间仍然保留

```sql
CREATE TENANT tenant_keep TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_keep;
```

删除租户不会删除 `USERS` 表空间。需要再次使用同一租户名时，可以重新创建。

### 删除租户不会删除表空间

```sql
CREATE TENANT tenant_gone4 TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_gone4;
```

### 删除租户后表空间仍可供其他租户使用

```sql
CREATE TENANT tenant_gone4b TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_gone4b;
CREATE TENANT tenant_gone4b TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_gone4b;
```

删除租户不会删除 `USERS` 表空间。仍有用户属于该租户时，需要先处理这些用户。

### 删除租户不删除表空间

删除租户后，该租户使用过的表空间仍然保留。

### 删除后表空间仍可继续使用

```sql
CREATE TENANT tenant_n7 TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_n7;
CREATE TABLE tenant_n7_t (id INT) TABLESPACE USERS;
DROP TABLE tenant_n7_t;
```

### 删除租户后可以重新创建

```sql
CREATE TENANT tenant_dp8 TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_dp8;
```
