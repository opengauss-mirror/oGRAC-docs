# GRANT

## 用途

使用 `GRANT` 授予：

- 系统权限给用户或角色
- 角色给用户或角色
- 某个对象上的对象权限给用户或角色
- 用户上的 `INHERIT PRIVILEGES` 给用户或角色

系统权限按所操作的数据库对象分组。对象权限按对象类型分组。收回已授予的权限或角色时，使用 [REVOKE](revoke.md)。

## 前提条件

授予系统权限时，执行者需拥有该权限且带 `WITH ADMIN OPTION`，或拥有 `GRANT ANY PRIVILEGE`。

授予角色时，执行者需拥有该角色且带 `WITH ADMIN OPTION`，或拥有 `GRANT ANY ROLE`，或为该角色创建者。

授予对象权限时，执行者需拥有该对象，或已被授予该对象权限且带 `WITH GRANT OPTION`，或拥有相应的管理权限。对象所有者默认可授予自己对象上的权限。

## 语法

```
grant_system_privileges ::=
  GRANT { system_privilege | role_name | ALL [PRIVILEGES] } [, ...]
    TO grantee [, ...]
    [ WITH ADMIN OPTION ]

grant_object_privileges ::=
  GRANT { object_privilege | ALL [PRIVILEGES] } [, ...]
    ON [schema_name.]object_name
    TO grantee [, ...]
    [ WITH GRANT OPTION ]

grant_directory_privilege ::=
  GRANT READ ON DIRECTORY directory_name
    TO grantee [, ...]
    [ WITH GRANT OPTION ]

grant_user_privilege ::=
  GRANT INHERIT PRIVILEGES ON USER user_name
    TO grantee [, ...]
```

## 语义

### system_privilege

要授予的系统权限名。只授予本数据库实际支持的权限名。可授予的系统权限如下：

| 分组 | 权限 |
| --- | --- |
| 会话 | `CREATE SESSION`、`ALTER SESSION` |
| 表 | `CREATE TABLE`、`CREATE ANY TABLE`、`ALTER ANY TABLE`、`DROP ANY TABLE`、`SELECT ANY TABLE`、`READ ANY TABLE`、`INSERT ANY TABLE`、`UPDATE ANY TABLE`、`DELETE ANY TABLE`、`LOCK ANY TABLE`、`FLASHBACK ANY TABLE`、`COMMENT ANY TABLE` |
| 索引 | `CREATE ANY INDEX`、`ALTER ANY INDEX`、`DROP ANY INDEX` |
| 视图 | `CREATE VIEW`、`CREATE ANY VIEW`、`DROP ANY VIEW`、`UNDER ANY VIEW` |
| 物化视图 | `CREATE MATERIALIZED VIEW`、`CREATE ANY MATERIALIZED VIEW`、`ALTER ANY MATERIALIZED VIEW`、`DROP ANY MATERIALIZED VIEW` |
| 数据库链接 | `CREATE DATABASE LINK`、`ALTER DATABASE LINK`、`DROP DATABASE LINK` |
| 序列 | `CREATE SEQUENCE`、`CREATE ANY SEQUENCE`、`ALTER ANY SEQUENCE`、`DROP ANY SEQUENCE`、`SELECT ANY SEQUENCE` |
| 同义词 | `CREATE SYNONYM`、`CREATE ANY SYNONYM`、`CREATE PUBLIC SYNONYM`、`DROP ANY SYNONYM`、`DROP PUBLIC SYNONYM` |
| 过程、函数、包 | `CREATE PROCEDURE`、`CREATE ANY PROCEDURE`、`ALTER ANY PROCEDURE`、`DROP ANY PROCEDURE`、`EXECUTE ANY PROCEDURE` |
| 触发器 | `CREATE TRIGGER`、`CREATE ANY TRIGGER`、`ALTER ANY TRIGGER`、`DROP ANY TRIGGER` |
| 类型 | `CREATE TYPE`、`CREATE ANY TYPE`、`DROP ANY TYPE`、`EXECUTE ANY TYPE` |
| 目录 | `CREATE ANY DIRECTORY`、`DROP ANY DIRECTORY` |
| 库 | `CREATE LIBRARY`、`CREATE ANY LIBRARY`、`DROP ANY LIBRARY`、`EXECUTE ANY LIBRARY` |
| 用户、角色、概要文件 | `CREATE USER`、`ALTER USER`、`DROP USER`、`CREATE ROLE`、`ALTER ANY ROLE`、`DROP ANY ROLE`、`CREATE PROFILE`、`ALTER PROFILE`、`DROP PROFILE` |
| 表空间 | `CREATE TABLESPACE`、`ALTER TABLESPACE`、`DROP TABLESPACE`、`MANAGE TABLESPACE`、`UNLIMITED TABLESPACE`、`USE ANY TABLESPACE` |
| 数据库 | `ALTER DATABASE`、`CREATE DATABASE`、`CREATE CTRLFILE`、`ALTER SYSTEM` |
| 授权 | `GRANT ANY PRIVILEGE`、`GRANT ANY ROLE`、`GRANT ANY OBJECT PRIVILEGE` |
| 审计与安全 | `SELECT ANY DICTIONARY`、`ANALYZE ANY`、`EXEMPT ACCESS POLICY`、`EXEMPT REDACTION POLICY`、`INHERIT ANY PRIVILEGES`、`FORCE ANY TRANSACTION`、`PURGE DBA_RECYCLEBIN` |
| 管理角色 | `SYSDBA`、`SYSOPER`、`SYSBACKUP` |
| 租户、节点 | `CREATE TENANT`、`ALTER TENANT`、`DROP TENANT`、`CREATE NODE`、`ALTER NODE`、`DROP NODE` |
| 其他 | `CREATE DISTRIBUTE RULE`、`CREATE ANY DISTRIBUTE RULE`、`DROP ANY DISTRIBUTE RULE`、`CREATE ANY SQL MAP`、`DROP ANY SQL MAP`、`FLASHBACK ARCHIVE ADMINISTER`、`GLOBAL QUERY REWRITE`、`ON COMMIT REFRESH` |

在自己的模式中创建索引，需要目标表上的 `INDEX` 对象权限。在其他用户的表上创建索引，需要 `CREATE ANY INDEX`。创建目录对象需要 `CREATE ANY DIRECTORY`。

授予用户后，该用户可以立即使用该权限。授予角色后，已启用该角色的用户可以使用该权限。系统权限通过角色授予时，用户必须先被授予该角色。

高危权限如 `CREATE ANY TABLE`、`DROP ANY TABLE`、`SELECT ANY TABLE`、`CREATE ANY INDEX`、`GRANT ANY PRIVILEGE` 应谨慎授予。

### ALL [PRIVILEGES]

授予系统权限时，`ALL [PRIVILEGES]` 表示授予当前用户可授出的全部系统权限。授予对象权限时，表示授予当前用户对该对象可授出的全部对象权限。

`ALL` 和 `ALL PRIVILEGES` 等价。对象权限中的 `ALL` 只覆盖当前用户对该对象实际可授出的权限，不会超出对象所有者或转授者已经拥有的范围。收回时也可以写 `REVOKE ALL`。


下面的语句把表上的全部可授出对象权限授予用户，再收回：

```sql
CREATE USER g_all2 IDENTIFIED BY GrantAll_123;
CREATE TABLE g_all2_t (id INT);
GRANT ALL PRIVILEGES ON g_all2_t TO g_all2;
REVOKE ALL PRIVILEGES ON g_all2_t FROM g_all2;
DROP TABLE g_all2_t;
DROP USER g_all2 CASCADE;
```

### role_name

要授予的角色名。角色需先用 [CREATE ROLE](create_role.md) 创建。角色可以授予用户，也可以授予另一个角色。

角色名按对象命名规则解析。未加引号的角色名按大写保存。用户被授予角色后，可以通过该角色使用角色上的系统权限。收回角色见 [REVOKE](revoke.md)。


下面的语句把角色授予用户，再收回：

```sql
CREATE ROLE g_role2;
CREATE USER g_role2_u IDENTIFIED BY GrantRole_123;
GRANT g_role2 TO g_role2_u;
REVOKE g_role2 FROM g_role2_u;
DROP USER g_role2_u CASCADE;
DROP ROLE g_role2;
```

### ON object_name

指定对象权限作用的对象。省略 `schema_name` 时，使用当前用户模式中的对象。对象必须已经存在。

对象可以是表、视图、序列、过程、函数、包或目录。对象不存在时，授权失败。向其他用户模式中的对象授权时，写出 `schema_name.object_name`。


下面的语句对当前模式中的表授予 `SELECT`：

```sql
CREATE USER g_on2 IDENTIFIED BY GrantOn_123;
CREATE TABLE g_on2_t (id INT);
GRANT SELECT ON g_on2_t TO g_on2;
REVOKE SELECT ON g_on2_t FROM g_on2;
DROP TABLE g_on2_t;
DROP USER g_on2 CASCADE;
```

### object_privilege

要授予的对象权限如下：

- 表：`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`ALTER`、`INDEX`、`REFERENCES`、`READ`
- 视图：`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`READ`、`REFERENCES`
- 序列：`SELECT`、`ALTER`
- 过程、函数、包：`EXECUTE`
- 目录：`READ`
- `ALL [PRIVILEGES]`：授予当前用户对该对象可授出的全部对象权限

同一条语句中，同一权限不能出现两次。`SELECT` 允许查询表或视图，也允许读取序列的 `NEXTVAL` 和 `CURRVAL`。`INSERT`、`UPDATE`、`DELETE` 允许修改表数据。`ALTER` 允许修改表结构或序列。`INDEX` 允许在表上创建索引。`REFERENCES` 允许其他表引用该表建立外键。`EXECUTE` 允许调用过程、函数或包。目录对象上的 `READ` 允许读取该目录中的文件。授予目录权限时写出 `ON DIRECTORY`。

### INHERIT PRIVILEGES

`GRANT INHERIT PRIVILEGES ON USER user_name TO grantee` 允许被授权者在调用该用户的过程、函数或触发器时继承该用户的权限。调用 `AUTHID CURRENT_USER` 过程时需要该权限。省略该授权时，调用可能因缺少继承权限而失败。

新建用户时，如果实例参数 `AUTO_INHERIT_USER` 为 `ON`，数据库会自动把该用户的 `INHERIT PRIVILEGES` 授予 `PUBLIC`。该授权不能带 `WITH GRANT OPTION`。收回见 [REVOKE](revoke.md)。

`READ` 允许读取表或视图，但不授予修改权限。`SELECT ANY TABLE` 允许查询任何表，`READ ANY TABLE` 允许读取任何表。对象所有者始终可以把自己对象上的权限授予其他用户。

一次可以把同一组对象权限授予多个用户或角色。收回权限见 [REVOKE](revoke.md)。

### grantee

被授权的用户或角色。用户需已存在。创建用户见 [CREATE USER](create_user.md)。可以一次授予多个被授权者。

被授权者也可以写成 `PUBLIC`，表示把权限授予全部用户。

被授权者不存在时，授权失败。同一条语句可以把同一组权限授予多个用户或角色。用户和角色都可以作为被授权者。


下面的语句一次把 `SELECT` 授予两个用户：

```sql
CREATE USER g_gr2a IDENTIFIED BY GrantGr_123;
CREATE USER g_gr2b IDENTIFIED BY GrantGr_123;
CREATE TABLE g_gr2_t (id INT);
GRANT SELECT ON g_gr2_t TO g_gr2a, g_gr2b;
REVOKE SELECT ON g_gr2_t FROM g_gr2a, g_gr2b;
DROP TABLE g_gr2_t;
DROP USER g_gr2a CASCADE;
DROP USER g_gr2b CASCADE;
```

### WITH ADMIN OPTION

允许被授权者继续授予该系统权限或角色，也可以收回该系统权限或角色。

带 `WITH ADMIN OPTION` 的系统权限被收回后，该用户不能再转授该权限。该用户此前转授出去的同一系统权限，不会因为这次收回而自动从其他用户上消失。需要继续清理时，再对那些用户执行 `REVOKE`。

`WITH ADMIN OPTION` 只用于系统权限和角色，不用于对象权限。对象权限的转授使用 `WITH GRANT OPTION`。


下面的语句带 `WITH ADMIN OPTION` 授予系统权限，再收回：

```sql
CREATE USER g_adm2 IDENTIFIED BY GrantAdm_123;
GRANT CREATE SESSION TO g_adm2 WITH ADMIN OPTION;
REVOKE CREATE SESSION FROM g_adm2;
DROP USER g_adm2 CASCADE;
```

### WITH GRANT OPTION

允许被授权者继续授予该对象权限。

收回对象所有者直接授予的对象权限后，被授权者不能再使用该权限。该用户此前转授出去的同一对象权限是否一并失效，取决于授权链。清理转授关系时，先收回末端用户的权限，再收回中间用户的权限。

`WITH GRANT OPTION` 只用于对象权限。被授权者转授时，写出对象所属模式和对象名。


下面的语句带 `WITH GRANT OPTION` 授予对象权限，再收回：

```sql
CREATE USER g_go2 IDENTIFIED BY GrantGo_123;
CREATE TABLE g_go2_t (id INT);
GRANT SELECT ON g_go2_t TO g_go2 WITH GRANT OPTION;
REVOKE SELECT ON g_go2_t FROM g_go2;
DROP TABLE g_go2_t;
DROP USER g_go2 CASCADE;
```

### 授权范围

用户或角色未被授予 `SYS` 用户对象权限时，不能把这些对象权限再授出。单个用户可被授予的对象权限数量上限为 `2048 * 2048`。

`GRANT` 属于 DDL，成功后隐式提交当前事务。

授权成功后，被授权者可以立即使用相应权限。通过角色获得的系统权限，需要用户先被授予该角色。


下面的语句授权后立即收回，确认授权和收回都可以执行：

```sql
CREATE USER g_sc2 IDENTIFIED BY GrantSc_123;
GRANT CREATE SESSION TO g_sc2;
REVOKE CREATE SESSION FROM g_sc2;
DROP USER g_sc2 CASCADE;
```

### 使用限制

- 同一条语句中，同一权限不能出现两次。
- 被授权的用户或角色必须已经存在。
- 对象权限作用的对象必须已经存在。
- 授予系统权限时，执行者需拥有该权限且带 `WITH ADMIN OPTION`，或拥有 `GRANT ANY PRIVILEGE`。
- 授予对象权限时，执行者需拥有该对象，或已被授予该对象权限且带 `WITH GRANT OPTION`。
- 用户未被授予 `CREATE SESSION` 时，即使已经创建，也不能登录。
- 单个用户可被授予的对象权限数量上限为 `2048 * 2048`。

## 示例

### 授予系统权限给用户

下面的语句创建用户并授予 `CREATE SESSION`：

```sql
CREATE USER grant_u IDENTIFIED BY GrantUser_123;
GRANT CREATE SESSION TO grant_u;
REVOKE CREATE SESSION FROM grant_u;
DROP USER grant_u CASCADE;
```

### 查询已授予的权限

系统权限可以从 `ADM_SYS_PRIVS` 读取。对象权限可以从 `ADM_TAB_PRIVS` 读取。角色授予可以从 `ADM_ROLE_PRIVS` 读取。

```sql
CREATE USER grant_qv IDENTIFIED BY GrantQ_123;
GRANT CREATE SESSION TO grant_qv;
SELECT GRANTEE, PRIVILEGE, ADMIN_OPTION FROM ADM_SYS_PRIVS WHERE GRANTEE = 'GRANT_QV';
REVOKE CREATE SESSION FROM grant_qv;
DROP USER grant_qv CASCADE;

CREATE TABLE g_qv_t (id INT);
CREATE USER g_qv_u IDENTIFIED BY GrantQ_123;
GRANT SELECT ON g_qv_t TO g_qv_u;
SELECT GRANTEE, OBJECT_NAME, PRIVILEGE FROM ADM_TAB_PRIVS WHERE GRANTEE = 'G_QV_U';
REVOKE SELECT ON g_qv_t FROM g_qv_u;
DROP USER g_qv_u CASCADE;
DROP TABLE g_qv_t;
```

### 授予对象权限

下面的语句把表上的 `SELECT`、`INSERT` 授予用户：

```sql
CREATE USER grant_u3 IDENTIFIED BY GrantUser_123;
CREATE TABLE grant_t (id INT);
GRANT SELECT, INSERT ON grant_t TO grant_u3;
REVOKE SELECT, INSERT ON grant_t FROM grant_u3;
DROP TABLE grant_t;
DROP USER grant_u3 CASCADE;
```

### 一次授予多个用户

```sql
CREATE USER g_m1 IDENTIFIED BY GrantM1_123;
CREATE USER g_m2 IDENTIFIED BY GrantM2_123;
CREATE TABLE g_m_t (id INT);
GRANT SELECT, INSERT ON g_m_t TO g_m1, g_m2;
REVOKE SELECT, INSERT ON g_m_t FROM g_m1, g_m2;
DROP TABLE g_m_t;
DROP USER g_m1 CASCADE;
DROP USER g_m2 CASCADE;
```

### 授予角色

下面的语句创建角色并授予用户：

```sql
CREATE ROLE grant_r;
CREATE USER grant_u4 IDENTIFIED BY GrantUser_123;
GRANT grant_r TO grant_u4;
REVOKE grant_r FROM grant_u4;
DROP USER grant_u4 CASCADE;
DROP ROLE grant_r;
```

### 带转授选项授予系统权限

`WITH ADMIN OPTION` 允许被授权者继续授予或收回该系统权限。下面的语句先把 `CREATE SESSION` 授予 `grant_admin`，再由该用户把同一权限授予 `grant_u5`：

```sql
CREATE USER grant_admin IDENTIFIED BY GrantAdm_123;
CREATE USER grant_u5 IDENTIFIED BY GrantU5_123;
GRANT CREATE SESSION TO grant_admin WITH ADMIN OPTION;
```

以 `grant_admin` 登录后执行：

```sql
GRANT CREATE SESSION TO grant_u5;
```

清理时收回权限并删除用户：

```sql
REVOKE CREATE SESSION FROM grant_u5;
REVOKE CREATE SESSION FROM grant_admin;
DROP USER grant_u5 CASCADE;
DROP USER grant_admin CASCADE;
```

### 带转授选项授予对象权限

`WITH GRANT OPTION` 允许被授权者继续授予该对象权限。下面的语句先把表上的 `SELECT` 授予 `grant_obj`，再由该用户把同一权限授予 `grant_u6`：

```sql
CREATE USER grant_obj IDENTIFIED BY GrantObj_123;
CREATE USER grant_u6 IDENTIFIED BY GrantU6_123;
GRANT CREATE SESSION TO grant_obj;
GRANT CREATE SESSION TO grant_u6;
CREATE TABLE grant_opt_t (id INT);
INSERT INTO grant_opt_t VALUES (1);
GRANT SELECT ON grant_opt_t TO grant_obj WITH GRANT OPTION;
```

以 `grant_obj` 登录后执行：

```sql
GRANT SELECT ON SYS.grant_opt_t TO grant_u6;
```

以 `grant_u6` 登录后可以查询该表：

```sql
SELECT id FROM SYS.grant_opt_t;
```

清理时收回权限并删除对象：

```sql
REVOKE SELECT ON grant_opt_t FROM grant_u6;
REVOKE SELECT ON grant_opt_t FROM grant_obj;
DROP TABLE grant_opt_t;
DROP USER grant_u6 CASCADE;
DROP USER grant_obj CASCADE;
```

### 授予对象上的全部权限

`ALL` 授予当前用户对该对象可授出的全部对象权限：

```sql
CREATE USER g_all IDENTIFIED BY GrantAll_123;
CREATE TABLE g_all_t (id INT);
GRANT ALL ON g_all_t TO g_all;
REVOKE ALL ON g_all_t FROM g_all;
DROP TABLE g_all_t;
DROP USER g_all CASCADE;
```

### 把角色授予另一个角色

```sql
CREATE ROLE g_role_a;
CREATE ROLE g_role_b;
GRANT g_role_a TO g_role_b;
REVOKE g_role_a FROM g_role_b;
DROP ROLE g_role_b;
DROP ROLE g_role_a;
```

角色可以授予另一个角色。收回后，被授权角色不再包含该角色。

### 授予过程执行权限

```sql
CREATE USER g_exec IDENTIFIED BY GrantExec_123;
CREATE OR REPLACE PROCEDURE g_exec_p AS BEGIN NULL; END;
/
GRANT EXECUTE ON g_exec_p TO g_exec;
REVOKE EXECUTE ON g_exec_p FROM g_exec;
DROP PROCEDURE g_exec_p;
DROP USER g_exec CASCADE;
```

`EXECUTE` 允许被授权者调用该过程。

### 授予序列查询和修改权限

```sql
CREATE USER g_seq_u IDENTIFIED BY GrantSeq_123;
CREATE SEQUENCE g_seqdoc;
GRANT SELECT ON g_seqdoc TO g_seq_u;
GRANT ALTER ON g_seqdoc TO g_seq_u;
REVOKE SELECT, ALTER ON g_seqdoc FROM g_seq_u;
DROP SEQUENCE g_seqdoc;
DROP USER g_seq_u CASCADE;
```

`SELECT` 允许被授权者读取该序列的 `NEXTVAL` 和 `CURRVAL`。`ALTER` 允许被授权者修改该序列。

### 授予视图查询权限

```sql
CREATE USER g_view IDENTIFIED BY GrantView_123;
CREATE TABLE g_view_t (id INT);
CREATE VIEW g_view_v AS SELECT id FROM g_view_t;
GRANT SELECT ON g_view_v TO g_view;
REVOKE SELECT ON g_view_v FROM g_view;
DROP VIEW g_view_v;
DROP TABLE g_view_t;
DROP USER g_view CASCADE;
```

视图上的 `SELECT` 允许被授权者查询该视图。

### 把带系统权限的角色授予用户

```sql
CREATE ROLE g_role_u;
CREATE USER g_role_user IDENTIFIED BY GrantRole_123;
GRANT CREATE SESSION TO g_role_u;
GRANT g_role_u TO g_role_user;
REVOKE g_role_u FROM g_role_user;
REVOKE CREATE SESSION FROM g_role_u;
DROP USER g_role_user CASCADE;
DROP ROLE g_role_u;
```

用户被授予角色后，可以通过该角色使用角色上的系统权限。

### 使用 WITH GRANT OPTION 转授对象权限

```sql
CREATE USER g_go1 IDENTIFIED BY GrantGo_123;
CREATE USER g_go2 IDENTIFIED BY GrantGo_123;
CREATE TABLE g_go_t (id INT);
GRANT SELECT ON g_go_t TO g_go1 WITH GRANT OPTION;
REVOKE SELECT ON g_go_t FROM g_go1;
DROP TABLE g_go_t;
DROP USER g_go1 CASCADE;
DROP USER g_go2 CASCADE;
```

`WITH GRANT OPTION` 允许被授权者把同一对象权限再授予其他用户。收回该权限后，转授出去的权限一并失效。

### 各类对象权限的作用

表上的对象权限按操作分开授予：

- `SELECT`：查询表或视图。
- `INSERT`：插入行。
- `UPDATE`：更新行。
- `DELETE`：删除行。
- `ALTER`：修改表结构。
- `INDEX`：在表上创建索引。
- `REFERENCES`：允许其他表引用该表建立外键。
- `READ`：读取表或视图，不授予修改权限。

下面的语句把这些对象权限一次授予用户，再收回：

```sql
CREATE USER g_priv IDENTIFIED BY GrantPriv_123;
CREATE TABLE g_priv_t (id INT, name VARCHAR2(20));
GRANT SELECT, INSERT, UPDATE, DELETE, ALTER, INDEX, REFERENCES, READ ON g_priv_t TO g_priv;
REVOKE SELECT, INSERT, UPDATE, DELETE, ALTER, INDEX, REFERENCES, READ ON g_priv_t FROM g_priv;
DROP TABLE g_priv_t;
DROP USER g_priv CASCADE;
```

同一条语句可以授予多项对象权限。收回时按同样的权限名收回。

下面的语句把表上的 `SELECT` 授予 `PUBLIC`，再收回：

```sql
CREATE TABLE g_pub_t (id INT);
INSERT INTO g_pub_t VALUES (1);
GRANT SELECT ON g_pub_t TO PUBLIC;
REVOKE SELECT ON g_pub_t FROM PUBLIC;
DROP TABLE g_pub_t;
```

下面的语句把角色授予 `PUBLIC`，再收回：

```sql
CREATE ROLE g_pub_r NOT IDENTIFIED;
GRANT g_pub_r TO PUBLIC;
REVOKE g_pub_r FROM PUBLIC;
DROP ROLE g_pub_r;
```

下面的语句把目录对象上的 `READ` 授予用户，再收回：

```sql
CREATE DIRECTORY g_dir AS '/data/tmp/dir_grant_ograc';
CREATE USER g_dir_u IDENTIFIED BY GrantDir_123;
GRANT READ ON DIRECTORY g_dir TO g_dir_u;
REVOKE READ ON DIRECTORY g_dir FROM g_dir_u;
DROP USER g_dir_u CASCADE;
DROP DIRECTORY g_dir;
```

下面的语句把用户上的 `INHERIT PRIVILEGES` 授予另一个用户，再收回：

```sql
CREATE USER g_inh_a IDENTIFIED BY GrantInh_123;
CREATE USER g_inh_b IDENTIFIED BY GrantInh_123;
GRANT INHERIT PRIVILEGES ON USER g_inh_a TO g_inh_b;
REVOKE INHERIT PRIVILEGES ON USER g_inh_a FROM g_inh_b;
DROP USER g_inh_b CASCADE;
DROP USER g_inh_a CASCADE;
```

### 授予后立即使用权限

用户被授予 `CREATE SESSION` 后才能登录。被授予表上的 `SELECT` 后才能查询该表。下面的语句创建用户并授予登录权限：

```sql
CREATE USER g_login IDENTIFIED BY GrantLogin_123;
GRANT CREATE SESSION TO g_login;
REVOKE CREATE SESSION FROM g_login;
DROP USER g_login CASCADE;
```

没有 `CREATE SESSION` 时，用户即使已经创建，也不能建立会话。

### 授予查询权限后收回

```sql
CREATE USER g_sel4 IDENTIFIED BY GrantSel_123;
CREATE TABLE g_sel4_t (id INT);
GRANT SELECT ON g_sel4_t TO g_sel4;
REVOKE SELECT ON g_sel4_t FROM g_sel4;
DROP TABLE g_sel4_t;
DROP USER g_sel4 CASCADE;
```

对象权限授予后，被授权者可以按该权限访问对象。收回后，该权限不再可用。

### 先把权限授予角色，再把角色授予用户

```sql
CREATE USER g_role4 IDENTIFIED BY GrantRole_123;
CREATE ROLE g_role4_r;
GRANT CREATE SESSION TO g_role4_r;
GRANT g_role4_r TO g_role4;
REVOKE g_role4_r FROM g_role4;
REVOKE CREATE SESSION FROM g_role4_r;
DROP ROLE g_role4_r;
DROP USER g_role4 CASCADE;
```

角色本身不保存业务数据。用户被授予角色后，可以通过该角色使用角色上的权限。

### 一次授予插入和更新权限

```sql
CREATE USER g_iu6 IDENTIFIED BY GrantIu_123;
CREATE TABLE g_iu6_t (id INT, name VARCHAR2(20));
GRANT INSERT, UPDATE ON g_iu6_t TO g_iu6;
REVOKE INSERT, UPDATE ON g_iu6_t FROM g_iu6;
DROP TABLE g_iu6_t;
DROP USER g_iu6 CASCADE;
```

### 授予删除权限后收回

```sql
CREATE USER g_del7 IDENTIFIED BY GrantDel_123;
CREATE TABLE g_del7_t (id INT);
GRANT DELETE ON g_del7_t TO g_del7;
REVOKE DELETE ON g_del7_t FROM g_del7;
DROP TABLE g_del7_t;
DROP USER g_del7 CASCADE;
```

### 授予建表权限后收回

```sql
CREATE USER g_ct8 IDENTIFIED BY GrantCt_123;
GRANT CREATE TABLE TO g_ct8;
REVOKE CREATE TABLE FROM g_ct8;
DROP USER g_ct8 CASCADE;
```

### 把表上的查询权限授予用户

```sql
CREATE TABLE g_sel9_t (id INT);
CREATE USER g_sel9 IDENTIFIED BY GrantSel_123;
GRANT SELECT ON g_sel9_t TO g_sel9;
REVOKE SELECT ON g_sel9_t FROM g_sel9;
DROP USER g_sel9 CASCADE;
DROP TABLE g_sel9_t;
```

### 通过角色授予登录权限

```sql
CREATE USER g_role10 IDENTIFIED BY GrantRole_123;
CREATE ROLE g_role10_r;
GRANT CREATE SESSION TO g_role10_r;
GRANT g_role10_r TO g_role10;
REVOKE g_role10_r FROM g_role10;
REVOKE CREATE SESSION FROM g_role10_r;
DROP ROLE g_role10_r;
DROP USER g_role10 CASCADE;
```

### 授予物化视图和数据库链接相关系统权限

```sql
CREATE USER g_mv11 IDENTIFIED BY GrantMv_123;
GRANT CREATE MATERIALIZED VIEW TO g_mv11;
GRANT CREATE ANY MATERIALIZED VIEW TO g_mv11;
GRANT ALTER ANY MATERIALIZED VIEW TO g_mv11;
GRANT DROP ANY MATERIALIZED VIEW TO g_mv11;
GRANT CREATE DATABASE LINK TO g_mv11;
GRANT ALTER DATABASE LINK TO g_mv11;
GRANT DROP DATABASE LINK TO g_mv11;
REVOKE CREATE MATERIALIZED VIEW FROM g_mv11;
REVOKE CREATE ANY MATERIALIZED VIEW FROM g_mv11;
REVOKE ALTER ANY MATERIALIZED VIEW FROM g_mv11;
REVOKE DROP ANY MATERIALIZED VIEW FROM g_mv11;
REVOKE CREATE DATABASE LINK FROM g_mv11;
REVOKE ALTER DATABASE LINK FROM g_mv11;
REVOKE DROP DATABASE LINK FROM g_mv11;
DROP USER g_mv11 CASCADE;
```
