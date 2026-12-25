# JSONB_MERGEPATCH

## 语法

```
JSONB_MERGEPATCH(jsonb_expr, patch
  [RETURNING { VARCHAR2 [(size)] | CLOB }]
  [{ NULL | ERROR } ON ERROR])
```

## 用途

`JSONB_MERGEPATCH` 按补丁合并 `JSONB` 值，并返回合并后的结果。字符 JSON 文本的合并见 [JSON_MERGEPATCH](json_mergepatch.md)。

## 参数

- `jsonb_expr`：`JSONB` 列或 `JSONB` 值。
- `patch`：补丁 JSON。
- `RETURNING`：指定返回类型。可写 `VARCHAR2`、`VARCHAR2(size)` 或 `CLOB`。省略时返回 `VARCHAR2`。
- `NULL ON ERROR`：合并失败时返回 `NULL`。这是默认行为。
- `ERROR ON ERROR`：合并失败时报错。

## 返回值

返回合并后的 JSON 文本。

## 空值

`jsonb_expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句按补丁合并 `JSONB` 值：

```sql
CREATE TABLE jsonb_mp_demo (id INT, j JSONB);
INSERT INTO jsonb_mp_demo VALUES (1, '{"a":1}');
SELECT id, JSONB_MERGEPATCH(j, '{"b":2}') FROM jsonb_mp_demo;
DROP TABLE jsonb_mp_demo;
```

下面的语句指定返回类型和错误处理：

```sql
CREATE TABLE jsonb_mp_opt (id INT, j JSONB);
INSERT INTO jsonb_mp_opt VALUES (1, '{"a":1,"b":[1,2]}');
SELECT JSONB_MERGEPATCH(j, '{"c":3}' RETURNING VARCHAR2) FROM jsonb_mp_opt;
SELECT JSONB_MERGEPATCH(j, '{"c":3}' RETURNING VARCHAR2(50)) FROM jsonb_mp_opt;
SELECT JSONB_MERGEPATCH(j, '{"c":3}' RETURNING CLOB) FROM jsonb_mp_opt;
SELECT JSONB_MERGEPATCH(j, '{"c":3}' NULL ON ERROR) FROM jsonb_mp_opt;
SELECT JSONB_MERGEPATCH(j, '{"c":3}' ERROR ON ERROR) FROM jsonb_mp_opt;
DROP TABLE jsonb_mp_opt;
```
