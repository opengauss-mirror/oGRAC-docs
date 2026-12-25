# REVERSE

## 语法

```
REVERSE(char)
```

## 用途

`REVERSE` 按字符顺序反转字符串。

## 参数

- `char`：源字符串。

## 返回值

返回反转后的字符串。`REVERSE('abc')` 返回 `cba`。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句反转字符串：

```sql
SELECT REVERSE('abc') FROM SYS_DUMMY;
SELECT REVERSE('A') FROM SYS_DUMMY;
SELECT REVERSE(NULL) FROM SYS_DUMMY;
```

下面的语句反转表中的姓名：

```sql
CREATE TABLE rev_demo (id INT, name VARCHAR2(20));
INSERT INTO rev_demo VALUES (1, 'Ann');
INSERT INTO rev_demo VALUES (2, 'Bob');
SELECT id, REVERSE(name) FROM rev_demo ORDER BY id;
DROP TABLE rev_demo;
```

