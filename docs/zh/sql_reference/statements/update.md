# UPDATE

## 用途

使用 `UPDATE` 修改表或视图基表中已有行的一列或多列值。

## 前提条件

- 更新自己的表，表必须在当前模式中，或者当前用户对该表具有 `UPDATE` 对象权限。
- 更新其他用户的表，需要相应对象权限或更高系统权限。
- 更新视图的基表时，当前用户必须对该视图具有 `UPDATE` 权限，并且视图所属模式的所有者必须对基表具有 `UPDATE` 权限。
- 如果 `WHERE` 子句或子查询引用其他对象，还需要对这些对象具有 `SELECT` 权限。
- 使用 `RETURNING` 子句时，还需要对目标对象具有 `SELECT` 权限。

## 语法

```
update ::=
  UPDATE [hint] dml_table_expression_clause [, dml_table_expression_clause]...
  update_set_clause
  [where_clause]
  [returning_clause]

dml_table_expression_clause ::=
  [schema.] { table | view }
    [ { PARTITION ( partition_name )
      | SUBPARTITION ( subpartition_name )
      | PARTITION FOR ( value [, ...] )
      | SUBPARTITION FOR ( value [, ...] ) } ]
    [alias | AS alias]

update_set_clause ::=
  SET { column = { expr | DEFAULT } [, column = { expr | DEFAULT }]...
      | ( column [, column]... ) = ( subquery ) }

where_clause ::=
  WHERE condition

returning_clause ::=
  { RETURN | RETURNING } expr [, expr]... INTO data_item [, data_item]...
```

## 语义

### hint

可以在 `UPDATE` 之后写入 Hint，向优化器传递执行计划指令。Hint 写法见 [Hints](../basic_elements/comments.md#hints)。

Hint 只影响执行计划，不改变更新的逻辑结果。Hint 中引用的表名或别名必须与当前语句中的名称一致。


下面的语句在 `UPDATE` 中写入 Hint 后更新一行：

```sql
CREATE TABLE upd_hint2 (id INT, name VARCHAR2(20));
INSERT INTO upd_hint2 VALUES (1, 'A');
UPDATE /*+ FULL(upd_hint2) */ upd_hint2 SET name = 'A1' WHERE id = 1;
SELECT id, name FROM upd_hint2;
DROP TABLE upd_hint2;
```

### schema

指定表或视图所属模式。省略时，使用当前用户模式。

更新其他用户模式中的表时，需要相应对象权限或更高系统权限。模式名和对象名按对象命名规则解析。


下面的语句更新当前模式中的表：

```sql
CREATE TABLE upd_sch2 (id INT, name VARCHAR2(20));
INSERT INTO upd_sch2 VALUES (1, 'A');
UPDATE upd_sch2 SET name = 'A1' WHERE id = 1;
SELECT id, name FROM upd_sch2;
DROP TABLE upd_sch2;
```

### table | view

指定要更新的表或视图。指定视图时，数据库更新该视图的基表。一次列出多张表时，`SET` 修改其中一张表的列，并用 `WHERE` 关联其他表。

定义查询包含集合操作、`DISTINCT`、聚合函数、`GROUP BY`、`CONNECT BY` 或连接等构造的视图，通常不能直接更新，除非该视图上定义了 `INSTEAD OF` 触发器。

对表执行 `UPDATE` 时，会触发该表上定义的 `UPDATE` 触发器。如果更新了 `UPDATE OF column` 触发器监视的列，对应触发器也会执行。更新视图通常需要 `INSTEAD OF` 触发器。


下面的语句更新表中满足条件的行：

```sql
CREATE TABLE upd_tv3 (id INT, name VARCHAR2(20));
INSERT INTO upd_tv3 VALUES (1, 'A');
UPDATE upd_tv3 SET name = 'A1' WHERE id = 1;
SELECT id, name FROM upd_tv3;
DROP TABLE upd_tv3;
```

### alias

为表或视图指定别名，供 `SET`、`WHERE` 子句或子查询引用。别名可以写成 `alias`，也可以写成 `AS alias`。指定别名后，不要再用原表名限定列。

别名只在当前语句中有效。相关子查询中引用目标行时，使用该别名限定列。


下面的语句为更新目标指定别名：

```sql
CREATE TABLE upd_al2 (id INT, name VARCHAR2(20));
INSERT INTO upd_al2 VALUES (1, 'A');
UPDATE upd_al2 e SET e.name = 'A1' WHERE e.id = 1;
UPDATE upd_al2 AS e SET e.name = 'A2' WHERE e.id = 1;
SELECT id, name FROM upd_al2;
DROP TABLE upd_al2;
```

### SET

指定要更新的列和新值。未出现在 `SET` 子句中的列保持原值。同一列不能在一条 `SET` 子句中出现两次。

一次可以更新多列。新值可以是常量、表达式、`DEFAULT` 或子查询。违反约束时，语句失败。


下面的语句同时更新两列：

```sql
CREATE TABLE upd_set2 (id INT, name VARCHAR2(20), salary NUMBER);
INSERT INTO upd_set2 VALUES (1, 'A', 1000);
UPDATE upd_set2 SET name = 'A1', salary = 1100 WHERE id = 1;
SELECT id, name, salary FROM upd_set2;
DROP TABLE upd_set2;
```

### column

指定要更新的列名。一次可以更新多列。

列名必须属于目标表或视图。更新分区键时，新值必须仍能落入某个分区。不能更新的伪列不要写进 `SET`。

列名必须属于目标表或视图。一次可以更新多列。


下面的语句只更新指定列，其他列保持原值：

```sql
CREATE TABLE upd_col2 (id INT, name VARCHAR2(20), salary NUMBER);
INSERT INTO upd_col2 VALUES (1, 'A', 1000);
UPDATE upd_col2 SET salary = 1200 WHERE id = 1;
SELECT id, name, salary FROM upd_col2;
DROP TABLE upd_col2;
```

### expr

指定赋给对应列的新值。新值可以是常量、表达式、函数或标量子查询。

新值按目标列类型转换。违反约束时，语句失败。更新分区键时，新值必须仍能落入某个分区。


下面的语句用表达式更新工资：

```sql
CREATE TABLE upd_expr2 (id INT, salary NUMBER);
INSERT INTO upd_expr2 VALUES (1, 1000);
UPDATE upd_expr2 SET salary = salary * 1.1 WHERE id = 1;
SELECT id, salary FROM upd_expr2;
DROP TABLE upd_expr2;
```

### DEFAULT

指定 `DEFAULT` 时，把列恢复为默认值。没有默认值时写入 `NULL`，除非该列声明了 `NOT NULL`。

`DEFAULT` 按建表或最近一次修改时指定的默认表达式计算。该列没有默认值且声明了 `NOT NULL` 时，语句失败。


下面的语句把列恢复为默认值：

```sql
CREATE TABLE upd_def2 (id INT DEFAULT 4, name VARCHAR2(20));
INSERT INTO upd_def2 VALUES (1, 'A');
UPDATE upd_def2 SET id = DEFAULT;
SELECT id, name FROM upd_def2;
DROP TABLE upd_def2;
```

### 子查询赋值

可以用子查询为单列或多列提供新值。子查询必须恰好返回一行。返回多行时，语句失败。子查询不返回行时，目标列被置为 `NULL`。

多列赋值时，子查询返回的列数必须与左侧列数一致。左侧列清单用括号括起。


下面的语句用子查询提供新值：

```sql
CREATE TABLE upd_sq2 (id INT, salary NUMBER);
INSERT INTO upd_sq2 VALUES (1, 100);
INSERT INTO upd_sq2 VALUES (2, 200);
UPDATE upd_sq2 SET salary = (SELECT MAX(salary) FROM upd_sq2) WHERE id = 1;
SELECT id, salary FROM upd_sq2 ORDER BY id;
DROP TABLE upd_sq2;
```

下面的语句用子查询同时更新两列：

```sql
CREATE TABLE upd_mc2 (id INT, dept_id INT, name VARCHAR2(20));
INSERT INTO upd_mc2 VALUES (1, 10, 'A');
UPDATE upd_mc2 SET (dept_id, name) = (SELECT 20, 'B' FROM SYS_DUMMY) WHERE id = 1;
SELECT id, dept_id, name FROM upd_mc2;
DROP TABLE upd_mc2;
```

### WHERE

使用 `WHERE` 只更新满足条件的行。条件可以引用目标对象，也可以包含子查询。子查询中可以写出 `WITH` 命名子查询。条件写法见 [条件](../conditions/conditions.md)。

省略 `WHERE` 时，更新对象中的全部行。

条件为真的行被更新。条件为假或未知的行保持不变。


下面的语句只更新满足条件的行：

```sql
CREATE TABLE upd_wh3 (id INT, name VARCHAR2(20));
INSERT INTO upd_wh3 VALUES (1, 'A');
INSERT INTO upd_wh3 VALUES (2, 'B');
UPDATE upd_wh3 SET name = 'A1' WHERE id = 1;
SELECT id, name FROM upd_wh3 ORDER BY id;
DROP TABLE upd_wh3;
```

### 分区表

更新分区表时，可以用 `WHERE` 按分区键或其他条件限定范围。也可以写出分区扩展，只更新指定分区或子分区中的行：

- `UPDATE table PARTITION (partition_name)`：只更新该分区中的行。
- `UPDATE table SUBPARTITION (subpartition_name)`：只更新该子分区中的行。
- `UPDATE table PARTITION FOR (value [, ...])`：按分区键取值只更新对应分区中的行。
- `UPDATE table SUBPARTITION FOR (value [, ...])`：按分区键和子分区键取值只更新对应子分区中的行。

分区名和子分区名必须已经存在。分区扩展之后仍可以写别名。同时写出 `WHERE` 时，只更新该分区或子分区中满足条件的行。


下面的语句只更新指定分区中的行：

```sql
CREATE TABLE upd_pt3 (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO upd_pt3 VALUES (1, 'A');
INSERT INTO upd_pt3 VALUES (12, 'B');
UPDATE upd_pt3 PARTITION (p1) SET name = 'P1';
UPDATE upd_pt3 PARTITION FOR (12) SET name = 'P2';
SELECT id, name FROM upd_pt3 ORDER BY id;
DROP TABLE upd_pt3;
```

### 多表更新

`UPDATE` 后面可以列出多张表。`SET` 修改其中一张表的列，`WHERE` 用其他表的列限定要更新的行。附加数据源也可以是子查询，子查询必须有别名。

```sql
CREATE TABLE upd_mt_a (id INT, v INT);
CREATE TABLE upd_mt_b (id INT, v INT);
INSERT INTO upd_mt_a VALUES (1, 10);
INSERT INTO upd_mt_b VALUES (1, 20);
UPDATE upd_mt_a a, upd_mt_b b SET a.v = b.v WHERE a.id = b.id;
SELECT id, v FROM upd_mt_a;
DROP TABLE upd_mt_a;
DROP TABLE upd_mt_b;
```

下面的语句用子查询作为附加数据源更新目标行：

```sql
CREATE TABLE upd_sqf (id INT, v INT);
CREATE TABLE upd_srcf (id INT, v INT);
INSERT INTO upd_sqf VALUES (1, 10);
INSERT INTO upd_srcf VALUES (1, 40);
UPDATE upd_sqf t, (SELECT id, v FROM upd_srcf) s
SET t.v = s.v
WHERE t.id = s.id;
SELECT v FROM upd_sqf;
DROP TABLE upd_sqf;
DROP TABLE upd_srcf;
```

### returning_clause

使用 `RETURNING` 取回被更新行的列值，并写入 PL/SQL 变量。这样不必在更新后再执行一次 `SELECT`。

`RETURN` 与 `RETURNING` 等价。`RETURNING` 返回更新后的值。`INTO` 指定接收返回值的变量。

在普通 SQL 客户端中直接执行带 `RETURNING` 的 `UPDATE` 会失败。该子句用于 PL/SQL 块。

### 事务

更新在当前事务中生效，提交后才永久保存。回滚会撤销尚未提交的更新。`UPDATE` 会锁定被更新的行，直到事务结束。

当前会话可以查询到本事务中尚未提交的更新。其他会话在提交前看不到这些修改。

## 示例

### 更新满足条件的行

下面的语句把编号为 1 的员工工资提高 10%：

```sql
CREATE TABLE upd_emp (id INT PRIMARY KEY, name VARCHAR2(20), salary NUMBER(10, 2));
INSERT INTO upd_emp VALUES (1, 'Alice', 100);
INSERT INTO upd_emp VALUES (2, 'Bob', 200);
UPDATE upd_emp SET salary = salary * 1.1 WHERE id = 1;
```

### 同时更新多列

下面的语句同时修改姓名和工资：

```sql
UPDATE upd_emp SET name = UPPER(name), salary = 220 WHERE id = 2;
SELECT * FROM upd_emp ORDER BY id;
```

### 把列恢复为默认值

下面的语句把 `id` 恢复为默认值：

```sql
CREATE TABLE upd_def (id INT DEFAULT 4, name VARCHAR2(20));
INSERT INTO upd_def VALUES (1, 'A');
UPDATE upd_def SET id = DEFAULT;
SELECT * FROM upd_def;
DROP TABLE upd_def;
```

### 用子查询提供新值

下面的语句用子查询更新工资：

```sql
UPDATE upd_emp
SET salary = (SELECT MAX(salary) FROM upd_emp)
WHERE id = 1;
```

### 用子查询同时更新多列

```sql
UPDATE upd_emp
SET (name, salary) = (SELECT 'Ann', 150 FROM SYS_DUMMY)
WHERE id = 1;
SELECT * FROM upd_emp ORDER BY id;
```

### 用子查询限定更新范围

```sql
UPDATE upd_emp
SET salary = salary + 1
WHERE id IN (SELECT id FROM upd_emp WHERE salary >= 200);
SELECT * FROM upd_emp ORDER BY id;
```

下面的语句在 `WHERE` 子查询中使用 `WITH`：

```sql
CREATE TABLE upd_with (id INT, v INT);
INSERT INTO upd_with VALUES (1, 1);
UPDATE upd_with SET v = 2 WHERE id IN (WITH q AS (SELECT 1 AS id FROM SYS_DUMMY) SELECT id FROM q);
SELECT id, v FROM upd_with;
DROP TABLE upd_with;
```

### 更新指定分区和子分区

下面的语句只更新指定分区或子分区中的行：

```sql
CREATE TABLE upd_part (id INT, c1 INT, name VARCHAR2(20))
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2),
  PARTITION p2 VALUES LESS THAN (20)
    (SUBPARTITION sp3, SUBPARTITION sp4)
);
INSERT INTO upd_part VALUES (1, 1, 'A');
INSERT INTO upd_part VALUES (3, 3, 'B');
INSERT INTO upd_part VALUES (12, 1, 'C');
UPDATE upd_part PARTITION (p1) SET name = 'P1';
UPDATE upd_part SUBPARTITION (sp1) SET name = 'SP1';
UPDATE upd_part SUBPARTITION FOR (12, 1) SET name = 'SPF';
SELECT id, name FROM upd_part ORDER BY id;
DROP TABLE upd_part;
```

### 返回更新后的列值

下面的匿名块更新一行，并把更新后的姓名写入变量：

```sql
DECLARE
  v_name VARCHAR2(20);
BEGIN
  UPDATE upd_emp SET name = 'Ann' WHERE id = 1
  RETURNING name INTO v_name;
END;
/
DROP TABLE upd_emp;
```

### 省略 WHERE 时更新全部行

省略 `WHERE` 时，更新对象中的全部行。下面的语句把全部行的状态改成同一值：

```sql
CREATE TABLE upd_all (id INT, status VARCHAR2(10));
INSERT INTO upd_all VALUES (1, 'NEW');
INSERT INTO upd_all VALUES (2, 'NEW');
UPDATE upd_all SET status = 'OLD';
SELECT id, status FROM upd_all ORDER BY id;
DROP TABLE upd_all;
```

批量更新前，先确认确实需要修改全部行。需要只改部分行时，写出 `WHERE`。

### 更新后立即查询

```sql
CREATE TABLE upd_q (id INT, salary NUMBER);
INSERT INTO upd_q VALUES (1, 1000);
INSERT INTO upd_q VALUES (2, 2000);
UPDATE upd_q SET salary = salary + 100 WHERE id = 1;
SELECT id, salary FROM upd_q ORDER BY id;
DROP TABLE upd_q;
```

更新在当前事务中生效。提交前可以继续查询本会话中的更新结果。

### 按条件更新一列

```sql
CREATE TABLE upd_wh4 (id INT, name VARCHAR2(20));
INSERT INTO upd_wh4 VALUES (1, 'A');
INSERT INTO upd_wh4 VALUES (2, 'B');
UPDATE upd_wh4 SET name = 'C' WHERE id = 2;
SELECT id, name FROM upd_wh4 ORDER BY id;
DROP TABLE upd_wh4;
```

### 用另一张表的子查询更新工资

```sql
CREATE TABLE upd_sub4 (id INT, salary NUMBER);
CREATE TABLE upd_src4 (id INT, salary NUMBER);
INSERT INTO upd_sub4 VALUES (1, 1000);
INSERT INTO upd_src4 VALUES (1, 1500);
UPDATE upd_sub4 t SET salary = (SELECT s.salary FROM upd_src4 s WHERE s.id = t.id) WHERE t.id = 1;
SELECT id, salary FROM upd_sub4;
DROP TABLE upd_sub4;
DROP TABLE upd_src4;
```

### 一次更新多列

```sql
CREATE TABLE upd_m7 (id INT, name VARCHAR2(20), salary NUMBER);
INSERT INTO upd_m7 VALUES (1, 'A', 1000);
UPDATE upd_m7 SET name = 'B', salary = 1500 WHERE id = 1;
SELECT id, name, salary FROM upd_m7;
DROP TABLE upd_m7;
```
