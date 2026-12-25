# ALTER TABLE

## 用途

使用 `ALTER TABLE` 修改已有表的定义。可以增加、修改或删除列，增加、删除、重命名、启用或禁用约束，重命名列或表，维护分区、子分区和间隔分区，增加或删除逻辑日志，以及修改物理属性、存储属性和触发器状态。

`ALTER TABLE` 一次执行一类修改。需要同时改列、改约束和改分区时，应分成多条语句。

修改成功后，表定义立即按新定义生效。已有数据是否需要重写，取决于具体子句。增加带默认值的列会为已有行填入默认值。修改 `PCTFREE` 不会立刻重写全部已有数据块。

## 前提条件

- 修改自己的表，需要相应对象权限。
- 修改其他用户的表，需要 `ALTER ANY TABLE`。
- 非特权用户不能修改 `SYS` 对象。
- 增加唯一约束或主键，或启用这类约束时，需要具备创建索引的权限。
- 分区维护要求目标表已经是分区表。拆分分区还要求该表是范围分区表。合并分区要求该表是哈希分区表。清空子分区、增加子分区、合并子分区和拆分子分区要求该表是复合分区表。拆分子分区还要求子分区方式是范围。合并子分区还要求子分区方式是哈希。
- 打开表的 `NOLOGGING` 属性时，表必须为空。
- 外部表不能使用 `ALTER TABLE`。

## 语法

```
alter_table ::=
  ALTER TABLE [schema_name.]table_name
    [ ( partition_name ) ]
    { column_clauses
    | constraint_clauses
    | rename_clauses
    | partition_clauses
    | physical_clauses
    | trigger_clauses
    | shrink_clause
    | appendonly_clause
    | interval_clause
    | auto_increment_clause
    | logical_log_clause }

column_clauses ::=
  ADD [COLUMN] column_name datatype [DEFAULT expr] [NOT NULL]
    [COMMENT 'comment_str'] [CHARACTER SET charset_name] [COLLATE collation_name]
  | ADD ( column_name datatype [DEFAULT expr] [NOT NULL]
      [COMMENT 'comment_str'] [CHARACTER SET charset_name] [COLLATE collation_name] [, ...] )
  | MODIFY column_name [datatype] [DEFAULT expr] [NULL | NOT NULL]
      [COMMENT 'comment_str'] [CHARACTER SET charset_name] [COLLATE collation_name]
  | MODIFY ( column_name [datatype] [DEFAULT expr] [NULL | NOT NULL]
      [COMMENT 'comment_str'] [CHARACTER SET charset_name] [COLLATE collation_name] [, ...] )
  | DROP [COLUMN] column_name
  | MODIFY LOB (column_name) (SHRINK SPACE)

constraint_clauses ::=
  ADD [CONSTRAINT constraint_name]
    { PRIMARY KEY (column [, ...]) [constraint_index_clause]
    | UNIQUE (column [, ...]) [constraint_index_clause]
    | CHECK (condition)
    | FOREIGN KEY (column [, ...]) REFERENCES parent_table [(column [, ...])]
        [ON DELETE { CASCADE | SET NULL }] }
  | DROP CONSTRAINT [IF EXISTS] constraint_name
  | RENAME CONSTRAINT constraint_name TO new_constraint_name
  | { ENABLE | DISABLE } [VALIDATE | NOVALIDATE] CONSTRAINT constraint_name

rename_clauses ::=
  RENAME COLUMN old_name TO new_name
  | RENAME TO new_table_name

partition_clauses ::=
  ADD PARTITION partition_name [VALUES LESS THAN ({value | MAXVALUE} [, ...]) | VALUES ({value | (value [, ...])} [, ...])]
    [( subpartition_def [, ...] )]
  | DROP PARTITION [IF EXISTS] partition_name
  | DROP SUBPARTITION [IF EXISTS] subpartition_name
  | TRUNCATE PARTITION partition_name [{ DROP | REUSE } STORAGE | PURGE]
  | TRUNCATE SUBPARTITION subpartition_name [{ DROP | REUSE } STORAGE | PURGE]
  | SPLIT PARTITION partition_name AT (value [, ...]) INTO
      ( PARTITION new_partition_1, PARTITION new_partition_2 )
  | SPLIT SUBPARTITION subpartition_name AT (value [, ...]) INTO
      ( SUBPARTITION new_subpartition_1, SUBPARTITION new_subpartition_2 )
  | COALESCE PARTITION
  | MODIFY PARTITION partition_name
      { ADD SUBPARTITION subpartition_def
      | COALESCE SUBPARTITION
      | INITRANS integer
      | storage_clause }

subpartition_def ::=
  SUBPARTITION subpartition_name
    [ VALUES LESS THAN ({value | MAXVALUE} [, ...])
    | VALUES ({value | (value [, ...])} [, ...] | DEFAULT) ]

physical_clauses ::=
  PCTFREE integer
  | INITRANS integer
  | storage_clause
  | { ENABLE | DISABLE } NOLOGGING
  | { ENABLE | DISABLE } PARTITION partition_name NOLOGGING
  | { ENABLE | DISABLE } SUBPARTITION subpartition_name NOLOGGING

trigger_clauses ::=
  { ENABLE | DISABLE } ALL TRIGGERS

shrink_clause ::=
  SHRINK SPACE [COMPACT] [PERCENT integer] [TIMEOUT integer]

appendonly_clause ::=
  APPENDONLY { ON | OFF }

interval_clause ::=
  SET INTERVAL ( [interval_expr] )

auto_increment_clause ::=
  AUTO_INCREMENT [=] integer

logical_log_clause ::=
  ADD LOGICAL LOG ( PRIMARY KEY | UNIQUE index_name )
  | DROP LOGICAL LOG

partition_logical_log_clause ::=
  ( partition_name ) ADD LOGICAL LOG ( PRIMARY KEY | UNIQUE index_name )
```

`storage_clause` 见 [存储子句](../common_ddl_clauses/ddl_storage_clause.md)。约束写法见 [约束子句](../common_ddl_clauses/ddl_constraint.md)。建表时的列定义、分区和外部表写法见 [CREATE TABLE](create_table.md)。

一次语句只选择一类修改。列修改、约束修改、重命名、分区维护、物理属性、触发器、收缩、追加写、间隔分区和自增起始值分别对应不同子句。

## 语义

### schema_name.table_name

指定要修改的表。省略 `schema_name` 时，修改当前用户模式中的表。表必须已经存在。外部表不能使用 `ALTER TABLE`。

修改其他用户的表时，需要 `ALTER ANY TABLE`。表名按对象命名规则解析。加双引号的表名按原样匹配。目标表不存在时，语句报错。

一次 `ALTER TABLE` 只修改一张表。需要修改多张表时，分别执行语句。修改成功后，后续语句按新的表定义执行。


下面的语句修改当前模式中的表，并查询修改后的结果：

```sql
CREATE TABLE alt_name2 (id INT, name VARCHAR2(20));
INSERT INTO alt_name2 VALUES (1, 'A');
ALTER TABLE alt_name2 ADD (dept_id INT);
SELECT id, name, dept_id FROM alt_name2;
DROP TABLE alt_name2;
```

### ADD column

增加一列或多列。新列对已有行填入默认值；没有默认值时填入 `NULL`。

- 如果新列声明了 `NOT NULL`，必须同时给出默认值，或者表当前为空。
- 新增列时，不能同时以内联方式声明唯一、主键或外键约束。需要这些约束时，先改列，再用 `ADD CONSTRAINT`。
- 新列名在同一张表中必须唯一。
- 如果已有视图用 `SELECT *` 读取该表，新增列不会自动出现在该视图中。需要重建视图后才能看到新列。

一次可以增加多列，列定义写在同一对括号中。只增加一列时，括号和 `COLUMN` 都可以省略。

新增列的数据类型规则与建表时相同。字符列必须给出长度。默认值长度不能超过列定义。新增列后，后续插入可以显式写出该列，也可以在省略该列时使用默认值或空值。新增列时还可以写出 `COMMENT`、`CHARACTER SET` 和 `COLLATE`。排序规则名可以写成标识符或字符串。列注释可通过 `MY_COL_COMMENTS` 查询。


下面的语句一次增加两列，已有行的新列先填入默认值或空值：

```sql
CREATE TABLE alt_add4 (id INT, name VARCHAR2(20));
INSERT INTO alt_add4 VALUES (1, 'A');
ALTER TABLE alt_add4 ADD (dept_id INT DEFAULT 10, status VARCHAR2(10));
SELECT id, name, dept_id, status FROM alt_add4;
DROP TABLE alt_add4;
```

下面的语句省略括号，只增加一列：

```sql
CREATE TABLE alt_addp (id INT);
ALTER TABLE alt_addp ADD name VARCHAR2(20);
INSERT INTO alt_addp VALUES (1, 'A');
SELECT id, name FROM alt_addp;
DROP TABLE alt_addp;
```

下面的语句写出 `COLUMN` 后增加一列：

```sql
CREATE TABLE alt_addc (id INT);
ALTER TABLE alt_addc ADD COLUMN dept_id INT DEFAULT 1 NOT NULL;
DROP TABLE alt_addc;
```

下面的语句增加列时写出注释和排序规则：

```sql
CREATE TABLE alt_addcc (id INT);
ALTER TABLE alt_addcc ADD COLUMN name VARCHAR2(20) COMMENT 'n' COLLATE UTF8_BIN;
ALTER TABLE alt_addcc ADD COLUMN title VARCHAR2(20) CHARACTER SET 'UTF8';
SELECT COLUMN_NAME, COMMENTS FROM MY_COL_COMMENTS WHERE TABLE_NAME = 'ALT_ADDCC' AND COLUMN_NAME = 'NAME';
DROP TABLE alt_addcc;
```

### MODIFY column

修改列类型、长度、默认值、空值约束、注释或排序规则。

- 修改列类型时，现有数据必须能转换成新类型。
- 可以增大 `CHAR` 或 `VARCHAR2` 长度，也可以扩展数值精度。缩小长度或精度时，现有数据必须仍能放入新定义。
- 把列改为 `NOT NULL` 时，现有行该列都不能为空。改为 `NULL` 时，允许后续写入空值。
- `DEFAULT expr` 修改后续插入使用的默认值，不改写已有行。
- `COMMENT` 修改列注释。列注释可通过 `MY_COL_COMMENTS` 查询。
- `CHARACTER SET` 修改字符列的字符集。写出 `CHARACTER SET` 时需要同时写出数据类型。字符集名可以写成标识符或字符串。
- `COLLATE` 修改字符列的排序规则。排序规则名可以写成标识符或字符串。只改排序规则时，可以省略数据类型。
- 修改列时，不能同时以内联方式声明唯一、主键或外键约束。

一次可以修改多列，列定义写在同一对括号中。只修改一列时，括号可以省略。

修改默认值后，已有行保持原值。后续插入省略该列时，使用新的默认值。把列改为 `NULL` 后，已有非空值保持不变，后续写入可以插入空值。缩小列长度前，先确认现有数据都能放入新长度。


下面的语句增大字符列长度，并修改默认值：

```sql
CREATE TABLE alt_mod4 (id INT, name VARCHAR2(10) DEFAULT 'N');
INSERT INTO alt_mod4 VALUES (1, 'A');
ALTER TABLE alt_mod4 MODIFY (name VARCHAR2(20) DEFAULT 'NEW');
INSERT INTO alt_mod4 (id) VALUES (2);
SELECT id, name FROM alt_mod4 ORDER BY id;
DROP TABLE alt_mod4;
```

下面的语句省略括号，只修改一列：

```sql
CREATE TABLE alt_modp (id INT, name VARCHAR2(10));
INSERT INTO alt_modp VALUES (1, 'A');
ALTER TABLE alt_modp MODIFY name VARCHAR2(20);
SELECT name FROM alt_modp;
DROP TABLE alt_modp;
```

下面的语句修改列注释和排序规则：

```sql
CREATE TABLE alt_modc3 (id INT, name VARCHAR2(20));
ALTER TABLE alt_modc3 MODIFY name VARCHAR2(30) COMMENT 'full name';
SELECT COLUMN_NAME, COMMENTS FROM MY_COL_COMMENTS WHERE TABLE_NAME = 'ALT_MODC3' AND COLUMN_NAME = 'NAME';
ALTER TABLE alt_modc3 MODIFY name VARCHAR2(30) COLLATE UTF8_GENERAL_CI;
ALTER TABLE alt_modc3 MODIFY name COLLATE UTF8_BIN;
ALTER TABLE alt_modc3 MODIFY name VARCHAR2(30) CHARACTER SET UTF8;
ALTER TABLE alt_modc3 MODIFY name VARCHAR2(30) CHARACTER SET 'UTF8' COLLATE 'UTF8_GENERAL_CI';
DROP TABLE alt_modc3;
```

### DROP COLUMN

删除列。删除后，该列数据不再可见。

- 如果该列被约束或索引引用，需要先处理这些依赖对象。
- 删除列后，引用该列的视图、触发器和过程可能失效。
- 一张表至少应保留一列。

删除列不会自动改写依赖该列的视图定义。删除前，先检查引用该列的视图、索引、约束、触发器和过程。删除后，该列不再出现在 `SELECT *` 的结果中。


下面的语句删除一列，再按剩余列查询：

```sql
CREATE TABLE alt_dc3 (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO alt_dc3 VALUES (1, 'A', 10);
ALTER TABLE alt_dc3 DROP COLUMN dept_id;
SELECT id, name FROM alt_dc3;
DROP TABLE alt_dc3;
```


`COLUMN` 可以省略。下面的语句省略 `COLUMN` 删除一列：

```sql
CREATE TABLE alt_dc5 (id INT, name VARCHAR2(20), memo VARCHAR2(20));
INSERT INTO alt_dc5 VALUES (1, 'A', 'x');
ALTER TABLE alt_dc5 DROP memo;
SELECT id, name FROM alt_dc5;
DROP TABLE alt_dc5;
```

### ADD CONSTRAINT

增加表级约束。

- `PRIMARY KEY`：指定一列或多列作为主键。一张表只能有一个主键。
- `UNIQUE`：指定一列或多列必须唯一。
- `CHECK`：行必须满足条件。
- `FOREIGN KEY`：引用父表的主键或唯一键。`ON DELETE CASCADE` 在删除父行时删除子行。`ON DELETE SET NULL` 把子表外键列置空。省略 `ON DELETE` 时，如果仍有子行引用父行，删除父行失败。

增加约束时，已有行必须满足该约束，否则语句失败。增加唯一约束或主键时，数据库会创建相应索引。也可以用 `USING INDEX` 指定索引属性、复用已有唯一索引，或写成 `USING INDEX (CREATE [UNIQUE] INDEX ...)`。约束名在同一张表中必须唯一。省略 `CONSTRAINT constraint_name` 时，数据库生成约束名。索引属性写法见 [约束子句](../common_ddl_clauses/ddl_constraint.md)。

增加主键前，已有行的主键列都不能为空，也不能重复。增加外键前，子表已有值必须能在父表中找到对应键值，或者外键列为空。增加检查约束前，已有行必须满足检查条件，或者检查条件为未知。


下面的语句为已有表增加检查约束，再插入合法行：

```sql
CREATE TABLE alt_ack4 (id INT, salary NUMBER);
INSERT INTO alt_ack4 VALUES (1, 1000);
ALTER TABLE alt_ack4 ADD CONSTRAINT ck_alt_ack4 CHECK (salary >= 0);
INSERT INTO alt_ack4 VALUES (2, 2000);
SELECT id, salary FROM alt_ack4 ORDER BY id;
DROP TABLE alt_ack4;
```

下面的语句省略约束名，为已有表增加主键、唯一约束和检查约束：

```sql
CREATE TABLE alt_pkp (id INT, name VARCHAR2(20));
INSERT INTO alt_pkp VALUES (1, 'A');
ALTER TABLE alt_pkp ADD PRIMARY KEY (id);
ALTER TABLE alt_pkp ADD UNIQUE (name);
ALTER TABLE alt_pkp ADD CHECK (id > 0);
SELECT id, name FROM alt_pkp;
DROP TABLE alt_pkp;
```

下面的语句省略约束名，为已有表增加外键：

```sql
CREATE TABLE alt_fkp_p (id INT PRIMARY KEY);
CREATE TABLE alt_fkp_c (id INT, pid INT);
INSERT INTO alt_fkp_p VALUES (1);
ALTER TABLE alt_fkp_c ADD FOREIGN KEY (pid) REFERENCES alt_fkp_p (id);
INSERT INTO alt_fkp_c VALUES (1, 1);
SELECT id, pid FROM alt_fkp_c;
DROP TABLE alt_fkp_c;
DROP TABLE alt_fkp_p;
```

下面的语句增加外键时写出 `ON DELETE CASCADE`。删除父行后，引用该父行的子行一并删除：

```sql
CREATE TABLE alt_fkc_p (id INT PRIMARY KEY);
CREATE TABLE alt_fkc_c (id INT, pid INT);
ALTER TABLE alt_fkc_c ADD FOREIGN KEY (pid) REFERENCES alt_fkc_p (id) ON DELETE CASCADE;
INSERT INTO alt_fkc_p VALUES (1);
INSERT INTO alt_fkc_c VALUES (1, 1);
DELETE FROM alt_fkc_p WHERE id = 1;
SELECT COUNT(*) FROM alt_fkc_c;
DROP TABLE alt_fkc_c;
DROP TABLE alt_fkc_p;
```

下面的语句增加外键时写出 `ON DELETE SET NULL`。删除父行后，子表外键列变为空：

```sql
CREATE TABLE alt_fks_p (id INT PRIMARY KEY);
CREATE TABLE alt_fks_c (id INT, pid INT);
ALTER TABLE alt_fks_c ADD CONSTRAINT fk_alt_fks FOREIGN KEY (pid) REFERENCES alt_fks_p (id) ON DELETE SET NULL;
INSERT INTO alt_fks_p VALUES (1);
INSERT INTO alt_fks_c VALUES (1, 1);
DELETE FROM alt_fks_p WHERE id = 1;
SELECT id, pid FROM alt_fks_c;
DROP TABLE alt_fks_c;
DROP TABLE alt_fks_p;
```

### DROP CONSTRAINT

按约束名删除约束。删除后，数据库不再检查该约束。

删除主键或唯一约束时，对应索引是否一并删除，取决于该索引是否只为该约束创建。如果仍有外键引用该主键或唯一键，删除失败。需要先删除或调整这些外键。

约束名必须已经存在。删除检查约束或外键后，后续写入不再受该约束限制。删除约束不会删除表数据。删除主键或唯一约束前，先确认没有外键仍引用这些键。


下面的语句删除检查约束后，原先会被拒绝的行可以写入：

```sql
CREATE TABLE alt_dck3 (id INT, CONSTRAINT ck_alt_dck3 CHECK (id > 0));
ALTER TABLE alt_dck3 DROP CONSTRAINT ck_alt_dck3;
INSERT INTO alt_dck3 VALUES (-1);
SELECT id FROM alt_dck3;
DROP TABLE alt_dck3;
```


`IF EXISTS` 在约束不存在时不报错。下面的语句删除已有约束，再对不存在的约束执行 `IF EXISTS`：

```sql
CREATE TABLE alt_if5 (id INT, CONSTRAINT ck_alt_if5 CHECK (id > 0));
ALTER TABLE alt_if5 DROP CONSTRAINT IF EXISTS ck_alt_if5;
ALTER TABLE alt_if5 DROP CONSTRAINT IF EXISTS ck_missing;
DROP TABLE alt_if5;
```

### RENAME CONSTRAINT

把已有约束重命名为新名称。新名称在同一张表中必须唯一。依赖该约束的对象继续有效。

重命名约束不改变约束类型、约束列和启用状态。新名称必须符合对象命名规则。重命名后，后续 `ENABLE`、`DISABLE` 和 `DROP CONSTRAINT` 使用新名称。

原约束名不再可用。重命名不会重新检查已有行，也不会重建对应索引。


下面的语句重命名检查约束，再按新名称删除该约束：

```sql
CREATE TABLE alt_rnc2 (id INT, CONSTRAINT ck_alt_rnc2 CHECK (id > 0));
ALTER TABLE alt_rnc2 RENAME CONSTRAINT ck_alt_rnc2 TO ck_alt_rnc2b;
ALTER TABLE alt_rnc2 DROP CONSTRAINT ck_alt_rnc2b;
DROP TABLE alt_rnc2;
```

### ENABLE / DISABLE CONSTRAINT

启用或禁用已有约束。

- `DISABLE CONSTRAINT`：停止检查该约束。禁用后，后续写入可以违反该约束。
- `ENABLE CONSTRAINT`：重新启用约束。默认同时检查已有行。已有行不满足约束时，启用失败。
- `ENABLE VALIDATE CONSTRAINT`：启用约束并检查已有行。
- `ENABLE NOVALIDATE CONSTRAINT`：启用约束，但不检查已有行。之后的写入仍受该约束限制。
- `DISABLE VALIDATE CONSTRAINT`：禁用约束并检查已有行。已有行不满足约束时，语句失败。
- `DISABLE NOVALIDATE CONSTRAINT`：禁用约束，不检查已有行。之后的写入不再受该约束限制。

省略 `VALIDATE` 或 `NOVALIDATE` 时，`ENABLE` 按 `VALIDATE` 处理，`DISABLE` 按 `NOVALIDATE` 处理。

禁用检查约束后，可以插入原先会被拒绝的行。再用 `ENABLE CONSTRAINT` 启用时，如果这些行仍在表中，启用失败。此时可以先改正数据，或使用 `ENABLE NOVALIDATE CONSTRAINT`。

`ENABLE NOVALIDATE` 适合先恢复后续写入检查，再逐步改正历史数据。改正完成后，再用 `ENABLE VALIDATE` 检查全部已有行。禁用主键或唯一约束后，对应唯一性检查停止；重新启用时，已有行必须重新满足唯一性。


下面的语句禁用检查约束后写入原先会被拒绝的行，再改正数据并启用约束：

```sql
CREATE TABLE alt_en4 (id INT);
ALTER TABLE alt_en4 ADD CONSTRAINT ck_alt_en4 CHECK (id > 0);
ALTER TABLE alt_en4 DISABLE CONSTRAINT ck_alt_en4;
INSERT INTO alt_en4 VALUES (-1);
UPDATE alt_en4 SET id = 1 WHERE id = -1;
ALTER TABLE alt_en4 ENABLE VALIDATE CONSTRAINT ck_alt_en4;
SELECT id FROM alt_en4;
DROP TABLE alt_en4;
```

### RENAME COLUMN

把 `old_name` 重命名为 `new_name`。新列名在同一张表中必须唯一。依赖旧列名的视图、触发器和过程需要一并检查。重命名列不会自动改写这些依赖对象中的旧列名。

重命名列不改变列类型、默认值和约束。重命名后，后续 SQL 使用新列名。旧列名不再可用。如果已有索引建立在该列上，索引继续有效，但后续维护语句应使用新列名。

重命名前，先确认没有必须继续使用旧列名的外部脚本。重命名后，`SELECT *` 按新列名返回结果。


下面的语句重命名列，再按新列名查询：

```sql
CREATE TABLE alt_rncol2 (id INT, name VARCHAR2(20));
INSERT INTO alt_rncol2 VALUES (1, 'A');
ALTER TABLE alt_rncol2 RENAME COLUMN name TO emp_name;
SELECT id, emp_name FROM alt_rncol2;
DROP TABLE alt_rncol2;
```

### RENAME TO

重命名表。重命名表后，原表名不再可用。依赖该表的视图、同义词和权限需要一并检查。新表名在同一模式中不能与已有表或视图同名。

重命名表不改变列定义、约束、索引和分区。表上的索引和触发器继续属于重命名后的表。依赖旧表名的视图和同义词需要重建或改写。

重命名后，后续 DML 和查询使用新表名。原表名上的对象权限随表一起保留，但引用旧表名的语句会失败。


下面的语句重命名表，再按新表名查询：

```sql
CREATE TABLE alt_rnt2 (id INT);
INSERT INTO alt_rnt2 VALUES (1);
ALTER TABLE alt_rnt2 RENAME TO alt_rnt2b;
SELECT id FROM alt_rnt2b;
DROP TABLE alt_rnt2b;
```

### ADD PARTITION

为分区表增加分区。分区名在同一张表中必须唯一。

- 范围分区表使用 `VALUES LESS THAN (...)`，新分区的上界必须大于已有分区上界。多列范围分区按列顺序写出同等数量的上界。如果当前最大上界已经是 `MAXVALUE`，不能再追加范围分区。
- 列表分区表使用 `VALUES (...)`。多列列表分区的每个列表值写成元组。新值不能与已有分区中的值重复。
- 哈希分区表给出新分区名。
- 复合分区表增加分区时，新分区默认继承表级子分区定义。范围子分区和列表子分区也可以在新分区后显式写出子分区清单。哈希子分区也可以显式写出子分区名。

增加分区后，本地索引会同步增加对应分区。

增加分区后，新插入且落入新分区范围或值列表的行进入新分区。范围分区追加前，先确认当前最大上界不是 `MAXVALUE`。列表分区追加前，先确认新值尚未出现在已有分区中。


下面的语句为范围分区表增加分区，再插入落入新分区的行：

```sql
CREATE TABLE alt_ap4 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
ALTER TABLE alt_ap4 ADD PARTITION p3 VALUES LESS THAN (30);
INSERT INTO alt_ap4 VALUES (25);
SELECT id FROM alt_ap4 PARTITION (p3);
DROP TABLE alt_ap4;
```

列表分区表增加分区时写出 `VALUES (value [, ...])`。哈希分区表增加分区时只给出新分区名。

```sql
CREATE TABLE alt_lp5 (id INT, region VARCHAR2(10))
PARTITION BY LIST (region) (
  PARTITION p_east VALUES ('EAST'),
  PARTITION p_west VALUES ('WEST')
);
ALTER TABLE alt_lp5 ADD PARTITION p_north VALUES ('NORTH');
INSERT INTO alt_lp5 VALUES (1, 'NORTH');
SELECT id, region FROM alt_lp5 PARTITION (p_north);
DROP TABLE alt_lp5;
```

```sql
CREATE TABLE alt_hp5 (id INT)
PARTITION BY HASH (id) (
  PARTITION p1, PARTITION p2
);
ALTER TABLE alt_hp5 ADD PARTITION p3;
INSERT INTO alt_hp5 VALUES (1);
SELECT id FROM alt_hp5;
DROP TABLE alt_hp5;
```

复合分区表增加分区时，可以显式写出新分区下的子分区：

```sql
CREATE TABLE alt_ap11 (id INT, dt DATE)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-02-01'),
     SUBPARTITION sp2 VALUES LESS THAN (MAXVALUE))
);
ALTER TABLE alt_ap11 ADD PARTITION p2 VALUES LESS THAN (20)
  (SUBPARTITION sp3 VALUES LESS THAN (DATE '2020-02-01'),
   SUBPARTITION sp4 VALUES LESS THAN (MAXVALUE));
INSERT INTO alt_ap11 VALUES (12, DATE '2020-01-15');
SELECT id, dt FROM alt_ap11 SUBPARTITION (sp3);
DROP TABLE alt_ap11;
```

### DROP PARTITION

删除分区，同时删除该分区中的数据。至少应保留分区表仍可使用的分区定义。删除分区后，该分区上的本地索引分区一并删除。

删除分区属于分区维护，不能按普通 DML 回滚。删除前，先确认该分区中的数据不再需要。删除后，落入该分区原范围或值列表的新插入会失败，除非另有分区可以接收这些值。

删除分区不会删除整张表。其他分区中的数据保持不变。需要只清空分区数据并保留分区定义时，使用 `TRUNCATE PARTITION`。


下面的语句删除一个范围分区，再查询剩余分区中的行：

```sql
CREATE TABLE alt_dp2 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO alt_dp2 VALUES (1);
INSERT INTO alt_dp2 VALUES (12);
ALTER TABLE alt_dp2 DROP PARTITION p2;
SELECT id FROM alt_dp2;
DROP TABLE alt_dp2;
```


`IF EXISTS` 在分区不存在时不报错。下面的语句删除已有分区，再对不存在的分区执行 `IF EXISTS`：

```sql
CREATE TABLE alt_dp5 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
ALTER TABLE alt_dp5 DROP PARTITION IF EXISTS p2;
ALTER TABLE alt_dp5 DROP PARTITION IF EXISTS p_missing;
DROP TABLE alt_dp5;
```

### DROP SUBPARTITION

删除子分区，同时删除该子分区中的数据。范围子分区和列表子分区可以删除。哈希子分区使用 `COALESCE SUBPARTITION` 合并，不能直接删除。

`IF EXISTS` 在子分区不存在时不报错。

下面的语句删除一个范围子分区，再查询剩余行：

```sql
CREATE TABLE alt_dsp2 (id INT, dt DATE)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-02-01'),
     SUBPARTITION sp2 VALUES LESS THAN (DATE '2020-03-01'))
);
INSERT INTO alt_dsp2 VALUES (1, DATE '2020-01-15');
INSERT INTO alt_dsp2 VALUES (1, DATE '2020-02-15');
ALTER TABLE alt_dsp2 DROP SUBPARTITION sp2;
SELECT id, dt FROM alt_dsp2;
ALTER TABLE alt_dsp2 DROP SUBPARTITION IF EXISTS sp2;
DROP TABLE alt_dsp2;
```

下面的语句删除一个列表子分区，再查询剩余行：

```sql
CREATE TABLE alt_dsl2 (id INT, region VARCHAR2(10))
PARTITION BY RANGE (id)
SUBPARTITION BY LIST (region) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION lp1 VALUES ('EAST'),
     SUBPARTITION lp2 VALUES ('WEST'))
);
INSERT INTO alt_dsl2 VALUES (1, 'EAST');
INSERT INTO alt_dsl2 VALUES (1, 'WEST');
ALTER TABLE alt_dsl2 DROP SUBPARTITION lp2;
SELECT id, region FROM alt_dsl2;
DROP TABLE alt_dsl2;
```

### TRUNCATE PARTITION

清空分区中的数据，保留分区定义。该操作属于分区维护，不能按普通 DML 回滚。清空后，该分区仍可继续插入数据。复合分区表清空某个分区时，该分区下的全部子分区一并清空。

清空分区不会删除分区定义，也不会删除表。清空后，该分区的本地索引分区同步清空。需要删除整个分区定义时，使用 `DROP PARTITION`。

清空后，落入该分区范围或值列表的新行仍可插入。其他分区中的数据保持不变。


下面的语句清空一个分区，再向该分区重新插入：

```sql
CREATE TABLE alt_tp2 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO alt_tp2 VALUES (1);
INSERT INTO alt_tp2 VALUES (12);
ALTER TABLE alt_tp2 TRUNCATE PARTITION p1;
INSERT INTO alt_tp2 VALUES (2);
SELECT id FROM alt_tp2 ORDER BY id;
DROP TABLE alt_tp2;
```


`DROP STORAGE` 清空分区并释放该分区占用的空间。`REUSE STORAGE` 清空分区并保留已分配空间，供后续插入继续使用。

```sql
CREATE TABLE alt_tr5 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO alt_tr5 VALUES (1);
ALTER TABLE alt_tr5 TRUNCATE PARTITION p1 DROP STORAGE;
INSERT INTO alt_tr5 VALUES (2);
SELECT id FROM alt_tr5;
ALTER TABLE alt_tr5 TRUNCATE PARTITION p1 REUSE STORAGE;
DROP TABLE alt_tr5;
```

`PURGE` 清空分区，并按回收规则处理该分区占用的空间。

```sql
CREATE TABLE alt_tpp11 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO alt_tpp11 VALUES (1);
INSERT INTO alt_tpp11 VALUES (12);
ALTER TABLE alt_tpp11 TRUNCATE PARTITION p1 PURGE;
SELECT id FROM alt_tpp11;
DROP TABLE alt_tpp11;
```

### TRUNCATE SUBPARTITION

清空复合分区表中指定子分区的数据，保留子分区定义。该操作只影响写出的子分区，同一分区下的其他子分区保持不变。子分区名必须已经存在。清空后，该子分区仍可继续插入数据。

清空子分区只适用于复合分区表。普通分区表没有子分区，不能使用该子句。清空后，同一分区下其他子分区中的数据保持不变。

该操作属于分区维护，不能按普通 DML 回滚。需要清空整个分区时，使用 `TRUNCATE PARTITION`。


下面的语句清空一个子分区，再查询其余子分区中的行：

```sql
CREATE TABLE alt_tsp3 (id INT, c1 INT, name VARCHAR2(20))
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2),
  PARTITION p2 VALUES LESS THAN (20)
    (SUBPARTITION sp3, SUBPARTITION sp4)
);
INSERT INTO alt_tsp3 VALUES (1, 1, 'A');
INSERT INTO alt_tsp3 VALUES (3, 3, 'B');
ALTER TABLE alt_tsp3 TRUNCATE SUBPARTITION sp1;
SELECT id, name FROM alt_tsp3 ORDER BY id;
DROP TABLE alt_tsp3;
```


清空子分区时也可以写出 `DROP STORAGE` 或 `REUSE STORAGE`。

```sql
CREATE TABLE alt_ts6 (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
INSERT INTO alt_ts6 VALUES (1, 1);
ALTER TABLE alt_ts6 TRUNCATE SUBPARTITION sp1 DROP STORAGE;
DROP TABLE alt_ts6;
```

清空子分区时也可以写出 `PURGE`。

```sql
CREATE TABLE alt_tsp11 (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
INSERT INTO alt_tsp11 VALUES (1, 1);
INSERT INTO alt_tsp11 VALUES (3, 3);
ALTER TABLE alt_tsp11 TRUNCATE SUBPARTITION sp1 PURGE;
SELECT id, c1 FROM alt_tsp11;
DROP TABLE alt_tsp11;
```

### SPLIT PARTITION

拆分范围分区。`AT (value [, ...])` 给出拆分点。多列范围分区按列顺序写出同等数量的拆分点。拆分后得到两个新分区：前一个分区保存小于拆分点的行，后一个分区保存原分区中其余的行。

- 拆分点必须落在被拆分区的取值范围内。
- 两个新分区名在同一张表中必须唯一，并且不能与未拆分的已有分区重名。
- 列表分区表和哈希分区表不能使用该子句。
- 复合范围分区表也可以拆分分区。

拆分后，原分区名不再可用。原分区中的数据按拆分点重新分布到两个新分区。拆分点等于原分区上界，或不落在该分区范围内时，语句失败。


下面的语句拆分范围分区，再分别查询两个新分区：

```sql
CREATE TABLE alt_sp4 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (20),
  PARTITION p2 VALUES LESS THAN (40)
);
INSERT INTO alt_sp4 VALUES (5);
INSERT INTO alt_sp4 VALUES (15);
ALTER TABLE alt_sp4 SPLIT PARTITION p1 AT (10) INTO (PARTITION p1a, PARTITION p1b);
SELECT id FROM alt_sp4 PARTITION (p1a);
SELECT id FROM alt_sp4 PARTITION (p1b);
DROP TABLE alt_sp4;
```

### SPLIT SUBPARTITION

拆分范围子分区。`AT (value [, ...])` 给出拆分点。多列范围子分区按列顺序写出同等数量的拆分点。拆分后得到两个新子分区：前一个子分区保存小于拆分点的行，后一个子分区保存原子分区中其余的行。

- 该子句只适用于子分区方式为范围的复合分区表。
- 拆分点必须落在被拆子分区的取值范围内。
- 两个新子分区名在同一张表中必须唯一，并且不能与未拆分的已有子分区重名。

拆分后，原子分区名不再可用。原子分区中的数据按拆分点重新分布到两个新子分区。


下面的语句拆分范围子分区，再分别查询两个新子分区：

```sql
CREATE TABLE alt_ssp11 (id INT, dt DATE)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-02-01'),
     SUBPARTITION sp2 VALUES LESS THAN (DATE '2020-04-01'))
);
INSERT INTO alt_ssp11 VALUES (1, DATE '2020-02-10');
INSERT INTO alt_ssp11 VALUES (1, DATE '2020-03-10');
ALTER TABLE alt_ssp11 SPLIT SUBPARTITION sp2 AT (DATE '2020-03-01')
  INTO (SUBPARTITION sp2a, SUBPARTITION sp2b);
SELECT id, dt FROM alt_ssp11 SUBPARTITION (sp2a);
SELECT id, dt FROM alt_ssp11 SUBPARTITION (sp2b);
DROP TABLE alt_ssp11;
```

### COALESCE PARTITION

合并哈希分区，使分区数减少一个。范围分区表和列表分区表不能使用该子句。合并后，被合并分区中的数据重新分布到剩余分区。

合并前，哈希分区表至少应保留合并后仍可使用的分区。合并后，分区数量减少一个，原有数据仍然可以查询。需要增加哈希分区时，使用 `ADD PARTITION`。

合并不会删除表数据。合并后，后续插入仍按哈希规则分配到剩余分区。


下面的语句合并一个哈希分区，再查询全部行：

```sql
CREATE TABLE alt_cp3 (id INT, name VARCHAR2(20))
PARTITION BY HASH (id) (
  PARTITION p1, PARTITION p2, PARTITION p3
);
INSERT INTO alt_cp3 VALUES (1, 'A');
INSERT INTO alt_cp3 VALUES (2, 'B');
ALTER TABLE alt_cp3 COALESCE PARTITION;
SELECT id, name FROM alt_cp3 ORDER BY id;
DROP TABLE alt_cp3;
```

### MODIFY PARTITION

修改指定分区。复合分区表可以在该分区下增加或合并子分区。分区表也可以修改该分区的初始事务槽或存储参数。

- `ADD SUBPARTITION`：为指定分区增加一个子分区。哈希子分区写出子分区名。范围子分区写出 `VALUES LESS THAN`。列表子分区写出 `VALUES`。新子分区名在同一张表中必须唯一。列表子分区增加新值前，如果该分区已经有 `DEFAULT` 子分区，需要先确认新值不会与已有子分区冲突。
- `COALESCE SUBPARTITION`：合并该分区下的一个哈希子分区。范围子分区和列表子分区不能使用该子句。
- `INITRANS integer`：修改该分区的初始事务槽。
- `storage_clause`：修改该分区的存储参数。

增加子分区后，落入新子分区的行进入该子分区。合并子分区后，原有数据重新分布到该分区剩余的哈希子分区。


下面的语句为哈希子分区表增加子分区，再查询该表：

```sql
CREATE TABLE alt_asp11 (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
ALTER TABLE alt_asp11 MODIFY PARTITION p1 ADD SUBPARTITION sp3;
INSERT INTO alt_asp11 VALUES (1, 1);
SELECT COUNT(*) FROM alt_asp11;
DROP TABLE alt_asp11;
```

下面的语句为范围子分区表增加子分区，再按新子分区查询：

```sql
CREATE TABLE alt_asr11 (id INT, dt DATE)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-02-01'),
     SUBPARTITION sp2 VALUES LESS THAN (DATE '2020-03-01'))
);
ALTER TABLE alt_asr11 MODIFY PARTITION p1
  ADD SUBPARTITION sp3 VALUES LESS THAN (DATE '2020-04-01');
INSERT INTO alt_asr11 VALUES (1, DATE '2020-03-15');
SELECT id, dt FROM alt_asr11 SUBPARTITION (sp3);
DROP TABLE alt_asr11;
```

下面的语句为列表子分区表增加子分区，再按新子分区查询：

```sql
CREATE TABLE alt_asl11 (id INT, region VARCHAR2(10))
PARTITION BY RANGE (id)
SUBPARTITION BY LIST (region) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION lp1 VALUES ('EAST'))
);
ALTER TABLE alt_asl11 MODIFY PARTITION p1 ADD SUBPARTITION lp2 VALUES ('WEST');
INSERT INTO alt_asl11 VALUES (1, 'WEST');
SELECT id, region FROM alt_asl11 SUBPARTITION (lp2);
DROP TABLE alt_asl11;
```

下面的语句合并指定分区下的哈希子分区，再查询剩余行：

```sql
CREATE TABLE alt_csp11 (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2, SUBPARTITION sp3)
);
INSERT INTO alt_csp11 VALUES (1, 1);
ALTER TABLE alt_csp11 MODIFY PARTITION p1 COALESCE SUBPARTITION;
SELECT COUNT(*) FROM alt_csp11;
DROP TABLE alt_csp11;
```

下面的语句修改指定分区的初始事务槽和存储参数，再查询已有行：

```sql
CREATE TABLE alt_mpi11 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO alt_mpi11 VALUES (1);
ALTER TABLE alt_mpi11 MODIFY PARTITION p1 INITRANS 4;
ALTER TABLE alt_mpi11 MODIFY PARTITION p1 STORAGE (MAXSIZE 32M);
SELECT id FROM alt_mpi11;
DROP TABLE alt_mpi11;
```

### SET INTERVAL ()

关闭范围分区表的自动间隔分区。关闭后，插入超出当前最大上界的值会失败，不再自动增加分区。该子句只对已经定义间隔分区的表有效。

关闭间隔分区不会删除已经自动增加的分区。关闭后，已有分区中的数据保持不变。需要再次按间隔自动增加分区时，执行 `SET INTERVAL (interval_expr)`。

关闭前已经落入已有分区的行仍然可以查询。关闭后，需要接收更大分区键值时，先用 `ADD PARTITION` 增加分区。


下面的语句关闭间隔分区后，已有分区中的数据仍可查询：

```sql
CREATE TABLE alt_si3 (id INT, hire_date DATE)
PARTITION BY RANGE (hire_date)
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
  PARTITION p0 VALUES LESS THAN (DATE '2020-02-01')
);
INSERT INTO alt_si3 VALUES (1, DATE '2020-01-15');
ALTER TABLE alt_si3 SET INTERVAL ();
SELECT id, hire_date FROM alt_si3;
DROP TABLE alt_si3;
```


`SET INTERVAL ()` 关闭自动间隔分区。关闭后，可以用 `SET INTERVAL (interval_expr)` 重新打开。重新打开后，插入超出当前最大上界的值会再次按间隔自动增加分区。

```sql
CREATE TABLE alt_si6 (id INT, hire_date DATE)
PARTITION BY RANGE (hire_date)
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
  PARTITION p0 VALUES LESS THAN (DATE '2020-02-01')
);
ALTER TABLE alt_si6 SET INTERVAL ();
ALTER TABLE alt_si6 SET INTERVAL (NUMTOYMINTERVAL(1, 'MONTH'));
INSERT INTO alt_si6 VALUES (1, DATE '2020-04-15');
SELECT id, hire_date FROM alt_si6;
DROP TABLE alt_si6;
```

### PCTFREE / INITRANS

修改表的预留空间百分比或初始事务槽。取值范围见 [物理属性子句](../common_ddl_clauses/ddl_physical_attributes_clause.md)。修改后的属性影响后续写入，不会立刻重写全部已有数据块。

`PCTFREE` 取值 0 到 80。`INITRANS` 取值 1 到 255。修改这些属性不会改变表中的业务数据。需要同时修改最大大小时，使用 `storage_clause`。

修改后可以继续插入和查询。这些属性影响后续数据块组织，不改变列定义和约束。


下面的语句修改预留空间和初始事务槽，再插入和查询：

```sql
CREATE TABLE alt_phy2 (id INT, name VARCHAR2(20));
ALTER TABLE alt_phy2 PCTFREE 20;
ALTER TABLE alt_phy2 INITRANS 4;
INSERT INTO alt_phy2 VALUES (1, 'A');
SELECT name FROM alt_phy2 WHERE id = 1;
DROP TABLE alt_phy2;
```

### storage_clause

修改表的存储属性。`ALTER TABLE` 可以修改 `MAXSIZE`，不能修改 `INITIAL`。详见 [存储子句](../common_ddl_clauses/ddl_storage_clause.md)。

`MAXSIZE` 最小 1M。`UNLIMITED` 表示不设用户指定上限。修改最大大小不会改写已有数据。新的最大大小必须能容纳当前已经占用的空间。

修改存储属性后，仍可按普通方式插入和查询。需要修改预留空间或事务槽时，使用 `PCTFREE` 或 `INITRANS`。


下面的语句修改最大大小，再插入和查询：

```sql
CREATE TABLE alt_st2 (id INT) STORAGE (INITIAL 64K MAXSIZE 16M);
ALTER TABLE alt_st2 STORAGE (MAXSIZE 32M);
INSERT INTO alt_st2 VALUES (1);
SELECT id FROM alt_st2;
DROP TABLE alt_st2;
```


下面的语句把最大大小改为 `UNLIMITED`，再插入和查询：

```sql
CREATE TABLE alt_su4 (id INT) STORAGE (INITIAL 64K MAXSIZE 16M);
ALTER TABLE alt_su4 STORAGE (MAXSIZE UNLIMITED);
INSERT INTO alt_su4 VALUES (1);
SELECT id FROM alt_su4;
DROP TABLE alt_su4;
```

### ENABLE / DISABLE NOLOGGING

打开或关闭表的 `NOLOGGING` 属性。分区表还可以对指定分区打开或关闭该属性。`NOLOGGING` 的限制见 [日志子句](../common_ddl_clauses/ddl_logging_clause.md)。

打开表的 `NOLOGGING` 属性时，表必须为空。表中已有数据时，打开该属性会失败。关闭 `NOLOGGING` 后，表恢复按普通方式记录重做日志。分区级 `NOLOGGING` 只影响指定分区。

逻辑复制打开时，不能打开表、分区或子分区的 `NOLOGGING` 属性。逻辑复制状态可以从 `DV_DATABASE.LREP_MODE` 读取。表的追加写日志属性可以从 `MY_TABLES.NOLOGGING_INSERT` 读取。

该属性不改变表中已经保存的业务数据。打开前先确认表为空，并且逻辑复制已关闭。关闭后可以继续按普通方式写入。

```sql
SELECT LREP_MODE FROM DV_DATABASE;
CREATE TABLE alt_nl3 (id INT);
SELECT TABLE_NAME, NOLOGGING_INSERT FROM MY_TABLES WHERE TABLE_NAME = 'ALT_NL3';
DROP TABLE alt_nl3;
```

逻辑复制关闭且表为空时，可以打开再关闭 `NOLOGGING`：

```sql
-- ALTER TABLE alt_nl3 ENABLE NOLOGGING;
-- ALTER TABLE alt_nl3 DISABLE NOLOGGING;
-- ALTER TABLE alt_pn5 ENABLE PARTITION p1 NOLOGGING;
-- ALTER TABLE alt_pn5 DISABLE PARTITION p1 NOLOGGING;
-- ALTER TABLE alt_sn5 ENABLE SUBPARTITION sp1 NOLOGGING;
-- ALTER TABLE alt_sn5 DISABLE SUBPARTITION sp1 NOLOGGING;
```

### ENABLE / DISABLE ALL TRIGGERS

启用或禁用该表上的全部触发器。禁用后，该表上的触发器不再因 `INSERT`、`UPDATE` 或 `DELETE` 触发。重新启用后恢复触发。

该子句一次作用于表上的全部触发器。需要只启用或禁用某一个触发器时，使用 [ALTER TRIGGER](alter_trigger.md)。禁用触发器不会删除触发器定义。

禁用期间，表数据仍可正常修改。重新启用后，后续 DML 再次执行这些触发器。


下面的语句禁用再启用表上的全部触发器：

```sql
CREATE TABLE alt_tg3 (id INT);
CREATE OR REPLACE TRIGGER alt_tg3_bi BEFORE INSERT ON alt_tg3 FOR EACH ROW BEGIN NULL; END;
/
ALTER TABLE alt_tg3 DISABLE ALL TRIGGERS;
ALTER TABLE alt_tg3 ENABLE ALL TRIGGERS;
INSERT INTO alt_tg3 VALUES (1);
SELECT id FROM alt_tg3;
DROP TABLE alt_tg3;
```

### SHRINK SPACE

收缩表占用的空间，把空闲空间归还给表空间。收缩期间，依赖该表的查询仍可继续，但可能看到收缩前后的空间变化。

收缩适合在大量删除之后回收空闲空间。收缩不会删除表数据，也不会改变表定义。收缩完成后，后续插入可以继续使用回收后的空间。

收缩属于维护操作。收缩前后，按业务键查询应返回相同的可见行。


下面的语句删除部分行后收缩表，再查询剩余行：

```sql
CREATE TABLE alt_sh3 (id INT, name VARCHAR2(20));
INSERT INTO alt_sh3 VALUES (1, 'A');
INSERT INTO alt_sh3 VALUES (2, 'B');
DELETE FROM alt_sh3 WHERE id = 1;
ALTER TABLE alt_sh3 SHRINK SPACE;
SELECT id, name FROM alt_sh3;
DROP TABLE alt_sh3;
```


`COMPACT` 只整理空间，不立即把空闲空间归还表空间。`PERCENT integer` 指定收缩比例，取值 1 到 100。`TIMEOUT integer` 指定等待锁的秒数。

```sql
CREATE TABLE alt_sh6 (id INT);
INSERT INTO alt_sh6 VALUES (1);
ALTER TABLE alt_sh6 SHRINK SPACE COMPACT;
ALTER TABLE alt_sh6 SHRINK SPACE PERCENT 50;
ALTER TABLE alt_sh6 SHRINK SPACE TIMEOUT 10;
DROP TABLE alt_sh6;
```

### MODIFY LOB

收缩指定 LOB 列占用的空间。写法为 `MODIFY LOB (column_name) (SHRINK SPACE)`。收缩后，该列已有数据仍可读取。

```sql
CREATE TABLE alt_lob4 (id INT, c CLOB);
INSERT INTO alt_lob4 VALUES (1, 'abc');
ALTER TABLE alt_lob4 MODIFY LOB (c) (SHRINK SPACE);
SELECT c FROM alt_lob4;
DROP TABLE alt_lob4;
```

### APPENDONLY

打开或关闭表的追加写属性。`ON` 打开，`OFF` 关闭。

修改追加写属性不会改写已有行。后续写入按新的追加写属性组织。建表时也可以指定该属性，见 [CREATE TABLE](create_table.md)。

修改后可以继续插入和查询。已有行保持原值。


下面的语句打开追加写属性，再插入和查询：

```sql
CREATE TABLE alt_app2 (id INT);
ALTER TABLE alt_app2 APPENDONLY ON;
INSERT INTO alt_app2 VALUES (1);
SELECT id FROM alt_app2;
DROP TABLE alt_app2;
```


下面的语句打开再关闭追加写属性：

```sql
CREATE TABLE alt_ao4 (id INT);
ALTER TABLE alt_ao4 APPENDONLY ON;
INSERT INTO alt_ao4 VALUES (1);
ALTER TABLE alt_ao4 APPENDONLY OFF;
SELECT id FROM alt_ao4;
DROP TABLE alt_ao4;
```

### ADD / DROP LOGICAL LOG

为表增加或删除逻辑日志。增加时必须指定主键或唯一索引，作为逻辑日志的键。

- `ADD LOGICAL LOG (PRIMARY KEY)`：按表的主键记录逻辑日志。表必须已经有主键。
- `ADD LOGICAL LOG (UNIQUE index_name)`：按指定唯一索引记录逻辑日志。该唯一索引必须已经存在。
- `DROP LOGICAL LOG`：删除该表上的逻辑日志。
- 分区表还可以写成 `ALTER TABLE table_name (partition_name) ADD LOGICAL LOG (...)`，只为指定分区增加逻辑日志。分区级子句只支持 `ADD`。删除逻辑日志时使用表级 `DROP LOGICAL LOG`。

增加逻辑日志后，仍可按普通方式插入和查询。删除逻辑日志后，表数据和约束保持不变。


下面的语句按主键增加逻辑日志，查询后再删除：

```sql
CREATE TABLE alt_llp12 (id INT PRIMARY KEY, name VARCHAR2(20));
INSERT INTO alt_llp12 VALUES (1, 'A');
ALTER TABLE alt_llp12 ADD LOGICAL LOG (PRIMARY KEY);
SELECT id, name FROM alt_llp12;
ALTER TABLE alt_llp12 DROP LOGICAL LOG;
SELECT id, name FROM alt_llp12;
DROP TABLE alt_llp12;
```

下面的语句按唯一索引增加逻辑日志，再删除：

```sql
CREATE TABLE alt_llu12 (id INT, name VARCHAR2(20), CONSTRAINT uk_alt_llu12 UNIQUE (name));
ALTER TABLE alt_llu12 ADD LOGICAL LOG (UNIQUE uk_alt_llu12);
ALTER TABLE alt_llu12 DROP LOGICAL LOG;
DROP TABLE alt_llu12;
```

### 事务

DDL 成功后会隐式提交当前事务。数据库重启回滚期间不能执行该语句。`ALTER TABLE` 成功后不能回滚到修改前的表定义。

修改前尚未提交的 DML 也会一并提交。修改失败时，表定义保持修改前的状态。分区清空、分区删除和表收缩成功后，同样不能回滚。修改成功后，后续语句按新的表定义执行。

## 示例

### 增加列、修改列、重命名列并重命名表

```sql
CREATE TABLE alt_emp (id INT, name VARCHAR2(20));
ALTER TABLE alt_emp ADD (dept_id INT);
ALTER TABLE alt_emp ADD (status CHAR(1) DEFAULT 'A' NOT NULL);
ALTER TABLE alt_emp MODIFY (name VARCHAR2(40));
ALTER TABLE alt_emp MODIFY (name DEFAULT 'N/A');
ALTER TABLE alt_emp RENAME COLUMN name TO full_name;
ALTER TABLE alt_emp RENAME TO alt_emp2;
DROP TABLE alt_emp2;
```

### 删除列

```sql
CREATE TABLE alt_drop_col (id INT, name VARCHAR2(20), memo VARCHAR2(20));
ALTER TABLE alt_drop_col DROP COLUMN memo;
DROP TABLE alt_drop_col;
```

删除列前，先检查引用该列的视图、索引、约束、触发器和过程。删除后，该列不再出现在 `SELECT *` 的结果中。

### 增加、重命名、禁用和删除约束

```sql
CREATE TABLE alt_dept (dept_id INT, dname VARCHAR2(20));
ALTER TABLE alt_dept ADD CONSTRAINT pk_alt_dept PRIMARY KEY (dept_id);
ALTER TABLE alt_dept ADD CONSTRAINT uk_alt_dept UNIQUE (dname);
ALTER TABLE alt_dept ADD CONSTRAINT ck_alt_dept CHECK (dept_id > 0);
ALTER TABLE alt_dept DISABLE CONSTRAINT ck_alt_dept;
INSERT INTO alt_dept VALUES (-1, 'X');
ALTER TABLE alt_dept ENABLE NOVALIDATE CONSTRAINT ck_alt_dept;
ALTER TABLE alt_dept RENAME CONSTRAINT ck_alt_dept TO ck_alt_dept_id;
ALTER TABLE alt_dept DROP CONSTRAINT uk_alt_dept;
DROP TABLE alt_dept;
```

禁用检查约束后可以插入 `dept_id = -1` 的行。随后用 `ENABLE NOVALIDATE` 重新启用约束，已有违规行保留，后续写入重新受约束限制。

### 增加、清空、拆分和删除分区

下面的语句创建范围分区表后增加、清空、拆分并删除分区：

```sql
CREATE TABLE alt_part (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO alt_part VALUES (12);
ALTER TABLE alt_part ADD PARTITION p3 VALUES LESS THAN (30);
ALTER TABLE alt_part TRUNCATE PARTITION p2;
ALTER TABLE alt_part SPLIT PARTITION p3 AT (25) INTO (PARTITION p3a, PARTITION p3b);
ALTER TABLE alt_part DROP PARTITION p3b;
DROP TABLE alt_part;
```

### 清空子分区

下面的语句创建复合分区表，插入数据后只清空一个子分区：

```sql
CREATE TABLE alt_sub (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
INSERT INTO alt_sub VALUES (1, 1);
INSERT INTO alt_sub VALUES (3, 3);
ALTER TABLE alt_sub TRUNCATE SUBPARTITION sp1;
SELECT id, c1 FROM alt_sub SUBPARTITION (sp2);
DROP TABLE alt_sub;
```

### 为复合分区表增加分区

```sql
CREATE TABLE alt_comp (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
ALTER TABLE alt_comp ADD PARTITION p2 VALUES LESS THAN (20);
INSERT INTO alt_comp VALUES (12, 1);
SELECT id, c1 FROM alt_comp PARTITION (p2);
DROP TABLE alt_comp;
```

复合分区表增加分区时，新分区继承表级子分区定义。

### 合并哈希分区

```sql
CREATE TABLE alt_hash (id INT) PARTITION BY HASH (id) PARTITIONS 4;
ALTER TABLE alt_hash ADD PARTITION p5;
ALTER TABLE alt_hash COALESCE PARTITION;
DROP TABLE alt_hash;
```

### 关闭间隔分区

```sql
CREATE TABLE alt_interval (dt DATE)
PARTITION BY RANGE (dt)
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
  PARTITION p0 VALUES LESS THAN (DATE '2020-01-01')
);
INSERT INTO alt_interval VALUES (DATE '2020-02-15');
ALTER TABLE alt_interval SET INTERVAL ();
DROP TABLE alt_interval;
```

### 一次增加多列并改为非空

```sql
CREATE TABLE alt_mc (id INT);
ALTER TABLE alt_mc ADD (name VARCHAR2(20), dept_id INT);
INSERT INTO alt_mc VALUES (1, 'A', 10);
ALTER TABLE alt_mc MODIFY (name NOT NULL);
SELECT id, name, dept_id FROM alt_mc;
DROP TABLE alt_mc;
```

已有行的 `name` 都不为空时，可以把该列改为 `NOT NULL`。

### 改正数据后按 VALIDATE 启用约束

```sql
CREATE TABLE alt_ev (id INT);
ALTER TABLE alt_ev ADD CONSTRAINT ck_alt_ev CHECK (id > 0);
ALTER TABLE alt_ev DISABLE CONSTRAINT ck_alt_ev;
INSERT INTO alt_ev VALUES (-1);
DELETE FROM alt_ev WHERE id < 0;
ALTER TABLE alt_ev ENABLE VALIDATE CONSTRAINT ck_alt_ev;
DROP TABLE alt_ev;
```

先删除违规行，再用 `ENABLE VALIDATE` 启用约束。此时已有行会重新接受检查。

### 为范围分区表增加分区

```sql
CREATE TABLE alt_rp (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10)
);
ALTER TABLE alt_rp ADD PARTITION p2 VALUES LESS THAN (20);
INSERT INTO alt_rp VALUES (12);
SELECT id FROM alt_rp PARTITION (p2);
DROP TABLE alt_rp;
```

新分区上界必须大于已有分区上界。插入 `12` 后，该行进入 `p2`。

### 为列表分区表增加分区

```sql
CREATE TABLE alt_lp (id INT)
PARTITION BY LIST (id) (
  PARTITION p1 VALUES (1, 2)
);
ALTER TABLE alt_lp ADD PARTITION p2 VALUES (3, 4);
INSERT INTO alt_lp VALUES (3);
SELECT id FROM alt_lp PARTITION (p2);
DROP TABLE alt_lp;
```

### 禁用并重新启用表上的全部触发器

```sql
CREATE TABLE alt_tr (id INT, flag INT);
CREATE OR REPLACE TRIGGER alt_tr_bi BEFORE INSERT ON alt_tr FOR EACH ROW BEGIN :NEW.flag := 1; END;
/
ALTER TABLE alt_tr DISABLE ALL TRIGGERS;
INSERT INTO alt_tr (id) VALUES (1);
ALTER TABLE alt_tr ENABLE ALL TRIGGERS;
INSERT INTO alt_tr (id) VALUES (2);
SELECT id, flag FROM alt_tr ORDER BY id;
DROP TABLE alt_tr;
```

禁用全部触发器后插入的行，`flag` 保持为空。重新启用后插入的行，`flag` 被触发器写成 1。

### 修改物理属性和存储参数

```sql
CREATE TABLE alt_phys (id INT);
ALTER TABLE alt_phys PCTFREE 20;
ALTER TABLE alt_phys INITRANS 4;
ALTER TABLE alt_phys STORAGE (MAXSIZE 64M);
ALTER TABLE alt_phys APPENDONLY ON;
ALTER TABLE alt_phys SHRINK SPACE;
DROP TABLE alt_phys;
```

### 查询表的日志属性

```sql
CREATE TABLE alt_nolog (id INT);
SELECT TABLE_NAME, NOLOGGING_INSERT FROM MY_TABLES WHERE TABLE_NAME = 'ALT_NOLOG';
DROP TABLE alt_nolog;
```

打开 `NOLOGGING` 时，表必须为空，并且逻辑复制必须关闭。关闭后，表恢复按普通方式记录重做日志。

### 非空列改为 NOT NULL 失败

```sql
CREATE TABLE alt_nn (id INT, name VARCHAR2(20));
INSERT INTO alt_nn VALUES (1, NULL);
-- ALTER TABLE alt_nn MODIFY (name NOT NULL);
UPDATE alt_nn SET name = 'A' WHERE id = 1;
ALTER TABLE alt_nn MODIFY (name NOT NULL);
DROP TABLE alt_nn;
```

已有行该列仍为空时，改为 `NOT NULL` 失败。先把空值改成非空值后，再修改列定义。

### 删除分区

```sql
CREATE TABLE alt_dp (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO alt_dp VALUES (1);
INSERT INTO alt_dp VALUES (12);
ALTER TABLE alt_dp DROP PARTITION p2;
SELECT id FROM alt_dp;
DROP TABLE alt_dp;
```

删除分区后，该分区中的数据一并删除。

### 非空表增加 NOT NULL 列失败

```sql
CREATE TABLE alt_addnn (id INT);
INSERT INTO alt_addnn VALUES (1);
-- ALTER TABLE alt_addnn ADD (name VARCHAR2(20) NOT NULL);
ALTER TABLE alt_addnn ADD (name VARCHAR2(20) DEFAULT 'N/A' NOT NULL);
SELECT id, name FROM alt_addnn;
DROP TABLE alt_addnn;
```

表中已有行时，新增 `NOT NULL` 列必须同时给出默认值。

### 仍有违规行时按 VALIDATE 启用约束失败

```sql
CREATE TABLE alt_ev2 (id INT);
ALTER TABLE alt_ev2 ADD CONSTRAINT ck_alt_ev2 CHECK (id > 0);
ALTER TABLE alt_ev2 DISABLE CONSTRAINT ck_alt_ev2;
INSERT INTO alt_ev2 VALUES (-1);
-- ALTER TABLE alt_ev2 ENABLE VALIDATE CONSTRAINT ck_alt_ev2;
DELETE FROM alt_ev2 WHERE id < 0;
ALTER TABLE alt_ev2 ENABLE VALIDATE CONSTRAINT ck_alt_ev2;
DROP TABLE alt_ev2;
```

已有行仍违反约束时，`ENABLE VALIDATE` 失败。先改正数据后再启用。

### 使用限制

修改表时，下列限制经常导致语句失败：

- 一次语句只执行一类修改。改列、改约束和改分区应分成多条语句。
- 缩小列长度或精度时，现有数据必须仍能放入新定义。
- 把列改为 `NOT NULL` 时，现有行该列都不能为空。
- 删除列时，如果该列被约束或索引引用，需要先处理这些依赖对象。一张表至少应保留一列。
- 增加主键、唯一约束或外键时，已有行必须满足该约束。
- 仍有外键引用主键或唯一键时，删除该主键或唯一约束失败。
- 范围分区表追加分区时，新上界必须大于已有最大上界。当前最大上界已经是 `MAXVALUE` 时，不能再追加。
- 列表分区表增加分区时，新值不能与已有分区中的值重复。
- 重命名列或表后，依赖旧名称的视图、同义词、触发器和过程需要一并检查。
- 打开表的 `NOLOGGING` 属性时，表必须为空。
- 外部表不能使用 `ALTER TABLE`。
- `SPLIT PARTITION` 只适用于范围分区表。`COALESCE PARTITION` 只适用于哈希分区表。
- `SPLIT SUBPARTITION` 只适用于范围子分区。`COALESCE SUBPARTITION` 只适用于哈希子分区。
- `DROP SUBPARTITION` 适用于范围子分区和列表子分区。哈希子分区使用 `COALESCE SUBPARTITION`。
- 列表子分区增加新值时，新值不能与该分区已有子分区中的值重复。
- `ADD LOGICAL LOG` 要求表已经有主键，或写出已经存在的唯一索引名。

### 增加带默认值的列

```sql
CREATE TABLE alt_def (id INT);
INSERT INTO alt_def VALUES (1);
ALTER TABLE alt_def ADD (status VARCHAR2(10) DEFAULT 'NEW');
SELECT id, status FROM alt_def;
DROP TABLE alt_def;
```

新增列带默认值时，已有行该列取默认值。

### 把列改回可空

```sql
CREATE TABLE alt_null (id INT, name VARCHAR2(20) NOT NULL);
INSERT INTO alt_null VALUES (1, 'A');
ALTER TABLE alt_null MODIFY (name NULL);
INSERT INTO alt_null VALUES (2, NULL);
SELECT id, name FROM alt_null ORDER BY id;
DROP TABLE alt_null;
```

把列改为 `NULL` 后，后续写入可以插入空值。已有行保持原值。

### 改正数据后按 VALIDATE 启用约束

```sql
CREATE TABLE alt_val (id INT);
ALTER TABLE alt_val ADD CONSTRAINT ck_alt_val CHECK (id > 0);
ALTER TABLE alt_val DISABLE CONSTRAINT ck_alt_val;
INSERT INTO alt_val VALUES (-1);
UPDATE alt_val SET id = 1 WHERE id = -1;
ALTER TABLE alt_val ENABLE VALIDATE CONSTRAINT ck_alt_val;
SELECT id FROM alt_val;
DROP TABLE alt_val;
```

禁用检查约束后可以写入原先会被拒绝的行。改正数据后，再用 `ENABLE VALIDATE` 检查全部已有行。

### 修改列默认值后的插入行为

`MODIFY ... DEFAULT` 只影响后续插入，不改写已有行。下面的语句先插入一行，再修改默认值，然后插入第二行：

```sql
CREATE TABLE alt_def2 (id INT, status VARCHAR2(10) DEFAULT 'NEW');
INSERT INTO alt_def2 (id) VALUES (1);
ALTER TABLE alt_def2 MODIFY (status DEFAULT 'OLD');
INSERT INTO alt_def2 (id) VALUES (2);
SELECT id, status FROM alt_def2 ORDER BY id;
DROP TABLE alt_def2;
```

第一行仍是 `'NEW'`。第二行使用新的默认值 `'OLD'`。

### 增加外键后检查已有行

增加外键时，子表已有值必须能在父表中找到，或者外键列为空。下面的语句先准备父子表，再增加外键：

```sql
CREATE TABLE alt_fk_p (id INT PRIMARY KEY);
CREATE TABLE alt_fk_c (id INT, pid INT);
INSERT INTO alt_fk_p VALUES (1);
INSERT INTO alt_fk_c VALUES (1, 1);
INSERT INTO alt_fk_c VALUES (2, NULL);
ALTER TABLE alt_fk_c ADD CONSTRAINT fk_alt_fk FOREIGN KEY (pid) REFERENCES alt_fk_p (id);
SELECT id, pid FROM alt_fk_c ORDER BY id;
DROP TABLE alt_fk_c;
DROP TABLE alt_fk_p;
```

`pid = 1` 能在父表中找到。`pid` 为空的行也可以通过外键检查。

### 一次完成改列和加约束

```sql
CREATE TABLE alt_mix3 (id INT, name VARCHAR2(20));
INSERT INTO alt_mix3 VALUES (1, 'A');
ALTER TABLE alt_mix3 ADD (dept_id INT DEFAULT 10);
ALTER TABLE alt_mix3 ADD CONSTRAINT ck_alt_mix3 CHECK (dept_id > 0);
SELECT id, name, dept_id FROM alt_mix3;
DROP TABLE alt_mix3;
```

一次 `ALTER TABLE` 只修改一张表。需要同时改列和加约束时，分成多条语句。

### AUTO_INCREMENT

修改自增列后续生成值的起点。该表必须已经定义自增列。`=` 可以省略。修改后，后续自动生成的值从新的起点继续。已经写入的行保持原值。

```sql
CREATE TABLE alt_ai5 (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR2(20));
INSERT INTO alt_ai5 (name) VALUES ('A');
ALTER TABLE alt_ai5 AUTO_INCREMENT = 20;
INSERT INTO alt_ai5 (name) VALUES ('B');
SELECT id, name FROM alt_ai5 ORDER BY id;
DROP TABLE alt_ai5;
```

第一行自动生成 `1`。修改起点后，第二行自动生成 `20`。

`=` 可以省略。下面的语句用 `AUTO_INCREMENT 30` 修改后续起点：

```sql
CREATE TABLE alt_ai7 (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR2(20));
INSERT INTO alt_ai7 (name) VALUES ('A');
ALTER TABLE alt_ai7 AUTO_INCREMENT 30;
INSERT INTO alt_ai7 (name) VALUES ('B');
SELECT id, name FROM alt_ai7 ORDER BY id;
DROP TABLE alt_ai7;
```

第一行自动生成 `1`。修改起点后，第二行自动生成 `30`。

### 重命名列后按新列名查询

```sql
CREATE TABLE alt_rn4 (id INT, name VARCHAR2(20));
INSERT INTO alt_rn4 VALUES (1, 'A');
ALTER TABLE alt_rn4 RENAME COLUMN name TO full_name;
SELECT id, full_name FROM alt_rn4;
DROP TABLE alt_rn4;
```

重命名列不会自动改写依赖旧列名的视图、触发器和过程。

### 为已有表增加主键和唯一约束

```sql
CREATE TABLE alt_pk4 (id INT, name VARCHAR2(20));
INSERT INTO alt_pk4 VALUES (1, 'A');
ALTER TABLE alt_pk4 ADD CONSTRAINT pk_alt_pk4 PRIMARY KEY (id);
ALTER TABLE alt_pk4 ADD CONSTRAINT uk_alt_pk4 UNIQUE (name);
SELECT id, name FROM alt_pk4;
DROP TABLE alt_pk4;
```

增加主键或唯一约束时，已有行必须满足唯一性，主键列还不能为空。

### 增加主键时指定索引属性或复用已有索引

```sql
CREATE TABLE alt_ui5 (id INT);
ALTER TABLE alt_ui5 ADD CONSTRAINT pk_alt_ui5 PRIMARY KEY (id) USING INDEX REVERSE;
ALTER TABLE alt_ui5 DROP CONSTRAINT pk_alt_ui5;
CREATE UNIQUE INDEX uk_alt_ui5 ON alt_ui5 (id);
ALTER TABLE alt_ui5 ADD CONSTRAINT pk_alt_ui5b PRIMARY KEY (id) USING INDEX uk_alt_ui5;
SELECT id FROM alt_ui5;
DROP TABLE alt_ui5;
```

```sql
CREATE TABLE alt_ui6 (id INT);
ALTER TABLE alt_ui6 ADD CONSTRAINT pk_alt_ui6 PRIMARY KEY (id) USING INDEX (CREATE UNIQUE INDEX pk_alt_ui6 ON alt_ui6 (id));
SELECT id FROM alt_ui6;
DROP TABLE alt_ui6;
```

下面的语句省略约束名，增加主键时指定反向键索引：

```sql
CREATE TABLE alt_ui3 (id INT);
ALTER TABLE alt_ui3 ADD PRIMARY KEY (id) USING INDEX REVERSE;
SELECT id FROM alt_ui3;
DROP TABLE alt_ui3;
```

### 一次修改多列

```sql
CREATE TABLE alt_mm4 (id INT, name VARCHAR2(10), status VARCHAR2(10));
INSERT INTO alt_mm4 VALUES (1, 'A', 'NEW');
ALTER TABLE alt_mm4 MODIFY (name VARCHAR2(20), status VARCHAR2(20) DEFAULT 'OLD');
INSERT INTO alt_mm4 (id, name) VALUES (2, 'B');
SELECT id, name, status FROM alt_mm4 ORDER BY id;
DROP TABLE alt_mm4;
```

### 为已有子表增加外键

```sql
CREATE TABLE alt_fk_p5 (id INT PRIMARY KEY);
CREATE TABLE alt_fk_c5 (id INT, pid INT);
INSERT INTO alt_fk_p5 VALUES (1);
INSERT INTO alt_fk_c5 VALUES (1, 1);
ALTER TABLE alt_fk_c5 ADD CONSTRAINT fk_alt_fk_c5 FOREIGN KEY (pid) REFERENCES alt_fk_p5 (id);
SELECT id, pid FROM alt_fk_c5;
DROP TABLE alt_fk_c5;
DROP TABLE alt_fk_p5;
```

### 把已有列改为非空

```sql
CREATE TABLE alt_nn5 (id INT, name VARCHAR2(20));
INSERT INTO alt_nn5 VALUES (1, 'A');
ALTER TABLE alt_nn5 MODIFY (name NOT NULL);
INSERT INTO alt_nn5 VALUES (2, 'B');
SELECT id, name FROM alt_nn5 ORDER BY id;
DROP TABLE alt_nn5;
```

把列改为 `NOT NULL` 时，现有行该列都不能为空。

### 清空分区后其他分区保持不变

```sql
CREATE TABLE alt_tp5 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO alt_tp5 VALUES (1);
INSERT INTO alt_tp5 VALUES (12);
ALTER TABLE alt_tp5 TRUNCATE PARTITION p1;
SELECT id FROM alt_tp5;
DROP TABLE alt_tp5;
```

### 用 NOVALIDATE 启用约束

`ENABLE NOVALIDATE` 启用约束，但不检查已有行。之后的写入仍受该约束限制。

```sql
CREATE TABLE alt_nv6 (id INT);
ALTER TABLE alt_nv6 ADD CONSTRAINT ck_alt_nv6 CHECK (id > 0);
ALTER TABLE alt_nv6 DISABLE CONSTRAINT ck_alt_nv6;
INSERT INTO alt_nv6 VALUES (-1);
ALTER TABLE alt_nv6 ENABLE NOVALIDATE CONSTRAINT ck_alt_nv6;
SELECT id FROM alt_nv6;
DROP TABLE alt_nv6;
```

### 重命名表后按新表名查询

```sql
CREATE TABLE alt_rt6 (id INT);
INSERT INTO alt_rt6 VALUES (1);
ALTER TABLE alt_rt6 RENAME TO alt_rt6b;
SELECT id FROM alt_rt6b;
DROP TABLE alt_rt6b;
```

### 为复合分区表增加分区

```sql
CREATE TABLE alt_cap6 (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
ALTER TABLE alt_cap6 ADD PARTITION p2 VALUES LESS THAN (20);
INSERT INTO alt_cap6 VALUES (12, 1);
SELECT id, c1 FROM alt_cap6;
DROP TABLE alt_cap6;
```

新分区继承表级子分区定义。

### 删除分区后查询剩余行

```sql
CREATE TABLE alt_dp7 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO alt_dp7 VALUES (1);
INSERT INTO alt_dp7 VALUES (12);
ALTER TABLE alt_dp7 DROP PARTITION p2;
SELECT id FROM alt_dp7;
DROP TABLE alt_dp7;
```

### 合并哈希分区后继续查询

```sql
CREATE TABLE alt_ch7 (id INT)
PARTITION BY HASH (id) (
  PARTITION p1, PARTITION p2, PARTITION p3
);
INSERT INTO alt_ch7 VALUES (1);
ALTER TABLE alt_ch7 COALESCE PARTITION;
SELECT id FROM alt_ch7;
DROP TABLE alt_ch7;
```

### 按 VALIDATE 禁用约束

```sql
CREATE TABLE alt_dv8 (id INT, CONSTRAINT ck_alt_dv8 CHECK (id > 0));
INSERT INTO alt_dv8 VALUES (1);
ALTER TABLE alt_dv8 DISABLE VALIDATE CONSTRAINT ck_alt_dv8;
DROP TABLE alt_dv8;
```

`DISABLE VALIDATE` 禁用约束并检查已有行。已有行不满足约束时，语句失败。

### 为列表分区表增加分区后插入

```sql
CREATE TABLE alt_lp8 (id INT, region VARCHAR2(10))
PARTITION BY LIST (region) (
  PARTITION p_east VALUES ('EAST'),
  PARTITION p_west VALUES ('WEST')
);
ALTER TABLE alt_lp8 ADD PARTITION p_north VALUES ('NORTH');
INSERT INTO alt_lp8 VALUES (1, 'NORTH');
SELECT id, region FROM alt_lp8;
DROP TABLE alt_lp8;
```

### 拆分分区后分别读取新分区

```sql
CREATE TABLE alt_sp8 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (30),
  PARTITION p2 VALUES LESS THAN (40)
);
INSERT INTO alt_sp8 VALUES (5);
INSERT INTO alt_sp8 VALUES (15);
ALTER TABLE alt_sp8 SPLIT PARTITION p1 AT (10) INTO (PARTITION p1a, PARTITION p1b);
SELECT id FROM alt_sp8 PARTITION (p1a);
SELECT id FROM alt_sp8 PARTITION (p1b);
DROP TABLE alt_sp8;
```

### 增加带默认值的非空列

```sql
CREATE TABLE alt_add9 (id INT);
INSERT INTO alt_add9 VALUES (1);
ALTER TABLE alt_add9 ADD (name VARCHAR2(20) DEFAULT 'N' NOT NULL);
SELECT id, name FROM alt_add9;
DROP TABLE alt_add9;
```

### 扩展数值列精度

```sql
CREATE TABLE alt_mod9 (id INT, salary NUMBER(8,2));
INSERT INTO alt_mod9 VALUES (1, 1000.50);
ALTER TABLE alt_mod9 MODIFY (salary NUMBER(10,2));
SELECT id, salary FROM alt_mod9;
DROP TABLE alt_mod9;
```

### 为已有表增加唯一约束

```sql
CREATE TABLE alt_uk9 (id INT, name VARCHAR2(20));
INSERT INTO alt_uk9 VALUES (1, 'A');
ALTER TABLE alt_uk9 ADD CONSTRAINT uk_alt_uk9 UNIQUE (name);
SELECT id, name FROM alt_uk9;
DROP TABLE alt_uk9;
```

### 删除列后按剩余列查询

```sql
CREATE TABLE alt_dc10 (id INT, name VARCHAR2(20), memo VARCHAR2(20));
INSERT INTO alt_dc10 VALUES (1, 'A', 'x');
ALTER TABLE alt_dc10 DROP COLUMN memo;
SELECT id, name FROM alt_dc10;
DROP TABLE alt_dc10;
```

### 重命名列后按新列名查询

```sql
CREATE TABLE alt_rn10 (id INT, name VARCHAR2(20));
INSERT INTO alt_rn10 VALUES (1, 'A');
ALTER TABLE alt_rn10 RENAME COLUMN name TO full_name;
SELECT id, full_name FROM alt_rn10;
DROP TABLE alt_rn10;
```

### 删除部分行后收缩表

```sql
CREATE TABLE alt_sh10 (id INT, name VARCHAR2(20));
INSERT INTO alt_sh10 VALUES (1, 'A');
INSERT INTO alt_sh10 VALUES (2, 'B');
DELETE FROM alt_sh10 WHERE id = 1;
ALTER TABLE alt_sh10 SHRINK SPACE;
SELECT id, name FROM alt_sh10;
DROP TABLE alt_sh10;
```

### 按 NOVALIDATE 禁用约束后写入

```sql
CREATE TABLE alt_dn11 (id INT, CONSTRAINT ck_alt_dn11 CHECK (id > 0));
INSERT INTO alt_dn11 VALUES (1);
ALTER TABLE alt_dn11 DISABLE NOVALIDATE CONSTRAINT ck_alt_dn11;
INSERT INTO alt_dn11 VALUES (-1);
SELECT id FROM alt_dn11 ORDER BY id;
DROP TABLE alt_dn11;
```

### 按主键增加并删除逻辑日志

```sql
CREATE TABLE alt_ll12 (id INT PRIMARY KEY, name VARCHAR2(20));
INSERT INTO alt_ll12 VALUES (1, 'A');
ALTER TABLE alt_ll12 ADD LOGICAL LOG (PRIMARY KEY);
SELECT id, name FROM alt_ll12;
ALTER TABLE alt_ll12 DROP LOGICAL LOG;
DROP TABLE alt_ll12;
```

### 为多列范围分区表增加分区

```sql
CREATE TABLE alt_mr13 (id INT, dt DATE)
PARTITION BY RANGE (id, dt) (
  PARTITION p1 VALUES LESS THAN (10, DATE '2020-01-01'),
  PARTITION p2 VALUES LESS THAN (20, DATE '2021-01-01')
);
ALTER TABLE alt_mr13 ADD PARTITION p3 VALUES LESS THAN (MAXVALUE, MAXVALUE);
INSERT INTO alt_mr13 VALUES (25, DATE '2022-01-01');
SELECT id FROM alt_mr13 PARTITION (p3);
DROP TABLE alt_mr13;
```

### 为多列列表分区表增加分区

```sql
CREATE TABLE alt_ml13 (id INT, name VARCHAR2(10))
PARTITION BY LIST (id, name) (
  PARTITION p1 VALUES ((1, 'A'))
);
ALTER TABLE alt_ml13 ADD PARTITION p2 VALUES ((2, 'B'));
INSERT INTO alt_ml13 VALUES (2, 'B');
SELECT id FROM alt_ml13 PARTITION (p2);
DROP TABLE alt_ml13;
```

### 拆分多列范围分区

```sql
CREATE TABLE alt_sp14 (id INT, dt DATE)
PARTITION BY RANGE (id, dt) (
  PARTITION p1 VALUES LESS THAN (20, DATE '2021-01-01'),
  PARTITION p2 VALUES LESS THAN (MAXVALUE, MAXVALUE)
);
INSERT INTO alt_sp14 VALUES (5, DATE '2019-06-01');
INSERT INTO alt_sp14 VALUES (15, DATE '2020-06-01');
ALTER TABLE alt_sp14 SPLIT PARTITION p1 AT (10, DATE '2020-01-01') INTO (PARTITION p1a, PARTITION p1b);
SELECT id FROM alt_sp14 PARTITION (p1a);
SELECT id FROM alt_sp14 PARTITION (p1b);
DROP TABLE alt_sp14;
```

### 拆分多列范围子分区

```sql
CREATE TABLE alt_ss13 (id INT, dt DATE, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt, c1) (
  PARTITION p1 VALUES LESS THAN (10) (
    SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-04-01', 20),
    SUBPARTITION sp2 VALUES LESS THAN (MAXVALUE, MAXVALUE)
  )
);
INSERT INTO alt_ss13 VALUES (1, DATE '2020-01-01', 5);
INSERT INTO alt_ss13 VALUES (1, DATE '2020-03-01', 15);
ALTER TABLE alt_ss13 SPLIT SUBPARTITION sp1 AT (DATE '2020-02-01', 10) INTO (SUBPARTITION sp1a, SUBPARTITION sp1b);
SELECT id, dt, c1 FROM alt_ss13 SUBPARTITION (sp1a);
SELECT id, dt, c1 FROM alt_ss13 SUBPARTITION (sp1b);
DROP TABLE alt_ss13;
```

### 为指定分区增加逻辑日志

```sql
CREATE TABLE alt_pll13 (id INT PRIMARY KEY, v INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO alt_pll13 VALUES (1, 10);
ALTER TABLE alt_pll13 (p1) ADD LOGICAL LOG (PRIMARY KEY);
SELECT id, v FROM alt_pll13;
ALTER TABLE alt_pll13 DROP LOGICAL LOG;
DROP TABLE alt_pll13;
```
