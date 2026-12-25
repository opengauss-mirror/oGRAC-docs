# NTILE

## 语法

```
NTILE(expr) OVER ([query_partition_clause] order_by_clause)
```

## 用途

`NTILE` 将有序窗口划分为指定数量的桶，并返回当前行所属桶号。

- `expr`：桶数量。

返回桶号。

## 参数

- `expr`：桶数量。

## 返回值

返回桶号。

## 空值

排序键为 `NULL` 时，该行按空值排序规则参与计算。

## 示例

下面的语句把窗口分成两个桶：

```sql
SELECT NTILE(2) OVER (ORDER BY n)
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT n, NTILE(2) OVER (ORDER BY n)
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 3 FROM SYS_DUMMY);

CREATE TABLE ntile_demo (ename VARCHAR2(20), sal NUMBER);
INSERT INTO ntile_demo VALUES ('A', 1000);
INSERT INTO ntile_demo VALUES ('B', 1500);
INSERT INTO ntile_demo VALUES ('C', 2000);
INSERT INTO ntile_demo VALUES ('D', 2500);
SELECT ename, sal, NTILE(2) OVER (ORDER BY sal) AS bucket
FROM ntile_demo
ORDER BY sal;
DROP TABLE ntile_demo;

CREATE TABLE nt_part (dept INT, sal INT);
INSERT INTO nt_part VALUES (10, 100);
INSERT INTO nt_part VALUES (10, 200);
INSERT INTO nt_part VALUES (20, 150);
INSERT INTO nt_part VALUES (20, 250);
SELECT dept, sal, NTILE(2) OVER (PARTITION BY dept ORDER BY sal) AS bucket FROM nt_part ORDER BY dept, sal;
DROP TABLE nt_part;
```

桶号从 1 开始。行数不能被桶数整除时，前面的桶会多分到一行。

下面的语句先分桶，再选出第 1 桶中的行：

```sql
CREATE TABLE nt_f (ename VARCHAR2(20), sal NUMBER);
INSERT INTO nt_f VALUES ('A', 1000);
INSERT INTO nt_f VALUES ('B', 1500);
INSERT INTO nt_f VALUES ('C', 2000);
INSERT INTO nt_f VALUES ('D', 2500);
SELECT ename FROM (SELECT ename, NTILE(2) OVER (ORDER BY sal) AS bucket FROM nt_f) WHERE bucket = 1 ORDER BY ename;
DROP TABLE nt_f;
```

下面的语句演示分成四个桶：

```sql
SELECT n, NTILE(4) OVER (ORDER BY n) AS bucket
FROM (
  SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY
  UNION ALL SELECT 3 FROM SYS_DUMMY UNION ALL SELECT 4 FROM SYS_DUMMY
)
ORDER BY n;
```

下面的语句演示把行分成指定组数：

```sql
CREATE TABLE nt_t4 (id INT, salary NUMBER);
INSERT INTO nt_t4 VALUES (1, 1000);
INSERT INTO nt_t4 VALUES (2, 1500);
INSERT INTO nt_t4 VALUES (3, 2000);
INSERT INTO nt_t4 VALUES (4, 2500);
SELECT id, salary, NTILE(2) OVER (ORDER BY salary) AS bucket FROM nt_t4 ORDER BY salary;
DROP TABLE nt_t4;
```

下面的语句演示把行分成两组：

```sql
CREATE TABLE nt_n8 (id INT, salary NUMBER);
INSERT INTO nt_n8 VALUES (1, 1000);
INSERT INTO nt_n8 VALUES (2, 2000);
SELECT id, NTILE(2) OVER (ORDER BY salary) AS bucket FROM nt_n8 ORDER BY salary;
DROP TABLE nt_n8;
```

## 分桶边界

桶号从 1 开始。行数不能被桶数整除时，前面的桶会多分到一行。分桶数必须是正整数。

```sql
SELECT n, NTILE(2) OVER (ORDER BY n) AS bucket
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 3 FROM SYS_DUMMY)
ORDER BY n;
```
