# LPAD

## 语法

```
LPAD(expr1, n [, expr2])
```

## 用途

`LPAD` 在字符串左侧填充指定字符，直到达到目标长度。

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

下面的语句把字符串左侧填充到长度为 5：

```sql
SELECT LPAD('ab', 5, 'x') FROM SYS_DUMMY;
SELECT LPAD('ab', 5) FROM SYS_DUMMY;
SELECT LPAD('ab', NULL, 'x') FROM SYS_DUMMY;
```

下面的语句把编号左侧填充到固定长度：

```sql
CREATE TABLE lpad_demo (id INT, name VARCHAR2(20));
INSERT INTO lpad_demo VALUES (1, 'ab');
INSERT INTO lpad_demo VALUES (2, 'c');
SELECT id, LPAD(name, 5, 'x'), LPAD(TO_CHAR(id), 4, '0') FROM lpad_demo ORDER BY id;
DROP TABLE lpad_demo;
```

目标长度小于源字符串长度时，从右侧截断。下面的语句按填充结果过滤：

```sql
SELECT LPAD('abcdef', 3, 'x') FROM SYS_DUMMY;
SELECT LPAD('ab', 6, 'xy') FROM SYS_DUMMY;

CREATE TABLE lpad_f (id INT, name VARCHAR2(20));
INSERT INTO lpad_f VALUES (1, 'ab');
INSERT INTO lpad_f VALUES (2, 'c');
SELECT id FROM lpad_f WHERE LPAD(name, 5, 'x') = 'xxxab';
DROP TABLE lpad_f;
```

