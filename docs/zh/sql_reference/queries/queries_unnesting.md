# 嵌套子查询的展开

子查询出现在父语句的 `WHERE` 子句中时，称为嵌套子查询。数据库计算带嵌套子查询的语句时，可能多次计算子查询部分，也可能因此错过更有效的访问路径或连接。

子查询展开把子查询体拆开并合并进包含它的语句，使优化器可以把两者放在一起考虑访问路径和连接。展开后，原来的嵌套关系可能变成连接或半连接，执行计划随之改变。

## 可以自动展开的子查询

优化器可以展开大多数子查询，但也有例外。例外包括层次子查询，以及包含 `ROWNUM` 伪列、集合操作符、嵌套聚合函数，或相关引用指向非直接外层查询块的子查询。

在没有上述限制时，优化器会自动展开部分嵌套子查询，包括：

- 不相关的 `IN` 子查询
- 不包含聚合函数或 `GROUP BY` 子句的 `IN`、`EXISTS` 相关子查询

展开是否发生，取决于语句结构、统计信息和优化器判断。同一条语句在统计信息变化后，计划可能不同。展开改变的是执行方式，不改变结果集语义。

## 用 Hint 控制展开

可以用 Hint 要求优化器展开更多类型的子查询，或阻止展开：

- 在子查询中指定 `UNNEST`，可以要求展开其他子查询。
- 在子查询中指定 `NO_UNNEST`，可以阻止展开。

Hint 写法见 [Hints](../basic_elements/comments.md#hints)。具体执行计划见 [EXPLAIN PLAN](../statements/explain_plan.md)。

```sql
SELECT dummy FROM SYS_DUMMY WHERE dummy IN (SELECT dummy FROM SYS_DUMMY);
SELECT dummy FROM SYS_DUMMY WHERE EXISTS (SELECT 1 FROM SYS_DUMMY);
SELECT /*+ UNNEST */ dummy FROM SYS_DUMMY WHERE dummy IN (SELECT dummy FROM SYS_DUMMY);
SELECT dummy FROM SYS_DUMMY WHERE dummy IN (SELECT /*+ NO_UNNEST */ dummy FROM SYS_DUMMY);
```

表查询中的写法相同：

```sql
CREATE TABLE un_dept (dept_id INT);
CREATE TABLE un_emp (id INT, dept_id INT);
INSERT INTO un_dept VALUES (10);
INSERT INTO un_dept VALUES (20);
INSERT INTO un_emp VALUES (1, 10);
INSERT INTO un_emp VALUES (2, 10);
SELECT dept_id FROM un_dept d
WHERE EXISTS (SELECT 1 FROM un_emp e WHERE e.dept_id = d.dept_id);
SELECT dept_id FROM un_dept d
WHERE dept_id IN (SELECT dept_id FROM un_emp);
SELECT /*+ UNNEST */ dept_id FROM un_dept d
WHERE dept_id IN (SELECT dept_id FROM un_emp);
SELECT dept_id FROM un_dept d
WHERE dept_id IN (SELECT /*+ NO_UNNEST */ dept_id FROM un_emp);
```

## 查看是否展开

需要确认子查询是否被展开时，先执行 `EXPLAIN PLAN`，再查看计划中是否还保留独立的子查询步骤。计划中如果仍出现针对子查询表的独立访问，并且谓词里还保留 `EXISTS` 或 `IN (SELECT ...)`，说明该子查询没有被展开。展开后，原来的嵌套关系通常会变成连接或半连接，计划中不再保留独立的子查询步骤。

`NO_UNNEST` 用来阻止展开。加上该 Hint 后，计划中通常仍能看到子查询步骤。`UNNEST` 用来要求展开。是否真正展开，仍取决于语句结构和优化器判断。

计划变化后，结果集语义应保持不变；如果结果变化，说明语句本身还有其他问题，不能只靠 Hint 修正。

```sql
EXPLAIN PLAN FOR
SELECT dept_id FROM un_dept d
WHERE EXISTS (SELECT 1 FROM un_emp e WHERE e.dept_id = d.dept_id);
EXPLAIN PLAN FOR
SELECT dept_id FROM un_dept d
WHERE dept_id IN (SELECT /*+ NO_UNNEST */ dept_id FROM un_emp);
DROP TABLE un_emp;
DROP TABLE un_dept;
```

收集统计信息后，同一条子查询的计划可能变化。统计信息收集见 [ANALYZE](../statements/analyze.md)。

下面的语句先收集统计信息，再查看默认展开方式下的执行计划：

```sql
CREATE TABLE un_q_dept (dept_id INT);
CREATE TABLE un_q_emp (id INT, dept_id INT);
INSERT INTO un_q_dept VALUES (10);
INSERT INTO un_q_emp VALUES (1, 10);
ANALYZE TABLE un_q_dept COMPUTE STATISTICS;
ANALYZE TABLE un_q_emp COMPUTE STATISTICS;
EXPLAIN PLAN FOR
SELECT dept_id FROM un_q_dept d
WHERE EXISTS (SELECT 1 FROM un_q_emp e WHERE e.dept_id = d.dept_id);
DROP TABLE un_q_emp;
DROP TABLE un_q_dept;
```

## 与连接的关系

展开后的 `EXISTS` 或 `IN` 子查询，执行计划中可能表现为半连接。半连接只判断外层行是否存在匹配，不把子查询中的重复匹配行放大到结果中。相关子查询的概念见 [子查询](queries_subqueries.md)。半连接和反连接的查询写法见 [连接](queries_joins.md)。

