# BITOR

## 语法

```
BITOR(expr1, expr2)
```

## 用途

`BITOR` 对两个整数做按位或运算。对应位只要有一个为 1，结果位就是 1。

## 参数

- `expr1`：第一个整数。
- `expr2`：第二个整数。

## 返回值

返回按位或的结果。`BITOR(1, 2)` 返回 3。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句计算按位或：

```sql
SELECT BITOR(1, 2) FROM SYS_DUMMY;
SELECT BITOR(1, 1) FROM SYS_DUMMY;
SELECT BITOR(NULL, 1) FROM SYS_DUMMY;
```

下面的语句对表中的两个整数做按位或：

```sql
CREATE TABLE bor_demo (id INT, a INT, b INT);
INSERT INTO bor_demo VALUES (1, 1, 2);
INSERT INTO bor_demo VALUES (2, 4, 1);
SELECT id, BITOR(a, b) FROM bor_demo ORDER BY id;
DROP TABLE bor_demo;
```

