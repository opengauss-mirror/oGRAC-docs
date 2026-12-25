# 层次查询伪列

层次查询伪列只能用在层次查询中。定义层次关系必须使用 `CONNECT BY`。层次查询的子句和执行顺序见 [层次查询](../queries/queries_hierarchical.md)。

层次查询伪列包括：

- `CONNECT_BY_ISCYCLE`
- `CONNECT_BY_ISLEAF`
- `LEVEL`

没有 `CONNECT BY` 的查询不能使用这些伪列。下面的语句会报错：

```sql
SELECT LEVEL FROM SYS_DUMMY WHERE LEVEL <= 3;
```

## CONNECT_BY_ISCYCLE 伪列

当前行的某个子行同时又是它的祖先时，`CONNECT_BY_ISCYCLE` 返回 1，否则返回 0。

只有在 `CONNECT BY` 中指定了 `NOCYCLE` 时，才能使用该伪列。`NOCYCLE` 允许查询在数据存在环时仍返回结果。未指定 `NOCYCLE` 时使用该伪列，语句报错。数据成环且未指定 `NOCYCLE` 时，层次查询也会报错。

```sql
CREATE TABLE emp_cycle (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO emp_cycle VALUES (1, NULL, 'King');
INSERT INTO emp_cycle VALUES (2, 1, 'A');
INSERT INTO emp_cycle VALUES (3, 2, 'B');
INSERT INTO emp_cycle VALUES (4, 3, 'C');
INSERT INTO emp_cycle VALUES (3, 4, 'Loop');
SELECT emp_id, name, CONNECT_BY_ISCYCLE
FROM emp_cycle
START WITH emp_id = 1
CONNECT BY NOCYCLE PRIOR emp_id = manager_id;
DROP TABLE emp_cycle;
```

## CONNECT_BY_ISLEAF 伪列

当前行是 `CONNECT BY` 条件定义的树中的叶子时，`CONNECT_BY_ISLEAF` 返回 1，否则返回 0。叶子表示该行不能再按当前 `CONNECT BY` 条件展开出子行。

```sql
CREATE TABLE emp_tree (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO emp_tree VALUES (1, NULL, 'King');
INSERT INTO emp_tree VALUES (2, 1, 'A');
INSERT INTO emp_tree VALUES (3, 1, 'B');
INSERT INTO emp_tree VALUES (4, 2, 'C');
SELECT name, CONNECT_BY_ISLEAF AS is_leaf, LEVEL
FROM emp_tree
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
DROP TABLE emp_tree;
```

根行 `King` 和中间行 `A` 返回 0。叶子行 `B` 和 `C` 返回 1。

## LEVEL 伪列

对层次查询返回的每一行，`LEVEL` 返回该行在层次中的深度。根行是 1，根的子行是 2，依此类推。

- 根行是倒置树中最高的一行。
- 子行是任何非根行。
- 父行是任何拥有子行的行。
- 叶子行是任何没有子行的行。

可以用 `LEVEL` 生成连续整数，或限制层次深度：

```sql
SELECT LEVEL FROM SYS_DUMMY CONNECT BY LEVEL <= 3;
```

层次深度不能超过 256。需要按层次输出路径时，使用 [SYS_CONNECT_BY_PATH](../functions/sys_connect_by_path.md)。

```sql
CREATE TABLE emp_tree (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO emp_tree VALUES (1, NULL, 'King');
INSERT INTO emp_tree VALUES (2, 1, 'A');
INSERT INTO emp_tree VALUES (3, 1, 'B');
INSERT INTO emp_tree VALUES (4, 2, 'C');
SELECT LEVEL, name, SYS_CONNECT_BY_PATH(name, '/') AS path
FROM emp_tree
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
DROP TABLE emp_tree;
```

`WHERE` 中的 `LEVEL` 在层次展开之后过滤行。`CONNECT BY LEVEL <= 3` 限制继续展开的深度，二者作用位置不同。

## 返回层次深度

```sql
CREATE TABLE hq_lv (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO hq_lv VALUES (1, NULL, 'King');
INSERT INTO hq_lv VALUES (2, 1, 'A');
SELECT LEVEL, name FROM hq_lv START WITH manager_id IS NULL CONNECT BY PRIOR emp_id = manager_id ORDER BY emp_id;
DROP TABLE hq_lv;
```

`LEVEL` 返回当前行在层次中的深度。根行的 `LEVEL` 为 1。
