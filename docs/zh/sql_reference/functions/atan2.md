# ATAN2

## 语法

```
ATAN2(n1, n2)
```

## 用途

`ATAN2` 返回 `n1/n2` 的反正切，并用两个参数的符号确定象限。

- `n1`：纵坐标。

- `n2`：横坐标。

返回 `(-π, π]` 之间的弧度值。任一参数为 `NULL` 时返回 `NULL`。

## 参数

- `n1`：纵坐标。

- `n2`：横坐标。

## 返回值

返回 `(-π, π]` 之间的弧度值。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回指定坐标的反正切：

```sql
SELECT ATAN2(0.2, 0.3) FROM SYS_DUMMY;
SELECT ATAN2(0.2, NULL) FROM SYS_DUMMY;
SELECT ATAN2(1, 1) FROM SYS_DUMMY;
```

下面的语句按表中的坐标计算反正切：

```sql
CREATE TABLE atan2_demo (id INT, y NUMBER, x NUMBER);
INSERT INTO atan2_demo VALUES (1, 0.2, 0.3);
INSERT INTO atan2_demo VALUES (2, 1, 1);
INSERT INTO atan2_demo VALUES (3, -1, 1);
SELECT id, ATAN2(y, x) FROM atan2_demo ORDER BY id;
DROP TABLE atan2_demo;
```

下面的语句按反正切结果过滤：

```sql
CREATE TABLE atan2_f (id INT, y NUMBER, x NUMBER);
INSERT INTO atan2_f VALUES (1, 1, 1);
INSERT INTO atan2_f VALUES (2, -1, 1);
SELECT id FROM atan2_f WHERE ATAN2(y, x) > 0;
DROP TABLE atan2_f;
```

