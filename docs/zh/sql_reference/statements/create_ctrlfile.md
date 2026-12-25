# CREATE CTRLFILE

## 用途

`CREATE CTRLFILE` 重建控制文件。该语句用于控制文件缺失时的恢复场景。控制文件已存在时，不能重复创建。

## 前提条件

- 执行者需要 `CREATE CTRLFILE` 权限。
- 数据库需处于未挂载状态。
- 指定的日志文件和数据文件必须已经存在，并且与重建前的数据库文件一致。

## 语法

```
create_ctrlfile ::=
  CREATE CTRLFILE [ctrlfile_option ...]

ctrlfile_option ::=
  LOGFILE ( 'file_name' [, ...] )
  | DATAFILE ( 'file_name' [, ...] )
  | CHARSET charset_name
  | ARCHIVELOG
  | NOARCHIVELOG
```

## 语义

### LOGFILE

列出重建控制文件时要登记的日志文件。多个文件用逗号分隔，并放在括号中。

### DATAFILE

列出重建控制文件时要登记的数据文件。多个文件用逗号分隔，并放在括号中。

### CHARSET

指定数据库字符集。字符集使用 UTF-8 或 GBK。

### ARCHIVELOG / NOARCHIVELOG

指定重建后的归档模式。`ARCHIVELOG` 打开归档，`NOARCHIVELOG` 关闭归档。

### 限制

该语句会改写控制文件，只能在恢复场景下由具备相应权限的管理员执行。文档示例不在已打开的业务实例上执行该语句。

## 示例

### 重建控制文件写法

文档示例不在已打开的业务实例上执行该语句。

```sql
-- 在未挂载状态下重建控制文件
-- CREATE CTRLFILE
--   LOGFILE ('redo1.log', 'redo2.log', 'redo3.log')
--   DATAFILE ('system.dbf', 'sysaux.dbf', 'user.dbf')
--   CHARSET UTF8
--   ARCHIVELOG;
```

## 使用限制

- 数据库需处于未挂载状态。
- 控制文件已存在时，不能重复创建。
- 指定的日志文件和数据文件必须已经存在，并且与重建前的数据库文件一致。
- 该语句会改写控制文件，只能在恢复场景下执行。

重建控制文件前，先确认日志文件和数据文件清单与当前数据库一致。字符集和归档模式也必须与重建目标一致。控制文件重建完成后，再按恢复流程打开数据库。

### 重建前核对文件清单

重建控制文件前，先确认日志文件和数据文件清单与当前数据库一致。字符集和归档模式也必须与重建目标一致。

```sql
SELECT STATUS FROM DV_DATABASE;
```

文档示例不在已打开的业务实例上执行 `CREATE CTRLFILE`。

### 重建控制文件需要的选项

`LOGFILE` 列出日志文件。`DATAFILE` 列出数据文件。`CHARSET` 指定字符集。`ARCHIVELOG` 和 `NOARCHIVELOG` 指定归档模式。

```sql
SELECT STATUS FROM DV_DATABASE;
```

这些选项必须与重建前的数据库文件和目标状态一致。文档示例不在已打开的业务实例上执行 `CREATE CTRLFILE`。

### 重建前再次确认实例状态

```sql
SELECT STATUS FROM DV_DATABASE;
```

### 控制文件语句不在共享实例上执行

`CREATE CTRLFILE` 用于重建控制文件。共享实例上只查看当前数据库状态，不执行该语句。

```sql
SELECT STATUS FROM DV_DATABASE;
```

### 重建控制文件属于实例管理

`CREATE CTRLFILE` 用于重建控制文件。业务会话中只查看数据库状态，不执行该语句。

### 查看数据库状态后再决定是否重建控制文件

```sql
SELECT STATUS FROM DV_DATABASE;
SELECT COUNT(*) FROM DV_SESSIONS;
```

### 重建控制文件前确认实例状态

```sql
SELECT STATUS FROM DV_DATABASE;
COMMIT;
```

重建控制文件前，先确认数据库状态和当前会话。
