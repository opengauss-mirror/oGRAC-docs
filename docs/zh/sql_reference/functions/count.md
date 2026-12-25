# COUNT

## 语法

```
COUNT({ * | [DISTINCT | ALL] expr })
COUNT({ * | [DISTINCT | ALL] expr }) OVER (analytic_clause)
```

## 用途

`COUNT` 返回查询选中的行数，或指定表达式非空的行数。它可以作为聚合函数，也可以作为分析函数。

- `*`：统计全部行，包括表达式为空的行。

- `expr`：统计该表达式不为 `NULL` 的行。

- `DISTINCT`：先去掉重复值再统计。

- `ALL`：保留重复值，是默认行为。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回 `NUMBER`。`COUNT` 从不返回空值。如果没有选中任何行，`COUNT(*)` 返回 0。`COUNT(expr)` 在全部值为 `NULL` 时也返回 0。

`COUNT(*)` 统计所有行。`COUNT(column)` 不统计该列为空的行。因此两列结果可能不同。

如果指定 `DISTINCT`，分析形式只能使用 `analytic_clause` 中的分区子句。不能同时使用排序子句和窗口子句。

## 参数

- `*`：统计全部行，包括表达式为空的行。

- `expr`：统计该表达式不为 `NULL` 的行。

- `DISTINCT`：先去掉重复值再统计。

- `ALL`：保留重复值，是默认行为。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

`COUNT` 返回查询选中的行数，或指定表达式非空的行数。返回 `NUMBER`。如果没有选中任何行，`COUNT(*)` 返回 0。

## 空值

`COUNT` 从不返回空值。`COUNT(expr)` 在全部值为 `NULL` 时也返回 0。`COUNT(column)` 不统计该列为空的行。

## 聚合示例

下面的语句分别统计全部行、非空佣金行和去重后的佣金值：

```sql
CREATE TABLE count_demo (id INT, comm NUMBER);
INSERT INTO count_demo VALUES (1, NULL);
INSERT INTO count_demo VALUES (2, 100);
INSERT INTO count_demo VALUES (3, 100);
SELECT COUNT(*) FROM count_demo;
SELECT COUNT(comm) FROM count_demo;
SELECT COUNT(ALL comm) FROM count_demo;
SELECT COUNT(DISTINCT comm) FROM count_demo;
DROP TABLE count_demo;
```

## 分析示例

下面的语句为每一行返回窗口内的行数：

```sql
SELECT n, COUNT(*) OVER () AS cnt
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);

CREATE TABLE count_win (deptno INT, comm NUMBER);
INSERT INTO count_win VALUES (10, NULL);
INSERT INTO count_win VALUES (10, 100);
INSERT INTO count_win VALUES (30, 200);
SELECT deptno, comm,
       COUNT(*) OVER (PARTITION BY deptno) AS cnt_all,
       COUNT(comm) OVER (PARTITION BY deptno) AS cnt_comm
FROM count_win
ORDER BY deptno, comm;
DROP TABLE count_win;
```

## COUNT(*) 和 COUNT(expr) 的差别

```sql
CREATE TABLE cnt_f6 (id INT, sal NUMBER);
INSERT INTO cnt_f6 VALUES (1, 1000);
INSERT INTO cnt_f6 VALUES (2, NULL);
SELECT COUNT(*), COUNT(sal) FROM cnt_f6;
DROP TABLE cnt_f6;
```
