# JSONB_VALUE

## 语法

```
JSONB_VALUE(jsonb_expr, path
  [RETURNING { VARCHAR2 [(size)] | CLOB }]
  [{ NULL | ERROR } ON ERROR]
  [{ NULL | ERROR } ON EMPTY])
```

## 用途

`JSONB_VALUE` 按路径从 `JSONB` 值中取出标量。`JSONB` 列的保存方式见 [JSON 数据](../basic_elements/data_types.md#json-数据)。字符 JSON 文本的取值见 [JSON_VALUE](json_value.md)。

## 参数

- `jsonb_expr`：`JSONB` 列或 `JSONB` 值。
- `path`：JSON 路径。
- `RETURNING`：指定返回类型。可写 `VARCHAR2`、`VARCHAR2(size)` 或 `CLOB`。省略时返回 `VARCHAR2`。
- `NULL ON ERROR`：取值失败时返回 `NULL`。这是默认行为。
- `ERROR ON ERROR`：取值失败时报错。
- `NULL ON EMPTY`：路径没有匹配到值时返回 `NULL`。
- `ERROR ON EMPTY`：路径没有匹配到值时报错。

## 返回值

返回路径上的标量值。

## 空值

`jsonb_expr` 为 `NULL` 时返回 `NULL`。路径没有匹配到值时，默认返回 `NULL`。

## 示例

下面的语句在 `JSONB` 列上调用该函数：

```sql
CREATE TABLE jsonb_value_demo (id INT, j JSONB);
INSERT INTO jsonb_value_demo VALUES (1, '{"a":1}');
INSERT INTO jsonb_value_demo VALUES (2, '[1,2,3]');
SELECT id, JSONB_VALUE(j, '$.a') FROM jsonb_value_demo WHERE id = 1;
DROP TABLE jsonb_value_demo;
```

下面的语句指定返回类型，并处理路径为空：

```sql
CREATE TABLE jsonb_value_opt (id INT, j JSONB);
INSERT INTO jsonb_value_opt VALUES (1, '{"a":1}');
SELECT JSONB_VALUE(j, '$.a' RETURNING VARCHAR2) FROM jsonb_value_opt;
SELECT JSONB_VALUE(j, '$.a' RETURNING VARCHAR2(10)) FROM jsonb_value_opt;
SELECT JSONB_VALUE(j, '$.a' RETURNING CLOB) FROM jsonb_value_opt;
SELECT JSONB_VALUE(j, '$.a' NULL ON ERROR) FROM jsonb_value_opt;
SELECT JSONB_VALUE(j, '$.missing' NULL ON EMPTY) FROM jsonb_value_opt;
DROP TABLE jsonb_value_opt;
```
