# DROP LIBRARY

## 用途

`DROP LIBRARY` 删除已注册的外部库。

删除库对象不会删除操作系统中的共享库文件。仍被外部函数引用的库对象删除后，这些函数不能再调用。

## 前提条件

- 删除库对象需要相应权限。
- 库对象必须已经存在。

## 语法

```
DROP LIBRARY [IF EXISTS] library_name
```

## 语义

### IF EXISTS

库对象不存在时不报错。省略时，库对象不存在会报错。

### library_name

要删除的库对象名。省略 `IF EXISTS` 时，库对象不存在会报错。

删除库对象不会删除操作系统中的共享库文件。仍被外部函数引用的库对象删除后，这些函数不能再调用。创建库对象见 [CREATE LIBRARY](create_library.md)。

### 事务

`DROP LIBRARY` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除库对象

下面的语句注册库对象后删除该对象。删除库对象不会删除共享库文件：

```sql
CREATE LIBRARY lib_demo AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_demo;
```

### 删除后重新注册

删除库对象后，仍可以用同一共享库文件重新注册：

```sql
CREATE LIBRARY lib_demo AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_demo;
CREATE LIBRARY lib_demo IS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_demo;
```

### 库对象不存在时不报错

```sql
DROP LIBRARY IF EXISTS lib_missing;
```

## 使用限制

- 库对象必须已经存在。
- 删除库对象不会删除操作系统上的共享库文件。
- 仍被外部函数引用的库对象删除后，依赖该库的函数会失效。

### 删除后再次注册同名库对象

```sql
CREATE LIBRARY lib_dropq AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_dropq;
CREATE LIBRARY lib_dropq AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_dropq;
```

删除库对象后，共享库文件仍然保留。需要再次注册时，使用同一路径重新创建库对象。

### 删除后共享库文件仍然保留

```sql
CREATE LIBRARY lib_keep AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_keep;
```

删除库对象只去掉数据库中的登记信息。操作系统中的共享库文件不会被删除。

### 删除库对象后仍可再次注册

```sql
CREATE LIBRARY lib_again AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_again;
CREATE LIBRARY lib_again AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_again;
```

### 删除库对象只去掉登记信息

```sql
CREATE LIBRARY lib_gone4 AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_gone4;
```

删除后，操作系统中的共享库文件仍然保留。需要再次注册时，使用同一路径重新创建库对象。仍被外部函数引用的库对象删除后，这些函数不能再调用。

库对象名必须已经存在。省略库对象名时，语句失败。

### 删除库对象保留共享库文件

删除库对象不会删除操作系统中的共享库文件。仍被外部函数引用时，这些函数不能再调用。

### 删除后可以再次注册同一路径

```sql
CREATE LIBRARY lib_re7 AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_re7;
CREATE LIBRARY lib_re7 AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_re7;
```

### 删除库对象后原路径仍可再次注册

```sql
CREATE LIBRARY lib_ok8b AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_ok8b;
```
