# LOG

## 语法

```
LOG(n)
LOG(m, n)
```

## 用途

`LOG` 返回对数。只给出一个参数时，返回自然对数。给出两个参数时，返回以 `m` 为底 `n` 的对数。

- `n`：真数，必须大于 0。

- `m`：底数，必须大于 0 且不等于 1。

自然对数也可以使用 [LN](ln.md)。`LOG(10, 100)` 返回 2。`LOG(1)` 返回 0。

## 参数

- `n`：真数，必须大于 0。

- `m`：底数，必须大于 0 且不等于 1。

## 返回值

返回对数值。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回对数：

```sql
SELECT LOG(1) FROM SYS_DUMMY;
SELECT LOG(10) FROM SYS_DUMMY;
SELECT LOG(10, 100) FROM SYS_DUMMY;
SELECT LOG(2, 8) FROM SYS_DUMMY;
SELECT LOG(10, NULL) FROM SYS_DUMMY;
SELECT LOG(NULL) FROM SYS_DUMMY;
```

下面的语句计算表中数值的常用对数：

```sql
CREATE TABLE log_demo (id INT, n NUMBER);
INSERT INTO log_demo VALUES (1, 100);
INSERT INTO log_demo VALUES (2, 1000);
SELECT id, LOG(10, n) FROM log_demo ORDER BY id;
DROP TABLE log_demo;
```

底数必须大于 0 且不等于 1，真数必须大于 0。`LOG(10, 100)` 返回 2。

下面的语句同时返回常用对数和自然对数：

```sql
CREATE TABLE log_f (id INT, n NUMBER);
INSERT INTO log_f VALUES (1, 100);
INSERT INTO log_f VALUES (2, 1000);
SELECT id, LOG(10, n), LN(n), LOG(n) FROM log_f ORDER BY id;
DROP TABLE log_f;
```
