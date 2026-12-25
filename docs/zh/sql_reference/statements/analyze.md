# ANALYZE

## 用途

`ANALYZE` 收集表和索引的统计信息，供优化器选择执行计划。

## 前提条件

普通用户可收集自己的表。`ANALYZE ANY` 可收集其他用户对象。数据库需处于 OPEN 状态。目标表必须已经存在。

## 语法

```
ANALYZE TABLE [schema_name.]table_name
  COMPUTE STATISTICS [FOR REPORT [SAMPLE integer]]

ANALYZE INDEX [schema_name.]index_name
  { COMPUTE STATISTICS
  | ESTIMATE STATISTICS integer }
```

## 语义

### schema_name.table_name

目标表。省略 `schema_name` 时，分析当前用户模式中的表。

### schema_name.index_name

目标索引。省略 `schema_name` 时，分析当前用户模式中的索引。收集索引统计信息后，优化器可以据此估计索引访问代价。

### COMPUTE STATISTICS

扫描表数据并计算统计信息，例如行数和数据分布。收集完成后，后续查询可以使用新的统计信息。

`ANALYZE` 不要求对表做与 `CREATE`、`ALTER`、`DROP` 相同的排他访问，可以在其他用户查询该表时执行。

### FOR REPORT

`ANALYZE TABLE ... COMPUTE STATISTICS FOR REPORT` 收集表统计信息并生成报告。可以再写 `SAMPLE integer` 指定抽样比例，取值范围为 0 到 100。


下面的语句收集表统计信息并生成报告：

```sql
CREATE TABLE ana_rep2 (id INT, name VARCHAR2(20));
INSERT INTO ana_rep2 VALUES (1, 'A');
INSERT INTO ana_rep2 VALUES (2, 'B');
ANALYZE TABLE ana_rep2 COMPUTE STATISTICS FOR REPORT;
ANALYZE TABLE ana_rep2 COMPUTE STATISTICS FOR REPORT SAMPLE 50;
DROP TABLE ana_rep2;
```

### ESTIMATE STATISTICS

`ANALYZE INDEX ... ESTIMATE STATISTICS integer` 按抽样比例估计索引统计信息。抽样比例取值范围为 0 到 100。


下面的语句按抽样比例估计索引统计信息：

```sql
CREATE TABLE ana_est2 (id INT);
CREATE INDEX ana_est2_id ON ana_est2 (id);
INSERT INTO ana_est2 VALUES (1);
INSERT INTO ana_est2 VALUES (2);
ANALYZE INDEX ana_est2_id ESTIMATE STATISTICS 50;
DROP TABLE ana_est2;
```

## 示例

### 收集表统计信息

下面的语句收集表的统计信息：

```sql
CREATE TABLE ana_demo (id INT, name VARCHAR2(20));
CREATE INDEX ana_demo_idx ON ana_demo (id);
INSERT INTO ana_demo VALUES (1, 'A');
INSERT INTO ana_demo VALUES (2, 'B');
ANALYZE TABLE ana_demo COMPUTE STATISTICS;
ANALYZE INDEX ana_demo_idx COMPUTE STATISTICS;
SELECT id, name FROM ana_demo ORDER BY id;
DROP TABLE ana_demo;
```

### 查询收集后的统计信息

表的行数和最近分析时间可以从 `MY_TABLES` 读取。索引的行数、不同键个数和最近分析时间可以从 `MY_INDEXES` 读取。收集前，这些列可以为空。

```sql
CREATE TABLE ana_dict (id INT, name VARCHAR2(20));
INSERT INTO ana_dict VALUES (1, 'A');
INSERT INTO ana_dict VALUES (2, 'B');
ANALYZE TABLE ana_dict COMPUTE STATISTICS;
SELECT TABLE_NAME, NUM_ROWS, LAST_ANALYZED FROM MY_TABLES WHERE TABLE_NAME = 'ANA_DICT';
CREATE INDEX ana_dict_id ON ana_dict (id);
ANALYZE INDEX ana_dict_id COMPUTE STATISTICS;
SELECT INDEX_NAME, NUM_ROWS, DISTINCT_KEYS, LAST_ANALYZED FROM MY_INDEXES WHERE INDEX_NAME = 'ANA_DICT_ID';
DROP TABLE ana_dict;
```

表统计信息也可以从 `MY_TAB_STATISTICS` 读取。索引统计信息也可以从 `MY_IND_STATISTICS` 读取。

```sql
CREATE TABLE st_d (id INT);
INSERT INTO st_d VALUES (1);
ANALYZE TABLE st_d COMPUTE STATISTICS;
SELECT TABLE_NAME, NUM_ROWS, LAST_ANALYZED FROM MY_TAB_STATISTICS WHERE TABLE_NAME = 'ST_D';
CREATE INDEX st_d_id ON st_d (id);
ANALYZE INDEX st_d_id COMPUTE STATISTICS;
SELECT INDEX_NAME, NUM_ROWS, DISTINCT_KEYS, LAST_ANALYZED FROM MY_IND_STATISTICS WHERE INDEX_NAME = 'ST_D_ID';
DROP TABLE st_d;
```

列的不同值个数、空值个数和最近分析时间可以从 `MY_TAB_COL_STATISTICS` 读取。直方图端点可以从 `MY_HISTOGRAMS` 读取。表段名、段类型、表空间和大小可以从 `MY_SEGMENTS` 读取。

```sql
CREATE TABLE st_col (id INT, name VARCHAR2(20));
INSERT INTO st_col VALUES (1, 'A');
INSERT INTO st_col VALUES (2, 'B');
ANALYZE TABLE st_col COMPUTE STATISTICS;
SELECT TABLE_NAME, COLUMN_NAME, NUM_DISTINCT, NUM_NULLS, LAST_ANALYZED FROM MY_TAB_COL_STATISTICS WHERE TABLE_NAME = 'ST_COL' ORDER BY COLUMN_NAME;
SELECT TABLE_NAME, COLUMN_NAME, ENDPOINT_NUMBER, ENDPOINT_ACTUAL_VALUE FROM MY_HISTOGRAMS WHERE TABLE_NAME = 'ST_COL';
SELECT SEGMENT_NAME, SEGMENT_TYPE, TABLESPACE_NAME, BYTES FROM MY_SEGMENTS WHERE SEGMENT_NAME = 'ST_COL';
DROP TABLE st_col;
```

收集统计信息后，可以再用 [EXPLAIN PLAN](explain_plan.md) 查看查询计划是否变化。

### 先分析再查看计划

```sql
CREATE TABLE ana_plan (id INT, name VARCHAR2(20));
INSERT INTO ana_plan VALUES (1, 'A');
INSERT INTO ana_plan VALUES (2, 'B');
ANALYZE TABLE ana_plan COMPUTE STATISTICS;
EXPLAIN PLAN FOR SELECT id, name FROM ana_plan WHERE id = 1;
DROP TABLE ana_plan;
```

## 使用限制

- 目标表或索引必须已经存在。
- 数据库需处于 OPEN 状态。
- 收集统计信息后，后续查询可以使用新的统计信息。

### 插入更多行后再次收集

```sql
CREATE TABLE ana_q (id INT, name VARCHAR2(20));
INSERT INTO ana_q VALUES (1, 'A');
ANALYZE TABLE ana_q COMPUTE STATISTICS;
INSERT INTO ana_q VALUES (2, 'B');
ANALYZE TABLE ana_q COMPUTE STATISTICS;
EXPLAIN PLAN FOR SELECT id FROM ana_q WHERE id = 2;
DROP TABLE ana_q;
```

### 收集统计信息后查询

```sql
CREATE TABLE an_q (id INT, name VARCHAR2(20));
INSERT INTO an_q VALUES (1, 'A');
ANALYZE TABLE an_q COMPUTE STATISTICS;
SELECT id, name FROM an_q;
DROP TABLE an_q;
```

收集统计信息不会改变表数据。后续查询仍按普通方式返回结果。

### 收集索引统计信息

```sql
CREATE TABLE an_idx (id INT, name VARCHAR2(20));
CREATE INDEX an_idx_name ON an_idx (name);
ANALYZE INDEX an_idx_name COMPUTE STATISTICS;
DROP TABLE an_idx;
```

### 分析表和分析索引

`ANALYZE TABLE` 收集表统计信息。`ANALYZE INDEX` 收集索引统计信息。两者都使用 `COMPUTE STATISTICS`。收集统计信息不会改变表数据。

```sql
CREATE TABLE ana_both4 (id INT, name VARCHAR2(20));
CREATE INDEX ana_both4_id ON ana_both4 (id);
INSERT INTO ana_both4 VALUES (1, 'A');
ANALYZE TABLE ana_both4 COMPUTE STATISTICS;
ANALYZE INDEX ana_both4_id COMPUTE STATISTICS;
SELECT id, name FROM ana_both4;
DROP TABLE ana_both4;
```

### 统计信息供优化器使用

`ANALYZE` 收集表或索引的统计信息。收集完成后，后续查询可以使用新的统计信息。

### 分析后继续查询

```sql
CREATE TABLE ana_ok8 (id INT);
INSERT INTO ana_ok8 VALUES (1);
ANALYZE TABLE ana_ok8 COMPUTE STATISTICS;
SELECT id FROM ana_ok8;
DROP TABLE ana_ok8;
```
