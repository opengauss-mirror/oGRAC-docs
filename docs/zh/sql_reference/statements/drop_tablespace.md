# DROP TABLESPACE

## 用途

`DROP TABLESPACE` 删除表空间。可以同时删除表空间中的对象和数据文件，也可以保留数据文件。

## 前提条件

删除表空间需要相应管理权限。不能删除仍被系统使用的表空间。删除前应确认没有用户把该表空间作为默认表空间。

## 语法

```
DROP TABLESPACE tablespace_name
  [INCLUDING CONTENTS [{ AND | KEEP } DATAFILES] [CASCADE CONSTRAINTS]]
```

## 语义

### tablespace_name

要删除的表空间名。

### INCLUDING CONTENTS

同时删除表空间中的对象。表空间中仍有对象且未指定该子句时，删除失败。空表空间可以省略该子句。

写出 `INCLUDING CONTENTS` 且未写 `KEEP DATAFILES` 时，数据文件一并删除。

### AND DATAFILES

同时删除数据文件。必须与 `INCLUDING CONTENTS` 一起使用。

### KEEP DATAFILES

删除表空间定义和其中对象，并保留数据文件。必须与 `INCLUDING CONTENTS` 一起使用。

### CASCADE CONSTRAINTS

同时删除引用该表空间中对象的约束。必须与 `INCLUDING CONTENTS` 一起使用。

### 事务

`DROP TABLESPACE` 属于 DDL，成功后不能回滚。

## 示例

### 删除表空间

下面的语句创建表空间后删除该表空间及其数据文件：

```sql
CREATE TABLESPACE ts_drop DATAFILE '+vg1/ts_drop.dat' SIZE 8M;
DROP TABLESPACE ts_drop INCLUDING CONTENTS AND DATAFILES;
```

### 删除含表的表空间

表空间中仍有对象时，需要写出 `INCLUDING CONTENTS`：

```sql
CREATE TABLESPACE ts_drop2 DATAFILE '+vg1/ts_drop2.dat' SIZE 8M;
CREATE TABLE ts_drop2_t (id INT) TABLESPACE ts_drop2;
DROP TABLESPACE ts_drop2 INCLUDING CONTENTS AND DATAFILES;
```

### 删除空表空间

```sql
CREATE TABLESPACE ts_plain DATAFILE '+vg1/ts_plain.dat' SIZE 8M;
SELECT NAME FROM DV_TABLESPACES WHERE NAME = 'TS_PLAIN';
DROP TABLESPACE ts_plain;
SELECT NAME FROM DV_TABLESPACES WHERE NAME = 'TS_PLAIN';
```

### 删除表空间并保留数据文件

```sql
CREATE TABLESPACE ts_keep DATAFILE '+vg1/ts_keep.dat' SIZE 8M;
DROP TABLESPACE ts_keep INCLUDING CONTENTS KEEP DATAFILES;
```

### 删除表空间并级联约束

```sql
CREATE TABLESPACE ts_cas DATAFILE '+vg1/ts_cas.dat' SIZE 8M;
DROP TABLESPACE ts_cas INCLUDING CONTENTS AND DATAFILES CASCADE CONSTRAINTS;
```

## 使用限制

- 表空间必须已经存在。
- 仍有对象占用该表空间时，需要写出 `INCLUDING CONTENTS`，或先把对象迁走。
- `AND DATAFILES`、`KEEP DATAFILES` 和 `CASCADE CONSTRAINTS` 必须与 `INCLUDING CONTENTS` 一起使用。
- 删除表空间后，对应数据文件按语句选项处理。
- 删除前，先确认没有用户把该表空间作为默认表空间。
