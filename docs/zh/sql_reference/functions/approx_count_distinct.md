# APPROX_COUNT_DISTINCT

## 语法

```
APPROX_COUNT_DISTINCT(expr)
```

## 用途

`APPROX_COUNT_DISTINCT` 返回表达式不重复值个数的近似值。它适合在大数据量上快速估计基数。需要精确结果时使用 `COUNT(DISTINCT expr)`。

## 参数

- `expr`：待统计的表达式。

## 返回值

返回近似的不重复值个数。`APPROX_COUNT_DISTINCT(dummy)` 对 `SYS_DUMMY` 返回 `1`。

## 空值

忽略 `NULL`。没有非空输入时返回 0。

## 示例

下面的语句估计不重复值个数：

```sql
SELECT APPROX_COUNT_DISTINCT(dummy) FROM SYS_DUMMY;
```

下面的语句按部门估计不重复编号个数：

```sql
CREATE TABLE acd_demo (id INT, dept INT);
INSERT INTO acd_demo VALUES (1, 10);
INSERT INTO acd_demo VALUES (1, 10);
INSERT INTO acd_demo VALUES (2, 20);
SELECT dept, APPROX_COUNT_DISTINCT(id) FROM acd_demo GROUP BY dept ORDER BY dept;
DROP TABLE acd_demo;
```

