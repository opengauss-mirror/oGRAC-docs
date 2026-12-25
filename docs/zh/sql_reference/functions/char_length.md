# CHAR_LENGTH

## 语法

```
CHAR_LENGTH(char)
```

## 用途

`CHAR_LENGTH` 返回字符串的字符数。它与 [LENGTH](length.md) 按字符计算长度的规则相同。按字节计算时使用 [LENGTHB](lengthb.md)。

## 参数

- `char`：字符表达式。

## 返回值

返回字符数。多字节字符按一个字符计数。`CHAR_LENGTH('中文')` 返回 2。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回字符串长度：

```sql
SELECT CHAR_LENGTH('ab') FROM SYS_DUMMY;
SELECT CHAR_LENGTH('中文') FROM SYS_DUMMY;
SELECT CHAR_LENGTH(NULL) FROM SYS_DUMMY;
```

下面的语句返回表中姓名的字符数：

```sql
CREATE TABLE clen_demo (id INT, name VARCHAR2(20));
INSERT INTO clen_demo VALUES (1, 'Ann');
INSERT INTO clen_demo VALUES (2, 'Bob');
SELECT id, CHAR_LENGTH(name) FROM clen_demo ORDER BY id;
DROP TABLE clen_demo;
```

