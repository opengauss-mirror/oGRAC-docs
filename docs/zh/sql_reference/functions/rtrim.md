# RTRIM

## 语法

```
RTRIM(char [, set])
```

## 用途

`RTRIM` 去掉字符串右侧的指定字符。

- `char`：源字符串。

- `set`：要去掉的字符集合，默认为空格。

返回修剪后的字符串。

## 参数

- `char`：源字符串。

- `set`：要去掉的字符集合，默认为空格。

## 返回值

返回修剪后的字符串。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句去掉字符串右侧的 `X`：

```sql
SELECT RTRIM('ABCXX', 'X') FROM SYS_DUMMY;
SELECT RTRIM('ABCXX', NULL) FROM SYS_DUMMY;
```

下面的语句去掉右侧空格或指定字符：

```sql
CREATE TABLE rtrim_demo (id INT, name VARCHAR2(20));
INSERT INTO rtrim_demo VALUES (1, 'ab  ');
INSERT INTO rtrim_demo VALUES (2, 'abxx');
SELECT id, RTRIM(name) FROM rtrim_demo ORDER BY id;
SELECT id, RTRIM(name, 'x') FROM rtrim_demo ORDER BY id;
DROP TABLE rtrim_demo;
```

省略第二个参数时去掉右侧空格。指定字符集合时，会去掉右侧出现的这些字符。

下面的语句按修剪后的结果过滤，并同时去掉左右两侧字符：

```sql
SELECT LTRIM(RTRIM('  abc  ')) FROM SYS_DUMMY;
SELECT RTRIM('abcxx', 'x') FROM SYS_DUMMY;

CREATE TABLE rtrim_f (id INT, name VARCHAR2(20));
INSERT INTO rtrim_f VALUES (1, 'ab  ');
INSERT INTO rtrim_f VALUES (2, 'cd');
SELECT id FROM rtrim_f WHERE RTRIM(name) = 'ab';
DROP TABLE rtrim_f;
```

下面的语句演示去掉右侧指定字符：

```sql
SELECT RTRIM('abcxx', 'x') FROM SYS_DUMMY;
SELECT RTRIM('abc  ') FROM SYS_DUMMY;
```
