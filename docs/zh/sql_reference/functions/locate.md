# LOCATE

## 语法

```
LOCATE(substr, str [, pos])
```

## 用途

`LOCATE` 返回子串在字符串中第一次出现的位置，位置从 1 开始。可以指定起始查找位置。找不到时返回 0。

## 参数

- `substr`：要查找的子串。
- `str`：源字符串。
- `pos`：起始查找位置。省略时从第一个字符开始。

## 返回值

返回子串位置。`LOCATE('b', 'abc')` 返回 2。找不到时返回 0。

## 空值

任一必选参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句查找子串位置：

```sql
SELECT LOCATE('b', 'abc') FROM SYS_DUMMY;
SELECT LOCATE('b', 'abc', 1) FROM SYS_DUMMY;
SELECT LOCATE('b', 'abcabc', 3) FROM SYS_DUMMY;
SELECT LOCATE('z', 'abc') FROM SYS_DUMMY;
```

下面的语句在表中查找指定字符的位置：

```sql
CREATE TABLE loc_demo (id INT, name VARCHAR2(20));
INSERT INTO loc_demo VALUES (1, 'Ann');
INSERT INTO loc_demo VALUES (2, 'Bob');
SELECT id, LOCATE('n', name) FROM loc_demo ORDER BY id;
DROP TABLE loc_demo;
```

