# CREATE INDEXCLUSTER

## 用途

`CREATE INDEXCLUSTER` 在一条语句中为同一张分区表创建多个索引。该语句是 oGRAC 自有能力。

## 前提条件

创建索引需要相应权限。目标表必须已经存在，并且必须是分区表。一条语句最多创建 8 个索引。

## 语法

```
CREATE INDEXCLUSTER (
  [UNIQUE] INDEX index_name ON table_name (column_name [ASC | DESC] [, ...])
    [index_cluster_attr [...]]
    PARALLEL integer
  [, ...]
)

index_cluster_attr ::=
  TABLESPACE tablespace_name
  | PCTFREE integer
  | INITRANS integer
  | LOCAL [ ( index_partition [, ...] ) ]
  | NOLOGGING
  | CRMODE { ROW | PAGE }
  | REVERSE
```

`index_partition` 与 [CREATE INDEX](create_index.md) 相同。

## 语义

### UNIQUE

创建唯一索引。省略时创建普通索引。

### INDEX index_name ON table_name

指定索引名和目标表。同一条语句中的全部索引必须属于同一张表、同一个模式。

### column_name

索引列。同一条语句中，两个索引不能使用完全相同的列组合。可以指定 `ASC` 或 `DESC`。省略时按升序。

### index_cluster_attr

每个索引还可以指定与 [CREATE INDEX](create_index.md) 相同的物理属性：

- `TABLESPACE`：索引存放的表空间。
- `PCTFREE`：索引数据块预留空间百分比。
- `INITRANS`：索引数据块初始事务槽。
- `LOCAL`：创建本地分区索引。后面可以写出索引分区清单。复合分区表还可以在索引分区下写出子分区名，并为子分区指定 `TABLESPACE`。
- `NOLOGGING`：减少创建索引时写入的重做日志。
- `CRMODE`：一致性读模式。`ROW` 按行构造，`PAGE` 按页构造。
- `REVERSE`：创建反向键索引。

### PARALLEL integer

并行度，取值 1 到 48。每个索引都必须指定并行度，并且同一条语句中的并行度必须相同。省略并行度时报错。

### 其他限制

- 一条语句最多包含 8 个索引定义。
- 目标表必须是分区表。普通表不能使用该语句。
- 同一条语句中的索引必须同为分区索引或同为非分区索引。
- 同一条语句中的日志模式必须一致。
- 索引名在同一模式中必须唯一。

只创建一个索引时，使用 [CREATE INDEX](create_index.md)。

## 示例

### 一次为分区表创建多个索引

```sql
CREATE TABLE ic_demo (id INT, name VARCHAR2(20), dept_id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEXCLUSTER (
  INDEX ic_demo_name ON ic_demo (name) PARALLEL 1,
  INDEX ic_demo_dept ON ic_demo (dept_id) PARALLEL 1
);
DROP INDEX ic_demo_name;
DROP INDEX ic_demo_dept;
DROP TABLE ic_demo;
```

## 使用限制

- 目标表必须是分区表。
- 一条语句最多创建 8 个索引。
- 每个索引都必须指定并行度，并且同一条语句中的并行度必须相同。
- 同一条语句中的全部索引必须属于同一张表。
- 同一条语句中的索引必须同为本地索引或同为非本地索引。
- 同一条语句中的日志模式必须一致。

### 为分区表一次创建唯一索引和普通索引

```sql
CREATE TABLE ic_q (id INT, name VARCHAR2(20), dept_id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEXCLUSTER (
  UNIQUE INDEX ic_q_id ON ic_q (id) PARALLEL 1,
  INDEX ic_q_name ON ic_q (name) PARALLEL 1
);
DROP INDEX ic_q_id;
DROP INDEX ic_q_name;
DROP TABLE ic_q;
```

### 一次为分区表创建两个索引

```sql
CREATE TABLE ic_ok4 (id INT, name VARCHAR2(20), dept_id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEXCLUSTER (
  INDEX ic_ok4_name ON ic_ok4 (name) PARALLEL 1,
  INDEX ic_ok4_dept ON ic_ok4 (dept_id) PARALLEL 1
);
DROP INDEX ic_ok4_name;
DROP INDEX ic_ok4_dept;
DROP TABLE ic_ok4;
```

### 一条语句创建多个分区表索引

`CREATE INDEXCLUSTER` 在同一张分区表上一次创建多个索引。同一条语句中的并行度必须相同。

### 创建后可以删除这些索引

```sql
CREATE TABLE ic_n7 (id INT, name VARCHAR2(20), dept_id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEXCLUSTER (
  INDEX ic_n7_name ON ic_n7 (name) PARALLEL 1,
  INDEX ic_n7_dept ON ic_n7 (dept_id) PARALLEL 1
);
DROP INDEX ic_n7_name;
DROP INDEX ic_n7_dept;
DROP TABLE ic_n7;
```

### 一次创建本地索引并指定表空间

```sql
CREATE TABLE ic_loc14 (id INT, name VARCHAR2(20), dept_id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEXCLUSTER (
  INDEX ic_loc14_name ON ic_loc14 (name) LOCAL PARALLEL 1,
  INDEX ic_loc14_dept ON ic_loc14 (dept_id) LOCAL (
    PARTITION p1 TABLESPACE USERS,
    PARTITION p2 TABLESPACE USERS
  ) PARALLEL 1
);
DROP INDEX ic_loc14_name;
DROP INDEX ic_loc14_dept;
DROP TABLE ic_loc14;
```

下面的语句在复合分区表上一次创建本地索引，并为索引子分区指定表空间：

```sql
CREATE TABLE ic_lsp (id INT, c1 INT, name VARCHAR2(20))
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
CREATE INDEXCLUSTER (
  INDEX ic_lsp_name ON ic_lsp (name) LOCAL (
    PARTITION ip1 (
      SUBPARTITION isp1 TABLESPACE USERS,
      SUBPARTITION isp2 TABLESPACE USERS
    )
  ) PARALLEL 1
);
DROP INDEX ic_lsp_name;
DROP TABLE ic_lsp;
```

### 一次创建带物理属性的索引

```sql
CREATE TABLE ic_phy14 (id INT, name VARCHAR2(20), dept_id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEXCLUSTER (
  INDEX ic_phy14_name ON ic_phy14 (name ASC) TABLESPACE USERS PCTFREE 10 INITRANS 2 PARALLEL 1,
  INDEX ic_phy14_named ON ic_phy14 (name DESC) PARALLEL 1,
  INDEX ic_phy14_dept ON ic_phy14 (dept_id) CRMODE ROW REVERSE PARALLEL 1
);
DROP INDEX ic_phy14_name;
DROP INDEX ic_phy14_named;
DROP INDEX ic_phy14_dept;
DROP TABLE ic_phy14;
```

### 一次创建 NOLOGGING 索引

```sql
CREATE TABLE ic_nl14 (id INT, name VARCHAR2(20), dept_id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEXCLUSTER (
  INDEX ic_nl14_name ON ic_nl14 (name) NOLOGGING PARALLEL 1,
  INDEX ic_nl14_dept ON ic_nl14 (dept_id) NOLOGGING PARALLEL 1
);
DROP INDEX ic_nl14_name;
DROP INDEX ic_nl14_dept;
DROP TABLE ic_nl14;
```

### 一次创建 CRMODE PAGE 索引

```sql
CREATE TABLE ic_page (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
CREATE INDEXCLUSTER (
  INDEX ic_page_name ON ic_page (name) CRMODE PAGE PARALLEL 1
);
DROP INDEX ic_page_name;
DROP TABLE ic_page;
```

`CRMODE PAGE` 按页构造一致性读。

### 查询批量创建的索引

`CREATE INDEXCLUSTER` 创建的索引可以从 `MY_INDEXES` 读取。

```sql
CREATE TABLE ic_d (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (MAXVALUE)
);
CREATE INDEXCLUSTER (
  INDEX ic_d_id ON ic_d (id) LOCAL PARALLEL 2
);
SELECT INDEX_NAME, TABLE_NAME, IS_UNIQUE FROM MY_INDEXES WHERE INDEX_NAME = 'IC_D_ID';
DROP TABLE ic_d;
```
