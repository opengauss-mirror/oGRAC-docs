# EXP

## 语法

```
EXP(n)
```

## 用途

`EXP` 返回 e 的 `n` 次幂。

- `n`：数值表达式。

返回 `e^n`。自然对数见 [LN](ln.md)。`EXP` 与 `LN` 互为逆运算。

## 参数

- `n`：数值表达式。

## 返回值

返回 `e^n`。`EXP(0)` 返回 1。`EXP(1)` 返回 e 的近似值。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回 e 的幂：

```sql
SELECT EXP(1) FROM SYS_DUMMY;
SELECT EXP(0) FROM SYS_DUMMY;
SELECT LN(EXP(1)) FROM SYS_DUMMY;
SELECT EXP(NULL) FROM SYS_DUMMY;
```

下面的语句计算表中数值的指数：

```sql
CREATE TABLE exp_demo (id INT, n NUMBER);
INSERT INTO exp_demo VALUES (1, 1);
INSERT INTO exp_demo VALUES (2, 2);
INSERT INTO exp_demo VALUES (3, 0);
SELECT id, EXP(n) FROM exp_demo ORDER BY id;
DROP TABLE exp_demo;
```

`EXP(0)` 返回 1。`EXP(1)` 返回自然常数 e 的近似值。

下面的语句用自然对数核对指数的往返结果：

```sql
CREATE TABLE exp_f (id INT, n NUMBER);
INSERT INTO exp_f VALUES (1, 1);
INSERT INTO exp_f VALUES (2, 2);
SELECT id, LN(EXP(n)) FROM exp_f ORDER BY id;
DROP TABLE exp_f;
```

