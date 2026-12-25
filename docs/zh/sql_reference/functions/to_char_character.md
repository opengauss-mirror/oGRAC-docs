# TO_CHAR (character)

## 语法

```
TO_CHAR(char)
```

## 用途

`TO_CHAR` 将字符数据转换为数据库字符集字符串。

- `char`：字符表达式。

日期和数值的 `TO_CHAR` 写法见 [TO_CHAR (datetime)](to_char_datetime.md) 和 [TO_CHAR (number)](to_char_number.md)。

## 参数

- `char`：字符表达式。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

## 返回值

返回字符串。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符数据转换为字符串：

```sql
SELECT TO_CHAR('abc') FROM SYS_DUMMY;
SELECT TO_CHAR(TO_CLOB('abc')) FROM SYS_DUMMY;
SELECT TO_CHAR(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的字符值再按字符返回：

```sql
CREATE TABLE tcc_demo (id INT, name VARCHAR2(20));
INSERT INTO tcc_demo VALUES (1, 'ABC');
INSERT INTO tcc_demo VALUES (2, NULL);
SELECT id, TO_CHAR(name) FROM tcc_demo ORDER BY id;
DROP TABLE tcc_demo;
```

该函数把字符值再按字符返回。日期转字符串见 [TO_CHAR (datetime)](to_char_datetime.md)。

下面的语句把转换结果再转成大写后比较：

```sql
CREATE TABLE tcc_f (id INT, name VARCHAR2(20));
INSERT INTO tcc_f VALUES (1, 'abc');
INSERT INTO tcc_f VALUES (2, 'XYZ');
SELECT id FROM tcc_f WHERE UPPER(TO_CHAR(name)) = 'ABC';
DROP TABLE tcc_f;
```

