# ALTER INDEX

## 用途

使用 `ALTER INDEX` 修改索引属性。可以重命名索引、把索引标记为不可用，或按当前表数据重建索引。

重建索引常用于下列情况：

- 索引被标记为不可用后，需要重新启用。
- 表数据经过大量更新、删除后，需要按当前数据重新组织索引。
- 需要把索引迁到另一个表空间，或调整预留空间和并行度。

## 前提条件

- 修改自己的索引需要相应权限。
- 修改其他用户索引需要更高权限。
- 索引必须已经存在。
- 指定 `TABLESPACE` 时，该表空间必须已经存在。

## 语法

```
ALTER INDEX [schema_name.]index_name
  { RENAME TO new_name
  | UNUSABLE
  | INITRANS integer
  | COALESCE
  | REBUILD [PARTITION partition_name [, ...] | SUBPARTITION subpartition_name [, ...]]
      [TABLESPACE tablespace_name] [PCTFREE integer] [PARALLEL integer]
  | MODIFY PARTITION partition_name { UNUSABLE | COALESCE | INITRANS integer }
  | MODIFY SUBPARTITION subpartition_name { UNUSABLE | COALESCE } }
```

`REBUILD` 的 `PCTFREE` 和 `PARALLEL` 选项在两种解析器下均可使用。仅原生解析器（`USE_BISON_PARSER = FALSE`）支持在重建时指定 `TABLESPACE` 或列出多个分区名或子分区名。

## 语义

### schema_name.index_name

指定要修改的索引。省略 `schema_name` 时，修改当前用户模式中的索引。

索引必须已经存在。修改其他用户的索引需要更高权限。索引名按对象命名规则解析。


下面的语句修改当前模式中的索引：

```sql
CREATE TABLE ai_nm2 (id INT);
CREATE INDEX ai_nm2_id ON ai_nm2 (id);
ALTER INDEX ai_nm2_id REBUILD;
DROP TABLE ai_nm2;
```

索引状态可以从 `MY_INDEXES` 读取。`UNUSABLE` 之后状态为 `INVALID`，`REBUILD` 之后状态恢复为 `VALID`。

```sql
CREATE TABLE ai_st (id INT);
CREATE INDEX ai_st_id ON ai_st (id);
SELECT INDEX_NAME, STATUS FROM MY_INDEXES WHERE INDEX_NAME = 'AI_ST_ID';
ALTER INDEX ai_st_id UNUSABLE;
SELECT INDEX_NAME, STATUS FROM MY_INDEXES WHERE INDEX_NAME = 'AI_ST_ID';
ALTER INDEX ai_st_id REBUILD;
SELECT INDEX_NAME, STATUS FROM MY_INDEXES WHERE INDEX_NAME = 'AI_ST_ID';
DROP TABLE ai_st;
```

### RENAME TO

把索引重命名为 `new_name`。新名称在同一模式中必须唯一。重命名后，原索引名不再可用。重命名不改变索引列、唯一性和所属表。

重命名后，后续 `REBUILD`、`UNUSABLE` 和 `DROP INDEX` 使用新名称。查询仍可按索引列读取数据。


下面的语句重命名索引，再按新名称重建：

```sql
CREATE TABLE ai_rn2 (id INT);
CREATE INDEX ai_rn2_id ON ai_rn2 (id);
ALTER INDEX ai_rn2_id RENAME TO ai_rn2_id2;
ALTER INDEX ai_rn2_id2 REBUILD;
DROP TABLE ai_rn2;
```

### UNUSABLE

把索引标记为不可用。不可用索引不再按可用索引维护。需要重新使用该索引时，执行 `REBUILD`。

标记为不可用后，依赖该索引的查询计划可能改为全表扫描或其他访问路径。唯一索引被标记为不可用后，对应唯一性不再由该索引保证。

把普通索引标记为不可用后，查询仍可继续执行，只是不能再按该索引访问。重建后，索引恢复可用。


下面的语句把索引标记为不可用后仍可查询，再重建索引：

```sql
CREATE TABLE ai_un4 (id INT, name VARCHAR2(20));
CREATE INDEX ai_un4_name ON ai_un4 (name);
INSERT INTO ai_un4 VALUES (1, 'A');
ALTER INDEX ai_un4_name UNUSABLE;
SELECT id FROM ai_un4 WHERE name = 'A';
ALTER INDEX ai_un4_name REBUILD;
DROP TABLE ai_un4;
```

### REBUILD

按当前表数据重建索引。重建后，索引重新按键值组织，不可用索引恢复为可用。重建期间，依赖该索引的查询计划可能变化。

重建不会删除表数据。重建后可以继续按索引列写入和查询。本地分区索引重建后，仍与表分区对应。


下面的语句重建索引后继续插入和查询：

```sql
CREATE TABLE ai_rb2 (id INT, name VARCHAR2(20));
CREATE INDEX ai_rb2_name ON ai_rb2 (name);
INSERT INTO ai_rb2 VALUES (1, 'A');
ALTER INDEX ai_rb2_name REBUILD;
INSERT INTO ai_rb2 VALUES (2, 'B');
SELECT id FROM ai_rb2 WHERE name = 'B';
DROP TABLE ai_rb2;
```


本地分区索引可以只重建指定分区或子分区。以下示例分别重建两个分区，适用于两种解析器。

```sql
CREATE TABLE ai_rp6 (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEX ai_rp6_name ON ai_rp6 (name) LOCAL;
INSERT INTO ai_rp6 VALUES (1, 'A');
ALTER INDEX ai_rp6_name REBUILD PARTITION p1;
ALTER INDEX ai_rp6_name REBUILD PARTITION p2;
SELECT id FROM ai_rp6 WHERE name = 'A';
DROP TABLE ai_rp6;
```

### 使用限制

- 索引必须已经存在。
- 一次 `REBUILD PARTITION` 或 `REBUILD SUBPARTITION` 在 `USE_BISON_PARSER = TRUE` 时只能指定一个名称，在 `USE_BISON_PARSER = FALSE` 时最多指定 32 个名称，用逗号分隔。
- 重命名后的新名称在同一模式中必须唯一。
- 不可用索引需要 `REBUILD` 后才能继续按该索引访问。
- 唯一索引被标记为不可用后，对应唯一性不再由该索引保证。
- 指定 `TABLESPACE` 时，该表空间必须已经存在。

- `TABLESPACE`：把重建后的索引放到指定表空间。
- `PCTFREE`：指定重建后的预留空间百分比。
- `PARALLEL`：指定重建并行度，取值 1 到 64。

本地分区索引也可以重建。重建后，本地索引仍与表分区对应。

索引必须已经存在。指定 `TABLESPACE` 时，该表空间必须已经存在。

### 事务

`ALTER INDEX` 属于 DDL，成功后隐式提交当前事务。

修改前尚未提交的 DML 也会一并提交。修改失败时，索引保持修改前的状态。修改成功后不能回滚到修改前的索引定义。

## 示例

### 重命名、标记不可用并重建索引

```sql
CREATE TABLE ai_demo (id INT);
CREATE INDEX ai_demo_idx ON ai_demo (id);
ALTER INDEX ai_demo_idx RENAME TO ai_demo_idx2;
ALTER INDEX ai_demo_idx2 UNUSABLE;
ALTER INDEX ai_demo_idx2 REBUILD;
-- 仅在 USE_BISON_PARSER = FALSE 时可指定 TABLESPACE。
-- ALTER INDEX ai_demo_idx2 REBUILD TABLESPACE USERS;
ALTER INDEX ai_demo_idx2 REBUILD PCTFREE 20;
ALTER INDEX ai_demo_idx2 REBUILD PARALLEL 2;
DROP INDEX ai_demo_idx2;
DROP TABLE ai_demo;
```

### 标记不可用后仍可查询

```sql
CREATE TABLE ai_u (id INT, name VARCHAR2(20));
CREATE INDEX ai_u_name ON ai_u (name);
INSERT INTO ai_u VALUES (1, 'A');
ALTER INDEX ai_u_name UNUSABLE;
SELECT id FROM ai_u WHERE name = 'A';
ALTER INDEX ai_u_name REBUILD;
SELECT id FROM ai_u WHERE name = 'A';
DROP TABLE ai_u;
```

### 重建本地分区索引

```sql
CREATE TABLE ai_part (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEX ai_part_name ON ai_part (name) LOCAL;
ALTER INDEX ai_part_name REBUILD;
DROP TABLE ai_part;
```

### 重命名后按新名称使用索引

```sql
CREATE TABLE ai_rn (id INT, name VARCHAR2(20));
CREATE INDEX ai_rn_name ON ai_rn (name);
ALTER INDEX ai_rn_name RENAME TO ai_rn_name2;
INSERT INTO ai_rn VALUES (1, 'A');
SELECT id FROM ai_rn WHERE name = 'A';
DROP TABLE ai_rn;
```

重命名后，原索引名不再可用。查询仍可按索引列读取数据。

### 重建时同时指定表空间和并行度

以下示例适用于原生解析器（`USE_BISON_PARSER = FALSE`）。

```sql
CREATE TABLE ai_rb (id INT);
CREATE INDEX ai_rb_id ON ai_rb (id);
ALTER INDEX ai_rb_id REBUILD TABLESPACE USERS PCTFREE 10 PARALLEL 2;
DROP TABLE ai_rb;
```

### 标记不可用后再重建唯一索引

```sql
CREATE TABLE ai_uk (id INT);
CREATE UNIQUE INDEX ai_uk_id ON ai_uk (id);
INSERT INTO ai_uk VALUES (1);
ALTER INDEX ai_uk_id UNUSABLE;
ALTER INDEX ai_uk_id REBUILD;
INSERT INTO ai_uk VALUES (2);
SELECT id FROM ai_uk ORDER BY id;
DROP TABLE ai_uk;
```

唯一索引重建后恢复可用。重建后可以继续按唯一键写入新行。

### 重建普通索引后继续查询

```sql
CREATE TABLE ai_q (id INT, name VARCHAR2(20));
CREATE INDEX ai_q_id ON ai_q (id);
INSERT INTO ai_q VALUES (1, 'A');
ALTER INDEX ai_q_id REBUILD;
SELECT name FROM ai_q WHERE id = 1;
DROP TABLE ai_q;
```

重建后，索引按当前表数据重新组织。查询仍可按索引列读取数据。

### 使用限制

- 索引必须已经存在。
- 新索引名在同一模式中必须唯一。
- 指定 `TABLESPACE` 时，该表空间必须已经存在。
- 标记为不可用的索引需要重建后才能再次使用。

索引必须已经存在。指定 `TABLESPACE` 时，该表空间必须已经存在。

### 重建后继续写入和查询

重建索引后，表数据保持不变，索引按当前数据重新组织。下面的语句在重建后继续插入和查询：

```sql
CREATE TABLE ai_rw (id INT, name VARCHAR2(20));
CREATE INDEX ai_rw_name ON ai_rw (name);
INSERT INTO ai_rw VALUES (1, 'A');
ALTER INDEX ai_rw_name REBUILD;
INSERT INTO ai_rw VALUES (2, 'B');
SELECT id FROM ai_rw WHERE name = 'B';
DROP TABLE ai_rw;
```

重建不会删除表数据。重建完成后，可以继续按索引列写入和查询。

### 重命名后原名称不再可用

```sql
CREATE TABLE ai_old (id INT);
CREATE INDEX ai_old_id ON ai_old (id);
ALTER INDEX ai_old_id RENAME TO ai_old_id2;
ALTER INDEX ai_old_id2 REBUILD;
DROP INDEX ai_old_id2;
DROP TABLE ai_old;
```

重命名后，后续 `REBUILD` 和 `DROP INDEX` 使用新名称。原索引名不再可用。

### 重建时指定的子句

使用原生解析器（`USE_BISON_PARSER = FALSE`）时，`REBUILD` 可以同时指定下列子句：

- `TABLESPACE`：把重建后的索引放到指定表空间。
- `PCTFREE`：指定重建后的预留空间百分比。
- `PARALLEL`：指定重建并行度，取值 1 到 64。

这些子句只影响重建后的物理属性或重建过程，不改变索引列和唯一性。本地分区索引重建后，仍与表分区对应。

```sql
CREATE TABLE ai_opt (id INT, name VARCHAR2(20));
CREATE INDEX ai_opt_name ON ai_opt (name);
ALTER INDEX ai_opt_name REBUILD TABLESPACE USERS PCTFREE 10 PARALLEL 2;
DROP TABLE ai_opt;
```

### INITRANS

修改索引的初始事务槽。修改后可以继续按索引列查询。

```sql
CREATE TABLE ai_it6 (id INT);
CREATE INDEX ai_it6_id ON ai_it6 (id);
ALTER INDEX ai_it6_id INITRANS 4;
DROP TABLE ai_it6;
```

### COALESCE

合并索引空间。合并后可以继续使用该索引。

```sql
CREATE TABLE ai_co6 (id INT);
CREATE INDEX ai_co6_id ON ai_co6 (id);
ALTER INDEX ai_co6_id COALESCE;
DROP TABLE ai_co6;
```

### MODIFY PARTITION

修改本地分区索引的指定分区。`UNUSABLE` 把该索引分区标记为不可用。`COALESCE` 合并该索引分区。`INITRANS` 修改该索引分区的初始事务槽。

```sql
CREATE TABLE ai_md7 (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEX ai_md7_name ON ai_md7 (name) LOCAL;
INSERT INTO ai_md7 VALUES (1, 'A');
ALTER INDEX ai_md7_name MODIFY PARTITION p1 UNUSABLE;
SELECT id FROM ai_md7 WHERE name = 'A';
ALTER INDEX ai_md7_name REBUILD PARTITION p1;
DROP TABLE ai_md7;
```

哈希分区表上的本地索引分区还可以合并：

```sql
CREATE TABLE ai_md8 (id INT)
PARTITION BY HASH (id) (
  PARTITION p1, PARTITION p2
);
CREATE INDEX ai_md8_id ON ai_md8 (id) LOCAL;
ALTER INDEX ai_md8_id MODIFY PARTITION p1 COALESCE;
DROP TABLE ai_md8;
```

### 修改索引分区的初始事务槽

```sql
CREATE TABLE ai_mi6 (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEX ai_mi6_id ON ai_mi6 (id) LOCAL;
ALTER INDEX ai_mi6_id MODIFY PARTITION p1 INITRANS 4;
DROP TABLE ai_mi6;
```

### MODIFY SUBPARTITION

修改本地分区索引的指定子分区。`UNUSABLE` 把该索引子分区标记为不可用。`COALESCE` 合并该索引子分区。

### 重建指定子分区上的本地索引

```sql
CREATE TABLE ai_rs6 (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
CREATE INDEX ai_rs6_id ON ai_rs6 (id) LOCAL;
ALTER INDEX ai_rs6_id REBUILD SUBPARTITION sp1;
ALTER INDEX ai_rs6_id REBUILD SUBPARTITION sp2;
DROP TABLE ai_rs6;
```

### 重建索引后继续按索引列查询

```sql
CREATE TABLE ai_q7 (id INT, name VARCHAR2(20));
CREATE INDEX ai_q7_name ON ai_q7 (name);
INSERT INTO ai_q7 VALUES (1, 'A');
ALTER INDEX ai_q7_name REBUILD;
SELECT id FROM ai_q7 WHERE name = 'A';
DROP TABLE ai_q7;
```

### 重命名后再重建索引

```sql
CREATE TABLE ai_rn7 (id INT);
CREATE INDEX ai_rn7_id ON ai_rn7 (id);
ALTER INDEX ai_rn7_id RENAME TO ai_rn7_id2;
ALTER INDEX ai_rn7_id2 REBUILD;
DROP TABLE ai_rn7;
```

### 把子分区索引标记为不可用后再重建

```sql
CREATE TABLE ai_ms8 (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
CREATE INDEX ai_ms8_id ON ai_ms8 (id) LOCAL;
ALTER INDEX ai_ms8_id MODIFY SUBPARTITION sp1 UNUSABLE;
ALTER INDEX ai_ms8_id REBUILD SUBPARTITION sp1;
DROP TABLE ai_ms8;
```

### 标记不可用后按指定预留空间重建

```sql
CREATE TABLE ai_un9 (id INT);
CREATE INDEX ai_un9_id ON ai_un9 (id);
ALTER INDEX ai_un9_id UNUSABLE;
ALTER INDEX ai_un9_id REBUILD PCTFREE 10;
DROP TABLE ai_un9;
```

### 合并索引空间后继续使用

```sql
CREATE TABLE ai_co10 (id INT);
CREATE INDEX ai_co10_id ON ai_co10 (id);
ALTER INDEX ai_co10_id COALESCE;
DROP TABLE ai_co10;
```

### 一次重建多个索引分区

以下示例适用于原生解析器（`USE_BISON_PARSER = FALSE`）。

```sql
CREATE TABLE ai_rp14 (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEX ai_rp14_name ON ai_rp14 (name) LOCAL;
INSERT INTO ai_rp14 VALUES (1, 'A');
INSERT INTO ai_rp14 VALUES (12, 'B');
ALTER INDEX ai_rp14_name REBUILD PARTITION p1, p2;
SELECT id FROM ai_rp14 WHERE name = 'B';
DROP TABLE ai_rp14;
```
