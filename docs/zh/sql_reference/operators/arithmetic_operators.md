# 算术操作符

算术操作符用于求相反数、加、减、乘、除和取模。部分算术操作符也用于日期时间和间隔运算。操作数必须是数值类型，或能隐式转换为数值类型。

一元算术操作符返回与参数相同的数值类型。二元算术操作符按数值优先级转换操作数，并返回该类型。优先级从高到低为 `BINARY_DOUBLE`、`BINARY_FLOAT`、`NUMBER`。详见 [数值数据类型](../basic_elements/data_types.md#数值数据类型)。

| 操作符 | 用途 | 示例 |
| --- | --- | --- |
| `+`、`-` | 一元正号或负号 | `SELECT -1, +1 FROM SYS_DUMMY;` |
| `+`、`-` | 二元加或减 | `SELECT 3 + 2, 3 - 2 FROM SYS_DUMMY;` |
| `*`、`/` | 乘、除 | `SELECT 3 * 2, 3 / 2 FROM SYS_DUMMY;` |
| `%` | 取模 | `SELECT 7 % 3 FROM SYS_DUMMY;` |

## 取模

`%` 返回除法的余数。`7 % 3` 返回 `1`。`-7 % 3` 返回 `-1`。`7 % -3` 返回 `1`。`7.5 % 2` 返回 `1.5`。

除数为 `0` 时，`%` 返回 `NULL`。对应函数见 [MOD](../functions/mod.md)。

```sql
SELECT 7 % 3, -7 % 3, 7 % -3, 7.5 % 2 FROM SYS_DUMMY;
SELECT 7 % 0 FROM SYS_DUMMY;
```

## 计算顺序

乘、除、取模先于加减。需要先计算加减时，使用括号。一元负号高于乘除和取模。

```sql
SELECT 1 + 2 * 3 FROM SYS_DUMMY;
SELECT (1 + 2) * 3 FROM SYS_DUMMY;
SELECT -3 * 2 FROM SYS_DUMMY;
```

第一条语句返回 7。第二条语句返回 9。第三条语句返回 -6。

## 空值和除零

除数为 0 时，语句报错。任一算术操作数为 `NULL` 时，结果为 `NULL`。

```sql
SELECT 3 + 2, 3 - 2, 3 * 2, 3 / 2 FROM SYS_DUMMY;
SELECT -( -1 ) FROM SYS_DUMMY;
SELECT 1 + NULL FROM SYS_DUMMY;
```

不要在算术表达式中连续写两个减号。`--` 用于开始单行注释。需要表示双重否定或减去负数时，用空格或括号分隔。注释写法见 [注释](../basic_elements/comments.md)。

## 日期和间隔

日期加减数值时，数值表示天数。两个日期相减得到天数。日期时间和间隔的完整运算规则见 [日期时间和间隔数据类型](../basic_elements/data_types.md#日期时间和间隔数据类型)、[日期时间表达式](../expressions/datetime_expressions.md) 和 [间隔表达式](../expressions/interval_expressions.md)。

```sql
SELECT DATE '2020-03-08' + 1 FROM SYS_DUMMY;
SELECT DATE '2020-03-08' - DATE '2020-03-07' FROM SYS_DUMMY;
SELECT SYSDATE - DATE '2020-01-01' FROM SYS_DUMMY;
```

表查询中同样先计算乘除：

```sql
CREATE TABLE ar_demo (id INT, a NUMBER, b NUMBER);
INSERT INTO ar_demo VALUES (1, 1, 2);
INSERT INTO ar_demo VALUES (2, 3, 4);
SELECT id, a + b * 2 AS v1, (a + b) * 2 AS v2, a / b AS v3 FROM ar_demo ORDER BY id;
DROP TABLE ar_demo;
```

下面的语句按算术结果过滤，并计算日期差：

```sql
CREATE TABLE ar_f (id INT, a NUMBER, b NUMBER, hire_date DATE);
INSERT INTO ar_f VALUES (1, 3, 2, DATE '2020-03-08');
INSERT INTO ar_f VALUES (2, 1, 4, DATE '2020-03-10');
SELECT id FROM ar_f WHERE a * b > 5;
SELECT id, hire_date - DATE '2020-03-08' AS days FROM ar_f ORDER BY id;
DROP TABLE ar_f;
```

## 在更新中使用算术操作符

算术操作符可以写在 `UPDATE` 的 `SET` 子句中。下面的语句按乘法更新数值列：

```sql
CREATE TABLE ar_upd (id INT, a NUMBER, b NUMBER);
INSERT INTO ar_upd VALUES (1, 3, 2);
UPDATE ar_upd SET a = a * b WHERE id = 1;
SELECT id, a FROM ar_upd;
DROP TABLE ar_upd;
```

## 使用限制

- 乘、除、取模先于加减。一元负号高于乘除和取模。
- 除数为 0 时，语句报错。
- 取模的除数为 0 时，结果为 `NULL`。
- 任一算术操作数为 `NULL` 时，结果为 `NULL`。
- 日期加减数值时，数值表示天数。

## 除零会报错

除数为 0 时，语句报错。下面给出失败写法，文档示例不执行该语句：

```sql
-- SELECT 1 / 0 FROM SYS_DUMMY;
SELECT 1 / 2 FROM SYS_DUMMY;
SELECT 5 - 2 FROM SYS_DUMMY;
```
