# ALTER USER

## 用途

`ALTER USER` 修改用户口令、默认表空间、账号锁定状态或概要文件。

## 前提条件

修改自己的口令通常不需要额外权限。修改其他用户需要 `ALTER USER`。指定表空间或概要文件时，对应对象必须已经存在。

## 语法

```
ALTER USER user_name
  { IDENTIFIED BY password [REPLACE old_password]
  | ACCOUNT { LOCK | UNLOCK }
  | PASSWORD EXPIRE
  | DEFAULT TABLESPACE tablespace_name
  | TEMPORARY TABLESPACE tablespace_name
  | PROFILE profile_name }
```

## 语义

### user_name

要修改的用户。用户必须已经存在。

### IDENTIFIED BY

设置新口令。新口令需满足当前概要文件的长度和复杂度要求。

### REPLACE old_password

在修改口令时同时给出旧口令。`REPLACE_PASSWORD_VERIFY` 为 `TRUE` 时，必须写出旧口令。省略时，只按新口令修改。

### ACCOUNT LOCK | UNLOCK

锁定或解锁账号。锁定后，该用户不能建立新会话。

### PASSWORD EXPIRE

强制下次登录修改口令。

### DEFAULT TABLESPACE

修改用户默认表空间。已经创建的对象不会自动移动到新表空间。

### TEMPORARY TABLESPACE

修改用户临时段使用的表空间。指定的表空间必须已经存在。

### PROFILE

修改用户使用的概要文件。新的口令和登录限制按新概要文件执行。

## 示例

### 锁定并解锁用户

下面的语句锁定用户后再解锁：

```sql
CREATE USER au_demo IDENTIFIED BY AlterUser_123;
ALTER USER au_demo ACCOUNT LOCK;
ALTER USER au_demo ACCOUNT UNLOCK;
DROP USER au_demo CASCADE;
```

### 使口令过期并修改口令

```sql
CREATE USER au_demo2 IDENTIFIED BY AlterUser_123;
ALTER USER au_demo2 PASSWORD EXPIRE;
ALTER USER au_demo2 IDENTIFIED BY AlterUser_456;
DROP USER au_demo2 CASCADE;
```

## 使用限制

- 用户必须已经存在。
- 新口令需满足当前概要文件的长度和复杂度要求。
- 修改默认表空间不会移动已经创建的对象。
- 锁定账号后，该用户不能建立新会话。
- `REPLACE_PASSWORD_VERIFY` 为 `TRUE` 时，修改口令必须写出旧口令。
- 永久用户只能由 `SYS` 修改。

### 修改临时表空间并用旧口令改密

```sql
CREATE USER au_tmp IDENTIFIED BY AlterUser_123;
ALTER USER au_tmp TEMPORARY TABLESPACE SWAP_00;
ALTER USER au_tmp IDENTIFIED BY AlterUser_456 REPLACE AlterUser_123;
DROP USER au_tmp CASCADE;
```

### 修改默认表空间和概要文件

```sql
CREATE USER au_q IDENTIFIED BY AlterUser_123;
ALTER USER au_q DEFAULT TABLESPACE USERS;
ALTER USER au_q PROFILE DEFAULT;
DROP USER au_q CASCADE;
```

### 修改用户默认表空间

```sql
CREATE USER user_altq IDENTIFIED BY UserAlt_123 DEFAULT TABLESPACE USERS;
ALTER USER user_altq DEFAULT TABLESPACE USERS;
DROP USER user_altq CASCADE;
```

修改默认表空间后，该用户后续新建对象使用新的默认表空间。已经创建的对象不会自动移动。

### 各子句的作用范围

`IDENTIFIED BY` 只修改口令。`ACCOUNT LOCK` 阻止该用户建立新会话，已经建立的会话不会因为锁定而立刻断开。`PASSWORD EXPIRE` 要求该用户下次登录时修改口令。`DEFAULT TABLESPACE` 只影响后续新建对象。`PROFILE` 只影响后续按新概要文件执行的口令和登录限制。

```sql
CREATE USER user_sc4 IDENTIFIED BY UserSc_123;
ALTER USER user_sc4 PASSWORD EXPIRE;
ALTER USER user_sc4 IDENTIFIED BY UserSc_456;
ALTER USER user_sc4 DEFAULT TABLESPACE USERS;
ALTER USER user_sc4 PROFILE DEFAULT;
DROP USER user_sc4 CASCADE;
```

### 锁定账号只阻止新会话

`ACCOUNT LOCK` 阻止该用户建立新会话。已经建立的会话不会因为这次锁定而立刻断开。解锁后，该用户可以再次登录。

### 修改口令后用户仍然存在

```sql
CREATE USER user_pw7 IDENTIFIED BY UserPw_123;
ALTER USER user_pw7 IDENTIFIED BY UserPw_456;
DROP USER user_pw7 CASCADE;
```

### 修改默认表空间后用户仍然存在

```sql
CREATE USER user_ts8 IDENTIFIED BY UserTs_123;
ALTER USER user_ts8 DEFAULT TABLESPACE USERS;
SELECT USERNAME, ACCOUNT_STATUS, DEFAULT_TABLESPACE, TEMPORARY_TABLESPACE FROM ADM_USERS WHERE USERNAME = 'USER_TS8';
DROP USER user_ts8 CASCADE;
```
