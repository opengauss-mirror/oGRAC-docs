# JSON_TABLE

## 语法

```
JSON_TABLE(json_text [FORMAT JSON], path
  [ { ERROR | NULL } ON ERROR
  | DEFAULT expr ON ERROR ]
  COLUMNS (
    { column_name FOR ORDINALITY
    | column_name datatype [FORMAT JSON] [EXISTS] PATH column_path
      [ { ERROR | NULL | EMPTY | EMPTY ARRAY | EMPTY OBJECT } ON ERROR ] }
    [, ...]
  ))
```

## 用途

`JSON_TABLE` 把 JSON 文本按路径展开成关系行和列。它出现在 `FROM` 子句中，用法类似表。查询 JSON 标量、对象或数组时，也可以使用 [JSON_VALUE](json_value.md) 和 [JSON_QUERY](json_query.md)。在查询中的位置见 [SELECT](../statements/select.md)。

- `json_text`：JSON 文本。可以是字面量，也可以是表中的字符列。

- `path`：行路径。`'$'` 表示整个文档。`'$[*]'` 表示数组中的每个元素各生成一行。

- `COLUMNS`：定义结果列。结果列名由 `column_name` 指定，查询中按这些列名引用。

- `FOR ORDINALITY`：生成从 1 开始的行号列。

- `datatype`：结果列类型。可用 `VARCHAR2`、`VARCHAR2(size)` 和 `CLOB`。

- `FORMAT JSON`：把对象或数组按 JSON 文本返回。

- `EXISTS`：路径存在时返回真，否则返回假。

- `PATH column_path`：从当前行中取值的路径。

- `ERROR ON ERROR`：列值无法转换成目标类型时，语句报错。

- `NULL ON ERROR`：列值无法转换成目标类型时，该列返回 `NULL`。省略 `ON ERROR` 时，转换失败也返回 `NULL`。

- `EMPTY ON ERROR` 或 `EMPTY ARRAY ON ERROR`：`FORMAT JSON` 列取值失败时返回空数组 `[]`。

- `EMPTY OBJECT ON ERROR`：`FORMAT JSON` 列取值失败时返回空对象 `{}`。

路径之后、`COLUMNS` 之前也可以写出表级错误处理子句：

- `ERROR ON ERROR`：文本不是合法 JSON 时报错。
- `NULL ON ERROR`：文本不是合法 JSON 时不返回行。省略表级子句时按该行为处理。
- `DEFAULT expr ON ERROR`：列路径没有匹配到值，或列值无法转换成目标类型时，该列返回 `expr`。`expr` 必须是常量。文本不是合法 JSON 或 `json_text` 为 `NULL` 时，仍不返回行。

文本不是合法 JSON 时，不返回行。省略表级 `DEFAULT expr ON ERROR` 时，路径没有匹配到值，对应列返回 `NULL`。`json_text` 为 `NULL` 时，不返回行。

`json_text` 后面可以写出 `FORMAT JSON`，声明该表达式已经是 JSON 文本。

`JSON_TABLE` 可以写别名，也可以与其他表连接。需要按表中每一行的 JSON 列展开时，把该列写进 `JSON_TABLE`。展开后可以在 `WHERE` 中按结果列过滤。

## 参数

- `json_text`：JSON 文本，或能计算出 JSON 文本的表达式。

- `path`：行路径。

- `column_name`：结果列名。

- `datatype`：结果列类型。

- `column_path`：列路径。

## 返回值

返回由 `COLUMNS` 定义的关系结果。数组行路径会为每个元素返回一行。对象路径通常返回一行。

## 空值

`json_text` 为 `NULL` 或不是合法 JSON 时，不返回行。列路径没有匹配到值，或匹配到 JSON `null` 时，该列返回 `NULL`。

非法 JSON 与列转换失败的处理不同：非法 JSON 不返回行；列值超出目标长度时，默认该列返回 `NULL`，写出 `ERROR ON ERROR` 时报错。

## 示例

下面的语句把 JSON 对象展开成列：

```sql
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (a VARCHAR2 PATH '$.a'));
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (a VARCHAR2(10) PATH '$.a'));
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (a CLOB PATH '$.a'));
SELECT * FROM JSON_TABLE('{"a":1,"b":2}', '$' COLUMNS (a VARCHAR2(10) PATH '$.a', b VARCHAR2(10) PATH '$.b'));
SELECT * FROM JSON_TABLE('{"a":{"b":2}}', '$' COLUMNS (a VARCHAR2(20) FORMAT JSON PATH '$.a'));
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (a VARCHAR2(10) PATH '$.b'));
```

下面的语句把 JSON 数组展开成多行，并生成行号：

```sql
SELECT * FROM JSON_TABLE('[{"a":1},{"a":2}]', '$[*]' COLUMNS (n FOR ORDINALITY, a VARCHAR2(10) PATH '$.a'));
```

下面的语句判断路径是否存在，处理转换失败，并按表中的 JSON 列展开：

```sql
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (a VARCHAR2(10) EXISTS PATH '$.a', b VARCHAR2(10) EXISTS PATH '$.b'));
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (a VARCHAR2(10) PATH '$.a' NULL ON ERROR));
SELECT * FROM JSON_TABLE('{"a":"abcdefghijk"}', '$' COLUMNS (a VARCHAR2(3) PATH '$.a' NULL ON ERROR));
SELECT * FROM JSON_TABLE('not json', '$' COLUMNS (a VARCHAR2(10) PATH '$.a'));

CREATE TABLE jt_demo (id INT, doc VARCHAR2(200));
INSERT INTO jt_demo VALUES (1, '{"a":1}');
INSERT INTO jt_demo VALUES (2, '{"a":2}');
SELECT t.id, j.a
FROM jt_demo t, JSON_TABLE(t.doc, '$' COLUMNS (a VARCHAR2(10) PATH '$.a')) j;
SELECT t.id, j.a
FROM jt_demo t, JSON_TABLE(t.doc, '$' COLUMNS (a VARCHAR2(10) PATH '$.a')) j
WHERE j.a = '2';
DROP TABLE jt_demo;
```

下面的语句把展开结果与普通表连接，并按行号排序：

```sql
CREATE TABLE jt_dept (id INT, dept_id INT);
INSERT INTO jt_dept VALUES (1, 10);
INSERT INTO jt_dept VALUES (2, 20);
SELECT d.dept_id, j.n, j.a
FROM jt_dept d,
     JSON_TABLE('[{"a":1},{"a":2}]', '$[*]' COLUMNS (n FOR ORDINALITY, a VARCHAR2(10) PATH '$.a')) j
WHERE d.id = 1
ORDER BY j.n;
DROP TABLE jt_dept;
```

## 失败和空值场景

非法 JSON 不返回行。路径没有匹配到值时，对应列返回 `NULL`。列值超出目标长度时，默认该列返回 `NULL`。

```sql
SELECT * FROM JSON_TABLE('not json', '$' COLUMNS (a VARCHAR2(10) PATH '$.a'));
SELECT * FROM JSON_TABLE(NULL, '$' COLUMNS (a VARCHAR2(10) PATH '$.a'));
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (b VARCHAR2(10) PATH '$.b'));
SELECT * FROM JSON_TABLE('{"a":1}', '$' ERROR ON ERROR COLUMNS (a VARCHAR2(10) PATH '$.a'));
SELECT * FROM JSON_TABLE('not json', '$' NULL ON ERROR COLUMNS (a VARCHAR2(10) PATH '$.a'));
-- SELECT * FROM JSON_TABLE('not json', '$' ERROR ON ERROR COLUMNS (a VARCHAR2(10) PATH '$.a'));
```

第一条和第二条不返回行。第三条返回一行，`b` 为空。需要在转换失败时报错时，写出 `ERROR ON ERROR`。

下面的语句在路径没有匹配到值或列值超出目标长度时返回默认值：

```sql
SELECT * FROM JSON_TABLE('{"b":1}', '$' DEFAULT 'x' ON ERROR COLUMNS (a VARCHAR2(10) PATH '$.a'));
SELECT * FROM JSON_TABLE('{"a":"abcdefghijk"}', '$' DEFAULT 'x' ON ERROR COLUMNS (a VARCHAR2(3) PATH '$.a'));
SELECT * FROM JSON_TABLE('{"a":1}' FORMAT JSON, '$' COLUMNS (a VARCHAR2(10) PATH '$.a'));
```

下面的语句在 `FORMAT JSON` 列路径没有匹配到值时返回空数组或空对象：

```sql
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (b VARCHAR2(10) FORMAT JSON PATH '$.b' EMPTY ON ERROR));
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (b VARCHAR2(10) FORMAT JSON PATH '$.b' EMPTY ARRAY ON ERROR));
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (b VARCHAR2(10) FORMAT JSON PATH '$.b' EMPTY OBJECT ON ERROR));
```
