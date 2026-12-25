# JSON_SET

## 语法

```
JSON_SET(json_text, path, value
  [RETURNING { VARCHAR2 [(size)] | CLOB }]
  [{ NULL | ERROR } ON ERROR])
```

## 用途

`JSON_SET` 设置 JSON 文本中指定路径上的值。

- `json_text`：源 JSON 文本。

- `path`：要写入的路径，例如 `'$.a'`、`'$.b'`。

- `value`：新值。路径已存在时覆盖原值，路径不存在时写入新键。
- `RETURNING`：指定返回类型。可写 `VARCHAR2`、`VARCHAR2(size)` 或 `CLOB`。省略时返回 `VARCHAR2`。
- `NULL ON ERROR`：源文本不是合法 JSON 时返回 `NULL`。
- `ERROR ON ERROR`：源文本不是合法 JSON 时报错。

返回修改后的 JSON 文本。源文本不是合法 JSON 时，默认返回 `NULL`。

## 参数

- `json_text`：源 JSON 文本。

- `path`：要写入的路径，例如 `'$.a'`、`'$.b'`。

- `value`：新值。路径已存在时覆盖原值，路径不存在时写入新键。
- `RETURNING`：指定返回类型。可写 `VARCHAR2`、`VARCHAR2(size)` 或 `CLOB`。省略时返回 `VARCHAR2`。
- `NULL ON ERROR`：源文本不是合法 JSON 时返回 `NULL`。
- `ERROR ON ERROR`：源文本不是合法 JSON 时报错。

## 返回值

返回修改后的 JSON 文本。

## 空值

`json_text` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句覆盖已有键，并写入新键：

```sql
SELECT JSON_SET('{"a":1}', '$.a', 9) FROM SYS_DUMMY;
SELECT JSON_SET('{"a":1}', '$.b', 2) FROM SYS_DUMMY;
SELECT JSON_SET('{"a":{"b":1}}', '$.a.b', 8) FROM SYS_DUMMY;

CREATE TABLE jset_demo (id INT, doc VARCHAR2(200));
INSERT INTO jset_demo VALUES (1, '{"name":"A","age":10}');
SELECT JSON_SET(doc, '$.age', 11) FROM jset_demo;
SELECT JSON_SET(doc, '$.dept', 10) FROM jset_demo;
DROP TABLE jset_demo;
```

覆盖已有键和写入新键都可以用数值完成。需要按补丁合并多个键时，使用 [JSON_MERGEPATCH](json_mergepatch.md)。

下面的语句先改写键值，再取出改写后的标量：

```sql
CREATE TABLE jset_f (id INT, doc VARCHAR2(200));
INSERT INTO jset_f VALUES (1, '{"name":"A","age":10}');
SELECT JSON_VALUE(JSON_SET(doc, '$.age', 11), '$.age') FROM jset_f;
DROP TABLE jset_f;
```

## 失败和空值场景

路径不存在时，`JSON_SET` 可以写入新键。输入不是合法 JSON 时，默认返回 `NULL`。

```sql
SELECT JSON_SET('{"a":1}', '$.b', 2) FROM SYS_DUMMY;
SELECT JSON_SET('not json', '$.a', 1) FROM SYS_DUMMY;
SELECT JSON_SET(NULL, '$.a', 1) FROM SYS_DUMMY;
SELECT JSON_SET('{"a":1}', '$.a', 2 RETURNING VARCHAR2) FROM SYS_DUMMY;
SELECT JSON_SET('{"a":1}', '$.a', 2 RETURNING VARCHAR2(20)) FROM SYS_DUMMY;
SELECT JSON_SET('{"a":1}', '$.a', 2 RETURNING CLOB) FROM SYS_DUMMY;
SELECT JSON_SET('not json', '$.a', 2 NULL ON ERROR) FROM SYS_DUMMY;
SELECT JSON_SET('{"a":1}', '$.a', 2 ERROR ON ERROR) FROM SYS_DUMMY;
```

