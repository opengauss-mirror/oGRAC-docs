# 关于 SQL 函数

SQL 函数是数据库内置函数，可以在相应的 SQL 语句中使用。不要把 SQL 函数与用 PL/SQL 编写的用户定义函数混为一谈。用户定义函数见 [关于用户定义函数](user_defined_functions.md)。

如果调用 SQL 函数时，参数类型不是该函数期望的类型，数据库会先尝试把参数转换成期望类型，再执行函数。建议在类型可能不一致时使用显式转换。详见 [数据类型比较规则](../basic_elements/comparison_rules.md#数据转换)。

## SQL 函数中的空值

大多数标量函数在参数为 `NULL` 时返回 `NULL`。出现空值时，可以用 `NVL` 返回替代值。例如，`NVL(commission, 0)` 在 `commission` 为空时返回 0，否则返回 `commission` 本身。

聚合函数如何处理空值，见 [聚合函数](aggregate_functions.md)。

```sql
SELECT NVL(NULL, 0) FROM SYS_DUMMY;
SELECT ABS(NULL) FROM SYS_DUMMY;
```

## SQL 函数的语法

函数页中的语法用参数类型表示参数。SQL 语法中出现函数时，把它替换成本章描述的某个函数。函数按参数类型和返回值类型分组。

把 SQL 函数应用到大对象列时，处理过程中可能产生临时大对象。需要保证临时空间足以保存这些临时大对象。

字符比较或匹配受排序规则影响的函数，按参数的排序规则决定使用哪一种比较方式。函数结果如果是字符类型，结果的排序规则按排序规则推导确定。字符比较规则见 [数据类型比较规则](../basic_elements/comparison_rules.md)。

函数按参数类型和返回值类型分组。除用户定义函数外，下列各组列出内置 SQL 函数。随后按字母顺序说明这些内置函数。

- [单行函数](single_row_functions.md)
- [聚合函数](aggregate_functions.md)
- [分析函数](analytic_functions.md)

单行函数对每一行分别计算，并返回一个值。聚合函数对一组行计算一个值。分析函数按窗口计算，通常仍为每一行返回一个值。

```sql
SELECT UPPER('abc'), LENGTH('abc') FROM SYS_DUMMY;
SELECT COUNT(*), AVG(1) FROM SYS_DUMMY;

CREATE TABLE fn_emp (id INT, dept_id INT, salary NUMBER);
INSERT INTO fn_emp VALUES (1, 10, 1000);
INSERT INTO fn_emp VALUES (2, 10, 1500);
INSERT INTO fn_emp VALUES (3, 20, 1200);
SELECT id, UPPER('e') || id, salary FROM fn_emp ORDER BY id;
SELECT dept_id, COUNT(*), AVG(salary) FROM fn_emp GROUP BY dept_id ORDER BY dept_id;
SELECT id, salary, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary) AS rn
FROM fn_emp
ORDER BY dept_id, rn;
DROP TABLE fn_emp;
```
