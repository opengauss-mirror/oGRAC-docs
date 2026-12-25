# RECOVER

## 用途

`RECOVER DATABASE` 在恢复数据文件后应用归档日志和重做日志，把数据库恢复到一致状态。可以恢复到当前最新状态，也可以恢复到指定时间、指定 SCN，或在取消前持续恢复。

## 前提条件

- 执行者需要相应恢复权限。
- 数据库需要处于允许恢复的状态。数据库已经打开时，不能执行 `RECOVER DATABASE`。
- 恢复到指定时间时，时间字符串按当前会话日期格式解释。

## 语法

```
recover ::=
  RECOVER DATABASE
  | RECOVER DATABASE UNTIL TIME 'date_string'
  | RECOVER DATABASE UNTIL SCN scn
  | RECOVER DATABASE UNTIL CANCEL
```

## 语义

### RECOVER DATABASE

应用可用日志，把数据库恢复到当前最新一致状态。

### UNTIL TIME

恢复到指定时间。时间字符串按 `NLS_DATE_FORMAT` 解释。

### UNTIL SCN

恢复到指定系统变更号。

### UNTIL CANCEL

持续恢复，直到执行取消。

## 示例

下面给出恢复写法。已打开的实例上不执行这些语句：

```sql
-- RECOVER DATABASE;
-- RECOVER DATABASE UNTIL TIME '2020-03-08 12:00:00';
-- RECOVER DATABASE UNTIL SCN 1000;
-- RECOVER DATABASE UNTIL CANCEL;
```

恢复前通常先用 [RESTORE](restore.md) 还原数据文件，再用 [ALTER DATABASE](alter_database.md) 挂载数据库。恢复完成后执行 `ALTER DATABASE OPEN`。

### 集群恢复

集群场景还可以使用 `OGRAC RECOVER` 指定恢复模式、起始节点和节点数。`0` 表示分析，`1` 表示恢复。

```sql
-- OGRAC RECOVER 0 START 0 COUNT 1;
```

## 使用限制

- 数据库已经打开时，不能执行 `RECOVER DATABASE`。
- `UNTIL TIME` 的时间字符串需要符合当前会话日期格式。
- 已打开的业务实例上不要执行恢复语句。
