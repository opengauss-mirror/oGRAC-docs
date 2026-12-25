# CREATE USER

## 用途

`CREATE USER` 创建数据库用户，并设置初始口令、默认表空间和账号状态。创建用户后，该用户拥有同名模式。

## 前提条件

执行者需要 `CREATE USER` 权限。指定表空间时，该表空间必须已经存在。指定概要文件时，该概要文件必须已经存在。

## 语法

```
CREATE USER user_name
  IDENTIFIED BY password [ENCRYPTED]
  [DEFAULT TABLESPACE tablespace_name]
  [TEMPORARY TABLESPACE tablespace_name]
  [PASSWORD EXPIRE]
  [ACCOUNT { LOCK | UNLOCK }]
  [PROFILE profile_name]
  [PERMANENT]
```

## 语义

### user_name

用户名，长度 1 到 64，不能以数字开头。用户名默认转为大写。`SYS` 和 `PUBLIC` 为系统内置用户，不能手工创建。用户数上限为 15000。用户名在数据库中必须唯一。若已存在同名用户或角色，语句返回 `OG-00753`。

### IDENTIFIED BY password

初始口令。口令长度需满足概要文件中的最小长度，且不超过 64。口令需满足复杂度要求。不能创建缺少 `IDENTIFIED BY` 的用户。

### ENCRYPTED

把 `IDENTIFIED BY` 后面的口令按密文处理。写出该子句后，不再按明文口令检查长度和复杂度。该子句要求实例已打开密文口令能力。省略时，按明文口令处理。

### DEFAULT TABLESPACE

用户创建模式对象时使用的默认表空间。省略时使用系统默认表空间。

### TEMPORARY TABLESPACE

用户临时段使用的表空间。指定的表空间必须已经存在。

### PASSWORD EXPIRE

首次登录必须修改口令。在修改口令之前，用户不能执行普通业务语句。

### ACCOUNT LOCK | UNLOCK

锁定或解锁账号。`LOCK` 后该用户不能登录。省略时默认解锁。

### PROFILE

指定概要文件，用于约束口令长度、失败登录次数等。省略时使用默认概要文件。概要文件见 [CREATE PROFILE](create_profile.md)。

### PERMANENT

创建永久用户。只有 `SYS` 可以创建永久用户。永久用户只能由 `SYS` 修改或删除。省略时创建普通用户。

### 后续授权

新建用户默认不能登录，除非再授予 `CREATE SESSION`。见 [GRANT](grant.md)。

## 示例

### 创建并删除用户

下面的语句创建用户后删除该用户：

```sql
CREATE USER user_demo IDENTIFIED BY UserDemo_123;
DROP USER user_demo CASCADE;
```

### 创建后授予登录权限

```sql
CREATE USER user_login IDENTIFIED BY UserLogin_123;
GRANT CREATE SESSION TO user_login;
DROP USER user_login CASCADE;
```

### 指定概要文件并要求首次修改口令

```sql
CREATE PROFILE user_prof LIMIT PASSWORD_MIN_LEN 8;
CREATE USER user_expire IDENTIFIED BY UserExpire_123
  PROFILE user_prof
  PASSWORD EXPIRE;
DROP USER user_expire CASCADE;
DROP PROFILE user_prof;
```

### 创建锁定账号

```sql
CREATE USER user_lock IDENTIFIED BY UserLock_123 ACCOUNT LOCK;
ALTER USER user_lock ACCOUNT UNLOCK;
DROP USER user_lock CASCADE;
```

### 指定默认表空间

```sql
CREATE USER user_ts IDENTIFIED BY UserTs_123 DEFAULT TABLESPACE USERS;
DROP USER user_ts CASCADE;
```

### 指定临时表空间

`TEMPORARY TABLESPACE` 指定用户临时段使用的表空间。该表空间必须已经存在，并且是临时表空间。

```sql
CREATE USER user_tmp IDENTIFIED BY UserTmp_123 TEMPORARY TABLESPACE SWAP_00;
DROP USER user_tmp CASCADE;
```

省略时，使用系统默认临时表空间。指定的表空间不存在时，创建失败。

### 使用限制

- 用户名长度 1 到 64，不能以数字开头。
- 口令长度需满足概要文件中的最小长度，且不超过 64。
- 新建用户默认不能登录，除非再授予 `CREATE SESSION`。
- `ACCOUNT LOCK` 后该用户不能登录。
- `PASSWORD EXPIRE` 后，首次登录必须修改口令。
- 指定的默认表空间和临时表空间必须已经存在。
- `ENCRYPTED` 要求实例已打开密文口令能力。
- 只有 `SYS` 可以创建、修改或删除永久用户。

### 创建密文口令用户和永久用户

```sql
CREATE USER user_enc IDENTIFIED BY UserEnc_123 ENCRYPTED;
DROP USER user_enc CASCADE;
CREATE USER user_perm IDENTIFIED BY UserPerm_123 PERMANENT;
DROP USER user_perm CASCADE;
```

### 创建后查询用户

```sql
CREATE USER user_q IDENTIFIED BY UserQ_123;
SELECT USERNAME, ACCOUNT_STATUS, DEFAULT_TABLESPACE FROM ADM_USERS WHERE USERNAME = 'USER_Q';
SELECT USERNAME, USER_ID, ACCOUNT_STATUS, PROFILE FROM DV_USERS WHERE USERNAME = 'USER_Q';
DROP USER user_q CASCADE;
```

当前用户拥有的系统权限可以从 `MY_SYS_PRIVS` 读取。当前用户可以从 `MY_USERS` 读取。

```sql
SELECT USERNAME, ACCOUNT_STATUS, DEFAULT_TABLESPACE FROM MY_USERS;
SELECT USERNAME, PRIVILEGE FROM MY_SYS_PRIVS WHERE ROWNUM <= 5;
```

### 创建用户后删除

```sql
CREATE USER user_ok8 IDENTIFIED BY UserOk_123;
DROP USER user_ok8 CASCADE;
```
