# SYS_CONTEXT

## 语法

```
SYS_CONTEXT(namespace, parameter [, length])
```

## 用途

`SYS_CONTEXT` 返回指定命名空间中的上下文参数值。常用命名空间是 `USERENV`。

- `namespace`：命名空间，常用 `USERENV`。

- `parameter`：参数名。

- `length`：返回值最大长度。省略时使用默认长度。

返回字符值。参数名无法识别时报错。`USERENV` 命名空间下可用参数为 `SID`、`TERMINAL`、`CURRENT_SCHEMA`、`CURRENT_SCHEMAID`、`DB_NAME`、`OS_USER`、`TENANT_NAME` 和 `TENANT_ID`。

## 参数

- `namespace`：命名空间，常用 `USERENV`。

- `parameter`：参数名。

- `length`：返回值最大长度。省略时使用默认长度。

## 返回值

返回字符值。参数名无法识别时报错。`USERENV` 命名空间下可用参数为 `SID`、`TERMINAL`、`CURRENT_SCHEMA`、`CURRENT_SCHEMAID`、`DB_NAME`、`OS_USER`、`TENANT_NAME` 和 `TENANT_ID`。

## 空值

`namespace` 或 `parameter` 为 `NULL` 时报错。

## 示例

下面的语句返回当前模式名：

```sql
SELECT SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA') FROM SYS_DUMMY;
SELECT SYS_CONTEXT('USERENV', 'SID') FROM SYS_DUMMY;
SELECT SYS_CONTEXT('USERENV', 'TERMINAL') FROM SYS_DUMMY;
SELECT SYS_CONTEXT('USERENV', 'OS_USER') FROM SYS_DUMMY;
SELECT SYS_CONTEXT('USERENV', 'DB_NAME') FROM SYS_DUMMY;
SELECT SYS_CONTEXT('USERENV', 'CURRENT_SCHEMAID') FROM SYS_DUMMY;
SELECT SYS_CONTEXT('USERENV', 'TENANT_NAME') FROM SYS_DUMMY;
SELECT SYS_CONTEXT('USERENV', 'TENANT_ID') FROM SYS_DUMMY;
```

下面的语句在查询表时返回当前模式名：

```sql
CREATE TABLE sctx_demo (id INT);
INSERT INTO sctx_demo VALUES (1);
SELECT id, SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA') FROM sctx_demo;
DROP TABLE sctx_demo;
```

`USERENV` 命名空间下可用参数为 `SID`、`TERMINAL`、`CURRENT_SCHEMA`、`CURRENT_SCHEMAID`、`DB_NAME`、`OS_USER`、`TENANT_NAME` 和 `TENANT_ID`。更短的写法见 [USERENV](userenv.md)。

下面的语句限制返回长度，并同时读取当前用户：

```sql
SELECT SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA', 3) FROM SYS_DUMMY;
SELECT USER, SYS_CONTEXT('USERENV', 'SID') FROM SYS_DUMMY;

CREATE TABLE sctx_f (id INT);
INSERT INTO sctx_f VALUES (1);
SELECT id FROM sctx_f WHERE SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA') = USER;
DROP TABLE sctx_f;
```
