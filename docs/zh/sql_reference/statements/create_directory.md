# CREATE DIRECTORY

## 用途

`CREATE DIRECTORY` 创建目录对象，把数据库对象映射到操作系统目录，供外部表等功能使用。

## 前提条件

- 创建目录对象需要相应权限。只有具备目录管理权限的用户才能创建。
- 目录必须事先在数据库节点上存在。
- 目录及其父目录的属主和属组需与数据库安装用户一致，权限为 700。

## 语法

```
CREATE [OR REPLACE] DIRECTORY directory_name AS 'directory_path'
```

## 语义

### OR REPLACE

同名目录对象已存在时替换路径。省略时，目录对象已存在会报错。

### directory_name

目录对象名，最大长度 63。未加引号的名称按大写保存。

### directory_path

操作系统路径，必须用单引号括起，最大长度 187。路径是数据库程序所在机器上的路径。支持绝对路径和相对路径。相对路径的起点是程序工作目录。

路径不存在，或属主、权限不满足时，创建失败。

### 节点范围

目录对象只在创建节点有效。其他节点不能通过该目录对象访问外部表。普通用户创建的目录对象归属受限。

### 删除

删除目录对象使用 [DROP DIRECTORY](drop_directory.md)。删除目录对象不会删除操作系统目录。

其他用户读取该目录中的文件前，需要被授予 `READ ON DIRECTORY`。见 [GRANT](grant.md)。

## 示例

### 创建并删除目录对象

下面的语句创建目录对象后删除该对象。执行前需保证路径已存在，属主为数据库安装用户，权限为 700：

```sql
CREATE DIRECTORY dir_demo AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_demo;
```

### 替换目录路径

同名目录对象已存在时，可以用 `OR REPLACE` 改到另一个已存在的目录。下面的语句先映射到 `/tmp/dir_demo_ograc`，再替换到 `/tmp/dir_demo_ograc2`：

```sql
CREATE DIRECTORY dir_demo AS '/tmp/dir_demo_ograc';
CREATE OR REPLACE DIRECTORY dir_demo AS '/tmp/dir_demo_ograc2';
DROP DIRECTORY dir_demo;
```

## 使用限制

- 目录必须事先在数据库节点上存在。
- 目录及其父目录的属主和属组需与数据库安装用户一致，权限为 700。
- 删除目录对象不会删除操作系统目录。
- 目录对象只在创建节点有效。

### 创建后确认目录对象可删除

```sql
CREATE DIRECTORY dir_q AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_q;
```

目录对象只保存路径映射。创建成功后，外部表才能通过该目录读取文件。路径权限不满足时，创建失败。目录名和路径可以从 `DB_DIRECTORIES` 读取。

```sql
CREATE DIRECTORY dir_q AS '/tmp/dir_demo_ograc';
SELECT DIRECTORY_NAME, DIRECTORY_PATH FROM DB_DIRECTORIES WHERE DIRECTORY_NAME = 'DIR_Q';
DROP DIRECTORY dir_q;
```

### 创建后再次确认目录对象可删除

```sql
CREATE DIRECTORY dir_ok AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_ok;
```

目录对象只保存路径映射。路径权限不满足时，创建失败。

### 目录对象只保存路径映射

创建目录对象不会创建操作系统目录。路径必须事先存在，并且属主和权限满足要求。

```sql
CREATE DIRECTORY dir_map4 AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_map4;
```

### 再次映射同一路径

删除目录对象后，可以用同一路径重新创建目录对象。

```sql
CREATE DIRECTORY dir_map4b AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_map4b;
CREATE DIRECTORY dir_map4b AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_map4b;
```

### 目录对象映射操作系统路径

目录对象只保存路径映射。路径必须事先存在，并且属主和权限满足要求。

### 替换目录路径后再删除

```sql
CREATE DIRECTORY dir_rp7 AS '/tmp/dir_demo_ograc';
CREATE OR REPLACE DIRECTORY dir_rp7 AS '/tmp/dir_demo_ograc2';
DROP DIRECTORY dir_rp7;
```

### 创建目录对象后删除

```sql
CREATE DIRECTORY dir_ok8b AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_ok8b;
```

### 授予目录读取权限

```sql
CREATE DIRECTORY dir_rd AS '/data/tmp/dir_grant_ograc';
CREATE USER dir_rd_u IDENTIFIED BY DirRead_123;
GRANT READ ON DIRECTORY dir_rd TO dir_rd_u;
REVOKE READ ON DIRECTORY dir_rd FROM dir_rd_u;
DROP USER dir_rd_u CASCADE;
DROP DIRECTORY dir_rd;
```
