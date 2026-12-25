# JSONB_SET

## 语法

```
JSONB_SET(jsonb_expr, path, value
  [RETURNING { VARCHAR2 [(size)] | CLOB }]
  [{ NULL | ERROR } ON ERROR])
```

## 用途

`JSONB_SET` 设置 `JSONB` 值中指定路径上的内容，并返回修改后的结果。字符 JSON 文本的设置见 [JSON_SET](json_set.md)。

## 参数

- `jsonb_expr`：`JSONB` 列或 `JSONB` 值。
- `path`：JSON 路径。
- `value`：要写入的新值。
- `RETURNING`：指定返回类型。可写 `VARCHAR2`、`VARCHAR2(size)` 或 `CLOB`。省略时返回 `VARCHAR2`。
- `NULL ON ERROR`：设置失败时返回 `NULL`。
- `ERROR ON ERROR`：设置失败时报错。

## 返回值

返回修改后的 JSON 文本。

## 空值

`jsonb_expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句修改 `JSONB` 列中的字段：

```sql
CREATE TABLE jsonb_set_demo (id INT, j JSONB);
INSERT INTO jsonb_set_demo VALUES (1, '{"a":1}');
SELECT id, JSONB_SET(j, '$.a', 2) FROM jsonb_set_demo;
DROP TABLE jsonb_set_demo;
```

下面的语句指定返回类型和错误处理：

```sql
CREATE TABLE jsonb_set_opt (id INT, j JSONB);
INSERT INTO jsonb_set_opt VALUES (1, '{"a":1}');
SELECT JSONB_SET(j, '$.a', 2 RETURNING VARCHAR2) FROM jsonb_set_opt;
SELECT JSONB_SET(j, '$.a', 2 RETURNING VARCHAR2(20)) FROM jsonb_set_opt;
SELECT JSONB_SET(j, '$.a', 2 RETURNING CLOB) FROM jsonb_set_opt;
SELECT JSONB_SET(j, '$.a', 2 NULL ON ERROR) FROM jsonb_set_opt;
SELECT JSONB_SET(j, '$.a', 2 ERROR ON ERROR) FROM jsonb_set_opt;
DROP TABLE jsonb_set_opt;
```
