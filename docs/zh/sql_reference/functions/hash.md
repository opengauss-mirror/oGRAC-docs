# HASH

## 语法

```
HASH(expr [, expr]...)
```

## 用途

`HASH` 返回一个或多个表达式组合后的哈希值。相同输入得到相同哈希值。

- `expr`：待计算的表达式。可以写出多个表达式，按写出顺序一起计算哈希值。

## 参数

- `expr`：待计算的表达式。可以写出一个或多个表达式。

## 返回值

返回整数哈希值。多个表达式时，返回这些表达式组合后的哈希值。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句计算哈希值：

```sql
SELECT HASH(1) FROM SYS_DUMMY;
SELECT HASH('a') FROM SYS_DUMMY;
SELECT HASH(NULL) FROM SYS_DUMMY;
SELECT HASH('abc', 1) FROM SYS_DUMMY;
SELECT HASH('abc', 'def') FROM SYS_DUMMY;
SELECT HASH(1, 2, 3) FROM SYS_DUMMY;
SELECT HASH('abc', NULL) FROM SYS_DUMMY;
```

下面的语句计算表中各行的哈希值：

```sql
CREATE TABLE hash_demo (id INT, name VARCHAR2(20));
INSERT INTO hash_demo VALUES (1, 'A');
INSERT INTO hash_demo VALUES (2, 'B');
SELECT id, HASH(name) FROM hash_demo ORDER BY id;
SELECT id, HASH(id, name) FROM hash_demo ORDER BY id;
DROP TABLE hash_demo;
```
