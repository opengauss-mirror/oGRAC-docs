# DBTIMEZONE

## 语法

```
DBTIMEZONE
```

## 用途

`DBTIMEZONE` 返回数据库时区。

返回时区偏移字符串。会话时区见 [SESSIONTIMEZONE](sessiontimezone.md)。该函数只读取数据库时区。修改数据库时区使用 [ALTER DATABASE](../statements/alter_database.md) 的 `SET TIME_ZONE`。

## 参数

该函数不接受参数。

## 返回值

返回时区偏移字符串，例如 `+00:00` 或 `+08:00`。

## 空值

该函数不接受参数，返回数据库时区，不返回 `NULL`。

## 示例

下面的语句返回数据库时区：

```sql
SELECT DBTIMEZONE FROM SYS_DUMMY;
SELECT SESSIONTIMEZONE, DBTIMEZONE FROM SYS_DUMMY;
```

下面的语句在查询表时同时返回数据库时区：

```sql
CREATE TABLE dbtz_demo (id INT);
INSERT INTO dbtz_demo VALUES (1);
SELECT id, DBTIMEZONE FROM dbtz_demo;
DROP TABLE dbtz_demo;
```

返回值是数据库时区，不一定等于会话时区。会话时区见 [SESSIONTIMEZONE](sessiontimezone.md)。

需要查看会话时区时，使用 [SESSIONTIMEZONE](sessiontimezone.md)。

该函数不接受参数，可以写在选择列表中。

同一条语句中，`DBTIMEZONE` 对每一行返回相同值。

下面的语句返回数据库时区文本的长度：

```sql
CREATE TABLE dbtz_f (id INT);
INSERT INTO dbtz_f VALUES (1);
SELECT id, DBTIMEZONE, LENGTH(DBTIMEZONE) FROM dbtz_f;
DROP TABLE dbtz_f;
```

下面的语句演示数据库时区可以与会话时区一起查看：

```sql
SELECT DBTIMEZONE FROM SYS_DUMMY;
SELECT SESSIONTIMEZONE FROM SYS_DUMMY;
```
