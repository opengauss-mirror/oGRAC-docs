# CREATE TENANT

## 用途

`CREATE TENANT` 创建租户，用于按表空间隔离资源。该语句是 oGRAC 自有能力。

## 前提条件

创建租户需要相应管理权限。语句中列出的表空间必须已经存在。

## 语法

```
CREATE TENANT tenant_name
  TABLESPACES (tablespace_name [, ...])
  [DEFAULT TABLESPACE tablespace_name]
```

## 语义

### tenant_name

租户名。名称需符合标识符规则，并且在数据库中唯一。

### TABLESPACES

指定该租户可以使用的表空间列表。至少列出一个表空间。

### DEFAULT TABLESPACE

指定该租户的默认表空间。该表空间必须出现在 `TABLESPACES` 列表中。省略时，使用列表中的默认选择规则。

### 后续修改

为租户增加表空间，或修改默认表空间，见 [ALTER TENANT](alter_tenant.md)。删除租户见 [DROP TENANT](drop_tenant.md)。

## 示例

### 创建并删除租户

下面的语句用已有表空间 `USERS` 创建租户，再删除该租户：

```sql
CREATE TENANT tenant_demo TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_demo;
```

### 创建后增加表空间

创建后如需增加可用表空间，见 [ALTER TENANT](alter_tenant.md)。下面的语句创建租户后把 `TEMP2` 加入可用范围：

```sql
CREATE TENANT tenant_demo TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
ALTER TENANT tenant_demo ADD TABLESPACES (TEMP2);
DROP TENANT tenant_demo;
```

## 使用限制

- 语句中列出的表空间必须已经存在。
- 默认表空间必须出现在 `TABLESPACES` 列表中。
- 租户名在数据库中必须唯一。

### 创建后立即删除同名租户

```sql
CREATE TENANT tenant_q TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_q;
```

创建租户不会自动创建表空间。语句中列出的表空间必须事先存在。删除租户见 [DROP TENANT](drop_tenant.md)。

### 创建后确认租户可删除

```sql
CREATE TENANT tenant_chk TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_chk;
```

创建租户不会自动创建表空间。删除租户也不会删除 `USERS` 表空间。

### 创建租户后确认可以删除

```sql
CREATE TENANT tenant_ok TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_ok;
```

### 查询租户定义

租户名、默认表空间和可用表空间个数可以从 `ADM_TENANTS` 读取。

```sql
CREATE TENANT tenant_dict TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
SELECT TENANT_ID, NAME, DEFAULT_TABLESPACE, SPACE_NUM FROM ADM_TENANTS WHERE NAME = 'TENANT_DICT';
DROP TENANT tenant_dict;
```

创建租户不会自动创建表空间。语句中列出的表空间必须事先存在。

### 默认表空间必须出现在可用列表中

`DEFAULT TABLESPACE` 指定的表空间必须出现在 `TABLESPACES` 列表中。创建租户不会自动创建表空间。

```sql
CREATE TENANT tenant_def4 TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_def4;
```

### 租户按表空间隔离资源

创建租户时列出可用表空间。默认表空间必须出现在该列表中。

### 创建租户后可以再次删除

```sql
CREATE TENANT tenant_re7 TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_re7;
```

### 创建租户后确认表空间仍可用

```sql
CREATE TENANT tenant_ok8 TABLESPACES (USERS) DEFAULT TABLESPACE USERS;
DROP TENANT tenant_ok8;
CREATE TABLE tenant_ok8_t (id INT) TABLESPACE USERS;
DROP TABLE tenant_ok8_t;
```
