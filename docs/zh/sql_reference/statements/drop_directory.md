# DROP DIRECTORY

## 用途

`DROP DIRECTORY` 删除目录对象，不删除操作系统目录本身。

删除目录对象后，依赖该目录对象的外部表不能再通过该目录读取文件。需要继续读取这些文件时，应先改写外部表定义。

## 前提条件

- 删除目录对象需要相应权限。
- 目录对象必须已经存在。

## 语法

```
DROP DIRECTORY directory_name
```

## 语义

### directory_name

要删除的目录对象名。目录对象不存在时报错。

删除目录对象不会删除操作系统目录。仍被外部表引用的目录对象删除后，这些外部表不能再通过该目录读取文件。

### 事务

`DROP DIRECTORY` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除目录对象

下面的语句创建目录对象后删除该对象。执行前需保证路径已存在，属主为数据库安装用户，权限为 700：

```sql
CREATE DIRECTORY dir_drop AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_drop;
```

### 删除后重新创建

删除目录对象不会删除操作系统目录。需要再次使用同一路径时，可以重新创建目录对象：

```sql
CREATE DIRECTORY dir_drop AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_drop;
CREATE DIRECTORY dir_drop AS '/tmp/dir_demo_ograc2';
DROP DIRECTORY dir_drop;
```

## 使用限制

- 目录对象必须已经存在。目录对象不存在会报错。
- 删除目录对象不会删除操作系统目录。
- 仍被外部表引用的目录对象删除后，依赖该目录的外部表会失效。

### 删除后再次创建同名目录对象

```sql
CREATE DIRECTORY dir_dropq AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_dropq;
CREATE DIRECTORY dir_dropq AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_dropq;
```

删除目录对象后，操作系统目录仍然保留。需要再次使用同一路径时，重新创建目录对象即可。

### 删除后操作系统目录仍然保留

```sql
CREATE DIRECTORY dir_keep AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_keep;
```

删除目录对象后，`/tmp/dir_demo_ograc` 仍然保留。需要再次使用同一路径时，重新创建目录对象即可。

### 删除目录对象后路径仍可再次映射

```sql
CREATE DIRECTORY dir_again AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_again;
CREATE DIRECTORY dir_again AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_again;
```

### 删除目录对象不会删除操作系统目录

```sql
CREATE DIRECTORY dir_gone4 AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_gone4;
```

### 删除后可以再次创建同名目录对象

```sql
CREATE DIRECTORY dir_gone4b AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_gone4b;
CREATE DIRECTORY dir_gone4b AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_gone4b;
```

### 删除目录对象保留操作系统目录

删除目录对象不会删除操作系统目录。需要再次映射同一路径时，重新创建目录对象。

### 删除后原路径仍可再次映射

```sql
CREATE DIRECTORY dir_n7 AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_n7;
CREATE DIRECTORY dir_n7 AS '/tmp/dir_demo_ograc';
DROP DIRECTORY dir_n7;
```

删除目录对象不会删除操作系统目录中的文件。
