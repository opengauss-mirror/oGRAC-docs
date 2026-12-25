# ASIN

## 语法

```
ASIN(n)
```

## 用途

`ASIN` 返回 `n` 的反正弦，结果以弧度表示。

- `n`：取值范围为 `[-1, 1]` 的数值表达式。

返回 `[-π/2, π/2]` 之间的弧度值。超出取值范围时报错。反余弦见 [ACOS](acos.md)。

## 参数

- `n`：取值范围为 `[-1, 1]` 的数值表达式。

## 返回值

返回 `[-π/2, π/2]` 之间的弧度值。`ASIN(0)` 返回 0。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回反正弦值：

```sql
SELECT ASIN(0) FROM SYS_DUMMY;
SELECT ASIN(1) FROM SYS_DUMMY;
SELECT ASIN(-1) FROM SYS_DUMMY;
SELECT ASIN(NULL) FROM SYS_DUMMY;
SELECT SIN(ASIN(0)) FROM SYS_DUMMY;
```

下面的语句对表中落在定义域内的值计算反正弦：

```sql
CREATE TABLE asin_demo (id INT, n NUMBER);
INSERT INTO asin_demo VALUES (1, 0);
INSERT INTO asin_demo VALUES (2, 1);
INSERT INTO asin_demo VALUES (3, -1);
SELECT id, ASIN(n), SIN(ASIN(n)) FROM asin_demo ORDER BY id;
DROP TABLE asin_demo;
```

下面的语句用正弦函数核对反正弦的往返结果：

```sql
CREATE TABLE asin_f (id INT, n NUMBER);
INSERT INTO asin_f VALUES (1, 1);
SELECT id, SIN(ASIN(n)) FROM asin_f;
DROP TABLE asin_f;
```

下面的语句按反正弦结果过滤：

```sql
SELECT ASIN(0.5) FROM SYS_DUMMY;
SELECT SIN(ASIN(0.5)) FROM SYS_DUMMY;

CREATE TABLE asin_h (id INT, n NUMBER);
INSERT INTO asin_h VALUES (1, 0);
INSERT INTO asin_h VALUES (2, 1);
SELECT id FROM asin_h WHERE ASIN(n) = 0;
DROP TABLE asin_h;
```

