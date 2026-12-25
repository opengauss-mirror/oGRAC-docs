# VALUES

## 语法

```
VALUES(column)
```

## 用途

`VALUES` 用在 [INSERT](../statements/insert.md) 的 `ON DUPLICATE KEY UPDATE` 子句中，返回本次插入为该列准备的值。参数必须是列名。

## 参数

- `column`：目标表中的列名。

## 返回值

返回本次插入为该列准备的值。

## 空值

插入值为 `NULL` 时返回 `NULL`。

## 示例

下面的语句在主键冲突时用插入值更新已有行：

```sql
CREATE TABLE val_demo (id INT PRIMARY KEY, v INT);
INSERT INTO val_demo VALUES (1, 10);
INSERT INTO val_demo VALUES (1, 30) ON DUPLICATE KEY UPDATE v = VALUES(v);
SELECT id, v FROM val_demo;
DROP TABLE val_demo;
```

下面的语句同时更新两列：

```sql
CREATE TABLE val_demo2 (id INT PRIMARY KEY, v INT, name VARCHAR2(20));
INSERT INTO val_demo2 VALUES (1, 10, 'A');
INSERT INTO val_demo2 VALUES (1, 40, 'B') ON DUPLICATE KEY UPDATE v = VALUES(v), name = VALUES(name);
SELECT id, v, name FROM val_demo2;
DROP TABLE val_demo2;
```

