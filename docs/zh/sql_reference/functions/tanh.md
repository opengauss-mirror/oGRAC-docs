# TANH

## 语法

```
TANH(n)
```

## 用途

`TANH` 返回 `n` 的双曲正切。

- `n`：数值表达式。

返回双曲正切值。双曲正弦和双曲余弦见 [SINH](sinh.md) 和 [COSH](cosh.md)。

## 参数

- `n`：数值表达式。

## 返回值

返回双曲正切值。`TANH(0)` 返回 0。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回双曲正切：

```sql
SELECT TANH(0) FROM SYS_DUMMY;
SELECT TANH(1) FROM SYS_DUMMY;
SELECT TANH(NULL) FROM SYS_DUMMY;
```

下面的语句计算表中数值的双曲正切：

```sql
CREATE TABLE tanh_demo (id INT, n NUMBER);
INSERT INTO tanh_demo VALUES (1, 0);
INSERT INTO tanh_demo VALUES (2, 1);
SELECT id, TANH(n) FROM tanh_demo ORDER BY id;
DROP TABLE tanh_demo;
```

参数为 0 时返回 0。该函数接受数值类型，或能转换成数值的字符值。

下面的语句按双曲正切结果过滤：

```sql
CREATE TABLE tanh_f (id INT, n NUMBER);
INSERT INTO tanh_f VALUES (1, 0);
INSERT INTO tanh_f VALUES (2, 1);
SELECT id FROM tanh_f WHERE TANH(n) >= 0 ORDER BY id;
DROP TABLE tanh_f;
```

