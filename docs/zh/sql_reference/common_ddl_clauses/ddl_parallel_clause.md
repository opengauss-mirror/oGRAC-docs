# 并行子句

并行子句指定创建或重建索引时使用的并行度。

## 语法

```
parallel_clause ::=
  PARALLEL integer
```

## 用途

可以在下列语句中使用并行子句：

- [CREATE INDEX](../statements/create_index.md)：按指定并行度创建索引。
- [ALTER INDEX](../statements/alter_index.md) 的 `REBUILD` 子句：按指定并行度重建索引。
- [CREATE INDEXCLUSTER](../statements/create_indexcluster.md)：为分区表批量创建索引时指定并行度。
- 约束子句中的 `USING INDEX`：为主键或唯一约束对应的索引指定并行度。表级主键或唯一约束后面也可以直接写 `PARALLEL integer`。

## 语义

### integer

并行度。创建索引时取值范围为 1 到 48。重建索引时取值范围为 1 到 64。省略时按默认并行方式执行。

协调节点模式下不能创建并行索引。并行度只影响创建或重建过程，不改变索引的逻辑结果。

## 示例

### 并行创建并重建索引

```sql
CREATE TABLE par_demo (id INT, name VARCHAR2(20));
CREATE INDEX par_demo_id ON par_demo (id) PARALLEL 2;
ALTER INDEX par_demo_id REBUILD PARALLEL 2;
DROP TABLE par_demo;
```

### 并行创建唯一索引

```sql
CREATE TABLE par_uniq (id INT);
CREATE UNIQUE INDEX par_uniq_id ON par_uniq (id) PARALLEL 2;
DROP TABLE par_uniq;
```

### 并行创建后查询

并行度只影响创建过程。创建完成后，仍按普通方式查询：

```sql
CREATE TABLE par_q (id INT, name VARCHAR2(20));
CREATE INDEX par_q_id ON par_q (id) PARALLEL 2;
INSERT INTO par_q VALUES (1, 'A');
SELECT name FROM par_q WHERE id = 1;
DROP TABLE par_q;
```

### 并行创建复合索引

```sql
CREATE TABLE par_comp (dept_id INT, name VARCHAR2(20));
CREATE INDEX par_comp_dn ON par_comp (dept_id, name) PARALLEL 2;
INSERT INTO par_comp VALUES (10, 'A');
SELECT name FROM par_comp WHERE dept_id = 10;
DROP TABLE par_comp;
```

并行度只影响创建过程。协调节点模式下不能创建并行索引。重建索引时的并行度范围见上文语义说明。

### 使用限制

- 创建索引时，并行度取值 1 到 48。
- 重建索引时，并行度取值 1 到 64。
- 协调节点模式下不能创建并行索引。
- 并行度只影响创建或重建过程，不改变索引的逻辑结果。

### 并行度边界

创建索引时，并行度取值 1 到 48。重建索引时，并行度取值 1 到 64。并行度只影响创建或重建过程，不改变索引的逻辑结果。

```sql
CREATE TABLE par_b (id INT);
CREATE INDEX par_b_id ON par_b (id) PARALLEL 1;
ALTER INDEX par_b_id REBUILD PARALLEL 1;
DROP TABLE par_b;
```

### 并行度为 1 时仍可创建索引

```sql
CREATE TABLE par_one (id INT);
CREATE INDEX par_one_id ON par_one (id) PARALLEL 1;
DROP TABLE par_one;
```

并行度只影响创建过程，不改变索引的逻辑结果。
