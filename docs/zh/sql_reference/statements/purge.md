# PURGE

## 用途

`PURGE` 从回收站清除表、索引、分区、表空间中的回收站对象或整个回收站。清除后不能再闪回。

## 前提条件

清除自己的对象不需要额外权限。清除其他用户对象需要相应删除权限。回收站必须已经开启，并且目标对象仍在回收站中。

## 语法

```
PURGE TABLE [schema_name.]table_name [PARTITION partition_name]
PURGE TABLE 'recyclebin_object_name'
PURGE INDEX [schema_name.]index_name
PURGE INDEX 'recyclebin_object_name'
PURGE PARTITION 'recyclebin_object_name'
PURGE TABLESPACE tablespace_name
PURGE RECYCLEBIN
```

## 语义

### PURGE TABLE

从回收站清除指定表。指定 `PARTITION` 时，只清除该分区对应的回收站对象。也可以写出回收站对象名，例如 `PURGE TABLE 'BIN$...'`。回收站对象名可从 `SYS_RECYCLEBIN.NAME` 读取。

`SYS` 删除的表不会进入回收站，随后执行 `PURGE TABLE` 会报对象不存在。

### PURGE INDEX

从回收站清除指定索引。也可以写出回收站对象名。

### PURGE PARTITION

按回收站对象名清除分区对应的回收站对象。

### PURGE TABLESPACE

清除指定表空间中的回收站对象。

### PURGE RECYCLEBIN

清空当前用户回收站中的全部对象。

### 与 FLASHBACK 的关系

对象被 `PURGE` 后，不能再用 [FLASHBACK TABLE](flashback_table.md) 恢复。

`PURGE` 属于 DDL，成功后不能回滚。

## 示例

### 清空回收站

下面的语句清空当前用户回收站：

```sql
PURGE RECYCLEBIN;
```

### 清除普通用户回收站中的表

普通用户删除的表可以进入回收站。执行前需开启回收站。下面的语句创建用户后，由该用户删除表并清除回收站中的对应对象，最后删除演示用户：

```sql
ALTER SYSTEM SET RECYCLEBIN = TRUE;
CREATE USER purge_u IDENTIFIED BY PurgeUser_123;
GRANT CREATE SESSION, CREATE TABLE, UNLIMITED TABLESPACE TO purge_u;
CONNECT purge_u/PurgeUser_123@127.0.0.1:1611
CREATE TABLE p_demo (id INT);
INSERT INTO p_demo VALUES (1);
DROP TABLE p_demo;
PURGE TABLE p_demo;
CONNECT / AS SYSDBA
DROP USER purge_u CASCADE;
```

## 使用限制

- 回收站必须已经开启，并且目标对象仍在回收站中。
- 对象被清除后，不能再闪回。
- `SYS` 删除的表不会进入回收站。

### 清空当前用户回收站

```sql
PURGE RECYCLEBIN;
```

清空回收站后，其中的对象不能再闪回。只清除某一张表时，使用 `PURGE TABLE`。

### 清除前后确认回收站

```sql
PURGE RECYCLEBIN;
```

清空回收站后，其中的对象不能再闪回。只清除某一张表时，使用 `PURGE TABLE`。`SYS` 删除的表不会进入回收站。

### 清空回收站后不能再闪回其中对象

`PURGE RECYCLEBIN` 清空当前用户回收站。清空后，其中的对象不能再闪回。

```sql
PURGE RECYCLEBIN;
```

### 清空回收站可以重复执行

```sql
PURGE RECYCLEBIN;
PURGE RECYCLEBIN;
```

回收站已经为空时，再次清空回收站仍然成功。

### 清除后不能再闪回

`PURGE` 从回收站清除对象。清除后，不能再用 [FLASHBACK TABLE](flashback_table.md) 恢复这些对象。

### 清空回收站不影响当前表

```sql
CREATE TABLE purge_n7 (id INT);
INSERT INTO purge_n7 VALUES (1);
PURGE RECYCLEBIN;
SELECT id FROM purge_n7;
DROP TABLE purge_n7;
```

### 清空回收站后继续查询当前表

```sql
CREATE TABLE purge_ok8 (id INT);
INSERT INTO purge_ok8 VALUES (1);
PURGE RECYCLEBIN;
SELECT id FROM purge_ok8;
DROP TABLE purge_ok8;
```

### 按回收站对象名清除表

```sql
ALTER SYSTEM SET RECYCLEBIN = TRUE;
CREATE USER purge_bin13 IDENTIFIED BY PurgeUser_123;
GRANT CREATE SESSION, CREATE TABLE, UNLIMITED TABLESPACE TO purge_bin13;
CONNECT purge_bin13/PurgeUser_123@127.0.0.1:1611
CREATE TABLE p_bin13 (id INT);
DROP TABLE p_bin13;
CONNECT / AS SYSDBA
SELECT NAME, ORG_NAME FROM SYS_RECYCLEBIN WHERE ORG_NAME = 'P_BIN13';
CONNECT purge_bin13/PurgeUser_123@127.0.0.1:1611
PURGE TABLE 'BIN$...';
CONNECT / AS SYSDBA
DROP USER purge_bin13 CASCADE;
```

上面的 `BIN$...` 需要换成 `SYS_RECYCLEBIN` 中实际读到的 `NAME`。

### 清除回收站中的索引

普通用户删除带索引的表后，表和索引都可以进入回收站。下面的语句由普通用户删除表，再清除回收站中的对应索引：

```sql
ALTER SYSTEM SET RECYCLEBIN = TRUE;
CREATE USER purge_idx13 IDENTIFIED BY PurgeUser_123;
GRANT CREATE SESSION, CREATE TABLE, UNLIMITED TABLESPACE TO purge_idx13;
CONNECT purge_idx13/PurgeUser_123@127.0.0.1:1611
CREATE TABLE p_idx3 (id INT);
CREATE INDEX p_idx3_i ON p_idx3 (id);
DROP TABLE p_idx3;
PURGE INDEX p_idx3_i;
PURGE TABLE p_idx3;
CONNECT / AS SYSDBA
DROP USER purge_idx13 CASCADE;
```

也可以写出回收站对象名，例如 `PURGE INDEX 'BIN$...'`。回收站对象名可从 `SYS_RECYCLEBIN.NAME` 读取。

### 按回收站对象名清除分区

普通用户清空分区后，该分区可以进入回收站。下面的语句由普通用户清空分区，再按回收站对象名清除：

```sql
ALTER SYSTEM SET RECYCLEBIN = TRUE;
CREATE USER purge_pt13 IDENTIFIED BY PurgeUser_123;
GRANT CREATE SESSION, CREATE TABLE, UNLIMITED TABLESPACE TO purge_pt13;
CONNECT purge_pt13/PurgeUser_123@127.0.0.1:1611
CREATE TABLE p_pt3 (id INT) PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO p_pt3 VALUES (1);
INSERT INTO p_pt3 VALUES (11);
ALTER TABLE p_pt3 TRUNCATE PARTITION p2;
CONNECT / AS SYSDBA
SELECT NAME, ORG_NAME FROM SYS_RECYCLEBIN WHERE ORG_NAME = 'P_PT3';
CONNECT purge_pt13/PurgeUser_123@127.0.0.1:1611
PURGE PARTITION 'BIN$...';
CONNECT / AS SYSDBA
DROP USER purge_pt13 CASCADE;
```

上面的 `BIN$...` 需要换成 `SYS_RECYCLEBIN` 中实际读到的 `NAME`。

### 清除表空间中的回收站对象

```sql
PURGE TABLESPACE USERS;
```
