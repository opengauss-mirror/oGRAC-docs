# EXPLAIN PLAN

## 用途

使用 `EXPLAIN PLAN` 显示数据库执行指定 SQL 语句时采用的执行计划。该语句不执行被分析的语句本身。

输出包含操作符、对象名、估计行数和代价。

## 前提条件

对语句涉及的对象需要相应访问权限。如果语句访问视图，还需要访问该视图所基于的表和视图。

## 语法

```
explain_plan ::=
  EXPLAIN [PLAN FOR] statement
```

## 语义

### PLAN FOR

`PLAN FOR` 可以省略。`EXPLAIN statement` 与 `EXPLAIN PLAN FOR statement` 显示同类执行计划。

### statement

指定要分析的语句。可以是 `SELECT`、`INSERT`、`UPDATE`、`DELETE`、`MERGE`、`REPLACE`，也可以是 `CREATE TABLE`、`CREATE INDEX` 或 `CREATE INDEXCLUSTER`。计划直接显示在客户端。`EXPLAIN` 不执行被分析的语句。

### 输出

输出包含操作符、对象名、估计行数和代价。显示格式由会话参数 `PLAN_DISPLAY_FORMAT` 决定，见 [ALTER SESSION](alter_session.md)。查看未加 Hint 的计划后，再决定是否使用 Hint。Hint 写法见 [Hints](../basic_elements/comments.md#hints)。

`EXPLAIN PLAN` 不修改数据。统计信息过旧时，估计行数和代价可能偏离实际执行。收集统计信息见 [ANALYZE](analyze.md)。

## 示例

### 查看查询执行计划

下面的语句显示查询 `SYS_DUMMY` 的执行计划：

```sql
EXPLAIN PLAN FOR SELECT dummy FROM SYS_DUMMY;
```

### 查看更新语句的执行计划

下面的语句显示更新语句的执行计划，不执行该更新：

```sql
CREATE TABLE ep_emp (id INT, salary NUMBER);
INSERT INTO ep_emp VALUES (1, 100);
EXPLAIN PLAN FOR UPDATE ep_emp SET salary = salary * 1.1 WHERE id = 1;
DROP TABLE ep_emp;
```

### 查看 REPLACE 语句的执行计划

下面的语句显示 `REPLACE` 的执行计划，不执行该替换：

```sql
CREATE TABLE ep_repl (id INT PRIMARY KEY, v INT);
EXPLAIN PLAN FOR REPLACE INTO ep_repl (id, v) VALUES (1, 10);
DROP TABLE ep_repl;
```

### 查看带过滤条件的查询计划

下面的语句显示按工资过滤时的执行计划。计划中可以看到表访问方式和过滤谓词：

```sql
CREATE TABLE ep_emp (id INT, salary NUMBER);
INSERT INTO ep_emp VALUES (1, 100);
EXPLAIN PLAN FOR SELECT id FROM ep_emp WHERE salary >= 100;
DROP TABLE ep_emp;
```

## 使用限制

- 该语句不执行被分析的语句本身。
- 对语句涉及的对象需要相应访问权限。
- 统计信息过旧时，估计行数和代价可能偏离实际执行。

### 查看连接查询的执行计划

```sql
CREATE TABLE ep_a (id INT, dept_id INT);
CREATE TABLE ep_b (dept_id INT, dname VARCHAR2(20));
INSERT INTO ep_a VALUES (1, 10);
INSERT INTO ep_b VALUES (10, '销售');
EXPLAIN PLAN FOR
SELECT a.id, b.dname FROM ep_a a JOIN ep_b b ON a.dept_id = b.dept_id;
DROP TABLE ep_a;
DROP TABLE ep_b;
```

### 查看带过滤条件的计划

```sql
CREATE TABLE ep_q (id INT, name VARCHAR2(20));
INSERT INTO ep_q VALUES (1, 'A');
EXPLAIN PLAN FOR SELECT id, name FROM ep_q WHERE id = 1;
DROP TABLE ep_q;
```

`EXPLAIN PLAN` 显示优化器选择的执行计划，不执行原查询，也不改变表数据。

### 查看带排序的计划

```sql
CREATE TABLE ep_ord (id INT, name VARCHAR2(20));
INSERT INTO ep_ord VALUES (1, 'A');
EXPLAIN PLAN FOR SELECT id, name FROM ep_ord ORDER BY id;
DROP TABLE ep_ord;
```

### 查看计划不会执行查询改写业务数据

`EXPLAIN PLAN` 生成执行计划，不修改被解释语句访问的表数据。

```sql
CREATE TABLE exp_t4 (id INT, name VARCHAR2(20));
INSERT INTO exp_t4 VALUES (1, 'A');
EXPLAIN PLAN FOR SELECT id, name FROM exp_t4 WHERE id = 1;
SELECT id, name FROM exp_t4;
DROP TABLE exp_t4;
```

### 执行计划用于查看访问路径

`EXPLAIN PLAN` 生成执行计划，不修改被解释语句访问的表数据。收集统计信息见 [ANALYZE](analyze.md)。

### 解释计划后原表数据不变

```sql
CREATE TABLE exp_n7 (id INT);
INSERT INTO exp_n7 VALUES (1);
EXPLAIN PLAN FOR SELECT id FROM exp_n7 WHERE id = 1;
SELECT COUNT(*) FROM exp_n7;
DROP TABLE exp_n7;
```

### 省略 PLAN FOR

```sql
EXPLAIN SELECT dummy FROM SYS_DUMMY;
```

### 查看 DML 和建表、建索引计划

```sql
CREATE TABLE exp_dml13 (id INT, v INT);
EXPLAIN INSERT INTO exp_dml13 VALUES (1, 10);
EXPLAIN UPDATE exp_dml13 SET v = 11 WHERE id = 1;
EXPLAIN DELETE FROM exp_dml13 WHERE id = 1;
EXPLAIN CREATE TABLE exp_ct13 (id INT);
EXPLAIN CREATE INDEX exp_idx13 ON exp_dml13 (id);
EXPLAIN CREATE INDEXCLUSTER (INDEX exp_ic13 ON exp_dml13 (id) PARALLEL 2);
DROP TABLE exp_dml13;
```

### 查看 MERGE 语句的执行计划

```sql
CREATE TABLE exp_m14t (id INT PRIMARY KEY, v INT);
CREATE TABLE exp_m14s (id INT PRIMARY KEY, v INT);
EXPLAIN MERGE INTO exp_m14t t
USING exp_m14s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v;
DROP TABLE exp_m14t;
DROP TABLE exp_m14s;
```
