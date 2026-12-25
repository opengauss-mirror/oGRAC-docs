# 物理属性子句

物理属性子句指定表、索引或分区的数据块空间和事务槽属性。

## 语法

```
physical_attributes_clause ::=
  { PCTFREE integer
  | INITRANS integer
  | MAXTRANS integer
  | storage_clause } [...]
```

## 用途

可以在下列语句中使用物理属性：

- [CREATE TABLE](../statements/create_table.md)：设置表或分区的物理属性。分区可以指定 `PCTFREE` 和 `INITRANS`。
- [ALTER TABLE](../statements/alter_table.md)：修改表的 `PCTFREE`、`INITRANS` 或存储属性。
- [CREATE INDEX](../statements/create_index.md)：设置索引的 `PCTFREE` 和 `INITRANS`。
- 约束子句中的 `USING INDEX`：设置主键或唯一约束对应索引的 `PCTFREE` 和 `INITRANS`。详见 [约束子句](ddl_constraint.md)。

## 语义

### PCTFREE

指定每个数据块中为后续更新预留的空间百分比。取值范围为 0 到 80。省略时默认 8。取值越大，块中为更新预留的空间越多，插入能使用的空间越少。

### INITRANS

指定每个数据块初始分配的事务槽数量。取值范围为 1 到 255。省略时，普通用户对象使用实例默认值，`SYS` 对象默认 2。并发更新同一数据块的事务较多时，可以适当增大该值。

### MAXTRANS

指定每个数据块允许的最大事务槽数量。取值范围为 1 到 255。该参数主要用于表。索引物理属性当前使用 `PCTFREE` 和 `INITRANS`。

### storage_clause

指定对象的初始大小、后续扩展大小和最大大小。详见 [存储子句](ddl_storage_clause.md)。

## 示例

### 创建表时指定物理属性

```sql
CREATE TABLE phys_demo (id INT, name VARCHAR2(20))
  PCTFREE 10
  INITRANS 2
  MAXTRANS 255
  STORAGE (INITIAL 64K MAXSIZE UNLIMITED);
DROP TABLE phys_demo;
```

### 创建分区表时指定分区物理属性

```sql
CREATE TABLE phys_part (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10) PCTFREE 10 INITRANS 4,
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO phys_part VALUES (1);
SELECT id FROM phys_part;
DROP TABLE phys_part;
```

### 修改表的物理属性

```sql
CREATE TABLE phys_alt (id INT);
ALTER TABLE phys_alt PCTFREE 20;
ALTER TABLE phys_alt INITRANS 4;
DROP TABLE phys_alt;
```

### 创建索引时指定物理属性

```sql
CREATE TABLE phys_idx (id INT, name VARCHAR2(20));
CREATE INDEX phys_idx_id ON phys_idx (id) PCTFREE 10 INITRANS 2;
INSERT INTO phys_idx VALUES (1, 'A');
SELECT name FROM phys_idx WHERE id = 1;
DROP TABLE phys_idx;
```

### 使用限制

- `PCTFREE` 取值 0 到 80，省略时默认 8。
- `INITRANS` 取值 1 到 255。
- `MAXTRANS` 取值 1 到 255。
- 修改这些属性影响后续写入，不会立刻重写全部已有数据块。

### 修改后继续写入

```sql
CREATE TABLE phys_b (id INT, name VARCHAR2(20));
ALTER TABLE phys_b PCTFREE 20;
ALTER TABLE phys_b INITRANS 4;
INSERT INTO phys_b VALUES (1, 'A');
SELECT name FROM phys_b WHERE id = 1;
DROP TABLE phys_b;
```

修改物理属性后，仍可按普通方式插入和查询。
