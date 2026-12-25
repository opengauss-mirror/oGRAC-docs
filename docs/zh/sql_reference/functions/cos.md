# COS

## 语法

```
COS(n)
```

## 用途

`COS` 返回 `n` 的余弦，`n` 以弧度表示。

- `n`：弧度值。

返回 `[-1, 1]` 之间的余弦值。角度值需要先换算成弧度。正弦见 [SIN](sin.md)。

## 参数

- `n`：弧度值，数值表达式。

## 返回值

返回 `[-1, 1]` 之间的余弦值。`COS(0)` 返回 1。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回余弦值：

```sql
SELECT COS(0) FROM SYS_DUMMY;
SELECT COS(3.1415926535) FROM SYS_DUMMY;
SELECT COS(NULL) FROM SYS_DUMMY;
```

下面的语句计算表中弧度值的余弦：

```sql
CREATE TABLE cos_demo (id INT, n NUMBER);
INSERT INTO cos_demo VALUES (1, 0);
INSERT INTO cos_demo VALUES (2, 1);
SELECT id, COS(n) FROM cos_demo ORDER BY id;
DROP TABLE cos_demo;
```

参数使用弧度。`COS(0)` 返回 1。需要按角度计算时，先把角度换算成弧度。

下面的语句同时返回余弦和反余弦往返结果：

```sql
CREATE TABLE cos_f (id INT, n NUMBER);
INSERT INTO cos_f VALUES (1, 0);
INSERT INTO cos_f VALUES (2, 1);
SELECT id, COS(n), ACOS(COS(0)) FROM cos_f ORDER BY id;
DROP TABLE cos_f;
```

下面的语句按余弦结果过滤：

```sql
SELECT COS(0), SIN(0) FROM SYS_DUMMY;

CREATE TABLE cos_z (id INT, n NUMBER);
INSERT INTO cos_z VALUES (1, 0);
INSERT INTO cos_z VALUES (2, 1);
SELECT id FROM cos_z WHERE COS(n) = 1;
DROP TABLE cos_z;
```

