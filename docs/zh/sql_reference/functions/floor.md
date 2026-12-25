# FLOOR

## 语法

```
FLOOR(n)
```

## 用途

`FLOOR` 返回小于或等于 `n` 的最大整数。

- `n`：数值表达式。

返回向下取整后的数值。`n` 为 `NULL` 时返回 `NULL`。

## 参数

- `n`：数值表达式。

## 返回值

返回向下取整后的数值。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句对正数、负数和整数做向下取整：

```sql
SELECT FLOOR(3.8) FROM SYS_DUMMY;
SELECT FLOOR(15.7) FROM SYS_DUMMY;
SELECT FLOOR(-3.2) FROM SYS_DUMMY;
SELECT FLOOR(10) FROM SYS_DUMMY;
SELECT FLOOR(NULL) FROM SYS_DUMMY;
```

下面的语句对正数和负数向下取整：

```sql
CREATE TABLE floor_demo (id INT, n NUMBER);
INSERT INTO floor_demo VALUES (1, 15.7);
INSERT INTO floor_demo VALUES (2, -15.7);
INSERT INTO floor_demo VALUES (3, 8);
SELECT id, FLOOR(n) FROM floor_demo ORDER BY id;
DROP TABLE floor_demo;
```

下面的语句按向下取整结果过滤：

```sql
CREATE TABLE floor_f (id INT, n NUMBER);
INSERT INTO floor_f VALUES (1, 15.7);
INSERT INTO floor_f VALUES (2, -15.7);
SELECT id FROM floor_f WHERE FLOOR(n) = 15;
DROP TABLE floor_f;
```

下面的语句按向下取整结果排序：

```sql
CREATE TABLE floor_s (id INT, n NUMBER);
INSERT INTO floor_s VALUES (1, 15.7);
INSERT INTO floor_s VALUES (2, -15.7);
SELECT id, FLOOR(n) FROM floor_s ORDER BY FLOOR(n);
DROP TABLE floor_s;
```

