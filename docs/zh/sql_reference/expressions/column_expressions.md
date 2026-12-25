# 列表达式

列表达式是一种受限的表达式，可用于创建函数索引。列表达式可以是简单表达式或函数表达式，但只能包含：

- 目标表中的列
- 常量
- 确定性函数，包括内置函数和用户定义函数

列表达式不能包含聚合函数，也不能包含 `PRIOR`。组成列表达式的各个部分必须是确定性的：同一组输入值必须得到同一组输出值。`SYSDATE` 这类每次调用可能返回不同值的函数不能用作列表达式。

## 写法

函数索引可以使用目标表列，也可以使用 `UPPER`、`LOWER`、`ABS`、`SUBSTR` 这类对列的函数调用。连接表达式、算术表达式和标量子查询不能用作函数索引表达式。

函数索引表达式必须能对表中的每一行计算出索引键。表达式结果类型需要能作为索引键保存。LOB 列本身不能直接作为普通索引列。

## 使用条件

查询条件使用与函数索引相同的表达式时，优化器才可能使用该索引。例如，为 `UPPER(name)` 建立索引后，`WHERE UPPER(name) = 'SMITH'` 才可能使用该索引。`WHERE name = 'SMITH'` 不会因为存在 `UPPER(name)` 索引就自动改写条件。

```sql
CREATE TABLE idx_emp (id INT, name VARCHAR2(20), salary NUMBER);
CREATE INDEX idx_emp_name ON idx_emp (name);
CREATE INDEX idx_emp_upper_name ON idx_emp (UPPER(name));
CREATE INDEX idx_emp_lower_name ON idx_emp (LOWER(name));
CREATE INDEX idx_emp_abs_salary ON idx_emp (ABS(salary));
CREATE INDEX idx_emp_substr_name ON idx_emp (SUBSTR(name, 1, 2));
INSERT INTO idx_emp VALUES (1, 'Smith', 100);
SELECT id FROM idx_emp WHERE UPPER(name) = 'SMITH';
SELECT id FROM idx_emp WHERE LOWER(name) = 'smith';
SELECT id FROM idx_emp WHERE ABS(salary) = 100;
DROP INDEX idx_emp_substr_name;
DROP INDEX idx_emp_abs_salary;
DROP INDEX idx_emp_lower_name;
DROP INDEX idx_emp_upper_name;
DROP INDEX idx_emp_name;
DROP TABLE idx_emp;
```

函数索引的创建语法见 [CREATE INDEX](../statements/create_index.md)。简单表达式和函数表达式见 [简单表达式](simple_expressions.md) 和 [函数表达式](function_expressions.md)。

列表达式只引用目标表中的列、常量和确定性函数。表达式必须引用至少一个表列，不能仅由常量组成。下面的索引分别建立在列本身和 `UPPER(name)` 上：

```sql
CREATE TABLE idx_col (id INT, name VARCHAR2(20));
CREATE INDEX idx_col_name ON idx_col (name);
CREATE INDEX idx_col_upper ON idx_col (UPPER(name));
INSERT INTO idx_col VALUES (1, 'Smith');
SELECT id FROM idx_col WHERE name = 'Smith';
SELECT id FROM idx_col WHERE UPPER(name) = 'SMITH';
DROP TABLE idx_col;
```

`SUBSTR(name, 1, 2)` 也可以作为列表达式。查询时需要写出同样的表达式，优化器才可能使用该索引。`WHERE name = 'Smith'` 不会自动改写成对 `SUBSTR(name, 1, 2)` 的匹配。

需要确认查询条件是否按该表达式计算时，可以查看执行计划。下面的语句为 `UPPER(name)` 建立索引后，查看对应查询的计划：

```sql
CREATE TABLE idx_emp (id INT, name VARCHAR2(20));
CREATE INDEX idx_emp_upper_name ON idx_emp (UPPER(name));
INSERT INTO idx_emp VALUES (1, 'Smith');
EXPLAIN PLAN FOR SELECT id FROM idx_emp WHERE UPPER(name) = 'SMITH';
DROP TABLE idx_emp;
```

计划中的过滤谓词会保留 `UPPER(NAME) = 'SMITH'`。是否实际选用该索引，还取决于统计信息和优化器判断。

## 复合列表达式

函数索引也可以建立在对列的确定性函数组合上。查询时需要写出同样的表达式。

```sql
CREATE TABLE idx_col2 (id INT, name VARCHAR2(20), salary NUMBER);
CREATE INDEX idx_col2_upper_substr ON idx_col2 (UPPER(SUBSTR(name, 1, 2)));
INSERT INTO idx_col2 VALUES (1, 'Smith', 100);
SELECT id FROM idx_col2 WHERE UPPER(SUBSTR(name, 1, 2)) = 'SM';
DROP TABLE idx_col2;
```

## 使用限制

- 列表达式只能包含目标表中的列、常量和确定性函数。
- 列表达式不能包含聚合函数，也不能包含 `PRIOR`。
- 表达式必须引用至少一个表列。
- 查询条件使用与函数索引相同的表达式时，优化器才可能使用该索引。

## 按函数索引表达式查询

```sql
CREATE TABLE colx_q (id INT, name VARCHAR2(20));
CREATE INDEX colx_q_upper ON colx_q (UPPER(name));
INSERT INTO colx_q VALUES (1, 'a');
SELECT id FROM colx_q WHERE UPPER(name) = 'A';
DROP TABLE colx_q;
```

查询条件使用与函数索引相同的表达式时，优化器才可能使用该索引。
