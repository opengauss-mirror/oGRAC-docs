# LISTAGG

## 语法

```
LISTAGG([DISTINCT | ALL] measure_expr [, delimiter]) WITHIN GROUP (ORDER BY order_by_clause)
LISTAGG([DISTINCT | ALL] measure_expr [, delimiter]) WITHIN GROUP (ORDER BY order_by_clause) OVER (query_partition_clause)
```

## 用途

`LISTAGG` 在指定分组内按 `ORDER BY` 排列数据，再把度量列的值拼接成一个字符串。它可以作为聚合函数，也可以作为分析函数。

- 作为单组聚合函数时，对全部行返回一行。

- 作为分组聚合函数时，对 `GROUP BY` 定义的每一组返回一行。

- 作为分析函数时，按分区子句把结果集分成若干窗口。

- `DISTINCT`：先去掉重复值再拼接。
- `ALL`：保留重复值。省略 `DISTINCT` 和 `ALL` 时按 `ALL` 处理。
- `measure_expr`：要拼接的表达式。该列中的 `NULL` 被忽略。

- `delimiter`：分隔各值的字符串。省略时不分隔。

- `ORDER BY`：决定拼接顺序。只有排序能唯一确定顺序时，结果才是确定的。

- `query_partition_clause`：分析形式的分区子句。详见 [分析函数](analytic_functions.md)。

`WITHIN GROUP` 和 `ORDER BY` 必须同时出现。

返回拼接后的字符串。返回长度受字符类型上限约束。结果超长时报错。

## 参数

- `DISTINCT`：先去掉重复值再拼接。
- `ALL`：保留重复值。省略时按 `ALL` 处理。
- `measure_expr`：要拼接的表达式。该列中的 `NULL` 被忽略。

- `delimiter`：分隔各值的字符串。省略时不分隔。

- `ORDER BY`：决定拼接顺序。只有排序能唯一确定顺序时，结果才是确定的。

- `query_partition_clause`：分析形式的分区子句。详见 [分析函数](analytic_functions.md)。

## 返回值

返回拼接后的字符串。返回长度受字符类型上限约束。

## 空值

度量表达式为 `NULL` 的行不参与拼接。全部度量值都为 `NULL` 时返回 `NULL`。

## 聚合示例

下面的语句把分组内的值拼接成字符串：

```sql
SELECT LISTAGG(dummy, ',') WITHIN GROUP (ORDER BY dummy) FROM SYS_DUMMY;
SELECT LISTAGG(dummy) WITHIN GROUP (ORDER BY dummy) FROM SYS_DUMMY;
SELECT LISTAGG(ALL dummy, ',') WITHIN GROUP (ORDER BY dummy) FROM SYS_DUMMY;

CREATE TABLE listagg_demo (dept_id INT, name VARCHAR2(20));
INSERT INTO listagg_demo VALUES (10, 'A');
INSERT INTO listagg_demo VALUES (10, 'B');
INSERT INTO listagg_demo VALUES (20, 'C');
SELECT dept_id, LISTAGG(name, '; ') WITHIN GROUP (ORDER BY name) AS names
FROM listagg_demo
GROUP BY dept_id
ORDER BY dept_id;
DROP TABLE listagg_demo;
```

## 分析示例

下面的语句为每一行返回窗口内拼接后的字符串：

```sql
SELECT dummy, LISTAGG(dummy, ',') WITHIN GROUP (ORDER BY dummy) OVER () AS names
FROM SYS_DUMMY;

CREATE TABLE listagg_win (dept_id INT, name VARCHAR2(20));
INSERT INTO listagg_win VALUES (10, 'A');
INSERT INTO listagg_win VALUES (10, 'B');
INSERT INTO listagg_win VALUES (20, 'C');
SELECT dept_id, name,
       LISTAGG(name, ',') WITHIN GROUP (ORDER BY name) OVER (PARTITION BY dept_id) AS names
FROM listagg_win
ORDER BY dept_id, name;
DROP TABLE listagg_win;
```

下面的语句演示把多行字符串聚合成一行：

```sql
CREATE TABLE la_n8 (dept_id INT, name VARCHAR2(20));
INSERT INTO la_n8 VALUES (10, 'A');
INSERT INTO la_n8 VALUES (10, 'B');
SELECT dept_id, LISTAGG(name, ',') WITHIN GROUP (ORDER BY name) FROM la_n8 GROUP BY dept_id;
DROP TABLE la_n8;
```

下面的语句用 `DISTINCT` 去掉重复值后再拼接：

```sql
CREATE TABLE la_dist (v INT);
INSERT INTO la_dist VALUES (1);
INSERT INTO la_dist VALUES (1);
INSERT INTO la_dist VALUES (2);
SELECT LISTAGG(v, ',') WITHIN GROUP (ORDER BY v) FROM la_dist;
SELECT LISTAGG(DISTINCT v, ',') WITHIN GROUP (ORDER BY v) FROM la_dist;
DROP TABLE la_dist;
```
