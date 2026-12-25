# SQRT

## 语法

```
SQRT(n)
```

## 用途

`SQRT` 返回 `n` 的平方根。

- `n`：大于或等于 0 的数值表达式。

`n` 为负数时报错。平方运算见乘法操作符，或使用 `POWER(n, 2)`。

## 参数

- `n`：大于或等于 0 的数值表达式。

## 返回值

返回平方根。`SQRT(0)` 返回 0。`SQRT(26)` 返回约 5.099。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回平方根：

```sql
SELECT SQRT(26) FROM SYS_DUMMY;
SELECT SQRT(0) FROM SYS_DUMMY;
SELECT SQRT(NULL) FROM SYS_DUMMY;
SELECT SQRT(POWER(5, 2)) FROM SYS_DUMMY;
```

下面的语句计算表中非负数的平方根：

```sql
CREATE TABLE sqrt_demo (id INT, n NUMBER);
INSERT INTO sqrt_demo VALUES (1, 9);
INSERT INTO sqrt_demo VALUES (2, 16);
INSERT INTO sqrt_demo VALUES (3, 0);
SELECT id, SQRT(n) FROM sqrt_demo ORDER BY id;
DROP TABLE sqrt_demo;
```

参数必须大于等于 0。`SQRT(9)` 返回 3。平方见 [POWER](power.md)。

下面的语句按平方根结果过滤：

```sql
CREATE TABLE sqrt_f (id INT, n NUMBER);
INSERT INTO sqrt_f VALUES (1, 9);
INSERT INTO sqrt_f VALUES (2, 16);
SELECT id FROM sqrt_f WHERE SQRT(n) = 3;
DROP TABLE sqrt_f;
```

