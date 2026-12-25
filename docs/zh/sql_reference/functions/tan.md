# TAN

## 语法

```
TAN(n)
```

## 用途

`TAN` 返回 `n` 的正切，`n` 以弧度表示。

- `n`：弧度值。

返回正切值。正弦和余弦见 [SIN](sin.md) 和 [COS](cos.md)。

## 参数

- `n`：弧度值，数值表达式。

## 返回值

返回正切值。`TAN(0)` 返回 0。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回正切值：

```sql
SELECT TAN(0) FROM SYS_DUMMY;
SELECT TAN(NULL) FROM SYS_DUMMY;
SELECT TAN(0.5) FROM SYS_DUMMY;
```

下面的语句计算表中弧度值的正切：

```sql
CREATE TABLE tan_demo (id INT, n NUMBER);
INSERT INTO tan_demo VALUES (1, 0);
INSERT INTO tan_demo VALUES (2, 1);
SELECT id, TAN(n) FROM tan_demo ORDER BY id;
DROP TABLE tan_demo;
```

参数使用弧度。`TAN(0)` 返回 0。需要按角度计算时，先把角度换算成弧度。

下面的语句同时返回正切和反正切往返结果：

```sql
CREATE TABLE tan_f (id INT, n NUMBER);
INSERT INTO tan_f VALUES (1, 0);
INSERT INTO tan_f VALUES (2, 1);
SELECT id, TAN(n), ATAN(TAN(0)) FROM tan_f ORDER BY id;
DROP TABLE tan_f;
```

下面的语句按正切结果过滤：

```sql
SELECT TAN(0), ATAN(0) FROM SYS_DUMMY;

CREATE TABLE tan_z (id INT, n NUMBER);
INSERT INTO tan_z VALUES (1, 0);
INSERT INTO tan_z VALUES (2, 1);
SELECT id FROM tan_z WHERE TAN(n) = 0;
DROP TABLE tan_z;
```

