# LOCK TABLE

## 用途

使用 `LOCK TABLE` 以指定模式锁定一张或多张表。该锁覆盖自动加锁，并在当前事务期间允许或拒绝其他用户访问这些对象。

被锁定的表保持锁定，直到提交事务，或回滚整个事务，或回滚到加锁之前的保存点。

锁不会阻止其他用户查询该表。查询本身不加锁。

## 前提条件

表必须在当前模式中，或者当前用户具有 `LOCK ANY TABLE` 系统权限，或者对该表具有除 `READ` 以外的对象权限。

## 语法

```
lock_table ::=
  LOCK TABLE lock_item [, lock_item]...
  IN lock_mode MODE
  [NOWAIT | WAIT integer]
```

```
lock_item ::=
  [schema.] table
```

```
lock_mode ::=
  { SHARE | EXCLUSIVE }
```

## 语义

### schema

指定表所属模式。省略时，使用当前用户模式。

### table

指定要锁定的表。可以一次锁定多张表。锁定分区表时锁定整张表。

### lock_mode

指定锁模式。可用模式为 `SHARE` 和 `EXCLUSIVE`。

#### SHARE

`SHARE` 允许并发查询，但禁止其他事务更新被锁定的表。

#### EXCLUSIVE

`EXCLUSIVE` 允许查询被锁定的表，但禁止其他事务对该表执行任何其他操作。

### NOWAIT

如果表已被其他用户锁定，立即把控制权返回给当前会话，并报告对象已被锁定。

### WAIT integer

最多等待指定秒数以获得锁。

既不指定 `NOWAIT` 也不指定 `WAIT` 时，数据库一直等待，直到可以锁定该表。

### 释放时机

锁在事务提交或回滚时释放。

## 示例

### 以排他模式锁定表

下面的语句以排他模式锁定表；如果表已被其他用户锁定，则立即返回：

```sql
CREATE TABLE lock_demo (id INT);
INSERT INTO lock_demo VALUES (1);
LOCK TABLE lock_demo IN EXCLUSIVE MODE NOWAIT;
SELECT SESSION_ID, OBJECT_NAME, LMODE FROM DV_LOCKED_OBJECTS WHERE OBJECT_NAME = 'LOCK_DEMO';
COMMIT;
```

### 以共享模式锁定表

下面的语句以共享模式锁定表后提交事务：

```sql
LOCK TABLE lock_demo IN SHARE MODE;
COMMIT;
DROP TABLE lock_demo;
```

### 锁定分区表

下面的语句锁定整张分区表：

```sql
CREATE TABLE lock_part (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
LOCK TABLE lock_part IN SHARE MODE;
COMMIT;
DROP TABLE lock_part;
```

### 等待指定秒数

`WAIT integer` 最多等待指定秒数以获得锁。下面的语句以排他模式锁定表，最多等待 1 秒：

```sql
CREATE TABLE lock_wait (id INT);
INSERT INTO lock_wait VALUES (1);
LOCK TABLE lock_wait IN EXCLUSIVE MODE WAIT 1;
COMMIT;
DROP TABLE lock_wait;
```

当前会话已经可以锁定该表时，语句立即成功。锁在 `COMMIT` 或 `ROLLBACK` 时释放。

### 一次锁定多张表

```sql
CREATE TABLE lock_a (id INT);
CREATE TABLE lock_b (id INT);
LOCK TABLE lock_a, lock_b IN SHARE MODE;
COMMIT;
DROP TABLE lock_a;
DROP TABLE lock_b;
```

一次可以锁定多张表。全部表都锁定成功后，语句才完成。

### 使用限制

- 可用锁模式为 `SHARE` 和 `EXCLUSIVE`。
- 锁不会阻止其他用户查询该表。
- 锁定分区表时锁定整张表。
- 既不指定 `NOWAIT` 也不指定 `WAIT` 时，数据库一直等待，直到可以锁定该表。
- 锁在事务提交或回滚时释放。
