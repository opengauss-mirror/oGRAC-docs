# ALTER TABLESPACE

## 用途

`ALTER TABLESPACE` 修改已有表空间，例如增加数据文件、打开或关闭自动扩展、重命名表空间、设置自动清理，以及收缩表空间。

## 前提条件

- 执行者需要相应表空间管理权限。
- 增加数据文件、修改自动扩展属性和重命名表空间时，数据库需处于 `OPEN` 状态。
- `AUTOOFFLINE` 只对用户表空间有效。
- 当前版本不支持通过 `DROP DATAFILE`、`RENAME DATAFILE` 或 `OFFLINE DATAFILE` 删除、重命名或离线单个数据文件。

## 语法

```
ALTER TABLESPACE tablespace_name
  { ADD DATAFILE datafile_clause [, ...]
  | RENAME TO new_tablespace_name
  | AUTOEXTEND { OFF | ON [NEXT size_clause] [MAXSIZE { size_clause | UNLIMITED }] }
  | AUTOOFFLINE { ON | OFF }
  | AUTOPURGE { ON | OFF }
  | SHRINK SPACE KEEP size_clause
  | PUNCH [SIZE size_clause] }
```

`datafile_clause` 与 [CREATE TABLESPACE](create_tablespace.md) 相同。

## 语义

### tablespace_name

要修改的表空间。表空间必须已经存在。

### ADD DATAFILE

向表空间增加一个或多个数据文件。单节点使用本地文件系统时，相对路径保存在数据目录中。多节点集群必须使用共享存储路径。使用 DSS 时，请将示例中的 `+vg1` 替换为实际共享卷组名。增加数据文件后，表空间可用空间随之增加。

### RENAME TO

把表空间重命名为 `new_tablespace_name`。新名称在数据库中必须唯一。重命名后，原表空间名不再可用。已经指定旧表空间名的用户默认表空间和对象定义需要一并检查。

### AUTOEXTEND

修改表空间或数据文件的自动扩展属性。含义与创建表空间时相同。

### AUTOOFFLINE

打开或关闭用户表空间的启动自动离线功能。修改后，`DV_TABLESPACES.AUTO_OFFLINE` 显示该设置。

```sql
CREATE TABLESPACE ts_aol DATAFILE '+vg1/ts_aol.dat' SIZE 8M;
ALTER TABLESPACE ts_aol AUTOOFFLINE ON;
SELECT NAME, AUTO_OFFLINE FROM DV_TABLESPACES WHERE NAME = 'TS_AOL';
ALTER TABLESPACE ts_aol AUTOOFFLINE OFF;
SELECT NAME, AUTO_OFFLINE FROM DV_TABLESPACES WHERE NAME = 'TS_AOL';
DROP TABLESPACE ts_aol INCLUDING CONTENTS AND DATAFILES;
```

### AUTOPURGE

打开或关闭表空间自动清理。`ON` 打开后，`DV_TABLESPACES.AUTO_PURGE` 为 `TRUE`。`OFF` 关闭后，该列为 `FALSE`。

### SHRINK SPACE KEEP

收缩表空间。`KEEP` 指定收缩后希望保留的表空间总大小。实际可回收的空间取决于各数据文件高水位线以上的连续空闲空间和各文件的最小保留大小。

收缩表空间要求 `ENABLE_HWN_CHANGE` 的运行值为 `TRUE`。该参数只读，默认为 `FALSE`，不能通过 `ALTER SYSTEM SET` 修改。请在实例启动前配置，启动后查询 `DV_PARAMETERS` 确认运行值。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'ENABLE_HWN_CHANGE';
```

`ENABLE_HWN_CHANGE` 为 `TRUE` 时，可以收缩表空间：

```sql
-- ALTER TABLESPACE ts_sk SHRINK SPACE KEEP 8M;
```

### PUNCH

打洞回收表空间中的空闲页。被打洞的页不能再由原表空间复用。加密表空间、临时表空间、撤销表空间和默认表空间不能打洞。

### 事务

`ALTER TABLESPACE` 属于 DDL，成功后不能回滚。

## 示例

### 增加数据文件、打开自动扩展并重命名表空间

```sql
CREATE TABLESPACE ts_alt DATAFILE '+vg1/ts_alt.dat' SIZE 16M;
ALTER TABLESPACE ts_alt ADD DATAFILE '+vg1/ts_alt2.dat' SIZE 8M;
ALTER TABLESPACE ts_alt AUTOEXTEND ON NEXT 8M;
ALTER TABLESPACE ts_alt RENAME TO ts_alt2;
DROP TABLESPACE ts_alt2 INCLUDING CONTENTS AND DATAFILES;
```

### 修改后确认表空间仍可用

```sql
CREATE TABLESPACE ts_altq DATAFILE '+vg1/ts_altq.dat' SIZE 8M;
ALTER TABLESPACE ts_altq ADD DATAFILE '+vg1/ts_altq2.dat' SIZE 8M;
DROP TABLESPACE ts_altq INCLUDING CONTENTS AND DATAFILES;
```

修改表空间不会删除其中已有对象。删除表空间见 [DROP TABLESPACE](drop_tablespace.md)。

### 修改后确认表空间仍可删除

```sql
CREATE TABLESPACE ts_ok DATAFILE '+vg1/ts_ok.dat' SIZE 8M;
ALTER TABLESPACE ts_ok ADD DATAFILE '+vg1/ts_ok2.dat' SIZE 8M;
DROP TABLESPACE ts_ok INCLUDING CONTENTS AND DATAFILES;
```

### 增加数据文件后表空间仍可删除

增加数据文件后，表空间可用空间随之增加。删除表空间时，写出 `INCLUDING CONTENTS AND DATAFILES` 可以一并删除其中对象和数据文件。

```sql
CREATE TABLESPACE ts_add4 DATAFILE '+vg1/ts_add4.dat' SIZE 8M;
ALTER TABLESPACE ts_add4 ADD DATAFILE '+vg1/ts_add4b.dat' SIZE 8M;
DROP TABLESPACE ts_add4 INCLUDING CONTENTS AND DATAFILES;
```

### 修改表空间不删除已有对象

增加数据文件或修改自动扩展后，表空间中已有对象仍然保留。删除表空间见 [DROP TABLESPACE](drop_tablespace.md)。

### 打开自动扩展后表空间仍可删除

```sql
CREATE TABLESPACE ts_ae7 DATAFILE '+vg1/ts_ae7.dat' SIZE 8M;
ALTER TABLESPACE ts_ae7 AUTOEXTEND ON NEXT 8M;
DROP TABLESPACE ts_ae7 INCLUDING CONTENTS AND DATAFILES;
```

### 把自动扩展上限改为 UNLIMITED

```sql
CREATE TABLESPACE ts_unl2 DATAFILE '+vg1/ts_unl2.dat' SIZE 16M;
ALTER TABLESPACE ts_unl2 AUTOEXTEND ON NEXT 8M MAXSIZE UNLIMITED;
DROP TABLESPACE ts_unl2 INCLUDING CONTENTS AND DATAFILES;
```

### 关闭自动扩展后表空间仍可删除

```sql
CREATE TABLESPACE ts_ao8 DATAFILE '+vg1/ts_ao8.dat' SIZE 8M;
ALTER TABLESPACE ts_ao8 AUTOEXTEND OFF;
DROP TABLESPACE ts_ao8 INCLUDING CONTENTS AND DATAFILES;
```

### 打开和关闭自动清理

```sql
CREATE TABLESPACE ts_ap DATAFILE '+vg1/ts_ap.dat' SIZE 8M;
ALTER TABLESPACE ts_ap AUTOPURGE ON;
SELECT NAME, AUTO_PURGE FROM DV_TABLESPACES WHERE NAME = 'TS_AP';
ALTER TABLESPACE ts_ap AUTOPURGE OFF;
SELECT NAME, AUTO_PURGE FROM DV_TABLESPACES WHERE NAME = 'TS_AP';
DROP TABLESPACE ts_ap INCLUDING CONTENTS AND DATAFILES;
```

### 打洞回收空闲页

```sql
CREATE TABLESPACE ts_pn DATAFILE '+vg1/ts_pn.dat' SIZE 16M;
ALTER TABLESPACE ts_pn PUNCH;
DROP TABLESPACE ts_pn INCLUDING CONTENTS AND DATAFILES;
```
