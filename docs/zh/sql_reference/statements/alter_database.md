# ALTER DATABASE

## 用途

`ALTER DATABASE` 修改数据库状态或数据库级属性。可以挂载或打开数据库，维护日志文件和数据文件，切换归档模式，以及执行主备切换、故障切换和角色转换。

## 前提条件

执行者需要 `ALTER DATABASE` 权限。不同子句要求数据库处于对应状态。挂载、打开、主备切换和角色转换属于实例管理操作，不要在普通业务会话中随意执行。

## 语法

```
alter_database ::=
  ALTER DATABASE [database_name]
    { startup_clause
    | logfile_clause
    | archivelog_clause
    | datafile_clause
    | standby_clause
    | convert_clause
    | misc_clause }

startup_clause ::=
  MOUNT
  | OPEN [open_option] [IGNORE SYSTIME]

open_option ::=
  RESETLOGS
  | READ ONLY
  | READ WRITE
  | RESTRICTED
  | UPGRADE [REPLAY UNTIL lfn]
  | FORCE IGNORE LOGS
  | REPLAY UNTIL lfn
  | MAXFIX

logfile_clause ::=
  ADD LOGFILE ( add_logfile_spec [, ...] )
  | DROP LOGFILE ( 'file_name' )
  | ARCHIVE LOGFILE ( 'file_name' [, ...] )
  | CLEAR LOGFILE file_id

add_logfile_spec ::=
  'file_name' SIZE size_clause
    [BLOCKSIZE { 512 | 4096 }]
    [INSTANCE instance_id]

archivelog_clause ::=
  ARCHIVELOG
  | NOARCHIVELOG
  | DELETE ARCHIVELOG { ALL | UNTIL TIME 'date_string' | ABNORMAL } [FORCE]
  | DELETE BACKUPSET TAG 'tag' [FORCE]

datafile_clause ::=
  DATAFILE { 'file_name' | file_number } [, ...]
    { AUTOEXTEND { OFF | ON [NEXT size_clause] [MAXSIZE { size_clause | UNLIMITED }] }
    | RESIZE size_clause }

standby_clause ::=
  SET STANDBY DATABASE TO MAXIMIZE { PROTECTION | AVAILABILITY | PERFORMANCE }
  | SWITCHOVER [TIMEOUT timeout_seconds]
  | FAILOVER [FORCE]

convert_clause ::=
  CONVERT TO { READONLY | READWRITE | [CASCADED] PHYSICAL STANDBY [MOUNT] }

misc_clause ::=
  SET TIME_ZONE = 'timezone_offset'
  | REBUILD TABLESPACE tablespace_name
  | ENABLE_LOGIC_REPLICATION { ON | OFF }
  | CANCEL UPGRADE
  | UPGRADE PROCEDURE
```

`size_clause` 见 [大小子句](../common_ddl_clauses/ddl_size_clause.md)。数据文件说明见 [文件说明子句](../common_ddl_clauses/ddl_file_specification.md)。

## 语义

### database_name

要修改的数据库。省略时使用当前数据库。指定名称时，必须与当前数据库名一致。未挂载状态下不能指定数据库名。

### MOUNT

挂载数据库。挂载后可以执行部分维护操作，但普通业务会话还不能访问数据。数据库启动后通常先挂载再打开。

### OPEN

打开数据库。省略打开选项时，按读写方式打开。

- `RESETLOGS`：重置日志后打开。
- `READ ONLY`：只读打开，只能查询。
- `READ WRITE`：读写打开。
- `RESTRICTED`：受限打开。该模式用于维护和应急修复，只允许具备相应权限的会话连接。
- `UPGRADE`：升级模式打开。该模式下只加载核心系统目录。
- `FORCE IGNORE LOGS`：强制忽略日志文件后打开。不能与 `READ ONLY`、`RESTRICTED` 或 `RESETLOGS` 同时使用。
- `REPLAY UNTIL lfn`：备库打开后重做到指定日志序号为止。`lfn` 不能为 0。
- `MAXFIX`：以最大修复方式打开。
- `IGNORE SYSTIME`：忽略系统时间跳变对数据库的影响。

### ADD LOGFILE

增加一个或多个重做日志文件。日志文件号、路径、状态和大小可以从 `DV_LOG_FILES` 读取。

- `file_name`：日志文件路径。
- `SIZE`：日志文件大小。
- `BLOCKSIZE`：日志文件块大小，只能是 `512` 或 `4096`。省略时默认 `512`。
- `INSTANCE`：日志文件所属实例号。省略时使用当前实例。指定值必须等于当前实例号。

多写集群中，增加或删除日志文件只修改执行语句的实例，不作为普通逻辑 DDL 广播。

### DROP LOGFILE

删除一个日志文件。一次只能删除一个文件。删除前应确认该文件不再需要。

### ARCHIVE LOGFILE

归档一个或多个联机日志文件。

### CLEAR LOGFILE

按日志文件号清除并重建日志文件。日志文件头损坏且该文件可以清除时，可用该子句恢复启动。

### ARCHIVELOG / NOARCHIVELOG

打开或关闭归档模式。当前归档模式可以从 `DV_DATABASE.LOG_MODE` 读取。数据库状态、打开状态、角色和保护模式也可以从 `DV_DATABASE` 读取。

### DELETE ARCHIVELOG

删除归档日志。该操作只能在归档模式下执行。归档日志名、序号、状态和开始时间可以从 `DV_ARCHIVED_LOGS` 读取。

- `ALL`：删除满足删除条件的全部归档日志。
- `UNTIL TIME 'date_string'`：删除指定时间之前、且满足删除条件的归档日志。时间格式为 `YYYY-MM-DD HH24:MI:SS`。
- `ABNORMAL`：删除异常归档日志。
- `FORCE`：即使归档日志尚未备份，也执行删除。

### DELETE BACKUPSET

删除备份集物理文件，以及 `SYS_BACKUP_SETS` 中的备份集记录。`FORCE` 强制删除系统目录中的备份集记录。

### DATAFILE

修改一个或多个数据文件的自动扩展属性，或调整文件大小。数据文件可以按文件名或文件号指定。

- `AUTOEXTEND OFF`：关闭自动扩展。
- `AUTOEXTEND ON`：打开自动扩展。`NEXT` 是每次扩展大小，省略时默认 16M。`MAXSIZE` 是扩展上限。`UNLIMITED` 表示不设用户指定上限，但仍受数据文件最大大小限制。
- `RESIZE`：把数据文件调整到指定大小。

修改后，可以从 `DV_DATA_FILES` 读取自动扩展属性和文件大小。

```sql
CREATE TABLESPACE ts_df DATAFILE '+vg1/ts_df.dat' SIZE 16M AUTOEXTEND ON NEXT 8M MAXSIZE 64M;
ALTER DATABASE DATAFILE '+vg1/ts_df.dat' AUTOEXTEND OFF;
SELECT AUTO_EXTEND FROM DV_DATA_FILES WHERE FILE_NAME LIKE '%ts_df%';
ALTER DATABASE DATAFILE '+vg1/ts_df.dat' AUTOEXTEND ON NEXT 8M MAXSIZE 64M;
ALTER DATABASE DATAFILE '+vg1/ts_df.dat' AUTOEXTEND ON NEXT 8M MAXSIZE UNLIMITED;
ALTER DATABASE DATAFILE '+vg1/ts_df.dat' RESIZE 24M;
SELECT BYTES FROM DV_DATA_FILES WHERE FILE_NAME LIKE '%ts_df%';
DROP TABLESPACE ts_df INCLUDING CONTENTS AND DATAFILES;
```

也可以按文件号修改数据文件：

```sql
CREATE TABLESPACE ts_dfn DATAFILE '+vg1/ts_dfn.dat' SIZE 16M AUTOEXTEND ON NEXT 8M MAXSIZE 64M;
SELECT ID, FILE_NAME FROM DV_DATA_FILES WHERE FILE_NAME LIKE '%ts_dfn%';
ALTER DATABASE DATAFILE 17 AUTOEXTEND OFF;
SELECT AUTO_EXTEND FROM DV_DATA_FILES WHERE ID = 17;
ALTER DATABASE DATAFILE 17 AUTOEXTEND ON NEXT 8M MAXSIZE UNLIMITED;
ALTER DATABASE DATAFILE 17 RESIZE 24M;
DROP TABLESPACE ts_dfn INCLUDING CONTENTS AND DATAFILES;
```

上面的文件号 `17` 需要换成 `DV_DATA_FILES` 中实际读到的 `ID`。

### SET STANDBY DATABASE TO MAXIMIZE

设置备库数据保护模式。

- `PROTECTION`：最大保护。主库事务要等备库收到重做日志后才能提交。
- `AVAILABILITY`：最大可用。备库暂时收不到重做日志时，保护模式临时改为最大性能。
- `PERFORMANCE`：最大性能。主库事务提交不依赖备库是否收到重做日志。

### SWITCHOVER

执行主备切换。`TIMEOUT` 指定超时秒数，取值可以是 `0`，或 `30` 到 `1800`。省略或取 `0` 时使用默认超时。

### FAILOVER

在主备关系异常时把备库提升为主库。指定 `FORCE` 时，即使主备关系未表现为异常，也可以执行该操作。

### CONVERT TO

修改数据库角色或读写状态。

- `READONLY`：转为只读。
- `READWRITE`：转为读写。
- `PHYSICAL STANDBY`：转为物理备库。
- `CASCADED PHYSICAL STANDBY`：转为级联备库。
- `MOUNT`：只转换角色，保持当前挂载状态。省略时，角色转换后数据库在打开状态下进入只读。

### SET TIME_ZONE

修改数据库时区。取值使用 `'+08:00'` 这类偏移。数据库中已有 `TIMESTAMP WITH LOCAL TIME ZONE` 列时，不能修改数据库时区。

### REBUILD TABLESPACE

重建指定表空间。

### ENABLE_LOGIC_REPLICATION

打开或关闭全局逻辑复制。

### CANCEL UPGRADE

取消升级模式。数据库升级完成后，需要取消 `UPGRADE` 模式。

### UPGRADE PROCEDURE

升级过程化对象。

### 启动顺序和事务

数据库启动后通常先执行 `MOUNT`，再执行 `OPEN`。`ALTER DATABASE` 影响数据库级状态，不作为普通业务事务的一部分回滚。

## 示例

### 实例管理写法

下列语句用于实例管理，文档示例不在已打开的业务实例上执行。

```sql
-- 挂载并打开数据库
-- ALTER DATABASE MOUNT;
-- ALTER DATABASE OPEN;

-- 增加日志文件
-- ALTER DATABASE ADD LOGFILE ('redo_add.log' SIZE 64M BLOCKSIZE 512);

-- 调整数据文件自动扩展
-- ALTER DATABASE DATAFILE 'user.dbf' AUTOEXTEND ON NEXT 8M MAXSIZE 1G;

-- 设置数据库时区
-- ALTER DATABASE SET TIME_ZONE = '+08:00';

-- 删除备份集
-- ALTER DATABASE DELETE BACKUPSET TAG 'docbakprep';
```

### 设置数据库时区

```sql
SELECT DBTIMEZONE FROM SYS_DUMMY;
ALTER DATABASE SET TIME_ZONE = '+08:00';
SELECT DBTIMEZONE FROM SYS_DUMMY;
```

### 删除备份集

```sql
BACKUP DATABASE TAG 'docdelbak' FORMAT '/tmp/sqlref_docs_bak/delbak';
ALTER DATABASE DELETE BACKUPSET TAG 'docdelbak';
SELECT TAG FROM SYS_BACKUP_SETS WHERE TAG = 'docdelbak';
```

### 打开和关闭逻辑复制

```sql
ALTER DATABASE ENABLE_LOGIC_REPLICATION ON;
ALTER DATABASE ENABLE_LOGIC_REPLICATION OFF;
```

### 查询数据库状态和日志文件

```sql
SELECT NAME, STATUS, OPEN_STATUS, LOG_MODE, DATABASE_ROLE, PROTECTION_MODE FROM DV_DATABASE;
SELECT ID, FILE_NAME, STATUS, BYTES FROM DV_LOG_FILES;
SELECT NAME, SEQUENCE#, STATUS, FIRST_TIME FROM DV_ARCHIVED_LOGS WHERE ROWNUM <= 3;
```
