# SHA

## 语法

```
SHA(str)
```

## 用途

`SHA` 计算字符串的 SHA-1 摘要，返回 40 位十六进制字符串。它与 [SHA1](sha1.md) 使用同一算法。

## 参数

- `str`：源字符串。

## 返回值

返回 40 位十六进制摘要。

## 空值

`str` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句计算 SHA-1 摘要：

```sql
SELECT SHA('a') FROM SYS_DUMMY;
SELECT SHA('abc') FROM SYS_DUMMY;
SELECT SHA(NULL) FROM SYS_DUMMY;
```

下面的语句计算表中文本的摘要：

```sql
CREATE TABLE sha_demo (id INT, name VARCHAR2(20));
INSERT INTO sha_demo VALUES (1, 'a');
INSERT INTO sha_demo VALUES (2, 'b');
SELECT id, SHA(name) FROM sha_demo ORDER BY id;
DROP TABLE sha_demo;
```

