# MD5

## 语法

```
MD5(str)
```

## 用途

`MD5` 计算字符串的 MD5 摘要，返回 32 位十六进制字符串。

## 参数

- `str`：源字符串。

## 返回值

返回 32 位十六进制摘要。`MD5('a')` 返回固定摘要值。

## 空值

`str` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句计算 MD5 摘要：

```sql
SELECT MD5('a') FROM SYS_DUMMY;
SELECT MD5('abc') FROM SYS_DUMMY;
SELECT MD5(NULL) FROM SYS_DUMMY;
```

下面的语句计算表中文本的摘要：

```sql
CREATE TABLE md5_demo (id INT, name VARCHAR2(20));
INSERT INTO md5_demo VALUES (1, 'a');
INSERT INTO md5_demo VALUES (2, 'b');
SELECT id, MD5(name) FROM md5_demo ORDER BY id;
DROP TABLE md5_demo;
```

