# SUBSTRB

## 语法

```
SUBSTRB(char, position [, substring_length])
```

## 用途

`SUBSTRB` 按字节位置和长度返回子串。

- `char`：源字符串。

- `position`：起始字节位置。

- `substring_length`：子串字节长度。

返回子串。

## 参数

- `char`：源字符串。

- `position`：起始字节位置。

- `substring_length`：子串字节长度。

## 返回值

返回子串。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句按字节截取前两个字节：

```sql
SELECT SUBSTRB('ABC', 1, 2) FROM SYS_DUMMY;
SELECT SUBSTRB('中文', 1, 3) FROM SYS_DUMMY;
SELECT SUBSTRB('ABC', NULL, 2) FROM SYS_DUMMY;
```

下面的语句按字节截取子串：

```sql
CREATE TABLE sb_demo (id INT, name VARCHAR2(20));
INSERT INTO sb_demo VALUES (1, 'ABCDEFG');
INSERT INTO sb_demo VALUES (2, 'XYZ');
SELECT id, SUBSTRB(name, 1, 3) FROM sb_demo ORDER BY id;
DROP TABLE sb_demo;
```

省略长度时，从起始字节截取到末尾。下面的语句按字节子串过滤：

```sql
SELECT SUBSTRB('ABCDEFG', 3) FROM SYS_DUMMY;
SELECT SUBSTRB('ABCDEFG', 3, 2) FROM SYS_DUMMY;

CREATE TABLE sb_f (id INT, name VARCHAR2(20));
INSERT INTO sb_f VALUES (1, 'ABCDEFG');
INSERT INTO sb_f VALUES (2, 'XYZ');
SELECT id FROM sb_f WHERE SUBSTRB(name, 1, 3) = 'ABC';
DROP TABLE sb_f;
```

