# EXISTS 条件

`EXISTS` 判断子查询是否返回行。

```
EXISTS (subquery)
NOT EXISTS (subquery)
```

| 条件 | 运算 | 示例 |
| --- | --- | --- |
| `EXISTS` | 子查询至少返回一行时为真 | `SELECT 1 FROM SYS_DUMMY WHERE EXISTS (SELECT 1 FROM SYS_DUMMY);` |
| `NOT EXISTS` | 子查询没有返回行时为真 | `SELECT 1 FROM SYS_DUMMY WHERE NOT EXISTS (SELECT 1 FROM SYS_DUMMY WHERE 1 = 2);` |

## EXISTS

`EXISTS (subquery)` 在子查询至少返回一行时为真，没有返回行时为假。该条件不会得到未知。

`EXISTS` 只关心子查询是否有行，不关心子查询选择列表返回什么值。因此子查询常写成 `SELECT 1` 或 `SELECT *`。子查询选择列表中的 `NULL` 不影响 `EXISTS` 的结果。

```sql
SELECT 1 FROM SYS_DUMMY WHERE EXISTS (SELECT 1 FROM SYS_DUMMY);
SELECT 1 FROM SYS_DUMMY WHERE EXISTS (SELECT 1 FROM SYS_DUMMY WHERE 1 = 2);
SELECT 1 FROM SYS_DUMMY WHERE EXISTS (SELECT NULL FROM SYS_DUMMY);
```

第一条和第三条语句返回一行。第二条语句不返回行。

## NOT EXISTS

`NOT EXISTS (subquery)` 在子查询没有返回行时为真，至少返回一行时为假。

```sql
SELECT 1 FROM SYS_DUMMY WHERE NOT EXISTS (SELECT 1 FROM SYS_DUMMY WHERE 1 = 2);
SELECT 1 FROM SYS_DUMMY WHERE NOT EXISTS (SELECT 1 FROM SYS_DUMMY);
```

## 相关子查询

`EXISTS` 经常与相关子查询一起使用。外层每处理一行，子查询按该行的值判断是否存在匹配行。

```sql
CREATE TABLE dept_demo (dept_id INT);
CREATE TABLE emp_demo (dept_id INT);
INSERT INTO dept_demo VALUES (10);
INSERT INTO dept_demo VALUES (20);
INSERT INTO emp_demo VALUES (10);
SELECT dept_id
FROM dept_demo d
WHERE EXISTS (
  SELECT 1 FROM emp_demo e WHERE d.dept_id = e.dept_id
);
SELECT dept_id
FROM dept_demo d
WHERE NOT EXISTS (
  SELECT 1 FROM emp_demo e WHERE d.dept_id = e.dept_id
);
DROP TABLE emp_demo;
DROP TABLE dept_demo;
```

第一条查询返回有员工的部门。第二条查询返回没有员工的部门。相关子查询的用法见 [子查询](../queries/queries_subqueries.md)。

## 与 IN 的差别

`EXISTS` 判断子查询是否有行。`IN` 判断某个值是否属于子查询结果。子查询结果中有 `NULL` 时，`NOT IN` 可能不返回任何行；`NOT EXISTS` 不受这种空值影响。`IN` 的空值规则见 [IN 条件](in_condition.md)。

## 在更新中使用 EXISTS

`EXISTS` 也可以出现在 `UPDATE` 的 `WHERE` 中。下面的语句只更新存在匹配部门的员工：

```sql
CREATE TABLE ex_dept (dept_id INT);
CREATE TABLE ex_emp (id INT, dept_id INT, name VARCHAR2(20));
INSERT INTO ex_dept VALUES (10);
INSERT INTO ex_emp VALUES (1, 10, 'A');
INSERT INTO ex_emp VALUES (2, 20, 'B');
UPDATE ex_emp SET name = 'A1'
WHERE EXISTS (SELECT 1 FROM ex_dept d WHERE d.dept_id = ex_emp.dept_id);
SELECT id, name FROM ex_emp ORDER BY id;
DROP TABLE ex_emp;
DROP TABLE ex_dept;
```

## 使用限制

- `EXISTS` 只判断子查询是否返回行，不关心返回哪些列。
- 子查询返回至少一行时，`EXISTS` 为真。
- 子查询不返回行时，`EXISTS` 为假。
- `NOT EXISTS` 在子查询不返回行时为真。
