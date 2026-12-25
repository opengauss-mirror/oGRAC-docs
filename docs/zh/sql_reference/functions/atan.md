# ATAN

## 语法

```
ATAN(n)
```

## 用途

`ATAN` 返回 `n` 的反正切，结果以弧度表示。

- `n`：数值表达式。

返回 `(-π/2, π/2)` 之间的弧度值。两个参数的反正切见 [ATAN2](atan2.md)。

## 参数

- `n`：数值表达式。

## 返回值

返回 `(-π/2, π/2)` 之间的弧度值。`ATAN(0)` 返回 0。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回反正切值：

```sql
SELECT ATAN(1) FROM SYS_DUMMY;
SELECT ATAN(0) FROM SYS_DUMMY;
SELECT ATAN(NULL) FROM SYS_DUMMY;
SELECT TAN(ATAN(1)) FROM SYS_DUMMY;
```

下面的语句计算表中数值的反正切：

```sql
CREATE TABLE atan_demo (id INT, n NUMBER);
INSERT INTO atan_demo VALUES (1, 0);
INSERT INTO atan_demo VALUES (2, 1);
INSERT INTO atan_demo VALUES (3, -1);
SELECT id, ATAN(n) FROM atan_demo ORDER BY id;
DROP TABLE atan_demo;
```

结果以弧度表示。需要按角度理解时，先把输入换算成弧度再调用该函数。

下面的语句用正切函数核对反正切的往返结果：

```sql
CREATE TABLE atan_f (id INT, n NUMBER);
INSERT INTO atan_f VALUES (1, 1);
SELECT id, TAN(ATAN(n)) FROM atan_f;
DROP TABLE atan_f;
```

下面的语句按反正切结果过滤：

```sql
SELECT ATAN(0), TAN(ATAN(0)) FROM SYS_DUMMY;

CREATE TABLE atan_z (id INT, n NUMBER);
INSERT INTO atan_z VALUES (1, 0);
INSERT INTO atan_z VALUES (2, 1);
SELECT id FROM atan_z WHERE ATAN(n) = 0;
DROP TABLE atan_z;
```

