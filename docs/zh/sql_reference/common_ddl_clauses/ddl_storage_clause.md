# 存储子句

存储子句指定对象的初始大小、后续扩展大小和最大大小。

## 语法

```
storage_clause ::=
  STORAGE ( { INITIAL size_clause | NEXT size_clause | MAXSIZE { UNLIMITED | size_clause } } [...] )
```

## 用途

可以在下列语句中使用存储子句：

- [CREATE TABLE](../statements/create_table.md)：指定新建表的初始大小、后续扩展大小和最大大小。分区定义中也可以指定 `STORAGE`。
- [ALTER TABLE](../statements/alter_table.md)：修改已有表的最大大小，也可以用 `MODIFY PARTITION` 修改指定分区的最大大小。
- [CREATE INDEX](../statements/create_index.md)：本地索引分区可以指定 `STORAGE`。
- [物理属性子句](ddl_physical_attributes_clause.md)：与 `PCTFREE`、`INITRANS` 一起指定对象物理属性。

## 语义

### INITIAL

初始大小。最小 64K，最大 1T。该参数只能在创建对象时指定。`ALTER TABLE` 修改存储属性时不能再指定 `INITIAL`。

### NEXT

后续扩展大小。`NEXT` 在创建对象时指定。`ALTER TABLE` 修改存储属性时不能再指定 `NEXT`。

### MAXSIZE

最大大小。最小 1M。`UNLIMITED` 表示不设用户指定上限。`ALTER TABLE` 可以修改 `MAXSIZE`。

`INITIAL`、`NEXT` 和 `MAXSIZE` 可以同时写出。`MAXSIZE` 不能小于 `INITIAL`。`size_clause` 见 [大小子句](ddl_size_clause.md)。

## 示例

### 创建表时指定存储参数

```sql
CREATE TABLE storage_demo (id INT)
STORAGE (INITIAL 64K MAXSIZE UNLIMITED);
DROP TABLE storage_demo;
```

下面的语句同时指定初始大小、后续扩展大小和最大大小：

```sql
CREATE TABLE storage_next (id INT)
STORAGE (INITIAL 64K NEXT 64K MAXSIZE 16M);
INSERT INTO storage_next VALUES (1);
SELECT id FROM storage_next;
DROP TABLE storage_next;
```

### 修改表的最大大小

```sql
CREATE TABLE storage_alt (id INT)
STORAGE (INITIAL 64K MAXSIZE 16M);
ALTER TABLE storage_alt STORAGE (MAXSIZE 64M);
DROP TABLE storage_alt;
```

### 修改分区的最大大小

```sql
CREATE TABLE storage_part (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
ALTER TABLE storage_part MODIFY PARTITION p1 STORAGE (MAXSIZE 32M);
DROP TABLE storage_part;
```

### 创建分区表时指定分区存储参数

```sql
CREATE TABLE storage_cp (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10) STORAGE (MAXSIZE 32M),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO storage_cp VALUES (1);
SELECT id FROM storage_cp;
DROP TABLE storage_cp;
```

### 创建后写入数据

指定存储参数后，仍可按普通方式插入和查询：

```sql
CREATE TABLE storage_dml (id INT, name VARCHAR2(20))
STORAGE (INITIAL 64K MAXSIZE 16M);
INSERT INTO storage_dml VALUES (1, 'A');
SELECT id, name FROM storage_dml;
DROP TABLE storage_dml;
```

### 同时修改最大大小后写入数据

```sql
CREATE TABLE storage_q (id INT, name VARCHAR2(20))
STORAGE (INITIAL 64K MAXSIZE 16M);
ALTER TABLE storage_q STORAGE (MAXSIZE 32M);
INSERT INTO storage_q VALUES (1, 'A');
SELECT id, name FROM storage_q;
DROP TABLE storage_q;
```

### 使用限制

- `INITIAL` 和 `NEXT` 只能在创建对象时指定。
- `ALTER TABLE` 可以修改 `MAXSIZE`，不能修改 `INITIAL` 或 `NEXT`。
- `MAXSIZE` 不能小于 `INITIAL`。
- `UNLIMITED` 表示不设用户指定上限。

### 创建后确认仍可写入

```sql
CREATE TABLE storage_b (id INT)
STORAGE (INITIAL 64K MAXSIZE UNLIMITED);
INSERT INTO storage_b VALUES (1);
SELECT id FROM storage_b;
DROP TABLE storage_b;
```

指定存储参数后，仍可按普通方式插入和查询。
