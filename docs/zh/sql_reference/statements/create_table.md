# CREATE TABLE

## 用途

使用 `CREATE TABLE` 创建下列对象之一：

- 关系表，用于保存用户数据。
- 临时表，用于保存会话期间或事务期间的中间结果。
- 外部表，用于读取数据库外部文件中的数据。
- 分区表，用于按分区键把数据拆到多个分区。分区表还可以继续划分子分区，或按间隔自动增加范围分区。

新建表默认没有数据，除非指定了 `AS query`。建表后可用 `INSERT` 写入行，也可用 [ALTER TABLE](alter_table.md) 增加列、修改列、维护约束或维护分区。

关系表可以同时指定列定义、约束、物理属性、存储参数和分区。临时表还可以指定 `ON COMMIT`。外部表使用 `ORGANIZATION EXTERNAL` 指定目录和文件。

## 前提条件

- 在自己的模式中建表，需要 `CREATE TABLE` 权限。
- 在其他用户模式中建表，需要 `CREATE ANY TABLE` 权限。
- 普通用户不能创建 `SYS` 表。
- 启用唯一约束或主键时，需要具备在该表上创建索引的权限。数据库会在该表所属模式中为唯一约束或主键创建索引。
- 创建外部表时，需要对相应目录对象具备读权限，并且操作系统用户能读取外部文件。
- 指定 `TABLESPACE` 时，该表空间必须已经存在，并且当前用户具备使用该表空间的权限。
- 创建本地临时表时，需要开启 `LOCAL_TEMPORARY_TABLE_ENABLED`，并且表名以 `#` 开头。
- 创建压缩表时，所在表空间必须是用户位图表空间。

## 语法

```
create_table ::=
  CREATE [[GLOBAL] TEMPORARY] TABLE [IF NOT EXISTS] [schema_name.]table_name
    { ( column_def_clause [, ...] [external_constraint] [, ...] )
        [ON COMMIT { DELETE | PRESERVE } ROWS]
        [physical_properties_clause]
        [table_attr_clause]
        [partition_clause]
        [ORGANIZATION EXTERNAL external_table_clause]
    | [ ( column_name [, ...] ) ]
        [ON COMMIT { DELETE | PRESERVE } ROWS]
        [physical_properties_clause]
        [table_attr_clause]
        AS query
    | [ON COMMIT { DELETE | PRESERVE } ROWS]
        [physical_properties_clause]
        [table_attr_clause]
        AS query }

physical_properties_clause ::=
  { TABLESPACE tablespace_name
  | PCTFREE integer
  | INITRANS integer
  | MAXTRANS integer
  | storage_clause
  | LOGGING } [...]

table_attr_clause ::=
  { CRMODE { ROW | PAGE }
  | FORMAT { CSF | ASF }
  | APPENDONLY { ON | OFF }
  | COMPRESS [FOR { ALL | DIRECT_LOAD } OPERATIONS]
  | NOCOMPRESS
  | CACHE | NOCACHE
  | LOB (column_name [, ...]) STORE AS [lob_segment_name] [(lob_storage_clause)]
  | AUTO_INCREMENT [=] integer
  | { [DEFAULT] { CHARACTER SET | CHARSET } [=] charset_name
    | [DEFAULT] COLLATE [=] collation_name } } [...]

lob_storage_clause ::=
  { TABLESPACE tablespace_name
  | { ENABLE | DISABLE } STORAGE IN ROW } [...]

partition_clause ::=
  PARTITION BY RANGE (column [, column]...)
    [INTERVAL (interval_expr) [STORE IN ( TABLESPACE tablespace_name )]]
    [subpartition_clause]
    ( range_partition [, ...] )
  | PARTITION BY LIST (column [, column]...)
    [subpartition_clause]
    ( list_partition [, ...] )
  | PARTITION BY HASH (column [, column]...)
    { PARTITIONS integer [STORE IN ( tablespace_name [, ...] )]
    | ( hash_partition [, ...] ) }

subpartition_clause ::=
  SUBPARTITION BY RANGE (column [, column]...)
  | SUBPARTITION BY LIST (column [, column]...)
  | SUBPARTITION BY HASH (column [, column]...)
      [SUBPARTITIONS integer [STORE IN ( tablespace_name [, ...] )]]

range_partition ::=
  PARTITION partition_name VALUES LESS THAN ({value | MAXVALUE} [, ...])
    [partition_attr [...]]
    [( subpartition_def [, ...] )]

list_partition ::=
  PARTITION partition_name VALUES ({value | (value [, ...])} [, ...] | DEFAULT)
    [partition_attr [...]]
    [( subpartition_def [, ...] )]

hash_partition ::=
  PARTITION partition_name [partition_attr [...]]

partition_attr ::=
  TABLESPACE tablespace_name
  | PCTFREE integer
  | INITRANS integer
  | storage_clause
  | FORMAT { CSF | ASF }
  | COMPRESS [FOR { ALL | DIRECT_LOAD } OPERATIONS]

subpartition_def ::=
  SUBPARTITION subpartition_name
    [ VALUES LESS THAN ({value | MAXVALUE} [, ...])
    | VALUES ({value | (value [, ...])} [, ...] | DEFAULT) ]
    [TABLESPACE tablespace_name]

external_table_clause ::=
  ( [TYPE loader]
    DIRECTORY directory_name
    [ACCESS PARAMETERS ( RECORDS DELIMITED BY { NEWLINE | 'char' }
                         FIELDS TERMINATED BY 'char' )]
    LOCATION 'file_name' )
```

公共约束、存储、物理属性和文件说明子句见 [公共 DDL 子句](../common_ddl_clauses/common_ddl_clauses.md)。

建表主体可以是列定义列表，也可以是 `AS query`。列定义列表中可以同时写出列级约束和表级约束。使用列定义列表时，物理属性、表属性、分区和外部表子句按语法顺序写出。使用 `AS query` 时，表空间和其他表属性写在 `AS` 之前。

### column_def_clause

```
column_name { datatype | SERIAL }
  [DEFAULT expr [ON UPDATE expr]]
  [AUTO_INCREMENT]
  [COMMENT 'comment_str']
  [CHARACTER SET charset_name]
  [COLLATE collation_name]
  [col_level_constraint] [...]
```

列定义至少包含列名和数据类型。`SERIAL` 可以代替普通数据类型，把该列声明为自增列。默认值、注释、排序规则和列级约束都写在列定义之后。

### col_level_constraint

```
[CONSTRAINT constraint_name]
  { [NOT] NULL
  | UNIQUE
  | PRIMARY KEY
  | CHECK (expr)
  | REFERENCES [schema_name.]table_name [(column_name)]
      [ON DELETE { CASCADE | SET NULL }] }
```

列级约束只作用于当前列。`NOT NULL` 只能写在列定义之后。需要同时约束多列时，使用表级约束。

### external_constraint

```
[CONSTRAINT constraint_name]
  { UNIQUE (column_name [, ...]) [constraint_index_clause]
  | PRIMARY KEY (column_name [, ...]) [constraint_index_clause]
  | CHECK (expr)
  | FOREIGN KEY (column_name [, ...])
      REFERENCES [schema_name.]table_name [(column_name [, ...])]
      [ON DELETE { CASCADE | SET NULL }] }
```

表级约束写在列清单末尾。复合主键、复合唯一约束和复合外键必须写成表级约束。`USING INDEX` 只能写在表级唯一约束或主键之后。省略 `CONSTRAINT constraint_name` 时，数据库生成约束名。直接在表级唯一约束或主键后面写 `REVERSE` 或 `PARALLEL` 时，需要同时写出约束名。

## 语义

### IF NOT EXISTS

表不存在时创建新表。表已存在时不报错，也不重建表，也不修改已有表的定义。省略时，表已存在会报错。

`IF NOT EXISTS` 只判断同名表是否已经存在。已有表的列定义、约束和分区不会因为再次执行该语句而改变。需要改写已有表时，使用 [ALTER TABLE](alter_table.md)。同一模式中已有同名视图时，即使写出 `IF NOT EXISTS`，建表仍会失败。


下面的语句在表已存在时再次执行 `IF NOT EXISTS`，已有表定义保持不变：

```sql
CREATE TABLE ct_ife2 (id INT);
CREATE TABLE IF NOT EXISTS ct_ife2 (id INT, name VARCHAR2(20));
INSERT INTO ct_ife2 VALUES (1);
SELECT id FROM ct_ife2;
DROP TABLE ct_ife2;
```

`IF NOT EXISTS` 也可以和 `AS query` 一起写出。表已存在时跳过建表，已有数据保持不变：

```sql
CREATE TABLE ct_ife_as AS SELECT dummy FROM SYS_DUMMY;
CREATE TABLE IF NOT EXISTS ct_ife_as AS SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM ct_ife_as;
DROP TABLE ct_ife_as;
```

### schema_name.table_name

`schema_name` 是表所属模式。省略时，表创建在当前用户模式中。`table_name` 是表名。未加引号的名称按大写保存。同一模式中，表和视图共享命名空间，不能与已有表或视图同名。名称规则见 [数据库对象名和限定符](../basic_elements/database_object_names.md)。

在其他用户模式中建表时，需要 `CREATE ANY TABLE` 权限。加双引号的表名按原样保存，并且区分大小写。表名长度和可用字符受对象命名规则限制。


下面的语句在当前模式中创建表，并按表名查询：

```sql
CREATE TABLE ct_name2 (id INT, name VARCHAR2(20));
INSERT INTO ct_name2 VALUES (1, 'A');
SELECT id, name FROM ct_name2;
DROP TABLE ct_name2;
```

### 查询表和列定义

表定义可以从 `MY_TABLES` 读取。列定义可以从 `MY_TAB_COLUMNS` 读取。对象名和状态可以从 `MY_OBJECTS` 读取。

```sql
CREATE TABLE dict_t (id INT, name VARCHAR2(20));
SELECT TABLE_NAME, TABLESPACE_NAME, COLUMN_COUNT, TEMPORARY, TABLE_TYPE, PARTITIONED FROM MY_TABLES WHERE TABLE_NAME = 'DICT_T';
SELECT COLUMN_NAME, DATA_TYPE, NULLABLE, COLUMN_ID FROM MY_TAB_COLUMNS WHERE TABLE_NAME = 'DICT_T' ORDER BY COLUMN_ID;
SELECT OBJECT_NAME, OBJECT_TYPE, STATUS FROM MY_OBJECTS WHERE OBJECT_NAME = 'DICT_T';
DROP TABLE dict_t;
```

普通堆表的 `TABLE_TYPE` 为 `HEAP`，`TEMPORARY` 为 `N`，`PARTITIONED` 为 `N`。全局临时表的 `TABLE_TYPE` 为 `SESSION_TEMP`，`TEMPORARY` 为 `Y`。外部表的 `TABLE_TYPE` 为 `EXTERNAL`。分区表的 `PARTITIONED` 为 `Y`。

分区名、分区上界和分区顺序可以从 `MY_TAB_PARTITIONS` 读取。

```sql
CREATE TABLE dict_pt (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (MAXVALUE)
);
SELECT TABLE_NAME, PARTITION_NAME, HIGH_VALUE, PARTITION_POSITION FROM MY_TAB_PARTITIONS WHERE TABLE_NAME = 'DICT_PT' ORDER BY PARTITION_POSITION;
DROP TABLE dict_pt;
```

子分区名、父分区名和子分区上界可以从 `MY_TAB_SUBPARTITIONS` 读取。

```sql
CREATE TABLE dict_sp (id INT, dt DATE)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt) (
  PARTITION p1 VALUES LESS THAN (10) (
    SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-02-01'),
    SUBPARTITION sp2 VALUES LESS THAN (MAXVALUE)
  )
);
SELECT TABLE_NAME, PARENTPART_NAME, PARTITION_NAME, HIGH_VALUE FROM MY_TAB_SUBPARTITIONS WHERE TABLE_NAME = 'DICT_SP' ORDER BY PARTITION_POSITION;
DROP TABLE dict_sp;
```

分区方式、分区个数和分区键个数可以从 `MY_PART_TABLES` 读取。分区键列可以从 `MY_PART_KEY_COLUMNS` 读取。

```sql
CREATE TABLE pt_d (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (MAXVALUE)
);
SELECT TABLE_NAME, PARTITIONING_TYPE, PARTITION_COUNT, PARTITIONING_KEY_COUNT FROM MY_PART_TABLES WHERE TABLE_NAME = 'PT_D';
SELECT NAME, OBJECT_TYPE, COLUMN_NAME, COLUMN_POSITION FROM MY_PART_KEY_COLUMNS WHERE NAME = 'PT_D';
DROP TABLE pt_d;
```

### GLOBAL TEMPORARY

创建全局临时表。临时表定义对其他会话可见，数据只对当前会话可见。一个会话看不到另一个会话写入临时表的行。临时表可以配合 `ON COMMIT` 指定数据在事务结束时删除还是保留。

全局临时表有下列限制：

- 一致性读模式使用 `ROW`。
- 会话结束或按 `ON COMMIT` 规则清理后，该会话中的临时数据不再可见。

全局临时表的定义保存在数据字典中。删除全局临时表使用 [DROP TABLE](drop_table.md)。全局临时表可以插入、查询和删除数据。不同会话各自维护自己的临时数据。


下面的语句创建全局临时表，插入后查询：

```sql
CREATE GLOBAL TEMPORARY TABLE ct_gt4 (id INT, name VARCHAR2(20)) ON COMMIT PRESERVE ROWS;
INSERT INTO ct_gt4 VALUES (1, 'A');
SELECT id, name FROM ct_gt4;
DROP TABLE ct_gt4;
```

### TEMPORARY

创建本地临时表。需要开启 `LOCAL_TEMPORARY_TABLE_ENABLED`，表名以 `#` 开头。本地临时表使用 `ON COMMIT PRESERVE ROWS`。

本地临时表只在当前会话中可见。会话结束后，本地临时表及其数据不再保留。创建本地临时表前，先确认会话参数已经打开。

本地临时表与全局临时表不同：全局临时表的定义对其他会话可见，本地临时表只属于当前会话。删除本地临时表仍使用 [DROP TABLE](drop_table.md)。


本地临时表需要打开 `LOCAL_TEMPORARY_TABLE_ENABLED`，并且表名以 `#` 开头。全局临时表见上文 `GLOBAL TEMPORARY`。

### ON COMMIT

只对临时表有效。

- `DELETE ROWS`：事务提交时删除临时表中的行。省略 `ON COMMIT` 时，全局临时表按该行为处理。
- `PRESERVE ROWS`：事务提交后仍保留临时表中的行，直到会话结束或显式删除。

`ON COMMIT` 不影响表定义本身。删除临时表仍使用 [DROP TABLE](drop_table.md)。

`ON COMMIT DELETE ROWS` 适合保存单个事务内的中间结果。`ON COMMIT PRESERVE ROWS` 适合在同一会话的多个事务之间继续使用中间结果。普通关系表不能使用 `ON COMMIT`。


省略 `ON COMMIT` 时，全局临时表在事务提交后删除行：

```sql
CREATE GLOBAL TEMPORARY TABLE gtt_def (id INT);
INSERT INTO gtt_def VALUES (1);
COMMIT;
SELECT id FROM gtt_def;
DROP TABLE gtt_def;
```

下面的语句创建事务结束时保留行的全局临时表：

```sql
CREATE GLOBAL TEMPORARY TABLE ct_oc4 (id INT) ON COMMIT PRESERVE ROWS;
INSERT INTO ct_oc4 VALUES (1);
COMMIT;
SELECT id FROM ct_oc4;
DROP TABLE ct_oc4;
```

### column_name

列名。同一张表中列名必须唯一。未加引号的列名按大写保存。列名必须符合对象命名规则。

如果同时指定列清单和 `AS query`，列名个数必须与查询结果列数一致，并且此时不再为这些列单独指定数据类型。

加双引号的列名按原样保存，并且区分大小写。后续引用这些列时也必须加双引号。列名不能与同一张表中的其他列名重复。


下面的语句显式给出列名，并按列名查询：

```sql
CREATE TABLE ct_col2 (emp_id INT, emp_name VARCHAR2(20));
INSERT INTO ct_col2 (emp_id, emp_name) VALUES (1, 'A');
SELECT emp_id, emp_name FROM ct_col2;
DROP TABLE ct_col2;
```

### datatype

列的数据类型。可用类型见 [数据类型](../basic_elements/data_types.md)。字符列必须给出长度，例如 `VARCHAR2(100)`。`NUMBER` 可以省略精度。字符列最大长度为 8000。整数类型名后面可以写 `SIGNED` 或 `UNSIGNED`，例如 `INT SIGNED`、`INT UNSIGNED`。

建表时必须为每一列指定数据类型，除非使用 `AS query` 并且省略列定义、改由查询结果决定列类型。

数值列可以指定精度和小数位数。日期时间列可以保存日期、时间戳或带时区的时间戳。大对象列用于保存较长的字符或二进制数据。列类型决定后续插入值必须满足的转换规则。


下面的语句同时使用整数、字符、数值和日期列：

```sql
CREATE TABLE ct_type2 (id INT, name VARCHAR2(20), salary NUMBER(10, 2), hire_date DATE);
INSERT INTO ct_type2 VALUES (1, 'A', 1000.50, DATE '2020-03-08');
SELECT id, name, salary, hire_date FROM ct_type2;
DROP TABLE ct_type2;
```

### DEFAULT expr

插入时如果未提供该列值，使用默认表达式。默认表达式必须能转换成该列类型，并且结果长度不能超过列定义。

`ON UPDATE expr` 在更新行时重新计算该列。更新语句即使没有显式修改该列，也会按 `ON UPDATE` 表达式写入新值。

默认表达式可以使用常量、`SYSDATE` 这类函数。默认值保存在表定义中，不会改写已经存在的行。

默认值的长度不能超过列定义。`VARCHAR2(2)` 列不能把默认值写成 `'ABC'`。省略 `IF NOT EXISTS` 时，同一模式中再次创建同名表会报对象已存在。

插入时显式写出列值后，该列不再使用默认值。插入时写出 `DEFAULT`，该列使用默认表达式。`ON UPDATE` 只在更新时生效，插入时仍按 `DEFAULT` 或显式值写入。


下面的语句为列指定默认值，插入时省略该列：

```sql
CREATE TABLE ct_df4 (id INT, status VARCHAR2(10) DEFAULT 'NEW');
INSERT INTO ct_df4 (id) VALUES (1);
SELECT id, status FROM ct_df4;
SELECT COLUMN_NAME, DATA_DEFAULT FROM MY_TAB_COLUMNS WHERE TABLE_NAME = 'CT_DF4' ORDER BY COLUMN_ID;
DROP TABLE ct_df4;
```

### AUTO_INCREMENT 和 SERIAL

自增列。只支持 `INT` 和 `BIGINT`。一张表只支持一个自增列，并且该列必须是主键或唯一索引。

`SERIAL` 把列声明为自增列。插入时可以使用 `DEFAULT` 让数据库生成下一个值。表级 `AUTO_INCREMENT [=] integer` 指定自增起始值。

插入自增列时，可以省略该列，也可以写出 `DEFAULT`。显式插入一个更大的值后，后续自动生成的值从新的位置继续。自增列不能同时再声明为普通默认值列。

自增列只支持 `INT` 和 `BIGINT`。一张表只支持一个自增列，并且该列必须是主键或唯一索引。


下面的语句用 `SERIAL` 创建自增列，并插入两行：

```sql
CREATE TABLE ct_ser3 (id SERIAL PRIMARY KEY, name VARCHAR2(20));
INSERT INTO ct_ser3 (name) VALUES ('A');
INSERT INTO ct_ser3 (name) VALUES ('B');
SELECT id, name FROM ct_ser3 ORDER BY id;
SELECT COLUMN_NAME, AUTO_INCREMENT FROM MY_TAB_COLUMNS WHERE TABLE_NAME = 'CT_SER3' ORDER BY COLUMN_ID;
DROP TABLE ct_ser3;
```

### COMMENT

为列添加注释。注释文本用单引号括起。也可以在建表后使用 `COMMENT ON COLUMN`。注释保存在数据字典中，不参与查询计算。

列注释可通过 `MY_COL_COMMENTS` 查询。注释文本最大长度为 4000 字节。再次写入注释会覆盖原注释。

建表时写出的列注释与事后 `COMMENT ON COLUMN` 写入的注释保存在同一处。注释为空串时，可以清除已有注释。详见 [COMMENT](comment_on.md)。


下面的语句在建表时写入列注释，再从 `MY_COL_COMMENTS` 读取：

```sql
CREATE TABLE ct_cmt2 (id INT, name VARCHAR2(20) COMMENT 'employee name');
SELECT comments FROM my_col_comments WHERE table_name = 'CT_CMT2' AND column_name = 'NAME';
DROP TABLE ct_cmt2;
```

### COLLATE

指定列的排序规则。省略时使用表级排序规则；表级也省略时，使用数据库默认排序规则。排序规则配置会保存下来；数据比较、排序和分组仍按二进制字节处理。详见 [数据类型比较规则](../basic_elements/comparison_rules.md)。

排序规则名可以写成标识符或字符串，例如 `COLLATE UTF8_BIN` 或 `COLLATE 'UTF8_BIN'`。排序规则名使用 `UTF8_BIN` 或 `UTF8_GENERAL_CI`。列级 `COLLATE` 可以覆盖表级排序规则。表级 `COLLATE` 影响未单独指定排序规则的字符列。表级写法还可以写成 `COLLATE = UTF8_BIN`。

字符列还可以写出 `CHARACTER SET charset_name`。字符集名同样可以写成标识符或字符串，例如 `CHARACTER SET UTF8` 或 `CHARACTER SET 'UTF8'`。列级字符集使用 `CHARACTER SET` 关键字。


下面的语句为字符列指定排序规则，再插入和查询：

```sql
CREATE TABLE ct_colate2 (id INT, name VARCHAR2(20) COLLATE 'UTF8_BIN');
INSERT INTO ct_colate2 VALUES (1, 'A');
SELECT id, name FROM ct_colate2;
DROP TABLE ct_colate2;

CREATE TABLE ct_colate3 (id INT, name VARCHAR2(20) CHARACTER SET UTF8 COLLATE UTF8_GENERAL_CI);
INSERT INTO ct_colate3 VALUES (1, 'A');
SELECT id, name FROM ct_colate3;
DROP TABLE ct_colate3;

CREATE TABLE ct_colate4 (id INT, name VARCHAR2(20) CHARACTER SET 'UTF8');
INSERT INTO ct_colate4 VALUES (1, 'A');
SELECT id, name FROM ct_colate4;
DROP TABLE ct_colate4;
```

### 约束

列级约束写在列定义之后。表级约束写在列清单末尾，可以同时列出多列。

- `NULL`：列可以为空。省略空值约束时，列也可以为空。
- `NOT NULL`：列不能为空。`NOT NULL` 只能写在列定义之后。
- `UNIQUE`：列值或列组合必须唯一。空值不参与唯一比较。
- `PRIMARY KEY`：主键，等价于 `UNIQUE` 加 `NOT NULL`。一张表只能有一个主键。
- `CHECK`：行必须满足条件。`CHECK` 最多引用 16 个字段。条件为假时拒绝该行，条件为未知时该行可以通过检查。
- `REFERENCES` / `FOREIGN KEY`：外键。默认引用父表主键；父表没有主键时报错。`ON DELETE CASCADE` 在删除父行时删除子行。`ON DELETE SET NULL` 把子表外键列置空。省略 `ON DELETE` 时，如果仍有子行引用父行，删除父行失败。

启用唯一约束或主键时，数据库会创建相应索引。`USING INDEX` 可为该索引指定 `INITRANS`、`PCTFREE`、`TABLESPACE`、`LOCAL`、`PARALLEL`、`CRMODE` 或 `REVERSE`。写出约束名后，表级唯一约束或主键后面也可以直接写 `REVERSE` 或 `PARALLEL`。详见 [约束子句](../common_ddl_clauses/ddl_constraint.md)。

约束名省略时由数据库生成。同一张表中约束名必须唯一。表级 `PRIMARY KEY`、`UNIQUE`、`CHECK` 和 `FOREIGN KEY` 都可以省略约束名。

`CHECK` 条件为未知时，该行可以通过检查。因此 `CHECK (salary >= 0)` 允许 `salary` 为空的行写入。需要同时禁止空值时，再为该列声明 `NOT NULL`。

`USING INDEX` 可为唯一约束或主键对应的索引指定 `INITRANS`、`PCTFREE`、`TABLESPACE`、`LOCAL`、`PARALLEL`、`CRMODE` 或 `REVERSE`。列级主键后直接写 `USING INDEX` 时，需要先把主键写成表级约束。写出约束名后，表级主键或唯一约束后面也可以直接写 `REVERSE` 或 `PARALLEL`。

复合主键由多列共同保证唯一。任意一列都可以重复，但组合值不能重复。外键列的类型必须与被引用列兼容。父表必须已经存在。


下面的语句创建带主键、非空和检查约束的表：

```sql
CREATE TABLE ct_ck4 (
  id INT PRIMARY KEY,
  name VARCHAR2(20) NOT NULL,
  salary NUMBER,
  CONSTRAINT ck_ct_ck4 CHECK (salary IS NULL OR salary >= 0)
);
INSERT INTO ct_ck4 VALUES (1, 'A', 1000);
SELECT id, name, salary FROM ct_ck4;
DROP TABLE ct_ck4;
```

### AS query

用查询结果创建表并装入数据。查询返回的每一行都会插入新表。

- 省略列清单时，新表列名和类型取自查询结果。查询选择列表中的表达式应给出别名，否则列名可能不易使用。
- 写出列清单时，只指定列名，不指定数据类型，列数必须与查询结果一致。
- `AS query` 不能与带数据类型的列定义列表同时作为建表主体。
- 查询中引用的表必须已经存在，并且当前用户对这些表具有 `SELECT` 权限。
- 查询中可以写出 `DISTINCT`、连接、`WITH` 命名子查询、`UNION`、`GROUP BY`、`HAVING`、`ORDER BY` 和 `LIMIT`。

`CREATE TABLE ... AS` 属于 DDL，成功后隐式提交。

`AS query` 创建的表默认不继承源表的约束、索引和注释。需要这些对象时，建表后再用 `ALTER TABLE` 或 `CREATE INDEX` 补上。查询返回 0 行时，新表仍然创建成功，只是没有数据。

`AS query` 之前可以写出表空间、`PCTFREE`、`INITRANS`、`CACHE`、`CRMODE`、`FORMAT` 和 `LOGGING` 等表属性。全局临时表还可以在 `AS query` 之前写出 `ON COMMIT`。这些子句写在 `AS` 之前，不要写在查询之后。

### TABLESPACE

指定表存放的表空间。省略时使用用户默认表空间。表空间必须已经存在。分区表还可以在单个分区或子分区上指定 `TABLESPACE`，覆盖表级表空间。

当前用户必须具备使用该表空间的权限。指定不存在的表空间时，建表失败。分区级或子分区级 `TABLESPACE` 只影响该分区或子分区，其他分区仍使用表级表空间或各自指定的表空间。

普通用户通常把业务表放在 `USERS` 这类用户表空间中。系统表空间不作为普通业务表的默认存放位置。建表后如需把对象迁到其他表空间，使用相应维护语句。


下面的语句把表放到 `USERS` 表空间，再插入和查询：

```sql
CREATE TABLE ct_ts2 (id INT, name VARCHAR2(20)) TABLESPACE USERS;
INSERT INTO ct_ts2 VALUES (1, 'A');
SELECT id, name FROM ct_ts2;
DROP TABLE ct_ts2;
```

### PCTFREE、INITRANS、MAXTRANS

控制数据块预留空间和事务槽。

- `PCTFREE`：每个数据块为后续更新预留的空间百分比。取值 0 到 80，省略时默认 8。
- `INITRANS`：每个数据块初始事务槽数量。取值 1 到 255。省略时，普通用户表使用实例默认值，`SYS` 表默认 2。
- `MAXTRANS`：每个数据块允许的最大事务槽数量。取值 1 到 255。

分区定义中也可以指定 `PCTFREE` 和 `INITRANS`。详见 [物理属性子句](../common_ddl_clauses/ddl_physical_attributes_clause.md)。

`PCTFREE` 越大，块中为更新预留的空间越多，插入能使用的空间越少。并发更新同一数据块的事务较多时，可以适当增大 `INITRANS`。这些属性影响后续写入，不会改变表的逻辑结构。

### storage_clause

指定表的初始大小、后续扩展大小和最大大小。`INITIAL` 和 `NEXT` 只能在创建时指定。分区定义中也可以指定 `STORAGE`。详见 [存储子句](../common_ddl_clauses/ddl_storage_clause.md)。

`INITIAL` 最小 64K。`MAXSIZE` 最小 1M。`UNLIMITED` 表示不设用户指定上限。`MAXSIZE` 不能小于 `INITIAL`。建表后如需调整最大大小，使用 [ALTER TABLE](alter_table.md)。

存储子句只描述容量，不改变表的逻辑结构。指定存储参数后，仍可按普通方式插入和查询。


下面的语句指定初始大小和最大大小，再插入和查询：

```sql
CREATE TABLE ct_st2 (id INT) STORAGE (INITIAL 64K MAXSIZE 16M);
INSERT INTO ct_st2 VALUES (1);
SELECT id FROM ct_st2;
DROP TABLE ct_st2;
```

下面的语句同时指定后续扩展大小：

```sql
CREATE TABLE ct_stn (id INT) STORAGE (INITIAL 64K NEXT 64K MAXSIZE 16M);
INSERT INTO ct_stn VALUES (1);
SELECT id FROM ct_stn;
DROP TABLE ct_stn;
```

### LOGGING

`LOGGING` 按普通方式记录重做日志。省略时按 `LOGGING` 处理。建表后如需调整表的日志属性，使用 [ALTER TABLE](alter_table.md)。详见 [日志子句](../common_ddl_clauses/ddl_logging_clause.md)。

建表时可以显式写出 `LOGGING`。建表后打开 `NOLOGGING` 时，表必须为空。

`LOGGING` 不影响表中保存的业务数据。需要减少部分维护操作的日志量时，再按日志子句的限制调整。


下面的语句显式写出 `LOGGING`，再插入和查询：

```sql
CREATE TABLE ct_log2 (id INT) LOGGING;
INSERT INTO ct_log2 VALUES (1);
SELECT id FROM ct_log2;
DROP TABLE ct_log2;
```

### CRMODE

指定一致性读模式。`ROW` 按行构造一致性读，`PAGE` 按页构造一致性读。临时表使用 `ROW`。

省略时按默认一致性读模式处理。`CRMODE` 影响一致性读的构造方式，不改变表中保存的业务数据。

建表后查询仍按普通方式返回结果。需要按行构造一致性读时，写出 `CRMODE ROW`。需要按页构造一致性读时，写出 `CRMODE PAGE`。


下面的语句指定按行构造一致性读，再插入和查询：

```sql
CREATE TABLE ct_cr2 (id INT) CRMODE ROW;
INSERT INTO ct_cr2 VALUES (1);
SELECT id FROM ct_cr2;
DROP TABLE ct_cr2;
```

```sql
CREATE TABLE ct_crp (id INT) CRMODE PAGE;
INSERT INTO ct_crp VALUES (1);
SELECT id FROM ct_crp;
DROP TABLE ct_crp;
```

### FORMAT

指定行格式。`CSF` 使用紧凑行格式，`ASF` 使用对齐行格式。

行格式在建表时确定。后续查询和写入仍按普通方式进行。需要紧凑存储时使用 `CSF`。需要对齐存储时使用 `ASF`。

行格式不改变列定义和约束。建表后仍按普通 `INSERT`、`UPDATE`、`DELETE` 和 `SELECT` 访问该表。分区定义中也可以单独指定 `FORMAT CSF` 或 `FORMAT ASF`。


下面的语句指定紧凑行格式，再插入和查询：

```sql
CREATE TABLE ct_fmt2 (id INT, name VARCHAR2(20)) FORMAT CSF;
INSERT INTO ct_fmt2 VALUES (1, 'A');
SELECT id, name FROM ct_fmt2;
SELECT TABLE_NAME, ROW_FORMAT FROM MY_TABLES WHERE TABLE_NAME = 'CT_FMT2';
DROP TABLE ct_fmt2;
```

### APPENDONLY

打开或关闭追加写属性。`ON` 打开后，表按追加写方式组织。后续也可以用 [ALTER TABLE](alter_table.md) 修改该属性。

省略时按关闭追加写处理。追加写属性影响后续写入组织方式。建表后可以再打开或关闭该属性。

追加写属性不改变已有行的可见内容。后续写入按当前追加写属性组织。


下面的语句打开追加写属性，再插入和查询：

```sql
CREATE TABLE ct_app2 (id INT) APPENDONLY ON;
INSERT INTO ct_app2 VALUES (1);
SELECT id FROM ct_app2;
SELECT TABLE_NAME, APPENDONLY FROM MY_TABLES WHERE TABLE_NAME = 'CT_APP2';
DROP TABLE ct_app2;
```

### COMPRESS / NOCOMPRESS

`COMPRESS` 启用表压缩。可以写成 `COMPRESS FOR ALL OPERATIONS` 或 `COMPRESS FOR DIRECT_LOAD OPERATIONS`。压缩表必须是堆表，并且所在表空间是用户位图表空间。可用 `CREATE TABLESPACE ... EXTENT AUTOALLOCATE` 创建这类表空间。`NOCOMPRESS` 关闭压缩。

`COMPRESS FOR ALL OPERATIONS` 对普通写入也启用压缩。`COMPRESS FOR DIRECT_LOAD OPERATIONS` 主要在直接装载时压缩。分区表可以在表级或单个分区上指定 `COMPRESS`。临时表按临时表规则创建。


压缩表需要用户位图表空间。普通堆表可以显式写出 `NOCOMPRESS`：

```sql
CREATE TABLE ct_nc2 (id INT) NOCOMPRESS;
INSERT INTO ct_nc2 VALUES (1);
SELECT id FROM ct_nc2;
DROP TABLE ct_nc2;
```

### CACHE / NOCACHE

指定表数据的缓存属性。建表时可以写出 `CACHE` 或 `NOCACHE`。

`CACHE` 表示该表适合保留在缓存中。`NOCACHE` 表示该表不按优先缓存处理。这两个关键字都可以与其他表属性一起写出。

缓存属性不改变查询返回的逻辑结果。频繁访问的小表可以写出 `CACHE`。不希望按优先缓存处理时，写出 `NOCACHE`。


下面的语句指定 `NOCACHE`，再插入和查询：

```sql
CREATE TABLE ct_cache2 (id INT) NOCACHE;
INSERT INTO ct_cache2 VALUES (1);
SELECT id FROM ct_cache2;
DROP TABLE ct_cache2;
```

### LOB

为大对象列指定存储属性。

- `TABLESPACE`：大对象数据存放的表空间。
- `ENABLE STORAGE IN ROW`：较小的大对象值可以保存在行内。
- `DISABLE STORAGE IN ROW`：大对象值保存在行外。

`LOB` 子句中的列必须是大对象列。`STORE AS` 后面可以写出大对象段名。省略段名时，由数据库生成段名。

一张表有多个大对象列时，可以为每个大对象列分别写出 `LOB` 子句，也可以在同一个 `LOB` 子句中列出多列。大对象表空间必须已经存在。行内存储适合较小的大对象值。行外存储把大对象值保存在行外。


下面的语句创建大对象列，并指定行内存储：

```sql
CREATE TABLE ct_lob4 (id INT, doc CLOB) LOB (doc) STORE AS (ENABLE STORAGE IN ROW);
INSERT INTO ct_lob4 VALUES (1, 'abc');
SELECT id, LENGTH(doc) FROM ct_lob4;
DROP TABLE ct_lob4;
```

大对象列名和所属表空间可以从 `MY_LOBS` 读取。

```sql
CREATE TABLE lob_d (id INT, doc CLOB) LOB (doc) STORE AS (ENABLE STORAGE IN ROW);
SELECT TABLE_NAME, COLUMN_NAME, TABLESPACE_NAME FROM MY_LOBS WHERE TABLE_NAME = 'LOB_D';
DROP TABLE lob_d;
```

下面的语句为大对象段指定名称，并同时为两个大对象列指定存储属性：

```sql
CREATE TABLE ct_lobn (id INT, doc CLOB, img BLOB)
  LOB (doc) STORE AS ct_lobn_doc (TABLESPACE USERS ENABLE STORAGE IN ROW)
  LOB (img) STORE AS ct_lobn_img (DISABLE STORAGE IN ROW);
INSERT INTO ct_lobn VALUES (1, 'abc', X'4142');
SELECT id, LENGTH(doc) FROM ct_lobn;
DROP TABLE ct_lobn;
```

```sql
CREATE TABLE ct_lobm (id INT, d1 CLOB, d2 CLOB)
  LOB (d1, d2) STORE AS (ENABLE STORAGE IN ROW);
INSERT INTO ct_lobm VALUES (1, 'a', 'b');
SELECT id, LENGTH(d1), LENGTH(d2) FROM ct_lobm;
DROP TABLE ct_lobm;
```

### AUTO_INCREMENT

指定自增列的起始值。该表必须已经定义自增列。

起始值必须是整数。省略时，自增列从默认起点开始生成。表级 `AUTO_INCREMENT` 与列级 `SERIAL` 或 `AUTO_INCREMENT` 一起使用。

一张表只支持一个自增列，并且该列必须是主键或唯一索引。插入时可以省略该列，也可以写出 `DEFAULT`。


下面的语句指定自增起始值，再插入两行：

```sql
CREATE TABLE ct_ai2 (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR2(20)) AUTO_INCREMENT = 10;
INSERT INTO ct_ai2 (name) VALUES ('A');
INSERT INTO ct_ai2 (name) VALUES ('B');
SELECT id, name FROM ct_ai2 ORDER BY id;
DROP TABLE ct_ai2;
```

### CHARACTER SET / CHARSET / COLLATE

指定表的默认字符集或排序规则。列级 `COLLATE` 可以覆盖表级排序规则。排序规则配置会保存下来；数据比较、排序和分组仍按二进制字节处理。

`CHARACTER SET` 和 `CHARSET` 等价。表级字符集影响该表字符列的默认字符集。表级排序规则影响未单独指定排序规则的字符列。

表级字符集名和排序规则名都可以写成标识符或字符串。表级字符集还可以写成 `CHARACTER SET = UTF8`、`CHARSET = 'UTF8'` 或 `DEFAULT CHARSET = UTF8`。表级排序规则还可以写成 `COLLATE = UTF8_BIN` 或 `COLLATE = 'UTF8_BIN'`。列级规则与表级规则同时存在时，列级规则优先。


下面的语句为表指定排序规则，再插入和查询：

```sql
CREATE TABLE ct_cs3 (id INT, name VARCHAR2(20)) COLLATE UTF8_BIN;
INSERT INTO ct_cs3 VALUES (1, 'A');
SELECT id, name FROM ct_cs3;
DROP TABLE ct_cs3;
```

下面的语句为表指定默认字符集，再插入和查询：

```sql
CREATE TABLE ct_cs4 (id INT, name VARCHAR2(20)) DEFAULT CHARACTER SET UTF8;
INSERT INTO ct_cs4 VALUES (1, 'A');
SELECT id, name FROM ct_cs4;
DROP TABLE ct_cs4;

CREATE TABLE ct_cs5 (id INT, name VARCHAR2(20)) CHARSET UTF8;
DROP TABLE ct_cs5;

CREATE TABLE ct_cs4b (id INT, name VARCHAR2(20)) DEFAULT CHARACTER SET 'UTF8';
DROP TABLE ct_cs4b;

CREATE TABLE ct_cs5b (id INT, name VARCHAR2(20)) CHARSET 'UTF8';
DROP TABLE ct_cs5b;

CREATE TABLE ct_colb (id INT, name VARCHAR2(20)) COLLATE = 'UTF8_BIN';
DROP TABLE ct_colb;

CREATE TABLE ct_cseq (id INT, name VARCHAR2(20)) CHARACTER SET = UTF8;
DROP TABLE ct_cseq;

CREATE TABLE ct_cseq2 (id INT, name VARCHAR2(20)) CHARSET = 'UTF8';
DROP TABLE ct_cseq2;

CREATE TABLE ct_cseq3 (id INT, name VARCHAR2(20)) DEFAULT CHARSET = UTF8;
DROP TABLE ct_cseq3;
```

### ORGANIZATION EXTERNAL

创建外部表。外部表不在数据库内部保存业务数据，查询时从外部文件读取。

- `TYPE loader`：使用加载器方式读取文件。省略 `TYPE` 时按加载器处理。
- `DIRECTORY`：目录对象名。目录对象必须已经存在。
- `ACCESS PARAMETERS`：指定记录分隔符和字段分隔符。写出该子句时，必须同时写出 `RECORDS DELIMITED BY` 和 `FIELDS TERMINATED BY`。记录分隔符可以是 `NEWLINE`，也可以是长度为 1 的字符。字段分隔符必须是长度为 1 的字符。省略该子句时，按换行分隔记录、按逗号分隔字段处理。
- `LOCATION`：外部文件名。文件名用单引号括起，不要再加括号。

指定 `ORGANIZATION EXTERNAL` 后，不再使用普通表的物理属性和表属性子句。外部表不能使用 `ALTER TABLE`。

外部表的列定义必须与外部文件中的字段对应。目录对象只在创建节点有效。外部文件必须对数据库进程可读。查询外部表时，数据库按访问参数解析文件内容。

### PARTITION BY

把表数据按分区键拆到多个分区中。插入时，数据库按分区键把行放入对应分区。查询时，可以用 `PARTITION (partition_name)` 只读取指定分区。

- `RANGE`：按分区键值范围划分。每个分区用 `VALUES LESS THAN` 指定上界，最后一个分区可以使用 `MAXVALUE`。插入值必须落入某个分区，否则失败。新分区的上界必须大于已有分区上界。
- `LIST`：按分区键的离散值划分。可以使用 `DEFAULT` 接收未列出的值。同一个值不能出现在两个分区中。
- `HASH`：按分区键哈希值划分。可以列出分区名，也可以用 `PARTITIONS integer` 指定分区数量。`PARTITIONS integer` 后面可以写 `STORE IN (tablespace_name [, ...])`，把生成的哈希分区依次放到指定表空间。

分区键可以是一列，也可以是多列。多列范围分区的 `VALUES LESS THAN` 按列顺序写出同等数量的上界。多列列表分区的每个列表值写成元组，例如 `((1, 'A'), (2, 'B'))`。`INTERVAL` 只支持单列分区键。

分区名在同一张表中必须唯一。每个分区可以单独指定 `TABLESPACE`、`PCTFREE`、`INITRANS`、`STORAGE`、`FORMAT` 和 `COMPRESS`。子分区可以单独指定 `TABLESPACE`。

分区键必须是表中的列。范围分区的上界按分区键类型比较。列表分区的 `DEFAULT` 分区接收未列出的值。哈希分区按分区键哈希值把行分配到各个分区。`PARTITIONS integer` 和显式分区名列表不要混用。


下面的语句创建范围分区表，并分别读取两个分区：

```sql
CREATE TABLE ct_pb4 (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO ct_pb4 VALUES (1, 'A');
INSERT INTO ct_pb4 VALUES (12, 'B');
SELECT id, name FROM ct_pb4 PARTITION (p1);
SELECT id, name FROM ct_pb4 PARTITION (p2);
DROP TABLE ct_pb4;
```

### INTERVAL

只用于范围分区。写出 `INTERVAL (interval_expr)` 后，插入值超出当前最大上界时，数据库按该间隔自动增加分区。间隔表达式通常使用 `NUMTOYMINTERVAL` 或 `NUMTODSINTERVAL`。关闭自动间隔分区使用 [ALTER TABLE](alter_table.md) 的 `SET INTERVAL ()`。

间隔分区表至少要先定义一个范围分区。自动增加的分区名由数据库生成。当前最大上界已经是 `MAXVALUE` 时，不能再按间隔自动增加分区。

间隔分区适合按固定时间间隔持续写入的表。关闭间隔后，插入超出当前最大上界的值会失败。已经自动增加的分区不会因为关闭间隔而被删除。

`INTERVAL` 后面可以写 `STORE IN (TABLESPACE tablespace_name)`，指定自动增加的分区所在表空间。`INTERVAL` 只支持单列分区键。


下面的语句创建间隔分区表，并插入一行：

```sql
CREATE TABLE ct_iv3 (id INT, hire_date DATE)
PARTITION BY RANGE (hire_date)
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
  PARTITION p0 VALUES LESS THAN (DATE '2020-02-01')
);
INSERT INTO ct_iv3 VALUES (1, DATE '2020-01-15');
SELECT id, hire_date FROM ct_iv3;
DROP TABLE ct_iv3;
```

### 为间隔分区和哈希子分区指定 STORE IN

```sql
CREATE TABLE ct_isi13 (dt DATE)
PARTITION BY RANGE (dt)
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) STORE IN (TABLESPACE USERS) (
  PARTITION p0 VALUES LESS THAN (DATE '2020-02-01')
);
INSERT INTO ct_isi13 VALUES (DATE '2020-01-15');
INSERT INTO ct_isi13 VALUES (DATE '2020-02-15');
SELECT dt FROM ct_isi13 ORDER BY dt;
DROP TABLE ct_isi13;
```

```sql
CREATE TABLE ct_sis13 (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) SUBPARTITIONS 2 STORE IN (USERS) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO ct_sis13 VALUES (1, 1);
SELECT id, c1 FROM ct_sis13;
DROP TABLE ct_sis13;
```


关闭自动间隔分区后，还可以用 [ALTER TABLE](alter_table.md) 的 `SET INTERVAL (interval_expr)` 重新打开。

### SUBPARTITION BY

在范围分区或列表分区下再划分子分区。子分区用于把单个分区内的数据继续拆开。哈希分区表不能再划分子分区。

- `SUBPARTITION BY RANGE (column [, column]...)`：按子分区键值范围划分。每个子分区用 `VALUES LESS THAN` 指定上界，最后一个子分区可以使用 `MAXVALUE`。
- `SUBPARTITION BY LIST (column [, column]...)`：按子分区键的离散值划分。可以使用 `DEFAULT` 接收未列出的值。同一个值不能出现在两个子分区中。
- `SUBPARTITION BY HASH (column [, column]...)`：按子分区键哈希值划分。`SUBPARTITIONS integer` 指定每个分区下的子分区数量。省略时，每个分区按实现默认数量划分子分区。`SUBPARTITIONS integer` 后面可以写 `STORE IN (tablespace_name [, ...])`，把生成的哈希子分区依次放到指定表空间。
- 范围子分区和列表子分区必须在每个分区定义后写出子分区清单。哈希子分区可以写出显式子分区名，也可以只写 `SUBPARTITIONS integer`。
- 显式子分区名和 `SUBPARTITIONS integer` 不要混用。需要固定子分区名时，使用显式列表。同一张表中的子分区名必须唯一。

复合分区表的后续维护见 [ALTER TABLE](alter_table.md)。查询指定子分区见 [SELECT](select.md)。

子分区键必须是表中的列，也可以写成多列。多列范围子分区的上界按列顺序写出。多列列表子分区的每个列表值写成元组。查询时可以用 `SUBPARTITION (subpartition_name)` 只读取指定子分区。复合分区表增加分区时，新分区继承表级子分区定义；也可以在 `ADD PARTITION` 后显式写出该分区的子分区清单。

### 事务

`CREATE TABLE` 属于 DDL，成功后隐式提交当前事务。数据库重启回滚期间不能执行该语句。

建表成功后，不能回滚到建表前的状态。建表前尚未提交的 DML 也会一并提交。建表失败时，该语句不会留下半成品表定义。建表成功后，后续语句可以立即向该表插入和查询。

## 示例

### 创建关系表

下面的语句创建带主键和非空约束的关系表：

```sql
CREATE TABLE employees (
  id INT PRIMARY KEY,
  name VARCHAR2(100) NOT NULL,
  salary NUMBER(10, 2),
  dept_id INT
);
```

### 创建带默认值、更新默认值和检查约束的表

```sql
CREATE TABLE emp_check (
  id INT CONSTRAINT pk_emp_check PRIMARY KEY,
  status CHAR(1) DEFAULT 'A',
  salary NUMBER(10, 2),
  updated DATE DEFAULT SYSDATE ON UPDATE SYSDATE,
  CONSTRAINT ck_emp_salary CHECK (salary >= 0)
);
INSERT INTO emp_check (id, salary) VALUES (1, 1000);
UPDATE emp_check SET salary = 1200 WHERE id = 1;
DROP TABLE emp_check;
```

插入时省略 `status`，该列使用默认值 `'A'`。更新 `salary` 后，`updated` 按 `ON UPDATE` 表达式重算。

### 用查询创建表

```sql
CREATE TABLE emp_copy AS SELECT id, name FROM employees;
CREATE TABLE emp_alias (eid, nm) AS SELECT id, name FROM employees;
DROP TABLE emp_alias;
DROP TABLE emp_copy;
DROP TABLE employees;
```


下面的语句用查询结果创建表：

```sql
CREATE TABLE ct_as_src3 (id INT, name VARCHAR2(20));
INSERT INTO ct_as_src3 VALUES (1, 'A');
CREATE TABLE ct_as3 AS SELECT id, name FROM ct_as_src3;
SELECT id, name FROM ct_as3;
DROP TABLE ct_as3;
DROP TABLE ct_as_src3;
```

### 创建带外键的表

```sql
CREATE TABLE dept (
  dept_id INT PRIMARY KEY,
  dname VARCHAR2(20)
);
CREATE TABLE emp_fk (
  id INT PRIMARY KEY,
  dept_id INT REFERENCES dept(dept_id) ON DELETE CASCADE
);
DROP TABLE emp_fk;
DROP TABLE dept;
```

### 创建自增列表

```sql
CREATE TABLE emp_seq (
  id SERIAL PRIMARY KEY,
  name VARCHAR2(20)
);
INSERT INTO emp_seq (name) VALUES ('A');
INSERT INTO emp_seq VALUES (DEFAULT, 'B');
DROP TABLE emp_seq;
```

### 指定自增起始值

```sql
CREATE TABLE emp_ai (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR2(20)
) AUTO_INCREMENT = 10;
INSERT INTO emp_ai (name) VALUES ('A');
SELECT id, name FROM emp_ai;
DROP TABLE emp_ai;
```

起始值指定为 10 后，第一行自动生成的 `id` 为 10。

### 创建范围分区表

下面的语句创建按 `id` 范围分区的表，并为分区指定表空间和 `PCTFREE`：

```sql
CREATE TABLE part_demo (id INT, c1 VARCHAR2(10))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10) TABLESPACE USERS PCTFREE 10,
  PARTITION p2 VALUES LESS THAN (20),
  PARTITION p3 VALUES LESS THAN (MAXVALUE)
);
INSERT INTO part_demo VALUES (12, 'A');
SELECT * FROM part_demo PARTITION (p2);
DROP TABLE part_demo;
```

分区还可以单独指定 `INITRANS`、`STORAGE` 和 `FORMAT`：

```sql
CREATE TABLE part_attr12 (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10) INITRANS 4 STORAGE (MAXSIZE 32M) FORMAT CSF,
  PARTITION p2 VALUES LESS THAN (20) INITRANS 2 FORMAT ASF
);
INSERT INTO part_attr12 VALUES (1, 'A');
INSERT INTO part_attr12 VALUES (12, 'B');
SELECT id, name FROM part_attr12 ORDER BY id;
DROP TABLE part_attr12;
```

### 创建列表分区表和哈希分区表

```sql
CREATE TABLE part_list (id INT, c1 VARCHAR2(10))
PARTITION BY LIST (id) (
  PARTITION p1 VALUES (1, 2),
  PARTITION p2 VALUES (3, 4),
  PARTITION p_other VALUES (DEFAULT)
);
CREATE TABLE part_hash (id INT)
PARTITION BY HASH (id) PARTITIONS 4;
CREATE TABLE part_hash_store (id INT)
PARTITION BY HASH (id) PARTITIONS 4 STORE IN (USERS);
INSERT INTO part_hash_store VALUES (1);
SELECT id FROM part_hash_store;
DROP TABLE part_hash_store;
CREATE TABLE part_hash_named (id INT)
PARTITION BY HASH (id) (
  PARTITION p1,
  PARTITION p2
);

CREATE TABLE part_list_comp (id INT, c1 INT)
PARTITION BY LIST (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES (1, 2)
    (SUBPARTITION s1, SUBPARTITION s2),
  PARTITION p2 VALUES (DEFAULT)
    (SUBPARTITION s3, SUBPARTITION s4)
);
INSERT INTO part_list_comp VALUES (1, 1);
SELECT id, c1 FROM part_list_comp SUBPARTITION (s1);
DROP TABLE part_list_comp;
DROP TABLE part_hash_named;
DROP TABLE part_hash;
DROP TABLE part_list;
```

哈希分区可以指定分区数量，也可以显式列出分区名。

### 创建间隔分区表和复合分区表

```sql
CREATE TABLE part_interval (dt DATE, c1 VARCHAR2(10))
PARTITION BY RANGE (dt)
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
  PARTITION p0 VALUES LESS THAN (DATE '2020-01-01')
);
INSERT INTO part_interval VALUES (DATE '2020-02-15', 'A');

CREATE TABLE part_comp (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) SUBPARTITIONS 2 (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);

CREATE TABLE part_comp_named (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2),
  PARTITION p2 VALUES LESS THAN (20)
    (SUBPARTITION sp3, SUBPARTITION sp4)
);
INSERT INTO part_comp_named VALUES (1, 1);
SELECT id, c1 FROM part_comp_named SUBPARTITION (sp1);
DROP TABLE part_comp_named;
DROP TABLE part_comp;
DROP TABLE part_interval;
```

间隔分区表插入超出当前上界的日期后，数据库按月间隔自动增加分区。

### 创建范围子分区表和列表子分区表

```sql
CREATE TABLE part_rr (id INT, dt DATE)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-02-01'),
     SUBPARTITION sp2 VALUES LESS THAN (DATE '2020-03-01')),
  PARTITION p2 VALUES LESS THAN (20)
    (SUBPARTITION sp3 VALUES LESS THAN (DATE '2020-02-01'),
     SUBPARTITION sp4 VALUES LESS THAN (DATE '2020-03-01'))
);
INSERT INTO part_rr VALUES (1, DATE '2020-01-15');
INSERT INTO part_rr VALUES (1, DATE '2020-02-15');
SELECT id, dt FROM part_rr SUBPARTITION (sp1);
SELECT id, dt FROM part_rr SUBPARTITION (sp2);

CREATE TABLE part_rl (id INT, region VARCHAR2(10))
PARTITION BY RANGE (id)
SUBPARTITION BY LIST (region) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION lp1 VALUES ('EAST'),
     SUBPARTITION lp2 VALUES ('WEST'),
     SUBPARTITION lp3 VALUES (DEFAULT)),
  PARTITION p2 VALUES LESS THAN (20)
    (SUBPARTITION lp4 VALUES ('EAST'),
     SUBPARTITION lp5 VALUES ('WEST'),
     SUBPARTITION lp6 VALUES (DEFAULT))
);
INSERT INTO part_rl VALUES (1, 'EAST');
INSERT INTO part_rl VALUES (1, 'NORTH');
SELECT id, region FROM part_rl SUBPARTITION (lp1);
SELECT id, region FROM part_rl SUBPARTITION (lp3);

CREATE TABLE part_lr (id INT, dt DATE)
PARTITION BY LIST (id)
SUBPARTITION BY RANGE (dt) (
  PARTITION p1 VALUES (1, 2)
    (SUBPARTITION s1 VALUES LESS THAN (DATE '2020-02-01'),
     SUBPARTITION s2 VALUES LESS THAN (MAXVALUE)),
  PARTITION p2 VALUES (DEFAULT)
    (SUBPARTITION s3 VALUES LESS THAN (DATE '2020-02-01'),
     SUBPARTITION s4 VALUES LESS THAN (MAXVALUE))
);
INSERT INTO part_lr VALUES (1, DATE '2020-01-15');
SELECT id, dt FROM part_lr SUBPARTITION (s1);

CREATE TABLE part_ll (id INT, region VARCHAR2(10))
PARTITION BY LIST (id)
SUBPARTITION BY LIST (region) (
  PARTITION p1 VALUES (1)
    (SUBPARTITION a1 VALUES ('EAST'),
     SUBPARTITION a2 VALUES (DEFAULT)),
  PARTITION p2 VALUES (DEFAULT)
    (SUBPARTITION a3 VALUES ('EAST'),
     SUBPARTITION a4 VALUES (DEFAULT))
);
INSERT INTO part_ll VALUES (1, 'EAST');
SELECT id, region FROM part_ll SUBPARTITION (a1);
DROP TABLE part_ll;
DROP TABLE part_lr;
DROP TABLE part_rl;
DROP TABLE part_rr;
```

范围子分区按子分区键上界接收行。列表子分区按离散值接收行，`DEFAULT` 子分区接收未列出的值。

### 创建全局临时表

下面的语句分别创建事务提交后删除数据和保留数据的全局临时表：

```sql
CREATE GLOBAL TEMPORARY TABLE gtt_del (id INT) ON COMMIT DELETE ROWS;
INSERT INTO gtt_del VALUES (1);
COMMIT;
SELECT * FROM gtt_del;
DROP TABLE gtt_del;

CREATE GLOBAL TEMPORARY TABLE gtt_demo (id INT) ON COMMIT PRESERVE ROWS;
INSERT INTO gtt_demo VALUES (1);
COMMIT;
SELECT * FROM gtt_demo;
DROP TABLE gtt_demo;
```

`ON COMMIT DELETE ROWS` 的临时表在提交后不再保留刚才插入的行。`ON COMMIT PRESERVE ROWS` 的临时表在提交后仍可查到这些行。

### 指定物理属性和存储参数

下面的语句创建表时指定表空间、物理属性和存储参数：

```sql
CREATE TABLE t_attr_ex (id INT, name VARCHAR2(20))
  TABLESPACE USERS
  PCTFREE 10
  INITRANS 2
  MAXTRANS 255
  STORAGE (INITIAL 64K MAXSIZE UNLIMITED);
DROP TABLE t_attr_ex;
```

### 指定日志、行格式、一致性读和追加写属性

```sql
CREATE TABLE t_log (id INT) LOGGING;
CREATE TABLE t_fmt (id INT) FORMAT CSF;
CREATE TABLE t_crm (id INT) CRMODE ROW;
CREATE TABLE t_app (id INT) APPENDONLY ON;
CREATE TABLE t_cache (id INT) CACHE;
CREATE TABLE t_nocache (id INT) NOCACHE;
DROP TABLE t_nocache;
DROP TABLE t_cache;
DROP TABLE t_app;
DROP TABLE t_crm;
DROP TABLE t_fmt;
DROP TABLE t_log;
```

这些属性可以在建表时写出。建表后如需调整日志属性或追加写属性，使用 [ALTER TABLE](alter_table.md)。

### 指定列排序规则

```sql
CREATE TABLE t_collate (
  id INT,
  name VARCHAR2(20) COLLATE UTF8_BIN
);
INSERT INTO t_collate VALUES (1, 'A');
SELECT id, name FROM t_collate;
DROP TABLE t_collate;
```

列级排序规则会保存到表定义中。比较、排序和分组仍按二进制字节处理。

### 创建压缩表和大对象表

```sql
CREATE TABLESPACE ts_compress DATAFILE '+vg1/ts_compress.dat' SIZE 16M EXTENT AUTOALLOCATE;
CREATE TABLE t_compress (id INT, name VARCHAR2(20)) TABLESPACE ts_compress COMPRESS;
CREATE TABLE t_compress_all (id INT) TABLESPACE ts_compress COMPRESS FOR ALL OPERATIONS;
CREATE TABLE t_compress_dl (id INT) TABLESPACE ts_compress COMPRESS FOR DIRECT_LOAD OPERATIONS;
CREATE TABLE t_lob (id INT, content CLOB)
  LOB (content) STORE AS (TABLESPACE USERS DISABLE STORAGE IN ROW);
CREATE TABLE t_lob_in (id INT, content CLOB)
  LOB (content) STORE AS (ENABLE STORAGE IN ROW);
DROP TABLE t_lob_in;
DROP TABLE t_lob;
DROP TABLE t_compress_dl;
DROP TABLE t_compress_all;
DROP TABLE t_compress;
DROP TABLESPACE ts_compress INCLUDING CONTENTS AND DATAFILES;
```

### 表已存在时不报错

```sql
CREATE TABLE ct_if (id INT);
CREATE TABLE IF NOT EXISTS ct_if (id INT, name VARCHAR2(20));
DROP TABLE ct_if;
```

`IF NOT EXISTS` 在表已存在时不重建表，也不修改已有列定义。

### 删除父行时把外键置空

```sql
CREATE TABLE dept_sn (dept_id INT PRIMARY KEY);
CREATE TABLE emp_sn (
  id INT PRIMARY KEY,
  dept_id INT REFERENCES dept_sn(dept_id) ON DELETE SET NULL
);
INSERT INTO dept_sn VALUES (10);
INSERT INTO emp_sn VALUES (1, 10);
DELETE FROM dept_sn WHERE dept_id = 10;
SELECT id, dept_id FROM emp_sn;
DROP TABLE emp_sn;
DROP TABLE dept_sn;
```

删除父行后，子表外键列变为空。

### 检查约束允许空值

```sql
CREATE TABLE ck_n (
  id INT,
  salary NUMBER,
  CONSTRAINT ck_n_sal CHECK (salary >= 0)
);
INSERT INTO ck_n VALUES (1, NULL);
SELECT id, salary FROM ck_n;
DROP TABLE ck_n;
```

`salary` 为空时，`salary >= 0` 为未知，该行可以通过检查。

### 默认值超过列长度时创建失败

```sql
-- CREATE TABLE ct_def (id INT, name VARCHAR2(2) DEFAULT 'ABC');
```

默认值 `'ABC'` 长度为 3，超过 `VARCHAR2(2)`，建表失败。

### 省略 IF NOT EXISTS 时同名表会报错

```sql
CREATE TABLE ct_dup (id INT);
-- CREATE TABLE ct_dup (id INT);
DROP TABLE ct_dup;
```

### 为表级主键指定索引属性

```sql
CREATE TABLE ct_ui (
  id INT,
  CONSTRAINT pk_ct_ui PRIMARY KEY (id) USING INDEX INITRANS 2 PCTFREE 10
);
DROP TABLE ct_ui;
```

### 为表级主键指定反向键索引

```sql
CREATE TABLE ct_rv (
  id INT,
  CONSTRAINT pk_ct_rv PRIMARY KEY (id) USING INDEX REVERSE
);
INSERT INTO ct_rv VALUES (1);
SELECT id FROM ct_rv;
DROP TABLE ct_rv;
```

### 为分区表主键创建本地索引

```sql
CREATE TABLE ct_locpk (id INT, CONSTRAINT pk_ct_locpk PRIMARY KEY (id) USING INDEX LOCAL)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO ct_locpk VALUES (1);
SELECT id FROM ct_locpk PARTITION (p1);
DROP TABLE ct_locpk;
```

### 创建带列注释的表

```sql
CREATE TABLE t_comment (
  id INT COMMENT '员工编号',
  name VARCHAR2(20) COMMENT '员工姓名'
);
DROP TABLE t_comment;
```

### 创建外部表

下面的语句创建目录对象和外部表，再查询外部文件中的行。目录路径必须事先存在，属主为数据库安装用户，权限为 700。外部文件放在该目录中。

```sql
CREATE DIRECTORY dir_ext AS '/tmp/dir_demo_ograc';
CREATE TABLE ext_demo (id INT, name VARCHAR2(20))
  ORGANIZATION EXTERNAL (
    TYPE loader
    DIRECTORY dir_ext
    ACCESS PARAMETERS (
      RECORDS DELIMITED BY NEWLINE
      FIELDS TERMINATED BY ','
    )
    LOCATION 'ext_demo.dat'
  );
SELECT id, name FROM ext_demo ORDER BY id;
SELECT TABLE_NAME, TABLE_TYPE FROM MY_TABLES WHERE TABLE_NAME = 'EXT_DEMO';
DROP TABLE ext_demo;
DROP DIRECTORY dir_ext;
```

### 唯一约束允许多个空值

```sql
CREATE TABLE ct_uk (id INT, code VARCHAR2(10), CONSTRAINT uk_ct_uk UNIQUE (code));
INSERT INTO ct_uk VALUES (1, NULL);
INSERT INTO ct_uk VALUES (2, NULL);
INSERT INTO ct_uk VALUES (3, 'A');
SELECT id, code FROM ct_uk ORDER BY id;
DROP TABLE ct_uk;
```

唯一约束中的空值不参与重复判断。多行 `code` 为空时可以同时存在。

### 检查约束拒绝违规行

```sql
CREATE TABLE ct_ck (id INT, salary NUMBER CHECK (salary >= 0));
INSERT INTO ct_ck VALUES (1, 100);
-- INSERT INTO ct_ck VALUES (2, -1);
DROP TABLE ct_ck;
```

`salary` 为 `-1` 时，检查条件为假，插入失败。

### 列表分区接收未列出的值

```sql
CREATE TABLE ct_list_def (id INT)
PARTITION BY LIST (id) (
  PARTITION p1 VALUES (1, 2),
  PARTITION p_other VALUES (DEFAULT)
);
INSERT INTO ct_list_def VALUES (1);
INSERT INTO ct_list_def VALUES (9);
SELECT id FROM ct_list_def PARTITION (p_other);
DROP TABLE ct_list_def;
```

未出现在其他分区中的值进入 `DEFAULT` 分区。

### 主键拒绝重复值

```sql
CREATE TABLE ct_pk (id INT PRIMARY KEY);
INSERT INTO ct_pk VALUES (1);
-- INSERT INTO ct_pk VALUES (1);
DROP TABLE ct_pk;
```

主键列不能重复。再次插入相同键值时失败。

### 非空列拒绝空值

```sql
CREATE TABLE ct_nn (id INT NOT NULL);
INSERT INTO ct_nn VALUES (1);
-- INSERT INTO ct_nn VALUES (NULL);
DROP TABLE ct_nn;
```

`NOT NULL` 列不能写入空值。

### 显式声明可空列

```sql
CREATE TABLE ct_null3 (id INT NULL, name VARCHAR2(20) NULL);
INSERT INTO ct_null3 VALUES (NULL, NULL);
SELECT id, name FROM ct_null3;
DROP TABLE ct_null3;
```

写出 `NULL` 与省略空值约束的效果相同，列都可以写入空值。

### 范围分区拒绝未落入任何分区的值

```sql
CREATE TABLE ct_rng (id INT) PARTITION BY RANGE (id) (PARTITION p1 VALUES LESS THAN (10));
INSERT INTO ct_rng VALUES (1);
-- INSERT INTO ct_rng VALUES (12);
DROP TABLE ct_rng;
```

插入值必须落入某个分区。`12` 超出当前最大上界时，插入失败。

### 使用限制

创建表时，下列限制经常导致语句失败：

- 同一模式中，表名不能与已有表或视图同名。省略 `IF NOT EXISTS` 时，同名对象会报错。
- 一张表只能有一个主键，也只能有一个自增列。自增列只支持 `INT` 和 `BIGINT`，并且必须是主键或唯一索引。
- `CHECK` 最多引用 16 个字段。
- 外键默认引用父表主键。父表没有主键时报错。
- `AS query` 不能与带数据类型的列定义列表同时作为建表主体。
- 压缩表必须是堆表，并且所在表空间是用户位图表空间。
- 默认值长度不能超过列定义。
- 哈希分区不能同时写出 `PARTITIONS integer` 和显式分区名列表。
- `STORE IN` 中的表空间必须已经存在。间隔分区的 `STORE IN` 需要写出 `TABLESPACE`。
- 哈希分区表不能再划分子分区。范围子分区和列表子分区必须写出子分区清单。
- `INTERVAL` 只支持单列分区键。
- 外部表不能使用 `ALTER TABLE`。
- 本地临时表要求打开 `LOCAL_TEMPORARY_TABLE_ENABLED`，并且表名以 `#` 开头。

### 省略列清单创建副本表

```sql
CREATE TABLE ct_src (id INT, name VARCHAR2(20));
INSERT INTO ct_src VALUES (1, 'A');
CREATE TABLE ct_copy AS SELECT id, name FROM ct_src;
SELECT id, name FROM ct_copy;
DROP TABLE ct_copy;
DROP TABLE ct_src;
```

省略列清单时，新表列名和类型取自查询结果。

### 创建复合主键表

```sql
CREATE TABLE ct_pk (dept_id INT, emp_id INT, name VARCHAR2(20), PRIMARY KEY (dept_id, emp_id));
INSERT INTO ct_pk VALUES (10, 1, 'A');
SELECT dept_id, emp_id, name FROM ct_pk;
DROP TABLE ct_pk;
```

复合主键由多列共同保证唯一。任意一列都可以重复，但组合值不能重复。

### 表已存在时按 IF NOT EXISTS 跳过

```sql
CREATE TABLE ct_ine (id INT);
CREATE TABLE IF NOT EXISTS ct_ine (id INT, name VARCHAR2(20));
INSERT INTO ct_ine VALUES (1);
SELECT id FROM ct_ine;
DROP TABLE ct_ine;
```

`IF NOT EXISTS` 在表已存在时不报错，也不改写已有表定义。

### 默认值在插入时生效

```sql
CREATE TABLE ct_def (id INT, status VARCHAR2(10) DEFAULT 'NEW');
INSERT INTO ct_def (id) VALUES (1);
SELECT id, status FROM ct_def;
DROP TABLE ct_def;
```

插入时省略带默认值的列，该列使用默认值。

### 列定义和表属性的组合

一张关系表可以同时指定列定义、默认值、约束、表空间和物理属性。下面的语句一次写出这些子句，并插入一行：

```sql
CREATE TABLE ct_full (
  id INT PRIMARY KEY,
  name VARCHAR2(20) DEFAULT 'N/A' NOT NULL,
  salary NUMBER(10, 2),
  CONSTRAINT ck_ct_full CHECK (salary IS NULL OR salary >= 0)
)
TABLESPACE USERS
PCTFREE 10
INITRANS 2
LOGGING;
INSERT INTO ct_full (id, salary) VALUES (1, 1000);
SELECT id, name, salary FROM ct_full;
DROP TABLE ct_full;
```

插入时省略 `name`，该列使用默认值 `'N/A'`。`CHECK` 允许 `salary` 为空，但不允许负数。

### 分区表上的查询和后续维护

分区表创建后，可以按分区查询，也可以用 [ALTER TABLE](alter_table.md) 维护分区。下面的语句创建范围分区表，插入两行，并分别读取两个分区：

```sql
CREATE TABLE ct_part_q (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO ct_part_q VALUES (1, 'A');
INSERT INTO ct_part_q VALUES (12, 'B');
SELECT id, name FROM ct_part_q PARTITION (p1);
SELECT id, name FROM ct_part_q PARTITION (p2);
DROP TABLE ct_part_q;
```

`PARTITION (p1)` 只返回落入 `p1` 的行。`PARTITION (p2)` 只返回落入 `p2` 的行。

### 同时指定默认值、约束和表空间

```sql
CREATE TABLE ct_mix3 (
  id INT PRIMARY KEY,
  name VARCHAR2(20) DEFAULT 'N/A' NOT NULL,
  salary NUMBER(10, 2),
  CONSTRAINT ck_ct_mix3 CHECK (salary IS NULL OR salary >= 0)
) TABLESPACE USERS;
INSERT INTO ct_mix3 (id, salary) VALUES (1, 1000);
SELECT id, name, salary FROM ct_mix3;
DROP TABLE ct_mix3;
```

插入时省略 `name`，该列使用默认值。`CHECK` 允许 `salary` 为空，但不允许负数。

### 创建列表分区表并插入

```sql
CREATE TABLE ct_lp4 (id INT, region VARCHAR2(10))
PARTITION BY LIST (region) (
  PARTITION p_east VALUES ('EAST'),
  PARTITION p_west VALUES ('WEST'),
  PARTITION p_other VALUES (DEFAULT)
);
INSERT INTO ct_lp4 VALUES (1, 'EAST');
INSERT INTO ct_lp4 VALUES (2, 'NORTH');
SELECT id, region FROM ct_lp4 ORDER BY id;
DROP TABLE ct_lp4;
```

`DEFAULT` 分区接收未列出的值。`'NORTH'` 进入 `p_other`。

### 指定表空间和物理属性

```sql
CREATE TABLE ct_phy4 (id INT, name VARCHAR2(20)) TABLESPACE USERS PCTFREE 10 INITRANS 2;
INSERT INTO ct_phy4 VALUES (1, 'A');
SELECT id, name FROM ct_phy4;
DROP TABLE ct_phy4;
```

### 创建哈希分区表

```sql
CREATE TABLE ct_hp4 (id INT, name VARCHAR2(20))
PARTITION BY HASH (id) PARTITIONS 2;
INSERT INTO ct_hp4 VALUES (1, 'A');
SELECT id, name FROM ct_hp4;
DROP TABLE ct_hp4;
```

### 创建复合分区表

```sql
CREATE TABLE ct_cp4 (id INT, c1 INT, name VARCHAR2(20))
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
INSERT INTO ct_cp4 VALUES (1, 1, 'A');
SELECT id, name FROM ct_cp4;
DROP TABLE ct_cp4;
```

### 创建范围-范围复合分区表

```sql
CREATE TABLE ct_rr11 (id INT, dt DATE)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-02-01'),
     SUBPARTITION sp2 VALUES LESS THAN (MAXVALUE))
);
INSERT INTO ct_rr11 VALUES (1, DATE '2020-01-15');
SELECT id, dt FROM ct_rr11 SUBPARTITION (sp1);
DROP TABLE ct_rr11;
```

### 创建范围-列表复合分区表

```sql
CREATE TABLE ct_rl11 (id INT, region VARCHAR2(10))
PARTITION BY RANGE (id)
SUBPARTITION BY LIST (region) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION lp1 VALUES ('EAST'),
     SUBPARTITION lp2 VALUES (DEFAULT))
);
INSERT INTO ct_rl11 VALUES (1, 'EAST');
INSERT INTO ct_rl11 VALUES (1, 'NORTH');
SELECT id, region FROM ct_rl11 SUBPARTITION (lp1);
SELECT id, region FROM ct_rl11 SUBPARTITION (lp2);
DROP TABLE ct_rl11;
```

### 创建带外键的子表

```sql
CREATE TABLE ct_fk_p4 (id INT PRIMARY KEY);
CREATE TABLE ct_fk_c4 (id INT, pid INT, CONSTRAINT fk_ct_fk_c4 FOREIGN KEY (pid) REFERENCES ct_fk_p4 (id));
INSERT INTO ct_fk_p4 VALUES (1);
INSERT INTO ct_fk_c4 VALUES (1, 1);
SELECT id, pid FROM ct_fk_c4;
DROP TABLE ct_fk_c4;
DROP TABLE ct_fk_p4;
```

下面的语句省略约束名，创建表级外键，并在删除父行时删除子行：

```sql
CREATE TABLE ct_fk_p9 (id INT PRIMARY KEY);
CREATE TABLE ct_fk_c9 (id INT, pid INT, FOREIGN KEY (pid) REFERENCES ct_fk_p9 (id) ON DELETE CASCADE);
INSERT INTO ct_fk_p9 VALUES (1);
INSERT INTO ct_fk_c9 VALUES (1, 1);
DELETE FROM ct_fk_p9 WHERE id = 1;
SELECT COUNT(*) FROM ct_fk_c9;
DROP TABLE ct_fk_c9;
DROP TABLE ct_fk_p9;
```

### 创建带唯一约束的表

```sql
CREATE TABLE ct_uq4 (id INT, name VARCHAR2(20), CONSTRAINT uk_ct_uq4 UNIQUE (name));
INSERT INTO ct_uq4 VALUES (1, 'A');
INSERT INTO ct_uq4 VALUES (2, 'B');
SELECT id, name FROM ct_uq4 ORDER BY id;
DROP TABLE ct_uq4;
```

### 用查询创建表并指定列名

```sql
CREATE TABLE ct_as4 (id INT, name VARCHAR2(20));
INSERT INTO ct_as4 VALUES (1, 'A');
CREATE TABLE ct_as4_c (emp_id, emp_name) AS SELECT id, name FROM ct_as4;
SELECT emp_id, emp_name FROM ct_as4_c;
DROP TABLE ct_as4_c;
DROP TABLE ct_as4;
```

### 用 WITH 命名子查询创建表

```sql
CREATE TABLE ct_with AS WITH q AS (SELECT dummy FROM SYS_DUMMY) SELECT dummy FROM q;
SELECT dummy FROM ct_with;
DROP TABLE ct_with;
```

### 用集合查询、排序和行数限制创建表

```sql
CREATE TABLE ct_un AS SELECT dummy FROM SYS_DUMMY UNION SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM ct_un;
DROP TABLE ct_un;
CREATE TABLE ct_lim AS SELECT dummy FROM SYS_DUMMY LIMIT 1;
SELECT dummy FROM ct_lim;
DROP TABLE ct_lim;
CREATE TABLE ct_ord AS SELECT dummy FROM SYS_DUMMY ORDER BY dummy;
SELECT dummy FROM ct_ord;
DROP TABLE ct_ord;
```

### 用分组查询创建表

```sql
CREATE TABLE ct_gb AS SELECT dummy, COUNT(*) AS cnt FROM SYS_DUMMY GROUP BY dummy;
SELECT dummy, cnt FROM ct_gb;
DROP TABLE ct_gb;
CREATE TABLE ct_hv AS SELECT dummy FROM SYS_DUMMY GROUP BY dummy HAVING COUNT(*) > 0;
SELECT dummy FROM ct_hv;
DROP TABLE ct_hv;
```

### 用去重查询和连接查询创建表

```sql
CREATE TABLE ct_dist AS SELECT DISTINCT dummy FROM SYS_DUMMY;
SELECT dummy FROM ct_dist;
DROP TABLE ct_dist;
CREATE TABLE ct_join AS SELECT a.dummy FROM SYS_DUMMY a, SYS_DUMMY b WHERE a.dummy = b.dummy;
SELECT dummy FROM ct_join;
DROP TABLE ct_join;
```

### 用查询创建表并指定表空间

```sql
CREATE TABLE ct_as_ts TABLESPACE USERS AS SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM ct_as_ts;
DROP TABLE ct_as_ts;

CREATE TABLE ct_as_ts2 (d) TABLESPACE USERS PCTFREE 10 AS SELECT dummy FROM SYS_DUMMY;
SELECT d FROM ct_as_ts2;
DROP TABLE ct_as_ts2;
```

### 表已存在时按 IF NOT EXISTS 跳过查询建表

```sql
CREATE TABLE ct_ife_as2 AS SELECT dummy FROM SYS_DUMMY;
CREATE TABLE IF NOT EXISTS ct_ife_as2 AS SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM ct_ife_as2;
DROP TABLE ct_ife_as2;
```

`IF NOT EXISTS` 在表已存在时不按查询重建表。

### 用查询创建全局临时表

```sql
CREATE GLOBAL TEMPORARY TABLE ct_gtt_as ON COMMIT PRESERVE ROWS AS SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM ct_gtt_as;
DROP TABLE ct_gtt_as;
```

### 事务结束时删除临时表中的行

```sql
CREATE GLOBAL TEMPORARY TABLE ct_del6 (id INT) ON COMMIT DELETE ROWS;
INSERT INTO ct_del6 VALUES (1);
SELECT id FROM ct_del6;
COMMIT;
SELECT COUNT(*) FROM ct_del6;
DROP TABLE ct_del6;
```

### 指定最大事务槽

```sql
CREATE TABLE ct_mt6 (id INT) MAXTRANS 10;
INSERT INTO ct_mt6 VALUES (1);
SELECT id FROM ct_mt6;
DROP TABLE ct_mt6;
```

### 指定对齐行格式

```sql
CREATE TABLE ct_asf7 (id INT, name VARCHAR2(20)) FORMAT ASF;
INSERT INTO ct_asf7 VALUES (1, 'A');
SELECT id, name FROM ct_asf7;
DROP TABLE ct_asf7;
```

### 按页构造一致性读

```sql
CREATE TABLE ct_cp7 (id INT) CRMODE PAGE;
INSERT INTO ct_cp7 VALUES (1);
SELECT id FROM ct_cp7;
DROP TABLE ct_cp7;
```

### 指定缓存属性

```sql
CREATE TABLE ct_ca7 (id INT) CACHE;
INSERT INTO ct_ca7 VALUES (1);
SELECT id FROM ct_ca7;
DROP TABLE ct_ca7;
```

### 显式关闭追加写

```sql
CREATE TABLE ct_ao7 (id INT) APPENDONLY OFF;
INSERT INTO ct_ao7 VALUES (1);
SELECT id FROM ct_ao7;
DROP TABLE ct_ao7;
```

### 创建带主键的表

```sql
CREATE TABLE ct_pk8 (id INT, name VARCHAR2(20), CONSTRAINT pk_ct_pk8 PRIMARY KEY (id));
INSERT INTO ct_pk8 VALUES (1, 'A');
SELECT id, name FROM ct_pk8;
DROP TABLE ct_pk8;
```

### 省略约束名创建表级约束

```sql
CREATE TABLE ct_unn8 (id INT, name VARCHAR2(20), PRIMARY KEY (id), UNIQUE (name), CHECK (id > 0));
INSERT INTO ct_unn8 VALUES (1, 'A');
SELECT id, name FROM ct_unn8;
DROP TABLE ct_unn8;
```

省略 `CONSTRAINT` 和约束名后，数据库生成约束名。主键、唯一约束和检查约束仍然生效。

### 非空列省略时使用默认值

```sql
CREATE TABLE ct_nn8 (id INT NOT NULL, name VARCHAR2(20) DEFAULT 'N');
INSERT INTO ct_nn8 (id) VALUES (1);
SELECT id, name FROM ct_nn8;
DROP TABLE ct_nn8;
```

### 创建带检查约束的表

```sql
CREATE TABLE ct_ck8 (id INT, salary NUMBER, CONSTRAINT ck_ct_ck8 CHECK (salary >= 0));
INSERT INTO ct_ck8 VALUES (1, 1000);
SELECT id, salary FROM ct_ck8;
DROP TABLE ct_ck8;
```

### 指定表空间和存储参数

```sql
CREATE TABLE ct_ts9 (id INT) TABLESPACE USERS STORAGE (INITIAL 64K MAXSIZE 16M);
INSERT INTO ct_ts9 VALUES (1);
SELECT id FROM ct_ts9;
DROP TABLE ct_ts9;
```

### 创建间隔分区表并插入超出初始上界的行

```sql
CREATE TABLE ct_iv9 (id INT, hire_date DATE)
PARTITION BY RANGE (hire_date)
INTERVAL (NUMTOYMINTERVAL(1, 'MONTH')) (
  PARTITION p0 VALUES LESS THAN (DATE '2020-02-01')
);
INSERT INTO ct_iv9 VALUES (1, DATE '2020-03-15');
SELECT id, hire_date FROM ct_iv9;
DROP TABLE ct_iv9;
```

### 创建自增主键表

```sql
CREATE TABLE ct_ser10 (id SERIAL PRIMARY KEY, name VARCHAR2(20));
INSERT INTO ct_ser10 (name) VALUES ('A');
INSERT INTO ct_ser10 (name) VALUES ('B');
SELECT id, name FROM ct_ser10 ORDER BY id;
DROP TABLE ct_ser10;
```

### 创建显式命名的哈希分区表

```sql
CREATE TABLE ct_hp10 (id INT)
PARTITION BY HASH (id) (
  PARTITION p1, PARTITION p2
);
INSERT INTO ct_hp10 VALUES (1);
SELECT id FROM ct_hp10;
DROP TABLE ct_hp10;
```

### 大对象列使用行外存储

```sql
CREATE TABLE ct_lob10 (id INT, doc CLOB) LOB (doc) STORE AS (DISABLE STORAGE IN ROW);
INSERT INTO ct_lob10 VALUES (1, 'abc');
SELECT id, LENGTH(doc) FROM ct_lob10;
DROP TABLE ct_lob10;
```

### 为大对象段指定名称

```sql
CREATE TABLE ct_lobn10 (id INT, doc CLOB) LOB (doc) STORE AS ct_lobn10_doc;
INSERT INTO ct_lobn10 VALUES (1, 'abc');
SELECT id, LENGTH(doc) FROM ct_lobn10;
DROP TABLE ct_lobn10;
```

### 为列表分区和哈希分区指定物理属性

```sql
CREATE TABLE ct_la12 (id INT, region VARCHAR2(10))
PARTITION BY LIST (region) (
  PARTITION p_east VALUES ('EAST') TABLESPACE USERS PCTFREE 10 INITRANS 4,
  PARTITION p_other VALUES (DEFAULT) STORAGE (MAXSIZE 32M)
);
INSERT INTO ct_la12 VALUES (1, 'EAST');
SELECT id, region FROM ct_la12;
DROP TABLE ct_la12;
```

```sql
CREATE TABLE ct_ha12 (id INT)
PARTITION BY HASH (id) (
  PARTITION p1 TABLESPACE USERS INITRANS 4,
  PARTITION p2 PCTFREE 10 STORAGE (MAXSIZE 32M)
);
INSERT INTO ct_ha12 VALUES (1);
SELECT id FROM ct_ha12;
DROP TABLE ct_ha12;
```

### 为子分区指定表空间

```sql
CREATE TABLE ct_spa12 (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1 TABLESPACE USERS, SUBPARTITION sp2 TABLESPACE USERS)
);
INSERT INTO ct_spa12 VALUES (1, 1);
SELECT id, c1 FROM ct_spa12 SUBPARTITION (sp1);
DROP TABLE ct_spa12;
```

### 为分区指定压缩属性

```sql
CREATE TABLESPACE ct_pcs12 DATAFILE '+vg1/ct_pcs12.dat' SIZE 16M EXTENT AUTOALLOCATE;
CREATE TABLE ct_pc12 (id INT, name VARCHAR2(20))
TABLESPACE ct_pcs12
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10) COMPRESS,
  PARTITION p2 VALUES LESS THAN (20) COMPRESS FOR ALL OPERATIONS
);
DROP TABLE ct_pc12;
DROP TABLESPACE ct_pcs12 INCLUDING CONTENTS AND DATAFILES;
```

### 多列范围分区

```sql
CREATE TABLE ct_mr13 (id INT, dt DATE)
PARTITION BY RANGE (id, dt) (
  PARTITION p1 VALUES LESS THAN (10, DATE '2020-01-01'),
  PARTITION p2 VALUES LESS THAN (MAXVALUE, MAXVALUE)
);
INSERT INTO ct_mr13 VALUES (1, DATE '2019-06-01');
INSERT INTO ct_mr13 VALUES (12, DATE '2021-01-01');
SELECT id, dt FROM ct_mr13 PARTITION (p1);
SELECT id, dt FROM ct_mr13 PARTITION (p2);
DROP TABLE ct_mr13;
```

### 多列列表分区

```sql
CREATE TABLE ct_ml13 (id INT, name VARCHAR2(10))
PARTITION BY LIST (id, name) (
  PARTITION p1 VALUES ((1, 'A'), (2, 'B')),
  PARTITION p2 VALUES (DEFAULT)
);
INSERT INTO ct_ml13 VALUES (1, 'A');
INSERT INTO ct_ml13 VALUES (3, 'C');
SELECT id, name FROM ct_ml13 PARTITION (p1);
SELECT id, name FROM ct_ml13 PARTITION (p2);
DROP TABLE ct_ml13;
```

### 多列哈希分区

```sql
CREATE TABLE ct_mh13 (id INT, name VARCHAR2(10))
PARTITION BY HASH (id, name) PARTITIONS 2;
INSERT INTO ct_mh13 VALUES (1, 'A');
SELECT COUNT(*) FROM ct_mh13;
DROP TABLE ct_mh13;
```

### 多列范围子分区

```sql
CREATE TABLE ct_sr13 (id INT, dt DATE, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt, c1) (
  PARTITION p1 VALUES LESS THAN (10) (
    SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-02-01', 10),
    SUBPARTITION sp2 VALUES LESS THAN (MAXVALUE, MAXVALUE)
  )
);
INSERT INTO ct_sr13 VALUES (1, DATE '2020-01-01', 1);
SELECT id FROM ct_sr13 SUBPARTITION (sp1);
DROP TABLE ct_sr13;
```

### 多列列表子分区

```sql
CREATE TABLE ct_sl13 (id INT, region VARCHAR2(10), c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY LIST (region, c1) (
  PARTITION p1 VALUES LESS THAN (10) (
    SUBPARTITION lp1 VALUES (('EAST', 1), ('WEST', 2)),
    SUBPARTITION lp2 VALUES (DEFAULT)
  )
);
INSERT INTO ct_sl13 VALUES (1, 'EAST', 1);
SELECT id FROM ct_sl13 SUBPARTITION (lp1);
DROP TABLE ct_sl13;
```

### 多列哈希子分区

```sql
CREATE TABLE ct_hs13 (id INT, c1 INT, c2 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1, c2) SUBPARTITIONS 2 (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO ct_hs13 VALUES (1, 1, 2);
SELECT COUNT(*) FROM ct_hs13;
DROP TABLE ct_hs13;
```
