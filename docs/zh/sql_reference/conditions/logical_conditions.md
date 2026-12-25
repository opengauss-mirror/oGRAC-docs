# 逻辑条件

逻辑条件组合两个条件，或对一个条件取反。

| 条件 | 运算 |
| --- | --- |
| `NOT` | 后续条件为假时返回真；为真时返回假；为未知时仍为未知。 |
| `AND` | 两个条件都为真时返回真；任一为假时返回假；否则返回未知。 |
| `OR` | 任一条件为真时返回真；两个都为假时返回假；否则返回未知。 |

## NOT 真值表

| 输入 | `TRUE` | `FALSE` | `UNKNOWN` |
| --- | --- | --- | --- |
| `NOT` | `FALSE` | `TRUE` | `UNKNOWN` |

```sql
SELECT 1 FROM SYS_DUMMY WHERE NOT (1 IS NULL);
SELECT 1 FROM SYS_DUMMY WHERE NOT (2 BETWEEN 1 AND 3);
```

## AND 真值表

| `AND` | `TRUE` | `FALSE` | `UNKNOWN` |
| --- | --- | --- | --- |
| `TRUE` | `TRUE` | `FALSE` | `UNKNOWN` |
| `FALSE` | `FALSE` | `FALSE` | `FALSE` |
| `UNKNOWN` | `UNKNOWN` | `FALSE` | `UNKNOWN` |

`AND` 的一侧为假时，整个条件为假，即使另一侧为未知。

```sql
SELECT 1 FROM SYS_DUMMY WHERE 1 = 1 AND 2 = 2;
```

## OR 真值表

| `OR` | `TRUE` | `FALSE` | `UNKNOWN` |
| --- | --- | --- | --- |
| `TRUE` | `TRUE` | `TRUE` | `TRUE` |
| `FALSE` | `TRUE` | `FALSE` | `UNKNOWN` |
| `UNKNOWN` | `TRUE` | `UNKNOWN` | `UNKNOWN` |

`OR` 的一侧为真时，整个条件为真，即使另一侧为未知。

```sql
SELECT 1 FROM SYS_DUMMY WHERE 1 = 2 OR 2 = 2;
```

## 按列过滤

逻辑条件常用于组合多个列条件。

```sql
CREATE TABLE lg_emp (id INT, dept_id INT, salary NUMBER, comm NUMBER);
INSERT INTO lg_emp VALUES (1, 10, 1000, NULL);
INSERT INTO lg_emp VALUES (2, 10, 2000, 100);
INSERT INTO lg_emp VALUES (3, 20, 1500, 200);
INSERT INTO lg_emp VALUES (4, 20, 800, NULL);
SELECT id FROM lg_emp WHERE dept_id = 10 AND salary >= 1500;
SELECT id FROM lg_emp WHERE dept_id = 10 OR salary < 1000 ORDER BY id;
SELECT id FROM lg_emp WHERE NOT (dept_id = 20) ORDER BY id;
SELECT id FROM lg_emp WHERE comm IS NULL AND salary >= 1000 ORDER BY id;
DROP TABLE lg_emp;
```

`dept_id = 10 AND salary >= 1500` 只返回 `id = 2`。`dept_id = 10 OR salary < 1000` 返回 `id` 为 1、2、4 的行。`NOT (dept_id = 20)` 返回部门 10 的行。

## 括号和优先级

`AND` 的优先级高于 `OR`。需要先计算 `OR` 时，必须加括号。

```sql
CREATE TABLE lg_emp (id INT, dept_id INT, salary NUMBER, comm NUMBER);
INSERT INTO lg_emp VALUES (1, 10, 1000, NULL);
INSERT INTO lg_emp VALUES (2, 10, 2000, 100);
INSERT INTO lg_emp VALUES (3, 20, 1500, 200);
INSERT INTO lg_emp VALUES (4, 20, 800, NULL);
SELECT id FROM lg_emp WHERE (dept_id = 10 OR dept_id = 20) AND salary >= 1500 ORDER BY id;
SELECT id FROM lg_emp WHERE NOT (dept_id = 10 AND salary < 1500) ORDER BY id;
SELECT id FROM lg_emp WHERE comm IS NULL OR comm > 150 ORDER BY id;
DROP TABLE lg_emp;
```

`(dept_id = 10 OR dept_id = 20) AND salary >= 1500` 返回 `id` 为 2、3 的行。`comm IS NULL OR comm > 150` 会同时返回佣金为空和佣金大于 150 的行。`comm` 为空时，`comm > 150` 为未知，但 `OR` 的另一侧为真时，整行仍会返回。

## 使用限制

- `NOT` 的优先级高于 `AND`，`AND` 的优先级高于 `OR`。
- 需要改变顺序时使用括号。
- 条件结果为未知时，`WHERE` 不返回该行。
- 空值参与比较时，结果通常为未知。
