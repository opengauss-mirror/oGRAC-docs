# Tablespace Management

<!-- md-trans-meta sourceCommit=unknown translatedAt=2026-08-14T11:01:00.336Z pushedAt=2026-08-20T08:31:57.557Z -->

A tablespace (`TABLESPACE`) is a logical container used in a database to manage physical storage space. It serves as the bridge between database objects and disk files. A tablespace in `oGRAC` consists of one or more data files, and a data file belongs exclusively to one tablespace. From the perspective of database storage logic, all data objects in the database reside in tablespaces; from the perspective of physical storage, they are all stored in the corresponding data files. A database can contain multiple tablespaces, and tablespaces support basic functions such as creation, deletion, and capacity extension. A tablespace also belongs exclusively to one database.

## Tablespace Types

- `SYSTEM` tablespace: Stores database metadata. It does not support automatic extension. Storing user data in the `SYSTEM` tablespace is not recommended. If the `SYSTEM` tablespace is full, you need to extend the tablespace to meet requirements.

- `TEMP` tablespace: Automatically maintained by the database. It is mainly used to allocate temporary segments for swapping in and out when executing `SQL` statements that generate a large amount of temporary data, such as creating indexes, sort operations that cannot be completed in memory, and intermediate result sets of `SQL` statements.

- `UNDO` tablespace: Stores `Undo` data. When executing `DML` operations such as insert, update, and delete, the old data before execution is written to the `UNDO` tablespace. It is mainly used for `MVCC` visibility determination, transaction rollback, consistent read, and other operations.

- `USERS` tablespace: The default user tablespace. If no tablespace is explicitly specified when creating a new user, all information of the new user will be stored in the `USERS` tablespace.

- `SYSAUX` tablespace: automatically created when the database is created, mainly storing data related to `WSR` tables and `CBO` statistics tables.

- `TEMP2`: stores data of `NOLOGGING` tables.

- `TEMP2_UNDO`: stores Undo data of `NOLOGGING` tables.

## Tablespace Operations

### Creating a Tablespace

Use `CREATE TABLESPACE` to create a tablespace. The following syntax applies to a regular tablespace with fixed-size extents.

```sql
CREATE TABLESPACE TABLESPACE_NAME [EXTENTS PAGE_NUM]
    DATAFILE 'DATA_FILE_NAME' SIZE FILE_SIZE [AUTOEXTEND ON NEXT EXTEND_SIZE];
```

- `EXTENTS` specifies the number of pages per extent. Use a power of two from 8 to 8192. If omitted, the database uses the value of [DEFAULT_EXTENTS](parameter_description.md#default_extents) at creation time. The engine default is 8 pages. The installer sets it to 128 pages by default. Check `ADM_TABLESPACES.EXTENT_PAGES` for the actual value. Larger extents reduce allocation overhead but can waste space for small tables.
- `DATAFILE` specifies the file path and `SIZE` specifies the initial file size. Choose paths according to the deployment when creating a tablespace or adding files.
    - On a single node with a local file system, you can specify a file name such as `'OGRACSPACE1'`.
    - In a multi-node cluster, use shared storage accessible to all nodes. For DSS, run `SHOW PARAMETER SHARED_PATH` to check the volume group configured during installation. Specify the path as `'+volume_group/file_name'`. A path on a local file system returns `OG-00130`.
- `AUTOEXTEND ON NEXT EXTEND_SIZE` enables automatic extension and specifies the increment.

The examples use the DSS volume group `+vg1`. Replace `+vg1` with your volume group in both the `CREATE TABLESPACE` and `ADD DATAFILE` statements. Each extent in `OGRACSPACE` contains 16 pages. The first data file starts at 128 MB and grows in 64 MB increments.

```sql
CREATE TABLESPACE OGRACSPACE EXTENTS 16
    DATAFILE '+vg1/OGRACSPACE1' SIZE 128M AUTOEXTEND ON NEXT 64M;
-- Create a table structure on the tablespace and insert data
CREATE TABLE DEPT(f1 INT, f2 INT, f3 INT) TABLESPACE OGRACSPACE;
INSERT INTO DEPT VALUES(1, 2, 3),(2, 3, 4),(null, 4, 5);
COMMIT;
```

### Viewing Tablespace Information

DBA can view tablespace-related information through `ADM_TABLESPACES` and `ADM_SEGMENTS`. Examples are as follows:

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

### Modifying a Tablespace

Use [`ALTER TABLESPACE`](../../sql_reference/alter_tablespace.md) to rename a tablespace, add a data file, or change automatic extension settings. The current version does not support removing an individual data file with `ALTER TABLESPACE ... DROP DATAFILE`.

The following example renames `OGRACSPACE` to `OGRACSPACENEW` and adds a 128 MB data file. All subsequent statements use the new name.

```sql
ALTER TABLESPACE OGRACSPACE RENAME TO OGRACSPACENEW;
ALTER TABLESPACE OGRACSPACENEW ADD DATAFILE '+vg1/OGRACSPACE2' SIZE 128M;
-- Disable automatic extension.
ALTER TABLESPACE OGRACSPACENEW AUTOEXTEND OFF;
-- Re-enable automatic extension in 64 MB increments.
ALTER TABLESPACE OGRACSPACENEW AUTOEXTEND ON NEXT 64M;
```

#### Shrinking a Tablespace

Run `SHOW PARAMETER ENABLE_HWN_CHANGE` to check the runtime value. This read-only parameter defaults to `FALSE`. You cannot change it with `ALTER SYSTEM SET`. Set it to `TRUE` during installation or in the instance configuration before startup. The setting takes effect at startup. If the runtime value is `FALSE`, `SHRINK SPACE` returns `OG-01110`.

Run the following example only if the runtime value is `TRUE`. Assuming neither of the two 128 MB files has grown, the tablespace totals 256 MB. `KEEP 200M` specifies the target total size after shrinking. The amount of space that can be reclaimed depends on the contiguous free space above each file’s high water mark.

```sql
ALTER TABLESPACE OGRACSPACENEW SHRINK SPACE KEEP 200M;
```

### Deleting a Tablespace

Users can use the `DROP TABLESPACE` command to delete a manually created tablespace. The `SYSTEM`, `TEMP`, `UNDO`, `USERS`, and `SYSAUX` tablespaces cannot be deleted.

Before deleting a tablespace, check its usage, clear the data in the tablespace, and finally execute the `DROP TABLESPACE` operation.

```sql
SELECT * FROM ADM_TABLESPACES WHERE TABLESPACE_NAME = 'OGRACSPACENEW';
SELECT * FROM ADM_SEGMENTS WHERE TABLESPACE_NAME = 'OGRACSPACENEW';
```

```sql
-- Delete the table
DROP TABLE TABLE_NAME;
-- Purge the tablespace
PURGE TABLESPACE TABLESPACE_NAME;
-- Delete the tablespace
DROP TABLESPACE TABLESPACE_NAME;
```
