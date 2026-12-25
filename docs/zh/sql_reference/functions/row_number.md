# ROW_NUMBER

## 语法

```
ROW_NUMBER() OVER ([query_partition_clause] order_by_clause)
```

## 用途

`ROW_NUMBER` 为窗口中的每一行分配从 1 开始的唯一序号。它是分析函数，通常与 `OVER` 子句一起使用。

与 `ROWNUM` 不同，`ROW_NUMBER` 可以先按指定顺序排序，再编号。需要稳定的前若干行时，优先使用 `ROW_NUMBER`。

- `query_partition_clause`：可选分区。指定后，每个分区内重新从 1 开始编号。

- `order_by_clause`：窗口内排序。必须指定，否则序号没有稳定业务含义。

返回 `NUMBER` 类型的行号。同一窗口内，行号唯一。

## 参数

- `query_partition_clause`：可选分区。指定后，每个分区内重新从 1 开始编号。

- `order_by_clause`：窗口内排序。必须指定，否则序号没有稳定业务含义。

## 返回值

返回 `NUMBER` 类型的行号。同一窗口内，行号唯一。

## 空值

排序键为 `NULL` 时，该行按空值排序规则参与计算。

## 示例

下面的语句为窗口中的行编号：

```sql
SELECT n, ROW_NUMBER() OVER (ORDER BY n) AS rn
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 3 FROM SYS_DUMMY);

CREATE TABLE rn_demo (dept_id INT, name VARCHAR2(20), salary NUMBER);
INSERT INTO rn_demo VALUES (10, 'A', 1000);
INSERT INTO rn_demo VALUES (10, 'B', 1500);
INSERT INTO rn_demo VALUES (20, 'C', 1200);
SELECT dept_id, name, salary,
       ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
FROM rn_demo
ORDER BY dept_id, rn;
DROP TABLE rn_demo;
```

下面的语句先按部门编号，再选出每个部门工资最高的一行：

```sql
CREATE TABLE rn_f (dept_id INT, name VARCHAR2(20), salary NUMBER);
INSERT INTO rn_f VALUES (10, 'A', 1000);
INSERT INTO rn_f VALUES (10, 'B', 1500);
INSERT INTO rn_f VALUES (20, 'C', 1200);
SELECT dept_id, name FROM (
  SELECT dept_id, name, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn FROM rn_f
) WHERE rn = 1 ORDER BY dept_id;
DROP TABLE rn_f;
```

下面的语句演示按排序结果编号：

```sql
SELECT n, ROW_NUMBER() OVER (ORDER BY n) AS rn
FROM (SELECT 2 AS n FROM SYS_DUMMY UNION ALL SELECT 1 FROM SYS_DUMMY)
ORDER BY n;
```

下面的语句演示按排序结果生成行号：

```sql
CREATE TABLE rn_n8 (id INT, salary NUMBER);
INSERT INTO rn_n8 VALUES (1, 1000);
INSERT INTO rn_n8 VALUES (2, 2000);
SELECT id, ROW_NUMBER() OVER (ORDER BY salary) AS rn FROM rn_n8 ORDER BY rn;
DROP TABLE rn_n8;
```
