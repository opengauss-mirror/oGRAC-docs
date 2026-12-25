# JSONB_QUERY

## 语法

```
JSONB_QUERY(jsonb_expr, path
  [RETURNING { VARCHAR2 [(size)] | CLOB }]
  [{ WITHOUT | WITH [ARRAY] | WITH CONDITIONAL [ARRAY] | WITH UNCONDITIONAL [ARRAY] } WRAPPER]
  [{ NULL | ERROR | EMPTY | EMPTY ARRAY | EMPTY OBJECT } ON ERROR]
  [{ NULL | ERROR | EMPTY | EMPTY ARRAY | EMPTY OBJECT } ON EMPTY])
```

## 用途

`JSONB_QUERY` 按路径从 `JSONB` 值中取出对象或数组。字符 JSON 文本的取值见 [JSON_QUERY](json_query.md)。

## 参数

- `jsonb_expr`：`JSONB` 列或 `JSONB` 值。
- `path`：JSON 路径。
- `RETURNING`：指定返回类型。可写 `VARCHAR2`、`VARCHAR2(size)` 或 `CLOB`。省略时返回 `VARCHAR2`。
- `WITHOUT WRAPPER`：按匹配结果原样返回。这是默认行为。
- `WITH WRAPPER` 或 `WITH ARRAY WRAPPER`：把匹配结果包进 JSON 数组。
- `WITH UNCONDITIONAL WRAPPER` 或 `WITH UNCONDITIONAL ARRAY WRAPPER`：与 `WITH WRAPPER` 相同，始终把匹配结果包进 JSON 数组。
- `WITH CONDITIONAL WRAPPER` 或 `WITH CONDITIONAL ARRAY WRAPPER`：匹配结果已经是数组时原样返回；匹配结果是对象时不额外包装。
- `NULL ON ERROR`：取值失败时返回 `NULL`。这是默认行为。
- `ERROR ON ERROR`：取值失败时报错。
- `EMPTY ON ERROR` 或 `EMPTY ARRAY ON ERROR`：取值失败时返回空数组 `[]`。
- `EMPTY OBJECT ON ERROR`：取值失败时返回空对象 `{}`。
- `NULL ON EMPTY`：路径没有匹配到值时返回 `NULL`。
- `ERROR ON EMPTY`：路径没有匹配到值时报错。
- `EMPTY ON EMPTY` 或 `EMPTY ARRAY ON EMPTY`：路径没有匹配到值时返回空数组 `[]`。
- `EMPTY OBJECT ON EMPTY`：路径没有匹配到值时返回空对象 `{}`。

## 返回值

返回路径上的对象或数组。

## 空值

`jsonb_expr` 为 `NULL` 时返回 `NULL`。路径没有匹配到值时，默认返回 `NULL`。

## 示例

下面的语句在 `JSONB` 列上调用该函数：

```sql
CREATE TABLE jsonb_query_demo (id INT, j JSONB);
INSERT INTO jsonb_query_demo VALUES (1, '{"a":1}');
INSERT INTO jsonb_query_demo VALUES (2, '[1,2,3]');
SELECT id, JSONB_QUERY(j, '$') FROM jsonb_query_demo WHERE id = 1;
DROP TABLE jsonb_query_demo;
```

下面的语句指定返回类型、包装方式和路径为空时的处理：

```sql
CREATE TABLE jsonb_query_opt (id INT, j JSONB);
INSERT INTO jsonb_query_opt VALUES (1, '{"a":1,"b":[1,2]}');
SELECT JSONB_QUERY(j, '$.b' RETURNING VARCHAR2) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.b' RETURNING VARCHAR2(100)) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.b' RETURNING CLOB) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.b' WITHOUT WRAPPER) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.b' WITH WRAPPER) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.b' WITH ARRAY WRAPPER) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$' WITH CONDITIONAL WRAPPER) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.b' WITH CONDITIONAL WRAPPER) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$' WITH UNCONDITIONAL WRAPPER) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.b' WITH UNCONDITIONAL ARRAY WRAPPER) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.missing' NULL ON EMPTY) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.missing' EMPTY ON ERROR) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.missing' EMPTY ARRAY ON ERROR) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.missing' EMPTY OBJECT ON ERROR) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.missing' EMPTY ON EMPTY) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.missing' EMPTY ARRAY ON EMPTY) FROM jsonb_query_opt;
SELECT JSONB_QUERY(j, '$.missing' EMPTY OBJECT ON EMPTY) FROM jsonb_query_opt;
DROP TABLE jsonb_query_opt;
```
