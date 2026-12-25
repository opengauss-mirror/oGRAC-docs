# LENGTH

## 语法

```
LENGTH(char)
```

## 用途

`LENGTH` 返回字符串的字符长度。`LENGTH` 按输入字符集中的字符计数。按字节计数时使用 [LENGTHB](lengthb.md)。

- `char`：字符表达式。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

返回字符个数。对 `CHAR` 值，长度包含填充空格。`char` 为 `NULL` 或空字符串时返回 `NULL`。

`CHAR(4)` 列写入 `'A'` 后，`LENGTH` 返回 4，因为值已被填充到声明长度。

## 参数

- `char`：字符表达式。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

## 返回值

返回字符个数。对 `CHAR` 值，长度包含填充空格。

## 空值

`char` 为 `NULL` 或空字符串时返回 `NULL`。

## 示例

下面的语句返回字符长度：

```sql
SELECT LENGTH('abcdef') FROM SYS_DUMMY;
SELECT LENGTH('中') FROM SYS_DUMMY;
SELECT LENGTH('') FROM SYS_DUMMY;
```

下面的语句比较 `CHAR` 和 `VARCHAR2` 的长度：

```sql
CREATE TABLE length_demo (c CHAR(4), v VARCHAR2(4));
INSERT INTO length_demo VALUES ('A', 'A');
SELECT LENGTH(c), LENGTH(v) FROM length_demo;
DROP TABLE length_demo;
```

下面的语句按字符长度过滤：

```sql
CREATE TABLE length_f (id INT, name VARCHAR2(20));
INSERT INTO length_f VALUES (1, 'AB');
INSERT INTO length_f VALUES (2, 'ABC');
SELECT id FROM length_f WHERE LENGTH(name) = 2;
DROP TABLE length_f;
```

`LENGTH` 也可以计算大对象字符值的长度。下面的语句比较普通字符串和大对象的长度：

```sql
SELECT LENGTH(TO_CLOB('abcdef')) FROM SYS_DUMMY;
SELECT LENGTH('A B') FROM SYS_DUMMY;

CREATE TABLE length_c (id INT, doc CLOB);
INSERT INTO length_c VALUES (1, TO_CLOB('abcdef'));
INSERT INTO length_c VALUES (2, TO_CLOB('AB'));
SELECT id, LENGTH(doc) FROM length_c ORDER BY id;
DROP TABLE length_c;
```

`LENGTH` 按字符计数，不按字节计数。下面的语句比较中英文字符长度，并按长度排序：

```sql
SELECT LENGTH('ab'), LENGTH('中文') FROM SYS_DUMMY;

CREATE TABLE length_s (id INT, name VARCHAR2(20));
INSERT INTO length_s VALUES (1, 'AB');
INSERT INTO length_s VALUES (2, '中文');
SELECT id, name, LENGTH(name) FROM length_s ORDER BY LENGTH(name), id;
DROP TABLE length_s;
```

下面的语句演示计算表列长度：

```sql
CREATE TABLE len_f6 (id INT, name VARCHAR2(20));
INSERT INTO len_f6 VALUES (1, 'ABCD');
SELECT id, LENGTH(name) FROM len_f6;
DROP TABLE len_f6;
```
