# DELETE

## 用途

使用 `DELETE` 从表中删除行。可以删除未分区表或分区表中的行。从分区表删除时，用 `WHERE` 按分区键限定范围。

删除后，这些行对后续查询不再可见。表和索引仍然存在，释放的空间由该表和索引保留。

## 前提条件

- 从自己的表删除行，表必须在当前模式中，或者当前用户对该表具有 `DELETE` 对象权限。
- 从其他用户的表删除行，需要相应对象权限或更高系统权限。
- 从视图删除行时，该视图上必须定义 `INSTEAD OF` 触发器。
- 如果 `WHERE` 子句、`USING` 子句或子查询引用其他对象，还需要对这些对象具有 `SELECT` 权限。
- 使用 `RETURNING` 子句时，还需要对目标对象具有 `SELECT` 权限。

## 语法

```
delete ::=
  { DELETE [hint] FROM dml_table_expression_clause [using_clause]
  | DELETE [hint] dml_table_expression_clause [from_clause] }
  [where_clause]
  [ORDER BY sort_item [, ...]]
  [row_limiting_clause]
  [returning_clause]

dml_table_expression_clause ::=
  [schema.] table [alias | AS alias]

using_clause ::=
  USING table_reference [, table_reference]...

from_clause ::=
  FROM table_reference [, table_reference]...

where_clause ::=
  WHERE condition

returning_clause ::=
  { RETURN | RETURNING } expr [, expr]... INTO data_item [, data_item]...

row_limiting_clause ::=
  LIMIT { count | offset, count }
  | LIMIT count OFFSET offset
  | OFFSET offset [LIMIT count]
```

## 语义

### hint

可以在 `DELETE` 之后写入 Hint，向优化器传递执行计划指令。Hint 写法见 [Hints](../basic_elements/comments.md#hints)。

Hint 只影响执行计划，不改变删除的逻辑结果。Hint 中引用的表名或别名必须与当前语句中的名称一致。


下面的语句在 `DELETE` 中写入 Hint 后删除一行：

```sql
CREATE TABLE del_hint2 (id INT, name VARCHAR2(20));
INSERT INTO del_hint2 VALUES (1, 'A');
INSERT INTO del_hint2 VALUES (2, 'B');
DELETE /*+ FULL(del_hint2) */ FROM del_hint2 WHERE id = 1;
SELECT id, name FROM del_hint2;
DROP TABLE del_hint2;
```

### FROM

`FROM` 可以写在目标表之前。也可以省略目标表前的 `FROM`，改在目标表之后写 `FROM` 或直接写 `WHERE`。

两种写法都可以删除满足条件的行。需要按其他表中的条件删除时，在目标表之后写出附加表，或使用 `USING`。


下面的语句写出目标表前的 `FROM` 后删除一行：

```sql
CREATE TABLE del_from2 (id INT, name VARCHAR2(20));
INSERT INTO del_from2 VALUES (1, 'A');
INSERT INTO del_from2 VALUES (2, 'B');
DELETE FROM del_from2 WHERE id = 1;
SELECT id, name FROM del_from2;
DROP TABLE del_from2;
```

### schema

指定表所属模式。省略时，使用当前用户模式。

从其他用户模式中的表删除行时，需要相应对象权限或更高系统权限。模式名和对象名按对象命名规则解析。


下面的语句从当前模式中的表删除一行：

```sql
CREATE TABLE del_sch2 (id INT, name VARCHAR2(20));
INSERT INTO del_sch2 VALUES (1, 'A');
INSERT INTO del_sch2 VALUES (2, 'B');
DELETE FROM del_sch2 WHERE id = 2;
SELECT id, name FROM del_sch2;
DROP TABLE del_sch2;
```

### table

指定要删除行的表。对表执行 `DELETE` 时，会触发该表上定义的 `DELETE` 触发器。

从视图删除行时，该视图上必须定义 `INSTEAD OF` 触发器。没有这类触发器时，语句失败。


下面的语句从指定表删除满足条件的行：

```sql
CREATE TABLE del_tb2 (id INT, name VARCHAR2(20));
INSERT INTO del_tb2 VALUES (1, 'A');
INSERT INTO del_tb2 VALUES (2, 'B');
DELETE FROM del_tb2 WHERE name = 'A';
SELECT id, name FROM del_tb2;
DROP TABLE del_tb2;
```

### 分区表

从分区表删除时，用 `WHERE` 按分区键限定要删除的行。

删除不会删除分区定义。需要清空整个分区并保留分区定义时，使用 [ALTER TABLE](alter_table.md) 的 `TRUNCATE PARTITION`。需要删除整个分区时，使用 `DROP PARTITION`。


下面的语句按分区键删除分区表中的行：

```sql
CREATE TABLE del_part2 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO del_part2 VALUES (1);
INSERT INTO del_part2 VALUES (12);
DELETE FROM del_part2 WHERE id = 12;
SELECT id FROM del_part2;
DROP TABLE del_part2;
```

### alias

为表指定别名，供 `WHERE` 子句或相关子查询引用。别名可以写成 `alias`，也可以写成 `AS alias`。指定别名后，条件中应使用别名，不要再写原表名。

别名只在当前语句中有效。多表删除时，条件中的限定名必须能对应到目标表或附加表。


下面的语句为删除目标指定别名：

```sql
CREATE TABLE del_al2 (id INT, name VARCHAR2(20));
INSERT INTO del_al2 VALUES (1, 'A');
INSERT INTO del_al2 VALUES (2, 'B');
DELETE FROM del_al2 e WHERE e.id = 1;
DELETE FROM del_al2 AS e WHERE e.id = 2;
SELECT id, name FROM del_al2;
DROP TABLE del_al2;
```

### USING / FROM 附加表

可以在 `USING` 或目标表之后的 `FROM` 中列出附加表，再用 `WHERE` 把目标表和附加表关联。这样可以按其他表中的条件删除目标行。附加数据源也可以是子查询，子查询必须有别名。

多表删除时，目标表必须出现在关联条件中。条件中按表名限定列。为删除目标指定别名后，条件中使用该别名。


下面的语句按另一张表中的条件删除目标行：

```sql
CREATE TABLE del_u2 (id INT, dept_id INT);
CREATE TABLE del_d2 (dept_id INT, loc VARCHAR2(20));
INSERT INTO del_u2 VALUES (1, 10);
INSERT INTO del_u2 VALUES (2, 20);
INSERT INTO del_d2 VALUES (10, 'NEW YORK');
INSERT INTO del_d2 VALUES (20, 'DALLAS');
DELETE FROM del_u2
USING del_u2, del_d2
WHERE del_u2.dept_id = del_d2.dept_id
  AND del_d2.loc = 'DALLAS';
SELECT id, dept_id FROM del_u2;
DROP TABLE del_u2;
DROP TABLE del_d2;
```

下面的语句用子查询作为附加数据源删除目标行：

```sql
CREATE TABLE del_us3 (id INT, v INT);
CREATE TABLE del_src3 (id INT);
INSERT INTO del_us3 VALUES (1, 10);
INSERT INTO del_us3 VALUES (2, 20);
INSERT INTO del_src3 VALUES (1);
DELETE FROM del_us3
USING del_us3, (SELECT id FROM del_src3) s
WHERE del_us3.id = s.id;
SELECT id FROM del_us3;
DROP TABLE del_us3;
DROP TABLE del_src3;
```

### WHERE

使用 `WHERE` 只删除满足条件的行。条件可以引用目标对象，也可以包含子查询。子查询中可以写出 `WITH` 命名子查询。条件写法见 [条件](../conditions/conditions.md)。

省略 `WHERE` 时，删除对象中的全部行。

条件为真的行被删除。条件为假或未知的行保留。

### ORDER BY 和 LIMIT

`ORDER BY` 指定删除顺序。`LIMIT` 和 `OFFSET` 限制本次删除的行：

- `LIMIT count`：最多删除 `count` 行。
- `LIMIT offset, count`：跳过前 `offset` 行后，最多再删除 `count` 行。
- `LIMIT count OFFSET offset`：与 `LIMIT offset, count` 作用相同。
- `OFFSET offset LIMIT count`：先跳过 `offset` 行，再最多删除 `count` 行。
- `OFFSET offset`：跳过前 `offset` 行后，删除其余匹配行。

`ORDER BY` 与行数限制可以一起使用，也可以只写行数限制。没有 `ORDER BY` 时，跳过和删除哪些行不确定。需要按固定顺序删除时，先写出 `ORDER BY`。多表删除不能使用 `ORDER BY` 或行数限制。

```sql
CREATE TABLE del_lim (id INT, v INT);
INSERT INTO del_lim VALUES (1, 10);
INSERT INTO del_lim VALUES (2, 20);
INSERT INTO del_lim VALUES (3, 30);
DELETE FROM del_lim ORDER BY id DESC LIMIT 1;
SELECT id FROM del_lim ORDER BY id;
DELETE FROM del_lim LIMIT 1;
SELECT id FROM del_lim ORDER BY id;
DROP TABLE del_lim;
```

下面的语句按排序跳过前一行后删除一行，再按偏移删除剩余行：

```sql
CREATE TABLE del_off (id INT);
INSERT INTO del_off VALUES (1);
INSERT INTO del_off VALUES (2);
INSERT INTO del_off VALUES (3);
DELETE FROM del_off ORDER BY id LIMIT 1 OFFSET 1;
SELECT id FROM del_off ORDER BY id;
DELETE FROM del_off ORDER BY id LIMIT 1, 1;
SELECT id FROM del_off ORDER BY id;
DROP TABLE del_off;

CREATE TABLE del_off2 (id INT);
INSERT INTO del_off2 VALUES (1);
INSERT INTO del_off2 VALUES (2);
INSERT INTO del_off2 VALUES (3);
DELETE FROM del_off2 ORDER BY id OFFSET 1 LIMIT 1;
SELECT id FROM del_off2 ORDER BY id;
DROP TABLE del_off2;

CREATE TABLE del_off3 (id INT);
INSERT INTO del_off3 VALUES (1);
INSERT INTO del_off3 VALUES (2);
INSERT INTO del_off3 VALUES (3);
DELETE FROM del_off3 ORDER BY id OFFSET 1;
SELECT id FROM del_off3 ORDER BY id;
DROP TABLE del_off3;
```

### returning_clause

使用 `RETURNING` 取回被删除行的列值，并写入 PL/SQL 变量。这样不必在删除前再执行一次 `SELECT`。

`RETURN` 与 `RETURNING` 等价。`RETURNING` 返回删除前的值。`INTO` 指定接收返回值的变量。

在普通 SQL 客户端中直接执行带 `RETURNING` 的 `DELETE` 会失败。该子句用于 PL/SQL 块。

### 引用完整性

如果其他表通过外键引用被删除的行，并且外键定义了 `ON DELETE CASCADE`，子表对应行也会被删除。定义了 `ON DELETE SET NULL` 时，子表外键列被置空。没有这些动作且存在子行时，删除失败。

删除父行前，先确认子表外键动作。需要保留子行时，不要删除仍被引用的父行，或先调整子表数据。


下面的语句在外键定义了 `ON DELETE CASCADE` 时删除父行，子行一并删除：

```sql
CREATE TABLE del_p2 (id INT PRIMARY KEY);
CREATE TABLE del_c2 (id INT REFERENCES del_p2(id) ON DELETE CASCADE);
INSERT INTO del_p2 VALUES (1);
INSERT INTO del_c2 VALUES (1);
DELETE FROM del_p2 WHERE id = 1;
SELECT COUNT(*) FROM del_c2;
DROP TABLE del_c2;
DROP TABLE del_p2;
```

### 与 TRUNCATE 的区别

`DELETE` 不释放表结构。若只需清空表并释放空间，使用 [TRUNCATE TABLE](truncate_table.md)。`TRUNCATE` 是 DDL，通常不能按普通事务回滚。`DELETE` 可以回滚，并且会触发行级删除触发器。

需要按条件删除部分行时，使用 `DELETE`。需要清空全表时，可以按事务要求选择 `DELETE` 或 `TRUNCATE TABLE`。


下面的语句用 `DELETE` 按条件删除部分行，表结构保持不变：

```sql
CREATE TABLE del_tr2 (id INT);
INSERT INTO del_tr2 VALUES (1);
INSERT INTO del_tr2 VALUES (2);
DELETE FROM del_tr2 WHERE id = 1;
SELECT id FROM del_tr2;
DROP TABLE del_tr2;
```

### 事务

删除在当前事务中生效，提交后才永久保存。回滚会恢复尚未提交的删除。`DELETE` 会锁定被删除的行，直到事务结束。

当前会话查询时，看不到本事务中已经删除且尚未提交的行。其他会话在提交前仍可能看到这些行。

## 示例

### 删除满足条件的行

下面的语句删除编号为 1 的员工：

```sql
CREATE TABLE del_emp (id INT PRIMARY KEY, name VARCHAR2(20), dept_id INT);
INSERT INTO del_emp VALUES (1, 'Alice', 10);
INSERT INTO del_emp VALUES (2, 'Bob', 20);
DELETE FROM del_emp WHERE id = 1;
SELECT * FROM del_emp;
```

### 省略目标表前的 FROM

下面的语句省略目标表前的 `FROM` 后删除一行：

```sql
DELETE del_emp WHERE id = 2;
```

省略目标表前的 `FROM` 后，仍可以写 `WHERE` 限定删除范围。

### 用子查询限定删除范围

下面的语句删除部门位于指定地点的员工：

```sql
INSERT INTO del_emp VALUES (1, 'Alice', 10);
INSERT INTO del_emp VALUES (2, 'Bob', 20);
CREATE TABLE del_dept (dept_id INT PRIMARY KEY, loc VARCHAR2(20));
INSERT INTO del_dept VALUES (10, 'NEW YORK');
INSERT INTO del_dept VALUES (20, 'DALLAS');
DELETE FROM del_emp
WHERE dept_id = (SELECT dept_id FROM del_dept WHERE loc = 'DALLAS');
SELECT * FROM del_emp;
```

### 用 USING 按其他表删除

下面的语句删除在 `del_dept` 中地点为 `NEW YORK` 的员工：

```sql
DELETE FROM del_emp
USING del_emp, del_dept
WHERE del_emp.dept_id = del_dept.dept_id
  AND del_dept.loc = 'NEW YORK';
SELECT * FROM del_emp;
```

### 从分区表删除

下面的语句按分区键删除分区表中的行：

```sql
CREATE TABLE del_part (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO del_part VALUES (1);
INSERT INTO del_part VALUES (12);
DELETE FROM del_part WHERE id = 12;
SELECT * FROM del_part;
DROP TABLE del_part;
```

### 级联删除子表行

```sql
CREATE TABLE del_p (id INT PRIMARY KEY);
CREATE TABLE del_c (id INT REFERENCES del_p(id) ON DELETE CASCADE);
INSERT INTO del_p VALUES (1);
INSERT INTO del_c VALUES (1);
DELETE FROM del_p WHERE id = 1;
SELECT * FROM del_c;
DROP TABLE del_c;
DROP TABLE del_p;
```

### 返回删除前的列值

下面的匿名块删除一行，并把删除前的编号写入变量：

```sql
DECLARE
  v_id INT;
BEGIN
  DELETE FROM del_emp WHERE id = 1 RETURNING id INTO v_id;
END;
/
DROP TABLE del_emp;
DROP TABLE del_dept;
```

### 空值比较不会删除行

`WHERE name = NULL` 的结果未知，因此不会删除任何行。需要删除空值行时，使用 `IS NULL`。

```sql
CREATE TABLE del_null (id INT, name VARCHAR2(20));
INSERT INTO del_null VALUES (1, NULL);
INSERT INTO del_null VALUES (2, 'A');
DELETE FROM del_null WHERE name = NULL;
SELECT id, name FROM del_null ORDER BY id;
DELETE FROM del_null WHERE name IS NULL;
SELECT id, name FROM del_null;
DROP TABLE del_null;
```

第一次删除后，空值行仍然保留。第二次删除使用 `IS NULL` 后，空值行被删除。

### 省略 WHERE 时删除全部行

```sql
CREATE TABLE del_all (id INT);
INSERT INTO del_all VALUES (1);
INSERT INTO del_all VALUES (2);
DELETE FROM del_all;
SELECT COUNT(*) FROM del_all;
DROP TABLE del_all;
```

省略 `WHERE` 会删除表中全部行。表结构仍然保留。只需要清空表并释放空间时，使用 [TRUNCATE TABLE](truncate_table.md)。

### 按条件删除一行

```sql
CREATE TABLE del_wh4 (id INT, name VARCHAR2(20));
INSERT INTO del_wh4 VALUES (1, 'A');
INSERT INTO del_wh4 VALUES (2, 'B');
DELETE FROM del_wh4 WHERE id = 1;
SELECT id, name FROM del_wh4;
DROP TABLE del_wh4;
```

### 按子查询返回的部门删除行

```sql
CREATE TABLE del_sub4 (id INT, dept_id INT);
INSERT INTO del_sub4 VALUES (1, 10);
INSERT INTO del_sub4 VALUES (2, 20);
DELETE FROM del_sub4 WHERE dept_id IN (SELECT dept_id FROM del_sub4 WHERE id = 1);
SELECT id FROM del_sub4;
DROP TABLE del_sub4;
```

下面的语句在 `WHERE` 子查询中使用 `WITH`：

```sql
CREATE TABLE del_with (id INT);
INSERT INTO del_with VALUES (1);
DELETE FROM del_with WHERE id IN (WITH q AS (SELECT 1 AS id FROM SYS_DUMMY) SELECT id FROM q);
SELECT COUNT(*) FROM del_with;
DROP TABLE del_with;
```

### 删除全部行后表定义仍然保留

```sql
CREATE TABLE del_a7 (id INT);
INSERT INTO del_a7 VALUES (1);
INSERT INTO del_a7 VALUES (2);
DELETE FROM del_a7;
SELECT COUNT(*) FROM del_a7;
DROP TABLE del_a7;
```
