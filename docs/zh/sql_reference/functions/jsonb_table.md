# JSONB_TABLE

## 语法

```
JSONB_TABLE(jsonb_expr, path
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

`JSONB_TABLE` 把 `JSONB` 值按路径展开成关系行和列。它出现在 `FROM` 子句中，用法类似表。字符 JSON 文本的展开见 [JSON_TABLE](json_table.md)。

## 参数

- `jsonb_expr`：`JSONB` 列或 `JSONB` 值。
- `path`：行路径。`'$'` 表示整个文档。
- `COLUMNS`：结果列定义。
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

- `ERROR ON ERROR`：取值失败时报错。
- `NULL ON ERROR`：列路径没有匹配到值，或列值无法转换成目标类型时，该列返回 `NULL`。省略表级子句时按该行为处理。
- `DEFAULT expr ON ERROR`：列路径没有匹配到值，或列值无法转换成目标类型时，该列返回 `expr`。`expr` 必须是常量。`jsonb_expr` 为 `NULL` 时，仍不返回行。

## 返回值

返回由 `COLUMNS` 定义的关系结果。

## 空值

`jsonb_expr` 为 `NULL` 时不返回行。路径没有匹配到值时，对应列返回 `NULL`。

## 示例

下面的语句把 `JSONB` 列展开成关系行：

```sql
CREATE TABLE jsonb_t_demo (id INT, j JSONB);
INSERT INTO jsonb_t_demo VALUES (1, '{"a":1}');
SELECT a FROM jsonb_t_demo, JSONB_TABLE(j, '$' COLUMNS (a VARCHAR2 PATH '$.a'));
SELECT a FROM jsonb_t_demo, JSONB_TABLE(j, '$' COLUMNS (a VARCHAR2(10) PATH '$.a'));
SELECT a FROM jsonb_t_demo, JSONB_TABLE(j, '$' COLUMNS (a CLOB PATH '$.a'));
DROP TABLE jsonb_t_demo;
```

下面的语句展开两列：

```sql
CREATE TABLE jsonb_t_demo2 (id INT, j JSONB);
INSERT INTO jsonb_t_demo2 VALUES (1, '{"a":1,"b":2}');
SELECT a, b FROM jsonb_t_demo2, JSONB_TABLE(j, '$' COLUMNS (a VARCHAR2(10) PATH '$.a', b VARCHAR2(10) PATH '$.b'));
DROP TABLE jsonb_t_demo2;
```

下面的语句生成行号，并把数组按 JSON 文本返回：

```sql
CREATE TABLE jsonb_t_opt (id INT, j JSONB);
INSERT INTO jsonb_t_opt VALUES (1, '{"a":1,"b":[1,2]}');
SELECT n, a FROM jsonb_t_opt, JSONB_TABLE(j, '$' COLUMNS (n FOR ORDINALITY, a VARCHAR2(10) PATH '$.a'));
SELECT a FROM jsonb_t_opt, JSONB_TABLE(j, '$' COLUMNS (a VARCHAR2(20) FORMAT JSON PATH '$.b'));
DROP TABLE jsonb_t_opt;
```

下面的语句判断路径是否存在，并在转换失败时返回空值：

```sql
CREATE TABLE jsonb_t_ex (id INT, j JSONB);
INSERT INTO jsonb_t_ex VALUES (1, '{"a":1}');
INSERT INTO jsonb_t_ex VALUES (2, '{"a":"abcdefghijk"}');
SELECT id, a, b FROM jsonb_t_ex, JSONB_TABLE(j, '$' COLUMNS (a VARCHAR2(10) EXISTS PATH '$.a', b VARCHAR2(10) EXISTS PATH '$.b')) ORDER BY id;
SELECT id, a FROM jsonb_t_ex, JSONB_TABLE(j, '$' COLUMNS (a VARCHAR2(3) PATH '$.a' NULL ON ERROR)) ORDER BY id;
SELECT id, a FROM jsonb_t_ex, JSONB_TABLE(j, '$' NULL ON ERROR COLUMNS (a VARCHAR2(10) PATH '$.a')) ORDER BY id;
DROP TABLE jsonb_t_ex;
```

下面的语句在合法 `JSONB` 值上写出表级 `ERROR ON ERROR`：

```sql
CREATE TABLE jsonb_t_ok (id INT, j JSONB);
INSERT INTO jsonb_t_ok VALUES (1, '{"a":1}');
SELECT id, a FROM jsonb_t_ok, JSONB_TABLE(j, '$' ERROR ON ERROR COLUMNS (a VARCHAR2(10) PATH '$.a'));
DROP TABLE jsonb_t_ok;
```

下面的语句在路径没有匹配到值时返回默认值：

```sql
CREATE TABLE jsonb_t_def (id INT, j JSONB);
INSERT INTO jsonb_t_def VALUES (1, '{"b":1}');
INSERT INTO jsonb_t_def VALUES (2, '{"a":1}');
SELECT t.id, j.a FROM jsonb_t_def t, JSONB_TABLE(t.j, '$' DEFAULT 'x' ON ERROR COLUMNS (a VARCHAR2(10) PATH '$.a')) j ORDER BY t.id;
DROP TABLE jsonb_t_def;
```

下面的语句在 `FORMAT JSON` 列路径没有匹配到值时返回空数组或空对象：

```sql
CREATE TABLE jsonb_t_emp (id INT, j JSONB);
INSERT INTO jsonb_t_emp VALUES (1, '{"a":1}');
SELECT b FROM jsonb_t_emp, JSONB_TABLE(j, '$' COLUMNS (b VARCHAR2(10) FORMAT JSON PATH '$.b' EMPTY ON ERROR));
SELECT b FROM jsonb_t_emp, JSONB_TABLE(j, '$' COLUMNS (b VARCHAR2(10) FORMAT JSON PATH '$.b' EMPTY ARRAY ON ERROR));
SELECT b FROM jsonb_t_emp, JSONB_TABLE(j, '$' COLUMNS (b VARCHAR2(10) FORMAT JSON PATH '$.b' EMPTY OBJECT ON ERROR));
DROP TABLE jsonb_t_emp;
```
