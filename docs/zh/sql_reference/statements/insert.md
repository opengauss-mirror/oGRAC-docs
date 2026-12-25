# INSERT

## 用途

使用 `INSERT` 向表中插入行。可以显式给出一行或多行值，也可以把查询结果插入目标表。向视图插入时，该视图上必须定义 `INSTEAD OF` 触发器。

向分区表插入时，数据库按分区键把新行放入对应分区。查询分区表时，可以用 `PARTITION` 子句只读取指定分区。

## 前提条件

- 向自己的表插入行，表必须在当前模式中，或者当前用户对该表具有 `INSERT` 对象权限。
- 向其他用户的表插入行，需要相应对象权限或更高系统权限。
- 向视图插入行时，当前用户必须对该视图具有 `INSERT` 权限，并且该视图上必须定义 `INSTEAD OF` 触发器。
- `INSERT ... SELECT` 还需要对源对象具有 `SELECT` 权限。
- 使用 `RETURNING` 子句时，还需要对目标对象具有 `SELECT` 权限。
- 使用 `ON DUPLICATE KEY UPDATE` 时，还需要对目标表具有 `UPDATE` 权限。

主键或唯一约束冲突时如果要先删除冲突行再插入新行，使用 [REPLACE](replace.md)。

## 语法

```
insert ::=
  { INSERT [hint] [IGNORE] [INTO] insert_into_clause
      { values_clause | query }
      [upsert_clause]
      [returning_clause]
  | INSERT [hint] ALL all_insert_into [, ...] query }

insert_into_clause ::=
  [schema.] { table | view } [alias | AS alias]
  [ ( column [, column]... ) ]

values_clause ::=
  VALUES ( { expr | DEFAULT } [, { expr | DEFAULT }]... )
  [, ( { expr | DEFAULT } [, { expr | DEFAULT }]... )]

upsert_clause ::=
  ON DUPLICATE KEY UPDATE column = { expr | DEFAULT } [, ...]

returning_clause ::=
  { RETURN | RETURNING } expr [, expr]... INTO data_item [, data_item]...

all_insert_into ::=
  INTO [schema.] table [alias | AS alias] [ ( column [, column]... ) ]
  VALUES ( expr [, expr]... )
```

## 语义

### hint

可以在 `INSERT` 之后、`INTO` 或 `ALL` 之前写入 Hint，向优化器传递执行计划指令。Hint 写法见 [Hints](../basic_elements/comments.md#hints)。

Hint 只影响执行计划，不改变插入的逻辑结果。Hint 中引用的表名或别名必须与当前语句中的名称一致。一条 `INSERT` 可以写多个 Hint。


下面的语句在 `INSERT` 中写入 Hint 后插入一行：

```sql
CREATE TABLE ins_hint2 (id INT, name VARCHAR2(20));
INSERT /*+ THROW_DUPLICATE */ INTO ins_hint2 VALUES (1, 'A');
SELECT id, name FROM ins_hint2;
DROP TABLE ins_hint2;
```


Hint 写在 `INSERT` 之后。它影响执行计划，不改变插入的逻辑结果。需要查看计划时，对后续查询使用 [EXPLAIN PLAN](explain_plan.md)。

### IGNORE

主键或唯一约束冲突时跳过该行，语句继续执行，不报错。省略时，冲突会导致语句失败。

`IGNORE` 只跳过主键或唯一约束冲突的行。其他约束冲突，例如非空约束、检查约束或外键约束，仍然会使语句失败。一次插入多行时，未冲突的行仍会写入。


下面的语句用 `IGNORE` 跳过重复主键：

```sql
CREATE TABLE ins_ign2 (id INT PRIMARY KEY, v INT);
INSERT INTO ins_ign2 VALUES (1, 10);
INSERT IGNORE INTO ins_ign2 VALUES (1, 20);
SELECT id, v FROM ins_ign2;
DROP TABLE ins_ign2;
```

### INTO

指定要插入数据的对象。普通插入可以写出 `INSERT INTO`，也可以省略 `INTO`，直接写 `INSERT table_name`。`INSERT ALL` 在每个目标前写 `INTO`。

表名或视图名后面可以跟列清单。省略列清单时，值必须按表定义顺序覆盖全部列。


下面的语句写出 `INTO` 和列清单后插入一行：

```sql
CREATE TABLE ins_into2 (id INT, name VARCHAR2(20));
INSERT INTO ins_into2 (id, name) VALUES (1, 'A');
SELECT id, name FROM ins_into2;
DROP TABLE ins_into2;
```

下面的语句省略 `INTO` 后插入一行：

```sql
CREATE TABLE ins_nointo2 (id INT, name VARCHAR2(20));
INSERT ins_nointo2 VALUES (1, 'A');
INSERT ins_nointo2 (id, name) VALUES (2, 'B');
SELECT id, name FROM ins_nointo2 ORDER BY id;
DROP TABLE ins_nointo2;
```

### schema

指定表或视图所属模式。省略时，使用当前用户模式。

向其他用户模式中的表插入时，需要相应对象权限或更高系统权限。模式名和对象名按对象命名规则解析。


下面的语句向当前模式中的表插入一行：

```sql
CREATE TABLE ins_sch2 (id INT, name VARCHAR2(20));
INSERT INTO ins_sch2 VALUES (1, 'A');
SELECT id, name FROM ins_sch2;
DROP TABLE ins_sch2;
```

### table | view

指定要插入的表或视图。向视图插入时，该视图上必须定义 `INSTEAD OF` 触发器。没有这类触发器时，语句失败。

对表执行 `INSERT` 时，会触发该表上定义的 `INSERT` 触发器。

目标表必须已经存在。向分区表插入时，数据库按分区键把新行放入对应分区。向临时表插入时，数据只对当前会话可见。

表名或视图名后面可以指定别名，也可以写成 `AS alias`。别名只在当前语句中有效。

下面的语句向表插入一行：

```sql
CREATE TABLE ins_tv3 (id INT, name VARCHAR2(20));
INSERT INTO ins_tv3 VALUES (1, 'A');
SELECT id, name FROM ins_tv3;
DROP TABLE ins_tv3;
```

下面的语句为插入目标指定别名：

```sql
CREATE TABLE ins_al3 (id INT, v INT);
INSERT INTO ins_al3 a VALUES (1, 10);
INSERT INTO ins_al3 AS a (id, v) VALUES (2, 20);
SELECT id, v FROM ins_al3 ORDER BY id;
DROP TABLE ins_al3;
```

### 分区表

向分区表插入时，数据库按分区键把新行放入对应分区。插入值必须落入某个分区，否则失败。读取指定分区见 [SELECT](select.md)。

范围分区按分区键上界接收新行。列表分区按分区键取值接收新行；定义了 `DEFAULT` 分区时，未列出的值进入该分区。哈希分区按分区键哈希值分配新行。间隔分区在插入值超出当前最大上界时，可以按间隔自动增加分区。


下面的语句向范围分区表插入一行，并只查询对应分区：

```sql
CREATE TABLE ins_part2 (id INT, v INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO ins_part2 VALUES (12, 2);
SELECT id, v FROM ins_part2 PARTITION (p2);
DROP TABLE ins_part2;
```

### column

指定目标列。插入行时，列表中的每一列从 `VALUES` 子句或查询中取得对应值。列清单中不能重复列出同一列。

如果省略一列或多列，这些列使用建表或最近一次修改时指定的默认值。如果被省略的列声明了 `NOT NULL` 且没有默认值，语句报错并回滚。

如果完全省略列清单，`VALUES` 子句或查询必须为表中每一列提供值，并且顺序与表定义一致。

列清单中不能重复列出同一列。省略的列使用默认值；没有默认值且声明了 `NOT NULL` 时，语句失败。

### VALUES

单表插入时，用 `VALUES` 给出要插入的一行值。列清单中的每一列都必须有对应值。省略列清单时，`VALUES` 必须为表中每一列提供值。

可以一次写出多组 `VALUES`，按书写顺序插入多行。

每组值的个数必须与目标列数一致。值可以是常量、表达式或 `DEFAULT`。违反约束时，整条语句失败，除非指定了 `IGNORE` 且冲突属于主键或唯一约束。


下面的语句一次插入两行：

```sql
CREATE TABLE ins_val3 (id INT, name VARCHAR2(20));
INSERT INTO ins_val3 VALUES (1, 'A'), (2, 'B');
SELECT id, name FROM ins_val3 ORDER BY id;
DROP TABLE ins_val3;
```

### DEFAULT

可以为某个值指定 `DEFAULT`。如果对应列定义了默认值，则插入该默认值；否则插入 `NULL`。该列声明了 `NOT NULL` 且没有默认值时，语句失败。

`DEFAULT` 按建表或最近一次修改时指定的默认表达式计算。默认值长度不能超过列定义。插入时显式写出列值后，该列不再使用默认值。


下面的语句用 `DEFAULT` 写入默认值：

```sql
CREATE TABLE ins_def2 (id INT DEFAULT 9, name VARCHAR2(20));
INSERT INTO ins_def2 (id, name) VALUES (DEFAULT, 'A');
SELECT id, name FROM ins_def2;
DROP TABLE ins_def2;
```

### 插入值的限制

- 值的个数和顺序必须与目标列一致。
- 字符写入数值列时，必须能转换成合法数值。字符写入日期列时，必须符合日期格式，或使用 `DATE` 字面量、`TO_DATE`。
- 违反主键、唯一约束、非空约束、检查约束或外键约束时，语句失败。指定 `IGNORE` 时，主键或唯一约束冲突的行被跳过。


下面的语句按列类型插入合法值：

```sql
CREATE TABLE ins_lim2 (id INT, salary NUMBER, hire_date DATE);
INSERT INTO ins_lim2 VALUES (1, 1000, DATE '2020-03-08');
SELECT id, salary, hire_date FROM ins_lim2;
DROP TABLE ins_lim2;
```

### query

用查询提供要插入的行。查询选择列表的列数必须与 `INSERT` 的列清单一致。省略列清单时，查询必须为表中每一列提供值。

查询返回的类型必须与目标列兼容。查询不返回行时，不插入任何行。

`INSERT ... SELECT` 还需要对源对象具有 `SELECT` 权限。查询可以包含过滤、连接、分组和 `WITH` 命名子查询。插入行数等于查询返回的行数。`WITH` 写在 `INSERT` 的查询部分，不要写在 `INSERT` 之前。


下面的语句把查询结果插入目标表：

```sql
CREATE TABLE ins_qsrc3 (id INT, name VARCHAR2(20));
CREATE TABLE ins_qdst3 (id INT, name VARCHAR2(20));
INSERT INTO ins_qsrc3 VALUES (1, 'A');
INSERT INTO ins_qdst3 SELECT id, name FROM ins_qsrc3;
SELECT id, name FROM ins_qdst3;
DROP TABLE ins_qdst3;
DROP TABLE ins_qsrc3;
```

下面的语句用 `WITH` 命名子查询提供插入行：

```sql
CREATE TABLE ins_with (d VARCHAR2(1));
INSERT INTO ins_with WITH q AS (SELECT dummy FROM SYS_DUMMY) SELECT dummy FROM q;
SELECT d FROM ins_with;
DROP TABLE ins_with;
```

### ON DUPLICATE KEY UPDATE

插入时如果主键或唯一键冲突，改为更新已有行。`UPDATE` 之后写出要修改的列和新值。新值可以引用插入值或目标表当前值。

该子句不能与 `INSERT ALL` 一起使用。

使用该子句时，还需要对目标表具有 `UPDATE` 权限。冲突行被更新后，未出现在 `UPDATE` 列表中的列保持原值。没有冲突时，按普通插入写入新行。


下面的语句在主键冲突时改为更新已有行：

```sql
CREATE TABLE ins_dup3 (id INT PRIMARY KEY, v INT);
INSERT INTO ins_dup3 VALUES (1, 10);
INSERT INTO ins_dup3 VALUES (1, 30) ON DUPLICATE KEY UPDATE v = 30;
SELECT id, v FROM ins_dup3;
DROP TABLE ins_dup3;
```

`ON DUPLICATE KEY UPDATE` 中可以用 `VALUES(column)` 引用本次插入为该列准备的值。详见 [VALUES](../functions/values.md)。

```sql
CREATE TABLE ins_dupv13 (id INT PRIMARY KEY, v INT);
INSERT INTO ins_dupv13 VALUES (1, 10);
INSERT INTO ins_dupv13 VALUES (1, 30) ON DUPLICATE KEY UPDATE v = VALUES(v);
SELECT id, v FROM ins_dupv13;
DROP TABLE ins_dupv13;
```

`INSERT ... SELECT` 也可以写出 `ON DUPLICATE KEY UPDATE`。查询返回的行如果与目标表主键或唯一键冲突，改为更新已有行。

```sql
CREATE TABLE ins_upsrc (id INT, v INT);
CREATE TABLE ins_updst (id INT PRIMARY KEY, v INT);
INSERT INTO ins_upsrc VALUES (1, 50);
INSERT INTO ins_upsrc VALUES (3, 60);
INSERT INTO ins_updst VALUES (1, 10);
INSERT INTO ins_updst SELECT id, v FROM ins_upsrc ON DUPLICATE KEY UPDATE v = VALUES(v);
SELECT id, v FROM ins_updst ORDER BY id;
DROP TABLE ins_updst;
DROP TABLE ins_upsrc;
```

### INSERT ALL

`INSERT ALL` 按后面的查询结果，依次执行每个 `INTO` 子句。所有 `INTO` 子句必须指向同一张表，并且列清单一致。每个 `INTO` 只能给出一组值。

`VALUES` 中的表达式按目标表解释。需要写入查询结果中的列值时，先确认这些名称能在目标表中解析；更稳妥的写法是直接给出常量，或改用普通 `INSERT ... SELECT`。

`INSERT ALL` 不能与 `ON DUPLICATE KEY UPDATE` 一起使用。后面的查询通常从 `SYS_DUMMY` 或其他源返回驱动行。目标表后面可以指定别名，也可以写成 `AS alias`。


下面的语句用 `INSERT ALL` 向同一张表插入两行：

```sql
CREATE TABLE ins_all3 (id INT, v INT);
INSERT ALL
  INTO ins_all3 VALUES (1, 10)
  INTO ins_all3 VALUES (1, 11)
SELECT 1 FROM SYS_DUMMY;
SELECT id, v FROM ins_all3 ORDER BY v;
DROP TABLE ins_all3;
```

下面的语句为 `INSERT ALL` 的目标表指定别名：

```sql
CREATE TABLE ins_all_al (id INT, v INT);
INSERT ALL
  INTO ins_all_al a VALUES (1, 10)
  INTO ins_all_al a VALUES (2, 20)
SELECT dummy FROM SYS_DUMMY;
SELECT id, v FROM ins_all_al ORDER BY id;
DROP TABLE ins_all_al;
```

### returning_clause

使用 `RETURNING` 取回被插入行的列值，并写入 PL/SQL 变量。

`RETURN` 与 `RETURNING` 等价。

`RETURNING` 列表中的每一项都必须是合法表达式。`INSERT` 的 `RETURNING` 子句只支持简单表达式。`INTO` 指定接收返回值的变量。每个变量的类型必须与对应表达式兼容。

在普通 SQL 客户端中直接执行带 `RETURNING` 的 `INSERT` 会失败。该子句用于 PL/SQL 块。

### 事务

插入在当前事务中生效，提交后才永久保存。回滚会撤销尚未提交的插入。`INSERT` 会锁定被插入的行，直到事务结束。

当前会话可以查询到本事务中尚未提交的插入。其他会话在提交前看不到这些行。DDL 成功执行后会隐式提交此前未提交的插入。

## 示例

### 插入单行

下面的语句向 `ins_emp` 插入一行，并显式列出目标列：

```sql
CREATE TABLE ins_emp (id INT PRIMARY KEY, name VARCHAR2(20), hire_date DATE);
INSERT INTO ins_emp (id, name, hire_date)
VALUES (1, 'Alice', DATE '2020-03-08');
```

### 插入多行

下面的语句一次插入两行：

```sql
INSERT INTO ins_emp VALUES (2, 'Bob', DATE '2020-03-09'),
                           (3, 'Carol', DATE '2020-03-10');
```

### 使用默认值

下面的语句省略带默认值的列，并用 `DEFAULT` 显式写入默认值：

```sql
CREATE TABLE ins_def (id INT DEFAULT 9, name VARCHAR2(20), v INT DEFAULT 7);
INSERT INTO ins_def (name) VALUES ('A');
INSERT INTO ins_def (id, name, v) VALUES (DEFAULT, 'B', DEFAULT);
SELECT * FROM ins_def ORDER BY name;
DROP TABLE ins_def;
```

### 插入查询结果

下面的语句把查询结果插入同一张表：

```sql
INSERT INTO ins_emp (id, name, hire_date)
SELECT id + 10, name, hire_date FROM ins_emp WHERE id = 1;
SELECT * FROM ins_emp ORDER BY id;
```

### 冲突时跳过或改为更新

下面的语句先用 `IGNORE` 跳过重复主键，再用 `ON DUPLICATE KEY UPDATE` 更新已有行：

```sql
CREATE TABLE ins_ign (id INT PRIMARY KEY, v INT);
INSERT INTO ins_ign VALUES (1, 10);
INSERT IGNORE INTO ins_ign VALUES (1, 20);
INSERT INTO ins_ign VALUES (1, 30) ON DUPLICATE KEY UPDATE v = 30;
SELECT * FROM ins_ign;
DROP TABLE ins_ign;
```

### 用 INSERT ALL 插入多行

下面的语句按同一查询向同一张表插入两行：

```sql
CREATE TABLE ins_all (id INT, v INT);
INSERT ALL
  INTO ins_all VALUES (1, 10)
  INTO ins_all VALUES (1, 11)
SELECT 1 FROM SYS_DUMMY;
SELECT * FROM ins_all ORDER BY v;
DROP TABLE ins_all;
```

### 向分区表插入

下面的语句向分区表插入一行，并只查询对应分区：

```sql
CREATE TABLE ins_part (id INT, v INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO ins_part VALUES (12, 2);
SELECT * FROM ins_part PARTITION (p2);
DROP TABLE ins_part;
DROP TABLE ins_emp;
```

### 返回插入后的列值

下面的匿名块插入一行，并把插入后的编号写入变量：

```sql
CREATE TABLE ins_ret (id INT);
DECLARE
  v_id INT;
BEGIN
  INSERT INTO ins_ret VALUES (9) RETURNING id INTO v_id;
END;
/
DROP TABLE ins_ret;
```

### 省略非空列时失败

省略列清单中的列时，该列使用默认值。被省略的列声明了 `NOT NULL` 且没有默认值时，语句失败。下面给出失败写法，文档示例不执行该语句：

```sql
CREATE TABLE ins_nn (id INT NOT NULL, name VARCHAR2(20));
-- INSERT INTO ins_nn (name) VALUES ('A');
DROP TABLE ins_nn;
```

需要插入这类行时，显式给出非空列的值，或先为该列指定默认值。

### 插入后按条件查询

```sql
CREATE TABLE ins_q (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO ins_q (id, name, dept_id) VALUES (1, 'A', 10);
INSERT INTO ins_q (id, name, dept_id) VALUES (2, 'B', 20);
SELECT id, name FROM ins_q WHERE dept_id = 10;
DROP TABLE ins_q;
```

插入完成后，可以立即按普通查询读取新行。未提交前，其他会话看不到这些行。

### 插入时写出 DEFAULT

```sql
CREATE TABLE ins_def4 (id INT, status VARCHAR2(10) DEFAULT 'NEW');
INSERT INTO ins_def4 (id, status) VALUES (1, DEFAULT);
SELECT id, status FROM ins_def4;
DROP TABLE ins_def4;
```

写出 `DEFAULT` 时，该列使用建表时指定的默认值。

### 用 INSERT ALL 一次插入多行

```sql
CREATE TABLE ins_all4 (id INT, name VARCHAR2(20));
INSERT ALL
  INTO ins_all4 (id, name) VALUES (1, 'A')
  INTO ins_all4 (id, name) VALUES (2, 'B')
SELECT 1 FROM SYS_DUMMY;
SELECT id, name FROM ins_all4 ORDER BY id;
DROP TABLE ins_all4;
```

### 把查询结果插入另一张表

```sql
CREATE TABLE ins_s7a (id INT, name VARCHAR2(20));
CREATE TABLE ins_s7b (id INT, name VARCHAR2(20));
INSERT INTO ins_s7a VALUES (1, 'A');
INSERT INTO ins_s7b SELECT id, name FROM ins_s7a;
SELECT id, name FROM ins_s7b;
DROP TABLE ins_s7a;
DROP TABLE ins_s7b;
```

### 用 WITH 命名子查询插入行

```sql
CREATE TABLE ins_with2 (d VARCHAR2(1));
INSERT INTO ins_with2 WITH q AS (SELECT dummy FROM SYS_DUMMY) SELECT dummy FROM q;
SELECT d FROM ins_with2;
DROP TABLE ins_with2;
```
