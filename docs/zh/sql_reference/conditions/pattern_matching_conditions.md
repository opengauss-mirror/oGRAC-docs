# 模式匹配条件

模式匹配条件比较字符数据。本章说明 `LIKE`、`REGEXP` 和 `REGEXP_LIKE`。

## LIKE 条件

`LIKE` 按模式匹配字符串。`=` 要求完全相等，`LIKE` 可以匹配一部分内容。`LIKE` 按输入字符集中的字符计算，不按字节计算。

```
expr [NOT] LIKE pattern [ESCAPE esc_char]
```

- `expr` 是被搜索的字符表达式，通常是字符列。
- `pattern` 是模式，通常是字符字面量。
- `esc_char` 是转义字符，通常是长度为 1 的字符字面量。

未指定 `ESCAPE` 时，没有默认转义字符。`expr`、`pattern` 或 `esc_char` 任一为 `NULL` 时，结果为未知。指定了转义字符时，它必须是长度为 1 的字符串。

这些表达式可以是 `CHAR`、`VARCHAR2`、`NCHAR` 或 `NVARCHAR2`。类型不同时，按 `expr` 的类型转换。`CLOB` 也可以作为 `LIKE` 的搜索值。

模式中可以包含特殊匹配字符：

- `_` 匹配恰好一个字符。
- `%` 匹配零个或多个字符。模式 `'%'` 不能匹配空值。

要用 `ESCAPE` 子句匹配真正的 `%` 或 `_`。转义字符出现在 `%` 或 `_` 之前时，该字符按普通字符解释。要搜索转义字符本身，把它写两次。只有 ASCII 的 `_` 和 `%` 被识别为模式匹配字符。

`LIKE` 区分大小写。`'ABC' LIKE 'a%'` 为假。

```sql
SELECT 1 FROM SYS_DUMMY WHERE 'abc' LIKE 'a%';
SELECT 1 FROM SYS_DUMMY WHERE 'abc' LIKE 'a_c';
SELECT 1 FROM SYS_DUMMY WHERE 'a_c' LIKE 'a\_c' ESCAPE '\';
SELECT 1 FROM SYS_DUMMY WHERE 'abc' NOT LIKE 'x%';
SELECT 1 FROM SYS_DUMMY WHERE 'abc' NOT LIKE 'a\_c' ESCAPE '\';
SELECT 1 FROM SYS_DUMMY WHERE TO_CLOB('abc') LIKE 'a%';
```

`last_name LIKE 'Ma%'` 对以 `Ma` 开头的值成立。大小写不同则不成立。`last_name LIKE 'SMITH_'` 要求 `SMITH` 后再恰好有一个字符，因此对 `SMITH` 本身不成立。

模式不以 `%` 或 `_` 开头时，优化器可能使用索引按前导字符缩小扫描范围。模式以 `%` 或 `_` 开头时，通常无法用索引缩小扫描范围。

模式不包含 `%` 时，只有两个操作数长度相同时条件才可能为真。`CHAR` 值会按列长填充空格，因此 `CHAR(6)` 中的 `'DUCK'` 与模式 `'DUCK'` 长度不同，`LIKE 'DUCK'` 为假；`LIKE 'DUCK%'` 为真。`VARCHAR2` 中的 `'DUCK'` 与 `'DUCK'` 长度相同，`LIKE 'DUCK'` 为真。

```sql
CREATE TABLE ducks (f CHAR(6), v VARCHAR2(6));
INSERT INTO ducks VALUES ('DUCK', 'DUCK');
SELECT 1 FROM ducks WHERE f LIKE 'DUCK';
SELECT 1 FROM ducks WHERE v LIKE 'DUCK';
SELECT 1 FROM ducks WHERE f LIKE 'DUCK%';
DROP TABLE ducks;
```

## REGEXP 条件

`REGEXP` 按正则表达式匹配字符串。它写在两个表达式之间，用法类似比较条件。需要指定匹配参数时，使用 `REGEXP_LIKE`。

```
expr [NOT] REGEXP pattern
```

- `expr` 是被搜索的字符表达式，通常是字符列。
- `pattern` 是正则表达式，通常是文本字面量。

`REGEXP` 默认不区分大小写。`'Abc' REGEXP '^a'` 为真。`REGEXP_LIKE` 默认区分大小写。需要区分大小写时，使用 `REGEXP_LIKE`，或在 `REGEXP_LIKE` 中写出 `'c'`。

模式中的 `.` 匹配任意一个字符。`^` 和 `$` 分别匹配字符串开头和结尾。`*` 表示前一项出现零次或多次。

`expr` 或 `pattern` 任一为 `NULL` 时，结果为未知。`WHERE` 只返回条件为真的行，因此空值行不会被 `REGEXP` 或 `NOT REGEXP` 选出。

`CLOB` 也可以作为 `REGEXP` 的搜索值。

`REGEXP` 用作条件。需要显示匹配结果时，使用 `CASE`。

```sql
SELECT 1 FROM SYS_DUMMY WHERE 'abc' REGEXP '^a';
SELECT 1 FROM SYS_DUMMY WHERE 'Abc' REGEXP '^a';
SELECT 1 FROM SYS_DUMMY WHERE 'abc' NOT REGEXP '^x';
SELECT 1 FROM SYS_DUMMY WHERE 'abc' REGEXP 'a.c';
SELECT 1 FROM SYS_DUMMY WHERE TO_CLOB('abc') REGEXP '^a';
SELECT CASE WHEN 'abc' REGEXP '^a' THEN 1 ELSE 0 END FROM SYS_DUMMY;
```

按列过滤时：

```sql
CREATE TABLE rx_op (id INT, name VARCHAR2(20));
INSERT INTO rx_op VALUES (1, 'Steven');
INSERT INTO rx_op VALUES (2, 'Alice');
SELECT id, name FROM rx_op WHERE name REGEXP '^Ste' ORDER BY id;
SELECT id, name FROM rx_op WHERE name NOT REGEXP '^Ste' ORDER BY id;
DROP TABLE rx_op;
```

`name REGEXP '^Ste'` 选出以 `Ste` 开头的姓名。`NOT REGEXP` 选出不匹配该模式的行。

## REGEXP_LIKE 条件

`REGEXP_LIKE` 按正则表达式匹配字符串。它与 `LIKE` 类似，但使用正则表达式，而不是 `LIKE` 的简单模式。

```
REGEXP_LIKE(source_char, pattern [, match_param])
```

- `source_char` 是搜索值，可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。
- `pattern` 是正则表达式，通常是文本字面量。类型与 `source_char` 不同时，按 `source_char` 的类型转换。
- `match_param` 改变默认匹配行为。

`match_param` 可以包含下列字符：

- `i`：不区分大小写。
- `c`：区分大小写。
- `n`：允许句点 `.` 匹配换行符。省略时，句点不匹配换行符。
- `m`：把源字符串按多行处理。`^` 和 `$` 分别匹配任意一行的开头和结尾。省略时，源字符串按单行处理。
- `x`：忽略模式中的空白。

`match_param` 中出现互相冲突的字符时，以后出现的字符为准。出现上述字符以外的字符时，语句报错。

省略 `match_param` 时：

- 默认区分大小写。
- 句点不匹配换行符。
- 源字符串按单行处理。

`REGEXP_LIKE` 用作条件。它不能作为选择列表中的函数调用。需要显示匹配结果时，使用 `CASE`。

```sql
SELECT 1 FROM SYS_DUMMY WHERE REGEXP_LIKE('abc', '^a');
SELECT 1 FROM SYS_DUMMY WHERE REGEXP_LIKE('Steven', '^Ste(v|ph)en$');
SELECT 1 FROM SYS_DUMMY WHERE REGEXP_LIKE('Abc', '^a', 'i');
SELECT 1 FROM SYS_DUMMY WHERE REGEXP_LIKE('Abc', '^a', 'c');
SELECT 1 FROM SYS_DUMMY WHERE REGEXP_LIKE('A' || CHR(10) || 'B', '^B', 'm');
SELECT 1 FROM SYS_DUMMY WHERE REGEXP_LIKE('A' || CHR(10) || 'B', 'A.B', 'n');
SELECT 1 FROM SYS_DUMMY WHERE REGEXP_LIKE('ab', 'a b', 'x');
SELECT CASE WHEN REGEXP_LIKE('abc', '^a') THEN 1 ELSE 0 END FROM SYS_DUMMY;
```

按列过滤时：

```sql
CREATE TABLE rx_emp (id INT, name VARCHAR2(20));
INSERT INTO rx_emp VALUES (1, 'Steven');
INSERT INTO rx_emp VALUES (2, 'Stephen');
INSERT INTO rx_emp VALUES (3, 'Alice');
SELECT id, name FROM rx_emp WHERE REGEXP_LIKE(name, '^Ste(v|ph)en$') ORDER BY id;
SELECT id, name FROM rx_emp WHERE REGEXP_LIKE(name, '^a', 'i') ORDER BY id;
DROP TABLE rx_emp;
```
