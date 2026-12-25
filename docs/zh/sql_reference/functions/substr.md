# SUBSTR

## 语法

```
SUBSTR(char, position [, substring_length])
SUBSTR(char FROM position [FOR substring_length])
```

## 用途

`SUBSTR` 返回字符串的一部分，从指定字符位置开始，长度为指定字符数。`SUBSTR` 按输入字符集中的字符计算长度。按字节截取时使用 [SUBSTRB](substrb.md)。

- `char`：源字符串。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

- `position`：起始位置。必须是整数，或能转换为整数的数值。

- `substring_length`：子串长度。省略时返回从起始位置到字符串末尾的全部字符。

位置规则如下：

- `position` 为 0 时，按 1 处理。

- `position` 为正数时，从字符串开头向后计数。

- `position` 为负数时，从字符串末尾向前计数。

- `substring_length` 小于 1 时，返回 `NULL`。

返回子串。`char` 为 `CHAR` 时，返回 `VARCHAR2`。`char` 为 `NULL` 时返回 `NULL`。

## 参数

- `char`：源字符串。可以是 `CHAR`、`VARCHAR2`、`NCHAR`、`NVARCHAR2`、`CLOB` 或 `NCLOB`。

- `position`：起始位置。必须是整数，或能转换为整数的数值。

- `substring_length`：子串长度。省略时返回从起始位置到字符串末尾的全部字符。

逗号写法和 `FROM` / `FOR` 写法等价。`SUBSTR('ABCDEFG' FROM 3 FOR 4)` 与 `SUBSTR('ABCDEFG', 3, 4)` 返回相同结果。

## 返回值

返回子串。`char` 为 `CHAR` 时，返回 `VARCHAR2`。

## 空值

`char` 或 `position` 为 `NULL` 时返回 `NULL`。`substring_length` 小于 1 时也返回 `NULL`。

## 示例

下面的语句按不同起始位置截取子串：

```sql
SELECT SUBSTR('ABCDEFG', 3, 4) FROM SYS_DUMMY;
SELECT SUBSTR('ABCDEFG', -5, 4) FROM SYS_DUMMY;
SELECT SUBSTR('ABCDEFG', 0, 2) FROM SYS_DUMMY;
SELECT SUBSTR('中文测试', 2, 2) FROM SYS_DUMMY;
SELECT SUBSTR('ABCDEFG', 3) FROM SYS_DUMMY;
SELECT SUBSTR('ABCDEFG' FROM 3 FOR 4) FROM SYS_DUMMY;
SELECT SUBSTR('ABCDEFG' FROM 3) FROM SYS_DUMMY;

CREATE TABLE substr_demo (id INT, name VARCHAR2(20));
INSERT INTO substr_demo VALUES (1, 'SMITH');
INSERT INTO substr_demo VALUES (2, 'ALLEN');
SELECT id, SUBSTR(name, 1, 2) FROM substr_demo ORDER BY id;
DROP TABLE substr_demo;
```

前两条查询都返回 `CDEF`。第三条因为位置 0 按 1 处理，返回 `AB`。第四条按字符截取，返回 `文测`。

起始位置超出字符串长度时，返回空结果。省略长度时，返回从起始位置到末尾的全部字符。

下面的语句按截取后的前缀过滤：

```sql
CREATE TABLE substr_f (id INT, name VARCHAR2(20));
INSERT INTO substr_f VALUES (1, 'SMITH');
INSERT INTO substr_f VALUES (2, 'ALLEN');
SELECT id FROM substr_f WHERE SUBSTR(name, 1, 2) = 'SM';
DROP TABLE substr_f;
```

下面的语句演示从表列截取子串：

```sql
CREATE TABLE sub_t4 (id INT, name VARCHAR2(20));
INSERT INTO sub_t4 VALUES (1, 'ABCDEF');
SELECT id, SUBSTR(name, 2, 3) FROM sub_t4;
DROP TABLE sub_t4;
```

下面的语句演示按子串过滤：

```sql
CREATE TABLE sub_f6 (id INT, name VARCHAR2(20));
INSERT INTO sub_f6 VALUES (1, 'ABCDEF');
INSERT INTO sub_f6 VALUES (2, 'XYZ');
SELECT id FROM sub_f6 WHERE SUBSTR(name, 1, 3) = 'ABC';
DROP TABLE sub_f6;
```
