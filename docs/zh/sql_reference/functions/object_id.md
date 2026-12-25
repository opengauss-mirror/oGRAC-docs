# OBJECT_ID

## 语法

```
OBJECT_ID(object_name [, object_type [, owner]])
```

## 用途

`OBJECT_ID` 返回指定对象的内部标识。对象名按当前会话解析。

- `object_name`：对象名。

- `object_type`：对象类型。可用 `TABLE`、`VIEW`、`DYNAMIC VIEW`、`PROCEDURE`、`FUNCTION` 和 `TRIGGER`。省略时按当前会话解析对象名。

- `owner`：对象所属用户。省略时使用当前用户。指定用户不存在时返回 `NULL`。

## 参数

- `object_name`：对象名。

- `object_type`：对象类型。可用 `TABLE`、`VIEW`、`DYNAMIC VIEW`、`PROCEDURE`、`FUNCTION` 和 `TRIGGER`。

- `owner`：对象所属用户。

## 返回值

返回对象标识。`OBJECT_ID('SYS_DUMMY')` 返回 `10`。对象不存在时返回 `NULL`。

## 空值

`object_name` 为 `NULL` 时返回 `NULL`。对象名对应的对象不存在时，也返回 `NULL`。

## 示例

下面的语句返回对象标识：

```sql
SELECT OBJECT_ID('SYS_DUMMY') FROM SYS_DUMMY;
SELECT OBJECT_ID(NULL) FROM SYS_DUMMY;
SELECT OBJECT_ID('SYS_DUMMY', 'TABLE') FROM SYS_DUMMY;
SELECT OBJECT_ID('SYS_DUMMY', 'TABLE', 'SYS') FROM SYS_DUMMY;
SELECT OBJECT_ID('DV_DATABASE', 'DYNAMIC VIEW') FROM SYS_DUMMY;
```

下面的语句返回新建表的对象标识：

```sql
CREATE TABLE oid_demo (id INT);
SELECT OBJECT_ID('OID_DEMO') FROM SYS_DUMMY;
SELECT OBJECT_ID('OID_DEMO', 'TABLE') FROM SYS_DUMMY;
DROP TABLE oid_demo;
```
