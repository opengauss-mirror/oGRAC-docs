# 层次查询

表中保存层次数据时，可以用层次查询按层次顺序返回行。

```
[START WITH condition] CONNECT BY [NOCYCLE] condition
| CONNECT BY [NOCYCLE] condition [START WITH condition]
```

`condition` 可以是 [条件](../conditions/about_sql_conditions.md) 中描述的任意条件。

- `START WITH` 指定层次的根行。省略时，表中每一行都作为根行。
- `CONNECT BY` 指定父行与子行的关系。
- `NOCYCLE` 允许数据存在环时继续返回结果。配合 [CONNECT_BY_ISCYCLE](../pseudocolumns/hierarchical_query_pseudocolumns.md) 可以标出成环的行。
- `START WITH` 可以写在 `CONNECT BY` 之前，也可以写在 `CONNECT BY` 之后。两种顺序返回相同的层次结果。

`CONNECT BY` 条件中至少有一个表达式要用 `PRIOR` 限定，用来引用父行。例如：

```
PRIOR expr = expr
expr = PRIOR expr
```

`CONNECT BY` 条件由多个条件组成时，至少有一个条件需要 `PRIOR`，也可以写多个 `PRIOR` 条件。例如：

```
CONNECT BY name != 'King' AND PRIOR emp_id = manager_id
CONNECT BY PRIOR emp_id = manager_id AND PRIOR deptno = deptno
```

`PRIOR` 是一元操作符，优先级与一元 `+`、`-` 相同。它计算当前行的父行上紧随其后的表达式。`PRIOR` 可以写在等号任意一侧。`CONNECT BY` 中也可以使用等号以外的操作符，但这类条件可能形成循环。此时数据库在执行时检测到循环并报错。

`CONNECT BY` 条件和 `PRIOR` 表达式都可以写成不相关子查询。`PRIOR` 表达式不能引用序列的 `CURRVAL` 或 `NEXTVAL`。

选择列表中还可以用 `CONNECT_BY_ROOT` 限定一列，返回当前行所属层次的根行对应列值。详见 [层次查询操作符](../operators/hierarchical_query_operators.md)。

处理顺序如下：

1. 如果存在连接，先计算连接，无论连接写在 `FROM` 还是 `WHERE` 中。
2. 计算 `CONNECT BY` 条件。
3. 计算其余 `WHERE` 条件。

随后按下列步骤形成层次：

1. 选择满足 `START WITH` 的根行。省略 `START WITH` 时，表中每一行都作为根行。
2. 选择每个根行的子行。子行必须相对某个根行满足 `CONNECT BY` 条件。
3. 继续选择后续各层子行。数据库始终相对当前父行计算 `CONNECT BY` 条件。
4. 如果查询包含不构成连接的 `WHERE` 条件，再按行过滤不满足条件的行。过滤某一行时，不会同时去掉它的子行。
5. 按层次顺序返回行。子行出现在父行之后。

查找某个父行的子行时，数据库对父行计算 `CONNECT BY` 条件中的 `PRIOR` 表达式，再对表中每一行计算另一个表达式。条件为真的行就是该父行的子行。`CONNECT BY` 条件还可以包含其他条件，进一步限制选出的行。

`CONNECT BY` 形成环且未指定 `NOCYCLE` 时，语句报错。环表示某一行既是另一行的祖先，又是它的后代。层次深度不能超过 256。

层次查询中不要用普通 `ORDER BY` 或 `GROUP BY` 破坏层次顺序。需要排列同一父行下的兄弟行时，使用 `ORDER SIBLINGS BY`。详见 [SELECT](../statements/select.md)。

## 层次查询示例

下面的示例使用员工层次表：

```sql
CREATE TABLE emp_tree (emp_id INT, manager_id INT, name VARCHAR2(20), deptno INT);
INSERT INTO emp_tree VALUES (1, NULL, 'King', 10);
INSERT INTO emp_tree VALUES (2, 1, 'A', 10);
INSERT INTO emp_tree VALUES (3, 1, 'B', 20);
INSERT INTO emp_tree VALUES (4, 2, 'C', 10);
```

### CONNECT BY

下面的语句用 `CONNECT BY` 定义员工与经理的关系。省略 `START WITH` 时，每一行都作为根行，因此同一员工可能出现多次：

```sql
SELECT emp_id, name, manager_id
FROM emp_tree
CONNECT BY PRIOR emp_id = manager_id;
```

### LEVEL

下面的语句用 `LEVEL` 显示层次深度。根行是 1，其子行是 2，依此类推：

```sql
SELECT emp_id, name, manager_id, LEVEL
FROM emp_tree
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
```

`START WITH` 也可以写在 `CONNECT BY` 之后：

```sql
SELECT emp_id, name, manager_id, LEVEL
FROM emp_tree
CONNECT BY PRIOR emp_id = manager_id
START WITH manager_id IS NULL;
```

### START WITH 和 ORDER SIBLINGS BY

下面的语句用 `START WITH` 指定根行，并用 `ORDER SIBLINGS BY` 在保持层次的前提下排列兄弟行：

```sql
SELECT name, emp_id, manager_id, LEVEL
FROM emp_tree
START WITH emp_id = 1
CONNECT BY PRIOR emp_id = manager_id
ORDER SIBLINGS BY name;
```

普通 `ORDER BY` 会按指定表达式重排全部结果行，不再保持层次顺序：

```sql
SELECT name, LEVEL
FROM emp_tree
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id
ORDER BY name;
```

### WHERE 过滤

`WHERE` 写在 `START WITH` 和 `CONNECT BY` 之前。下面的语句去掉 `A` 后，仍返回 `A` 的子行 `C`：

```sql
SELECT name, LEVEL
FROM emp_tree
WHERE name != 'A'
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
```

### 环和 NOCYCLE

把根行的经理改成其后代后，数据成环。未指定 `NOCYCLE` 时，语句报错：

```sql
UPDATE emp_tree SET manager_id = 4 WHERE emp_id = 1;

SELECT name, LEVEL, SYS_CONNECT_BY_PATH(name, '/') AS path
FROM emp_tree
START WITH emp_id = 1
CONNECT BY PRIOR emp_id = manager_id;
```

指定 `NOCYCLE` 后，查询继续返回结果。`NOCYCLE` 也可以和写在后面的 `START WITH` 一起使用。`CONNECT_BY_ISCYCLE` 标出成环的行：

```sql
SELECT name, CONNECT_BY_ISCYCLE, LEVEL, SYS_CONNECT_BY_PATH(name, '/') AS path
FROM emp_tree
START WITH emp_id = 1
CONNECT BY NOCYCLE PRIOR emp_id = manager_id;
SELECT name, LEVEL
FROM emp_tree
CONNECT BY NOCYCLE PRIOR emp_id = manager_id
START WITH emp_id = 1;
```

后续示例继续使用原来的层次，先恢复根行：

```sql
UPDATE emp_tree SET manager_id = NULL WHERE emp_id = 1;
```

### CONNECT_BY_ISLEAF

叶子行的 `CONNECT_BY_ISLEAF` 为 1。下面的语句只返回叶子：

```sql
SELECT name, CONNECT_BY_ISLEAF AS is_leaf
FROM emp_tree
WHERE CONNECT_BY_ISLEAF = 1
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
```

### CONNECT_BY_ROOT

下面的语句返回部门 10 中每个员工、该员工在层次中的上级、相隔层数和路径。`CONNECT BY` 会从每个满足 `WHERE` 的行向上展开，因此同一员工可能对应多个上级：

```sql
SELECT name, CONNECT_BY_ROOT name AS manager, LEVEL - 1 AS pathlen,
       SYS_CONNECT_BY_PATH(name, '/') AS path
FROM emp_tree
WHERE LEVEL > 1 AND deptno = 10
CONNECT BY PRIOR emp_id = manager_id;
```

需要先按层次展开再聚合时，把层次查询放进子查询，再在外层使用 `GROUP BY`：

```sql
SELECT name, SUM(emp_id) AS total_id
FROM (
  SELECT CONNECT_BY_ROOT name AS name, emp_id
  FROM emp_tree
  WHERE deptno = 10
  CONNECT BY PRIOR emp_id = manager_id
)
GROUP BY name
ORDER BY name;
```

```sql
DROP TABLE emp_tree;
```

层次查询伪列见 [层次查询伪列](../pseudocolumns/hierarchical_query_pseudocolumns.md)。层次查询操作符见 [层次查询操作符](../operators/hierarchical_query_operators.md)。路径函数见 [SYS_CONNECT_BY_PATH](../functions/sys_connect_by_path.md)。
