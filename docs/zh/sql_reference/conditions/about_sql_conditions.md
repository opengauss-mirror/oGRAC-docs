# 关于 SQL 条件

条件是结果为真、假或未知的表达式，用于从表中选出满足指定条件的行。可以在下列语句的 `WHERE` 子句中使用条件：

- `DELETE`
- `SELECT`
- `UPDATE`

也可以在 `SELECT` 的下列子句中使用条件：

- `WHERE`
- `START WITH`
- `CONNECT BY`
- `HAVING`

条件可以看成逻辑结果，取值为真、假或未知。

下面这个简单条件始终为真：

```sql
SELECT 1 FROM SYS_DUMMY WHERE 1 = 1;
```

下面这个较复杂的条件把工资与提成相关值相加，空值按 0 处理，再判断和是否大于 2500：

```sql
SELECT 1 FROM SYS_DUMMY WHERE NVL(NULL, 0) + 1 > 0;
```

逻辑条件可以把多个条件组合成一个条件。例如，可以用 `AND` 组合两个条件：

```sql
SELECT 1 FROM SYS_DUMMY WHERE (1 = 1) AND (5 < 7);
```

合法条件还包括：

```
name = 'SMITH'
emp.dept_id = dept.dept_id
hire_date > DATE '2020-01-08'
job_id IN ('SA_MAN', 'SA_REP')
salary BETWEEN 5000 AND 10000
commission IS NULL AND salary = 2100
```

不是所有条件都能出现在所有语句的所有位置。具体限制见对应语句章节。

随后各节分别说明条件形式。SQL 语法中出现条件时，把它替换成其中某一种条件。

## 条件优先级

同一表达式中有多个条件时，优先级高的先计算。优先级相同的条件通常从左到右计算，但有下列例外：

- 多个用 `AND` 连接的条件，不保证严格按从左到右求值。
- 多个用 `OR` 连接的条件，不保证严格按从左到右求值。

操作符先于条件计算。操作符优先级见 [关于 SQL 操作符](../operators/about_sql_operators.md)。

| 优先级从高到低 | 类型 |
| --- | --- |
| 操作符 | 先于条件计算 |
| `=`、`!=`、`<>`、`<`、`>`、`<=`、`>=` | 比较 |
| `IS [NOT] NULL`、`LIKE`、`REGEXP`、`[NOT] BETWEEN`、`[NOT] IN`、`EXISTS`、`IS [NOT] JSON` | 比较类条件 |
| `NOT` | 逻辑非 |
| `AND` | 逻辑与 |
| `OR` | 逻辑或 |

可用括号改变顺序。

## 限制

比较和 `IS NULL` 应写在条件位置，不要作为选择列表中的裸表达式。需要显示结果时，使用 `CASE`。

二进制浮点值可以用普通比较条件比较。特殊值可以用普通查询读出，并用 [NANVL](../functions/nanvl.md) 替换非数值。详见 [比较条件](comparison_conditions.md#浮点比较条件)。

```sql
SELECT BINARY_FLOAT_NAN, BINARY_DOUBLE_INFINITY FROM SYS_DUMMY;
SELECT NANVL(BINARY_FLOAT_NAN, 0) FROM SYS_DUMMY;
```

## 使用限制

- 条件结果为真、假或未知。
- `WHERE` 只保留条件为真的行。
- 空值比较结果为未知。
- 条件优先级见本章上文。

## 条件为未知时不返回行

```sql
SELECT 1 FROM SYS_DUMMY WHERE NULL = 1;
SELECT 1 FROM SYS_DUMMY WHERE 1 = 1;
```

第一条不返回行。第二条返回一行。`WHERE` 只保留条件为真的行。
