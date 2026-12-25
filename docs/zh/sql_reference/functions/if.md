# IF

## 语法

```
IF(condition, true_expr, false_expr)
```

## 用途

`IF` 按条件返回两个表达式之一。条件为真时返回 `true_expr`，否则返回 `false_expr`。条件为 `NULL` 时按假处理。

## 参数

- `condition`：条件表达式。
- `true_expr`：条件为真时返回的值。
- `false_expr`：条件为假或 `NULL` 时返回的值。

## 返回值

返回 `true_expr` 或 `false_expr`。返回类型由这两个表达式共同决定。

## 空值

`condition` 为 `NULL` 时返回 `false_expr`。被选中的表达式为 `NULL` 时返回 `NULL`。

## 示例

下面的语句按条件返回不同文本：

```sql
SELECT IF(1 = 1, 'Y', 'N') FROM SYS_DUMMY;
SELECT IF(1 = 0, 'Y', 'N') FROM SYS_DUMMY;
SELECT IF(NULL, 'Y', 'N') FROM SYS_DUMMY;
```

下面的语句按表中的数值返回状态：

```sql
CREATE TABLE if_demo (id INT, score INT);
INSERT INTO if_demo VALUES (1, 80);
INSERT INTO if_demo VALUES (2, 50);
SELECT id, IF(score >= 60, 'PASS', 'FAIL') FROM if_demo ORDER BY id;
DROP TABLE if_demo;
```

