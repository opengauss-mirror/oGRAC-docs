# LTRIM

## 语法

```
LTRIM(char [, set])
```

## 用途

`LTRIM` 去掉字符串左侧的指定字符。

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

下面的语句去掉字符串左侧的 `X`：

```sql
SELECT LTRIM('XXABC', 'X') FROM SYS_DUMMY;
SELECT LTRIM('XXABC', NULL) FROM SYS_DUMMY;
```

下面的语句去掉左侧空格或指定字符：

```sql
CREATE TABLE ltrim_demo (id INT, name VARCHAR2(20));
INSERT INTO ltrim_demo VALUES (1, '  ab');
INSERT INTO ltrim_demo VALUES (2, 'xxab');
SELECT id, LTRIM(name) FROM ltrim_demo ORDER BY id;
SELECT id, LTRIM(name, 'x') FROM ltrim_demo ORDER BY id;
DROP TABLE ltrim_demo;
```

省略第二个参数时去掉左侧空格。指定字符集合时，会去掉左侧出现的这些字符。

下面的语句按修剪后的结果过滤：

```sql
CREATE TABLE ltrim_f (id INT, name VARCHAR2(20));
INSERT INTO ltrim_f VALUES (1, '  ab');
INSERT INTO ltrim_f VALUES (2, 'cd');
SELECT id FROM ltrim_f WHERE LTRIM(name) = 'ab';
DROP TABLE ltrim_f;
```

