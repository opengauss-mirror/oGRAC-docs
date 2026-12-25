# 函数

函数与操作符类似，都对数据项进行运算并返回结果。函数与操作符的差别在于参数格式。这种格式使函数可以接受零个、一个、两个或多个参数：

```
function(argument, argument, ...)
```

无参数函数类似伪列。伪列通常对结果集中的每一行返回不同值；无参数函数通常对每一行返回相同值。例如 `SYSDATE` 在一条语句中通常返回同一个当前时间，而 `ROWNUM` 对每一行返回不同序号。

本章包含下列部分：

- [关于 SQL 函数](about_sql_functions.md)
- [单行函数](single_row_functions.md)
- [聚合函数](aggregate_functions.md)
- [分析函数](analytic_functions.md)
- 按字母顺序排列的函数页
- [关于用户定义函数](user_defined_functions.md)

单行函数、聚合函数和分析函数先按类别列出。随后按函数名列出各函数页。用户定义函数单独说明。

下面的语句分别演示无参数函数和单行函数：

```sql
SELECT SYSDATE FROM SYS_DUMMY;
SELECT UPPER('abc'), LENGTH('abc') FROM SYS_DUMMY;
SELECT COUNT(*) FROM SYS_DUMMY;
```
