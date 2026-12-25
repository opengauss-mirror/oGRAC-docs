# 函数示例准备

聚合函数、分析函数和层次函数示例使用下列表。

```sql
DROP TABLE IF EXISTS emp_func_demo;
CREATE TABLE emp_func_demo (
  empno INT,
  ename VARCHAR2(20),
  sal NUMBER,
  comm NUMBER,
  deptno INT,
  mgr INT
);
INSERT INTO emp_func_demo VALUES (1, 'KING', 5000, NULL, 10, NULL);
INSERT INTO emp_func_demo VALUES (2, 'BLAKE', 3000, 100, 30, 1);
INSERT INTO emp_func_demo VALUES (3, 'CLARK', 2500, 200, 10, 1);
```
