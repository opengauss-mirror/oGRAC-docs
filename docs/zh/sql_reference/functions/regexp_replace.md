# REGEXP_REPLACE

## 语法

```
REGEXP_REPLACE(source_char, pattern [, replace_string [, position [, occurrence [, match_param]]]])
```

## 用途

`REGEXP_REPLACE` 用替换字符串替换源字符串中匹配正则表达式的内容。它扩展了 [REPLACE](replace.md) 的能力，可以按模式而不是固定文本进行替换。

- `source_char`：源字符串。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

- `pattern`：正则表达式。

- `replace_string`：替换文本。省略时删除匹配内容。

- `position`：开始查找的字符位置，从 1 起算。省略时从第 1 个字符开始。该位置之前的内容保持不变。

- `occurrence`：替换第几次匹配。省略或写成 `0` 时替换全部匹配。

- `match_param`：改变默认匹配行为。可用字符与 [REGEXP_LIKE](../conditions/pattern_matching_conditions.md) 相同。

返回替换后的字符串。`source_char` 为 `NULL` 时返回 `NULL`。

## 参数

- `source_char`：源字符串。

- `pattern`：正则表达式。

- `replace_string`：替换文本。省略时删除匹配内容。

- `position`：开始查找的字符位置。必须大于 0。

- `occurrence`：第几次匹配。`0` 表示替换全部匹配。大于 0 时只替换该次匹配。

- `match_param`：匹配参数。可以包含 `i`、`c`、`n`、`m` 和 `x`。含义见 [REGEXP_SUBSTR](regexp_substr.md)。

## 返回值

返回替换后的字符串。没有匹配时返回原字符串。

## 空值

`source_char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句按正则替换匹配内容：

```sql
SELECT REGEXP_REPLACE('500 Example Parkway', '[0-9]+', '600') FROM SYS_DUMMY;
SELECT REGEXP_REPLACE('abc123', '[0-9]', '') FROM SYS_DUMMY;
SELECT REGEXP_REPLACE('abc123', '[0-9]+') FROM SYS_DUMMY;
```

省略替换文本时，匹配内容被删除。

下面的语句按正则替换数字，并删除未匹配行中的数字：

```sql
CREATE TABLE rr_demo (id INT, name VARCHAR2(40));
INSERT INTO rr_demo VALUES (1, 'abc123');
INSERT INTO rr_demo VALUES (2, 'xyz');
SELECT id, REGEXP_REPLACE(name, '[0-9]+', 'N') FROM rr_demo ORDER BY id;
SELECT id, REGEXP_REPLACE(name, '[0-9]', '') FROM rr_demo ORDER BY id;
DROP TABLE rr_demo;
```

下面的语句先替换数字，再按替换结果过滤：

```sql
CREATE TABLE rr_f (id INT, name VARCHAR2(40));
INSERT INTO rr_f VALUES (1, 'abc123');
INSERT INTO rr_f VALUES (2, 'xyz');
SELECT id FROM rr_f WHERE REGEXP_REPLACE(name, '[0-9]+', 'N') = 'abcN';
DROP TABLE rr_f;
```

下面的语句只替换第二次匹配，或替换全部匹配：

```sql
SELECT REGEXP_REPLACE('abc123abc456', '[0-9]+', 'X', 1, 2) FROM SYS_DUMMY;
SELECT REGEXP_REPLACE('abc123abc456', '[0-9]+', 'X', 1, 0) FROM SYS_DUMMY;
SELECT REGEXP_REPLACE('Abc123', '[a-z]+', 'Y', 1, 1, 'i') FROM SYS_DUMMY;
SELECT REGEXP_REPLACE('Abc123', '[a-z]+', 'Y', 1, 1, 'c') FROM SYS_DUMMY;
SELECT REGEXP_REPLACE('A' || CHR(10) || 'B', '.', 'X', 1, 0, 'n') FROM SYS_DUMMY;
SELECT REGEXP_REPLACE('A' || CHR(10) || 'B', '^B', 'X', 1, 1, 'm') FROM SYS_DUMMY;
```

`occurrence` 为 `2` 时只替换第二次数字段。`occurrence` 为 `0` 时替换全部数字段。`i` 使第一次字母段按不区分大小写匹配。

下面的语句只替换第二次数字段，并按结果过滤：

```sql
CREATE TABLE rr_occ (id INT, name VARCHAR2(40));
INSERT INTO rr_occ VALUES (1, 'abc123abc456');
INSERT INTO rr_occ VALUES (2, 'abc123');
SELECT id, REGEXP_REPLACE(name, '[0-9]+', 'X', 1, 2) FROM rr_occ ORDER BY id;
SELECT id FROM rr_occ WHERE REGEXP_REPLACE(name, '[0-9]+', 'X', 1, 0) LIKE '%X%X%';
DROP TABLE rr_occ;
```

下面的语句演示替换匹配到的文本：

```sql
SELECT REGEXP_REPLACE('abc123', '[0-9]', 'x') FROM SYS_DUMMY;
```

## 失败场景

模式不是合法正则表达式时，语句报错。下面给出失败写法，文档示例不执行该语句：

```sql
-- SELECT REGEXP_REPLACE('abc', '[', 'x') FROM SYS_DUMMY;
```

未匹配时返回原字符串。`occurrence` 为 `0` 时替换全部匹配。需要只查看匹配内容而不替换时，使用 [REGEXP_SUBSTR](regexp_substr.md)。
