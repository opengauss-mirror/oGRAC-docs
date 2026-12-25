# FIRST_VALUE

## 语法

```
FIRST_VALUE(expr [IGNORE NULLS]) OVER (analytic_clause)
```

## 用途

`FIRST_VALUE` 是分析函数。它返回有序值集合中的第一个值。

- `expr`：取值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回窗口首行的值。

## 参数

- `expr`：取值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回窗口首行的值。

## 空值

窗口首行的值为 `NULL` 时，返回 `NULL`。指定 `IGNORE NULLS` 时，跳过空值，返回窗口中第一个非空值。窗口中全部为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回窗口第一行的值：

```sql
SELECT n, FIRST_VALUE(n) OVER (ORDER BY n) AS first_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT n, FIRST_VALUE(n IGNORE NULLS) OVER (ORDER BY n NULLS FIRST) AS first_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT NULL FROM SYS_DUMMY);

CREATE TABLE fv_demo (deptno INT, ename VARCHAR2(20), sal NUMBER);
INSERT INTO fv_demo VALUES (10, 'CLARK', 2500);
INSERT INTO fv_demo VALUES (10, 'KING', 5000);
INSERT INTO fv_demo VALUES (30, 'BLAKE', 3000);
SELECT deptno, ename, sal,
       FIRST_VALUE(ename) OVER (PARTITION BY deptno ORDER BY sal) AS first_name
FROM fv_demo
ORDER BY deptno, sal;
DROP TABLE fv_demo;
```

下面的语句先计算窗口首值，再选出工资等于该首值的行：

```sql
CREATE TABLE fv_f (deptno INT, ename VARCHAR2(20), sal NUMBER);
INSERT INTO fv_f VALUES (10, 'CLARK', 2500);
INSERT INTO fv_f VALUES (10, 'KING', 5000);
SELECT deptno, ename FROM (
  SELECT deptno, ename, sal, FIRST_VALUE(sal) OVER (PARTITION BY deptno ORDER BY sal) AS first_sal
  FROM fv_f
) WHERE sal = first_sal;
DROP TABLE fv_f;
```

下面的语句演示返回窗口中的第一个值：

```sql
SELECT n, FIRST_VALUE(n) OVER (ORDER BY n) AS fv
FROM (SELECT 2 AS n FROM SYS_DUMMY UNION ALL SELECT 1 FROM SYS_DUMMY)
ORDER BY n;
```

下面的语句演示返回窗口内第一个值：

```sql
CREATE TABLE fv_n8 (id INT, sal NUMBER);
INSERT INTO fv_n8 VALUES (1, 1000);
INSERT INTO fv_n8 VALUES (2, 2000);
SELECT id, FIRST_VALUE(sal) OVER (ORDER BY id) AS first_sal FROM fv_n8 ORDER BY id;
DROP TABLE fv_n8;
```
