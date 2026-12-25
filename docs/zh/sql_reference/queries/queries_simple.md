# 简单查询

简单查询从一张表、视图或 `SYS_DUMMY` 中取出行，不包含连接、层次展开或集合操作。完整语法见 [SELECT](../statements/select.md)。

下面各节的表查询使用同一张员工表示例：

```sql
CREATE TABLE q_simple (id INT, name VARCHAR2(20), dept_id INT, salary NUMBER);
INSERT INTO q_simple VALUES (1, 'A', 10, 1000);
INSERT INTO q_simple VALUES (2, 'B', 10, 1500);
INSERT INTO q_simple VALUES (3, 'C', 20, 1200);
INSERT INTO q_simple VALUES (4, 'A', 20, NULL);
```

## 选择列表

选择列表写在 `SELECT` 之后、`FROM` 之前，用来指定要返回的列或表达式。返回列的个数、类型和长度由选择列表决定。选择列表可以包含列、伪列、常量、函数、算术表达式和标量子查询。

`*` 表示取出 `FROM` 中对象的全部列。多表查询中，`table.*` 或 `alias.*` 只取出指定对象的全部列。

两个表有同名列时，必须用表名或别名限定列名。即使没有重名，显式限定也更容易阅读。限定后的列名写成 `table.column` 或 `alias.column`。

```sql
SELECT dummy FROM SYS_DUMMY;
SELECT * FROM SYS_DUMMY;
SELECT 1 + 1 FROM SYS_DUMMY;
SELECT id, name, salary FROM q_simple;
SELECT q_simple.id, UPPER(q_simple.name), salary * 1.1 FROM q_simple;
SELECT * FROM q_simple;
```

## 列别名

可以用列别名改变输出标题。别名可用于 `ORDER BY`，不能用于同一查询的 `WHERE`、`GROUP BY` 或 `HAVING`。别名可以写成 `expr AS alias`，也可以省略 `AS`。

别名包含空格或特殊字符时，用双引号括起。省略别名时，输出标题通常是列名或表达式文本。

```sql
SELECT dummy AS d FROM SYS_DUMMY;
SELECT dummy d FROM SYS_DUMMY ORDER BY d;
SELECT name AS emp_name, salary AS sal FROM q_simple ORDER BY sal;
SELECT name "Employee Name" FROM q_simple;
```

## DISTINCT 和 ALL

`DISTINCT` 去掉选择列表完全相同的重复行。`ALL` 保留重复行，是默认值。

`DISTINCT` 按选择列表的全部表达式判断重复。两个行只要有一列不同，就会同时保留。`NULL` 在 `DISTINCT` 中视为相同，多个空值只保留一行。

```sql
SELECT DISTINCT dummy FROM SYS_DUMMY;
SELECT DISTINCT name FROM q_simple;
SELECT DISTINCT dept_id, name FROM q_simple;
SELECT dept_id FROM q_simple;
```

`SELECT DISTINCT name FROM q_simple` 只返回 `A`、`B`、`C`。`A` 出现两次，去重后只保留一行。

## WHERE

`WHERE` 按条件过滤行。只有条件为真的行进入结果。条件为假或未知的行被丢弃。条件写法见 [条件](../conditions/conditions.md)。

```sql
SELECT dummy FROM SYS_DUMMY WHERE dummy = 'X';
SELECT dummy FROM SYS_DUMMY WHERE dummy <> 'Y';
SELECT id, name FROM q_simple WHERE dept_id = 10;
SELECT id, name FROM q_simple WHERE salary > 1100;
SELECT id, name FROM q_simple WHERE salary IS NULL;
```

`salary > 1100` 不返回 `salary` 为空的行，因为比较结果为未知。

## Hint

可以在 `SELECT` 之后写入 Hint，向优化器传递执行计划指令。Hint 写法见 [Hints](../basic_elements/comments.md#hints)。

```sql
SELECT /*+ RULE */ dummy FROM SYS_DUMMY;
SELECT /*+ FULL(q_simple) */ id, name FROM q_simple;
```

## 排序和限制行数

需要固定输出顺序时，写出 `ORDER BY`。需要只返回前若干行时，写出 `LIMIT`。没有 `ORDER BY` 时，`LIMIT` 返回的行不确定。详见 [排序](queries_sorting.md) 和 [SELECT](../statements/select.md)。

```sql
SELECT dummy FROM SYS_DUMMY ORDER BY dummy;
SELECT dummy FROM SYS_DUMMY LIMIT 1;
SELECT id, name, salary FROM q_simple ORDER BY salary DESC NULLS LAST;
SELECT id, name FROM q_simple ORDER BY id LIMIT 2;
```

需要读取分区表中的某一个分区时，在表名后写出 `PARTITION`。详见 [SELECT](../statements/select.md)。

```sql
DROP TABLE q_simple;
```
