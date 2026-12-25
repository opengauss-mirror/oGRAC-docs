# REGEXP_COUNT

## 语法

```
REGEXP_COUNT(source_char, pattern [, position [, match_param]])
```

## 用途

`REGEXP_COUNT` 返回正则表达式在源字符串中的匹配次数。需要取出匹配内容时，使用 [REGEXP_SUBSTR](regexp_substr.md)。需要取出匹配位置时，使用 [REGEXP_INSTR](regexp_instr.md)。

- `source_char`：源字符串。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

- `pattern`：正则表达式。

- `position`：开始统计的字符位置，从 1 起算。省略时从第 1 个字符开始。

- `match_param`：改变默认匹配行为。可用字符与 [REGEXP_LIKE](../conditions/pattern_matching_conditions.md) 相同。

返回匹配次数。未匹配时返回 0。`position` 超出源字符串长度时返回 0。

## 参数

- `source_char`：源字符串。

- `pattern`：正则表达式。

- `position`：开始统计的字符位置。必须大于 0。

- `match_param`：匹配参数。可以包含 `i`、`c`、`n`、`m` 和 `x`。含义见 [REGEXP_SUBSTR](regexp_substr.md)。

## 返回值

返回从 `position` 开始的匹配次数。每次匹配结束后，从下一字符继续统计。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句统计数字字符的匹配次数：

```sql
SELECT REGEXP_COUNT('A1B2', '[0-9]') FROM SYS_DUMMY;
SELECT REGEXP_COUNT('A1B2', NULL) FROM SYS_DUMMY;
```

下面的语句统计匹配次数，并过滤至少出现一次的行：

```sql
CREATE TABLE rc_demo (id INT, name VARCHAR2(40));
INSERT INTO rc_demo VALUES (1, 'abc123abc');
INSERT INTO rc_demo VALUES (2, 'xyz');
SELECT id, REGEXP_COUNT(name, 'abc') FROM rc_demo ORDER BY id;
SELECT id FROM rc_demo WHERE REGEXP_COUNT(name, 'abc') >= 1;
DROP TABLE rc_demo;
```

未匹配时返回 0。需要取出匹配位置时，使用 [REGEXP_INSTR](regexp_instr.md)。

下面的语句同时统计字母段和数字段：

```sql
CREATE TABLE rc_f (id INT, name VARCHAR2(40));
INSERT INTO rc_f VALUES (1, 'abc123abc');
INSERT INTO rc_f VALUES (2, 'xyz');
SELECT id, REGEXP_COUNT(name, 'abc'), REGEXP_COUNT(name, '[0-9]+') FROM rc_f ORDER BY id;
DROP TABLE rc_f;
```

下面的语句从指定位置开始统计，并按不区分大小写统计：

```sql
SELECT REGEXP_COUNT('abc123abc', '[a-z]+', 4) FROM SYS_DUMMY;
SELECT REGEXP_COUNT('Abc123ABC', '[a-z]+', 1, 'i') FROM SYS_DUMMY;
SELECT REGEXP_COUNT('A1B2', '[0-9]', 1, 'c') FROM SYS_DUMMY;
SELECT REGEXP_COUNT('A' || CHR(10) || 'B', '.', 1, 'n') FROM SYS_DUMMY;
SELECT REGEXP_COUNT('A' || CHR(10) || 'B', '^B', 1, 'm') FROM SYS_DUMMY;
SELECT REGEXP_COUNT('abc', '[a-z]', 1, 'x') FROM SYS_DUMMY;
```

从位置 4 开始时，前面的 `abc` 不再计入，只统计后面的字母段。`i` 使 `Abc` 和 `ABC` 都计入匹配。

下面的语句按匹配次数过滤：

```sql
CREATE TABLE rc_pos (id INT, name VARCHAR2(40));
INSERT INTO rc_pos VALUES (1, 'abc123abc');
INSERT INTO rc_pos VALUES (2, 'xyz');
SELECT id, REGEXP_COUNT(name, '[a-z]+', 4) FROM rc_pos ORDER BY id;
SELECT id FROM rc_pos WHERE REGEXP_COUNT(name, '[a-z]+') >= 2;
DROP TABLE rc_pos;
```

下面的语句演示统计表列中的匹配次数：

```sql
CREATE TABLE rc_t4 (id INT, name VARCHAR2(20));
INSERT INTO rc_t4 VALUES (1, 'ababa');
INSERT INTO rc_t4 VALUES (2, 'xyz');
SELECT id, REGEXP_COUNT(name, 'a') FROM rc_t4 ORDER BY id;
DROP TABLE rc_t4;
```

下面的语句演示从指定位置开始统计匹配次数：

```sql
SELECT REGEXP_COUNT('ababa', 'a') FROM SYS_DUMMY;
SELECT REGEXP_COUNT('ababa', 'a', 2) FROM SYS_DUMMY;
```

## 失败场景

模式不是合法正则表达式时，语句报错。下面给出失败写法，文档示例不执行该语句：

```sql
-- SELECT REGEXP_COUNT('abc', '[') FROM SYS_DUMMY;
```

未匹配时返回 0。`position` 超出源字符串长度时返回 0。任一参数为 `NULL` 时返回 `NULL`。
