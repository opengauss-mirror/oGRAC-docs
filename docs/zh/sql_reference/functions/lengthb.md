# LENGTHB

## 语法

```
LENGTHB(char)
```

## 用途

`LENGTHB` 返回字符串的字节长度。

- `char`：字符表达式。

字符个数见 [LENGTH](length.md)。多字节字符的字节长度大于字符个数。

## 参数

- `char`：字符表达式。

## 返回值

返回字节个数。`LENGTHB('abc')` 返回 3。

## 空值

`char` 为 `NULL` 时返回 `NULL`。空字符串返回 `NULL`。

## 示例

下面的语句返回字节长度：

```sql
SELECT LENGTHB('abc') FROM SYS_DUMMY;
SELECT LENGTHB('中') FROM SYS_DUMMY;
SELECT LENGTH('中'), LENGTHB('中') FROM SYS_DUMMY;
SELECT LENGTHB(NULL) FROM SYS_DUMMY;
```

下面的语句返回字符和汉字的字节长度：

```sql
CREATE TABLE lb_demo (id INT, name VARCHAR2(20));
INSERT INTO lb_demo VALUES (1, 'abc');
INSERT INTO lb_demo VALUES (2, '中');
SELECT id, LENGTH(name), LENGTHB(name) FROM lb_demo ORDER BY id;
DROP TABLE lb_demo;
```

多字节字符的字节长度可能大于字符长度。字符长度见 [LENGTH](length.md)。

下面的语句选出字节长度大于字符长度的行：

```sql
CREATE TABLE lb_f (id INT, name VARCHAR2(20));
INSERT INTO lb_f VALUES (1, 'abc');
INSERT INTO lb_f VALUES (2, '中');
SELECT id FROM lb_f WHERE LENGTHB(name) > LENGTH(name);
DROP TABLE lb_f;
```

下面的语句按字节长度排序：

```sql
CREATE TABLE lb_s (id INT, name VARCHAR2(20));
INSERT INTO lb_s VALUES (1, 'abc');
INSERT INTO lb_s VALUES (2, '中');
SELECT id, LENGTHB(name) FROM lb_s ORDER BY LENGTHB(name), id;
DROP TABLE lb_s;
```

