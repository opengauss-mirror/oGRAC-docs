# ALTER PROFILE

## 用途

`ALTER PROFILE` 修改概要文件中的口令或资源限制。未写出的参数保持原值。

## 前提条件

修改概要文件需要相应管理权限。概要文件必须已经存在。

## 语法

```
ALTER PROFILE profile_name LIMIT
  profile_parameter { UNLIMITED | DEFAULT | value }
  [profile_parameter { UNLIMITED | DEFAULT | value }] ...
```

参数名与 [CREATE PROFILE](create_profile.md) 相同。

## 语义

### profile_name

要修改的概要文件名。系统内置概要文件名为 `DEFAULT`，也可以用 `ALTER PROFILE DEFAULT` 修改。

### LIMIT

修改一个或多个限制项。`UNLIMITED`、`DEFAULT` 和具体数值的含义与创建概要文件时相同。时间类参数按天给出，取值范围见 [CREATE PROFILE](create_profile.md)。

修改后，使用该概要文件的用户按新限制执行。

## 示例

### 修改口令最小长度

下面的语句把概要文件的口令最小长度改为 10：

```sql
CREATE PROFILE prof_alt LIMIT PASSWORD_MIN_LEN 8;
ALTER PROFILE prof_alt LIMIT PASSWORD_MIN_LEN 10;
DROP PROFILE prof_alt;
```

### 同时修改多项限制

```sql
CREATE PROFILE prof_alt2 LIMIT PASSWORD_MIN_LEN 8 FAILED_LOGIN_ATTEMPTS 5;
ALTER PROFILE prof_alt2 LIMIT PASSWORD_MIN_LEN 10 FAILED_LOGIN_ATTEMPTS UNLIMITED;
DROP PROFILE prof_alt2;
```

### 把限制恢复为默认值

```sql
CREATE PROFILE prof_alt3 LIMIT PASSWORD_MIN_LEN 8;
ALTER PROFILE prof_alt3 LIMIT PASSWORD_MIN_LEN DEFAULT;
DROP PROFILE prof_alt3;
```

## 使用限制

- 概要文件必须已经存在。
- 未写出的限制项保持原值。
- 修改后，使用该概要文件的用户按新限制执行。已经建立的会话不会自动断开。

### 修改失败登录次数

```sql
CREATE PROFILE prof_fail LIMIT FAILED_LOGIN_ATTEMPTS 5;
ALTER PROFILE prof_fail LIMIT FAILED_LOGIN_ATTEMPTS 3;
DROP PROFILE prof_fail;
```

修改失败登录次数后，使用该概要文件的用户按新次数锁定。已经建立的会话不会因为这次修改自动断开。

### 同时修改会话数和口令长度

```sql
CREATE PROFILE prof_sess LIMIT PASSWORD_MIN_LEN 8 SESSIONS_PER_USER 10;
ALTER PROFILE prof_sess LIMIT PASSWORD_MIN_LEN 12 SESSIONS_PER_USER 5;
DROP PROFILE prof_sess;
```

未写出的限制项保持原值。修改后，使用该概要文件的用户按新限制执行。

### 修改后确认概要文件仍可删除

```sql
CREATE PROFILE prof_ok LIMIT PASSWORD_MIN_LEN 8;
ALTER PROFILE prof_ok LIMIT PASSWORD_MIN_LEN 10;
DROP PROFILE prof_ok;
```

未写出的限制项保持原值。已经建立的会话不会因为这次修改自动断开。

### 修改概要文件后的口令限制

修改概要文件后，使用该概要文件的用户按新限制执行。已经创建的用户不会因为修改概要文件而被删除。

```sql
CREATE PROFILE prof_alt4 LIMIT PASSWORD_MIN_LEN 8;
ALTER PROFILE prof_alt4 LIMIT PASSWORD_MIN_LEN 10;
SELECT RESOURCE_NAME, THRESHOLD FROM ADM_PROFILES WHERE PROFILE = 'PROF_ALT4' AND RESOURCE_NAME = 'PASSWORD_MIN_LEN';
DROP PROFILE prof_alt4;
```

### 未写出的限制项保持原值

`ALTER PROFILE` 只修改写出的限制项。已经建立的会话不会因为这次修改自动断开。

### 修改后可以删除概要文件

```sql
CREATE PROFILE prof_n7 LIMIT FAILED_LOGIN_ATTEMPTS 5;
ALTER PROFILE prof_n7 LIMIT FAILED_LOGIN_ATTEMPTS 3;
DROP PROFILE prof_n7;
```

### 修改口令长度限制后删除

```sql
CREATE PROFILE prof_al8 LIMIT PASSWORD_MIN_LEN 8;
ALTER PROFILE prof_al8 LIMIT PASSWORD_MIN_LEN 10;
DROP PROFILE prof_al8;
```

### 修改默认概要文件

```sql
ALTER PROFILE DEFAULT LIMIT PASSWORD_MIN_LEN 8;
ALTER PROFILE DEFAULT LIMIT PASSWORD_MIN_LEN DEFAULT;
```
