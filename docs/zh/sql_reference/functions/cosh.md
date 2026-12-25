# COSH

## 语法

```
COSH(n)
```

## 用途

`COSH` 返回 `n` 的双曲余弦。

- `n`：数值表达式。

返回双曲余弦值。双曲正弦见 [SINH](sinh.md)。

## 参数

- `n`：数值表达式。

## 返回值

返回双曲余弦值。`COSH(0)` 返回 1。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回双曲余弦：

```sql
SELECT COSH(0) FROM SYS_DUMMY;
SELECT COSH(1) FROM SYS_DUMMY;
SELECT COSH(NULL) FROM SYS_DUMMY;
```

下面的语句计算表中数值的双曲余弦：

```sql
CREATE TABLE cosh_demo (id INT, n NUMBER);
INSERT INTO cosh_demo VALUES (1, 0);
INSERT INTO cosh_demo VALUES (2, 1);
SELECT id, COSH(n) FROM cosh_demo ORDER BY id;
DROP TABLE cosh_demo;
```

参数为 0 时返回 1。该函数接受数值类型，或能转换成数值的字符值。

下面的语句按双曲余弦结果过滤：

```sql
CREATE TABLE cosh_f (id INT, n NUMBER);
INSERT INTO cosh_f VALUES (1, 0);
INSERT INTO cosh_f VALUES (2, 1);
SELECT id FROM cosh_f WHERE COSH(n) >= 1 ORDER BY id;
DROP TABLE cosh_f;
```

