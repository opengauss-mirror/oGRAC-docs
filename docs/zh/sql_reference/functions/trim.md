# TRIM

## 语法

```
TRIM([ { LEADING | TRAILING | BOTH } [ trim_character ] FROM ] trim_source)
```

也可以写成：

```
TRIM(trim_source [, set])
```

## 用途

`TRIM` 去掉字符串两端、前端或后端的指定字符。

- `LEADING`：去掉前端字符。

- `TRAILING`：去掉后端字符。

- `BOTH`：去掉两端字符，是默认值。

- `trim_character`：要去掉的字符，默认为空格。

- `trim_source`：源字符串。

- `set`：要去掉的字符集合。写成 `TRIM(trim_source, set)` 时，去掉两端出现在 `set` 中的字符。

返回修剪后的字符串。`trim_source` 为 `NULL` 时返回 `NULL`。

## 参数

- `LEADING`：去掉前端字符。

- `TRAILING`：去掉后端字符。

- `BOTH`：去掉两端字符，是默认值。

- `trim_character`：要去掉的字符，默认为空格。

- `trim_source`：源字符串。

- `set`：要去掉的字符集合。写成 `TRIM(trim_source, set)` 时，去掉两端出现在 `set` 中的字符。

## 返回值

返回修剪后的字符串。

## 空值

`trim_source` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句去掉空格或指定字符：

```sql
SELECT TRIM('  abc  ') FROM SYS_DUMMY;
SELECT TRIM(LEADING FROM '  abc  ') FROM SYS_DUMMY;
SELECT TRIM(TRAILING FROM '  abc  ') FROM SYS_DUMMY;
SELECT TRIM(BOTH FROM '  abc  ') FROM SYS_DUMMY;
SELECT TRIM(LEADING 'x' FROM 'xxabcx') FROM SYS_DUMMY;
SELECT TRIM(TRAILING 'x' FROM 'xxabcx') FROM SYS_DUMMY;
SELECT TRIM(BOTH 'x' FROM 'xxabcx') FROM SYS_DUMMY;
SELECT TRIM('xxaxx', 'x') FROM SYS_DUMMY;
SELECT TRIM('  a  ', ' ') FROM SYS_DUMMY;
```

下面的语句去掉空格或指定字符后再过滤：

```sql
CREATE TABLE trim_demo (id INT, name VARCHAR2(20));
INSERT INTO trim_demo VALUES (1, '  ab  ');
INSERT INTO trim_demo VALUES (2, 'xxabxx');
SELECT id, TRIM(name) FROM trim_demo ORDER BY id;
SELECT id, TRIM(BOTH 'x' FROM name) FROM trim_demo ORDER BY id;
SELECT id FROM trim_demo WHERE TRIM(name) = 'ab';
DROP TABLE trim_demo;
```

