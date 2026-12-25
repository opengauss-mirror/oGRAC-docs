# POWER

## 语法

```
POWER(n1, n2)
```

## 用途

`POWER` 返回 `n1` 的 `n2` 次幂。

- `n1`：底数。

- `n2`：指数。

指数可以是小数或负数。`POWER(n, 2)` 相当于平方。平方根见 [SQRT](sqrt.md)。

## 参数

- `n1`：底数。

- `n2`：指数。

## 返回值

返回幂运算结果。`POWER(3, 2)` 返回 9。`POWER(9, 0.5)` 返回 3。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回幂运算结果：

```sql
SELECT POWER(3, 2) FROM SYS_DUMMY;
SELECT POWER(9, 0.5) FROM SYS_DUMMY;
SELECT POWER(2, -1) FROM SYS_DUMMY;
SELECT POWER(3, NULL) FROM SYS_DUMMY;
```

下面的语句计算平方和平方根：

```sql
CREATE TABLE power_demo (id INT, n NUMBER);
INSERT INTO power_demo VALUES (1, 3);
INSERT INTO power_demo VALUES (2, 9);
SELECT id, POWER(n, 2), POWER(n, 0.5) FROM power_demo ORDER BY id;
DROP TABLE power_demo;
```

下面的语句按平方结果过滤：

```sql
CREATE TABLE power_f (id INT, n NUMBER);
INSERT INTO power_f VALUES (1, 3);
INSERT INTO power_f VALUES (2, 9);
SELECT id FROM power_f WHERE POWER(n, 2) = 9;
DROP TABLE power_f;
```

