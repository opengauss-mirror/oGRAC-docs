# TO_NCHAR (number)

## 语法

```
TO_NCHAR(n [, fmt])
```

## 用途

`TO_NCHAR` 将数值转换为国家字符集字符串。

- `n`：数值表达式。

- `fmt`：数值格式模型。可用 `9`、`0`、`.` 和 `FM`。详见 [格式模型](../basic_elements/format_models.md)。

字符转换见 [TO_NCHAR (character)](to_nchar_character.md)。日期时间转换见 [TO_NCHAR (datetime)](to_nchar_datetime.md)。间隔转换见 [TO_NCHAR (interval)](to_nchar_interval.md)。

## 参数

- `n`：数值表达式。

- `fmt`：数值格式模型。可用 `9`、`0`、`.` 和 `FM`。详见 [格式模型](../basic_elements/format_models.md)。

## 返回值

返回国家字符集字符串。`TO_NCHAR(123)` 返回 `123`。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把数值转换为国家字符集字符串：

```sql
SELECT TO_NCHAR(123) FROM SYS_DUMMY;
SELECT TO_NCHAR(NULL) FROM SYS_DUMMY;
SELECT TO_NCHAR(1234.5, '9999.99') FROM SYS_DUMMY;
SELECT TO_NCHAR(1234.5, 'FM9999.99') FROM SYS_DUMMY;
SELECT TO_NCHAR(-1234.5, '9999.99') FROM SYS_DUMMY;
SELECT TO_NCHAR(80, 'FM9999.99') FROM SYS_DUMMY;
SELECT TO_NCHAR(12, '0009') FROM SYS_DUMMY;
SELECT TO_NCHAR(NULL, '9999.99') FROM SYS_DUMMY;
```

下面的语句把表中的数值转换成国家字符集字符串：

```sql
CREATE TABLE tnn_demo (id INT, n NUMBER);
INSERT INTO tnn_demo VALUES (1, 123);
INSERT INTO tnn_demo VALUES (2, 45.6);
SELECT id, TO_NCHAR(n) FROM tnn_demo ORDER BY id;
DROP TABLE tnn_demo;
```

返回国家字符集中的数值文本。普通字符集转换见 [TO_CHAR (number)](to_char_number.md)。

输入为 `NULL` 时返回 `NULL`。

需要返回普通字符集字符串时，使用 [TO_CHAR (number)](to_char_number.md)。

下面的语句把两个数值转换结果连接起来：

```sql
CREATE TABLE tnn_f (id INT, n NUMBER);
INSERT INTO tnn_f VALUES (1, 123);
INSERT INTO tnn_f VALUES (2, 45);
SELECT TO_NCHAR(n) FROM tnn_f ORDER BY id;
SELECT id FROM tnn_f WHERE TO_NCHAR(n) = '123';
DROP TABLE tnn_f;
```

