# DROP TENANT

## 功能描述

`DROP TENANT` 语句用于删除数据库中的租户。租户下有用户时，需指定 `CASCADE` 才能一并删除这些用户。

## 注意事项

- 权限要求：执行 `DROP TENANT` 语句的用户需具备 DROP TENANT 系统权限。
- 租户下有用户时，省略 `CASCADE` 时报错 `OG-01395`（租户正在使用，无法删除）。
- 执行 `DROP TENANT ... CASCADE` 时，遇到仍有登录会话的用户时报错 `OG-00807`（用户已登录，当前无法删除该用户）。该用户的所有会话断开后可重试。
- `IF EXISTS`：租户不存在时不报错。

## 语法格式

```sql
DROP TENANT [IF EXISTS] tenant_name [CASCADE];
```

## 参数说明

- **IF EXISTS**: 可选参数。租户不存在时不报错。

- **tenant_name**: 要删除的租户名称。

- **CASCADE**: 可选参数，指定级联删除。

## 示例

先创建表空间和租户，再删除租户：

```sql
-- 创建用户表空间
CREATE TABLESPACE bison_ddl_ts1
    DATAFILE '/home/ogracdba/data/bison_ddl_ts1.dbf' SIZE 100M;

-- 创建租户
CREATE TENANT bison_ddl_tenant
    TABLESPACES (bison_ddl_ts1)
    DEFAULT TABLESPACE bison_ddl_ts1;

-- 删除租户及其下的所有用户
DROP TENANT IF EXISTS bison_ddl_tenant CASCADE;
```
