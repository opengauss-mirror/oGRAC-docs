# SIN

## 语法

```
SIN(n)
```

## 用途

`SIN` 返回 `n` 的正弦，`n` 以弧度表示。

- `n`：弧度值。

返回 `[-1, 1]` 之间的正弦值。角度值需要先换算成弧度。余弦见 [COS](cos.md)。

## 参数

- `n`：弧度值，数值表达式。

## 返回值

返回 `[-1, 1]` 之间的正弦值。`SIN(0)` 返回 0。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回正弦值：

```sql
SELECT SIN(0) FROM SYS_DUMMY;
SELECT SIN(3.1415926535 / 2) FROM SYS_DUMMY;
SELECT SIN(NULL) FROM SYS_DUMMY;
SELECT SIN(0) * SIN(0) + COS(0) * COS(0) FROM SYS_DUMMY;
```

下面的语句计算表中弧度值的正弦：

```sql
CREATE TABLE sin_demo (id INT, n NUMBER);
INSERT INTO sin_demo VALUES (1, 0);
INSERT INTO sin_demo VALUES (2, 1);
SELECT id, SIN(n) FROM sin_demo ORDER BY id;
DROP TABLE sin_demo;
```

参数使用弧度。`SIN(0)` 返回 0。需要按角度计算时，先把角度换算成弧度。

下面的语句同时计算正弦和余弦，并核对平方和：

```sql
CREATE TABLE sin_f (id INT, n NUMBER);
INSERT INTO sin_f VALUES (1, 0);
INSERT INTO sin_f VALUES (2, 1);
SELECT id, SIN(n) * SIN(n) + COS(n) * COS(n) FROM sin_f ORDER BY id;
DROP TABLE sin_f;
```

下面的语句按正弦结果过滤：

```sql
SELECT SIN(0), COS(0) FROM SYS_DUMMY;

CREATE TABLE sin_z (id INT, n NUMBER);
INSERT INTO sin_z VALUES (1, 0);
INSERT INTO sin_z VALUES (2, 1);
SELECT id FROM sin_z WHERE SIN(n) = 0;
DROP TABLE sin_z;
```

