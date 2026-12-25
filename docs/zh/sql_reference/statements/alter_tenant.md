# ALTER TENANT

## 用途

`ALTER TENANT` 为租户增加表空间，或修改租户默认表空间。

## 前提条件

修改租户需要相应管理权限。租户和目标表空间必须已经存在。

## 语法

```
ALTER TENANT tenant_name
  { ADD TABLESPACES (tablespace_name [, ...])
  | DEFAULT TABLESPACE tablespace_name }
```

## 语义

### tenant_name

要修改的租户名。

### ADD TABLESPACES

把一个或多个表空间加入该租户可用范围。加入后，该租户可以在这些表空间中创建对象。

### DEFAULT TABLESPACE

修改该租户的默认表空间。新的默认表空间必须已经属于该租户。

## 示例

### 增加表空间并保持默认表空间

下面的语句创建租户后，把 `TEMP2` 加入可用表空间，并保持默认表空间为 `USERS`：

```sql
CREATE TENANT tenant_demo TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
ALTER TENANT tenant_demo ADD TABLESPACES (TEMP2);
ALTER TENANT tenant_demo DEFAULT TABLESPACE USERS;
DROP TENANT tenant_demo;
```

### 修改默认表空间

新的默认表空间必须已经属于该租户。下面的语句先加入 `TEMP2`，再把默认表空间改成 `TEMP2`：

```sql
CREATE TENANT tenant_demo TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
ALTER TENANT tenant_demo ADD TABLESPACES (TEMP2);
ALTER TENANT tenant_demo DEFAULT TABLESPACE TEMP2;
DROP TENANT tenant_demo;
```

## 使用限制

- 租户和目标表空间必须已经存在。
- 新的默认表空间必须已经属于该租户。
- 加入表空间后，该租户才能在这些表空间中创建对象。

### 一次加入后立即改回默认表空间

```sql
CREATE TENANT tenant_q TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
ALTER TENANT tenant_q ADD TABLESPACES (TEMP2);
ALTER TENANT tenant_q DEFAULT TABLESPACE TEMP2;
ALTER TENANT tenant_q DEFAULT TABLESPACE USERS;
DROP TENANT tenant_q;
```

改回默认表空间后，该租户后续新建对象仍使用 `USERS`。已经创建的对象不会因为这次修改自动移动。

### 加入表空间后仍可删除租户

```sql
CREATE TENANT tenant_add TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
ALTER TENANT tenant_add ADD TABLESPACES (TEMP2);
DROP TENANT tenant_add;
```

加入表空间后，该租户可以在这些表空间中创建对象。删除租户不会删除这些表空间。

### 修改后确认租户仍可删除

```sql
CREATE TENANT tenant_ok2 TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
ALTER TENANT tenant_ok2 ADD TABLESPACES (TEMP2);
DROP TENANT tenant_ok2;
```

### 为租户增加表空间

增加的表空间必须已经存在。修改完成后，可以删除该租户。删除租户不会删除表空间。

```sql
CREATE TENANT tenant_alt4 TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
ALTER TENANT tenant_alt4 ADD TABLESPACES (TEMP2);
SELECT NAME, DEFAULT_TABLESPACE, SPACE_NUM FROM ADM_TENANTS WHERE NAME = 'TENANT_ALT4';
DROP TENANT tenant_alt4;
```

### 加入的表空间必须已经存在

为租户增加表空间前，目标表空间必须已经存在。新的默认表空间必须已经属于该租户。

### 修改默认表空间前先把该表空间加入租户

```sql
CREATE TENANT tenant_df7 TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
ALTER TENANT tenant_df7 ADD TABLESPACES (TEMP2);
ALTER TENANT tenant_df7 DEFAULT TABLESPACE TEMP2;
DROP TENANT tenant_df7;
```

### 加入表空间后可以改回默认表空间

```sql
CREATE TENANT tenant_bk8 TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
ALTER TENANT tenant_bk8 ADD TABLESPACES (TEMP2);
ALTER TENANT tenant_bk8 DEFAULT TABLESPACE USERS;
DROP TENANT tenant_bk8;
```
