# 集合查询

`UNION`、`UNION ALL`、`INTERSECT`、`INTERSECT ALL`、`MINUS`、`EXCEPT` 和 `EXCEPT ALL` 可以把多个查询组合成一个结果。包含集合操作符的查询称为复合查询。各操作符的含义见 [集合操作符](../operators/set_operators.md)。

所有集合操作符优先级相同。一条语句中有多个集合操作符时，从左到右计算，除非用括号指定顺序。同时使用 `INTERSECT` 和其他集合操作符时，用括号明确顺序。

```sql
SELECT 1 AS n FROM SYS_DUMMY
UNION
SELECT 2 FROM SYS_DUMMY
INTERSECT
SELECT 2 FROM SYS_DUMMY;

SELECT 1 AS n FROM SYS_DUMMY
UNION
(SELECT 2 FROM SYS_DUMMY INTERSECT SELECT 2 FROM SYS_DUMMY);
```

第一条语句从左到右计算，先做 `UNION` 再做 `INTERSECT`。第二条语句先计算括号中的 `INTERSECT`。

## 对应列和结果类型

复合查询各分支选择列表中对应表达式的个数必须相同，并且类型必须兼容。某一侧缺少对应列时，用类型匹配的空值或常量补齐。

字符数据的结果类型按下列规则确定：

- 两个分支都选择相同长度的 `CHAR` 时，结果为该长度的 `CHAR`。长度不同时，结果为较长 `CHAR` 对应长度的字符类型。
- 任一分支选择 `VARCHAR2` 时，结果为 `VARCHAR2`。

数值数据的结果类型按数值优先级确定：

- 任一分支选择 `BINARY_DOUBLE` 时，结果为 `BINARY_DOUBLE`。
- 没有 `BINARY_DOUBLE` 但任一分支选择 `BINARY_FLOAT` 时，结果为 `BINARY_FLOAT`。
- 全部分支都选择 `NUMBER` 时，结果为 `NUMBER`。

对应列应属于同一类型组。字符与数值不要直接做集合运算。需要组合时，先用 `TO_CHAR`、`TO_NUMBER` 或 `CAST` 显式转换。

```sql
SELECT 3 FROM SYS_DUMMY
INTERSECT
SELECT TO_BINARY_FLOAT(3) FROM SYS_DUMMY;
```

`ORDER BY` 写在整个复合查询之后，并使用列位置或别名。选择列表中的表达式如果要在 `ORDER BY` 中引用，必须指定别名。不能在集合操作符的子查询分支中单独写 `ORDER BY`。复合查询也不能同时使用 `FOR UPDATE`。

## UNION

`UNION` 返回两个查询中出现过的不重复行。

```sql
CREATE TABLE dept_demo (location_id INT, department_name VARCHAR2(20));
CREATE TABLE warehouse_demo (location_id INT, warehouse_name VARCHAR2(20));
INSERT INTO dept_demo VALUES (1400, 'IT');
INSERT INTO dept_demo VALUES (1700, 'Accounting');
INSERT INTO warehouse_demo VALUES (1400, 'Southlake');
INSERT INTO warehouse_demo VALUES (1600, 'New Jersey');
SELECT location_id, department_name AS department, TO_CHAR(NULL) AS warehouse
FROM dept_demo
UNION
SELECT location_id, TO_CHAR(NULL), warehouse_name
FROM warehouse_demo
ORDER BY 1;
DROP TABLE warehouse_demo;
DROP TABLE dept_demo;
```

上面的查询把部门表和仓库表中的位置编号合并。某一侧没有对应名称时，用 `TO_CHAR(NULL)` 补齐字符列。

## UNION ALL

`UNION ALL` 保留全部行，包括重复行。同一个值如果在两个分支中都出现，`UNION` 只返回一次，`UNION ALL` 返回多次。

```sql
SELECT 1 AS n FROM SYS_DUMMY
UNION
SELECT 1 AS n FROM SYS_DUMMY;

SELECT 1 AS n FROM SYS_DUMMY
UNION ALL
SELECT 1 AS n FROM SYS_DUMMY;
```

## INTERSECT

`INTERSECT` 只返回两个查询都选出的不重复行。`INTERSECT ALL` 按重复次数保留交集中的行。

```sql
SELECT 1 AS n FROM SYS_DUMMY
INTERSECT
SELECT 1 AS n FROM SYS_DUMMY;

SELECT 1 AS n FROM SYS_DUMMY
INTERSECT ALL
SELECT 1 AS n FROM SYS_DUMMY;
```

## MINUS 和 EXCEPT

`MINUS` 和 `EXCEPT` 返回第一个查询有、第二个查询没有的不重复行。`EXCEPT ALL` 按重复次数保留差集中的行。

```sql
SELECT 1 AS n FROM SYS_DUMMY
MINUS
SELECT 2 AS n FROM SYS_DUMMY;

SELECT 1 AS n FROM SYS_DUMMY
EXCEPT
SELECT 2 AS n FROM SYS_DUMMY;

SELECT 1 AS n FROM SYS_DUMMY
UNION ALL
SELECT 1 AS n FROM SYS_DUMMY
EXCEPT ALL
SELECT 1 AS n FROM SYS_DUMMY;
```

## 限制

- `UNION`、`INTERSECT` 和 `MINUS` 不能用于 `LONG` 列，也不能用于 `CLOB`、`BLOB`、`NCLOB` 列。
- `UNION ALL` 可以选择大对象列或 `LONG` 列。
- 复合查询的 `ORDER BY` 应使用列位置或别名，并且写在最后一个分支之后。
- 两个二进制浮点非数值在去重集合运算中视为重复。
