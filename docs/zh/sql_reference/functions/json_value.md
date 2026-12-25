# JSON_VALUE

## 语法

```
JSON_VALUE(json_text, path
  [RETURNING { VARCHAR2 [(size)] | CLOB }]
  [{ NULL | ERROR } ON ERROR]
  [{ NULL | ERROR } ON EMPTY])
```

## 用途

`JSON_VALUE` 按路径从 JSON 文本中取出标量值。

- `json_text`：JSON 文本。

- `path`：JSON 路径，例如 `'$.a'`、`'$.a.b'`、`'$[0]'`。

- `RETURNING`：指定返回类型。可写 `VARCHAR2`、`VARCHAR2(size)` 或 `CLOB`。省略时返回 `VARCHAR2`。

- `NULL ON ERROR`：文本不是合法 JSON，或取值失败时返回 `NULL`。这是默认行为。

- `ERROR ON ERROR`：取值失败时报错。

- `NULL ON EMPTY`：路径没有匹配到值时返回 `NULL`。

- `ERROR ON EMPTY`：路径没有匹配到值时报错。

路径指向对象或数组时，`JSON_VALUE` 不返回该对象或数组。需要取出对象或数组时，使用 [JSON_QUERY](json_query.md)。需要把 JSON 展开成多行多列时，使用 [JSON_TABLE](json_table.md)。

布尔值按文本返回。JSON `null` 返回 SQL `NULL`。

## 参数

- `json_text`：JSON 文本。

- `path`：JSON 路径，例如 `'$.a'`、`'$.a.b'`、`'$[0]'`。

- `RETURNING`：指定返回类型。可写 `VARCHAR2`、`VARCHAR2(size)` 或 `CLOB`。省略时返回 `VARCHAR2`。可以写出长度，例如 `VARCHAR2(10)`。

- `NULL ON ERROR`：文本不是合法 JSON，或取值失败时返回 `NULL`。这是默认行为。

- `ERROR ON ERROR`：取值失败时报错。

- `NULL ON EMPTY`：路径没有匹配到值时返回 `NULL`。

- `ERROR ON EMPTY`：路径没有匹配到值时报错。

## 返回值

返回路径上的标量值。路径指向对象或数组时，不返回该对象或数组。

## 空值

`json_text` 为 `NULL` 时返回 `NULL`。路径没有匹配到值时，默认返回 `NULL`。匹配到 JSON `null` 时返回 `NULL`。

## 示例

下面的语句取出标量值，并演示路径为空、非法 JSON 和返回类型：

```sql
SELECT JSON_VALUE('{"a":1}', '$.a') FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":{"b":2}}', '$.a.b') FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":true}', '$.a') FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":null}', '$.a') FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":[1]}', '$.a') FROM SYS_DUMMY;
SELECT JSON_VALUE('not json', '$.a') FROM SYS_DUMMY;
SELECT JSON_VALUE('not json', '$.a' NULL ON ERROR) FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":1}', '$.b' NULL ON EMPTY) FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":1}', '$.a' RETURNING VARCHAR2) FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":1}', '$.a' RETURNING VARCHAR2(10)) FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":1}', '$.a' RETURNING CLOB) FROM SYS_DUMMY;
SELECT JSON_VALUE(NULL, '$.a') FROM SYS_DUMMY;

CREATE TABLE jv_demo (id INT, doc VARCHAR2(200));
INSERT INTO jv_demo VALUES (1, '{"name":"A","age":10}');
INSERT INTO jv_demo VALUES (2, '{"name":"B","age":20}');
INSERT INTO jv_demo VALUES (3, 'not json');
SELECT id, JSON_VALUE(doc, '$.name') AS name FROM jv_demo ORDER BY id;
SELECT id FROM jv_demo WHERE JSON_VALUE(doc, '$.age') = '20';
DROP TABLE jv_demo;
```

下面的语句先取出对象，再从对象中取标量：

```sql
CREATE TABLE jv_f (id INT, doc VARCHAR2(200));
INSERT INTO jv_f VALUES (1, '{"name":"A","addr":{"city":"X"}}');
SELECT id, JSON_VALUE(JSON_QUERY(doc, '$.addr'), '$.city') FROM jv_f;
DROP TABLE jv_f;
```

## 失败和空值场景

默认情况下，非法 JSON 或路径没有匹配到值时返回 `NULL`。写出 `ERROR ON ERROR` 或 `ERROR ON EMPTY` 时，对应失败会报错。

```sql
SELECT JSON_VALUE('not json', '$.a') FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":1}', '$.b') FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":1}', '$.b' NULL ON EMPTY) FROM SYS_DUMMY;
-- SELECT JSON_VALUE('not json', '$.a' ERROR ON ERROR) FROM SYS_DUMMY;
-- SELECT JSON_VALUE('{"a":1}', '$.b' ERROR ON EMPTY) FROM SYS_DUMMY;
```

前三条返回空值。后两条会报错，因此只给出写法，不在文档示例中执行。
