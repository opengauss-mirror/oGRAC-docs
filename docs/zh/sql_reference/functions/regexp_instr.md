# REGEXP_INSTR

## 语法

```
REGEXP_INSTR(source_char, pattern [, position [, occurrence [, return_opt [, match_param [, subexpr]]]]])
```

## 用途

`REGEXP_INSTR` 返回正则表达式在源字符串中的匹配位置。它扩展了 [INSTR](instr.md) 的能力，可以按模式而不是固定子串查找。需要取出匹配内容时，使用 [REGEXP_SUBSTR](regexp_substr.md)。需要统计匹配次数时，使用 [REGEXP_COUNT](regexp_count.md)。

- `source_char`：源字符串。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

- `pattern`：正则表达式。

- `position`：开始查找的字符位置，从 1 起算。省略时从第 1 个字符开始。

- `occurrence`：查找第几次匹配，从 1 起算。省略时查找第 1 次匹配。

- `return_opt`：`0` 返回匹配起始位置，`1` 返回匹配结束后的下一个位置。省略时返回起始位置。

- `match_param`：改变默认匹配行为。可用字符与 [REGEXP_LIKE](../conditions/pattern_matching_conditions.md) 相同。

- `subexpr`：按模式中第几个子表达式确定返回位置。`0` 使用整段匹配。

找到时返回位置，未找到时返回 0。位置从 1 开始计数。

## 参数

- `source_char`：源字符串。

- `pattern`：正则表达式。

- `position`：开始查找的字符位置。必须大于 0。

- `occurrence`：第几次匹配。必须大于 0。

- `return_opt`：返回起始位置或结束位置。只能是 `0` 或 `1`。

- `match_param`：匹配参数。可以包含 `i`、`c`、`n`、`m` 和 `x`。含义见 [REGEXP_SUBSTR](regexp_substr.md)。

- `subexpr`：子表达式编号。必须大于等于 0。

## 返回值

找到时返回匹配位置。`return_opt` 为 `0` 时返回起始位置，为 `1` 时返回匹配结束后的下一个位置。未找到时返回 0。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回第一个数字串的起始位置：

```sql
SELECT REGEXP_INSTR('500 Example Parkway', '[0-9]+') FROM SYS_DUMMY;
SELECT REGEXP_INSTR('500 Example Parkway', NULL) FROM SYS_DUMMY;
```

下面的语句返回数字子串的起始位置：

```sql
CREATE TABLE ri_demo (id INT, name VARCHAR2(40));
INSERT INTO ri_demo VALUES (1, 'abc123');
INSERT INTO ri_demo VALUES (2, 'xyz');
SELECT id, REGEXP_INSTR(name, '[0-9]+') FROM ri_demo ORDER BY id;
SELECT id FROM ri_demo WHERE REGEXP_INSTR(name, '[0-9]+') > 0;
DROP TABLE ri_demo;
```

未匹配时返回 0。需要统计匹配次数时，使用 [REGEXP_COUNT](regexp_count.md)。

下面的语句同时返回匹配位置和匹配次数：

```sql
CREATE TABLE ri_f (id INT, name VARCHAR2(40));
INSERT INTO ri_f VALUES (1, 'abc123');
INSERT INTO ri_f VALUES (2, 'xyz');
SELECT id, REGEXP_INSTR(name, '[0-9]+'), REGEXP_COUNT(name, '[0-9]') FROM ri_f ORDER BY id;
DROP TABLE ri_f;
```

下面的语句返回第二次匹配的起始位置和结束位置：

```sql
SELECT REGEXP_INSTR('abc123abc', '[a-z]+', 1, 2) FROM SYS_DUMMY;
SELECT REGEXP_INSTR('abc123abc', '[a-z]+', 1, 2, 1) FROM SYS_DUMMY;
```

第二次字母段从位置 7 开始，结束后的下一个位置是 10。

下面的语句按子表达式返回起始位置和结束位置：

```sql
SELECT REGEXP_INSTR('1234567890', '(123)(4(56)(78))', 1, 1, 0, 'i', 1) FROM SYS_DUMMY;
SELECT REGEXP_INSTR('1234567890', '(123)(4(56)(78))', 1, 1, 1, 'i', 1) FROM SYS_DUMMY;
SELECT REGEXP_INSTR('1234567890', '(123)(4(56)(78))', 1, 1, 0, 'i', 4) FROM SYS_DUMMY;
SELECT REGEXP_INSTR('A' || CHR(10) || 'B', '.', 1, 2, 0, 'n') FROM SYS_DUMMY;
SELECT REGEXP_INSTR('A' || CHR(10) || 'B', '^B', 1, 1, 0, 'm') FROM SYS_DUMMY;
```

第 1 个子表达式 `123` 的起始位置是 1，结束后的下一个位置是 4。

下面的语句按第二次匹配位置过滤：

```sql
CREATE TABLE ri_occ (id INT, name VARCHAR2(40));
INSERT INTO ri_occ VALUES (1, 'abc123abc');
INSERT INTO ri_occ VALUES (2, 'abc');
SELECT id, REGEXP_INSTR(name, '[a-z]+', 1, 2) FROM ri_occ ORDER BY id;
SELECT id FROM ri_occ WHERE REGEXP_INSTR(name, '[a-z]+', 1, 2) > 0;
DROP TABLE ri_occ;
```

## 失败场景

模式不是合法正则表达式时，语句报错。下面给出失败写法，文档示例不执行该语句：

```sql
-- SELECT REGEXP_INSTR('abc', '[') FROM SYS_DUMMY;
```

未匹配时返回 0。需要取出匹配子串时，使用 [REGEXP_SUBSTR](regexp_substr.md)。需要统计匹配次数时，使用 [REGEXP_COUNT](regexp_count.md)。
