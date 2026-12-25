# UPPER

## 语法

```
UPPER(char)
```

## 用途

`UPPER` 把字符串中的字母转为大写。非字母字符保持不变。

- `char`：字符表达式。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

返回大写字符串。返回类型与参数类型相同；参数为 `CHAR` 时返回 `VARCHAR2`。`char` 为 `NULL` 时返回 `NULL`。

## 参数

- `char`：字符表达式。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

## 返回值

返回大写字符串。返回类型与参数类型相同；参数为 `CHAR` 时返回 `VARCHAR2`。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符串转为大写：

```sql
SELECT UPPER('abc') FROM SYS_DUMMY;
SELECT UPPER('Hello World') FROM SYS_DUMMY;
SELECT UPPER('中文abc') FROM SYS_DUMMY;
SELECT UPPER(NULL) FROM SYS_DUMMY;
```

下面的语句把姓名转为大写后再过滤：

```sql
CREATE TABLE upper_demo (id INT, name VARCHAR2(20));
INSERT INTO upper_demo VALUES (1, 'abc');
INSERT INTO upper_demo VALUES (2, 'Hello');
SELECT id, UPPER(name) FROM upper_demo ORDER BY id;
SELECT id FROM upper_demo WHERE UPPER(name) = 'ABC';
DROP TABLE upper_demo;
```

大小写转换后再比较时，应保证条件两侧使用同一种转换。

下面的语句先转大写再转小写，核对往返结果：

```sql
CREATE TABLE upper_f (id INT, name VARCHAR2(20));
INSERT INTO upper_f VALUES (1, 'abc');
SELECT id, LOWER(UPPER(name)) FROM upper_f;
DROP TABLE upper_f;
```

下面的语句按大写结果排序：

```sql
CREATE TABLE upper_s (id INT, name VARCHAR2(20));
INSERT INTO upper_s VALUES (1, 'abc');
INSERT INTO upper_s VALUES (2, 'Hello');
SELECT id, UPPER(name) FROM upper_s ORDER BY UPPER(name);
DROP TABLE upper_s;
```

