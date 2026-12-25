# TRUNCATE TABLE

## 用途

使用 `TRUNCATE TABLE` 清空表数据，并可选择是否释放存储空间。该语句属于 DDL，执行后不能回滚。与 `DELETE` 不同，`TRUNCATE` 不逐行删除，也不触发行级删除触发器。

## 前提条件

清空自己的表需要相应权限。清空其他用户的表需要相应高权限。如果其他表通过外键引用该表，需要先处理这些引用。

## 语法

```
TRUNCATE TABLE [schema_name.]table_name [PURGE] [{ DROP | REUSE } STORAGE]
```

## 语义

### schema_name.table_name

指定要清空的表。省略 `schema_name` 时，清空当前用户模式中的表。分区表按整表清空。

### PURGE

清空并回收空间。

### DROP STORAGE

清空并回收空间。省略存储子句时，按默认行为处理已分配空间。

### REUSE STORAGE

清空但保留已分配空间，便于随后再次装入数据。

### 事务

`TRUNCATE` 不能回滚。成功后隐式提交当前事务。

### 使用说明

数据库重启回滚期间不能执行该语句。清空单个分区时，使用 [ALTER TABLE](alter_table.md) 的 `TRUNCATE PARTITION` 子句。

## 示例

### 清空表

```sql
CREATE TABLE trunc_demo (id INT);
INSERT INTO trunc_demo VALUES (1);
TRUNCATE TABLE trunc_demo;
DROP TABLE trunc_demo;
```

### 清空并回收空间

```sql
CREATE TABLE trunc_pg (id INT);
INSERT INTO trunc_pg VALUES (1);
TRUNCATE TABLE trunc_pg PURGE;
SELECT COUNT(*) FROM trunc_pg;
DROP TABLE trunc_pg;
```

### 清空后保留存储空间

```sql
CREATE TABLE trunc_reuse (id INT);
INSERT INTO trunc_reuse VALUES (1);
TRUNCATE TABLE trunc_reuse REUSE STORAGE;
INSERT INTO trunc_reuse VALUES (2);
SELECT id FROM trunc_reuse;
DROP TABLE trunc_reuse;
```

## 使用限制

- `TRUNCATE` 不能回滚。
- 如果其他表通过外键引用该表，需要先处理这些引用。
- 清空单个分区时，使用 `ALTER TABLE ... TRUNCATE PARTITION`。

### 清空后再次装入数据

```sql
CREATE TABLE trunc_q (id INT, name VARCHAR2(20));
INSERT INTO trunc_q VALUES (1, 'A');
TRUNCATE TABLE trunc_q DROP STORAGE;
INSERT INTO trunc_q VALUES (2, 'B');
SELECT id, name FROM trunc_q;
DROP TABLE trunc_q;
```

清空后表定义仍然保留。需要再次装入数据时，直接插入即可。`TRUNCATE` 成功后不能回滚。

### 清空后继续插入

```sql
CREATE TABLE trunc_q (id INT, name VARCHAR2(20));
INSERT INTO trunc_q VALUES (1, 'A');
TRUNCATE TABLE trunc_q;
INSERT INTO trunc_q VALUES (2, 'B');
SELECT id, name FROM trunc_q;
DROP TABLE trunc_q;
```

`TRUNCATE TABLE` 清空表数据并保留表结构。清空后可以继续插入新行。

### 清空后表定义仍然保留

`TRUNCATE TABLE` 删除表中全部行，保留表定义、列和约束。清空后可以继续插入。

```sql
CREATE TABLE trunc_def4 (id INT PRIMARY KEY, name VARCHAR2(20));
INSERT INTO trunc_def4 VALUES (1, 'A');
TRUNCATE TABLE trunc_def4;
INSERT INTO trunc_def4 VALUES (2, 'B');
SELECT id, name FROM trunc_def4;
DROP TABLE trunc_def4;
```

### 清空表保留表定义

`TRUNCATE TABLE` 删除表中全部行，保留列、约束和索引定义。清空后可以继续插入。

### 清空后约束仍然有效

```sql
CREATE TABLE trunc_ck7 (id INT PRIMARY KEY);
INSERT INTO trunc_ck7 VALUES (1);
TRUNCATE TABLE trunc_ck7;
INSERT INTO trunc_ck7 VALUES (1);
SELECT id FROM trunc_ck7;
DROP TABLE trunc_ck7;
```

### 清空后可以重新插入

```sql
CREATE TABLE trunc_ok8 (id INT);
INSERT INTO trunc_ok8 VALUES (1);
TRUNCATE TABLE trunc_ok8;
INSERT INTO trunc_ok8 VALUES (2);
SELECT id FROM trunc_ok8;
DROP TABLE trunc_ok8;
```
