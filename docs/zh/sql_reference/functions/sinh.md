# SINH

## 语法

```
SINH(n)
```

## 用途

`SINH` 返回 `n` 的双曲正弦。

- `n`：数值表达式。

返回双曲正弦值。双曲余弦见 [COSH](cosh.md)。

## 参数

- `n`：数值表达式。

## 返回值

返回双曲正弦值。`SINH(0)` 返回 0。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回双曲正弦：

```sql
SELECT SINH(0) FROM SYS_DUMMY;
SELECT SINH(1) FROM SYS_DUMMY;
SELECT SINH(NULL) FROM SYS_DUMMY;
```

下面的语句计算表中数值的双曲正弦：

```sql
CREATE TABLE sinh_demo (id INT, n NUMBER);
INSERT INTO sinh_demo VALUES (1, 0);
INSERT INTO sinh_demo VALUES (2, 1);
SELECT id, SINH(n) FROM sinh_demo ORDER BY id;
DROP TABLE sinh_demo;
```

参数为 0 时返回 0。该函数接受数值类型，或能转换成数值的字符值。

下面的语句同时返回双曲正弦和双曲余弦：

```sql
CREATE TABLE sinh_f (id INT, n NUMBER);
INSERT INTO sinh_f VALUES (1, 0);
INSERT INTO sinh_f VALUES (2, 1);
SELECT id, SINH(n), COSH(n) FROM sinh_f ORDER BY id;
DROP TABLE sinh_f;
```

