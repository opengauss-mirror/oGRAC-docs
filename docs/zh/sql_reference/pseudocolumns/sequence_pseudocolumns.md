# 序列伪列

序列是可以生成顺序值的模式对象，常用于主键和唯一键。多个用户可以并发访问同一个序列。通过下列伪列引用序列值：

- `CURRVAL`：返回当前会话最近一次取得的序列值。
- `NEXTVAL`：递增序列并返回下一个值。

必须用序列名限定这两个伪列：

```
sequence.CURRVAL
sequence.NEXTVAL
```

访问其他用户模式下的序列时，需要对该序列具备相应查询权限，并写成：

```
schema.sequence.CURRVAL
schema.sequence.NEXTVAL
```

创建序列、起始值和步长见 [CREATE SEQUENCE](../statements/create_sequence.md)。

## 使用位置

可以在下列位置使用 `CURRVAL` 和 `NEXTVAL`：

- 顶层 `SELECT` 的选择列表。该查询可以带 `DISTINCT`，`ORDER BY` 也可以使用列位置。
- `INSERT` 语句中子查询的选择列表
- `INSERT` 的 `VALUES` 子句
- `UPDATE` 的 `SET` 子句
- `MERGE` 的更新子句或插入子句
- `CREATE TABLE AS SELECT` 的选择列表

## 限制

不能在下列位置使用 `CURRVAL` 和 `NEXTVAL`：

- `DELETE`、`SELECT` 或 `UPDATE` 的子查询
- 视图查询
- 带 `GROUP BY` 的 `SELECT`
- `SELECT` 的 `HAVING` 子句
- 与 `UNION`、`UNION ALL`、`INTERSECT`、`MINUS`、`EXCEPT` 组合的 `SELECT`
- `SELECT` 的 `WHERE` 子句
- `ORDER BY` 中直接写出的序列伪列
- `CHECK` 约束条件

## 使用方法

创建序列时可以定义初始值和增量。当前会话第一次引用 `NEXTVAL` 时，返回序列的初始值。之后每次引用 `NEXTVAL`，序列按定义的增量前进，并返回新值。`CURRVAL` 始终返回当前会话最近一次 `NEXTVAL` 得到的值。

在当前会话中第一次使用某个序列的 `CURRVAL` 之前，必须先用 `NEXTVAL` 初始化该序列。

同一条 SQL 语句中，序列按下列规则递增：

- 顶层 `SELECT` 每返回一行，序列递增一次。
- `INSERT ... SELECT` 的子查询每返回一行，序列递增一次。
- `UPDATE` 每更新一行，序列递增一次。
- 带 `VALUES` 子句的每条 `INSERT` 语句，序列递增一次。
- `MERGE` 每处理一行匹配更新或插入，序列递增一次。
- `CREATE TABLE AS SELECT` 每写入一行，序列递增一次。

同一条语句中多次引用同一个 `NEXTVAL` 时，序列只递增一次，各处返回相同值。同一语句中同时引用 `CURRVAL` 和 `NEXTVAL` 时，二者返回相同值。

### 查找序列的下一个值

```sql
CREATE SEQUENCE seq_pseudo START WITH 1;
SELECT seq_pseudo.NEXTVAL FROM SYS_DUMMY;
SELECT seq_pseudo.CURRVAL FROM SYS_DUMMY;
SELECT seq_pseudo.NEXTVAL, seq_pseudo.NEXTVAL, seq_pseudo.CURRVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_pseudo;
```

第一次 `NEXTVAL` 返回 1。随后 `CURRVAL` 仍返回 1。同一条选择列表中的两个 `NEXTVAL` 和 `CURRVAL` 都返回 2。

### 把序列值插入表

```sql
CREATE SEQUENCE seq_emp START WITH 1;
CREATE TABLE emp_seq_demo (id INT, name VARCHAR2(20));
INSERT INTO emp_seq_demo VALUES (seq_emp.NEXTVAL, 'John');
SELECT * FROM emp_seq_demo;
DROP TABLE emp_seq_demo;
DROP SEQUENCE seq_emp;
```

### 重复使用序列的当前值

把序列值写入主表后，可以在同一会话中用 `CURRVAL` 把同一编号写入明细表：

```sql
CREATE SEQUENCE seq_order START WITH 100;
CREATE TABLE order_demo (order_id INT, customer_id INT);
CREATE TABLE order_item_demo (order_id INT, line_id INT, product_id INT);
INSERT INTO order_demo VALUES (seq_order.NEXTVAL, 10);
INSERT INTO order_item_demo VALUES (seq_order.CURRVAL, 1, 101);
INSERT INTO order_item_demo VALUES (seq_order.CURRVAL, 2, 102);
SELECT * FROM order_demo;
SELECT * FROM order_item_demo;
DROP TABLE order_item_demo;
DROP TABLE order_demo;
DROP SEQUENCE seq_order;
```
