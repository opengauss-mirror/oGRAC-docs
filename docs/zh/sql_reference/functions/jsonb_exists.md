# JSONB_EXISTS

## 语法

```
JSONB_EXISTS(jsonb_expr, path [, TRUE ON ERROR | FALSE ON ERROR])
```

## 用途

`JSONB_EXISTS` 判断 `JSONB` 值中是否存在指定路径。存在时返回真，否则返回假。字符 JSON 文本的判断见 [JSON_EXISTS](json_exists.md)。

## 参数

- `jsonb_expr`：`JSONB` 列或 `JSONB` 值。
- `path`：JSON 路径。
- `TRUE ON ERROR`：判断失败时返回真。
- `FALSE ON ERROR`：判断失败时返回假。省略错误处理子句时，判断失败返回假。

## 返回值

路径存在时返回真，否则返回假。

## 空值

`jsonb_expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句在 `JSONB` 列上调用该函数：

```sql
CREATE TABLE jsonb_exists_demo (id INT, j JSONB);
INSERT INTO jsonb_exists_demo VALUES (1, '{"a":1}');
INSERT INTO jsonb_exists_demo VALUES (2, '[1,2,3]');
SELECT id, JSONB_EXISTS(j, '$.a') FROM jsonb_exists_demo WHERE id = 1;
DROP TABLE jsonb_exists_demo;
```

下面的语句写出错误处理子句：

```sql
CREATE TABLE jsonb_exists_opt (id INT, j JSONB);
INSERT INTO jsonb_exists_opt VALUES (1, '{"a":1}');
SELECT JSONB_EXISTS(j, '$.a' TRUE ON ERROR) FROM jsonb_exists_opt;
SELECT JSONB_EXISTS(j, '$.a' FALSE ON ERROR) FROM jsonb_exists_opt;
DROP TABLE jsonb_exists_opt;
```
