# ALTER SYSTEM

## 用途

`ALTER SYSTEM` 修改系统参数或执行系统级操作，例如切换日志、设置参数、终止会话、执行检查点、刷新缓冲和加载配置。

## 前提条件

执行者需要 `ALTER SYSTEM` 权限。部分子句还要求数据库处于特定状态。

## 语法

```
alter_system ::=
  ALTER SYSTEM
    { SWITCH LOGFILE
    | SET parameter_name = parameter_value [SCOPE = { MEMORY | PFILE | BOTH }]
    | SET REPLICATION { ON 'connect_string' | OFF }
    | ARCHIVE_SET parameter_name = parameter_value [SCOPE = { MEMORY | PFILE | BOTH }] [GLOBAL | LOCAL]
    | ARCHIVE_SET REPLICATION { ON 'connect_string' | OFF }
    | LOAD DICTIONARY FOR [schema.]object
    | INIT DICTIONARY
    | FLUSH { BUFFER | SQLPOOL }
    | RECYCLE SHAREDPOOL [FORCE]
    | DUMP DATAFILE file_id PAGE page_id [TO 'file_name']
    | DUMP CTRLFILE [TO 'file_name']
    | DUMP CATALOG TABLE [schema.]table [TO 'file_name']
    | DUMP CATALOG USER user_name [TO 'file_name']
    | KILL SESSION 'session_id,serial#'
    | RESET STATISTIC
    | CHECKPOINT [GLOBAL | LOCAL]
    | RELOAD { HBA | PBL } CONFIG
    | REFRESH SYSDBA PRIVILEGE
    | ADD HBA ENTRY 'hba_entry'
    | DELETE HBA ENTRY 'hba_entry'
    | ADD LSNR_ADDR 'address'
    | DELETE LSNR_ADDR 'address'
    | DEBUG MODE parameter_name = parameter_value
    | STOP BUILD
    | REPAIR CATALOG }
```

终止会话的独立说明见 [ALTER SYSTEM KILL SESSION](alter_system_kill_session.md)。

## 语义

### SET parameter_name = parameter_value

修改系统参数。参数名必须是系统参数说明中列出的名称。参数取值范围和生效方式见系统参数说明。当前值、运行值和生效方式可以从 `DV_PARAMETERS` 读取。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE, EFFECTIVE FROM DV_PARAMETERS WHERE NAME = 'CBO';
```

### SCOPE

生效范围。

- `MEMORY`：只影响当前运行实例，重启后失效。只适用于动态参数。
- `PFILE`：只写入参数文件，下次启动后生效。动态参数和静态参数都可用。静态参数只能使用该范围。
- `BOTH`：同时写入参数文件和内存，并立即生效。只适用于动态参数。省略 `SCOPE` 时按 `BOTH` 处理。

### SET REPLICATION

`SET REPLICATION ON` 按连接串启动复制。`SET REPLICATION OFF` 停止复制。

### ARCHIVE_SET

修改归档相关参数，或启停归档复制。`GLOBAL` 和 `LOCAL` 指定作用范围。省略时按 `LOCAL` 处理。

### LOAD DICTIONARY FOR

把指定对象装入数据字典缓存。

### INIT DICTIONARY

初始化数据字典入口。该子句只在升级模式下可用。

### FLUSH BUFFER / FLUSH SQLPOOL

清空数据库缓冲区或 SQL 池缓冲区。

### RECYCLE SHAREDPOOL

回收共享池。指定 `FORCE` 时强制回收。

### DUMP

把数据文件页、控制文件、目录表或用户目录信息转储出来。指定 `TO 'file_name'` 时写入该文件。省略 `TO` 时写入实例跟踪目录。目标文件已存在时，转储失败。

```sql
ALTER SYSTEM DUMP CTRLFILE TO '/tmp/doc_ctrl_gap.trc';
ALTER SYSTEM DUMP DATAFILE 0 PAGE 1 TO '/tmp/doc_page_gap.trc';
ALTER SYSTEM DUMP CATALOG TABLE SYS_DUMMY TO '/tmp/doc_cat_gap.trc';
ALTER SYSTEM DUMP CATALOG USER SYS TO '/tmp/doc_user_gap.trc';
```

### KILL SESSION

终止指定会话。不能终止当前会话，也不能终止系统保留会话。

### RESET STATISTIC

清空动态统计信息。

### CHECKPOINT

对当前实例执行检查点，把已提交事务的修改写入磁盘。`GLOBAL` 和 `LOCAL` 指定检查点范围。省略时按 `LOCAL` 处理。

### RELOAD HBA CONFIG / RELOAD PBL CONFIG

在线加载客户端访问控制和弱口令配置。`pbl.conf` 不存在时，`RELOAD PBL CONFIG` 会失败。

### REFRESH SYSDBA PRIVILEGE

刷新 `SYSDBA` 权限。

### ADD / DELETE HBA ENTRY

增加或删除一条客户端访问控制规则。

### ADD / DELETE LSNR_ADDR

动态增加或删除监听地址。该操作立即生效。

### DEBUG MODE

设置调试参数。调试参数名和取值范围可以从 `DV_DEBUG_PARAMETERS` 读取。可用参数为 `_MRP_RES_LOGSIZE` 和 `_PAGE_PROTECT_CHECK`。`_MRP_RES_LOGSIZE` 取值范围为 0 到 32T。`_PAGE_PROTECT_CHECK` 取值范围为 0 到 3。

```sql
SELECT NAME, CURRENT_VALUE, RANGE FROM DV_DEBUG_PARAMETERS;
ALTER SYSTEM DEBUG MODE _PAGE_PROTECT_CHECK = 0;
ALTER SYSTEM DEBUG MODE _MRP_RES_LOGSIZE = 0;
```

### STOP BUILD

停止当前备库构建。

### REPAIR CATALOG

修复数据字典。该子句只在限制模式或升级模式下可用。

### 事务

`ALTER SYSTEM` 影响实例级状态，不作为普通业务事务的一部分回滚。

## 示例

### 切换日志文件

下面的语句切换当前日志文件：

```sql
ALTER SYSTEM SWITCH LOGFILE;
```

### 执行检查点

```sql
ALTER SYSTEM CHECKPOINT;
ALTER SYSTEM CHECKPOINT LOCAL;
ALTER SYSTEM CHECKPOINT GLOBAL;
```

### 修改系统参数

```sql
ALTER SYSTEM SET CBO = ON SCOPE = MEMORY;
ALTER SYSTEM SET CBO = ON SCOPE = BOTH;
ALTER SYSTEM SET CBO = ON SCOPE = PFILE;
```

`SCOPE = MEMORY` 只影响当前运行实例。`SCOPE = BOTH` 同时写入参数文件和内存。`SCOPE = PFILE` 只写入参数文件，下次启动后生效。

### 刷新缓冲

```sql
ALTER SYSTEM FLUSH BUFFER;
ALTER SYSTEM FLUSH SQLPOOL;
```

SQL 池中的语句标识和执行次数可以从 `DV_SQLS` 读取。

```sql
SELECT SQL_ID, EXECUTIONS FROM DV_SQLS WHERE ROWNUM <= 3;
```

### 重新加载访问控制配置

```sql
ALTER SYSTEM RELOAD HBA CONFIG;
SELECT TYPE, USER_NAME, ADDRESS FROM DV_HBA;
```

### 停止复制和备库构建

```sql
ALTER SYSTEM SET REPLICATION OFF;
ALTER SYSTEM ARCHIVE_SET REPLICATION OFF;
ALTER SYSTEM STOP BUILD;
```

`SET REPLICATION OFF` 停止复制。`ARCHIVE_SET REPLICATION OFF` 停止归档复制。`STOP BUILD` 停止当前备库构建。

### 修改归档目的地状态

```sql
ALTER SYSTEM ARCHIVE_SET ARCHIVE_DEST_STATE_2 = ENABLE SCOPE = MEMORY;
ALTER SYSTEM ARCHIVE_SET ARCHIVE_DEST_STATE_2 = ENABLE SCOPE = MEMORY LOCAL;
SELECT NAME, VALUE FROM DV_PARAMETERS WHERE NAME = 'ARCHIVE_DEST_STATE_2';
```

`ARCHIVE_SET` 修改归档相关参数。`LOCAL` 和 `GLOBAL` 指定作用范围。省略时按 `LOCAL` 处理。

### 回收共享池

```sql
ALTER SYSTEM RECYCLE SHAREDPOOL;
ALTER SYSTEM RECYCLE SHAREDPOOL FORCE;
```

### 转储控制文件和数据文件页

```sql
ALTER SYSTEM DUMP CTRLFILE TO '/tmp/doc_ctrl_gap.trc';
ALTER SYSTEM DUMP DATAFILE 0 PAGE 1 TO '/tmp/doc_page_gap.trc';
```

### 设置调试参数

```sql
SELECT NAME, CURRENT_VALUE, RANGE FROM DV_DEBUG_PARAMETERS;
ALTER SYSTEM DEBUG MODE _PAGE_PROTECT_CHECK = 0;
```

### 清空统计信息并刷新 SYSDBA 权限

```sql
ALTER SYSTEM RESET STATISTIC;
ALTER SYSTEM REFRESH SYSDBA PRIVILEGE;
ALTER SYSTEM LOAD DICTIONARY FOR SYS_DUMMY;
```

