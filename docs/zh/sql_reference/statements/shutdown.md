# SHUTDOWN

## 用途

`SHUTDOWN` 停止数据库实例。

## 前提条件

执行者需要相应管理权限。

## 语法

```
SHUTDOWN [IMMEDIATE | ABORT]
```

## 语义

### 省略选项

等待事务结束并断开会话后停机。

### IMMEDIATE

尽快停机。

### ABORT

立即中止。

## 停机前检查

停机前应确认没有必须保留的未提交事务，并通知当前会话结束工作。省略选项时，数据库等待事务结束并断开会话后再停止。`IMMEDIATE` 尽快停止。`ABORT` 立即中止。

事务开启时执行可能报错。需要先提交或回滚当前事务，再执行停机。事务控制见 [COMMIT](commit.md) 和 [ROLLBACK](rollback.md)。

停机前可以先查看当前会话，确认没有必须保留的未提交事务：

```sql
SELECT SID, SERIAL#, USERNAME, STATUS FROM DV_SESSIONS WHERE ROWNUM <= 5;
SELECT INSTANCE_NAME, STATUS, HOST_NAME FROM DV_INSTANCE;
COMMIT;
```

## 示例

下面给出三种停机写法。共享实例上不执行这些语句：

```sql
-- SHUTDOWN;
-- SHUTDOWN IMMEDIATE;
-- SHUTDOWN ABORT;
```

省略选项时，数据库等待当前事务结束并断开会话后再停止。`IMMEDIATE` 尽快停止，未提交事务会被回滚。`ABORT` 立即中止实例。需要正常结束工作时，先提交事务，再执行停机。

## 使用限制

- 共享实例上不要执行停机语句。
- 事务开启时执行可能报错。需要先提交或回滚当前事务。
- `IMMEDIATE` 尽快停止，未提交事务会被回滚。`ABORT` 立即中止实例。

停机属于实例管理操作。业务会话中只查看当前会话和事务状态，不在共享实例上执行停机。需要正常结束工作时，先提交事务，再由管理员执行停机。

停机前还可以确认当前实例状态。下面的语句读取数据库状态，不执行停机：

```sql
SELECT STATUS FROM DV_DATABASE;
```

### 停机前确认事务已结束

```sql
COMMIT;
SELECT STATUS FROM DV_DATABASE;
SELECT COUNT(*) FROM DV_SESSIONS;
```

停机属于实例管理操作。业务会话中只查看当前状态，不在共享实例上执行停机。

### 三种停机选项的差别

省略选项时，数据库等待当前事务结束并断开会话后再停止。`IMMEDIATE` 尽快停止，未提交事务会被回滚。`ABORT` 立即中止实例。

```sql
SELECT STATUS FROM DV_DATABASE;
SELECT COUNT(*) FROM DV_SESSIONS;
COMMIT;
```

共享实例上只查看状态，不执行停机语句。

### 停机前再次确认实例状态

```sql
SELECT STATUS FROM DV_DATABASE;
SELECT COUNT(*) FROM DV_SESSIONS;
```

### 停机选项与事务

省略选项时，数据库等待当前事务结束并断开会话后再停止。`IMMEDIATE` 尽快停止，未提交事务会被回滚。`ABORT` 立即中止实例。业务会话中先提交事务，再由管理员执行停机。

```sql
COMMIT;
SELECT STATUS FROM DV_DATABASE;
SELECT SID, USERNAME, STATUS FROM DV_SESSIONS WHERE ROWNUM <= 5;
```

### 停机前先结束事务

停机前先提交或回滚当前事务。共享实例上只查看数据库状态，不执行停机语句。

### 停机前确认没有必须保留的未提交事务

```sql
COMMIT;
SELECT STATUS FROM DV_DATABASE;
```

### 停机选项与未提交事务

省略选项时等待事务结束。`IMMEDIATE` 尽快停止并回滚未提交事务。`ABORT` 立即中止实例。

停机前先提交当前事务，并确认没有必须保留的未提交修改。
