# 语句类型

SQL 语句按功能分为下列类别：

- 数据定义语句
- 数据操纵语句
- 事务控制语句
- 会话控制语句
- 系统控制语句

各语句页按字母顺序列在本参考的 `SQL语句` 目录中。语句页的阅读顺序见 [语句章的组织方式](statement_chapter_organization.md)。

## 数据定义语句

数据定义语句用于：

- 创建、修改和删除模式对象
- 授予和收回权限与角色
- 收集表或索引的统计信息
- 为数据字典对象添加注释
- 清理回收站中的对象

`CREATE`、`ALTER` 和 `DROP` 通常要求对被操作对象具有排他访问。例如，其他用户在指定表上还有未结束事务时，`ALTER TABLE` 可能失败。

`GRANT`、`REVOKE`、`ANALYZE` 和 `COMMENT` 不要求对被操作对象具有与 `CREATE`、`ALTER`、`DROP` 相同的排他访问。可以在其他用户更新表的同时为该表收集统计信息或添加注释。

DDL 成功执行后会隐式提交当前事务。此前未提交的 DML 也会被提交，之后不能再回滚这些 DML。`CREATE TABLESPACE` 和 `ALTER TABLESPACE` 成功后不能回滚。详见 [COMMIT](commit.md) 和 [ROLLBACK](rollback.md)。

DDL 语句执行期间会锁定相关对象定义。

当前参考中的数据定义语句包括：

- 全部以 `ALTER` 开头的语句，但 `ALTER SESSION` 和 `ALTER SYSTEM` 除外
- `ANALYZE`
- `COMMENT`
- 全部以 `CREATE` 开头的语句
- 全部以 `DROP` 开头的语句
- `FLASHBACK TABLE`
- `GRANT`
- `PURGE`
- `REVOKE`
- `TRUNCATE TABLE`

重命名表、索引或列时，分别使用 `ALTER TABLE ... RENAME TO`、`ALTER INDEX ... RENAME TO` 和 `ALTER TABLE ... RENAME COLUMN`。

## 数据操纵语句

数据操纵语句访问或修改已有模式对象中的数据。这些语句不会隐式提交当前事务。数据操纵语句包括：

- `CALL`
- `DELETE`
- `EXPLAIN PLAN`
- `INSERT`
- `LOCK TABLE`
- `MERGE`
- `REPLACE`
- `SELECT`
- `UPDATE`

`SELECT` 只读取数据。它可以在返回结果前处理已读取的数据，但不能修改库中保存的数据。

`INSERT`、`UPDATE`、`DELETE`、`MERGE`、`REPLACE` 和 `SELECT ... FOR UPDATE` 会锁定被修改或选中的行，直到事务提交或回滚。普通查询不加数据锁。

## 事务控制语句

事务控制语句管理 DML 所做的修改。事务控制语句包括：

- `COMMIT`
- `PREPARE TRANSACTION`
- `ROLLBACK`
- `SAVEPOINT`
- `SET TRANSACTION`

## 会话控制语句

会话控制语句动态修改当前用户会话的属性。这些语句不会隐式提交当前事务。会话控制语句包括：

- `ALTER SESSION`

`ALTER SESSION` 可设置的参数见 [ALTER SESSION](alter_session.md)。

## 系统控制语句

系统控制语句包括：

- `ALTER SYSTEM`
- `BACKUP`
- `BUILD`
- `RECOVER`
- `RESTORE`
- `VALIDATE`

`ALTER SYSTEM` 动态修改实例级属性，不会隐式提交当前事务。详见 [ALTER SYSTEM](alter_system.md)。`BACKUP` 备份数据库或归档日志。详见 [BACKUP](backup.md)。`RESTORE` 从备份集恢复。详见 [RESTORE](restore.md)。`RECOVER` 在恢复后应用日志。详见 [RECOVER](recover.md)。`BUILD` 构建备库或修复数据库。详见 [BUILD](build.md)。`VALIDATE DATAFILE` 检查指定数据文件页面。详见 [VALIDATE](validate.md)。

## 按事务影响分类

- DML 在当前事务中生效，提交后才永久保存。
- DDL 成功后隐式提交当前事务，通常不能回滚。
- 事务控制语句结束或调整当前事务。
- 会话控制语句只影响当前会话。

## 常见语句归属

- 查询语句以 `SELECT` 为代表。
- DML 包括 `INSERT`、`UPDATE`、`DELETE`、`MERGE` 和 `REPLACE`。
- DDL 包括 `CREATE`、`ALTER`、`DROP`、`TRUNCATE` 和 `GRANT`。
- 事务控制语句包括 `COMMIT`、`ROLLBACK` 和 `SAVEPOINT`。

### 按用途区分语句

数据定义语句创建或修改对象。数据操纵语句插入、更新、删除或合并行。查询语句读取数据。事务控制语句提交、回滚或设置保存点。会话和系统语句修改当前会话或实例参数。

### 同一事务中的语句顺序

通常先执行 DML，再执行 `COMMIT` 或 `ROLLBACK`。DDL 成功后会隐式提交当前事务。查询语句读取当前可见数据，不结束事务。

### 查询、DML 和 DDL 的事务边界

`SELECT` 读取当前可见数据，不结束事务。`INSERT`、`UPDATE`、`DELETE`、`MERGE` 和 `REPLACE` 的修改在提交前只对当前事务可见。`CREATE`、`ALTER`、`DROP`、`TRUNCATE` 和 `GRANT` 成功后隐式提交当前事务。

### 按语句类型选择事务处理

DML 在提交前只对当前事务可见。DDL 成功后隐式提交当前事务。查询语句读取当前可见数据。

### 查询可以出现在 DML 中

`INSERT ... SELECT`、`UPDATE` 的子查询和 `DELETE` 的子查询都会先读取数据，再修改目标表。这类语句仍按 DML 处理，提交前只对当前事务可见。

### 事务控制语句结束当前事务

`COMMIT` 提交当前事务。`ROLLBACK` 撤销当前事务中尚未提交的修改。`SAVEPOINT` 只在当前事务中有效。

会话控制语句只影响当前会话。系统控制语句影响实例范围。
