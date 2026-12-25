# 日志子句

日志子句指定对象或表空间是否按普通方式记录重做日志。

## 语法

```
logging_clause ::=
  { LOGGING | NOLOGGING }
```

## 用途

可以在下列语句中使用日志子句：

- [CREATE TABLESPACE](../statements/create_tablespace.md)：设置表空间的默认日志属性。
- [CREATE TABLE](../statements/create_table.md)：建表时按 `LOGGING` 记录重做日志。
- [CREATE INDEX](../statements/create_index.md)：设置索引的日志属性。
- [ALTER TABLE](../statements/alter_table.md)：打开或关闭表、分区的 `NOLOGGING` 属性。

## 语义

### LOGGING

按普通方式记录重做日志。省略日志子句时，表和索引按 `LOGGING` 处理。表空间省略该子句时，也按记录日志处理。

### NOLOGGING

减少部分操作的日志量。`NOLOGGING` 对象在介质恢复时可能无法仅靠重做日志完整重建，执行后应另行备份。

日志子句有下列限制：

- `CREATE TABLESPACE` 支持 `NOLOGGING`。
- `CREATE INDEX ... NOLOGGING` 可以执行。
- 建表后可用 `ALTER TABLE` 打开或关闭表的 `NOLOGGING` 属性。逻辑复制打开时，不能打开表的 `NOLOGGING` 属性。

## 示例

### 创建 NOLOGGING 表空间

```sql
CREATE TABLESPACE ts_nolog DATAFILE '+vg1/ts_nolog.dat' SIZE 8M NOLOGGING;
DROP TABLESPACE ts_nolog INCLUDING CONTENTS AND DATAFILES;
```

### 创建 NOLOGGING 索引

```sql
CREATE TABLE log_demo (id INT, name VARCHAR2(20));
CREATE INDEX log_demo_name ON log_demo (name) NOLOGGING;
SELECT INDEX_NAME, IS_NOLOGGING FROM MY_INDEXES WHERE INDEX_NAME = 'LOG_DEMO_NAME';
DROP TABLE log_demo;
```

### 创建 LOGGING 表

省略日志子句时，表按 `LOGGING` 处理。下面的语句显式写出 `LOGGING`：

```sql
CREATE TABLE log_on (id INT) LOGGING;
INSERT INTO log_on VALUES (1);
SELECT id FROM log_on;
DROP TABLE log_on;
```

### 建表后调整日志属性

建表后可用 `ALTER TABLE` 打开或关闭表的 `NOLOGGING` 属性。逻辑复制打开时，打开该属性会失败。逻辑复制状态可以从 `DV_DATABASE.LREP_MODE` 读取。表的日志属性可以从 `MY_TABLES.NOLOGGING_INSERT` 读取。

```sql
SELECT LREP_MODE FROM DV_DATABASE;
CREATE TABLE log_alt (id INT);
SELECT TABLE_NAME, NOLOGGING_INSERT FROM MY_TABLES WHERE TABLE_NAME = 'LOG_ALT';
DROP TABLE log_alt;
```

### 使用限制

- 省略日志子句时，表和索引按 `LOGGING` 处理。
- `CREATE INDEX ... NOLOGGING` 可以执行。
- 建表后打开表的 `NOLOGGING` 属性时，表必须为空，并且逻辑复制必须关闭。
- `NOLOGGING` 对象在介质恢复时可能无法仅靠重做日志完整重建。

### 建表时显式写出 LOGGING

```sql
CREATE TABLE log_b (id INT) LOGGING;
INSERT INTO log_b VALUES (1);
SELECT id FROM log_b;
DROP TABLE log_b;
```

省略日志子句时，表按 `LOGGING` 处理。建表后打开 `NOLOGGING` 时，表必须为空，并且逻辑复制必须关闭。
