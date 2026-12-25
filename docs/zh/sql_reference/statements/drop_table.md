# DROP TABLE

## 用途

使用 `DROP TABLE` 删除表及其数据。删除分区表时，全部分区和分区中的数据一并删除。

## 前提条件

删除自己的表需要相应权限。删除其他用户的表需要 `DROP ANY TABLE`。`SYS` 表只能由 `SYS` 删除。

## 语法

```
DROP [TEMPORARY] TABLE [IF EXISTS] [schema_name.]table_name
  [CASCADE CONSTRAINTS]
  [PURGE]
```

## 语义

### TEMPORARY

删除临时表。省略时，按普通表删除。

### IF EXISTS

表不存在时不报错。省略时，表不存在会报错。

### schema_name.table_name

指定要删除的表。省略 `schema_name` 时，删除当前用户模式中的表。分区表与普通表使用同一删除语法。只删除某个分区时，使用 [ALTER TABLE](alter_table.md) 的 `DROP PARTITION` 子句。

删除表后，依赖该表的视图会失效。表上的索引、触发器和约束一并删除。

### CASCADE CONSTRAINTS

同时删除其他表上引用该表的外键。省略时，如果仍有外键引用该表，删除失败。

### PURGE

不放入回收站，立即删除。开启回收站后，普通用户删除的表可进入回收站并闪回恢复。`SYS` 删除的表不会进入回收站。回收站操作见 [PURGE](purge.md) 和 [FLASHBACK TABLE](flashback_table.md)。

### 事务

`DROP TABLE` 属于 DDL，成功后隐式提交当前事务，不能回滚。数据库重启回滚期间不能删除表。

## 示例

### 删除表

```sql
CREATE TABLE drop_demo (id INT);
DROP TABLE drop_demo;
```

### 级联删除外键后删除父表

```sql
CREATE TABLE drop_fk_p (id INT PRIMARY KEY);
CREATE TABLE drop_fk_c (id INT REFERENCES drop_fk_p(id));
DROP TABLE drop_fk_p CASCADE CONSTRAINTS;
DROP TABLE drop_fk_c;
```

### 表不存在时不报错

```sql
DROP TABLE IF EXISTS drop_missing;
```

`IF EXISTS` 在表不存在时不报错。省略时，表不存在会报错。

## 使用限制

- 仍有外键引用该表时，省略 `CASCADE CONSTRAINTS` 会删除失败。
- 删除表后，依赖该表的视图会失效。
- `DROP TABLE` 成功后不能回滚。

### 先删除子表再删除父表

```sql
CREATE TABLE drop_pq (id INT PRIMARY KEY);
CREATE TABLE drop_cq (id INT REFERENCES drop_pq(id));
DROP TABLE drop_cq;
DROP TABLE drop_pq;
```

### 删除临时表

删除全局临时表时，可以写出 `TEMPORARY`。

```sql
CREATE GLOBAL TEMPORARY TABLE drop_gtt (id INT) ON COMMIT PRESERVE ROWS;
DROP TEMPORARY TABLE drop_gtt;
```

省略 `TEMPORARY` 时，按普通表删除语法处理。临时表删除后，当前会话中的临时数据一并消失。

### 立即删除且不进入回收站

```sql
CREATE TABLE drop_purge (id INT);
DROP TABLE drop_purge PURGE;
```

`PURGE` 不把表放入回收站，立即删除。需要保留闪回恢复可能时，不要写出 `PURGE`。回收站开关可以从 `DV_PARAMETERS` 读取。回收站中的对象名和原名可以从 `SYS_RECYCLEBIN` 读取。

```sql
SELECT NAME, VALUE FROM DV_PARAMETERS WHERE NAME = 'RECYCLEBIN';
SELECT NAME, ORG_NAME FROM SYS_RECYCLEBIN;
```

### 删除表会删除表中数据

`DROP TABLE` 删除表定义和表中数据。删除后，依赖该表的视图可能失效。需要保留表定义并清空数据时，使用 [TRUNCATE TABLE](truncate_table.md)。

### 删除后可以重新创建同名表

```sql
CREATE TABLE drop_re7 (id INT);
DROP TABLE drop_re7;
CREATE TABLE drop_re7 (id INT);
DROP TABLE drop_re7;
```

### 删除表后同名表可以重新创建

```sql
CREATE TABLE drop_ok8 (id INT);
INSERT INTO drop_ok8 VALUES (1);
DROP TABLE drop_ok8;
```
