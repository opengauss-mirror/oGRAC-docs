# REMAINDER

## 语法

```
REMAINDER(n1, n2)
```

## 用途

`REMAINDER` 返回 `n1` 除以 `n2` 后按最接近整数取商得到的余数。

- `n1`：被除数。

- `n2`：除数。

返回余数。任一参数为 `NULL` 时返回 `NULL`。

## 参数

- `n1`：被除数。

- `n2`：除数。

## 返回值

返回余数。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回 11 除以 4 的余数：

```sql
SELECT REMAINDER(11, 4) FROM SYS_DUMMY;
SELECT REMAINDER(11, NULL) FROM SYS_DUMMY;
```

下面的语句计算余数，结果符号跟随被除数：

```sql
CREATE TABLE rem_demo (id INT, a NUMBER, b NUMBER);
INSERT INTO rem_demo VALUES (1, 11, 4);
INSERT INTO rem_demo VALUES (2, 10, 3);
INSERT INTO rem_demo VALUES (3, -11, 4);
SELECT id, REMAINDER(a, b) FROM rem_demo ORDER BY id;
DROP TABLE rem_demo;
```

结果符号跟随被除数。需要按除法余数过滤时，也可以使用 [MOD](mod.md)。

下面的语句把 `REMAINDER` 与 `MOD` 对照，并按余数过滤：

```sql
SELECT REMAINDER(11, 4), MOD(11, 4) FROM SYS_DUMMY;
SELECT REMAINDER(-11, 4), MOD(-11, 4) FROM SYS_DUMMY;

CREATE TABLE rem_f (id INT, a NUMBER, b NUMBER);
INSERT INTO rem_f VALUES (1, 11, 4);
INSERT INTO rem_f VALUES (2, 10, 3);
SELECT id FROM rem_f WHERE REMAINDER(a, b) = -1;
DROP TABLE rem_f;
```

下面的语句演示计算两数相除的余数：

```sql
SELECT REMAINDER(11, 4) FROM SYS_DUMMY;
SELECT REMAINDER(-11, 4) FROM SYS_DUMMY;
```
