# RIGHT

## 语法

```
RIGHT(char, n)
```

## 用途

`RIGHT` 返回字符串右侧的 `n` 个字符。`n` 小于等于 0 时返回空串。`n` 大于字符串长度时返回整个字符串。

## 参数

- `char`：源字符串。
- `n`：要返回的字符数。

## 返回值

返回右侧子串。`RIGHT('abcd', 2)` 返回 `cd`。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回字符串右侧字符：

```sql
SELECT RIGHT('abcd', 2) FROM SYS_DUMMY;
SELECT RIGHT('abcd', 1) FROM SYS_DUMMY;
SELECT RIGHT(NULL, 1) FROM SYS_DUMMY;
```

下面的语句返回表中姓名的后两个字符：

```sql
CREATE TABLE right_demo (id INT, name VARCHAR2(20));
INSERT INTO right_demo VALUES (1, 'Ann');
INSERT INTO right_demo VALUES (2, 'Bob');
SELECT id, RIGHT(name, 2) FROM right_demo ORDER BY id;
DROP TABLE right_demo;
```

