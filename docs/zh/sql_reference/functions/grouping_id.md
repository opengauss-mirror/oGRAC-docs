# GROUPING_ID

## 语法

```
GROUPING_ID(expr [, expr]...)
```

## 用途

`GROUPING_ID` 返回分组表达式对应的位向量编号。

- `expr`：分组表达式。

返回整数编号。

## 参数

- `expr`：分组表达式。

## 返回值

返回整数编号。

## 空值

该函数根据分组列组合返回标识值，不因普通空值改变语义。

## 示例

下面的语句返回分组位向量编号：

```sql
SELECT dummy, GROUPING_ID(dummy)
FROM SYS_DUMMY
GROUP BY ROLLUP(dummy);
SELECT dummy, GROUPING_ID(dummy)
FROM SYS_DUMMY
GROUP BY CUBE(dummy);

CREATE TABLE gid_demo (deptno INT, job VARCHAR2(20), sal NUMBER);
INSERT INTO gid_demo VALUES (10, 'CLERK', 1000);
INSERT INTO gid_demo VALUES (10, 'MANAGER', 2500);
INSERT INTO gid_demo VALUES (20, 'CLERK', 1200);
SELECT deptno, job, SUM(sal) AS sum_sal, GROUPING_ID(deptno, job) AS gid
FROM gid_demo
GROUP BY ROLLUP(deptno, job)
ORDER BY deptno, job;
DROP TABLE gid_demo;
```

下面的语句只返回超聚合行：

```sql
CREATE TABLE gid_f (deptno INT, job VARCHAR2(20), sal NUMBER);
INSERT INTO gid_f VALUES (10, 'CLERK', 1000);
SELECT deptno, SUM(sal), GROUPING_ID(deptno) FROM gid_f GROUP BY ROLLUP(deptno) HAVING GROUPING_ID(deptno) = 1;
DROP TABLE gid_f;
```

`GROUPING_ID` 可以同时接收多个分组表达式。下面的语句按编号区分明细行和总计行：

```sql
CREATE TABLE gid_c (deptno INT, job VARCHAR2(20), sal NUMBER);
INSERT INTO gid_c VALUES (10, 'CLERK', 1000);
INSERT INTO gid_c VALUES (20, 'CLERK', 1200);
SELECT deptno, job, SUM(sal), GROUPING_ID(deptno, job)
FROM gid_c
GROUP BY CUBE(deptno, job)
ORDER BY deptno, job;
DROP TABLE gid_c;
```

下面的语句演示用 GROUPING_ID 识别超聚合行：

```sql
CREATE TABLE gid_t4 (dept_id INT, salary NUMBER);
INSERT INTO gid_t4 VALUES (10, 1000);
INSERT INTO gid_t4 VALUES (20, 1500);
SELECT dept_id, SUM(salary), GROUPING_ID(dept_id) FROM gid_t4 GROUP BY ROLLUP (dept_id) ORDER BY GROUPING_ID(dept_id), dept_id;
DROP TABLE gid_t4;
```

```sql
SELECT dept_id, GROUPING_ID(dept_id) FROM (SELECT 10 AS dept_id FROM SYS_DUMMY) GROUP BY ROLLUP (dept_id);
```

下面的语句演示普通分组行的 GROUPING_ID 为 0：

```sql
CREATE TABLE gid_n7 (dept_id INT, salary NUMBER);
INSERT INTO gid_n7 VALUES (10, 1000);
SELECT dept_id, GROUPING_ID(dept_id) FROM gid_n7 GROUP BY dept_id;
DROP TABLE gid_n7;
```
