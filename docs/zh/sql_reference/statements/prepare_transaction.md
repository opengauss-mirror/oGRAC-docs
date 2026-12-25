# PREPARE TRANSACTION

## 用途

使用 `PREPARE TRANSACTION` 把当前事务准备为两阶段提交的第一阶段。准备成功后，当前事务进入已准备状态，随后用 [COMMIT](commit.md) 的 `COMMIT PREPARED` 提交，或用 [ROLLBACK](rollback.md) 的 `ROLLBACK PREPARED` 回滚。

`PREPARE TRANSACTION` 用于需要先准备、再统一提交或回滚的事务。普通单阶段提交仍使用 `COMMIT`。

## 前提条件

- 当前会话中必须已经有未提交的事务修改。
- 事务标识必须符合规定格式。
- 准备成功后，该事务标识在提交或回滚完成前保持占用。

## 语法

```
prepare_transaction ::=
  PREPARE TRANSACTION xid
```

## 语义

### xid

事务标识。写成字符串，格式为：

```
format_id.global_transaction_id[.branch_id]
```

- `format_id`：格式编号，必须是数值。
- `global_transaction_id`：全局事务标识，使用十六进制字符。
- `branch_id`：分支标识，可选，使用十六进制字符。

例如 `'1.A1B2C3'` 和 `'1.D4E5F6.A1'` 都是合法写法。格式编号缺失、全局事务标识为空，或标识中出现非十六进制字符时，语句失败。

### 准备之后

`PREPARE TRANSACTION` 成功后，当前事务不再按普通未提交事务处理。需要用同一事务标识执行 `COMMIT PREPARED` 或 `ROLLBACK PREPARED` 结束该事务。待处理事务可以从 `SYS_PENDING_TRANS` 读取。

## 示例

### 准备后提交

下面的语句插入一行，准备事务，再提交已准备事务：

```sql
CREATE TABLE xa_prep (id INT);
INSERT INTO xa_prep VALUES (1);
PREPARE TRANSACTION '1.A1B2C3';
COMMIT PREPARED '1.A1B2C3';
SELECT id FROM xa_prep;
DROP TABLE xa_prep;
```

### 准备后回滚

下面的语句插入一行，准备事务，再回滚已准备事务：

```sql
CREATE TABLE xa_rb (id INT);
INSERT INTO xa_rb VALUES (1);
COMMIT;
INSERT INTO xa_rb VALUES (2);
PREPARE TRANSACTION '1.D4E5F6.A1';
ROLLBACK PREPARED '1.D4E5F6.A1';
SELECT id FROM xa_rb;
DROP TABLE xa_rb;
```

准备后回滚时，准备前尚未提交的修改被撤销。已经提交的行仍然保留。
