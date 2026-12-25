# COALESCE

## 语法

```
COALESCE(expr [, expr]...)
```

## 用途

`COALESCE` 返回参数列表中第一个非空表达式。它与嵌套 `NVL` 类似，但可以一次检查多个表达式。

- `expr`：候选表达式，至少提供一个。参数类型应兼容。

返回第一个非空值。全部为 `NULL` 时返回 `NULL`。

## 参数

- `expr`：候选表达式，至少提供一个。参数类型应兼容。

## 返回值

返回第一个非空值。

## 空值

全部参数为 `NULL` 时返回 `NULL`。部分参数为 `NULL` 时，跳过这些参数，返回第一个非空值。

## 示例

下面的语句返回第一个非空值：

```sql
SELECT COALESCE(1, 2) FROM SYS_DUMMY;
SELECT COALESCE(NULL, NULL, 3) FROM SYS_DUMMY;
SELECT COALESCE(NULL, 'A', 'B') FROM SYS_DUMMY;
SELECT COALESCE(comm, sal, 0) FROM (
  SELECT NULL AS comm, 100 AS sal FROM SYS_DUMMY
);

CREATE TABLE coal_demo (id INT, comm NUMBER, sal NUMBER);
INSERT INTO coal_demo VALUES (1, NULL, 100);
INSERT INTO coal_demo VALUES (2, 20, 200);
INSERT INTO coal_demo VALUES (3, NULL, NULL);
SELECT id, COALESCE(comm, sal, 0) FROM coal_demo ORDER BY id;
DROP TABLE coal_demo;
```

参数按从左到右的顺序检查。第一个非空值确定后，不再计算后续参数。

需要替换空值时，也可以使用 [NVL](nvl.md) 或 [NVL2](nvl2.md)。

表查询中，`COALESCE(comm, sal, 0)` 会先取佣金，佣金为空时再取工资。

下面的语句按替换后的值过滤：

```sql
CREATE TABLE coal_f (id INT, comm NUMBER, sal NUMBER);
INSERT INTO coal_f VALUES (1, NULL, 100);
INSERT INTO coal_f VALUES (3, NULL, NULL);
SELECT id FROM coal_f WHERE COALESCE(comm, sal, 0) = 0;
DROP TABLE coal_f;
```

