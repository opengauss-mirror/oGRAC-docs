# TO_SINGLE_BYTE

## 语法

```
TO_SINGLE_BYTE(char)
```

## 用途

`TO_SINGLE_BYTE` 将多字节字符转换为对应的单字节字符。

- `char`：字符表达式。

返回转换后的字符串。反向转换见 [TO_MULTI_BYTE](to_multi_byte.md)。

## 参数

- `char`：字符表达式。

## 返回值

返回转换后的字符串。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符转换为单字节形式：

```sql
SELECT TO_SINGLE_BYTE('ABC') FROM SYS_DUMMY;
SELECT TO_SINGLE_BYTE(TO_MULTI_BYTE('ABC')) FROM SYS_DUMMY;
SELECT TO_SINGLE_BYTE(NULL) FROM SYS_DUMMY;
```

下面的语句把全角字符转回半角后再比较：

```sql
CREATE TABLE tsb_demo (id INT, name VARCHAR2(20));
INSERT INTO tsb_demo VALUES (1, TO_MULTI_BYTE('ABC'));
INSERT INTO tsb_demo VALUES (2, 'ABC');
SELECT id, TO_SINGLE_BYTE(name) FROM tsb_demo ORDER BY id;
SELECT id FROM tsb_demo WHERE TO_SINGLE_BYTE(name) = 'ABC';
DROP TABLE tsb_demo;
```

全角字符转换成对应的半角字符。反向转换见 [TO_MULTI_BYTE](to_multi_byte.md)。

下面的语句按转回半角后的结果过滤：

```sql
CREATE TABLE tsb_f (id INT, name VARCHAR2(20));
INSERT INTO tsb_f VALUES (1, TO_MULTI_BYTE('ABC'));
INSERT INTO tsb_f VALUES (2, 'XYZ');
SELECT id FROM tsb_f WHERE TO_SINGLE_BYTE(name) = 'ABC';
DROP TABLE tsb_f;
```

