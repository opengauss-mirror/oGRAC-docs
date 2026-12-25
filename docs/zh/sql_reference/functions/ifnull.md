# IFNULL

## 语法

```
IFNULL(expr1, expr2)
```

## 用途

`IFNULL` 在 `expr1` 为 `NULL` 时返回 `expr2`，否则返回 `expr1`。它与 [NVL](nvl.md) 的替换规则相同，适合按空值给出替代结果。

两个参数类型不同时，数据库尝试隐式转换。无法转换时报错。

## 参数

- `expr1`：待检查的表达式。
- `expr2`：`expr1` 为 `NULL` 时返回的替代值。

## 返回值

如果 `expr1` 不为 `NULL`，返回 `expr1`。如果 `expr1` 为 `NULL`，返回 `expr2`。

## 空值

`expr1` 为 `NULL` 时返回 `expr2`。两个参数都为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把空值替换成指定结果：

```sql
SELECT IFNULL(NULL, 1) FROM SYS_DUMMY;
SELECT IFNULL(10, 1) FROM SYS_DUMMY;
SELECT IFNULL(NULL, 'N/A') FROM SYS_DUMMY;
SELECT IFNULL(NULL, NULL) FROM SYS_DUMMY;
```

下面的语句在表中把空佣金替换为 0：

```sql
CREATE TABLE ifn_demo (id INT, comm NUMBER);
INSERT INTO ifn_demo VALUES (1, NULL);
INSERT INTO ifn_demo VALUES (2, 100);
SELECT id, IFNULL(comm, 0) FROM ifn_demo ORDER BY id;
DROP TABLE ifn_demo;
```

