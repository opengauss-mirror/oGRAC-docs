# ROWNUM 伪列

对查询返回的每一行，`ROWNUM` 返回一个序号，表示该行被取出的顺序。第一行是 1，第二行是 2，依此类推。

需要先按业务顺序排序再编号时，使用 [ROW_NUMBER](../functions/row_number.md)。需要限制返回行数时，也可以使用 `LIMIT`，见 [SELECT](../statements/select.md)。

## 限制返回行数

```sql
SELECT dummy FROM SYS_DUMMY WHERE ROWNUM <= 1;

CREATE TABLE emp_demo (id INT, name VARCHAR2(20));
INSERT INTO emp_demo VALUES (1, 'A');
INSERT INTO emp_demo VALUES (2, 'B');
INSERT INTO emp_demo VALUES (3, 'C');
SELECT id FROM (
  SELECT id FROM emp_demo ORDER BY id
) WHERE ROWNUM <= 2;
DROP TABLE emp_demo;
```

如果在同一查询中先用 `ROWNUM` 限制行数，再用 `ORDER BY` 排序，返回的不一定是排序后的前若干行。`ROWNUM` 在排序之前分配。下面两条语句选出的行可能不同：

```sql
CREATE TABLE emp_demo (id INT, name VARCHAR2(20));
INSERT INTO emp_demo VALUES (1, 'A');
INSERT INTO emp_demo VALUES (2, 'B');
INSERT INTO emp_demo VALUES (3, 'C');
SELECT id FROM emp_demo WHERE ROWNUM <= 2 ORDER BY id DESC;
SELECT id FROM (
  SELECT id FROM emp_demo ORDER BY id DESC
) WHERE ROWNUM <= 2;
DROP TABLE emp_demo;
```

第二条语句先按 `id` 降序排列，再取前两行，因此返回排序后的前若干行。这种写法通常称为前 N 行查询。外层查询中的 `ROWNUM` 在子查询完成排序之后生成。

## ROWNUM 大于 1 的条件

`WHERE ROWNUM > 1` 不会返回任何行。第一行被取出时 `ROWNUM` 为 1，条件不成立；下一行再次被当作第一行，`ROWNUM` 仍为 1。因此所有行都不满足条件。`ROWNUM = 1` 可以返回第一行。

```sql
CREATE TABLE emp_demo (id INT, name VARCHAR2(20));
INSERT INTO emp_demo VALUES (1, 'A');
INSERT INTO emp_demo VALUES (2, 'B');
SELECT id FROM emp_demo WHERE ROWNUM > 1;
SELECT id FROM emp_demo WHERE ROWNUM = 1;
DROP TABLE emp_demo;
```

## 为行分配序号

```sql
CREATE TABLE my_table (id INT, column1 INT);
INSERT INTO my_table VALUES (10, 0);
INSERT INTO my_table VALUES (20, 0);
UPDATE my_table SET column1 = ROWNUM;
SELECT * FROM my_table;
DROP TABLE my_table;
```

该语句按取出顺序为各行写入序号。需要按指定列排序后再编号时，使用 `ROW_NUMBER`。

在查询中使用 `ROWNUM` 可能影响视图优化。把带 `ROWNUM` 的查询封装成视图后，外层再过滤时，结果取决于 `ROWNUM` 在哪一层计算。

## 与 LIMIT 对照

需要限制返回行数时，也可以使用 `LIMIT`。`ROWNUM` 在排序之前分配，`LIMIT` 在 `ORDER BY` 之后计算。

```sql
CREATE TABLE rn_lim (id INT, name VARCHAR2(20));
INSERT INTO rn_lim VALUES (1, 'A');
INSERT INTO rn_lim VALUES (2, 'B');
INSERT INTO rn_lim VALUES (3, 'C');
SELECT id FROM rn_lim ORDER BY id DESC LIMIT 2;
SELECT id FROM (
  SELECT id FROM rn_lim ORDER BY id DESC
) WHERE ROWNUM <= 2;
DROP TABLE rn_lim;
```

## 使用限制

- `ROWNUM` 在排序之前分配。
- `WHERE ROWNUM > 1` 不会返回任何行。
- 需要先排序再取前若干行时，先在子查询中排序，再在外层使用 `ROWNUM`。
- `LIMIT` 在 `ORDER BY` 之后计算。

## 只返回第一行

```sql
CREATE TABLE rn_one (id INT, name VARCHAR2(20));
INSERT INTO rn_one VALUES (1, 'A');
INSERT INTO rn_one VALUES (2, 'B');
SELECT id, name FROM rn_one WHERE ROWNUM = 1;
DROP TABLE rn_one;
```

`ROWNUM = 1` 可以返回第一行。`ROWNUM > 1` 不会返回任何行。
