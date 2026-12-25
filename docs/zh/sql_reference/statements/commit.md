# COMMIT

## 用途

使用 `COMMIT` 结束当前事务，并使本事务中的全部修改永久生效。事务是数据库作为单个单元处理的一组 SQL 语句。该语句还会清除本事务中的保存点，并释放事务锁。

提交之前：

- 当前会话可以查询到本事务中的修改，其他会话看不到这些修改。提交之后，其他会话随后执行的语句可以看到这些修改。
- 可以用 [ROLLBACK](rollback.md) 撤销本事务中尚未提交的修改。

DDL 成功执行后会隐式提交此前未提交的 DML。应用程序应在断开连接前显式提交或回滚事务。

## 前提条件

提交当前事务不需要额外权限。

## 语法

```
commit ::=
  COMMIT [TRANSACTION]
  | COMMIT PREPARED xid
  | COMMIT FORCE 'ltid'
```

## 语义

### 事务结束

`COMMIT` 提交当前事务中的全部 DML。提交后，这些修改不能再通过 `ROLLBACK` 撤销。`COMMIT TRANSACTION` 与 `COMMIT` 作用相同。

没有未提交修改时，`COMMIT` 仍然成功，但不改变数据。

DML 默认不自动提交。DDL 成功执行后会自动提交此前未提交的 DML，且该 DDL 本身不可回滚。

### COMMIT PREPARED xid

提交已经由 [PREPARE TRANSACTION](prepare_transaction.md) 准备好的事务。`xid` 必须与准备时使用的事务标识相同。

### COMMIT FORCE 'ltid'

强制提交指定本地事务。该子句只在限制模式下执行。`ltid` 写成字符串，格式为 `seg_id.slot.xnum`，例如 `'1.1.1'`。待处理事务的全局事务标识和本地事务标识可以从 `SYS_PENDING_TRANS` 读取。

```sql
SELECT GLOBAL_TRAN_ID, LOCAL_TRAN_ID, PREPARE_SCN FROM SYS_PENDING_TRANS;
```

## 示例

### 提交插入

下面的语句插入一行后提交事务：

```sql
CREATE TABLE commit_demo (id INT);
INSERT INTO commit_demo VALUES (1);
COMMIT;
DROP TABLE commit_demo;
```

### 使用 COMMIT TRANSACTION 提交

```sql
CREATE TABLE commit_tx13 (id INT);
INSERT INTO commit_tx13 VALUES (1);
COMMIT TRANSACTION;
SELECT id FROM commit_tx13;
DROP TABLE commit_tx13;
```

### 没有未提交修改时提交

```sql
COMMIT;
```

### 一次提交多条修改

同一事务中的多条插入可以一起提交。提交后，这些行对后续查询可见：

```sql
CREATE TABLE commit_demo (id INT);
INSERT INTO commit_demo VALUES (1);
INSERT INTO commit_demo VALUES (2);
COMMIT;
SELECT COUNT(*) FROM commit_demo;
DROP TABLE commit_demo;
```

## 使用限制

- 提交后，这些修改不能再通过 `ROLLBACK` 撤销。
- 没有未提交修改时，`COMMIT` 仍然成功。
- DDL 成功执行后会自动提交此前未提交的 DML。

### 提交更新

```sql
CREATE TABLE commit_q (id INT, name VARCHAR2(20));
INSERT INTO commit_q VALUES (1, 'A');
COMMIT;
UPDATE commit_q SET name = 'A1' WHERE id = 1;
COMMIT;
SELECT name FROM commit_q WHERE id = 1;
DROP TABLE commit_q;
```

### 提交删除

```sql
CREATE TABLE commit_del (id INT);
INSERT INTO commit_del VALUES (1);
INSERT INTO commit_del VALUES (2);
COMMIT;
DELETE FROM commit_del WHERE id = 1;
COMMIT;
SELECT id FROM commit_del;
DROP TABLE commit_del;
```

删除提交后，被删除的行不能再通过 `ROLLBACK` 恢复。

### 提交后修改对后续语句可见

`COMMIT` 结束当前事务，并让本事务中的修改生效。提交后，同一会话可以立即查询到这些修改。

```sql
CREATE TABLE commit_vis4 (id INT);
INSERT INTO commit_vis4 VALUES (1);
COMMIT;
SELECT id FROM commit_vis4;
DROP TABLE commit_vis4;
```

### 提交结束当前事务

`COMMIT` 让当前事务中的修改生效，并结束该事务。提交后，保存点失效。下一条 DML 开始新的事务。

### 提交后可以开始下一次事务

```sql
CREATE TABLE commit_n7 (id INT);
INSERT INTO commit_n7 VALUES (1);
COMMIT;
INSERT INTO commit_n7 VALUES (2);
COMMIT;
SELECT id FROM commit_n7 ORDER BY id;
DROP TABLE commit_n7;
```

### 提交后查询可见行

```sql
CREATE TABLE commit_ok8 (id INT);
INSERT INTO commit_ok8 VALUES (1);
COMMIT;
SELECT id FROM commit_ok8;
DROP TABLE commit_ok8;
```

### 提交已准备事务

下面的语句准备事务后提交该事务：

```sql
CREATE TABLE commit_xa (id INT);
INSERT INTO commit_xa VALUES (1);
PREPARE TRANSACTION '1.C0FFEE';
COMMIT PREPARED '1.C0FFEE';
SELECT id FROM commit_xa;
DROP TABLE commit_xa;
```
