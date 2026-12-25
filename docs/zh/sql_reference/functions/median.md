# MEDIAN

## 语法

```
MEDIAN([DISTINCT | ALL] expr)
```

## 用途

`MEDIAN` 返回一组数值的中位数。中位数是排序后位于中间的值。行数为偶数时，返回中间两个值的平均值。

- `DISTINCT`：先去掉重复值再计算中位数。
- `ALL`：保留重复值。省略 `DISTINCT` 和 `ALL` 时按 `ALL` 处理。
- `expr`：数值表达式。

返回中位数。计算时忽略 `NULL`。如果全部值为 `NULL`，返回 `NULL`。

## 参数

- `DISTINCT`：先去掉重复值再计算中位数。
- `ALL`：保留重复值。省略时按 `ALL` 处理。
- `expr`：数值表达式。

## 返回值

返回中位数。

## 空值

计算时忽略 `NULL`。如果全部值为 `NULL`，返回 `NULL`。

## 示例

下面的语句返回中位数：

```sql
SELECT MEDIAN(1) FROM SYS_DUMMY;

CREATE TABLE median_demo (deptno INT, sal NUMBER);
INSERT INTO median_demo VALUES (10, 1000);
INSERT INTO median_demo VALUES (10, 2000);
INSERT INTO median_demo VALUES (20, 1500);
SELECT MEDIAN(sal) FROM median_demo;
SELECT deptno, MEDIAN(sal) FROM median_demo GROUP BY deptno;
DROP TABLE median_demo;
```

行数为偶数时，返回中间两个值的平均值。分组查询中，每个分组各自计算中位数。

`MEDIAN` 忽略空值。全部值为空时返回 `NULL`。

需要按部门分别计算中位数时，使用 `GROUP BY`。

该函数作为聚合函数使用。

下面的语句按部门中位数过滤分组：

```sql
CREATE TABLE med_f (deptno INT, sal NUMBER);
INSERT INTO med_f VALUES (10, 1000);
INSERT INTO med_f VALUES (10, 2000);
INSERT INTO med_f VALUES (20, 1500);
SELECT deptno FROM med_f GROUP BY deptno HAVING MEDIAN(sal) >= 1500 ORDER BY deptno;
DROP TABLE med_f;
```

下面的语句用 `DISTINCT` 去掉重复值后再计算中位数：

```sql
CREATE TABLE med_dist (v INT);
INSERT INTO med_dist VALUES (1);
INSERT INTO med_dist VALUES (1);
INSERT INTO med_dist VALUES (2);
SELECT MEDIAN(v) FROM med_dist;
SELECT MEDIAN(ALL v) FROM med_dist;
SELECT MEDIAN(DISTINCT v) FROM med_dist;
DROP TABLE med_dist;
```

