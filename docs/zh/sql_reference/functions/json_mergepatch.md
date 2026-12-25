# JSON_MERGEPATCH

## 语法

```
JSON_MERGEPATCH(json_text, patch
  [RETURNING { VARCHAR2 [(size)] | CLOB }]
  [{ NULL | ERROR } ON ERROR])
```

## 用途

`JSON_MERGEPATCH` 按补丁文本合并 JSON 对象。

- `json_text`：源 JSON 对象。

- `patch`：补丁对象。补丁中的新键会加入结果，已有键会被补丁值覆盖。补丁中某个键的值为 JSON `null` 时，结果中删除该键。

- `RETURNING`：指定返回类型。可写 `VARCHAR2`、`VARCHAR2(size)` 或 `CLOB`。省略时返回 `VARCHAR2`。

- `NULL ON ERROR`：合并失败时返回 `NULL`。这是默认行为。

- `ERROR ON ERROR`：合并失败时报错。

返回合并后的 JSON 文本。

## 参数

- `json_text`：源 JSON 对象。

- `patch`：补丁对象。补丁中的新键会加入结果，已有键会被补丁值覆盖。补丁中某个键的值为 JSON `null` 时，结果中删除该键。

- `RETURNING`：指定返回类型。可写 `VARCHAR2`、`VARCHAR2(size)` 或 `CLOB`。省略时返回 `VARCHAR2`。

- `NULL ON ERROR`：合并失败时返回 `NULL`。这是默认行为。

- `ERROR ON ERROR`：合并失败时报错。

## 返回值

返回合并后的 JSON 文本。

## 空值

源对象或补丁为 `NULL` 时返回 `NULL`。

## 示例

下面的语句合并补丁，并删除补丁中值为 `null` 的键：

```sql
SELECT JSON_MERGEPATCH('{"a":1}', '{"b":2}') FROM SYS_DUMMY;
SELECT JSON_MERGEPATCH('{"a":1,"b":2}', '{"b":9,"c":3}') FROM SYS_DUMMY;
SELECT JSON_MERGEPATCH('{"a":1,"b":2}', '{"b":null}') FROM SYS_DUMMY;
SELECT JSON_MERGEPATCH('{"a":1}', '{"b":2}' RETURNING CLOB) FROM SYS_DUMMY;
SELECT JSON_MERGEPATCH('{"a":1}', '{"b":2}' RETURNING VARCHAR2) FROM SYS_DUMMY;
SELECT JSON_MERGEPATCH('{"a":1}', '{"b":2}' RETURNING VARCHAR2(50)) FROM SYS_DUMMY;
SELECT JSON_MERGEPATCH('{"a":1}', '{"b":2}' NULL ON ERROR) FROM SYS_DUMMY;
SELECT JSON_MERGEPATCH('notjson', '{"b":2}' NULL ON ERROR) FROM SYS_DUMMY;
-- SELECT JSON_MERGEPATCH('notjson', '{"b":2}' ERROR ON ERROR) FROM SYS_DUMMY;

CREATE TABLE jmp_demo (id INT, doc VARCHAR2(200));
INSERT INTO jmp_demo VALUES (1, '{"name":"A","age":10}');
SELECT JSON_MERGEPATCH(doc, '{"age":11,"city":"X"}') FROM jmp_demo;
DROP TABLE jmp_demo;
```

下面的语句先合并补丁，再取出合并后的标量：

```sql
CREATE TABLE jmp_f (id INT, doc VARCHAR2(200));
INSERT INTO jmp_f VALUES (1, '{"name":"A","age":10}');
SELECT JSON_VALUE(JSON_MERGEPATCH(doc, '{"age":11}'), '$.age') FROM jmp_f;
DROP TABLE jmp_f;
```

