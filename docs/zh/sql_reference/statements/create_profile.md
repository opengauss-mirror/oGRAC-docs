# CREATE PROFILE

## 用途

`CREATE PROFILE` 创建概要文件，用于限制口令策略和会话资源。多个用户可以共用同一个概要文件。

## 前提条件

创建概要文件需要相应管理权限。参数设置不当可能导致账号锁定或口令策略过严。

## 语法

```
CREATE [OR REPLACE] PROFILE profile_name LIMIT
  profile_parameter { UNLIMITED | DEFAULT | value }
  [profile_parameter { UNLIMITED | DEFAULT | value }] ...

profile_parameter ::=
  { FAILED_LOGIN_ATTEMPTS
  | PASSWORD_LIFE_TIME
  | PASSWORD_REUSE_TIME
  | PASSWORD_REUSE_MAX
  | PASSWORD_LOCK_TIME
  | PASSWORD_GRACE_TIME
  | SESSIONS_PER_USER
  | PASSWORD_MIN_LEN }
```

## 语义

### OR REPLACE

同名概要文件已存在时替换。省略时，概要文件已存在会报错。

### profile_name

概要文件名。名称在数据库中必须唯一。

### UNLIMITED / DEFAULT / value

- `UNLIMITED`：不限制。
- `DEFAULT`：使用系统默认值。
- `value`：具体数值。

### FAILED_LOGIN_ATTEMPTS

允许的连续失败登录次数。超过该次数后账号锁定。取值必须是正整数。`0` 无效。

### PASSWORD_LIFE_TIME

口令有效期，按天给出。过期后用户必须修改口令才能继续使用。取值必须大于 0，可以带小数。换算成秒后至少为 1 秒。上限为 24855 天。也可以写成 `UNLIMITED`。

### PASSWORD_REUSE_TIME / PASSWORD_REUSE_MAX

控制口令重用。`PASSWORD_REUSE_TIME` 指定同一口令再次使用前必须经过的天数，取值规则与其他按天给出的时间参数相同。`PASSWORD_REUSE_MAX` 指定口令可再次使用前必须经历的修改次数，取值必须是正整数。

### PASSWORD_LOCK_TIME

账号锁定持续时间，按天给出。取值规则与 `PASSWORD_LIFE_TIME` 相同。

### PASSWORD_GRACE_TIME

口令过期后的宽限期，按天给出。取值规则与 `PASSWORD_LIFE_TIME` 相同。

### SESSIONS_PER_USER

每个用户允许的最大并发会话数。取值必须是正整数，上限为 19380。

### PASSWORD_MIN_LEN

口令最小长度。取值范围为 8 到 64。

### 使用

创建用户或修改用户时，用 `PROFILE` 指定概要文件。见 [CREATE USER](create_user.md) 和 [ALTER USER](alter_user.md)。

## 示例

### 创建并删除概要文件

下面的语句创建概要文件后删除：

```sql
CREATE PROFILE prof_demo LIMIT PASSWORD_MIN_LEN 8 FAILED_LOGIN_ATTEMPTS 5 SESSIONS_PER_USER 10;
DROP PROFILE prof_demo;
```

### 创建包含全部限制项的概要文件

```sql
CREATE PROFILE pr_gap LIMIT
  FAILED_LOGIN_ATTEMPTS 5
  PASSWORD_LIFE_TIME 30
  PASSWORD_REUSE_TIME 10
  PASSWORD_REUSE_MAX 3
  PASSWORD_LOCK_TIME 1
  PASSWORD_GRACE_TIME 7
  SESSIONS_PER_USER 10
  PASSWORD_MIN_LEN 8;
CREATE OR REPLACE PROFILE pr_gap LIMIT PASSWORD_MIN_LEN 8;
DROP PROFILE pr_gap;
```

`OR REPLACE` 在同名概要文件已存在时替换原定义。

### 创建不限制口令有效期的概要文件

```sql
CREATE PROFILE prof_unl LIMIT PASSWORD_LIFE_TIME UNLIMITED;
DROP PROFILE prof_unl;
```

### 查询概要文件限制

`ADM_PROFILES` 和 `DB_PROFILES` 列出概要文件中的限制项。时间类参数在这两张视图中按天显示。

```sql
CREATE PROFILE prof_q LIMIT PASSWORD_LIFE_TIME 30 PASSWORD_MIN_LEN 8;
SELECT RESOURCE_NAME, THRESHOLD FROM ADM_PROFILES WHERE PROFILE = 'PROF_Q' ORDER BY RESOURCE_NAME;
DROP PROFILE prof_q;
```

### 使用限制

- 概要文件名在数据库中必须唯一。
- `UNLIMITED` 表示不限制。`DEFAULT` 表示使用系统默认值。
- `PASSWORD_LIFE_TIME`、`PASSWORD_REUSE_TIME`、`PASSWORD_LOCK_TIME` 和 `PASSWORD_GRACE_TIME` 按天给出，取值必须大于 0，上限为 24855。
- `PASSWORD_MIN_LEN` 取值范围为 8 到 64。
- `FAILED_LOGIN_ATTEMPTS` 和 `PASSWORD_REUSE_MAX` 必须是正整数。
- `SESSIONS_PER_USER` 必须是正整数，上限为 19380。
- 创建用户或修改用户时，用 `PROFILE` 指定概要文件。

### 创建后把概要文件赋给用户

```sql
CREATE PROFILE prof_asg LIMIT PASSWORD_MIN_LEN 8 FAILED_LOGIN_ATTEMPTS 5;
CREATE USER prof_asg_u IDENTIFIED BY ProfAsg_123 PROFILE prof_asg;
ALTER USER prof_asg_u PROFILE DEFAULT;
DROP USER prof_asg_u CASCADE;
DROP PROFILE prof_asg;
```

用户使用该概要文件期间，按其中的口令策略执行。删除概要文件前，先把用户改到其他概要文件。

### 概要文件限制口令和登录

概要文件保存口令长度、失败登录次数和会话数等限制。创建后，可以把用户改到该概要文件。

### 创建后可以修改再删除

```sql
CREATE PROFILE prof_c7 LIMIT PASSWORD_MIN_LEN 8;
ALTER PROFILE prof_c7 LIMIT PASSWORD_MIN_LEN 10;
DROP PROFILE prof_c7;
```

### 创建概要文件后删除

```sql
CREATE PROFILE prof_ok8b LIMIT PASSWORD_MIN_LEN 8;
DROP PROFILE prof_ok8b;
```
