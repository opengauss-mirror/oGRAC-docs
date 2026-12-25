# CEIL

## 语法

```
CEIL(n)
```

## 用途

`CEIL` 返回大于或等于 `n` 的最小整数。

- `n`：数值表达式。可以是整数、小数或能转换为数值的字符值。

返回向上取整后的数值。正数向上远离零，负数向上靠近零。`n` 为 `NULL` 时返回 `NULL`。

## 参数

- `n`：数值表达式。可以是整数、小数或能转换为数值的字符值。

## 返回值

返回向上取整后的数值。正数向上远离零，负数向上靠近零。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句对正数、负数和整数做向上取整：

```sql
SELECT CEIL(15.7) FROM SYS_DUMMY;
SELECT CEIL(3.2) FROM SYS_DUMMY;
SELECT CEIL(-3.2) FROM SYS_DUMMY;
SELECT CEIL(10) FROM SYS_DUMMY;
SELECT CEIL(NULL) FROM SYS_DUMMY;
```

下面的语句对正数和负数向上取整：

```sql
CREATE TABLE ceil_demo (id INT, n NUMBER);
INSERT INTO ceil_demo VALUES (1, 15.7);
INSERT INTO ceil_demo VALUES (2, -15.7);
INSERT INTO ceil_demo VALUES (3, 8);
SELECT id, CEIL(n) FROM ceil_demo ORDER BY id;
DROP TABLE ceil_demo;
```

下面的语句按向上取整结果过滤：

```sql
CREATE TABLE ceil_f (id INT, n NUMBER);
INSERT INTO ceil_f VALUES (1, 15.7);
INSERT INTO ceil_f VALUES (2, 8);
SELECT id FROM ceil_f WHERE CEIL(n) >= 16;
DROP TABLE ceil_f;
```

下面的语句按向上取整结果排序：

```sql
CREATE TABLE ceil_s (id INT, n NUMBER);
INSERT INTO ceil_s VALUES (1, 15.7);
INSERT INTO ceil_s VALUES (2, -15.7);
SELECT id, CEIL(n) FROM ceil_s ORDER BY CEIL(n);
DROP TABLE ceil_s;
```

