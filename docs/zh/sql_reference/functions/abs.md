# ABS

## 语法

```
ABS(n)
```

## 用途

`ABS` 返回 `n` 的绝对值。

该函数接受任何数值类型，或任何能隐式转换为数值类型的非数值类型。返回类型与参数转换后的数值类型相同。

- `n`：数值表达式。可以是 `NUMBER`、`INTEGER`、`BINARY_FLOAT`、`BINARY_DOUBLE`，或能转换为这些类型的字符值。

- 正数和零保持不变，负数变为对应的正数。

- `n` 为 `NULL` 时返回 `NULL`。

## 参数

- `n`：数值表达式。可以是 `NUMBER`、`INTEGER`、`BINARY_FLOAT`、`BINARY_DOUBLE`，或能转换为这些类型的字符值。

## 返回值

`ABS` 返回 `n` 的绝对值。返回类型与参数转换后的数值类型相同。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回 `-15` 的绝对值：

```sql
SELECT ABS(-15) FROM SYS_DUMMY;
```

下面的语句分别返回正数、零和字符数值的绝对值：

```sql
SELECT ABS(15) FROM SYS_DUMMY;
SELECT ABS(0) FROM SYS_DUMMY;
SELECT ABS('-12.5') FROM SYS_DUMMY;
```

下面的语句按绝对值过滤并汇总表中的数值：

```sql
CREATE TABLE abs_demo (id INT, n NUMBER);
INSERT INTO abs_demo VALUES (1, -15);
INSERT INTO abs_demo VALUES (2, 8);
INSERT INTO abs_demo VALUES (3, NULL);
SELECT id, ABS(n) FROM abs_demo ORDER BY id;
SELECT id FROM abs_demo WHERE ABS(n) > 10;
SELECT SUM(ABS(n)) FROM abs_demo;
DROP TABLE abs_demo;
```

下面的语句按绝对值排序：

```sql
CREATE TABLE abs_s (id INT, n NUMBER);
INSERT INTO abs_s VALUES (1, -15);
INSERT INTO abs_s VALUES (2, 8);
SELECT id, ABS(n) FROM abs_s ORDER BY ABS(n);
DROP TABLE abs_s;
```

