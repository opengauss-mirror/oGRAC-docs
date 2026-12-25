# 约束子句

约束限制列中可以保存的值，或限制表之间的引用关系。

可以在下列语句中使用约束子句：

- [CREATE TABLE](../statements/create_table.md)
- [ALTER TABLE](../statements/alter_table.md)

## 语法

```
constraint ::=
  [CONSTRAINT constraint_name]
  { inline_constraint | out_of_line_constraint }

inline_constraint ::=
  { [NOT] NULL
  | UNIQUE
  | PRIMARY KEY
  | CHECK (condition)
  | REFERENCES [schema.]table [(column)]
      [ON DELETE { CASCADE | SET NULL }] }

out_of_line_constraint ::=
  { UNIQUE (column [, ...]) [constraint_index_clause]
  | PRIMARY KEY (column [, ...]) [constraint_index_clause]
  | CHECK (condition)
  | FOREIGN KEY (column [, ...])
      REFERENCES [schema.]table [(column [, ...])]
      [ON DELETE { CASCADE | SET NULL }] }

constraint_index_clause ::=
  using_index_clause
  | REVERSE
  | PARALLEL integer

using_index_clause ::=
  USING INDEX { index_attribute [...]
              | index_name
              | ( CREATE [UNIQUE] INDEX index_name ON table_name (column [, ...]) [index_attribute [...]] ) }

index_attribute ::=
  INITRANS integer
  | PCTFREE integer
  | TABLESPACE tablespace_name
  | LOCAL [ ( index_partition [, ...] ) ]
  | PARALLEL integer
  | CRMODE { ROW | PAGE }
  | REVERSE
```

## 语义

### CONSTRAINT constraint_name

约束名。省略时由数据库生成。名称需符合对象命名规则。

### NULL / NOT NULL

`NULL` 表示列可以为空。省略空值约束时，列也可以为空。`NOT NULL` 表示列不能为空。`NULL` 和 `NOT NULL` 只能写在列定义之后。

### UNIQUE

列值或列组合必须唯一。空值不参与唯一比较。启用唯一约束时，数据库会创建相应唯一索引。

### PRIMARY KEY

主键，等价于 `UNIQUE` 加 `NOT NULL`。一张表只能有一个主键。启用主键时，数据库会创建相应唯一索引。

### CHECK

行必须满足给定条件。`CHECK` 最多引用 16 个字段。条件为假时，插入或更新失败。条件为未知时，该行可以通过检查。

### REFERENCES / FOREIGN KEY

外键，默认引用父表主键。父表没有主键时报错。

- `ON DELETE CASCADE`：删除父行时删除子行。
- `ON DELETE SET NULL`：删除父行时把子表外键列置空。

省略 `ON DELETE` 时，如果仍有子行引用父行，删除父行失败。

### using_index_clause

为表级唯一约束或主键指定索引属性。`USING INDEX` 只能写在表级唯一约束或主键之后。列级 `UNIQUE` 或 `PRIMARY KEY` 后面不能直接写 `USING INDEX`。

- `INITRANS`：索引数据块初始事务槽。
- `PCTFREE`：索引数据块预留空间百分比。
- `TABLESPACE`：索引存放的表空间。
- `LOCAL`：分区表上的本地索引。后面可以写出索引分区清单。
- `PARALLEL`：创建该索引时的并行度。
- `CRMODE`：索引的一致性读模式。`ROW` 按行构造，`PAGE` 按页构造。
- `REVERSE`：创建反向键索引。

这些属性可以同时写出。`USING INDEX` 后面也可以直接写已有唯一索引名，复用该索引作为约束索引。`ALTER TABLE ... ADD CONSTRAINT` 还可以写成 `USING INDEX (CREATE [UNIQUE] INDEX ...)`，在增加约束时创建索引。

写出约束名后，表级唯一约束或主键后面也可以直接写 `REVERSE` 或 `PARALLEL integer`，不必先写 `USING INDEX`。省略约束名时，索引属性写在 `USING INDEX` 之后。

列级约束写在列定义之后。表级约束写在列清单末尾。

创建后的约束可以用 [ALTER TABLE](../statements/alter_table.md) 启用、禁用或重命名。

- `DISABLE CONSTRAINT`：停止检查该约束。
- `ENABLE CONSTRAINT`：重新启用约束，并默认检查已有行。
- `ENABLE NOVALIDATE CONSTRAINT`：启用约束，但不检查已有行。
- `RENAME CONSTRAINT`：修改约束名。

## 示例

### 创建带主键、非空和检查约束的表

```sql
CREATE TABLE ddl_clause_demo (
  id INT CONSTRAINT pk_ddl_clause PRIMARY KEY,
  name VARCHAR2(20) NOT NULL,
  dept_id INT,
  CONSTRAINT ck_ddl_clause CHECK (id > 0)
);
DROP TABLE ddl_clause_demo;
```

### 省略约束名创建表级约束

```sql
CREATE TABLE ddl_unn_demo (
  id INT,
  name VARCHAR2(20),
  PRIMARY KEY (id),
  UNIQUE (name),
  CHECK (id > 0)
);
INSERT INTO ddl_unn_demo VALUES (1, 'A');
SELECT id, name FROM ddl_unn_demo;
DROP TABLE ddl_unn_demo;
```

省略 `CONSTRAINT` 和约束名时，数据库生成约束名。

### 为唯一约束指定索引属性

```sql
CREATE TABLE ddl_uk_demo (
  id INT,
  name VARCHAR2(20),
  CONSTRAINT uk_ddl_name UNIQUE (name) USING INDEX PCTFREE 10 INITRANS 2
);
DROP TABLE ddl_uk_demo;
```

### 为约束索引指定反向键和一致性读模式

```sql
CREATE TABLE ddl_rv_demo (
  id INT,
  CONSTRAINT pk_ddl_rv PRIMARY KEY (id) USING INDEX REVERSE CRMODE ROW
);
INSERT INTO ddl_rv_demo VALUES (1);
SELECT id FROM ddl_rv_demo;
DROP TABLE ddl_rv_demo;
```

### 直接写出 REVERSE 或 PARALLEL

```sql
CREATE TABLE ddl_pr_demo (
  id INT,
  CONSTRAINT pk_ddl_pr PRIMARY KEY (id) REVERSE
);
CREATE TABLE ddl_pp_demo (
  id INT,
  CONSTRAINT pk_ddl_pp PRIMARY KEY (id) PARALLEL 2
);
DROP TABLE ddl_pr_demo;
DROP TABLE ddl_pp_demo;
```

### 禁用后再启用检查约束

```sql
CREATE TABLE ddl_ck_demo (
  id INT CONSTRAINT ck_ddl_ck CHECK (id > 0)
);
ALTER TABLE ddl_ck_demo DISABLE CONSTRAINT ck_ddl_ck;
INSERT INTO ddl_ck_demo VALUES (-1);
ALTER TABLE ddl_ck_demo ENABLE NOVALIDATE CONSTRAINT ck_ddl_ck;
ALTER TABLE ddl_ck_demo DROP CONSTRAINT ck_ddl_ck;
DROP TABLE ddl_ck_demo;
```

### 为外键指定引用列

```sql
CREATE TABLE ddl_fk_p (id INT PRIMARY KEY, name VARCHAR2(20));
CREATE TABLE ddl_fk_c (
  id INT,
  pid INT,
  CONSTRAINT fk_ddl_c FOREIGN KEY (pid) REFERENCES ddl_fk_p (id)
);
INSERT INTO ddl_fk_p VALUES (1, 'A');
INSERT INTO ddl_fk_c VALUES (1, 1);
SELECT c.id, p.name FROM ddl_fk_c c JOIN ddl_fk_p p ON c.pid = p.id;
DROP TABLE ddl_fk_c;
DROP TABLE ddl_fk_p;
```

### 使用限制

- 一张表只能有一个主键。
- `CHECK` 最多引用 16 个字段。
- 外键默认引用父表主键。父表没有主键时报错。
- 唯一约束中的空值不参与重复判断。
- `USING INDEX` 只能写在表级唯一约束或主键之后。
- 列级 `UNIQUE` 或 `PRIMARY KEY` 后面不能直接写 `USING INDEX`。

### 复合唯一约束

```sql
CREATE TABLE ddl_uk2 (
  dept_id INT,
  emp_id INT,
  CONSTRAINT uk_ddl_uk2 UNIQUE (dept_id, emp_id)
);
INSERT INTO ddl_uk2 VALUES (10, 1);
INSERT INTO ddl_uk2 VALUES (10, 2);
SELECT dept_id, emp_id FROM ddl_uk2 ORDER BY emp_id;
DROP TABLE ddl_uk2;
```

复合唯一约束由多列共同保证唯一。任意一列都可以重复，但组合值不能重复。

### 查询约束定义

约束名、约束类型、状态和约束列可以从 `MY_CONSTRAINTS` 读取。`CONSTRAINT_TYPE` 中，`P` 表示主键，`U` 表示唯一约束，`C` 表示检查约束，`R` 表示外键。

```sql
CREATE TABLE dict_c (id INT, CONSTRAINT ck_dict_c CHECK (id > 0));
SELECT CONSTRAINT_NAME, CONSTRAINT_TYPE, STATUS, CONS_COLS FROM MY_CONSTRAINTS WHERE TABLE_NAME = 'DICT_C';
DROP TABLE dict_c;
```

约束列和列位置可以从 `MY_CONS_COLUMNS` 读取。未命名主键会生成系统约束名。

```sql
CREATE TABLE dict_cc (id INT PRIMARY KEY, name VARCHAR2(20));
SELECT CONSTRAINT_NAME, TABLE_NAME, COLUMN_NAME, POSITION FROM MY_CONS_COLUMNS WHERE TABLE_NAME = 'DICT_CC';
DROP TABLE dict_cc;
```
