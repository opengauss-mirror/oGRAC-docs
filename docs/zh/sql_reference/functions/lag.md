# LAG

## 语法

```
LAG(expr [, offset [, default]]) OVER ([query_partition_clause] order_by_clause)
```

## 用途

`LAG` 返回当前行之前指定偏移处的值。它是分析函数，必须与 `OVER` 子句一起使用。

- `expr`：取值表达式。

- `offset`：向前偏移的行数，默认为 1。

- `default`：超出窗口时的默认值。省略时返回 `NULL`。

- `query_partition_clause`：可选分区。

- `order_by_clause`：窗口内排序。

返回偏移处的值。窗口开头不足偏移量时，返回默认值或 `NULL`。

## 参数

- `expr`：取值表达式。

- `offset`：向前偏移的行数，默认为 1。

- `default`：超出窗口时的默认值。省略时返回 `NULL`。

- `query_partition_clause`：可选分区。

- `order_by_clause`：窗口内排序。

## 返回值

返回偏移处的值。

## 空值

偏移处的值为 `NULL` 时返回 `NULL`。窗口开头不足偏移量且省略默认值时，返回 `NULL`。

## 示例

下面的语句返回当前行的前一行值：

```sql
SELECT n, LAG(n, 1) OVER (ORDER BY n) AS prev_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 3 FROM SYS_DUMMY)
ORDER BY n;

CREATE TABLE lag_demo (deptno INT, ename VARCHAR2(20), sal NUMBER);
INSERT INTO lag_demo VALUES (10, 'CLARK', 2500);
INSERT INTO lag_demo VALUES (10, 'KING', 5000);
INSERT INTO lag_demo VALUES (30, 'BLAKE', 3000);
SELECT deptno, ename, sal,
       LAG(sal, 1, 0) OVER (PARTITION BY deptno ORDER BY sal) AS prev_sal
FROM lag_demo
ORDER BY deptno, sal;
DROP TABLE lag_demo;
```

每个部门的第一行没有前一行，`prev_sal` 返回默认值 0。

下面的语句向前偏移 2 行，并在不足偏移量时返回默认值 0：

```sql
SELECT n, LAG(n, 2, 0) OVER (ORDER BY n) AS prev2
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 3 FROM SYS_DUMMY)
ORDER BY n;

CREATE TABLE lag_f (deptno INT, sal NUMBER);
INSERT INTO lag_f VALUES (10, 2500);
INSERT INTO lag_f VALUES (10, 5000);
INSERT INTO lag_f VALUES (30, 3000);
SELECT deptno, sal, LAG(sal, 1, 0) OVER (PARTITION BY deptno ORDER BY sal) AS prev_sal
FROM lag_f
ORDER BY deptno, sal;
DROP TABLE lag_f;
```

分析函数不能直接写在 `WHERE` 中。需要按前一行结果过滤时，先在内联视图中计算：

```sql
SELECT n, prev_n
FROM (
  SELECT n, LAG(n, 1) OVER (ORDER BY n) AS prev_n
  FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 3 FROM SYS_DUMMY)
)
WHERE prev_n IS NOT NULL
ORDER BY n;
```

第一行没有前一行，因此被外层 `WHERE` 去掉。

下面的语句演示按部门取前一行工资：

```sql
CREATE TABLE lag_t4 (deptno INT, sal NUMBER);
INSERT INTO lag_t4 VALUES (10, 2500);
INSERT INTO lag_t4 VALUES (10, 5000);
INSERT INTO lag_t4 VALUES (30, 3000);
SELECT deptno, sal, LAG(sal, 1) OVER (PARTITION BY deptno ORDER BY sal) AS prev_sal FROM lag_t4 ORDER BY deptno, sal;
DROP TABLE lag_t4;
```

下面的语句演示第一行没有前一行时返回空值：

```sql
CREATE TABLE lag_n7 (id INT, sal NUMBER);
INSERT INTO lag_n7 VALUES (1, 1000);
INSERT INTO lag_n7 VALUES (2, 2000);
SELECT id, LAG(sal, 1) OVER (ORDER BY id) AS prev_sal FROM lag_n7 ORDER BY id;
DROP TABLE lag_n7;
```
