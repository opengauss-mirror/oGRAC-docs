# REPLACE

## 语法

```
REPLACE(char, search_string [, replacement_string])
```

## 用途

`REPLACE` 把字符串中出现的指定子串全部替换为另一子串。按正则替换时使用 [REGEXP_REPLACE](regexp_replace.md)。

- `char`：源字符串。

- `search_string`：被替换的子串。

- `replacement_string`：替换后的子串。省略时删除匹配内容。

返回替换后的字符串。`char` 为 `NULL` 时返回 `NULL`。`search_string` 未出现时返回原字符串。

## 参数

- `char`：源字符串。

- `search_string`：被替换的子串。

- `replacement_string`：替换后的子串。省略时删除匹配内容。

## 返回值

返回替换后的字符串。`search_string` 未出现时返回原字符串。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句替换或删除指定子串：

```sql
SELECT REPLACE('abc', 'b', 'x') FROM SYS_DUMMY;
SELECT REPLACE('abcabc', 'bc', 'X') FROM SYS_DUMMY;
SELECT REPLACE('abc', 'b') FROM SYS_DUMMY;
```

下面的语句替换或删除指定子串：

```sql
CREATE TABLE repl_demo (id INT, name VARCHAR2(20));
INSERT INTO repl_demo VALUES (1, 'abc');
INSERT INTO repl_demo VALUES (2, 'xyz');
SELECT id, REPLACE(name, 'b', 'x') FROM repl_demo ORDER BY id;
SELECT id, REPLACE(name, 'x') FROM repl_demo ORDER BY id;
DROP TABLE repl_demo;
```

`search_string` 未出现时返回原字符串。下面的语句按替换结果过滤：

```sql
SELECT REPLACE('abc', 'z', 'x') FROM SYS_DUMMY;
SELECT REPLACE('aaa', 'a', 'b') FROM SYS_DUMMY;

CREATE TABLE repl_f (id INT, name VARCHAR2(20));
INSERT INTO repl_f VALUES (1, 'abc');
INSERT INTO repl_f VALUES (2, 'xyz');
SELECT id FROM repl_f WHERE REPLACE(name, 'b', 'x') = 'axc';
DROP TABLE repl_f;
```

