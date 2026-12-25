# BITXOR

## 语法

```
BITXOR(expr1, expr2)
```

## 用途

`BITXOR` 对两个整数做按位异或运算。对应位不同时结果位为 1，相同时结果位为 0。

## 参数

- `expr1`：第一个整数。
- `expr2`：第二个整数。

## 返回值

返回按位异或的结果。`BITXOR(1, 3)` 返回 2。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句计算按位异或：

```sql
SELECT BITXOR(1, 3) FROM SYS_DUMMY;
SELECT BITXOR(1, 1) FROM SYS_DUMMY;
SELECT BITXOR(NULL, 1) FROM SYS_DUMMY;
```

下面的语句对表中的两个整数做按位异或：

```sql
CREATE TABLE bxor_demo (id INT, a INT, b INT);
INSERT INTO bxor_demo VALUES (1, 1, 3);
INSERT INTO bxor_demo VALUES (2, 4, 1);
SELECT id, BITXOR(a, b) FROM bxor_demo ORDER BY id;
DROP TABLE bxor_demo;
```

