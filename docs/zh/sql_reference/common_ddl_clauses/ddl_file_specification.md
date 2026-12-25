# 文件说明子句

文件说明子句指定数据文件或日志文件的路径、大小和扩展属性。

## 语法

```
datafile_spec ::=
  'file_name' SIZE size_clause
    [AUTOEXTEND { OFF | ON [NEXT size_clause] [MAXSIZE { size_clause | UNLIMITED }] }]

logfile_spec ::=
  'file_name' SIZE size_clause
    [BLOCKSIZE { 512 | 4096 }]
    [INSTANCE instance_id]
```

## 用途

可以在下列语句中使用文件说明子句：

- [CREATE DATABASE](../statements/create_database.md)：指定控制文件以外的数据文件和日志文件。
- [CREATE TABLESPACE](../statements/create_tablespace.md)、[ALTER TABLESPACE](../statements/alter_tablespace.md)：指定或增加数据文件。
- [ALTER DATABASE](../statements/alter_database.md)：增加日志文件，或修改已有数据文件。
- [CREATE CTRLFILE](../statements/create_ctrlfile.md)：登记重建控制文件时使用的日志文件和数据文件。

## 语义

### file_name

文件路径。可以是绝对路径或相对路径。相对路径保存在数据目录中。不能把数据文件放到日志目录。路径中不要使用 `../` 这类相对跳转。集群模式下，数据文件必须放在共享存储上，例如 `+vg1/ts_file.dat`。

### SIZE

文件初始大小。用户数据文件最小为 1M。单个数据文件大小上限与 `PAGE_SIZE` 有关。撤销表空间的上限为 `4 * 1024 * 1024 * PAGE_SIZE`，其他表空间的上限为 `1024 * 1024 * 1024 * PAGE_SIZE`。日志文件大小需满足最小值要求。

`size_clause` 见 [大小子句](ddl_size_clause.md)。

### AUTOEXTEND

控制数据文件是否自动扩展。日志文件不使用该子句。

- `OFF`：关闭自动扩展。省略时默认关闭。
- `ON`：打开自动扩展。
- `NEXT`：每次扩展的大小。打开自动扩展但省略 `NEXT` 时，默认 16M。
- `MAXSIZE`：自动扩展上限。`UNLIMITED` 表示不设用户指定上限，但仍受数据文件最大大小限制。

同时指定 `MAXSIZE` 和 `SIZE` 时，`MAXSIZE` 不能小于 `SIZE`。同时指定 `MAXSIZE` 和 `NEXT` 时，`MAXSIZE` 不能小于 `NEXT`。

### BLOCKSIZE

日志文件块大小，只能是 `512` 或 `4096`。省略时默认 `512`。

### INSTANCE

日志文件所属实例号。省略时使用当前实例。指定值必须等于当前实例号。

### REUSE

数据文件说明中可以写出 `REUSE`。写出后，数据文件仍按普通方式创建，不会因此复用已有文件内容。

## 示例

### 创建带自动扩展的数据文件

```sql
CREATE TABLESPACE ts_file DATAFILE '+vg1/ts_file.dat' SIZE 16M
  AUTOEXTEND ON NEXT 8M MAXSIZE 64M;
DROP TABLESPACE ts_file INCLUDING CONTENTS AND DATAFILES;
```

### 增加日志文件写法

下列语句用于实例管理，文档示例不在业务会话中执行。

```sql
-- ALTER DATABASE ADD LOGFILE ('redo_add.log' SIZE 64M BLOCKSIZE 512);
```

### 创建后删除表空间

```sql
CREATE TABLESPACE ts_file2 DATAFILE '+vg1/ts_file2.dat' SIZE 8M
  AUTOEXTEND ON NEXT 4M MAXSIZE 32M;
DROP TABLESPACE ts_file2 INCLUDING CONTENTS AND DATAFILES;
```

### 使用限制

- 集群模式下，数据文件必须放在共享存储上，例如 `+vg1/ts_file.dat`。
- 用户数据文件最小为 1M。
- 同时指定 `MAXSIZE` 和 `SIZE` 时，`MAXSIZE` 不能小于 `SIZE`。
- 日志文件块大小只能是 `512` 或 `4096`。
