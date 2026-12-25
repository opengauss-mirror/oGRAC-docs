# TO_MULTI_BYTE

## 语法

```
TO_MULTI_BYTE(char)
```

## 用途

`TO_MULTI_BYTE` 把单字节字符转换成对应的多字节字符。

- `char`：字符表达式。

返回转换后的字符串。反向转换见 [TO_SINGLE_BYTE](to_single_byte.md)。

## 参数

- `char`：字符表达式。

## 返回值

返回转换后的字符串。`TO_MULTI_BYTE('ABC')` 返回全角形式。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把单字节字母转换成多字节形式：

```sql
SELECT TO_MULTI_BYTE('ABC') FROM SYS_DUMMY;
SELECT TO_MULTI_BYTE(NULL) FROM SYS_DUMMY;
SELECT TO_SINGLE_BYTE(TO_MULTI_BYTE('ABC')) FROM SYS_DUMMY;
```

下面的语句把表中的半角字符转换成全角字符：

```sql
CREATE TABLE tmb_demo (id INT, name VARCHAR2(20));
INSERT INTO tmb_demo VALUES (1, 'ABC');
INSERT INTO tmb_demo VALUES (2, '123');
SELECT id, TO_MULTI_BYTE(name) FROM tmb_demo ORDER BY id;
DROP TABLE tmb_demo;
```

半角字符转换成对应的全角字符。反向转换见 [TO_SINGLE_BYTE](to_single_byte.md)。

下面的语句把全角结果再转回半角核对：

```sql
CREATE TABLE tmb_f (id INT, name VARCHAR2(20));
INSERT INTO tmb_f VALUES (1, 'ABC');
SELECT id, TO_SINGLE_BYTE(TO_MULTI_BYTE(name)) FROM tmb_f;
DROP TABLE tmb_f;
```

下面的语句演示把半角字符转换成全角字符：

```sql
SELECT TO_MULTI_BYTE('ABC') FROM SYS_DUMMY;
```
