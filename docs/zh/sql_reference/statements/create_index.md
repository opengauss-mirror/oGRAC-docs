# CREATE INDEX

## 用途

使用 `CREATE INDEX` 在表上创建索引。索引按键值组织数据，用于加快等值查询、范围查询和排序。唯一索引还用于保证键值不重复。

可以创建普通索引、唯一索引、复合索引和函数索引。分区表上可以创建覆盖全表的索引，也可以创建与表分区对应的本地分区索引。

## 前提条件

- 在自己的表上创建索引，需要相应权限。
- 在其他用户的表上创建索引，需要 `CREATE ANY INDEX`。
- 表必须已经存在，或者与索引在同一脚本中先创建。
- 指定 `TABLESPACE` 时，该表空间必须已经存在。
- 创建唯一索引时，表中已有数据不能违反唯一性。

## 语法

```
CREATE [UNIQUE] INDEX [IF NOT EXISTS] [schema_name.]index_name
  ON [schema_name.]table_name (column_name | column_expr [ ASC | DESC ] [, ...])
  [TABLESPACE tablespace_name]
  [PCTFREE integer]
  [INITRANS integer]
  [LOCAL [ ( index_partition [, ...] ) ]]
  [NOLOGGING]
  [PARALLEL integer]
  [CRMODE { ROW | PAGE }]
  [REVERSE]

index_partition ::=
  PARTITION partition_name
    [ TABLESPACE tablespace_name
    | INITRANS integer
    | PCTFREE integer
    | STORAGE ( storage_option [, ...] )
    | COMPRESS [FOR { ALL | DIRECT_LOAD } OPERATIONS] ] [...]
    [ ( SUBPARTITION subpartition_name [TABLESPACE tablespace_name] [, ...] ) ]
```

## 语义

### UNIQUE

创建唯一索引。键值重复时，插入或更新失败。唯一约束和主键在启用时会创建对应的唯一索引。

唯一索引中的 `NULL` 不参与重复判断。多行键值为 `NULL` 时，唯一索引允许这些行同时存在。

```sql
CREATE TABLE idx_null (id INT);
CREATE UNIQUE INDEX idx_null_id ON idx_null (id);
INSERT INTO idx_null VALUES (NULL);
INSERT INTO idx_null VALUES (NULL);
SELECT COUNT(*) FROM idx_null;
DROP TABLE idx_null;
```


下面的语句创建唯一索引，并插入不重复键值：

```sql
CREATE TABLE idx_uq4 (id INT);
CREATE UNIQUE INDEX idx_uq4_id ON idx_uq4 (id);
INSERT INTO idx_uq4 VALUES (1);
INSERT INTO idx_uq4 VALUES (2);
SELECT id FROM idx_uq4 ORDER BY id;
DROP TABLE idx_uq4;
```

### IF NOT EXISTS

索引已存在时不报错，也不重建索引。省略时，索引已存在会报错。

`IF NOT EXISTS` 只判断同名索引是否已经存在。已有索引的列、唯一性和物理属性不会因为再次执行该语句而改变。需要改写已有索引时，先删除再创建，或使用 [ALTER INDEX](alter_index.md)。

```sql
CREATE TABLE idx_ife (id INT);
CREATE INDEX idx_ife_id ON idx_ife (id);
CREATE INDEX IF NOT EXISTS idx_ife_id ON idx_ife (id);
DROP TABLE idx_ife;
```

`UNIQUE` 也可以和 `IF NOT EXISTS` 一起写出：

```sql
CREATE TABLE idx_uife (id INT);
CREATE UNIQUE INDEX IF NOT EXISTS idx_uife_id ON idx_uife (id);
CREATE UNIQUE INDEX IF NOT EXISTS idx_uife_id ON idx_uife (id);
SELECT INDEX_NAME, IS_UNIQUE FROM MY_INDEXES WHERE INDEX_NAME = 'IDX_UIFE_ID';
DROP TABLE idx_uife;
```

### schema_name.index_name

索引名。省略 `schema_name` 时，索引创建在当前用户模式中。同一模式中索引名必须唯一。

未加引号的索引名按大写保存。加双引号的索引名按原样保存，并且区分大小写。在其他用户模式中创建索引时，需要 `CREATE ANY INDEX`。索引名必须符合对象命名规则。


下面的语句在当前模式中创建索引，再按索引列查询：

```sql
CREATE TABLE idx_name2 (id INT, name VARCHAR2(20));
CREATE INDEX idx_name2_name ON idx_name2 (name);
INSERT INTO idx_name2 VALUES (1, 'A');
SELECT id FROM idx_name2 WHERE name = 'A';
DROP TABLE idx_name2;
```

### 查询索引定义

索引名、所属表、索引列和唯一性可以从 `MY_INDEXES` 读取。

```sql
CREATE TABLE dict_i (id INT);
CREATE INDEX dict_i_id ON dict_i (id);
SELECT INDEX_NAME, TABLE_NAME, COLUMNS, IS_UNIQUE FROM MY_INDEXES WHERE INDEX_NAME = 'DICT_I_ID';
DROP TABLE dict_i;
```

索引列、列顺序和升降序可以从 `MY_IND_COLUMNS` 读取。

```sql
CREATE TABLE dict_ic (id INT, name VARCHAR2(20));
CREATE INDEX dict_ic_idx ON dict_ic (name, id);
SELECT INDEX_NAME, COLUMN_NAME, COLUMN_POSITION, DESCEND FROM MY_IND_COLUMNS WHERE INDEX_NAME = 'DICT_IC_IDX' ORDER BY COLUMN_POSITION;
DROP TABLE dict_ic;
```

本地索引的分区名、分区顺序和状态可以从 `MY_IND_PARTITIONS` 读取。

```sql
CREATE TABLE pt_d (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (MAXVALUE)
);
CREATE INDEX pt_d_id ON pt_d (id) LOCAL;
SELECT INDEX_NAME, PARTITION_NAME, PARTITION_POSITION, STATUS FROM MY_IND_PARTITIONS WHERE INDEX_NAME = 'PT_D_ID' ORDER BY PARTITION_POSITION;
DROP TABLE pt_d;
```

复合分区表上的本地索引，其子分区名、父分区名和状态可以从 `MY_IND_SUBPARTITIONS` 读取。

```sql
CREATE TABLE sp_d (id INT, dt DATE)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt) (
  PARTITION p1 VALUES LESS THAN (10) (
    SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-02-01'),
    SUBPARTITION sp2 VALUES LESS THAN (MAXVALUE)
  )
);
CREATE INDEX sp_d_id ON sp_d (id) LOCAL;
SELECT INDEX_NAME, PARENTPART_NAME, PARTITION_NAME, PARTITION_POSITION, STATUS FROM MY_IND_SUBPARTITIONS WHERE INDEX_NAME = 'SP_D_ID' ORDER BY PARTITION_POSITION;
DROP TABLE sp_d;
```


索引名在同一模式中必须唯一。下面的语句创建索引后删除该索引：

```sql
CREATE TABLE idx_nm3 (id INT);
CREATE INDEX idx_nm3_id ON idx_nm3 (id);
DROP INDEX idx_nm3_id;
DROP TABLE idx_nm3;
```

### ON table_name

指定索引所属的表。可以写成 `schema_name.table_name`。表必须已经存在。临时表、分区表可以创建索引。视图不能直接创建索引。

省略 `schema_name` 时，使用当前用户模式中的表。在其他用户的表上创建索引时，需要 `CREATE ANY INDEX`。表不存在时，创建失败。删除表时，表上的索引一并删除。


下面的语句在已有表上创建索引：

```sql
CREATE TABLE idx_on2 (id INT, name VARCHAR2(20));
INSERT INTO idx_on2 VALUES (1, 'A');
CREATE INDEX idx_on2_id ON idx_on2 (id);
SELECT name FROM idx_on2 WHERE id = 1;
DROP TABLE idx_on2;
```

### column_name

索引列。可以指定多列组成复合索引。复合索引最多 16 列，最大长度 4052。LOB、数组类型不能建普通索引。可以指定 `ASC` 或 `DESC`。省略时按升序。

复合索引按列的书写顺序组织。查询条件使用前导列时，优化器才更容易使用该索引。同一列不能在同一个索引中重复出现。

`CREATE INDEX idx_emp_dept_name ON idx_emp (dept_id, name)` 先按 `dept_id` 组织，再按 `name` 组织。`WHERE dept_id = 10` 可以使用该索引的前导列。只写 `WHERE name = 'A'` 时，通常不能按该复合索引的前导列定位。需要按姓名独立查找时，再为 `name` 建立单独索引或函数索引。


下面的语句创建复合索引，并按前导列查询：

```sql
CREATE TABLE idx_cn3 (dept_id INT, name VARCHAR2(20));
CREATE INDEX idx_cn3_dn ON idx_cn3 (dept_id, name);
INSERT INTO idx_cn3 VALUES (10, 'A');
SELECT name FROM idx_cn3 WHERE dept_id = 10;
DROP TABLE idx_cn3;
```

### column_expr

函数索引表达式。查询条件使用相同表达式时，优化器才可能使用该索引。表达式必须能对表中的行计算出索引键。

函数索引表达式只能包含目标表中的列、常量和确定性函数。表达式必须引用至少一个表列，不能仅由常量组成。常量仍可作为函数的辅助参数，例如 `TO_DATE(char_col, 'YYYY-MM-DD')` 中的格式字符串。`UPPER`、`LOWER`、`ABS`、`SUBSTR` 这类对列的函数调用可以用作函数索引。连接表达式、算术表达式和标量子查询不能用作函数索引表达式。详见 [列表达式](../expressions/column_expressions.md)。


下面的语句创建函数索引，并按相同表达式查询：

```sql
CREATE TABLE idx_fn2 (id INT, name VARCHAR2(20));
CREATE INDEX idx_fn2_upper ON idx_fn2 (UPPER(name));
INSERT INTO idx_fn2 VALUES (1, 'a');
SELECT id FROM idx_fn2 WHERE UPPER(name) = 'A';
DROP TABLE idx_fn2;
```

### TABLESPACE

指定索引存放的表空间。省略时使用用户默认表空间。

表空间必须已经存在，并且当前用户具备使用该表空间的权限。指定不存在的表空间时，创建失败。索引表空间可以与表所在表空间不同。

```sql
CREATE TABLE idx_ts (id INT, name VARCHAR2(20));
CREATE INDEX idx_ts_name ON idx_ts (name) TABLESPACE USERS;
DROP TABLE idx_ts;
```


下面的语句在 `USERS` 表空间中创建索引：

```sql
CREATE TABLE idx_ts4 (id INT);
CREATE INDEX idx_ts4_id ON idx_ts4 (id) TABLESPACE USERS;
DROP TABLE idx_ts4;
```

### PCTFREE / INITRANS

指定索引数据块的预留空间和初始事务槽。取值范围见 [物理属性子句](../common_ddl_clauses/ddl_physical_attributes_clause.md)。

`PCTFREE` 取值 0 到 80。`INITRANS` 取值 1 到 255。这些属性影响后续写入，不改变索引的逻辑结果。重建索引时也可以重新指定 `PCTFREE`。

```sql
CREATE TABLE idx_phy2 (id INT);
CREATE INDEX idx_phy2_id ON idx_phy2 (id) PCTFREE 10 INITRANS 2;
DROP TABLE idx_phy2;
```


下面的语句同时指定预留空间和初始事务槽：

```sql
CREATE TABLE idx_pi4 (id INT);
CREATE INDEX idx_pi4_id ON idx_pi4 (id) PCTFREE 10 INITRANS 2;
DROP TABLE idx_pi4;
```

### LOCAL

在分区表上创建本地分区索引。本地索引的分区与表分区对应。分区索引只用于分区表，且分区数需一致。

省略 `LOCAL` 时，数据库在分区表上创建覆盖全表的索引。这种索引不按表分区拆成独立索引分区。需要索引分区与表分区一一对应时，写出 `LOCAL`。

`LOCAL` 只能用于分区表。普通表不能指定 `LOCAL`。

`LOCAL` 后面可以写出索引分区清单。清单中的分区数必须与表分区数一致。每个索引分区可以指定 `TABLESPACE`、`INITRANS`、`PCTFREE`、`STORAGE` 和 `COMPRESS`。复合分区表还可以在索引分区下写出子分区名，并为子分区指定 `TABLESPACE`。


下面的语句在分区表上创建本地索引：

```sql
CREATE TABLE idx_loc2 (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEX idx_loc2_name ON idx_loc2 (name) LOCAL;
INSERT INTO idx_loc2 VALUES (1, 'A');
SELECT id FROM idx_loc2 WHERE name = 'A';
DROP TABLE idx_loc2;
```

下面的语句显式列出本地索引分区，并为索引分区指定表空间：

```sql
CREATE TABLE idx_lip13 (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEX idx_lip13_name ON idx_lip13 (name) LOCAL (
  PARTITION ip1 TABLESPACE USERS,
  PARTITION ip2 TABLESPACE USERS
);
INSERT INTO idx_lip13 VALUES (1, 'A');
SELECT id FROM idx_lip13 WHERE name = 'A';
DROP TABLE idx_lip13;
```

下面的语句为本地索引分区指定事务槽、预留空间、存储参数和压缩：

```sql
CREATE TABLE idx_lpa (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEX idx_lpa_name ON idx_lpa (name) LOCAL (
  PARTITION ip1 INITRANS 2 PCTFREE 10 STORAGE (MAXSIZE 32M) COMPRESS FOR ALL OPERATIONS,
  PARTITION ip2 COMPRESS FOR DIRECT_LOAD OPERATIONS
);
INSERT INTO idx_lpa VALUES (1, 'A');
SELECT id FROM idx_lpa WHERE name = 'A';
DROP TABLE idx_lpa;
```

下面的语句在复合分区表上创建带索引子分区的本地索引：

```sql
CREATE TABLE idx_lic13 (id INT, c1 INT, name VARCHAR2(20))
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2),
  PARTITION p2 VALUES LESS THAN (20)
    (SUBPARTITION sp3, SUBPARTITION sp4)
);
CREATE INDEX idx_lic13_name ON idx_lic13 (name) LOCAL (
  PARTITION ip1 (SUBPARTITION isp1, SUBPARTITION isp2),
  PARTITION ip2 (SUBPARTITION isp3, SUBPARTITION isp4)
);
INSERT INTO idx_lic13 VALUES (1, 1, 'A');
SELECT id FROM idx_lic13 WHERE name = 'A';
DROP TABLE idx_lic13;
```

下面的语句为本地索引子分区指定表空间：

```sql
CREATE TABLE idx_lsp13 (id INT, c1 INT, name VARCHAR2(20))
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
CREATE INDEX idx_lsp13_name ON idx_lsp13 (name) LOCAL (
  PARTITION ip1 (
    SUBPARTITION isp1 TABLESPACE USERS,
    SUBPARTITION isp2 TABLESPACE USERS
  )
);
INSERT INTO idx_lsp13 VALUES (1, 1, 'A');
SELECT id FROM idx_lsp13 WHERE name = 'A';
DROP TABLE idx_lsp13;
```

### NOLOGGING

创建 `NOLOGGING` 索引。详见 [日志子句](../common_ddl_clauses/ddl_logging_clause.md)。

`NOLOGGING` 减少创建索引时写入的重做日志。省略时按普通方式记录日志。`NOLOGGING` 索引在介质恢复时可能无法仅靠重做日志完整重建。需要完整记录日志时，省略该关键字。


下面的语句创建 `NOLOGGING` 索引，再插入和查询：

```sql
CREATE TABLE idx_nolog2 (id INT, name VARCHAR2(20));
CREATE INDEX idx_nolog2_name ON idx_nolog2 (name) NOLOGGING;
INSERT INTO idx_nolog2 VALUES (1, 'A');
SELECT id FROM idx_nolog2 WHERE name = 'A';
DROP TABLE idx_nolog2;
```

### PARALLEL

指定创建索引的并行度，取值 1 到 48。详见 [并行子句](../common_ddl_clauses/ddl_parallel_clause.md)。

并行度只影响创建过程，不改变索引的逻辑结果。协调节点模式下不能创建并行索引。省略时按默认并行方式执行。

```sql
CREATE TABLE idx_par2 (id INT);
CREATE INDEX idx_par2_id ON idx_par2 (id) PARALLEL 2;
DROP TABLE idx_par2;
```

### 与约束和重建的关系

主键和唯一约束在启用时会创建对应的唯一索引。删除这类约束时，对应索引通常一并删除。需要单独重建索引时，使用 [ALTER INDEX](alter_index.md) 的 `REBUILD` 子句。索引被标记为 `UNUSABLE` 后，需要重建才能继续使用。

收集索引统计信息见 [ANALYZE](analyze.md)。


下面的语句创建唯一约束后，对应唯一性由约束和索引共同维护：

```sql
CREATE TABLE idx_uk2 (id INT, CONSTRAINT uk_idx_uk2 UNIQUE (id));
INSERT INTO idx_uk2 VALUES (1);
SELECT id FROM idx_uk2;
DROP TABLE idx_uk2;
```

### 使用限制

- 同一模式中索引名必须唯一。省略 `IF NOT EXISTS` 时，同名索引会报错。
- 复合索引最多 16 列，最大长度 4052。同一列不能在同一个索引中重复出现。
- LOB、数组类型不能建普通索引。
- 函数索引表达式必须引用至少一个表列，不能仅由常量组成。
- 创建唯一索引时，表中已有数据不能违反唯一性。唯一索引中的 `NULL` 不参与重复判断。
- `LOCAL` 只能用于分区表。
- 写出 `LOCAL` 分区清单时，索引分区数必须与表分区数一致。
- 视图不能直接创建索引。

### 事务

`CREATE INDEX` 属于 DDL，成功后隐式提交当前事务。创建索引期间，依赖该表的写入可能等待索引创建完成。创建成功后，后续查询可以使用该索引。


下面的语句创建索引后立即查询，确认索引创建成功：

```sql
CREATE TABLE idx_tx2 (id INT, name VARCHAR2(20));
CREATE INDEX idx_tx2_name ON idx_tx2 (name);
INSERT INTO idx_tx2 VALUES (1, 'A');
SELECT id FROM idx_tx2 WHERE name = 'A';
DROP TABLE idx_tx2;
```

## 示例

### 创建普通索引、唯一索引、复合索引和函数索引

```sql
CREATE TABLE idx_emp (id INT, name VARCHAR2(20), dept_id INT);
CREATE INDEX idx_emp_name ON idx_emp (name);
CREATE UNIQUE INDEX idx_emp_id ON idx_emp (id);
CREATE INDEX idx_emp_dept_name ON idx_emp (dept_id, name);
CREATE INDEX idx_emp_upper_name ON idx_emp (UPPER(name));
CREATE INDEX idx_emp_id_desc ON idx_emp (id DESC);
DROP INDEX idx_emp_id_desc;
DROP INDEX idx_emp_upper_name;
DROP INDEX idx_emp_dept_name;
DROP INDEX idx_emp_id;
DROP INDEX idx_emp_name;
DROP TABLE idx_emp;
```

### 在分区表上创建索引

下面的语句分别创建覆盖全表的索引和本地分区索引：

```sql
CREATE TABLE idx_part (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEX idx_part_id ON idx_part (id);
CREATE INDEX idx_part_name ON idx_part (name) LOCAL;
DROP TABLE idx_part;
```

### 并行创建索引并指定 NOLOGGING

```sql
CREATE TABLE idx_par_ex (id INT, name VARCHAR2(20));
CREATE INDEX idx_par_ex_id ON idx_par_ex (id) PARALLEL 2;
CREATE INDEX idx_par_ex_name ON idx_par_ex (name) NOLOGGING;
DROP TABLE idx_par_ex;
```

### 索引已存在时不报错

```sql
CREATE TABLE idx_if (id INT);
CREATE INDEX idx_if_id ON idx_if (id);
CREATE INDEX IF NOT EXISTS idx_if_id ON idx_if (id);
DROP TABLE idx_if;
```

### 指定表空间和物理属性

```sql
CREATE TABLE idx_phy (id INT, name VARCHAR2(20));
CREATE INDEX idx_phy_id ON idx_phy (id) PCTFREE 10 INITRANS 2;
CREATE INDEX idx_phy_name ON idx_phy (name) TABLESPACE USERS;
DROP TABLE idx_phy;
```

### 创建索引后按索引列查询

```sql
CREATE TABLE idx_q (id INT, name VARCHAR2(20));
CREATE INDEX idx_q_name ON idx_q (name);
INSERT INTO idx_q VALUES (1, 'A');
INSERT INTO idx_q VALUES (2, 'B');
SELECT id FROM idx_q WHERE name = 'A';
EXPLAIN PLAN FOR SELECT id FROM idx_q WHERE name = 'A';
DROP TABLE idx_q;
```

是否实际选用该索引，取决于统计信息和优化器判断。查看计划见 [EXPLAIN PLAN](explain_plan.md)。

### 唯一索引拒绝重复键

```sql
CREATE TABLE idx_dup (id INT);
CREATE UNIQUE INDEX idx_dup_id ON idx_dup (id);
INSERT INTO idx_dup VALUES (1);
-- INSERT INTO idx_dup VALUES (1);
DROP TABLE idx_dup;
```

唯一索引中的非空键值不能重复。再次插入相同键值时失败。

### 按函数索引表达式查询

```sql
CREATE TABLE idx_fn (id INT, name VARCHAR2(20));
CREATE INDEX idx_fn_upper ON idx_fn (UPPER(name));
INSERT INTO idx_fn VALUES (1, 'a');
SELECT id FROM idx_fn WHERE UPPER(name) = 'A';
DROP TABLE idx_fn;
```

查询条件使用与函数索引相同的表达式时，优化器才可能使用该索引。

### 复合索引的前导列

```sql
CREATE TABLE idx_lead (dept_id INT, name VARCHAR2(20));
CREATE INDEX idx_lead_dn ON idx_lead (dept_id, name);
INSERT INTO idx_lead VALUES (10, 'A');
SELECT name FROM idx_lead WHERE dept_id = 10;
SELECT name FROM idx_lead WHERE name = 'A';
DROP TABLE idx_lead;
```

`WHERE dept_id = 10` 可以使用该复合索引的前导列。只写 `WHERE name = 'A'` 时，通常不能按该复合索引的前导列定位。

### 升序和降序索引

省略排序方向或写出 `ASC` 时，索引按升序组织。`DESC` 指定索引按降序组织。

```sql
CREATE TABLE idx_asc (id INT, name VARCHAR2(20));
CREATE INDEX idx_asc_id ON idx_asc (id ASC);
INSERT INTO idx_asc VALUES (1, 'A');
INSERT INTO idx_asc VALUES (2, 'B');
SELECT name FROM idx_asc ORDER BY id ASC;
DROP TABLE idx_asc;
```

```sql
CREATE TABLE idx_desc (id INT, name VARCHAR2(20));
CREATE INDEX idx_desc_id ON idx_desc (id DESC);
INSERT INTO idx_desc VALUES (1, 'A');
INSERT INTO idx_desc VALUES (2, 'B');
SELECT name FROM idx_desc ORDER BY id DESC;
DROP TABLE idx_desc;
```

`DESC` 指定索引按降序组织。查询按相同方向排序时，优化器更容易使用该索引。

### 使用限制

- 同一模式中索引名必须唯一。
- 复合索引最多 16 列。
- LOB、数组类型不能建普通索引。
- 创建唯一索引时，表中已有数据不能违反唯一性。
- 函数索引表达式必须引用表列。

同一模式中索引名必须唯一。复合索引最多 16 列。LOB、数组类型不能建普通索引。

### 在空表和已有数据的表上创建索引

索引可以在空表上创建，也可以在已有数据的表上创建。创建唯一索引前，表中已有数据不能违反唯一性。

```sql
CREATE TABLE idx_exist (id INT, name VARCHAR2(20));
INSERT INTO idx_exist VALUES (1, 'A');
INSERT INTO idx_exist VALUES (2, 'B');
CREATE INDEX idx_exist_name ON idx_exist (name);
CREATE UNIQUE INDEX idx_exist_id ON idx_exist (id);
SELECT id FROM idx_exist WHERE name = 'A';
DROP TABLE idx_exist;
```

普通索引创建后，查询仍按普通方式返回结果。唯一索引创建后，后续写入继续受唯一性限制。

### 临时表上创建索引

临时表可以创建索引。下面的语句创建全局临时表和普通索引：

```sql
CREATE GLOBAL TEMPORARY TABLE idx_gtt (id INT, name VARCHAR2(20)) ON COMMIT PRESERVE ROWS;
CREATE INDEX idx_gtt_name ON idx_gtt (name);
INSERT INTO idx_gtt VALUES (1, 'A');
SELECT id FROM idx_gtt WHERE name = 'A';
DROP TABLE idx_gtt;
```

临时表上的索引只服务当前会话中的临时数据。会话结束后，临时数据和对应索引访问都不再保留给该会话。

### 创建降序索引后按该列排序查询

```sql
CREATE TABLE idx_desc4 (id INT, salary NUMBER);
CREATE INDEX idx_desc4_sal ON idx_desc4 (salary DESC);
INSERT INTO idx_desc4 VALUES (1, 1000);
INSERT INTO idx_desc4 VALUES (2, 2000);
SELECT id, salary FROM idx_desc4 ORDER BY salary DESC;
DROP TABLE idx_desc4;
```

### 同时创建复合索引和降序索引

```sql
CREATE TABLE idx_comp4 (dept_id INT, name VARCHAR2(20), salary NUMBER);
CREATE INDEX idx_comp4_dn ON idx_comp4 (dept_id, name);
CREATE INDEX idx_comp4_sal ON idx_comp4 (salary DESC);
INSERT INTO idx_comp4 VALUES (10, 'A', 1000);
SELECT name FROM idx_comp4 WHERE dept_id = 10;
DROP TABLE idx_comp4;
```

复合索引按列的书写顺序组织。降序索引按降序组织键值。

### 创建复合唯一索引

```sql
CREATE TABLE idx_uq6 (dept_id INT, name VARCHAR2(20));
CREATE UNIQUE INDEX idx_uq6_dn ON idx_uq6 (dept_id, name);
INSERT INTO idx_uq6 VALUES (10, 'A');
INSERT INTO idx_uq6 VALUES (10, 'B');
SELECT dept_id, name FROM idx_uq6 ORDER BY name;
DROP TABLE idx_uq6;
```

复合唯一索引要求列组合不重复。单列可以重复。

### 按 LOWER 表达式创建函数索引

```sql
CREATE TABLE idx_lo6 (id INT, name VARCHAR2(20));
CREATE INDEX idx_lo6_name ON idx_lo6 (LOWER(name));
INSERT INTO idx_lo6 VALUES (1, 'A');
SELECT id FROM idx_lo6 WHERE LOWER(name) = 'a';
DROP TABLE idx_lo6;
```

### CRMODE

指定索引的一致性读模式。`ROW` 按行构造一致性读，`PAGE` 按页构造一致性读。

```sql
CREATE TABLE idx_cr7 (id INT);
CREATE INDEX idx_cr7_id ON idx_cr7 (id) CRMODE ROW;
DROP TABLE idx_cr7;
```

### REVERSE

创建反向键索引。反向键索引按键值的反向字节组织。

```sql
CREATE TABLE idx_rv7 (id INT);
CREATE INDEX idx_rv7_id ON idx_rv7 (id) REVERSE;
INSERT INTO idx_rv7 VALUES (1);
SELECT id FROM idx_rv7 WHERE id = 1;
SELECT INDEX_NAME, IS_REVERSED FROM MY_INDEXES WHERE INDEX_NAME = 'IDX_RV7_ID';
DROP TABLE idx_rv7;
```

### 同时指定唯一、页模式和反向键

```sql
CREATE TABLE idx_pr8 (id INT);
CREATE UNIQUE INDEX idx_pr8_id ON idx_pr8 (id) CRMODE PAGE REVERSE;
INSERT INTO idx_pr8 VALUES (1);
SELECT id FROM idx_pr8 WHERE id = 1;
SELECT INDEX_NAME, IS_REVERSED, IS_UNIQUE FROM MY_INDEXES WHERE INDEX_NAME = 'IDX_PR8_ID';
DROP TABLE idx_pr8;
```

### 索引已存在时按 IF NOT EXISTS 跳过

```sql
CREATE TABLE idx_if9 (id INT);
CREATE INDEX idx_if9_id ON idx_if9 (id);
CREATE INDEX IF NOT EXISTS idx_if9_id ON idx_if9 (id);
DROP TABLE idx_if9;
```

### 在分区表上创建本地索引后查询

```sql
CREATE TABLE idx_loc10 (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEX idx_loc10_name ON idx_loc10 (name) LOCAL;
INSERT INTO idx_loc10 VALUES (1, 'A');
SELECT id FROM idx_loc10 WHERE name = 'A';
DROP TABLE idx_loc10;
```
