# SAVEPOINT

## 用途

使用 `SAVEPOINT` 在当前事务中标识一个位置，之后可以用 `ROLLBACK TO SAVEPOINT` 回滚到该位置。回滚语句见 [ROLLBACK](rollback.md)。

## 前提条件

创建保存点不需要额外权限。保存点只能在当前事务中使用。

## 语法

```
savepoint ::=
  SAVEPOINT savepoint_name

release_savepoint ::=
  RELEASE SAVEPOINT savepoint_name
```

## 语义

### savepoint_name

要创建的保存点名。同一事务中可以设置多个保存点。如果再次使用同一名称，新保存点会替换同名旧保存点。

创建保存点后，可以继续处理、提交、回滚整个事务，或回滚到该保存点。回滚到某个保存点时，该保存点之后创建的保存点失效，该保存点本身保留。

### 失效时机

事务提交或完整回滚后，已设置的保存点失效。DDL 成功执行后会隐式提交，此前设置的保存点也随之失效。

保存点只影响当前事务。其他会话看不到本事务中的保存点。

### RELEASE SAVEPOINT

释放指定保存点。释放后，不能再回滚到该保存点。该保存点之前已经完成的修改仍然保留。

## 示例

### 创建保存点并部分回滚

下面的语句在插入第二行后回滚到保存点，再提交剩余修改：

```sql
CREATE TABLE sp_demo (id INT);
INSERT INTO sp_demo VALUES (1);
SAVEPOINT sp1;
INSERT INTO sp_demo VALUES (2);
ROLLBACK TO SAVEPOINT sp1;
COMMIT;
DROP TABLE sp_demo;
```

### 使用多个保存点

回滚到较早的保存点后，其后创建的保存点失效：

```sql
CREATE TABLE sp_multi (id INT);
INSERT INTO sp_multi VALUES (1);
SAVEPOINT sp_a;
INSERT INTO sp_multi VALUES (2);
SAVEPOINT sp_b;
INSERT INTO sp_multi VALUES (3);
ROLLBACK TO SAVEPOINT sp_a;
SELECT id FROM sp_multi ORDER BY id;
COMMIT;
DROP TABLE sp_multi;
```

## 使用限制

- 保存点只能在当前事务中使用。
- 再次使用同一名称时，新保存点会替换同名旧保存点。
- 事务提交、完整回滚或 DDL 隐式提交后，已设置的保存点失效。

### 回滚到保存点后继续插入

```sql
CREATE TABLE sp_q (id INT);
INSERT INTO sp_q VALUES (1);
SAVEPOINT sp_q1;
INSERT INTO sp_q VALUES (2);
ROLLBACK TO SAVEPOINT sp_q1;
INSERT INTO sp_q VALUES (3);
COMMIT;
SELECT id FROM sp_q ORDER BY id;
DROP TABLE sp_q;
```

### 回滚到保存点后继续提交

```sql
CREATE TABLE sp_q (id INT);
INSERT INTO sp_q VALUES (1);
SAVEPOINT sp_q1;
INSERT INTO sp_q VALUES (2);
ROLLBACK TO SAVEPOINT sp_q1;
COMMIT;
SELECT id FROM sp_q;
DROP TABLE sp_q;
```

回滚到保存点后，保存点之后的修改被撤销。随后提交时，保存点之前的修改永久生效。

### 同名保存点会替换旧保存点

同一事务中再次使用同一保存点名时，新保存点替换旧保存点。回滚到该保存点时，只撤销新保存点之后的修改。

```sql
CREATE TABLE sp_keep4 (id INT);
INSERT INTO sp_keep4 VALUES (1);
SAVEPOINT sp_keep4_1;
INSERT INTO sp_keep4 VALUES (2);
ROLLBACK TO SAVEPOINT sp_keep4_1;
COMMIT;
SELECT id FROM sp_keep4;
DROP TABLE sp_keep4;
```

### 保存点只在当前事务中有效

事务提交或完整回滚后，已设置的保存点失效。回滚到某个保存点时，该保存点之后创建的保存点失效。

### 提交后保存点失效

```sql
CREATE TABLE sp_n7 (id INT);
INSERT INTO sp_n7 VALUES (1);
SAVEPOINT sp_n7_1;
COMMIT;
SELECT id FROM sp_n7;
DROP TABLE sp_n7;
```

### 释放保存点

下面的语句创建保存点后释放它，再提交当前事务：

```sql
CREATE TABLE sp_rel (id INT);
INSERT INTO sp_rel VALUES (1);
SAVEPOINT sp_rel1;
INSERT INTO sp_rel VALUES (2);
RELEASE SAVEPOINT sp_rel1;
COMMIT;
SELECT id FROM sp_rel ORDER BY id;
DROP TABLE sp_rel;
```
