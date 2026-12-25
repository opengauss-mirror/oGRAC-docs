# SUBSTRING

## 语法

```
SUBSTRING(char, pos [, len])
SUBSTRING(char FROM pos [FOR len])
```

## 用途

`SUBSTRING` 从指定位置截取子串。它与 [SUBSTR](substr.md) 使用同一套位置规则。位置从 1 开始。

## 参数

- `char`：源字符串。
- `pos`：起始位置。
- `len`：截取长度。省略时截取到字符串末尾。

逗号写法和 `FROM` / `FOR` 写法等价。`SUBSTRING('abcd' FROM 2 FOR 2)` 与 `SUBSTRING('abcd', 2, 2)` 返回相同结果。

## 返回值

返回子串。`SUBSTRING('abcd', 2, 2)` 返回 `bc`。

## 空值

任一必选参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句截取子串：

```sql
SELECT SUBSTRING('abcd', 2, 2) FROM SYS_DUMMY;
SELECT SUBSTRING('abcd', 3) FROM SYS_DUMMY;
SELECT SUBSTRING('abcd' FROM 2 FOR 2) FROM SYS_DUMMY;
SELECT SUBSTRING('abcd' FROM 3) FROM SYS_DUMMY;
SELECT SUBSTRING(NULL, 1, 1) FROM SYS_DUMMY;
```

下面的语句截取表中姓名的一部分：

```sql
CREATE TABLE subs_demo (id INT, name VARCHAR2(20));
INSERT INTO subs_demo VALUES (1, 'Ann');
INSERT INTO subs_demo VALUES (2, 'Bob');
SELECT id, SUBSTRING(name, 1, 2) FROM subs_demo ORDER BY id;
DROP TABLE subs_demo;
```

