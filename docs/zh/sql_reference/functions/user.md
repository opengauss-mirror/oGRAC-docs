# USER

## 语法

```
USER
```

## 用途

`USER` 返回当前会话的用户名。

返回字符值。同一条语句中，`USER` 对每一行返回相同值。当前模式名不一定等于用户名，当前模式见 [SYS_CONTEXT](sys_context.md)。

## 参数

该函数不接受参数。

## 返回值

返回当前会话的用户名。以 `SYS` 登录时，返回 `SYS`。

## 空值

该函数不接受参数，返回当前用户名，不返回 `NULL`。

## 示例

下面的语句返回当前用户名：

```sql
SELECT USER FROM SYS_DUMMY;
SELECT USER, SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA') FROM SYS_DUMMY;
SELECT LENGTH(USER) FROM SYS_DUMMY;
```

下面的语句在查询表时返回当前用户名：

```sql
CREATE TABLE user_demo (id INT);
INSERT INTO user_demo VALUES (1);
SELECT id, USER FROM user_demo;
DROP TABLE user_demo;
```

下面的语句按当前用户名过滤：

```sql
CREATE TABLE user_f (id INT, owner VARCHAR2(64));
INSERT INTO user_f VALUES (1, USER);
SELECT id FROM user_f WHERE owner = USER;
DROP TABLE user_f;
```

`USER` 可以和 `USERENV` 一起使用，用来区分当前用户和当前模式：

```sql
SELECT USER, USERENV('CURRENT_SCHEMA') FROM SYS_DUMMY;

CREATE TABLE user_s (id INT);
INSERT INTO user_s VALUES (1);
SELECT id, USER, USERENV('CURRENT_SCHEMA') FROM user_s;
DROP TABLE user_s;
```

下面的语句演示在查询中返回当前用户：

```sql
SELECT USER FROM SYS_DUMMY;
CREATE TABLE user_t4 (id INT, owner_name VARCHAR2(64));
INSERT INTO user_t4 VALUES (1, USER);
SELECT id, owner_name FROM user_t4;
DROP TABLE user_t4;
```

下面的语句演示当前用户名可以写入表列：

```sql
CREATE TABLE user_n8 (id INT, owner_name VARCHAR2(64));
INSERT INTO user_n8 VALUES (1, USER);
SELECT id, owner_name FROM user_n8;
DROP TABLE user_n8;
```
