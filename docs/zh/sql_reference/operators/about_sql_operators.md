# 关于 SQL 操作符

操作符对称为操作数或参数的单个数据项进行运算。操作符可以用特殊字符表示，也可以用关键字表示。例如，乘法操作符用星号 `*` 表示。

## 一元操作符和二元操作符

操作符分为两类：

- 一元操作符只对一个操作数运算，通常写成 `operator operand`。
- 二元操作符对两个操作数运算，通常写成 `operand1 operator operand2`。

还有一些特殊格式的操作符可以接受两个以上的操作数。如果操作数是空值，多数操作符的结果也是空值。连接操作符 `||` 不遵循这条规则。

## 操作符优先级

优先级决定同一表达式中不同操作符的计算顺序。优先级高的操作符先计算。优先级相同的操作符从左到右计算。

| 优先级从高到低 | 运算 |
| --- | --- |
| `+`、`-`（一元）、`PRIOR`、`CONNECT_BY_ROOT` | 保持原值、取相反数、层次位置 |
| `*`、`/`、`%` | 乘、除、取模 |
| `+`、`-`（二元）、`\|\|` | 加、减、连接 |
| `<<`、`>>` | 左移、右移 |
| `&` | 按位与 |
| `^` | 按位异或 |
| `\|` | 按位或 |
| SQL 条件 | 在操作符之后计算，见 [条件优先级](../conditions/about_sql_conditions.md#条件优先级) |

在表达式 `1+2*3` 中，乘法高于加法，因此先计算 `2*3`，再与 1 相加，结果为 7。

可用括号改变顺序。括号内的表达式先于括号外的表达式计算。`(1+2)*3` 的结果为 9。

```sql
SELECT 1+2*3 FROM SYS_DUMMY;
SELECT (1+2)*3 FROM SYS_DUMMY;
SELECT -3*2 FROM SYS_DUMMY;
SELECT 'A' || 'B' FROM SYS_DUMMY;
SELECT 1 FROM SYS_DUMMY WHERE 1+2*3 = 7;
```

集合操作符 `UNION`、`UNION ALL`、`INTERSECT`、`INTERSECT ALL`、`MINUS`、`EXCEPT` 和 `EXCEPT ALL` 组合的是查询返回的行集合，不是单个数据项。这些集合操作符优先级相同。详见 [集合操作符](set_operators.md)。

表查询中同样先计算乘除，再计算加减：

```sql
CREATE TABLE op_demo (id INT, a NUMBER, b NUMBER);
INSERT INTO op_demo VALUES (1, 1, 2);
INSERT INTO op_demo VALUES (2, 3, 4);
SELECT id, a + b * 2 AS v1, (a + b) * 2 AS v2 FROM op_demo ORDER BY id;
DROP TABLE op_demo;
```

日期加减数值时，数值表示天数。连接操作符可以把字符和数值连在一起，数值会先转换成字符：

```sql
SELECT DATE '2020-03-08' + 1 FROM SYS_DUMMY;
SELECT 'ID=' || 10 FROM SYS_DUMMY;
```

算术操作符、位操作符、连接操作符、层次查询操作符和集合操作符分别见对应页面。比较操作符属于条件，见 [比较条件](../conditions/comparison_conditions.md)。层次查询中的 `PRIOR` 和 `CONNECT_BY_ROOT` 见 [层次查询操作符](hierarchical_query_operators.md)。位操作符见 [位操作符](bitwise_operators.md)。

## 在过滤中使用操作符

操作符可以出现在 `WHERE` 中。下面的语句按算术结果和连接结果过滤：

```sql
CREATE TABLE op_f (id INT, a NUMBER, b NUMBER, name VARCHAR2(20));
INSERT INTO op_f VALUES (1, 1, 2, 'A');
INSERT INTO op_f VALUES (2, 3, 4, 'B');
SELECT id FROM op_f WHERE a + b * 2 = 5;
SELECT id FROM op_f WHERE name || 'X' = 'AX';
DROP TABLE op_f;
```

一元操作符先于乘除计算。需要改变顺序时使用括号。集合操作符组合的是查询结果集，见 [集合操作符](set_operators.md)。

## 使用限制

- 乘除先于加减。
- 需要改变顺序时使用括号。
- 除连接操作符外，任一操作数为 `NULL` 时，结果通常为 `NULL`。
- 集合操作符组合的是查询结果集，不是单个数据项。

## 在更新中使用操作符

```sql
CREATE TABLE op_upd (id INT, a NUMBER, b NUMBER);
INSERT INTO op_upd VALUES (1, 1, 2);
UPDATE op_upd SET a = a + b * 2 WHERE id = 1;
SELECT id, a FROM op_upd;
DROP TABLE op_upd;
```

更新时同样先计算乘除，再计算加减。需要改变顺序时使用括号。
