# LAST_VALUE

## 语法

```
LAST_VALUE(expr [IGNORE NULLS]) OVER (analytic_clause)
```

## 用途

`LAST_VALUE` 是分析函数。它返回有序值集合中的最后一个值。

- `expr`：取值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

返回窗口末行的值。未指定窗口且指定了 `ORDER BY` 时，默认窗口从分区第一行到当前行。需要取整个窗口的末值时，应显式写出窗口范围。

## 参数

- `expr`：取值表达式。

- `analytic_clause`：分区、排序和窗口范围。详见 [分析函数](analytic_functions.md)。

## 返回值

返回窗口末行的值。未指定窗口且指定了 `ORDER BY` 时，默认窗口从分区第一行到当前行。需要取整个窗口的末值时，应显式写出窗口范围。

## 空值

窗口末行的值为 `NULL` 时，返回 `NULL`。指定 `IGNORE NULLS` 时，跳过空值，返回窗口中最后一个非空值。窗口中全部为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回窗口最后一行的值：

```sql
SELECT n, LAST_VALUE(n) OVER (ORDER BY n ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY);
SELECT n, LAST_VALUE(n IGNORE NULLS) OVER (ORDER BY n NULLS LAST ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_n
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT NULL FROM SYS_DUMMY);

CREATE TABLE lv_demo (deptno INT, ename VARCHAR2(20), sal NUMBER);
INSERT INTO lv_demo VALUES (10, 'CLARK', 2500);
INSERT INTO lv_demo VALUES (10, 'KING', 5000);
INSERT INTO lv_demo VALUES (30, 'BLAKE', 3000);
SELECT deptno, ename, sal,
       LAST_VALUE(ename) OVER (
         PARTITION BY deptno ORDER BY sal
         ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) AS last_name
FROM lv_demo
ORDER BY deptno, sal;
DROP TABLE lv_demo;
```

未写出完整窗口时，默认窗口只到当前行。下面的语句对照默认窗口和完整窗口：

```sql
SELECT n,
       LAST_VALUE(n) OVER (ORDER BY n) AS last_to_current,
       LAST_VALUE(n) OVER (ORDER BY n ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_all
FROM (SELECT 1 AS n FROM SYS_DUMMY UNION ALL SELECT 2 FROM SYS_DUMMY UNION ALL SELECT 3 FROM SYS_DUMMY)
ORDER BY n;
```

下面的语句演示返回窗口内最后一个值：

```sql
CREATE TABLE lv_t4 (deptno INT, sal NUMBER);
INSERT INTO lv_t4 VALUES (10, 2500);
INSERT INTO lv_t4 VALUES (10, 5000);
INSERT INTO lv_t4 VALUES (30, 3000);
SELECT deptno, sal, LAST_VALUE(sal) OVER (PARTITION BY deptno ORDER BY sal ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_sal FROM lv_t4 ORDER BY deptno, sal;
DROP TABLE lv_t4;
```

```sql
SELECT LAST_VALUE(n IGNORE NULLS) OVER (ORDER BY n NULLS LAST ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) FROM (SELECT 1 AS n FROM SYS_DUMMY);
```

下面的语句演示取整个窗口的末值：

```sql
CREATE TABLE lv_n8 (id INT, sal NUMBER);
INSERT INTO lv_n8 VALUES (1, 1000);
INSERT INTO lv_n8 VALUES (2, 2000);
SELECT id, LAST_VALUE(sal) OVER (ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_sal FROM lv_n8 ORDER BY id;
DROP TABLE lv_n8;
```
