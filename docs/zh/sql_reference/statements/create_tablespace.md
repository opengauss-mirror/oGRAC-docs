# CREATE TABLESPACE

## 用途

`CREATE TABLESPACE` 创建表空间，用于存放表、索引等对象的数据文件。表空间是数据库对象与磁盘文件之间的逻辑容器。一个表空间可以包含一个或多个数据文件，一个数据文件只属于一个表空间。

## 前提条件

- 执行者需要 `CREATE TABLESPACE` 权限。
- 数据文件所在目录的属主和属组需与数据库安装用户一致，权限为 700。
- 集群模式下，数据文件必须放在共享存储上。
- 不能把数据文件放到日志目录。
- 不建议普通用户把业务数据放到系统表空间。

## 语法

```
CREATE [UNDO] TABLESPACE tablespace_name
  [EXTENTS extent_pages]
  DATAFILE datafile_clause [, ...]
  [NOLOGGING]
  [AUTOOFFLINE { ON | OFF }]
  [EXTENT AUTOALLOCATE]

datafile_clause ::=
  'file_name' SIZE size_clause [REUSE]
    [AUTOEXTEND { OFF | ON [NEXT size_clause] [MAXSIZE { size_clause | UNLIMITED }] }]
```

`size_clause` 见 [大小子句](../common_ddl_clauses/ddl_size_clause.md)。文件说明见 [文件说明子句](../common_ddl_clauses/ddl_file_specification.md)。

## 语义

### UNDO

创建撤销表空间，用于保存事务回滚和一致性读所需的旧数据。省略时创建普通表空间。撤销表空间的数据文件最小为 128M。

```sql
CREATE UNDO TABLESPACE ts_undo_d DATAFILE '+vg1/ts_undo_d.dat' SIZE 128M;
SELECT NAME, TEMPORARY, STATUS, FILE_COUNT FROM DV_TABLESPACES WHERE NAME = 'TS_UNDO_D';
DROP TABLESPACE ts_undo_d INCLUDING CONTENTS AND DATAFILES;
```

### tablespace_name

表空间名。名称在数据库中必须唯一。未加引号的名称按大写保存。

### EXTENTS

指定一个区包含的页数。取值范围为 8 到 8192，且必须是 2 的整数次幂。`EXTENTS` 不能与 `EXTENT AUTOALLOCATE` 同时指定。区是表向表空间申请空间的基本单位。适当增大可以提升顺序读写性能，但小表可能造成空间浪费。

对于固定区大小的普通表空间，省略 `EXTENTS` 时使用创建表空间时的 `DEFAULT_EXTENTS` 值。该参数的引擎默认值为 8，安装默认值为 128。可查询 `ADM_TABLESPACES.EXTENT_PAGES` 确认每个区的实际页数。

### DATAFILE

指定数据文件路径和初始大小。可以一次列出多个数据文件。

- `file_name`：单节点使用本地文件系统时，可以指定绝对路径或相对路径。相对路径保存在数据目录中。多节点集群必须使用共享存储路径。
- `SIZE`：初始文件大小。单个数据文件大小上限与 `PAGE_SIZE` 有关。撤销表空间的上限为 `4 * 1024 * 1024 * PAGE_SIZE`，其他表空间的上限为 `1024 * 1024 * 1024 * PAGE_SIZE`。
- `REUSE`：可以写出。写出后，数据文件仍按普通方式创建。

### AUTOEXTEND

控制数据文件是否自动扩展。省略时默认关闭。

- `OFF`：关闭自动扩展。
- `ON`：打开自动扩展。
- `NEXT`：每次扩展的大小。
- `MAXSIZE`：自动扩展上限。`UNLIMITED` 表示不设用户指定上限，但仍受数据文件最大大小限制。

同时指定 `MAXSIZE` 和 `NEXT` 时，`MAXSIZE` 不能小于 `NEXT`。

### NOLOGGING

创建 `NOLOGGING` 表空间。这类表空间减少部分操作的日志量。详见 [日志子句](../common_ddl_clauses/ddl_logging_clause.md)。

```sql
CREATE TABLESPACE ts_nl DATAFILE '+vg1/ts_nl.dat' SIZE 8M NOLOGGING;
SELECT NAME, STATUS FROM DV_TABLESPACES WHERE NAME = 'TS_NL';
DROP TABLESPACE ts_nl INCLUDING CONTENTS AND DATAFILES;
```

### AUTOOFFLINE

控制表空间在启动时是否自动离线。该设置只对用户自定义表空间有效。

- `ON`：启动时如果某个文件打开失败，表空间自动离线。
- `OFF`：启动时文件损坏或其他故障会导致数据库无法启动。

创建后，`DV_TABLESPACES.AUTO_OFFLINE` 显示该设置。

```sql
CREATE TABLESPACE ts_aof DATAFILE '+vg1/ts_aof.dat' SIZE 8M AUTOOFFLINE ON;
SELECT NAME, AUTO_OFFLINE FROM DV_TABLESPACES WHERE NAME = 'TS_AOF';
DROP TABLESPACE ts_aof INCLUDING CONTENTS AND DATAFILES;
```

### EXTENT AUTOALLOCATE

启用区大小自动分配。创建后，`DV_TABLESPACES.EXTENT_ALLOCATION` 显示分配方式。

```sql
CREATE TABLESPACE ts_aa DATAFILE '+vg1/ts_aa.dat' SIZE 8M EXTENT AUTOALLOCATE;
SELECT NAME, EXTENT_ALLOCATION, EXTENT_MANAGEMENT, STATUS FROM DV_TABLESPACES WHERE NAME = 'TS_AA';
DROP TABLESPACE ts_aa INCLUDING CONTENTS AND DATAFILES;
```

### 使用与事务

表空间创建后，建表或建索引时可指定 `TABLESPACE`。省略时使用用户默认表空间。`CREATE TABLESPACE` 属于 DDL，成功后不能回滚。

## 示例

以下示例使用 DSS 共享卷组 `+vg1`。执行前请用 `SHOW PARAMETER SHARED_PATH` 确认卷组名，并将路径中的 `+vg1` 替换为实际卷组名。创建和扩展表空间的完整示例见[表空间管理](../../database_administration_guide/data_object_management/tablespace_management.md)。

### 创建并删除表空间

下面的语句创建表空间后删除该表空间及其数据文件：

```sql
CREATE TABLESPACE ts_demo DATAFILE '+vg1/ts_demo.dat' SIZE 16M;
DROP TABLESPACE ts_demo INCLUDING CONTENTS AND DATAFILES;
```

### 创建带自动扩展的表空间

```sql
CREATE TABLESPACE ts_auto DATAFILE '+vg1/ts_auto.dat' SIZE 16M
  AUTOEXTEND ON NEXT 8M MAXSIZE 64M;
DROP TABLESPACE ts_auto INCLUDING CONTENTS AND DATAFILES;
```

### 创建不设用户指定上限的自动扩展表空间

```sql
CREATE TABLESPACE ts_unl DATAFILE '+vg1/ts_unl.dat' SIZE 16M
  AUTOEXTEND ON NEXT 8M MAXSIZE UNLIMITED;
DROP TABLESPACE ts_unl INCLUDING CONTENTS AND DATAFILES;
```

`MAXSIZE UNLIMITED` 表示不设用户指定上限，但仍受数据文件最大大小限制。

### 指定区大小

```sql
CREATE TABLESPACE ts_ext EXTENTS 16 DATAFILE '+vg1/ts_ext.dat' SIZE 16M;
DROP TABLESPACE ts_ext INCLUDING CONTENTS AND DATAFILES;
```

### 表空间保存数据文件

创建表空间时指定数据文件路径和大小。表空间创建后，可以在其中创建表和索引。

### 创建表空间后可以删除

```sql
CREATE TABLESPACE ts_re7 DATAFILE '+vg1/ts_re7.dat' SIZE 8M;
DROP TABLESPACE ts_re7 INCLUDING CONTENTS AND DATAFILES;
```

### 创建表空间后可以在其中建表

```sql
CREATE TABLESPACE ts_ok8 DATAFILE '+vg1/ts_ok8.dat' SIZE 8M;
CREATE TABLE ts_ok8_t (id INT) TABLESPACE ts_ok8;
DROP TABLE ts_ok8_t;
DROP TABLESPACE ts_ok8 INCLUDING CONTENTS AND DATAFILES;
```

### 写出 REUSE 后创建表空间

```sql
CREATE TABLESPACE ts_reu DATAFILE '+vg1/ts_reu.dat' SIZE 8M REUSE;
DROP TABLESPACE ts_reu INCLUDING CONTENTS AND DATAFILES;
```

### 查询表空间

表空间名、是否临时表空间、状态和数据文件个数可以从 `DV_TABLESPACES` 读取。

```sql
SELECT NAME, TEMPORARY, STATUS, FILE_COUNT FROM DV_TABLESPACES WHERE NAME = 'SYSTEM';
SELECT NAME, AUTO_PURGE, AUTO_OFFLINE, EXTENT_ALLOCATION FROM DV_TABLESPACES WHERE NAME = 'USERS';
SELECT TABLESPACE_NAME, TOTAL_SIZE, USED_SIZE, STATUS FROM MY_FREE_TABLESPACES WHERE TABLESPACE_NAME = 'USERS';
```
