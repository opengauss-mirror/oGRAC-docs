# OG_HASH

## 语法

```
OG_HASH(expr [, max_bucket])
```

## 用途

`OG_HASH` 返回表达式的哈希值。相同输入得到相同哈希值。

- `expr`：待计算的表达式。

- `max_bucket`：桶数上限。写出该参数时，返回值落在 0 到 `max_bucket - 1` 之间。

## 参数

- `expr`：待计算的表达式。

- `max_bucket`：桶数上限。

## 返回值

返回整数哈希值。写出 `max_bucket` 时，返回对应桶号。

## 空值

`expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句计算哈希值：

```sql
SELECT OG_HASH(1) FROM SYS_DUMMY;
SELECT OG_HASH('a') FROM SYS_DUMMY;
SELECT OG_HASH(NULL) FROM SYS_DUMMY;
SELECT OG_HASH('abc', 10) FROM SYS_DUMMY;
SELECT OG_HASH(NULL, 10) FROM SYS_DUMMY;
```

下面的语句计算表中各行的哈希值：

```sql
CREATE TABLE ogh_demo (id INT, name VARCHAR2(20));
INSERT INTO ogh_demo VALUES (1, 'A');
INSERT INTO ogh_demo VALUES (2, 'B');
SELECT id, OG_HASH(name) FROM ogh_demo ORDER BY id;
DROP TABLE ogh_demo;
```
