# LEFT

## 语法

```
LEFT(char, n)
```

## 用途

`LEFT` 返回字符串左侧的 `n` 个字符。`n` 小于等于 0 时返回空串。`n` 大于字符串长度时返回整个字符串。

## 参数

- `char`：源字符串。
- `n`：要返回的字符数。

## 返回值

返回左侧子串。`LEFT('abcd', 2)` 返回 `ab`。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回字符串左侧字符：

```sql
SELECT LEFT('abcd', 2) FROM SYS_DUMMY;
SELECT LEFT('abcd', 0) FROM SYS_DUMMY;
SELECT LEFT(NULL, 1) FROM SYS_DUMMY;
```

下面的语句返回表中姓名的前两个字符：

```sql
CREATE TABLE left_demo (id INT, name VARCHAR2(20));
INSERT INTO left_demo VALUES (1, 'Ann');
INSERT INTO left_demo VALUES (2, 'Bob');
SELECT id, LEFT(name, 2) FROM left_demo ORDER BY id;
DROP TABLE left_demo;
```

