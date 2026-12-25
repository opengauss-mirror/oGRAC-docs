# 复合条件

复合条件由其他条件组合而成。可以用括号改变计算顺序，也可以用 `NOT`、`AND`、`OR` 把多个条件连成一个条件。

```
(condition)
NOT condition
condition AND condition
condition OR condition
```

`NOT`、`AND` 和 `OR` 的真值规则见 [逻辑条件](logical_conditions.md)。条件优先级见 [关于 SQL 条件](about_sql_conditions.md)。

## 括号

括号把内部条件当作一个整体。没有括号时，`AND` 先于 `OR` 计算。需要先计算 `OR` 时，必须加括号。

```sql
SELECT 1 FROM SYS_DUMMY WHERE (1 = 2 OR 3 = 3) AND 4 = 4;
SELECT 1 FROM SYS_DUMMY WHERE 1 = 2 OR 3 = 3 AND 4 = 4;
```

第一条语句先计算括号内的 `OR`，结果为真。第二条语句先计算 `3 = 3 AND 4 = 4`，再与 `1 = 2` 做 `OR`，结果也为真。两条语句的计算顺序不同，换一组比较值后结果可能不同。

## NOT

`NOT` 对后续条件取反。后续条件为真时，`NOT` 结果为假；为假时，结果为真；为未知时，结果仍为未知。

```sql
SELECT 1 FROM SYS_DUMMY WHERE NOT (1 = 2);
SELECT 1 FROM SYS_DUMMY WHERE NOT (NULL = 1);
```

`NULL = 1` 为未知，`NOT (NULL = 1)` 仍为未知，因此第二条语句不返回行。

## AND 和 OR

`AND` 要求两侧都为真。`OR` 要求至少一侧为真。一侧为未知时，结果按三值逻辑计算，不一定是未知。例如，`FALSE AND UNKNOWN` 为假，`TRUE OR UNKNOWN` 为真。

```sql
SELECT 1 FROM SYS_DUMMY WHERE NOT (1 = 2) AND (3 > 2 OR 4 < 1);
SELECT 1 FROM SYS_DUMMY WHERE 1 = 1 AND NULL = 1;
SELECT 1 FROM SYS_DUMMY WHERE 1 = 1 OR NULL = 1;
```

第二条语句中，`1 = 1` 为真，`NULL = 1` 为未知，`AND` 结果为未知，不返回行。第三条语句中，`OR` 的一侧为真，整个条件为真，返回一行。

## 使用位置

复合条件可以出现在 `WHERE`、`HAVING`、`START WITH`、`CONNECT BY` 以及 `CASE` 的 `WHEN` 子句中。组合后的条件仍按真、假、未知三种结果过滤行。只有结果为真的行进入后续处理。

## 按列过滤

括号会改变 `AND` 和 `OR` 的组合结果。

```sql
CREATE TABLE cp_emp (id INT, dept_id INT, salary NUMBER);
INSERT INTO cp_emp VALUES (1, 10, 1000);
INSERT INTO cp_emp VALUES (2, 10, 2000);
INSERT INTO cp_emp VALUES (3, 20, 1500);
INSERT INTO cp_emp VALUES (4, 20, 800);
SELECT id FROM cp_emp
WHERE (dept_id = 10 OR salary < 1000) AND salary >= 800
ORDER BY id;
SELECT id FROM cp_emp
WHERE dept_id = 10 OR salary < 1000 AND salary >= 800
ORDER BY id;
SELECT dept_id
FROM cp_emp
GROUP BY dept_id
HAVING COUNT(*) >= 2 AND AVG(salary) >= 1200;
DROP TABLE cp_emp;
```

第一条查询先计算括号内的 `OR`，返回 `id` 为 1、2、4 的行。第二条查询先计算 `salary < 1000 AND salary >= 800`，再与 `dept_id = 10` 做 `OR`，返回 `id` 为 1、2、4 的行。换一组数据后，有无括号的结果可能不同。`HAVING` 示例返回平均工资不低于 1200 的部门。

## 使用限制

- 没有括号时，`AND` 先于 `OR` 计算。
- `NOT` 对未知取反后仍为未知。
- `FALSE AND UNKNOWN` 为假，`TRUE OR UNKNOWN` 为真。
- 只有结果为真的行进入后续处理。

## 在更新中使用复合条件

```sql
CREATE TABLE cp_upd (id INT, dept_id INT, salary NUMBER);
INSERT INTO cp_upd VALUES (1, 10, 1000);
INSERT INTO cp_upd VALUES (2, 20, 800);
UPDATE cp_upd SET salary = salary + 100 WHERE dept_id = 10 OR salary < 900;
SELECT id, salary FROM cp_upd ORDER BY id;
DROP TABLE cp_upd;
```

复合条件为真的行被更新。条件为假或未知的行保持不变。
