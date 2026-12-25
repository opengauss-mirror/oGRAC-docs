# RESTORE

## 用途

`RESTORE` 从备份集恢复数据库、归档日志、控制文件或指定数据文件。恢复数据库和归档日志需要数据库处于未挂载状态。文件级恢复需要数据库处于挂载状态。

## 前提条件

- 执行者需要相应恢复权限。
- `RESTORE DATABASE` 和 `RESTORE ARCHIVELOG` 要求数据库处于 `NOMOUNT` 状态。
- `RESTORE FILERECOVER` 要求数据库处于 `MOUNT` 状态。
- 源路径必须指向可用的备份集。

## 语法

```
restore ::=
  RESTORE DATABASE FROM 'path' [restore_option]...
  | RESTORE ARCHIVELOG FROM 'path' [backup_opt]
  | RESTORE COPYCTRL TO 'path' [restore_option]...
  | RESTORE FLUSHPAGE FROM 'path' [restore_option]...
  | RESTORE FILERECOVER { FILEID file_id | FILENAME 'file_name' } FROM 'path' [backup_opt]
  | RESTORE BLOCKRECOVER DATAFILE file_id PAGE page_id FROM 'path' [UNTIL LFN lfn]
```

`restore_option` 与 [BACKUP](backup.md) 中的备份选项写法相同。

## 语义

### RESTORE DATABASE FROM

从指定备份集恢复整个数据库。该操作在 `NOMOUNT` 状态下执行。

### RESTORE ARCHIVELOG FROM

从指定备份集恢复归档日志。该操作在 `NOMOUNT` 状态下执行。

### RESTORE COPYCTRL TO

把控制文件副本写到指定路径。

### RESTORE FLUSHPAGE FROM

从指定备份集恢复刷页数据。

### RESTORE FILERECOVER

按文件号或文件名恢复单个数据文件。该操作在 `MOUNT` 状态下执行。

### RESTORE BLOCKRECOVER

按数据文件号和页面号恢复单个页面。该子句用于特定实例形态。

## 示例

### 复制控制文件

下面的语句把控制文件副本写到指定路径：

```sql
RESTORE COPYCTRL TO '/tmp/sqlref_docs_bak/ctrlcopy';
```

### 恢复数据库和归档日志

下面给出恢复写法。已打开的实例上不执行这些语句：

```sql
-- RESTORE DATABASE FROM '/tmp/sqlref_docs_bak/db1';
-- RESTORE ARCHIVELOG FROM '/tmp/sqlref_docs_bak/archall';
```

### 恢复单个数据文件

```sql
-- RESTORE FILERECOVER FILEID 1 FROM '/tmp/sqlref_docs_bak/db1';
```

恢复完成后，按 [ALTER DATABASE](alter_database.md) 把数据库挂载并打开，再按 [RECOVER](recover.md) 应用日志。

## 使用限制

- `RESTORE DATABASE` 和 `RESTORE ARCHIVELOG` 只能在 `NOMOUNT` 状态下执行。
- `RESTORE FILERECOVER` 只能在 `MOUNT` 状态下执行。
- 源路径必须指向可用的备份集。
- 已打开的业务实例上不要执行会改写数据文件的恢复语句。
