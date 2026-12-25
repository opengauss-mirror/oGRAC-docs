# TO_CLOB

## 语法

```
TO_CLOB(char)
```

## 用途

`TO_CLOB` 将字符数据转换为 `CLOB`。

- `char`：字符表达式。

转换 `BLOB` 见 [TO_BLOB](to_blob.md)。空 `CLOB` 见 [EMPTY_CLOB](empty_blob_empty_clob.md)。

## 参数

- `char`：字符表达式。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2` 或 `CLOB`。

## 返回值

返回 `CLOB`。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符串转换为 `CLOB`：

```sql
SELECT TO_CLOB('abc') FROM SYS_DUMMY;
SELECT LENGTH(TO_CLOB('abc')) FROM SYS_DUMMY;
SELECT TO_CLOB(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的字符值转换成 CLOB：

```sql
CREATE TABLE tcl_demo (id INT, name VARCHAR2(20));
INSERT INTO tcl_demo VALUES (1, 'ABC');
INSERT INTO tcl_demo VALUES (2, 'XYZ');
SELECT id, TO_CLOB(name), LENGTH(TO_CLOB(name)) FROM tcl_demo ORDER BY id;
DROP TABLE tcl_demo;
```

返回 `CLOB`。需要转换成二进制大对象时，使用 [TO_BLOB](to_blob.md)。

下面的语句把转换后的大对象写入表列：

```sql
CREATE TABLE tcl_f (id INT, c CLOB);
INSERT INTO tcl_f VALUES (1, TO_CLOB('ABC'));
SELECT id, LENGTH(c) FROM tcl_f;
DROP TABLE tcl_f;
```

下面的语句演示把字符转换成 CLOB：

```sql
SELECT TO_CLOB('abc') FROM SYS_DUMMY;
```
