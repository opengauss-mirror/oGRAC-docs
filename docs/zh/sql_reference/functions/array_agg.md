# ARRAY_AGG

## 语法

```
ARRAY_AGG([DISTINCT | ALL] expr)
```

## 用途

`ARRAY_AGG` 把一组值收成数组。它可以作为聚合函数使用。元素个数可以用 [ARRAY_LENGTH](array_length.md) 读取。

## 参数

- `DISTINCT`：先去掉重复值再收集。
- `ALL`：保留重复值。省略 `DISTINCT` 和 `ALL` 时按 `ALL` 处理。
- `expr`：要收集的表达式。

## 返回值

返回数组。`ARRAY_AGG(dummy)` 对 `SYS_DUMMY` 返回单元素数组。

## 空值

聚合时忽略 `NULL`。没有输入行时返回 `NULL`。

## 示例

下面的语句把查询结果收成数组：

```sql
SELECT ARRAY_AGG(dummy) FROM SYS_DUMMY;
SELECT ARRAY_LENGTH(ARRAY_AGG(dummy)) FROM SYS_DUMMY;
```

下面的语句按部门收集员工编号：

```sql
CREATE TABLE aagg_demo (id INT, dept INT);
INSERT INTO aagg_demo VALUES (1, 10);
INSERT INTO aagg_demo VALUES (2, 10);
INSERT INTO aagg_demo VALUES (3, 20);
SELECT dept, ARRAY_AGG(id) FROM aagg_demo GROUP BY dept ORDER BY dept;
DROP TABLE aagg_demo;
```

下面的语句用 `DISTINCT` 去掉重复值后再收集：

```sql
CREATE TABLE aagg_dist (v INT);
INSERT INTO aagg_dist VALUES (1);
INSERT INTO aagg_dist VALUES (1);
INSERT INTO aagg_dist VALUES (2);
SELECT ARRAY_AGG(v) FROM aagg_dist;
SELECT ARRAY_AGG(ALL v) FROM aagg_dist;
SELECT ARRAY_AGG(DISTINCT v) FROM aagg_dist;
DROP TABLE aagg_dist;
```

