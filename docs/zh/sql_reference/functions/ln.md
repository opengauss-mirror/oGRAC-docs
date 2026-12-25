# LN

## 语法

```
LN(n)
```

## 用途

`LN` 返回 `n` 的自然对数。自然对数以 e 为底。

- `n`：大于 0 的数值表达式。

`n` 小于或等于 0 时报错。自然对数也可以写成 `LOG(n)`。指定底数的对数见 [LOG](log.md)。

## 参数

- `n`：大于 0 的数值表达式。

## 返回值

返回自然对数值。`LN(1)` 返回 0。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回自然对数：

```sql
SELECT LN(1) FROM SYS_DUMMY;
SELECT LN(EXP(1)) FROM SYS_DUMMY;
SELECT LN(NULL) FROM SYS_DUMMY;
```

下面的语句计算表中正数的自然对数：

```sql
CREATE TABLE ln_demo (id INT, n NUMBER);
INSERT INTO ln_demo VALUES (1, 1);
INSERT INTO ln_demo VALUES (2, 10);
SELECT id, LN(n) FROM ln_demo ORDER BY id;
DROP TABLE ln_demo;
```

参数必须大于 0。`LN(1)` 返回 0。常用对数见 [LOG](log.md)。

下面的语句用指数函数核对自然对数的往返结果：

```sql
CREATE TABLE ln_f (id INT, n NUMBER);
INSERT INTO ln_f VALUES (1, 1);
INSERT INTO ln_f VALUES (2, 10);
SELECT id, EXP(LN(n)) FROM ln_f ORDER BY id;
DROP TABLE ln_f;
```

