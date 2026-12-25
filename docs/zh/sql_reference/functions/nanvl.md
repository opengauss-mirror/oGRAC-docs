# NANVL

## 语法

```
NANVL(n1, n2)
```

## 用途

`NANVL` 在第一个参数为 NaN 时返回替代值，否则返回第一个参数。

- `n1`：待检查的数值或二进制浮点数。

- `n2`：`n1` 为 NaN 时返回的替代值。

`n1` 不是 NaN 时返回 `n1`；`n1` 为 NaN 时返回 `n2`。`n1` 为 `NULL` 时返回 `NULL`。

## 参数

- `n1`：待检查的数值或二进制浮点数。

- `n2`：`n1` 为 NaN 时返回的替代值。

## 返回值

`NANVL` 在第一个参数为 NaN 时返回替代值，否则返回第一个参数。`n1` 不是 NaN 时返回 `n1`；`n1` 为 NaN 时返回 `n2`。

## 空值

`n1` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句检查普通数值，结果仍返回第一个参数：

```sql
SELECT NANVL(0, 123) FROM SYS_DUMMY;
SELECT NANVL(0, NULL) FROM SYS_DUMMY;
SELECT NANVL(BINARY_FLOAT_NAN, 0) FROM SYS_DUMMY;
SELECT NANVL(BINARY_DOUBLE_NAN, 0) FROM SYS_DUMMY;
SELECT NANVL(BINARY_DOUBLE_INFINITY, 0) FROM SYS_DUMMY;
SELECT NANVL(TO_BINARY_FLOAT('1.5'), 0) FROM SYS_DUMMY;
```

下面的语句把表中的非数值替换成 0：

```sql
CREATE TABLE nanvl_demo (id INT, n BINARY_FLOAT);
INSERT INTO nanvl_demo VALUES (1, 1.5);
INSERT INTO nanvl_demo VALUES (2, TO_BINARY_FLOAT('NaN'));
SELECT id, NANVL(n, 0) FROM nanvl_demo ORDER BY id;
SELECT id FROM nanvl_demo WHERE NANVL(n, 0) = 0;
DROP TABLE nanvl_demo;
```

`n1` 为 `NULL` 时返回 `NULL`，不会改用第二个参数。需要同时处理空值和非数值时，先用 `NANVL`，再用 `NVL`：

```sql
SELECT NANVL(NULL, 0) FROM SYS_DUMMY;
SELECT NVL(NANVL(BINARY_FLOAT_NAN, 0), 0) FROM SYS_DUMMY;

CREATE TABLE nanvl_f (id INT, n BINARY_FLOAT);
INSERT INTO nanvl_f VALUES (1, NULL);
INSERT INTO nanvl_f VALUES (2, TO_BINARY_FLOAT('NaN'));
SELECT id, NVL(NANVL(n, 0), 0) FROM nanvl_f ORDER BY id;
DROP TABLE nanvl_f;
```

