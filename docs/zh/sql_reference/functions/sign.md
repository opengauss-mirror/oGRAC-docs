# SIGN

## 语法

```
SIGN(n)
```

## 用途

`SIGN` 返回 `n` 的符号。

- `n`：数值表达式。

`n < 0` 返回 `-1`，`n = 0` 返回 `0`，`n > 0` 返回 `1`。绝对值见 [ABS](abs.md)。

## 参数

- `n`：数值表达式。

## 返回值

`n < 0` 返回 `-1`，`n = 0` 返回 `0`，`n > 0` 返回 `1`。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回符号：

```sql
SELECT SIGN(-15) FROM SYS_DUMMY;
SELECT SIGN(0) FROM SYS_DUMMY;
SELECT SIGN(15) FROM SYS_DUMMY;
SELECT SIGN(NULL) FROM SYS_DUMMY;
```

下面的语句返回正数、零和负数的符号：

```sql
CREATE TABLE sign_demo (id INT, n NUMBER);
INSERT INTO sign_demo VALUES (1, -15);
INSERT INTO sign_demo VALUES (2, 0);
INSERT INTO sign_demo VALUES (3, 8);
SELECT id, SIGN(n) FROM sign_demo ORDER BY id;
SELECT id FROM sign_demo WHERE SIGN(n) < 0;
DROP TABLE sign_demo;
```

下面的语句选出符号为正的行：

```sql
CREATE TABLE sign_f (id INT, n NUMBER);
INSERT INTO sign_f VALUES (1, -15);
INSERT INTO sign_f VALUES (2, 8);
SELECT id FROM sign_f WHERE SIGN(n) = 1;
DROP TABLE sign_f;
```

