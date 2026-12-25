# DROP INDEX

## 用途

`DROP INDEX` 删除索引。删除索引不会删除表数据。唯一索引被删除后，对应的唯一性不再由该索引保证。

删除索引后，依赖该索引的查询计划可能改为全表扫描或其他访问路径。表上的其他索引不受影响。

## 前提条件

- 删除自己的索引需要相应权限。
- 删除其他用户的索引需要更高权限。
- 索引必须已经存在，除非指定 `IF EXISTS`。

## 语法

```
DROP INDEX [IF EXISTS] [schema_name.]index_name [ON [schema_name.]table_name]
```

## 语义

### IF EXISTS

索引不存在时不报错。省略时，索引不存在会报错。

### schema_name.index_name

指定要删除的索引。省略 `schema_name` 时，删除当前用户模式中的索引。

### ON table_name

指定该索引所属的表。写出表名时，索引所属模式必须与表所属模式一致。

如果该索引是为强制主键或唯一约束而创建的，直接删除索引可能失败。此时应先用 [ALTER TABLE](alter_table.md) 删除对应约束。

删除分区表上的本地索引时，该索引的全部分区一并删除。删除表时，表上的索引也会一并删除，不必先单独删除索引。

### 事务

`DROP INDEX` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除索引

下面的语句创建并删除一个索引：

```sql
CREATE TABLE di_demo (id INT);
CREATE INDEX di_demo_idx ON di_demo (id);
DROP INDEX di_demo_idx;
DROP TABLE di_demo;
```

### 索引不存在时不报错

```sql
DROP INDEX IF EXISTS di_missing_idx;
```

### 删除后仍可查询表数据

```sql
CREATE TABLE di_q (id INT, name VARCHAR2(20));
CREATE INDEX di_q_name ON di_q (name);
INSERT INTO di_q VALUES (1, 'A');
DROP INDEX di_q_name;
SELECT id FROM di_q WHERE name = 'A';
DROP TABLE di_q;
```

删除索引后，表数据仍可查询。

## 使用限制

- 索引必须已经存在。
- 删除索引不会删除表数据。
- 主键或唯一约束对应的索引通常随约束一起维护，不要单独删除仍被约束使用的索引。

### 删除普通索引后继续查询表

```sql
CREATE TABLE di_q (id INT, name VARCHAR2(20));
CREATE INDEX di_q_name ON di_q (name);
INSERT INTO di_q VALUES (1, 'A');
DROP INDEX di_q_name;
SELECT id, name FROM di_q;
DROP TABLE di_q;
```

### 删除唯一索引后继续写入

删除普通唯一索引后，对应唯一性不再由该索引保证。下面的语句删除唯一索引后，再插入原先会被拒绝的重复键：

```sql
CREATE TABLE di_uk (id INT);
CREATE UNIQUE INDEX di_uk_id ON di_uk (id);
INSERT INTO di_uk VALUES (1);
DROP INDEX di_uk_id;
INSERT INTO di_uk VALUES (1);
SELECT COUNT(*) FROM di_uk;
DROP TABLE di_uk;
```

如果唯一索引是为强制主键或唯一约束而创建的，应先删除对应约束，不要单独删除仍被约束使用的索引。

### 删除索引不会删除表数据

```sql
CREATE TABLE di_t4 (id INT, name VARCHAR2(20));
CREATE INDEX di_t4_name ON di_t4 (name);
INSERT INTO di_t4 VALUES (1, 'A');
DROP INDEX di_t4_name;
SELECT id FROM di_t4 WHERE name = 'A';
DROP TABLE di_t4;
```

### 删除索引不影响表数据

删除索引后，表数据仍然保留。查询仍可按普通方式执行，只是不能再按该索引访问。

### 删除后可以重新创建同名索引

```sql
CREATE TABLE di_n7 (id INT);
CREATE INDEX di_n7_id ON di_n7 (id);
DROP INDEX di_n7_id;
CREATE INDEX di_n7_id ON di_n7 (id);
DROP TABLE di_n7;
```

### 指定表名删除索引

```sql
CREATE TABLE di_on (id INT);
CREATE INDEX di_on_id ON di_on (id);
DROP INDEX di_on_id ON di_on;
DROP TABLE di_on;
```
