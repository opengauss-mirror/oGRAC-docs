# JSON_ARRAY_LENGTH

## 语法

```
JSON_ARRAY_LENGTH(json_array)
```

## 用途

`JSON_ARRAY_LENGTH` 返回 JSON 数组中的元素个数。

- `json_array`：JSON 数组文本。空数组返回 0。

输入是 JSON 对象而不是数组时，语句报错。`json_array` 为 `NULL` 时返回 `NULL`。

## 参数

- `json_array`：JSON 数组文本。空数组返回 0。

## 返回值

`JSON_ARRAY_LENGTH` 返回 JSON 数组中的元素个数。

## 空值

`json_array` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回数组长度：

```sql
SELECT JSON_ARRAY_LENGTH('[1,2]') FROM SYS_DUMMY;
SELECT JSON_ARRAY_LENGTH('[]') FROM SYS_DUMMY;
SELECT JSON_ARRAY_LENGTH('[{"a":1},{"a":2}]') FROM SYS_DUMMY;
SELECT JSON_ARRAY_LENGTH(NULL) FROM SYS_DUMMY;

CREATE TABLE jal_demo (id INT, doc VARCHAR2(200));
INSERT INTO jal_demo VALUES (1, '[1,2,3]');
INSERT INTO jal_demo VALUES (2, '[]');
SELECT id, JSON_ARRAY_LENGTH(doc) AS n FROM jal_demo ORDER BY id;
DROP TABLE jal_demo;
```

空数组返回 0。需要取出数组元素时，使用 [JSON_VALUE](json_value.md) 或 [JSON_TABLE](json_table.md)。

下面的语句按数组长度过滤：

```sql
CREATE TABLE jal_f (id INT, doc VARCHAR2(200));
INSERT INTO jal_f VALUES (1, '[1,2,3]');
INSERT INTO jal_f VALUES (2, '[]');
SELECT id FROM jal_f WHERE JSON_ARRAY_LENGTH(doc) >= 1;
DROP TABLE jal_f;
```

嵌套数组按最外层元素计数。下面的语句返回嵌套数组长度，并按长度排序：

```sql
SELECT JSON_ARRAY_LENGTH('[[1,2],[3]]') FROM SYS_DUMMY;
SELECT JSON_ARRAY_LENGTH('[1,[2,3],4]') FROM SYS_DUMMY;

CREATE TABLE jal_n (id INT, doc VARCHAR2(200));
INSERT INTO jal_n VALUES (1, '[[1,2],[3]]');
INSERT INTO jal_n VALUES (2, '[1,2,3,4]');
SELECT id, JSON_ARRAY_LENGTH(doc) FROM jal_n ORDER BY JSON_ARRAY_LENGTH(doc), id;
DROP TABLE jal_n;
```

