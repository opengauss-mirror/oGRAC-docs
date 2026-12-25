# 比较条件

比较条件比较两个表达式，结果为真、假或未知。

大对象不能直接出现在比较条件中。需要比较字符大对象时，先转换或截取后再比较。

比较数值表达式时，按数值优先级决定按 `NUMBER`、`BINARY_FLOAT` 还是 `BINARY_DOUBLE` 比较。详见 [数值数据类型](../basic_elements/data_types.md#数值数据类型)。

比较字符表达式时，按 [数据类型比较规则](../basic_elements/comparison_rules.md) 进行。日期时间比较按时间先后进行。任一比较操作数为 `NULL` 时，结果为未知。

| 条件 | 用途 | 示例 |
| --- | --- | --- |
| `=` | 相等 | `SELECT 1 FROM SYS_DUMMY WHERE 3 = 3;` |
| `!=`、`<>` | 不相等 | `SELECT 1 FROM SYS_DUMMY WHERE 3 <> 4;` |
| `>`、`<` | 大于、小于 | `SELECT 1 FROM SYS_DUMMY WHERE 3 > 2;` |
| `>=`、`<=` | 大于等于、小于等于 | `SELECT 1 FROM SYS_DUMMY WHERE 3 >= 2;` |
| `op ANY`、`op SOME` | 与列表或子查询中的某一个值比较 | `SELECT 1 FROM SYS_DUMMY WHERE 2 = ANY (1, 2, 3);` |
| `op ALL` | 与列表或子查询中的每一个值比较 | `SELECT 1 FROM SYS_DUMMY WHERE 3 >= ALL (1, 2, 3);` |

`op` 必须是 `=`、`!=`、`<>`、`>`、`<`、`<=` 或 `>=`。

## 简单比较条件

简单比较条件把一个表达式或一组表达式，与另一个表达式、一组表达式或子查询结果比较。

```
expr { = | != | <> | < | > | <= | >= } expr
expr { = | != | <> | < | > | <= | >= } (subquery)
```

右侧是子查询时，子查询必须返回单行单列。返回 0 行时，比较结果为未知。返回多于一行时，语句报错。

```sql
SELECT 1 FROM SYS_DUMMY WHERE 3 >= 2;
SELECT 1 FROM SYS_DUMMY WHERE 3 <> 4;
SELECT 1 FROM SYS_DUMMY WHERE 3 != 4;
SELECT 1 FROM SYS_DUMMY WHERE 1 = (SELECT 1 FROM SYS_DUMMY);
SELECT 1 FROM SYS_DUMMY WHERE 1 = (SELECT 1 FROM SYS_DUMMY WHERE 1 = 2);
SELECT 1 FROM SYS_DUMMY WHERE NULL = 1;
SELECT 1 FROM SYS_DUMMY WHERE DATE '2020-03-08' > DATE '2020-03-07';
SELECT 1 FROM SYS_DUMMY WHERE 'b' > 'a';
```

`NULL = 1` 和右侧子查询返回 0 行时，条件为未知，`WHERE` 不返回行。

数值比较按代数大小进行。字符比较按数据类型比较规则进行。日期时间比较按时间先后进行。较晚的日期大于较早的日期。

## 组比较条件

组比较条件把一个表达式与列表或子查询中的任意一个值或全部值比较。

```
expr { = | != | <> | < | > | <= | >= } { ANY | SOME | ALL } ( expr [, expr]... )
expr { = | != | <> | < | > | <= | >= } { ANY | SOME | ALL } ( subquery )
```

- `ANY` 和 `SOME` 同义。只要与列表或子查询中的某一个值比较为真，结果就为真。全部比较都为假，或右侧子查询没有返回行时，结果为假。否则结果为未知。
- `ALL` 要求与列表或子查询中的每一个值比较都为真。任一比较为假时，结果为假。全部比较都为真，或右侧子查询没有返回行时，结果为真。否则结果为未知。

```sql
SELECT 1 FROM SYS_DUMMY WHERE 2 = ANY (1, 2, 3);
SELECT 1 FROM SYS_DUMMY WHERE 2 = SOME (1, 2, 3);
SELECT 1 FROM SYS_DUMMY WHERE 3 >= ALL (1, 2, 3);
SELECT 1 FROM SYS_DUMMY WHERE 3 > ANY (1, 2, 4);
SELECT 1 FROM SYS_DUMMY WHERE 3 < ALL (4, 5, 6);
SELECT 1 FROM SYS_DUMMY WHERE 3 != ALL (1, 2, 4);
SELECT 1 FROM SYS_DUMMY WHERE 3 > ALL (SELECT 1 FROM SYS_DUMMY);
SELECT 1 FROM SYS_DUMMY WHERE 3 > ANY (SELECT 1 FROM SYS_DUMMY WHERE 1 = 2);
SELECT 1 FROM SYS_DUMMY WHERE 3 > ALL (SELECT 1 FROM SYS_DUMMY WHERE 1 = 2);

CREATE TABLE cmp_demo (id INT, salary NUMBER);
INSERT INTO cmp_demo VALUES (1, 1500);
INSERT INTO cmp_demo VALUES (2, 2500);
INSERT INTO cmp_demo VALUES (3, 3500);
SELECT id FROM cmp_demo WHERE salary = ANY (SELECT salary FROM cmp_demo WHERE id = 2);
SELECT id FROM cmp_demo WHERE salary >= ALL (1500, 2500);
DROP TABLE cmp_demo;
```

右侧子查询没有返回行时，`ANY` 为假，`ALL` 为真。`salary = ANY (...)` 返回工资等于子查询结果的行。`salary >= ALL (1500, 2500)` 返回工资大于或等于这两个值的行。

表达式列表的写法见 [表达式列表](../expressions/expression_lists.md)。

## 浮点比较条件

`BINARY_FLOAT` 和 `BINARY_DOUBLE` 可以使用普通比较条件。比较不同类型的数值时，先按数值优先级转换。优先级从高到低为 `BINARY_DOUBLE`、`BINARY_FLOAT`、`NUMBER`。详见 [数值数据类型](../basic_elements/data_types.md#数值数据类型)。

二进制浮点还有非数值和无穷两个特殊值。常量写法见 [数值数据类型](../basic_elements/data_types.md#二进制浮点数)。向表中写入这些特殊值时，使用 `TO_BINARY_FLOAT('NaN')`、`TO_BINARY_FLOAT('Inf')` 或对应的双精度写法。

普通数值和无穷按大小比较。非数值与自身做相等比较时，结果为假；做不等比较时，结果为真。需要把非数值替换成普通数值再比较时，使用 [NANVL](../functions/nanvl.md)。

```sql
SELECT 1 FROM SYS_DUMMY WHERE TO_BINARY_FLOAT('1.25') = TO_BINARY_FLOAT('1.25');
SELECT 1 FROM SYS_DUMMY WHERE TO_BINARY_FLOAT('1.25') > TO_BINARY_FLOAT('1.0');
SELECT 1 FROM SYS_DUMMY WHERE TO_BINARY_DOUBLE('2.5') < TO_BINARY_DOUBLE('3');
SELECT 1 FROM SYS_DUMMY WHERE TO_BINARY_FLOAT('1.25') = 1.25;
SELECT 1 FROM SYS_DUMMY WHERE BINARY_FLOAT_NAN = BINARY_FLOAT_NAN;
SELECT 1 FROM SYS_DUMMY WHERE BINARY_FLOAT_NAN <> BINARY_FLOAT_NAN;
SELECT 1 FROM SYS_DUMMY WHERE BINARY_FLOAT_INFINITY > 1;
SELECT CASE WHEN TO_BINARY_FLOAT('NaN') = TO_BINARY_FLOAT('NaN') THEN 1 ELSE 0 END FROM SYS_DUMMY;
SELECT NANVL(BINARY_FLOAT_NAN, 0) FROM SYS_DUMMY;
SELECT 1 FROM SYS_DUMMY WHERE NANVL(BINARY_FLOAT_NAN, 0) = 0;

CREATE TABLE fp_cmp (id INT, v BINARY_FLOAT);
INSERT INTO fp_cmp VALUES (1, 1.25);
INSERT INTO fp_cmp VALUES (2, TO_BINARY_FLOAT('NaN'));
INSERT INTO fp_cmp VALUES (3, TO_BINARY_FLOAT('Inf'));
SELECT id, CASE WHEN v = v THEN 1 ELSE 0 END AS eq_self FROM fp_cmp;
SELECT id FROM fp_cmp WHERE NANVL(v, 0) = 0;
SELECT id FROM fp_cmp WHERE v > 1 AND NANVL(v, 0) <> 0;
DROP TABLE fp_cmp;
```

`TO_BINARY_FLOAT('1.25') = TO_BINARY_FLOAT('1.25')` 为真。`BINARY_FLOAT_NAN = BINARY_FLOAT_NAN` 不返回行。`NANVL(BINARY_FLOAT_NAN, 0) = 0` 返回行。表中 `id = 2` 的 `CASE WHEN v = v` 结果为 0。
