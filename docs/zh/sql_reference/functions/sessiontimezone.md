# SESSIONTIMEZONE

## 语法

```
SESSIONTIMEZONE
```

## 用途

`SESSIONTIMEZONE` 返回当前会话时区。

返回时区偏移字符串，例如 `+08:00`。数据库时区见 [DBTIMEZONE](dbtimezone.md)。会话时区影响 `CURRENT_DATE`、`CURRENT_TIMESTAMP` 和 `LOCALTIMESTAMP` 的结果。

## 参数

该函数不接受参数。

## 返回值

返回时区偏移字符串，例如 `+08:00`。

## 空值

该函数不接受参数，返回会话时区，不返回 `NULL`。

## 示例

下面的语句返回当前会话时区：

```sql
SELECT SESSIONTIMEZONE FROM SYS_DUMMY;
SELECT SESSIONTIMEZONE, DBTIMEZONE FROM SYS_DUMMY;
```

下面的语句在查询表时返回会话时区：

```sql
CREATE TABLE stz_demo (id INT);
INSERT INTO stz_demo VALUES (1);
SELECT id, SESSIONTIMEZONE FROM stz_demo;
DROP TABLE stz_demo;
```

返回值是当前会话时区。数据库时区见 [DBTIMEZONE](dbtimezone.md)。

需要查看数据库时区时，使用 [DBTIMEZONE](dbtimezone.md)。

该函数不接受参数，可以写在选择列表中。

同一条语句中，`SESSIONTIMEZONE` 对每一行返回相同值。

下面的语句返回会话时区文本的长度：

```sql
CREATE TABLE stz_f (id INT);
INSERT INTO stz_f VALUES (1);
SELECT id, SESSIONTIMEZONE, LENGTH(SESSIONTIMEZONE) FROM stz_f;
DROP TABLE stz_f;
```

下面的语句演示会话时区可以单独查询：

```sql
SELECT SESSIONTIMEZONE FROM SYS_DUMMY;
```
