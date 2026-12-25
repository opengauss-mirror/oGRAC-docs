# 层次查询操作符

`PRIOR` 和 `CONNECT_BY_ROOT` 只能用在层次查询中。层次查询写法见 [层次查询](../queries/queries_hierarchical.md)。

## PRIOR

在层次查询中，`CONNECT BY` 条件里至少有一个表达式要用 `PRIOR` 限定。`CONNECT BY` 条件由多个条件组成时，至少有一个条件需要 `PRIOR`，也可以写多个 `PRIOR` 条件。`PRIOR` 计算当前行的父行上紧随其后的表达式。

`PRIOR` 最常与等号一起比较列值。`PRIOR` 可以写在等号任意一侧。`PRIOR` 使数据库取父行中该列的值。`CONNECT BY` 中也可以使用等号以外的操作符，但这类条件可能在可能的组合中形成无限循环。此时数据库在执行时检测到循环并报错。

```sql
CREATE TABLE emp_tree (emp_id INT, manager_id INT);
INSERT INTO emp_tree VALUES (1, NULL);
INSERT INTO emp_tree VALUES (2, 1);
SELECT emp_id, manager_id
FROM emp_tree
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
SELECT emp_id, manager_id
FROM emp_tree
START WITH manager_id IS NULL
CONNECT BY manager_id = PRIOR emp_id;
SELECT emp_id, manager_id
FROM emp_tree
CONNECT BY PRIOR emp_id = manager_id
START WITH manager_id IS NULL;
DROP TABLE emp_tree;
```

两条 `CONNECT BY` 写法等价，都按“父行的 `emp_id` 等于子行的 `manager_id`”展开。`START WITH` 写在 `CONNECT BY` 之后时，层次展开结果相同。

## CONNECT_BY_ROOT

`CONNECT_BY_ROOT` 是一元操作符，只能用在层次查询中。用该操作符限定一列时，数据库返回当前行所属层次的根行对应列值。该操作符扩展了 `CONNECT BY [PRIOR]` 条件的用法。

不能在 `START WITH` 条件或 `CONNECT BY` 条件中使用 `CONNECT_BY_ROOT`。

```sql
CREATE TABLE emp_tree (emp_id INT, manager_id INT);
INSERT INTO emp_tree VALUES (1, NULL);
INSERT INTO emp_tree VALUES (2, 1);
INSERT INTO emp_tree VALUES (3, 2);
SELECT emp_id, CONNECT_BY_ROOT emp_id AS root_id
FROM emp_tree
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
DROP TABLE emp_tree;
```

层次查询还可以同时返回层级和根节点：

```sql
CREATE TABLE emp_tree2 (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO emp_tree2 VALUES (1, NULL, 'King');
INSERT INTO emp_tree2 VALUES (2, 1, 'A');
INSERT INTO emp_tree2 VALUES (3, 2, 'B');
SELECT emp_id, name, LEVEL, CONNECT_BY_ROOT name AS root_name
FROM emp_tree2
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
DROP TABLE emp_tree2;
```

## 按层级过滤

层次查询返回后，可以在外层按 `LEVEL` 过滤。下面的语句只返回第二层节点：

```sql
CREATE TABLE emp_tree3 (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO emp_tree3 VALUES (1, NULL, 'King');
INSERT INTO emp_tree3 VALUES (2, 1, 'A');
INSERT INTO emp_tree3 VALUES (3, 2, 'B');
SELECT emp_id, name
FROM (
  SELECT emp_id, name, LEVEL AS lvl
  FROM emp_tree3
  START WITH manager_id IS NULL
  CONNECT BY PRIOR emp_id = manager_id
)
WHERE lvl = 2;
DROP TABLE emp_tree3;
```

## 使用限制

- `PRIOR` 和 `CONNECT_BY_ROOT` 只能出现在层次查询的合法位置。
- `CONNECT BY` 条件中至少有一个表达式要用 `PRIOR` 限定。
- 层次深度不能超过 256。
- 数据存在环时，使用 `NOCYCLE`。

## 用 PRIOR 指定父子关系

```sql
CREATE TABLE hq_op (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO hq_op VALUES (1, NULL, 'King');
INSERT INTO hq_op VALUES (2, 1, 'A');
SELECT emp_id, name FROM hq_op START WITH manager_id IS NULL CONNECT BY PRIOR emp_id = manager_id ORDER BY emp_id;
DROP TABLE hq_op;
```

`CONNECT BY` 条件中至少有一个表达式要用 `PRIOR` 限定。
