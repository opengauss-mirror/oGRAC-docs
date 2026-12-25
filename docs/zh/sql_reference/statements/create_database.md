# CREATE DATABASE

## 用途

`CREATE DATABASE` 创建数据库，指定控制文件、系统表空间、默认表空间、撤销表空间、临时表空间和日志文件。

## 前提条件

- 执行者需要 `CREATE DATABASE` 权限。
- 通常在安装过程中创建，不在日常业务中手工执行。
- 创建失败后需要重启实例再创建。

## 语法

```
create_database ::=
  CREATE DATABASE [CLUSTERED] database_name
    [USER SYS IDENTIFIED BY password]
    [CHARACTER SET charset]
    [CONTROLFILE ('file1' [, 'file2' ...])]
    [ARCHIVELOG | NOARCHIVELOG]
    [MAXINSTANCES integer]
    [SYSTEM TABLESPACE DATAFILE datafile_clause]
    [SYSAUX TABLESPACE DATAFILE datafile_clause]
    [DEFAULT TABLESPACE DATAFILE datafile_clause]
    [UNDO TABLESPACE DATAFILE datafile_clause]
    [TEMPORARY TABLESPACE TEMPFILE datafile_clause]
    [NOLOGGING TABLESPACE TEMPFILE datafile_clause]
    [NOLOGGING UNDO TABLESPACE TEMPFILE datafile_clause]
    [LOGFILE logfile_clause]
    [INSTANCE instance_node ...]
    [WITH DBCOMPATIBILITY {'A' | 'B' | 'C'}]

instance_node ::=
  NODE node_id
    [UNDO TABLESPACE DATAFILE datafile_clause]
    [TEMPORARY TABLESPACE TEMPFILE datafile_clause]
    [NOLOGGING UNDO TABLESPACE TEMPFILE datafile_clause]
    [LOGFILE (logfile_spec [, ...])]

datafile_clause ::=
  'file_name' SIZE size_clause
    [AUTOEXTEND { OFF | ON [NEXT size_clause] [MAXSIZE { size_clause | UNLIMITED }] }]

logfile_clause ::=
  logfile_spec [, logfile_spec]...

logfile_spec ::=
  'file_name' SIZE size_clause
    [BLOCKSIZE { 512 | 4096 }]
    [INSTANCE instance_id]
```

`size_clause` 见 [大小子句](../common_ddl_clauses/ddl_size_clause.md)。文件说明见 [文件说明子句](../common_ddl_clauses/ddl_file_specification.md)。

## 语义

### CLUSTERED

按集群方式创建数据库。

### database_name

数据库名。名称需符合标识符规则。

### USER SYS IDENTIFIED BY

设置 `SYS` 用户口令。用户名必须是 `SYS`。

### ARCHIVELOG / NOARCHIVELOG

指定创建后的归档模式。`ARCHIVELOG` 打开归档，`NOARCHIVELOG` 关闭归档。

### MAXINSTANCES

指定数据库允许的最大实例数。

### CHARACTER SET

数据库字符集。可用值为 UTF-8 和 GBK。省略时默认 UTF-8。

### CONTROLFILE

控制文件路径列表。多个文件用逗号分隔。

### SYSTEM TABLESPACE

系统表空间数据文件，用于保存核心元数据。

### SYSAUX TABLESPACE

辅助系统表空间，用于保存数据字典以外的组件数据。

### DEFAULT TABLESPACE

用户创建对象时使用的默认表空间。

### UNDO TABLESPACE

撤销表空间，用于保存事务回滚和一致性读所需的旧数据。

### TEMPORARY TABLESPACE

临时表空间，用于排序、哈希连接等操作产生的临时数据。

### NOLOGGING TABLESPACE / NOLOGGING UNDO TABLESPACE

`NOLOGGING` 数据和对应撤销数据使用的表空间。

### LOGFILE

创建数据库日志文件。至少需要三个日志文件。日志文件大小需满足最小值要求。

- `SIZE`：日志文件大小。
- `BLOCKSIZE`：日志文件块大小，只能是 `512` 或 `4096`。省略时默认 `512`。
- `INSTANCE`：日志文件所属实例号。省略时使用当前实例。

### INSTANCE

按节点登记集群实例。每个节点写成 `NODE node_id`，并可为本节点指定撤销表空间、临时表空间、`NOLOGGING` 撤销表空间和日志文件。

### WITH DBCOMPATIBILITY

指定数据库兼容类型。可用值为 `'A'`、`'B'` 和 `'C'`。省略时使用默认兼容类型。

### 限制

文档不在已打开实例上重复创建数据库。

## 示例

### 创建数据库写法

安装流程使用该语句。下面给出完整写法，文档不在已打开实例上执行。

```sql
-- CREATE DATABASE ograc
--   CHARACTER SET UTF8
--   CONTROLFILE ('ctrl1.dft', 'ctrl2.dft', 'ctrl3.dft')
--   SYSTEM TABLESPACE DATAFILE 'system.dbf' SIZE 256M AUTOEXTEND ON NEXT 16M MAXSIZE 2G
--   SYSAUX TABLESPACE DATAFILE 'sysaux.dbf' SIZE 128M
--   DEFAULT TABLESPACE DATAFILE 'user.dbf' SIZE 128M AUTOEXTEND ON NEXT 8M MAXSIZE 1G
--   UNDO TABLESPACE DATAFILE 'undo.dbf' SIZE 128M
--   TEMPORARY TABLESPACE TEMPFILE 'temp.dbf' SIZE 64M
--   LOGFILE ('redo1.log' SIZE 64M BLOCKSIZE 512,
--            'redo2.log' SIZE 64M BLOCKSIZE 512,
--            'redo3.log' SIZE 64M BLOCKSIZE 512)
--   ARCHIVELOG
--   MAXINSTANCES 2
--   WITH DBCOMPATIBILITY 'A';
```

创建数据库属于实例管理操作。业务会话中只查看当前数据库状态。
