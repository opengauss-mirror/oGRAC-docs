# JSON_QUERY

## 语法

```
JSON_QUERY(json_text, path
  [RETURNING { VARCHAR2 [(size)] | CLOB }]
  [{ WITHOUT | WITH [ARRAY] | WITH CONDITIONAL [ARRAY] | WITH UNCONDITIONAL [ARRAY] } WRAPPER]
  [{ NULL | ERROR | EMPTY | EMPTY ARRAY | EMPTY OBJECT } ON ERROR]
  [{ NULL | ERROR | EMPTY | EMPTY ARRAY | EMPTY OBJECT } ON EMPTY])
```

## 用途

`JSON_QUERY` 按路径从 JSON 文本中取出对象或数组。

- `json_text`：JSON 文本。

- `path`：JSON 路径，例如 `'$'`、`'$.a'`。

- `RETURNING`：指定返回类型。可写 `VARCHAR2` 或 `CLOB`。省略时返回 `VARCHAR2`。

- `WITHOUT WRAPPER`：按匹配结果原样返回。这是默认行为。

- `WITH WRAPPER` 或 `WITH ARRAY WRAPPER`：把匹配结果包进 JSON 数组。

- `WITH UNCONDITIONAL WRAPPER` 或 `WITH UNCONDITIONAL ARRAY WRAPPER`：与 `WITH WRAPPER` 相同，始终把匹配结果包进 JSON 数组。

- `WITH CONDITIONAL WRAPPER` 或 `WITH CONDITIONAL ARRAY WRAPPER`：匹配结果已经是数组时原样返回；匹配结果是对象时不额外包装。

- `NULL ON ERROR`：文本不是合法 JSON 时返回 `NULL`。这是默认行为。

- `ERROR ON ERROR`：取值失败时报错。

- `EMPTY ON ERROR` 或 `EMPTY ARRAY ON ERROR`：取值失败时返回空数组 `[]`。

- `EMPTY OBJECT ON ERROR`：取值失败时返回空对象 `{}`。

- `NULL ON EMPTY`：路径没有匹配到值时返回 `NULL`。

- `ERROR ON EMPTY`：路径没有匹配到值时报错。

- `EMPTY ON EMPTY` 或 `EMPTY ARRAY ON EMPTY`：路径没有匹配到值时返回空数组 `[]`。

- `EMPTY OBJECT ON EMPTY`：路径没有匹配到值时返回空对象 `{}`。

路径指向标量值时，`JSON_QUERY` 不返回该标量。需要取出标量时，使用 [JSON_VALUE](json_value.md)。

## 参数

- `json_text`：JSON 文本。

- `path`：JSON 路径，例如 `'$'`、`'$.a'`。

- `RETURNING`：指定返回类型。可写 `VARCHAR2` 或 `CLOB`。省略时返回 `VARCHAR2`。

- `WITHOUT WRAPPER`：按匹配结果原样返回。这是默认行为。

- `WITH WRAPPER` 或 `WITH ARRAY WRAPPER`：把匹配结果包进 JSON 数组。

- `WITH UNCONDITIONAL WRAPPER` 或 `WITH UNCONDITIONAL ARRAY WRAPPER`：与 `WITH WRAPPER` 相同，始终把匹配结果包进 JSON 数组。

- `WITH CONDITIONAL WRAPPER` 或 `WITH CONDITIONAL ARRAY WRAPPER`：匹配结果已经是数组时原样返回；匹配结果是对象时不额外包装。

- `NULL ON ERROR`：文本不是合法 JSON 时返回 `NULL`。这是默认行为。

- `ERROR ON ERROR`：取值失败时报错。

- `EMPTY ON ERROR` 或 `EMPTY ARRAY ON ERROR`：取值失败时返回空数组 `[]`。

- `EMPTY OBJECT ON ERROR`：取值失败时返回空对象 `{}`。

- `NULL ON EMPTY`：路径没有匹配到值时返回 `NULL`。

- `ERROR ON EMPTY`：路径没有匹配到值时报错。

- `EMPTY ON EMPTY` 或 `EMPTY ARRAY ON EMPTY`：路径没有匹配到值时返回空数组 `[]`。

- `EMPTY OBJECT ON EMPTY`：路径没有匹配到值时返回空对象 `{}`。

## 返回值

返回路径上的对象或数组。路径指向标量值时，不返回该标量。

## 空值

`json_text` 为 `NULL` 时返回 `NULL`。文本不是合法 JSON 时，默认返回 `NULL`。

## 示例

下面的语句取出对象或数组，并演示包装写法：

```sql
SELECT JSON_QUERY('{"a":1}', '$') FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":{"b":2}}', '$.a') FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$.a') FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$' RETURNING VARCHAR2) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":{"b":2}}', '$.a' RETURNING VARCHAR2(100)) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$' RETURNING CLOB) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":{"b":2}}', '$.a' WITHOUT WRAPPER) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":{"b":2}}', '$.a' WITH WRAPPER) FROM SYS_DUMMY;
SELECT JSON_QUERY('[1,2]', '$' WITH ARRAY WRAPPER) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$' WITH CONDITIONAL WRAPPER) FROM SYS_DUMMY;
SELECT JSON_QUERY('[1,2]', '$' WITH CONDITIONAL WRAPPER) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$' WITH UNCONDITIONAL WRAPPER) FROM SYS_DUMMY;
SELECT JSON_QUERY('[1,2]', '$' WITH UNCONDITIONAL ARRAY WRAPPER) FROM SYS_DUMMY;
SELECT JSON_QUERY('not json', '$' NULL ON ERROR) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$.b' NULL ON EMPTY) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":{"b":2}}', '$.a' ERROR ON ERROR) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":{"b":2}}', '$.a' ERROR ON EMPTY) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$.b' EMPTY ON ERROR) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$.b' EMPTY ARRAY ON ERROR) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$.b' EMPTY OBJECT ON ERROR) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$.b' EMPTY ON EMPTY) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$.b' EMPTY ARRAY ON EMPTY) FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$.b' EMPTY OBJECT ON EMPTY) FROM SYS_DUMMY;
SELECT JSON_QUERY('not json', '$' EMPTY ARRAY ON ERROR) FROM SYS_DUMMY;
SELECT JSON_QUERY('not json', '$' EMPTY OBJECT ON ERROR) FROM SYS_DUMMY;

CREATE TABLE jq_demo (id INT, doc VARCHAR2(200));
INSERT INTO jq_demo VALUES (1, '{"name":"A","addr":{"city":"X"}}');
INSERT INTO jq_demo VALUES (2, '{"name":"B","addr":{"city":"Y"}}');
SELECT id, JSON_QUERY(doc, '$.addr') AS addr FROM jq_demo ORDER BY id;
DROP TABLE jq_demo;
```

下面的语句取出对象后，再判断其中的路径是否存在：

```sql
CREATE TABLE jq_f (id INT, doc VARCHAR2(200));
INSERT INTO jq_f VALUES (1, '{"name":"A","addr":{"city":"X"}}');
INSERT INTO jq_f VALUES (2, '{"name":"B"}');
SELECT id FROM jq_f WHERE JSON_EXISTS(JSON_QUERY(doc, '$.addr'), '$.city');
DROP TABLE jq_f;
```

## 失败和空值场景

非法 JSON 或路径没有匹配到对象、数组时，默认返回 `NULL`。写出 `ERROR ON ERROR` 或 `ERROR ON EMPTY` 时，对应失败会报错。写出 `EMPTY ON ERROR`、`EMPTY ARRAY ON ERROR`、`EMPTY ON EMPTY` 或 `EMPTY ARRAY ON EMPTY` 时，对应失败返回 `[]`。写出 `EMPTY OBJECT ON ERROR` 或 `EMPTY OBJECT ON EMPTY` 时，对应失败返回 `{}`。

```sql
SELECT JSON_QUERY('not json', '$') FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":1}', '$.b') FROM SYS_DUMMY;
SELECT JSON_QUERY(NULL, '$') FROM SYS_DUMMY;
-- SELECT JSON_QUERY('not json', '$' ERROR ON ERROR) FROM SYS_DUMMY;
-- SELECT JSON_QUERY('{"a":1}', '$.b' ERROR ON EMPTY) FROM SYS_DUMMY;
```

前三条返回空值。后两条会报错，因此只给出写法，不在文档示例中执行。

需要取出标量时，使用 [JSON_VALUE](json_value.md)。需要把 JSON 展开成多行多列时，使用 [JSON_TABLE](json_table.md)。
