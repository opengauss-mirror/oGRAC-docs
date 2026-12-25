# SYSTIMESTAMP

## 语法

```
SYSTIMESTAMP [(fractional_seconds_precision)]
```

## 用途

`SYSTIMESTAMP` 返回数据库服务器当前时间戳，包含小数秒和时区。可以写出小数秒精度，取值 0 到 6。

返回 `TIMESTAMP WITH TIME ZONE` 类型的当前时间。不含时区的会话时间戳见 [LOCALTIMESTAMP](localtimestamp.md)。会话时区中的当前时间戳见 [CURRENT_TIMESTAMP](current_timestamp.md)。

在同一条 SQL 语句中，`SYSTIMESTAMP` 通常返回同一个值。

## 参数

- `fractional_seconds_precision`：小数秒精度，取值 0 到 6。省略时使用默认精度。

## 返回值

返回 `TIMESTAMP WITH TIME ZONE` 类型的当前时间。显示格式受会话时间戳格式参数影响。需要固定显示格式时，使用 `TO_CHAR`。

## 空值

该函数返回数据库当前时间戳，不返回 `NULL`。

## 示例

下面的语句返回服务器当前时间戳：

```sql
SELECT SYSTIMESTAMP FROM SYS_DUMMY;
SELECT SYSTIMESTAMP() FROM SYS_DUMMY;
SELECT SYSTIMESTAMP(0) FROM SYS_DUMMY;
SELECT SYSTIMESTAMP(3) FROM SYS_DUMMY;
SELECT SYSTIMESTAMP(6) FROM SYS_DUMMY;
SELECT TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

下面的语句在查询表时返回带时区的当前时间戳：

```sql
CREATE TABLE sts_demo (id INT);
INSERT INTO sts_demo VALUES (1);
SELECT id, SYSTIMESTAMP FROM sts_demo;
DROP TABLE sts_demo;
```

返回值包含小数秒和时区。数据库服务器当前日期时间见 [SYSDATE](sysdate.md)。

同一条语句中，`SYSTIMESTAMP` 通常返回同一个值。

下面的语句把当前时间戳截断到天，并按固定格式显示：

```sql
CREATE TABLE sts_f (id INT);
INSERT INTO sts_f VALUES (1);
SELECT id, TO_CHAR(TRUNC(SYSTIMESTAMP), 'YYYY-MM-DD') FROM sts_f;
DROP TABLE sts_f;
```

下面的语句演示当前带时区时间戳可以格式化输出：

```sql
SELECT TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
```
