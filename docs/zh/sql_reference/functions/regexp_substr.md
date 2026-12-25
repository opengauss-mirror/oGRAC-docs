# REGEXP_SUBSTR

## 语法

```
REGEXP_SUBSTR(source_char, pattern [, position [, occurrence [, match_param [, subexpr]]]])
```

## 用途

`REGEXP_SUBSTR` 返回正则表达式在源字符串中匹配到的子串。它扩展了 [SUBSTR](substr.md) 的能力，可以按模式而不是固定位置截取。需要匹配位置时，使用 [REGEXP_INSTR](regexp_instr.md)。需要统计匹配次数时，使用 [REGEXP_COUNT](regexp_count.md)。

- `source_char`：源字符串。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

- `pattern`：正则表达式。通常是文本字面量。

- `position`：开始查找的字符位置，从 1 起算。省略时从第 1 个字符开始。

- `occurrence`：返回第几次匹配，从 1 起算。省略时返回第 1 次匹配。查找第 2 次及以后的匹配时，从上一处匹配结束后的下一个字符继续。

- `match_param`：改变默认匹配行为。可用字符与 [REGEXP_LIKE](../conditions/pattern_matching_conditions.md) 相同。

- `subexpr`：返回模式中第几个子表达式。`0` 返回整段匹配。取值从 0 起算。

返回匹配子串。未匹配时返回 `NULL`。`source_char` 为 `NULL` 时返回 `NULL`。

## 参数

- `source_char`：源字符串。

- `pattern`：正则表达式。

- `position`：开始查找的字符位置。必须大于 0。

- `occurrence`：第几次匹配。必须大于 0。

- `match_param`：匹配参数。可以包含：

  - `i`：不区分大小写。
  - `c`：区分大小写。
  - `n`：允许句点 `.` 匹配换行符。
  - `m`：按多行处理。`^` 和 `$` 分别匹配任意一行的开头和结尾。
  - `x`：忽略模式中的空白。

  互相冲突的字符以后出现的为准。出现上述字符以外的字符时，语句报错。省略时默认区分大小写，句点不匹配换行符，源字符串按单行处理。

- `subexpr`：子表达式编号。`0` 返回整段匹配。模式中没有对应子表达式时返回 `NULL`。

## 返回值

返回匹配到的子串。指定 `subexpr` 时，返回该子表达式匹配到的内容。

## 空值

未匹配时返回 `NULL`。`source_char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回第一个匹配子串：

```sql
SELECT REGEXP_SUBSTR('500 Example Parkway', '[0-9]+') FROM SYS_DUMMY;
SELECT REGEXP_SUBSTR('abc123', '[a-z]+') FROM SYS_DUMMY;
SELECT REGEXP_SUBSTR('abc', '[0-9]+') FROM SYS_DUMMY;
SELECT REGEXP_SUBSTR('500 Example Parkway', NULL) FROM SYS_DUMMY;
```

下面的语句取出第一个数字子串：

```sql
CREATE TABLE rs_demo (id INT, name VARCHAR2(40));
INSERT INTO rs_demo VALUES (1, '500 Example');
INSERT INTO rs_demo VALUES (2, 'abc');
SELECT id, REGEXP_SUBSTR(name, '[0-9]+') FROM rs_demo ORDER BY id;
SELECT id FROM rs_demo WHERE REGEXP_SUBSTR(name, '[0-9]+') IS NOT NULL;
DROP TABLE rs_demo;
```

下面的语句取出数字子串后，再统计匹配次数：

```sql
CREATE TABLE rs_f (id INT, name VARCHAR2(40));
INSERT INTO rs_f VALUES (1, 'abc123def');
INSERT INTO rs_f VALUES (2, 'xyz');
SELECT id, REGEXP_SUBSTR(name, '[0-9]+'), REGEXP_COUNT(name, '[0-9]+') FROM rs_f ORDER BY id;
DROP TABLE rs_f;
```

下面的语句返回第二次匹配、从指定位置开始的匹配，以及不区分大小写的匹配：

```sql
SELECT REGEXP_SUBSTR('abc123abc', '[a-z]+', 1, 2) FROM SYS_DUMMY;
SELECT REGEXP_SUBSTR('abc123abc', '[a-z]+', 4) FROM SYS_DUMMY;
SELECT REGEXP_SUBSTR('Abc123ABC', '[a-z]+', 1, 1, 'i') FROM SYS_DUMMY;
SELECT REGEXP_SUBSTR('Abc123', '[a-z]+', 1, 1, 'c') FROM SYS_DUMMY;
SELECT REGEXP_SUBSTR('A' || CHR(10) || 'B', '^B', 1, 1, 'm') FROM SYS_DUMMY;
SELECT REGEXP_SUBSTR('500 Example Parkway, Redwood Shores, CA', ',[^,]+,') FROM SYS_DUMMY;
```

`REGEXP_SUBSTR('abc123abc', '[a-z]+', 1, 2)` 返回第二次出现的字母段 `abc`。从位置 4 开始查找时，跳过前面的 `abc` 和数字，返回后面的字母段。

下面的语句返回指定子表达式：

```sql
SELECT REGEXP_SUBSTR('1234567890', '(123)(4(56)(78))', 1, 1, 'i', 1) FROM SYS_DUMMY;
SELECT REGEXP_SUBSTR('1234567890', '(123)(4(56)(78))', 1, 1, 'i', 4) FROM SYS_DUMMY;
```

第 1 个子表达式返回 `123`。第 4 个子表达式返回 `78`。

下面的语句按第二次匹配结果过滤：

```sql
CREATE TABLE rs_occ (id INT, name VARCHAR2(40));
INSERT INTO rs_occ VALUES (1, 'abc123abc');
INSERT INTO rs_occ VALUES (2, 'abc');
SELECT id, REGEXP_SUBSTR(name, '[a-z]+', 1, 2) FROM rs_occ ORDER BY id;
SELECT id FROM rs_occ WHERE REGEXP_SUBSTR(name, '[a-z]+', 1, 2) IS NOT NULL;
DROP TABLE rs_occ;
```

## 失败场景

模式不是合法正则表达式时，语句报错。下面给出失败写法，文档示例不执行该语句：

```sql
-- SELECT REGEXP_SUBSTR('abc', '[') FROM SYS_DUMMY;
```

`position` 和 `occurrence` 必须大于 0。`match_param` 只能包含 `i`、`c`、`n`、`m` 和 `x`。未匹配时返回 `NULL`，不会报错。
