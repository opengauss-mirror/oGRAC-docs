# NULLIF

## 语法

```
NULLIF(expr1, expr2)
```

## 用途

`NULLIF` 在两个表达式相等时返回 `NULL`，否则返回第一个表达式。

- `expr1`、`expr2`：待比较的表达式。

相等时返回 `NULL`，否则返回 `expr1`。

## 参数

- `expr1`、`expr2`：待比较的表达式。

## 返回值

两个表达式相等时返回 `NULL`，否则返回 `expr1`。

## 空值

`expr1` 为 `NULL` 时返回 `NULL`。两个表达式相等时也返回 `NULL`。

## 示例

下面的语句比较两个表达式：

```sql
SELECT NULLIF(1, 1) FROM SYS_DUMMY;
SELECT NULLIF(1, 2) FROM SYS_DUMMY;
SELECT NULLIF(1, NULL) FROM SYS_DUMMY;
```

下面的语句在两个值相等时返回空：

```sql
CREATE TABLE nif_demo (id INT, a NUMBER, b NUMBER);
INSERT INTO nif_demo VALUES (1, 10, 10);
INSERT INTO nif_demo VALUES (2, 10, 20);
SELECT id, NULLIF(a, b) FROM nif_demo ORDER BY id;
SELECT id FROM nif_demo WHERE NULLIF(a, b) IS NULL;
DROP TABLE nif_demo;
```

两个表达式相等时返回 `NULL`，否则返回第一个表达式。该函数常用于把特定值转成空值。

下面的语句把相等结果替换成 0：

```sql
CREATE TABLE nif_f (id INT, a NUMBER, b NUMBER);
INSERT INTO nif_f VALUES (1, 10, 10);
INSERT INTO nif_f VALUES (2, 10, 20);
SELECT id, NVL(NULLIF(a, b), 0) FROM nif_f ORDER BY id;
DROP TABLE nif_f;
```

