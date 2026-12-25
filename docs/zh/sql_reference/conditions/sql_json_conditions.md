# JSON 条件

JSON 条件检查字符值是否为合法 JSON 文本，或检查 JSON 文本中是否存在指定路径。JSON 文本的保存方式见 [JSON 数据](../basic_elements/data_types.md#json-数据)。

JSON 条件包括 `IS [NOT] JSON` 和 `JSON_EXISTS`。`IS JSON` 判断文本是否为合法 JSON。`JSON_EXISTS` 判断指定路径是否存在。函数说明见 [JSON_EXISTS](../functions/json_exists.md)。

## IS JSON 条件

```
expr IS [NOT] JSON
```

`IS JSON` 在表达式是合法 JSON 文本时为真，否则为假。`IS NOT JSON` 的结果相反。表达式为 `NULL` 或长度为 0 的字符串时，结果为未知。`WHERE` 只返回条件为真的行，因此空值行不会被 `IS JSON` 或 `IS NOT JSON` 选出。

`expr` 可以是文本字面量，也可以是 `VARCHAR2` 或 `CLOB` 列。对象和数组视为合法 JSON。单独的数值、字符串或布尔值不是合法 JSON。对象中出现重复键时，`IS JSON` 仍可能为真。

```sql
SELECT 1 FROM SYS_DUMMY WHERE '{"a":1}' IS JSON;
SELECT 1 FROM SYS_DUMMY WHERE '[1,2]' IS JSON;
SELECT 1 FROM SYS_DUMMY WHERE '{a:1}' IS JSON;
SELECT 1 FROM SYS_DUMMY WHERE '123' IS JSON;
SELECT 1 FROM SYS_DUMMY WHERE '"a"' IS JSON;
SELECT 1 FROM SYS_DUMMY WHERE 'true' IS JSON;
SELECT 1 FROM SYS_DUMMY WHERE '{"a":1,"a":2}' IS JSON;
SELECT 1 FROM SYS_DUMMY WHERE '{"a":1}' IS NOT JSON;
SELECT CASE WHEN '{"a":1}' IS JSON THEN 1 ELSE 0 END FROM SYS_DUMMY;
```

`IS JSON` 也可以用作 `CHECK` 约束，保证列中只保存合法 JSON。插入或更新不合法文本时，约束拒绝该行。

```sql
CREATE TABLE j_purchaseorder (
  id VARCHAR2(32) NOT NULL PRIMARY KEY,
  po_document VARCHAR2(237) CONSTRAINT ensure_json CHECK (po_document IS JSON)
);
INSERT INTO j_purchaseorder VALUES ('1', '{"a":1}');
SELECT po_document FROM j_purchaseorder WHERE po_document IS JSON;
DROP TABLE j_purchaseorder;
```

按列过滤时：

```sql
CREATE TABLE js_demo (c VARCHAR2(100));
INSERT INTO js_demo VALUES ('{"a":1}');
INSERT INTO js_demo VALUES ('not json');
INSERT INTO js_demo VALUES (NULL);
SELECT c FROM js_demo WHERE c IS JSON;
SELECT c FROM js_demo WHERE c IS NOT JSON;
DROP TABLE js_demo;
```

`IS JSON` 只返回 `'{"a":1}'`。`IS NOT JSON` 只返回 `'not json'`。空值行两条查询都不返回。

## JSON_EXISTS 条件

`JSON_EXISTS` 判断 JSON 文本中是否存在指定路径。路径存在时为真，路径不存在时为假。它可以出现在 `WHERE` 中，也可以出现在选择列表中。`WHERE` 只返回条件为真的行。

```
JSON_EXISTS(expr, path [, TRUE ON ERROR | FALSE ON ERROR])
```

- `expr` 是 JSON 文本。为 `NULL` 时，结果为 `NULL`，`WHERE` 不返回该行。
- `path` 是路径表达式，例如 `$.a`、`$.a.b`、`$[0].first`。
- 省略错误处理子句时，文本不是合法 JSON 则结果为假。
- `TRUE ON ERROR` 在文本不是合法 JSON 时返回真。
- `FALSE ON ERROR` 在文本不是合法 JSON 时返回假。

```sql
SELECT 1 FROM SYS_DUMMY WHERE JSON_EXISTS('{"a":1}', '$.a');
SELECT 1 FROM SYS_DUMMY WHERE JSON_EXISTS('{"a":{"b":2}}', '$.a.b');
SELECT 1 FROM SYS_DUMMY WHERE JSON_EXISTS('[{"first":"John"}]', '$[0].first');
SELECT 1 FROM SYS_DUMMY WHERE JSON_EXISTS('[1,2]', '$[0]');
SELECT 1 FROM SYS_DUMMY WHERE JSON_EXISTS('{"a":1}', '$.b');
SELECT 1 FROM SYS_DUMMY WHERE JSON_EXISTS('not json', '$.a');
SELECT 1 FROM SYS_DUMMY WHERE JSON_EXISTS('not json', '$.a' TRUE ON ERROR);
SELECT 1 FROM SYS_DUMMY WHERE JSON_EXISTS('not json', '$.a' FALSE ON ERROR);
SELECT 1 FROM SYS_DUMMY WHERE JSON_EXISTS(NULL, '$.a');
SELECT JSON_EXISTS('{"a":1}', '$.a') FROM SYS_DUMMY;
SELECT JSON_EXISTS(NULL, '$.a') FROM SYS_DUMMY;
SELECT CASE WHEN JSON_EXISTS('{"a":1}', '$.a') THEN 1 ELSE 0 END FROM SYS_DUMMY;
```

按列过滤时：

```sql
CREATE TABLE j_exists (id INT, doc VARCHAR2(100));
INSERT INTO j_exists VALUES (1, '{"a":1}');
INSERT INTO j_exists VALUES (2, '{"b":2}');
INSERT INTO j_exists VALUES (3, 'not json');
INSERT INTO j_exists VALUES (4, NULL);
SELECT id FROM j_exists WHERE JSON_EXISTS(doc, '$.a');
SELECT id FROM j_exists WHERE JSON_EXISTS(doc, '$.a' FALSE ON ERROR);
SELECT id FROM j_exists WHERE JSON_EXISTS(doc, '$.a' TRUE ON ERROR);
DROP TABLE j_exists;
```

默认情况下，只有 `id = 1` 返回。`TRUE ON ERROR` 还会返回非法 JSON 行。空值行这三条查询都不返回。

`JSON_EXISTS` 也可以用作 `CHECK` 约束，保证列中的 JSON 文本包含指定路径。

```sql
CREATE TABLE j_ck (doc VARCHAR2(100) CHECK (JSON_EXISTS(doc, '$.a')));
INSERT INTO j_ck VALUES ('{"a":1}');
DROP TABLE j_ck;
```

按 JSON 字段取值或过滤时，还可以使用其他 [JSON 函数](../functions/single_row_functions.md#json-函数)。取出标量值见 [JSON_VALUE](../functions/json_value.md)。
