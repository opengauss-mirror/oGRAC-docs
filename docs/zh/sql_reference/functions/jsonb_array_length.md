# JSONB_ARRAY_LENGTH

## 语法

```
JSONB_ARRAY_LENGTH(jsonb_expr)
```

## 用途

`JSONB_ARRAY_LENGTH` 返回 `JSONB` 数组的元素个数。参数必须是 JSON 数组。

## 参数

- `jsonb_expr`：`JSONB` 数组。

## 返回值

返回数组元素个数。

## 空值

`jsonb_expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句在 `JSONB` 列上调用该函数：

```sql
CREATE TABLE jsonb_array_length_demo (id INT, j JSONB);
INSERT INTO jsonb_array_length_demo VALUES (1, '{"a":1}');
INSERT INTO jsonb_array_length_demo VALUES (2, '[1,2,3]');
SELECT id, JSONB_ARRAY_LENGTH(j) FROM jsonb_array_length_demo WHERE id = 2;
DROP TABLE jsonb_array_length_demo;
```

下面的语句再次读取同一类 `JSONB` 值：

```sql
CREATE TABLE jsonb_array_length_demo2 (id INT, j JSONB);
INSERT INTO jsonb_array_length_demo2 VALUES (1, '{"a":1}');
INSERT INTO jsonb_array_length_demo2 VALUES (2, '[1,2,3]');
SELECT id, JSONB_ARRAY_LENGTH(j) FROM jsonb_array_length_demo2 WHERE id = 2;
DROP TABLE jsonb_array_length_demo2;
```

