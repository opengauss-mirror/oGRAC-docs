# LOWER

## 语法

```
LOWER(char)
```

## 用途

`LOWER` 把字符串中的字母转为小写。非字母字符保持不变。

- `char`：字符表达式。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

返回小写字符串。返回类型与参数类型相同；参数为 `CHAR` 时返回 `VARCHAR2`。转为大写见 [UPPER](upper.md)。`char` 为 `NULL` 时返回 `NULL`。

## 参数

- `char`：字符表达式。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

## 返回值

返回小写字符串。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符串转为小写：

```sql
SELECT LOWER('ABC') FROM SYS_DUMMY;
SELECT LOWER('Hello World') FROM SYS_DUMMY;
SELECT LOWER('中文ABC') FROM SYS_DUMMY;
SELECT LOWER(NULL) FROM SYS_DUMMY;
```

下面的语句把姓名转为小写后再过滤：

```sql
CREATE TABLE lower_demo (id INT, name VARCHAR2(20));
INSERT INTO lower_demo VALUES (1, 'ABC');
INSERT INTO lower_demo VALUES (2, 'Hello');
SELECT id, LOWER(name) FROM lower_demo ORDER BY id;
SELECT id FROM lower_demo WHERE LOWER(name) = 'abc';
DROP TABLE lower_demo;
```

大小写转换后再比较时，应保证条件两侧使用同一种转换。

下面的语句先转小写再转大写，核对往返结果：

```sql
CREATE TABLE lower_f (id INT, name VARCHAR2(20));
INSERT INTO lower_f VALUES (1, 'ABC');
SELECT id, UPPER(LOWER(name)) FROM lower_f;
DROP TABLE lower_f;
```

下面的语句按小写结果排序：

```sql
CREATE TABLE lower_s (id INT, name VARCHAR2(20));
INSERT INTO lower_s VALUES (1, 'ABC');
INSERT INTO lower_s VALUES (2, 'Hello');
SELECT id, LOWER(name) FROM lower_s ORDER BY LOWER(name);
DROP TABLE lower_s;
```

