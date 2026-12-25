# DROP SEQUENCE

## 用途

`DROP SEQUENCE` 删除序列。删除后，不能再引用该序列的 `NEXTVAL` 和 `CURRVAL`。

已经用该序列生成并写入表中的值不会被改回。需要继续生成同类编号时，应重新创建序列。

## 前提条件

- 删除自己的序列需要相应权限。
- 删除其他用户的序列需要更高权限。
- 序列必须已经存在，除非指定 `IF EXISTS`。

## 语法

```
DROP SEQUENCE [IF EXISTS] [schema.]sequence_name
```

## 语义

### IF EXISTS

序列不存在时不报错。省略时，序列不存在会报错。

### schema.sequence_name

要删除的序列。省略 `schema` 时，删除当前用户模式中的序列。

删除序列不会修改已经写入表中的序列值。依赖该序列默认值的列需要另行检查。删除后，引用该序列的语句会失败。

### 事务

`DROP SEQUENCE` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除序列

下面的语句创建序列后删除该序列：

```sql
CREATE SEQUENCE seq_drop START WITH 1;
DROP SEQUENCE seq_drop;
```

### 序列不存在时不报错

```sql
DROP SEQUENCE IF EXISTS seq_missing;
```

### 删除序列后已写入的值仍保留

```sql
CREATE SEQUENCE seq_keep START WITH 1;
CREATE TABLE seq_keep_t (id INT);
INSERT INTO seq_keep_t VALUES (seq_keep.NEXTVAL);
SELECT id FROM seq_keep_t;
DROP SEQUENCE seq_keep;
SELECT id FROM seq_keep_t;
DROP TABLE seq_keep_t;
```

## 使用限制

- 序列必须已经存在。
- 删除序列不会改写已经写入表中的序列值。
- 删除后，再次调用该序列的 `NEXTVAL` 或 `CURRVAL` 会失败。

### 删除后再次创建同名序列

```sql
CREATE SEQUENCE seq_dropq START WITH 1;
SELECT seq_dropq.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_dropq;
CREATE SEQUENCE seq_dropq START WITH 10;
SELECT seq_dropq.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_dropq;
```

### 删除后不能再取序列值

```sql
CREATE SEQUENCE seq_dropq START WITH 1;
SELECT seq_dropq.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_dropq;
```

删除序列后，不能再引用该序列的 `NEXTVAL` 或 `CURRVAL`。需要继续使用时，重新创建序列。

### 删除序列后不能再取号

删除序列后，不能再使用该序列的 `NEXTVAL` 和 `CURRVAL`。需要继续取号时，重新创建序列。

```sql
CREATE SEQUENCE seq_gone4 START WITH 1;
SELECT seq_gone4.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_gone4;
```

### 删除后可以重新创建同名序列

```sql
CREATE SEQUENCE seq_gone4b START WITH 1;
DROP SEQUENCE seq_gone4b;
CREATE SEQUENCE seq_gone4b START WITH 1;
SELECT seq_gone4b.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_gone4b;
```

### 删除后可以重新创建并重新取号

```sql
CREATE SEQUENCE seq_re7 START WITH 1;
DROP SEQUENCE seq_re7;
CREATE SEQUENCE seq_re7 START WITH 10;
SELECT seq_re7.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_re7;
```

### 删除序列后可以重新创建

```sql
CREATE SEQUENCE seq_ok8b START WITH 1;
DROP SEQUENCE seq_ok8b;
```
