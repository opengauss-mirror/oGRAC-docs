# 复合表达式

复合表达式由其他表达式组合而成。常见形式包括括号、算术运算、取模、位运算、连接运算、函数调用，以及层次查询操作符。

```
(expr)
expr { + | - | * | / | % } expr
expr || expr
expr { & | ^ | << | >> } expr
expr "|" expr
function(...)
PRIOR expr
CONNECT_BY_ROOT expr
```

## 括号

括号改变计算顺序。没有括号时，乘除先于加减，连接操作符按从左到右计算。需要先计算加减时，必须加括号。

```sql
SELECT (1 + 2) * 3 FROM SYS_DUMMY;
SELECT 1 + 2 * 3 FROM SYS_DUMMY;
```

第一条语句返回 9。第二条语句返回 7。

## 算术和连接

算术操作符用于数值和部分日期时间运算。`%` 返回除法余数。位操作符对整数的二进制位做与、或、异或和移位。连接操作符 `||` 把两个字符值连成一个字符串。操作符规则见 [算术操作符](../operators/arithmetic_operators.md)、[位操作符](../operators/bitwise_operators.md) 和 [连接操作符](../operators/concatenation_operator.md)。

```sql
SELECT ('CLARK' || 'SMITH') FROM SYS_DUMMY;
SELECT LENGTH('MOOSE') * 57 FROM SYS_DUMMY;
SELECT SQRT(144) + 72 FROM SYS_DUMMY;
SELECT 7 % 3 FROM SYS_DUMMY;
SELECT 5 & 3, 5 | 3, 5 ^ 3, 1 << 3, 16 >> 2 FROM SYS_DUMMY;
```

## 函数调用

内置函数本身可以作为表达式，见 [函数表达式](function_expressions.md)。复合表达式中，某些函数组合没有意义并会被拒绝。例如，不要把 `LENGTH` 直接放进与它不匹配的聚合上下文。

函数可以嵌套。内层函数的返回值作为外层函数的参数。

```sql
SELECT UPPER(SUBSTR('abcdef', 2, 3)) FROM SYS_DUMMY;
```

## 层次查询操作符

`PRIOR` 和 `CONNECT_BY_ROOT` 用在层次查询中，见 [层次查询操作符](../operators/hierarchical_query_operators.md)。它们只能出现在层次查询的合法位置。

## 空值

除连接操作符外，包含 `NULL` 的复合表达式结果通常为 `NULL`。连接操作符把 `NULL` 按空串处理。详见 [NULL](../basic_elements/nulls.md)。

```sql
SELECT 1 + NULL FROM SYS_DUMMY;
SELECT 'A' || NULL FROM SYS_DUMMY;
```

表查询中，复合表达式按每一行计算：

```sql
CREATE TABLE cx_demo (id INT, first_name VARCHAR2(20), salary NUMBER);
INSERT INTO cx_demo VALUES (1, 'clark', 1000);
INSERT INTO cx_demo VALUES (2, 'smith', 1500);
SELECT id, UPPER(first_name) || ':' || salary, (salary + 100) * 2 FROM cx_demo ORDER BY id;
DROP TABLE cx_demo;
```

## 在更新中使用复合表达式

复合表达式也可以写在 `UPDATE` 的 `SET` 子句中。下面的语句按表达式更新工资，并返回连接结果：

```sql
CREATE TABLE cx_upd (id INT, first_name VARCHAR2(20), salary NUMBER);
INSERT INTO cx_upd VALUES (1, 'clark', 1000);
UPDATE cx_upd SET salary = (salary + 100) * 2 WHERE id = 1;
SELECT id, UPPER(first_name) || ':' || salary FROM cx_upd;
DROP TABLE cx_upd;
```

## 使用限制

- 乘、除、取模先于加减。需要先计算加减时，使用括号。
- 除连接操作符外，包含 `NULL` 的复合表达式结果通常为 `NULL`。
- 函数可以嵌套。内层返回类型必须能作为外层参数。
- `PRIOR` 和 `CONNECT_BY_ROOT` 只能出现在层次查询的合法位置。
- 位操作符的操作数必须是数值类型，或能隐式转换为数值类型。

