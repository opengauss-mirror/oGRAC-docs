# ROLLBACK

## 用途

使用 `ROLLBACK` 撤销当前事务中已完成的工作，或回滚到指定保存点。

应用程序应使用 `COMMIT` 或 `ROLLBACK` 显式结束事务。如果程序异常终止且没有显式提交，数据库会回滚最后一个未提交事务。

## 前提条件

回滚当前事务不需要额外权限。回滚到保存点时，该保存点必须已经在当前事务中设置。保存点见 [SAVEPOINT](savepoint.md)。

## 语法

```
rollback ::=
  ROLLBACK [TRANSACTION] [ TO [SAVEPOINT] savepoint_name ]
  | ROLLBACK PREPARED xid
```

## 语义

### 省略 TO SAVEPOINT

回滚整个当前事务。`ROLLBACK TRANSACTION` 与 `ROLLBACK` 作用相同。回滚整个事务时会执行下列操作：

- 结束事务
- 撤销当前事务中的全部修改
- 清除本事务中的全部保存点
- 释放事务锁

### TO SAVEPOINT savepoint_name

只回滚该保存点之后的部分，不结束事务。该保存点之后创建的保存点被清除。指定的保存点保留，因此可以多次回滚到同一保存点。该保存点之前的保存点也保留。

`TRANSACTION` 和 `SAVEPOINT` 都可以省略。`ROLLBACK TO sp1`、`ROLLBACK TRANSACTION TO sp1` 和 `ROLLBACK TRANSACTION TO SAVEPOINT sp1` 与 `ROLLBACK TO SAVEPOINT sp1` 作用相同。

### ROLLBACK PREPARED xid

回滚已经由 [PREPARE TRANSACTION](prepare_transaction.md) 准备好的事务。`xid` 必须与准备时使用的事务标识相同。

### 与 DDL 的关系

DML 需要显式提交或回滚。DDL 成功后自动提交，此前未提交的 DML 也会被提交，之后不能再回滚这些 DML。

`CREATE TABLESPACE` 和 `ALTER TABLESPACE` 成功后不能回滚。

## 示例

### 回滚整个事务

下面的语句插入一行后回滚：

```sql
CREATE TABLE rb_demo (id INT);
INSERT INTO rb_demo VALUES (1);
ROLLBACK;
DROP TABLE rb_demo;
```

### 使用 ROLLBACK TRANSACTION 回滚

```sql
CREATE TABLE rb_tx13 (id INT);
INSERT INTO rb_tx13 VALUES (1);
COMMIT;
INSERT INTO rb_tx13 VALUES (2);
ROLLBACK TRANSACTION;
SELECT id FROM rb_tx13;
DROP TABLE rb_tx13;
```

### 回滚到保存点

下面的语句插入第二行后回滚到保存点：

```sql
CREATE TABLE rb_demo2 (id INT);
INSERT INTO rb_demo2 VALUES (1);
SAVEPOINT sp1;
INSERT INTO rb_demo2 VALUES (2);
ROLLBACK TO SAVEPOINT sp1;
COMMIT;
DROP TABLE rb_demo2;
```

### 回滚已准备事务

下面的语句准备事务后回滚该事务：

```sql
CREATE TABLE rb_xa (id INT);
INSERT INTO rb_xa VALUES (1);
COMMIT;
INSERT INTO rb_xa VALUES (2);
PREPARE TRANSACTION '1.BEEF01';
ROLLBACK PREPARED '1.BEEF01';
SELECT id FROM rb_xa;
DROP TABLE rb_xa;
```

## 使用限制

- 回滚到保存点时，该保存点必须已经在当前事务中设置。
- DDL 成功后自动提交，此前未提交的 DML 不能再回滚。
- 完整回滚会清除本事务中的全部保存点。

### 回滚后确认未提交修改已撤销

```sql
CREATE TABLE rb_q (id INT);
INSERT INTO rb_q VALUES (1);
COMMIT;
INSERT INTO rb_q VALUES (2);
ROLLBACK;
SELECT id FROM rb_q ORDER BY id;
DROP TABLE rb_q;
```

### 回滚后再次查询

```sql
CREATE TABLE rb_q (id INT);
INSERT INTO rb_q VALUES (1);
COMMIT;
INSERT INTO rb_q VALUES (2);
ROLLBACK;
SELECT id FROM rb_q;
DROP TABLE rb_q;
```

回滚只撤销当前事务中尚未提交的修改。已经提交的行仍然保留。

### 回滚只撤销未提交修改

`ROLLBACK` 撤销当前事务中尚未提交的修改。已经提交的行保持不变。

```sql
CREATE TABLE rb_keep4 (id INT);
INSERT INTO rb_keep4 VALUES (1);
COMMIT;
INSERT INTO rb_keep4 VALUES (2);
ROLLBACK;
SELECT id FROM rb_keep4;
DROP TABLE rb_keep4;
```

### 完整回滚结束当前事务

`ROLLBACK` 撤销当前事务中尚未提交的修改，并结束该事务。已经提交的修改保持不变。

### 回滚后可以重新写入

```sql
CREATE TABLE rb_n7 (id INT);
INSERT INTO rb_n7 VALUES (1);
ROLLBACK;
INSERT INTO rb_n7 VALUES (2);
COMMIT;
SELECT id FROM rb_n7;
DROP TABLE rb_n7;
```
