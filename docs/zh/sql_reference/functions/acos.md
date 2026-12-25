# ACOS

## 语法

```
ACOS(n)
```

## 用途

`ACOS` 返回 `n` 的反余弦。结果以弧度表示。

- `n`：取值范围为 `[-1, 1]` 的数值表达式。超出该范围时报错。

返回 `[0, π]` 之间的弧度值。`n` 为 `NULL` 时返回 `NULL`。

## 参数

- `n`：取值范围为 `[-1, 1]` 的数值表达式。超出该范围时报错。

## 返回值

返回 `[0, π]` 之间的弧度值。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回反余弦值：

```sql
SELECT ACOS(0) FROM SYS_DUMMY;
SELECT ACOS(1) FROM SYS_DUMMY;
SELECT ACOS(-1) FROM SYS_DUMMY;
SELECT ACOS(NULL) FROM SYS_DUMMY;
SELECT COS(ACOS(1)) FROM SYS_DUMMY;
```

下面的语句对表中落在定义域内的值计算反余弦：

```sql
CREATE TABLE acos_demo (id INT, n NUMBER);
INSERT INTO acos_demo VALUES (1, 0);
INSERT INTO acos_demo VALUES (2, 1);
INSERT INTO acos_demo VALUES (3, -1);
SELECT id, ACOS(n), COS(ACOS(n)) FROM acos_demo ORDER BY id;
DROP TABLE acos_demo;
```

下面的语句用余弦函数核对反余弦的往返结果：

```sql
CREATE TABLE acos_f (id INT, n NUMBER);
INSERT INTO acos_f VALUES (1, 1);
SELECT id, COS(ACOS(n)) FROM acos_f;
DROP TABLE acos_f;
```

下面的语句计算 `0.5` 的反余弦，并按反余弦结果过滤：

```sql
SELECT ACOS(0.5) FROM SYS_DUMMY;
SELECT COS(ACOS(0.5)) FROM SYS_DUMMY;

CREATE TABLE acos_h (id INT, n NUMBER);
INSERT INTO acos_h VALUES (1, 0.5);
INSERT INTO acos_h VALUES (2, 1);
SELECT id FROM acos_h WHERE ACOS(n) > 0;
DROP TABLE acos_h;
```

