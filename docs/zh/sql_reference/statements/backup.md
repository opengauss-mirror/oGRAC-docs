# BACKUP

## 用途

`BACKUP` 备份数据库或归档日志，也可以取消当前备份进程。备份结果写入指定目录，并记录到 `SYS_BACKUP_SETS`。删除备份集使用 [ALTER DATABASE](alter_database.md) 的 `DELETE BACKUPSET TAG`。

## 前提条件

- 执行者需要相应备份权限。
- 数据库处于打开状态时可以执行数据库备份和归档备份。
- `FORMAT` 指定的目录必须可由数据库安装用户写入。
- 同一 `TAG` 不能重复使用。

## 语法

```
backup ::=
  BACKUP DATABASE [backup_option]...
  | BACKUP ARCHIVELOG { ALL | FROM ASN archive_seq } [backup_option]...
  | BACKUP CANCEL CURRENT PROCESS

backup_option ::=
  FORMAT 'path'
  | TAG 'tag'
  | FULL
  | INCREMENTAL LEVEL integer
  | INCREMENTAL LEVEL integer CUMULATIVE
  | AS { LZ4 | ZLIB | ZSTD } COMPRESSED BACKUPSET [LEVEL integer]
  | PARALLELISM integer
  | BUFFER SIZE size_clause
  | SECTION THRESHOLD size_clause
  | SKIP BADBLOCK
  | PREPARE
  | FINISH SCN scn
  | PASSWORD password
  | EXCLUDE FOR TABLESPACE tablespace [, ...]
  | COPY OF TABLESPACE tablespace [, ...]
```

`size_clause` 见 [大小子句](../common_ddl_clauses/ddl_size_clause.md)。

## 语义

### BACKUP DATABASE

备份当前数据库。省略 `FULL` 和 `INCREMENTAL` 时，按完整备份处理。

### BACKUP ARCHIVELOG

备份归档日志。`ALL` 备份全部归档日志。`FROM ASN` 从指定归档序号开始备份。

### BACKUP CANCEL CURRENT PROCESS

取消当前正在执行的备份进程。

### FORMAT

指定备份输出路径。省略时使用实例默认备份位置。

### TAG

为备份集指定标签。标签写入 `SYS_BACKUP_SETS`，按小写保存。省略时由数据库生成标签。

### FULL

执行完整备份。

### INCREMENTAL LEVEL

执行增量备份。增量备份要求已经存在可用的基准备份集。`CUMULATIVE` 表示累计增量。

### AS ... COMPRESSED BACKUPSET

按指定压缩算法生成压缩备份集。可用算法为 `LZ4`、`ZLIB` 和 `ZSTD`。`LEVEL` 指定压缩级别。

### PARALLELISM

指定备份并行度。

### BUFFER SIZE

指定备份缓冲区大小。最小值为 `8M`。

### SECTION THRESHOLD

按指定大小切分备份段。最小值为 `128M`。

### SKIP BADBLOCK

备份时跳过坏块。

### PREPARE

准备增量备份。该子句需要同时指定 `TAG`。

### FINISH SCN

结束此前准备的备份，并指定结束 SCN。该子句需要同时指定 `TAG`，并且不能同时指定 `FORMAT`。

### PASSWORD

为备份集设置密码。密码长度必须满足最小长度要求。

### EXCLUDE FOR TABLESPACE

备份时排除指定表空间。

### COPY OF TABLESPACE

只备份指定表空间。

## 示例

### 备份数据库

下面的语句把数据库备份到指定目录：

```sql
BACKUP DATABASE FORMAT '/tmp/sqlref_docs_bak/db1';
SELECT COUNT(*) FROM SYS_BACKUP_SETS;
```

备份集标签、目录、增量级别和开始时间可以从 `SYS_BACKUP_SETS` 读取。

```sql
SELECT TAG, DIR, INCREMENTAL_LEVEL, START_TIME FROM SYS_BACKUP_SETS WHERE ROWNUM <= 5;
```

### 完整备份

```sql
BACKUP DATABASE FULL FORMAT '/tmp/sqlref_docs_bak/dbfull';
```

### 压缩备份集

```sql
BACKUP DATABASE AS ZSTD COMPRESSED BACKUPSET FORMAT '/tmp/sqlref_docs_bak/dbzstd';
BACKUP DATABASE AS LZ4 COMPRESSED BACKUPSET FORMAT '/tmp/sqlref_docs_bak/dblz4';
BACKUP DATABASE AS ZLIB COMPRESSED BACKUPSET LEVEL 1 FORMAT '/tmp/sqlref_docs_bak/dbzlib';
```

### 指定并行度、缓冲区和切分大小

```sql
BACKUP DATABASE PARALLELISM 1 FORMAT '/tmp/sqlref_docs_bak/dbp';
BACKUP DATABASE BUFFER SIZE 8M FORMAT '/tmp/sqlref_docs_bak/dbb';
BACKUP DATABASE SECTION THRESHOLD 128M FORMAT '/tmp/sqlref_docs_bak/dbsec';
```

### 跳过坏块并设置密码

```sql
BACKUP DATABASE SKIP BADBLOCK FORMAT '/tmp/sqlref_docs_bak/dbskip';
BACKUP DATABASE PASSWORD 'Backup_123456' FORMAT '/tmp/sqlref_docs_bak/dbpwd';
```

### 准备增量备份

```sql
BACKUP DATABASE PREPARE TAG 'docbakprep' FORMAT '/tmp/sqlref_docs_bak/dbprep';
```

### 结束已准备的备份

`PREPARE` 和 `FINISH SCN` 需要在同一会话中执行，并且使用同一个 `TAG`。`FINISH SCN` 不能同时指定 `FORMAT`。

```sql
BACKUP DATABASE PREPARE TAG 'docfin3' FORMAT '/tmp/sqlref_docs_bak/dbfin3';
BACKUP DATABASE FINISH SCN 999999999999999 TAG 'docfin3';
```

### 备份归档日志

```sql
BACKUP ARCHIVELOG ALL FORMAT '/tmp/sqlref_docs_bak/archall';
BACKUP ARCHIVELOG FROM ASN 1 FORMAT '/tmp/sqlref_docs_bak/arch1';
```

### 指定备份集标签

```sql
BACKUP DATABASE TAG 'docgaptag' FORMAT '/tmp/sqlref_docs_bak/tagbak';
SELECT TAG, DIR FROM SYS_BACKUP_SETS WHERE TAG = 'docgaptag';
```

### 取消当前备份进程

```sql
BACKUP CANCEL CURRENT PROCESS;
```

## 使用限制

- `TAG` 在备份集中必须唯一。
- `BUFFER SIZE` 不能小于 `8M`。
- `SECTION THRESHOLD` 不能小于 `128M`。
- `PREPARE` 和 `FINISH SCN` 需要同时指定 `TAG`。
- `FINISH SCN` 不能同时指定 `FORMAT`。
- 增量备份要求已经存在可用的基准备份集。
