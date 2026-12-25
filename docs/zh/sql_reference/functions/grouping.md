# GROUPING

## 语法

```
GROUPING(expr)
```

## 用途

`GROUPING` 标识一行是否由 `ROLLUP` 或 `CUBE` 生成的超聚合行。

- `expr`：分组表达式。

超聚合行返回 1，否则返回 0。

## 参数

- `expr`：分组表达式。

## 返回值

超聚合行返回 1，否则返回 0。

## 空值

该函数根据分组列是否由 `ROLLUP`、`CUBE` 或 `GROUPING SETS` 生成，返回 0 或 1，不因普通空值改变语义。

## 示例

下面的语句标识超聚合行：

```sql
SELECT dummy, GROUPING(dummy)
FROM SYS_DUMMY
GROUP BY ROLLUP(dummy);
SELECT dummy, GROUPING(dummy)
FROM SYS_DUMMY
GROUP BY CUBE(dummy);

CREATE TABLE grp_demo (deptno INT, job VARCHAR2(20), sal NUMBER);
INSERT INTO grp_demo VALUES (10, 'CLERK', 1000);
INSERT INTO grp_demo VALUES (10, 'MANAGER', 2500);
INSERT INTO grp_demo VALUES (20, 'CLERK', 1200);
SELECT deptno, job, SUM(sal) AS sum_sal, GROUPING(deptno) AS g_dept, GROUPING(job) AS g_job
FROM grp_demo
GROUP BY ROLLUP(deptno, job)
ORDER BY deptno, job;
DROP TABLE grp_demo;
```

下面的语句只返回超聚合行：

```sql
CREATE TABLE grp_f (deptno INT, job VARCHAR2(20), sal NUMBER);
INSERT INTO grp_f VALUES (10, 'CLERK', 1000);
INSERT INTO grp_f VALUES (20, 'CLERK', 1200);
SELECT deptno, SUM(sal) FROM grp_f GROUP BY ROLLUP(deptno) HAVING GROUPING(deptno) = 1;
DROP TABLE grp_f;
```

下面的语句同时标识部门和岗位的超聚合行：

```sql
CREATE TABLE grp_c (deptno INT, job VARCHAR2(20), sal NUMBER);
INSERT INTO grp_c VALUES (10, 'CLERK', 1000);
INSERT INTO grp_c VALUES (20, 'MANAGER', 2500);
SELECT deptno, job, SUM(sal), GROUPING(deptno), GROUPING(job)
FROM grp_c
GROUP BY CUBE(deptno, job)
ORDER BY deptno, job;
DROP TABLE grp_c;
```

下面的语句演示用 GROUPING 识别超聚合行：

```sql
CREATE TABLE gp_f6 (dept_id INT, salary NUMBER);
INSERT INTO gp_f6 VALUES (10, 1000);
INSERT INTO gp_f6 VALUES (20, 1500);
SELECT dept_id, SUM(salary), GROUPING(dept_id) FROM gp_f6 GROUP BY ROLLUP (dept_id) ORDER BY GROUPING(dept_id), dept_id;
DROP TABLE gp_f6;
```
