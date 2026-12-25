# 关于 SQL 表达式

表达式由一个或多个值、操作符和函数组成，计算结果值。表达式的数据类型通常由其组成部分决定。

下面这个简单表达式的结果是 4，数据类型与组成部分相同，都是数值：

```sql
SELECT 2 * 2 FROM SYS_DUMMY;
```

下面这个较复杂的表达式同时使用函数和操作符。它把当前日期加上 7 天，去掉时间部分，再转换成字符：

```sql
SELECT TO_CHAR(TRUNC(SYSDATE + 7), 'YYYY-MM-DD') FROM SYS_DUMMY;
```

表达式可用于：

- `SELECT` 的选择列表
- `WHERE` 和 `HAVING` 中的条件
- `CONNECT BY`、`START WITH` 和 `ORDER BY`
- `INSERT` 的 `VALUES` 子句
- `UPDATE` 的 `SET` 子句

例如，可以把 `UPDATE` 的 `SET` 子句写成常量：

```sql
CREATE TABLE emp_demo (id INT, name VARCHAR2(20));
INSERT INTO emp_demo VALUES (1, 'smith');
UPDATE emp_demo SET name = 'Smith' WHERE id = 1;
UPDATE emp_demo SET name = UPPER(name) WHERE id = 1;
DROP TABLE emp_demo;
```

第二条 `UPDATE` 把 `SET` 子句写成表达式 `UPPER(name)`。

不是所有表达式都能出现在所有语句的所有位置。具体限制见对应语句章节。

SQL 语法中出现表达式时，把它替换成本描述的某种表达式形式。随后各节分别说明这些形式，并给出示例。

除连接操作符外，包含 `NULL` 的算术表达式结果为 `NULL`。需要替换空值时，使用 `NVL`、`COALESCE` 等函数。详见 [NULL](../basic_elements/nulls.md)。

表查询中，表达式按每一行计算：

```sql
CREATE TABLE expr_demo (id INT, salary NUMBER, comm NUMBER);
INSERT INTO expr_demo VALUES (1, 1000, NULL);
INSERT INTO expr_demo VALUES (2, 1500, 100);
SELECT id, salary * 1.1, NVL(comm, 0), salary + NVL(comm, 0) FROM expr_demo ORDER BY id;
SELECT id FROM expr_demo WHERE salary + NVL(comm, 0) > 1200;
DROP TABLE expr_demo;
```

`CASE` 表达式也可以出现在选择列表和条件中。详见 [CASE 表达式](case_expressions.md)。

```sql
CREATE TABLE expr_case (id INT, salary NUMBER);
INSERT INTO expr_case VALUES (1, 1000);
INSERT INTO expr_case VALUES (2, 2000);
SELECT id, CASE WHEN salary >= 1500 THEN '高' ELSE '低' END AS grade FROM expr_case ORDER BY id;
DROP TABLE expr_case;
```

## 在插入和过滤中使用表达式

表达式可以出现在 `INSERT` 的 `VALUES` 中，也可以出现在 `WHERE` 中。下面的语句先计算表达式再写入，并按表达式结果过滤：

```sql
CREATE TABLE expr_ins (id INT, salary NUMBER, bonus NUMBER);
INSERT INTO expr_ins VALUES (1, 1000, 100);
INSERT INTO expr_ins VALUES (2, 1500, NULL);
INSERT INTO expr_ins (id, salary, bonus) VALUES (3, 800 + 200, NVL(NULL, 0));
SELECT id, salary + NVL(bonus, 0) AS total FROM expr_ins ORDER BY id;
SELECT id FROM expr_ins WHERE salary + NVL(bonus, 0) >= 1100 ORDER BY id;
DROP TABLE expr_ins;
```

## 表达式的数据类型

表达式的数据类型通常由组成部分决定。数值表达式返回数值。字符连接返回字符。日期加减数值时，数值表示天数，结果仍是日期。

```sql
SELECT 2 * 3 FROM SYS_DUMMY;
SELECT 'A' || 'B' FROM SYS_DUMMY;
SELECT DATE '2020-03-08' + 1 FROM SYS_DUMMY;
```

组成部分类型不一致时，数据库按转换规则转换。不能转换时报错。空值规则见 [NULL](../basic_elements/nulls.md)。

## 表达式可以嵌套

```sql
SELECT UPPER(SUBSTR('smith', 1, 2)) FROM SYS_DUMMY;
SELECT (2 + 3) * 4 FROM SYS_DUMMY;
```

内层表达式的返回类型必须能作为外层表达式的输入，或能按转换规则转换。
