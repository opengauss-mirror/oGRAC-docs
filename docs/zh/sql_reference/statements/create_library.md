# CREATE LIBRARY

## 用途

`CREATE LIBRARY` 注册外部共享库，供 C 语言函数使用。

## 前提条件

创建库对象需要相应权限。共享库路径必须对数据库进程可读，并且文件必须已经存在。

## 语法

```
CREATE [OR REPLACE] LIBRARY library_name { AS | IS } 'path'
```

## 语义

### OR REPLACE

同名库对象已存在时替换。省略时，库对象已存在会报错。

### library_name

库对象名。可以写成 `schema.library_name`。省略模式时，使用当前用户模式。

### AS | IS

二者等价，引出共享库路径。

### path

共享库路径，必须用单引号括起。文件不存在时创建失败。

创建外部 C 函数时，需要先注册对应库对象。见 [CREATE FUNCTION](create_function.md)。

## 示例

### 注册并删除外部库

下面的语句注册一个对数据库进程可读的共享库，再删除该库对象。路径需换成实际存在的共享库文件：

```sql
CREATE LIBRARY lib_demo AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_demo;
```

### 使用 IS 注册并替换路径

`AS` 和 `IS` 等价。同名库对象已存在时，可以使用 `OR REPLACE` 替换路径：

```sql
CREATE LIBRARY lib_demo IS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
CREATE OR REPLACE LIBRARY lib_demo AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_demo;
```

## 使用限制

- 共享库路径必须对数据库进程可读。
- 文件必须已经存在。
- `AS` 和 `IS` 等价。
- 创建外部 C 函数前，需要先注册对应库对象。

### 注册后再次替换同一路径

```sql
CREATE LIBRARY lib_q AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
CREATE OR REPLACE LIBRARY lib_q IS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_q;
```

库对象只登记共享库路径。注册成功后，外部 C 函数才能引用该库。共享库文件本身不会因为创建库对象而被复制。

### 路径不存在时创建失败

共享库文件必须已经存在。下面给出失败写法，文档示例不执行该语句：

```sql
-- CREATE LIBRARY lib_missing AS '/tmp/not_exists_lib.so';
```

路径对数据库进程不可读，或文件不存在时，创建失败。

### 注册后确认库对象可删除

```sql
CREATE LIBRARY lib_ok AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_ok;
```

### 创建库对象前确认路径

库对象把数据库对象映射到外部库文件。路径必须对数据库进程可读。

```sql
CREATE LIBRARY lib_ok4 AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_ok4;
```

### 库对象登记共享库路径

`CREATE LIBRARY` 登记外部共享库路径。共享库文件必须已经存在，并且对数据库进程可读。

### 注册后可以再次替换同一路径

```sql
CREATE LIBRARY lib_rp7 AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
CREATE OR REPLACE LIBRARY lib_rp7 AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_rp7;
```

### 库对象路径必须指向已有共享库

```sql
CREATE LIBRARY lib_ok8 AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
DROP LIBRARY lib_ok8;
```

### 查询库对象

库对象名、对象类型和状态可以从 `MY_OBJECTS` 读取。库对象的 `OBJECT_TYPE` 为 `LIBRARY`。

```sql
CREATE LIBRARY lib_dict AS '/data/ograc_install/ograc/ograc/server/lib/libograc.so';
SELECT OBJECT_NAME, OBJECT_TYPE, STATUS FROM MY_OBJECTS WHERE OBJECT_NAME = 'LIB_DICT';
DROP LIBRARY lib_dict;
```
