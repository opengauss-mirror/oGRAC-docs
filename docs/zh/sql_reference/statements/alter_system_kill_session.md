# ALTER SYSTEM KILL SESSION

## 用途

`ALTER SYSTEM KILL SESSION` 终止指定数据库会话。

## 前提条件

执行者需要 `ALTER SYSTEM` 权限。

## 语法

```
ALTER SYSTEM KILL SESSION 'session_id,serial#'
```

## 语义

### session_id

会话 ID。

### serial#

会话序列号。

### 限制

不能终止当前会话，也不能终止系统保留会话。

终止会话前，先确认目标会话的 `SID` 和 `SERIAL#`。两个值必须同时匹配。不能终止当前会话。

## 示例

### 查询会话

下面的语句查询当前可见会话：

```sql
SELECT SID, SERIAL# FROM DV_SESSIONS WHERE ROWNUM <= 5;
```

### 终止指定会话

确认目标会话后，把查询到的 `SID` 和 `SERIAL#` 写入语句。下面给出写法，执行前替换成实际值：

```sql
-- ALTER SYSTEM KILL SESSION 'sid,serial#';
```

终止成功后，该会话上未提交的事务会被回滚。当前会话和其他系统保留会话不能按这种方式终止。

## 使用限制

- `SID` 和 `SERIAL#` 必须同时匹配。
- 不能终止当前会话。
- 不能终止系统保留会话。
- 终止成功后，该会话上未提交的事务会被回滚。

### 按用户名缩小会话范围

```sql
SELECT SID, SERIAL#, USERNAME, STATUS FROM DV_SESSIONS WHERE USERNAME = 'SYS' AND ROWNUM <= 5;
SELECT COUNT(*) FROM DV_SESSIONS;
```

查询会话时，同时记下 `SID` 和 `SERIAL#`。只匹配其中一个值时，不能唯一定位目标会话。终止会话前，先确认该会话上没有必须保留的未提交事务。

### 查询当前会话标识

```sql
SELECT SID, SERIAL#, USERNAME, STATUS FROM DV_SESSIONS WHERE SID = (SELECT SID FROM DV_SESSIONS WHERE ROWNUM = 1);
SELECT COUNT(*) FROM DV_SESSIONS;
```

终止会话前，先从 `DV_SESSIONS` 读取目标会话的 `SID` 和 `SERIAL#`。共享验证环境中不要终止当前会话。

### 终止会话前核对状态

```sql
SELECT SID, SERIAL#, USERNAME, STATUS FROM DV_SESSIONS WHERE ROWNUM <= 5;
SELECT COUNT(*) FROM DV_SESSIONS WHERE STATUS = 'ACTIVE';
```

先确认目标会话仍存在，再同时匹配 `SID` 和 `SERIAL#`。共享验证环境中不要终止当前会话。

### 同时查看会话数量和状态

```sql
SELECT COUNT(*) FROM DV_SESSIONS;
SELECT SID, SERIAL#, STATUS FROM DV_SESSIONS WHERE ROWNUM <= 5;
```

终止会话前，同时核对 `SID`、`SERIAL#` 和会话状态。

### 终止前确认当前会话数量

```sql
SELECT COUNT(*) FROM DV_SESSIONS;
SELECT SID, SERIAL#, USERNAME FROM DV_SESSIONS WHERE ROWNUM <= 5;
```

### 终止会话前先查看当前会话

终止会话前，先从 `DV_SESSIONS` 确认目标会话。不要终止当前正在使用的管理会话。

```sql
SELECT SID, SERIAL#, USERNAME, STATUS FROM DV_SESSIONS WHERE ROWNUM <= 5;
```

### 终止会话前确认目标会话

终止会话前，先从 `DV_SESSIONS` 确认 `SID` 和 `SERIAL#`。不要终止当前正在使用的管理会话。

### 查看会话状态后再决定是否终止

```sql
SELECT SID, SERIAL#, STATUS FROM DV_SESSIONS WHERE ROWNUM <= 5;
```

### 终止会话属于实例管理

终止会话前，先确认目标会话的 `SID` 和 `SERIAL#`。业务会话中只查看当前会话列表。

终止会话不会提交或回滚其他会话中尚未结束的事务。执行前先确认目标会话。
