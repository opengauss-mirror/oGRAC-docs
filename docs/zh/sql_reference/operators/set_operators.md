# 集合操作符

集合操作符把两个查询的结果组合成一个结果。包含集合操作符的查询称为复合查询。集合查询的一般用法见 [集合查询](../queries/queries_set.md)。

| 操作符 | 返回结果 |
| --- | --- |
| `UNION` | 两个查询结果的并集，去掉重复行 |
| `UNION ALL` | 两个查询结果的并集，保留重复行 |
| `INTERSECT` | 两个查询结果的交集，去掉重复行 |
| `INTERSECT ALL` | 两个查询结果的交集，按重复次数保留 |
| `MINUS` | 第一个查询有、第二个查询没有的行，去掉重复行 |
| `EXCEPT` | 与 `MINUS` 同类的差集运算，去掉重复行 |
| `EXCEPT ALL` | 差集运算，按重复次数保留 |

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

复合查询各分支选择列表中对应表达式的个数必须相同，并且类型必须兼容。

字符数据的结果类型按下列规则确定：

- 两个分支都选择相同长度的 `CHAR` 时，结果为该长度的 `CHAR`。长度不同时，结果为较长 `CHAR` 对应长度的字符类型。
- 任一分支选择 `VARCHAR2` 时，结果为 `VARCHAR2`。

数值数据的结果类型按数值优先级确定：

- 任一分支选择 `BINARY_DOUBLE` 时，结果为 `BINARY_DOUBLE`。
- 没有 `BINARY_DOUBLE` 但任一分支选择 `BINARY_FLOAT` 时，结果为 `BINARY_FLOAT`。
- 全部分支都选择 `NUMBER` 时，结果为 `NUMBER`。

对应列应属于同一类型组。字符与数值不要直接做集合运算。需要组合时，先用 `TO_CHAR`、`TO_NUMBER` 或 `CAST` 显式转换。某一侧缺少对应列时，用类型匹配的空值或常量补齐。

```sql
SELECT 3 FROM SYS_DUMMY
INTERSECT
SELECT TO_BINARY_FLOAT(3) FROM SYS_DUMMY;

CREATE TABLE dept_demo (location_id INT, department_name VARCHAR2(20));
CREATE TABLE warehouse_demo (location_id INT, warehouse_name VARCHAR2(20));
INSERT INTO dept_demo VALUES (1400, 'IT');
INSERT INTO warehouse_demo VALUES (1400, 'Southlake');
SELECT location_id, department_name AS department, TO_CHAR(NULL) AS warehouse
FROM dept_demo
UNION
SELECT location_id, TO_CHAR(NULL), warehouse_name
FROM warehouse_demo;
DROP TABLE warehouse_demo;
DROP TABLE dept_demo;
```

## 限制

- `UNION`、`INTERSECT` 和 `MINUS` 不能用于 `LONG` 列，也不能用于 `CLOB`、`BLOB`、`NCLOB` 列。
- `UNION ALL` 可以选择大对象列或 `LONG` 列。
- 集合操作符之前的选择列表如果包含表达式，要在 `ORDER BY` 中引用该表达式时，必须为它指定列别名。
- 复合查询的 `ORDER BY` 应使用列位置或别名，并且写在最后一个分支之后。
- 两个二进制浮点非数值在去重集合运算中视为重复。

```sql
SELECT 1 AS n FROM SYS_DUMMY
UNION
SELECT 2 AS n FROM SYS_DUMMY
ORDER BY n;

SELECT 1 + 1 AS n FROM SYS_DUMMY
UNION
SELECT 3 FROM SYS_DUMMY
ORDER BY n;
```

## UNION 示例

`UNION` 返回两个查询中出现过的不重复行。

```sql
SELECT 1 AS n FROM SYS_DUMMY
UNION
SELECT 2 AS n FROM SYS_DUMMY;
```

## UNION ALL 示例

`UNION` 去掉重复行，`UNION ALL` 保留全部行，包括重复行。

```sql
SELECT 1 AS n FROM SYS_DUMMY
UNION ALL
SELECT 1 AS n FROM SYS_DUMMY;
```

同一个值如果在两个分支中都出现，`UNION` 只返回一次，`UNION ALL` 返回多次。

## INTERSECT 示例

`INTERSECT` 只返回两个查询都选出的不重复行。`INTERSECT ALL` 按重复次数保留交集中的行。

```sql
SELECT 1 AS n FROM SYS_DUMMY
INTERSECT
SELECT 1 AS n FROM SYS_DUMMY;

SELECT n FROM (
  SELECT 1 AS n FROM SYS_DUMMY
  UNION ALL
  SELECT 1 FROM SYS_DUMMY
)
INTERSECT ALL
SELECT n FROM (
  SELECT 1 AS n FROM SYS_DUMMY
  UNION ALL
  SELECT 1 FROM SYS_DUMMY
  UNION ALL
  SELECT 1 FROM SYS_DUMMY
);
```

## MINUS 和 EXCEPT 示例

`MINUS` 和 `EXCEPT` 返回第一个查询有、第二个查询没有的不重复行。`EXCEPT ALL` 按重复次数保留差集中的行。

```sql
SELECT 1 AS n FROM SYS_DUMMY
MINUS
SELECT 2 AS n FROM SYS_DUMMY;

SELECT 1 AS n FROM SYS_DUMMY
EXCEPT
SELECT 2 AS n FROM SYS_DUMMY;

SELECT n FROM (
  SELECT 1 AS n FROM SYS_DUMMY
  UNION ALL
  SELECT 1 FROM SYS_DUMMY
  UNION ALL
  SELECT 1 FROM SYS_DUMMY
)
EXCEPT ALL
SELECT n FROM (
  SELECT 1 AS n FROM SYS_DUMMY
  UNION ALL
  SELECT 1 FROM SYS_DUMMY
);
```
