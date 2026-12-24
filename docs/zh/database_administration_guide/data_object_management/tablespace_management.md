# 表空间管理

表空间（`TABLESPACE`）是数据库中用于管理物理存储空间的逻辑容器。它是数据库对象与磁盘文件之间的桥梁。`oGRAC` 的表空间由一个或者多个数据文件组成，一个数据文件专属于一个表空间，从数据库的存储逻辑上看，数据库中所有的数据对象都存在表空间中，从物理存储上看，其均存储在对应的数据文件上。数据库中可以存在多个表空间，表空间满足创建、删除、扩容等基本功能需求，一个表空间也专属于一个数据库。

## 表空间类型

- `SYSTEM`表空间：存放数据库的元数据，不支持自动扩展，不建议在`SYSTEM`表空间存储用户数据，如果`SYSTEM`表空间已满，需要扩展表空间以满足需求。
- `TEMP`表空间：数据库自动维护。主要用于执行产生大量临时数据的`SQL`语句时，使用该表空间分配临时段进行换入换出，比如创建索引、无法在内存中完成的排序操作、`SQL`语句的中间结果集等。
- `UNDO`表空间：存放`Undo`数据。执行增删改等`DML`操作时，将执行前的旧数据写入`UNDO`表空间，主要用于`MVCC`的可见性判断、事务回滚、一致性读等操作。
- `USERS`表空间：默认的用户表空间，如果创建某新用户后没有明确指定表空间，新用户的所有信息将存放在`USERS`表空间中。
- `SYSAUX`表空间：数据库创建时自动新建，主要存储`WSR`表、`CBO`统计信息表的相关数据。
- `TEMP2`：存放`NOLOGGING`表的数据
- `TEMP2_UNDO`：存放`NOLOGGING`表的Undo数据

## 表空间操作

### 表空间创建

使用 `CREATE TABLESPACE` 创建表空间。以下语法适用于固定区大小的普通表空间。

```sql
CREATE TABLESPACE TABLESPACE_NAME [EXTENTS PAGE_NUM]
    DATAFILE 'DATA_FILE_NAME' SIZE FILE_SIZE [AUTOEXTEND ON NEXT EXTEND_SIZE];
```

- `EXTENTS` 指定每个区包含的页数，取值为 8 到 8192 之间的 2 的整数次幂。省略时，使用创建表空间时的 [DEFAULT_EXTENTS](parameter_description.md#default_extents) 值。该参数的引擎默认值为 8，安装默认值为 128。可查询 `ADM_TABLESPACES.EXTENT_PAGES` 确认实际页数。较大的区可以减少频繁分配空间的开销，但小表可能浪费更多空间。
- `DATAFILE` 指定数据文件路径，`SIZE` 指定初始大小。创建表空间和后续添加数据文件时，均需根据部署方式选择路径。
    - 单节点使用本地文件系统时，可指定文件名，例如 `'OGRACSPACE1'`。
    - 多节点集群必须使用所有节点都能访问的共享存储。使用 DSS 时，先用 `SHOW PARAMETER SHARED_PATH` 确认安装时配置的共享卷组，再按 `'+卷组名/文件名'` 指定路径。指向本地文件系统的路径会报错 `OG-00130`。
- `AUTOEXTEND ON NEXT EXTEND_SIZE` 开启自动扩展，并指定每次扩展的大小。

以下示例假设 DSS 卷组为 `+vg1`。请将创建和添加数据文件语句中的 `+vg1` 替换为实际卷组名。表空间 `OGRACSPACE` 的每个区包含 16 页，首个数据文件的初始大小为 128 MB，每次自动扩展 64 MB。

```sql
CREATE TABLESPACE OGRACSPACE EXTENTS 16
    DATAFILE '+vg1/OGRACSPACE1' SIZE 128M AUTOEXTEND ON NEXT 64M;
-- 在该表空间上创建表结构并插入数据
CREATE TABLE DEPT(f1 INT, f2 INT, f3 INT) TABLESPACE OGRACSPACE;
INSERT INTO DEPT VALUES(1, 2, 3),(2, 3, 4),(null, 4, 5);
COMMIT;
```

### 表空间信息查看

DBA可通过`ADM_TABLESPACES`以及`ADM_SEGMENTS`查看表空间的相关信息，示例如下：

```sql
SQL> SELECT PAGE_SIZE, EXTENT_PAGES, DATAFILE_COUNT, TOTAL_SIZE, USED_SIZE FROM ADM_TABLESPACES WHERE TABLESPACE_NAME = 'OGRACSPACE';
PAGE_SIZE            EXTENT_PAGES DATAFILE_COUNT TOTAL_SIZE           USED_SIZE           
-------------------- ------------ -------------- -------------------- --------------------
8192                 16           1              134217728            147456              
                                               
SQL> SELECT SEGMENT_NAME, SEGMENT_TYPE, PAGES, EXTENTS FROM ADM_SEGMENTS WHERE TABLESPACE_NAME = 'OGRACSPACE';
SEGMENT_NAME                                                     SEGMENT_TYPE PAGES                EXTENTS             
---------------------------------------------------------------- ------------ -------------------- --------------------
DEPT                                                             TABLE        16                   1                   
```

### 表空间修改

使用 [`ALTER TABLESPACE`](../../sql_reference/statements/alter_tablespace.md) 重命名表空间、添加数据文件或调整自动扩展设置。当前版本不支持使用 `ALTER TABLESPACE ... DROP DATAFILE` 删除单个数据文件。

以下示例将 `OGRACSPACE` 重命名为 `OGRACSPACENEW`，再添加一个 128 MB 的数据文件。重命名后的所有操作都使用新名称。

```sql
ALTER TABLESPACE OGRACSPACE RENAME TO OGRACSPACENEW;
ALTER TABLESPACE OGRACSPACENEW ADD DATAFILE '+vg1/OGRACSPACE2' SIZE 128M;
-- 关闭自动扩展
ALTER TABLESPACE OGRACSPACENEW AUTOEXTEND OFF;
-- 重新开启自动扩展，每次扩展 64 MB
ALTER TABLESPACE OGRACSPACENEW AUTOEXTEND ON NEXT 64M;
```

#### 收缩表空间

先执行 `SHOW PARAMETER ENABLE_HWN_CHANGE` 检查运行值。该参数为只读参数，默认为 `FALSE`，不能通过 `ALTER SYSTEM SET` 修改。如需收缩表空间，请在安装时或实例启动前将其配置为 `TRUE`，并在实例启动后确认运行值。运行值为 `FALSE` 时，执行 `SHRINK SPACE` 会报错 `OG-01110`。

仅当运行值为 `TRUE` 时，才执行以下示例。假设上述两个 128 MB 的数据文件尚未扩展，表空间总大小为 256 MB。`KEEP 200M` 指定收缩后希望保留的总大小，实际可回收空间取决于各文件高水位线以上的连续空闲空间。

```sql
ALTER TABLESPACE OGRACSPACENEW SHRINK SPACE KEEP 200M;
```

### 表空间删除

 用户可使用 `DROP TABLESPACE` 命令删除手动创建的表空间，不能删除`SYSTEM`、`TEMP`、`UNDO`、`USERS`、`SYSAUX`表空间。

删除表空间前应查看表空间的使用情况，清空表空间的数据，最后再执行 `DROP TABLESPACE` 操作。

```sql
SELECT * FROM ADM_TABLESPACES WHERE TABLESPACE_NAME = 'OGRACSPACENEW';
SELECT * FROM ADM_SEGMENTS WHERE TABLESPACE_NAME = 'OGRACSPACENEW';
```

```sql
-- 删除表
DROP TABLE TABLE_NAME;
-- 清空表空间
PURGE TABLESPACE TABLESPACE_NAME;
-- 删除表空间
DROP TABLESPACE TABLESPACE_NAME;
```
