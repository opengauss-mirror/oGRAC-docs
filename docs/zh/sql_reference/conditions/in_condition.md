# IN 条件

`IN` 是成员条件，判断一个值是否属于一组值或子查询结果。

```
expr [NOT] IN ( expr [, expr]... | subquery )
( expr [, expr]... ) [NOT] IN ( ( expr [, expr]... ) [, ...] | subquery )
```

左侧是单个表达式时，右侧使用单值列表或单列子查询。左侧是多个表达式时，右侧每一组的表达式个数和类型必须与左侧一致。表达式列表写法见 [表达式列表](../expressions/expression_lists.md)。

| 条件 | 运算 | 示例 |
| --- | --- | --- |
| `IN` | 等于列表或子查询中的某一个值，等价于 `= ANY` | `SELECT 1 FROM SYS_DUMMY WHERE 2 IN (1, 2, 3);` |
| `NOT IN` | 等价于 `!= ALL`。集合中任一成员为 `NULL` 时，结果为假或未知 | `SELECT 1 FROM SYS_DUMMY WHERE 4 NOT IN (1, 2, 3);` |

```sql
SELECT 1 FROM SYS_DUMMY WHERE 2 IN (1, 2, 3);
SELECT 1 FROM SYS_DUMMY WHERE 1 IN (SELECT 1 FROM SYS_DUMMY);
SELECT 1 FROM SYS_DUMMY WHERE (1, 'A') IN ((1, 'A'), (2, 'B'));
SELECT 1 FROM SYS_DUMMY WHERE 4 NOT IN (1, 2, 3);
```

`NOT IN` 列表中有 `NULL` 时，所有行的比较结果都会变成假或未知，查询不返回行。例如：

```sql
SELECT 1 FROM SYS_DUMMY WHERE 4 NOT IN (1, 2, NULL);
```

该条件相当于：

```
4 != 1 AND 4 != 2 AND 4 != NULL
```

第三个比较结果为未知，整个表达式为未知，因此不返回行。子查询形式的 `NOT IN` 尤其容易出现这种情况。

`NOT IN` 子查询没有返回任何行时，所有行都会返回：

```sql
SELECT 1 FROM SYS_DUMMY WHERE 4 NOT IN (SELECT 1 FROM SYS_DUMMY WHERE 1 = 2);
```

字符参数的 `IN` 比较区分大小写，并遵循字符比较规则。

## 按列过滤

`IN` 常用于按一组编号、名称或子查询结果过滤表中的行。

```sql
CREATE TABLE in_emp (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO in_emp VALUES (1, 'A', 10);
INSERT INTO in_emp VALUES (2, 'B', 20);
INSERT INTO in_emp VALUES (3, 'C', 30);
INSERT INTO in_emp VALUES (4, 'D', NULL);
SELECT id, name FROM in_emp WHERE dept_id IN (10, 20) ORDER BY id;
SELECT id, name FROM in_emp WHERE name IN ('A', 'C') ORDER BY id;
SELECT id, name FROM in_emp WHERE (id, dept_id) IN ((1, 10), (3, 30)) ORDER BY id;
SELECT id FROM in_emp WHERE dept_id NOT IN (10, 20) ORDER BY id;
DROP TABLE in_emp;
```

`dept_id IN (10, 20)` 返回部门 10 和 20 的行。`dept_id` 为空的行不返回。`dept_id NOT IN (10, 20)` 返回部门 30 的行，空值行也不返回。

子查询形式的 `IN` 和 `NOT IN`：

```sql
CREATE TABLE in_dept (dept_id INT);
CREATE TABLE in_emp2 (id INT, dept_id INT);
INSERT INTO in_dept VALUES (10);
INSERT INTO in_dept VALUES (20);
INSERT INTO in_emp2 VALUES (1, 10);
INSERT INTO in_emp2 VALUES (2, 30);
INSERT INTO in_emp2 VALUES (3, NULL);
SELECT id FROM in_emp2 WHERE dept_id IN (SELECT dept_id FROM in_dept);
SELECT id FROM in_emp2 WHERE dept_id NOT IN (SELECT dept_id FROM in_dept);
DROP TABLE in_emp2;
DROP TABLE in_dept;
```

第一条查询返回 `id = 1`。第二条查询中，子查询没有 `NULL`，因此返回 `id = 2`；`dept_id` 为空的行仍不返回。

## 使用限制

- `IN` 列表中的表达式类型必须兼容。
- 任一比较值为 `NULL` 时，结果可能为未知。
- `NOT IN` 列表中出现 `NULL` 时，结果可能为未知，对应行不会返回。
- 列表过长时，优先改写成子查询。

## 字符列表

```sql
CREATE TABLE in_ch (id INT, name VARCHAR2(20));
INSERT INTO in_ch VALUES (1, 'A');
INSERT INTO in_ch VALUES (2, 'B');
INSERT INTO in_ch VALUES (3, 'C');
SELECT id FROM in_ch WHERE name IN ('A', 'C') ORDER BY id;
DROP TABLE in_ch;
```

`IN` 列表中的值类型必须与左侧表达式兼容。
