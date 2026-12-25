# BETWEEN 条件

`BETWEEN` 判断一个表达式的值是否落在另外两个表达式定义的区间内。

```
expr1 [NOT] BETWEEN expr2 AND expr3
```

三个表达式都应是数值、字符或日期时间表达式。类型不完全相同时，数据库把它们转换成公共类型；无法转换时报错。

## 等价写法

`expr1 BETWEEN expr2 AND expr3` 等价于：

```
expr2 <= expr1 AND expr1 <= expr3
```

`expr1 NOT BETWEEN expr2 AND expr3` 等价于：

```
NOT (expr1 BETWEEN expr2 AND expr3)
```

`BETWEEN` 判断的是闭区间，两端的边界值都包含在内。

## 边界和空值

`expr3 < expr2` 时，区间为空，条件为假。`expr1`、`expr2` 或 `expr3` 任一为 `NULL` 时，结果为未知，`WHERE` 不返回该行。

| 条件 | 运算 | 示例 |
| --- | --- | --- |
| `[NOT] BETWEEN x AND y` | 判断是否落在闭区间内 | `SELECT 1 FROM SYS_DUMMY WHERE 2 BETWEEN 1 AND 3;` |

```sql
SELECT 1 FROM SYS_DUMMY WHERE 2 BETWEEN 1 AND 3;
SELECT 1 FROM SYS_DUMMY WHERE 1 BETWEEN 1 AND 3;
SELECT 1 FROM SYS_DUMMY WHERE 4 NOT BETWEEN 1 AND 3;
SELECT 1 FROM SYS_DUMMY WHERE 2 BETWEEN 3 AND 1;
SELECT 1 FROM SYS_DUMMY WHERE 'b' BETWEEN 'a' AND 'c';
SELECT 1 FROM SYS_DUMMY WHERE DATE '2020-03-08' BETWEEN DATE '2020-03-01' AND DATE '2020-03-31';
SELECT 1 FROM SYS_DUMMY WHERE NULL BETWEEN 1 AND 3;
```

字符比较按字符比较规则进行。日期比较按时间先后进行。详见 [数据类型比较规则](../basic_elements/comparison_rules.md)。

## 按列过滤

`BETWEEN` 常用于按数值区间、日期区间或字符区间过滤表中的行。边界值包含在结果中。

```sql
CREATE TABLE bt_emp (id INT, name VARCHAR2(20), salary NUMBER, hire_date DATE);
INSERT INTO bt_emp VALUES (1, 'A', 1000, DATE '2020-01-15');
INSERT INTO bt_emp VALUES (2, 'B', 1500, DATE '2020-03-08');
INSERT INTO bt_emp VALUES (3, 'C', 2000, DATE '2020-06-01');
INSERT INTO bt_emp VALUES (4, 'D', NULL, DATE '2020-04-01');
SELECT id, name, salary FROM bt_emp WHERE salary BETWEEN 1000 AND 1500 ORDER BY id;
SELECT id, name FROM bt_emp WHERE hire_date BETWEEN DATE '2020-03-01' AND DATE '2020-04-30' ORDER BY id;
SELECT id, name FROM bt_emp WHERE name BETWEEN 'A' AND 'C' ORDER BY id;
SELECT id FROM bt_emp WHERE salary NOT BETWEEN 1000 AND 1500 ORDER BY id;
DROP TABLE bt_emp;
```

`salary BETWEEN 1000 AND 1500` 返回工资为 1000 和 1500 的行。工资为空的行不返回。`salary NOT BETWEEN 1000 AND 1500` 返回工资为 2000 的行，同样不返回空值行。

## 用子查询给出区间边界

区间两端也可以写成标量子查询。下面的语句选出工资落在最低工资和平均工资之间的行：

```sql
CREATE TABLE bt_emp (id INT, salary NUMBER);
INSERT INTO bt_emp VALUES (1, 1000);
INSERT INTO bt_emp VALUES (2, 1500);
INSERT INTO bt_emp VALUES (3, 2000);
SELECT id FROM bt_emp
WHERE salary BETWEEN (SELECT MIN(salary) FROM bt_emp) AND (SELECT AVG(salary) FROM bt_emp)
ORDER BY id;
DROP TABLE bt_emp;
```

`BETWEEN` 也可以和逻辑条件组合。`salary BETWEEN 1000 AND 2000 AND id <> 2` 先判断区间，再排除指定行。

## 使用限制

- `BETWEEN` 判断闭区间，两端边界值都包含在内。
- 任一表达式为 `NULL` 时，结果为未知。
- 上界小于下界时，区间为空，条件为假。
- `NOT BETWEEN` 不返回空值行。

## 日期闭区间

```sql
CREATE TABLE bt_d (id INT, hire_date DATE);
INSERT INTO bt_d VALUES (1, DATE '2020-03-01');
INSERT INTO bt_d VALUES (2, DATE '2020-03-08');
INSERT INTO bt_d VALUES (3, DATE '2020-03-31');
SELECT id FROM bt_d WHERE hire_date BETWEEN DATE '2020-03-01' AND DATE '2020-03-31' ORDER BY id;
DROP TABLE bt_d;
```

两端边界日期都包含在结果中。
