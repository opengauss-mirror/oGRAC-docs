# JSON_EXISTS

## 语法

```
JSON_EXISTS(json_text, path [, TRUE ON ERROR | FALSE ON ERROR])
```

## 用途

`JSON_EXISTS` 判断 JSON 文本中是否存在指定路径。路径存在时返回真。

- `json_text`：JSON 文本。为 `NULL` 时返回 `NULL`。

- `path`：路径表达式，例如 `$.a`、`$.a.b`、`$[0].first`。

- 省略错误处理子句时，文本不是合法 JSON 则返回假。

- `TRUE ON ERROR`：文本不是合法 JSON 时返回真。

- `FALSE ON ERROR`：文本不是合法 JSON 时返回假。

该函数可以出现在选择列表中，也可以出现在 `WHERE` 中。条件用法见 [JSON 条件](../conditions/sql_json_conditions.md)。

## 参数

- `path`：路径表达式，例如 `$.a`、`$.a.b`、`$[0].first`。

- `TRUE ON ERROR`：文本不是合法 JSON 时返回真。

- `FALSE ON ERROR`：文本不是合法 JSON 时返回假。

## 返回值

路径存在时返回真，路径不存在时返回假。

## 空值

`json_text` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句判断路径是否存在：

```sql
SELECT JSON_EXISTS('{"a":1}', '$.a') FROM SYS_DUMMY;
SELECT JSON_EXISTS('{"a":{"b":2}}', '$.a.b') FROM SYS_DUMMY;
SELECT JSON_EXISTS('[{"first":"John"}]', '$[0].first') FROM SYS_DUMMY;
SELECT JSON_EXISTS('not json', '$.a' TRUE ON ERROR) FROM SYS_DUMMY;
SELECT JSON_EXISTS('{"a":1}', '$.b') FROM SYS_DUMMY;
SELECT JSON_EXISTS(NULL, '$.a') FROM SYS_DUMMY;
SELECT 1 FROM SYS_DUMMY WHERE JSON_EXISTS('{"a":1}', '$.a');
SELECT JSON_EXISTS('[{"last":"Smith"}]', '$[*].last') FROM SYS_DUMMY;

CREATE TABLE jex_demo (id INT, doc VARCHAR2(200));
INSERT INTO jex_demo VALUES (1, '{"name":"A","age":10}');
INSERT INTO jex_demo VALUES (2, '{"name":"B"}');
INSERT INTO jex_demo VALUES (3, 'not json');
SELECT id FROM jex_demo WHERE JSON_EXISTS(doc, '$.age') ORDER BY id;
SELECT id FROM jex_demo WHERE JSON_EXISTS(doc, '$.age' TRUE ON ERROR) ORDER BY id;
DROP TABLE jex_demo;
```

下面的语句同时判断两个路径：

```sql
CREATE TABLE jex_f (id INT, doc VARCHAR2(200));
INSERT INTO jex_f VALUES (1, '{"name":"A","age":10}');
INSERT INTO jex_f VALUES (2, '{"name":"B"}');
SELECT id FROM jex_f WHERE JSON_EXISTS(doc, '$.name') AND JSON_EXISTS(doc, '$.age');
DROP TABLE jex_f;
```

下面的语句演示判断 JSON 文本是否包含路径：

```sql
SELECT JSON_EXISTS('{"a":1}', '$.a') FROM SYS_DUMMY;
SELECT JSON_EXISTS('{"a":1}', '$.b') FROM SYS_DUMMY;
```

## 失败和空值场景

省略错误处理子句时，文本不是合法 JSON 则返回假。`TRUE ON ERROR` 在非法 JSON 时返回真。`FALSE ON ERROR` 在非法 JSON 时返回假。

```sql
SELECT JSON_EXISTS('not json', '$.a') FROM SYS_DUMMY;
SELECT JSON_EXISTS('not json', '$.a' TRUE ON ERROR) FROM SYS_DUMMY;
SELECT JSON_EXISTS('not json', '$.a' FALSE ON ERROR) FROM SYS_DUMMY;
SELECT JSON_EXISTS(NULL, '$.a') FROM SYS_DUMMY;
```

`json_text` 为 `NULL` 时返回 `NULL`。路径不存在时返回假。
