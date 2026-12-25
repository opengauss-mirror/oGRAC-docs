# ARRAY_LENGTH

## 语法

```
ARRAY_LENGTH(array_expr)
```

## 用途

`ARRAY_LENGTH` 返回数组中的元素个数。参数必须是数组表达式。可以用 [ARRAY_AGG](array_agg.md) 先把一组值收成数组。

## 参数

- `array_expr`：数组表达式。

## 返回值

返回元素个数。`ARRAY_LENGTH(ARRAY_AGG(dummy))` 对 `SYS_DUMMY` 返回 `1`。

## 空值

`array_expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回数组长度：

```sql
SELECT ARRAY_LENGTH(ARRAY_AGG(dummy)) FROM SYS_DUMMY;
```

下面的语句先按组聚合，再返回每组数组的长度：

```sql
CREATE TABLE alen_demo (id INT, dept INT);
INSERT INTO alen_demo VALUES (1, 10);
INSERT INTO alen_demo VALUES (2, 10);
INSERT INTO alen_demo VALUES (3, 20);
SELECT dept, ARRAY_LENGTH(ARRAY_AGG(id)) FROM alen_demo GROUP BY dept ORDER BY dept;
DROP TABLE alen_demo;
```

