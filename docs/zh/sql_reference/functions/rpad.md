# RPAD

## 语法

```
RPAD(expr1, n [, expr2])
```

## 用途

`RPAD` 在字符串右侧填充指定字符，直到达到目标长度。

- `expr1`：源字符串。

- `n`：目标长度。

- `expr2`：填充字符串，默认为空格。

返回填充后的字符串。

## 参数

- `expr1`：源字符串。

- `n`：目标长度。

- `expr2`：填充字符串，默认为空格。

## 返回值

返回填充后的字符串。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符串右侧填充到长度为 5：

```sql
SELECT RPAD('ab', 5, 'x') FROM SYS_DUMMY;
SELECT RPAD('ab', 5) FROM SYS_DUMMY;
SELECT RPAD('ab', NULL, 'x') FROM SYS_DUMMY;
```

下面的语句把字符串右侧填充到固定长度：

```sql
CREATE TABLE rpad_demo (id INT, name VARCHAR2(20));
INSERT INTO rpad_demo VALUES (1, 'ab');
INSERT INTO rpad_demo VALUES (2, 'c');
SELECT id, RPAD(name, 5, 'x') FROM rpad_demo ORDER BY id;
DROP TABLE rpad_demo;
```

目标长度小于源字符串长度时，从右侧截断。下面的语句按填充结果过滤：

```sql
SELECT RPAD('abcdef', 3, 'x') FROM SYS_DUMMY;
SELECT RPAD('ab', 6, 'xy') FROM SYS_DUMMY;

CREATE TABLE rpad_f (id INT, name VARCHAR2(20));
INSERT INTO rpad_f VALUES (1, 'ab');
INSERT INTO rpad_f VALUES (2, 'c');
SELECT id FROM rpad_f WHERE RPAD(name, 5, 'x') = 'abxxx';
DROP TABLE rpad_f;
```

