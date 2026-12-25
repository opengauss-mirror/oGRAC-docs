# CREATE VIEW

## 用途

使用 `CREATE VIEW` 基于查询定义视图。视图本身不单独存储业务数据，查询视图时动态执行其定义查询。视图可用于隐藏复杂连接、限制可见列，或提供稳定的查询接口。

## 前提条件

- 对基表需要 `SELECT` 权限。
- 在自己的模式中创建视图，需要相应权限。
- 在其他用户模式中创建视图，需要更高权限。
- 基表或基视图必须存在，除非使用 `FORCE`。

## 语法

```
CREATE [OR REPLACE] [FORCE] VIEW [schema.]view_name [(column_name [, ...])]
  [WITH READ ONLY]
  AS subquery
```

## 语义

### OR REPLACE

视图已存在时替换定义。省略时，视图已存在会报错。替换后，依赖该视图的对象可能需要重新编译。

替换不改变视图名。后续查询按新定义返回结果。需要保留旧定义时，不要写出 `OR REPLACE`。

下面的语句先创建视图，再用 `OR REPLACE` 替换定义：

```sql
CREATE TABLE v_or2 (id INT, name VARCHAR2(20));
INSERT INTO v_or2 VALUES (1, 'A');
INSERT INTO v_or2 VALUES (2, 'B');
CREATE VIEW v_or2_v AS SELECT id, name FROM v_or2 WHERE id = 1;
CREATE OR REPLACE VIEW v_or2_v AS SELECT id, name FROM v_or2 WHERE id = 2;
SELECT id, name FROM v_or2_v;
DROP VIEW v_or2_v;
DROP TABLE v_or2;
```

### FORCE

即使基表不存在也创建视图。基表补齐之前，查询该视图会失败。省略 `FORCE` 时，基表不存在会报错。基表尚不存在时，必须写出列清单。

`FORCE` 适合先创建视图定义、后补齐基表的场景。基表补齐后，再查询该视图确认定义可以执行。

下面的语句用 `FORCE` 创建视图并查询：

```sql
CREATE FORCE VIEW v_force2 AS SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM v_force2;
DROP VIEW v_force2;
```

基表尚不存在时，用 `FORCE` 并写出列清单：

```sql
CREATE FORCE VIEW v_force (id) AS SELECT id FROM missing_force_t;
CREATE TABLE missing_force_t (id INT);
INSERT INTO missing_force_t VALUES (1);
SELECT id FROM v_force;
DROP VIEW v_force;
DROP TABLE missing_force_t;
```

`OR REPLACE` 和 `FORCE` 可以一起写出。视图已存在时替换定义；基表尚不存在时仍可创建。`FORCE` 也可以和 `WITH READ ONLY` 一起写出。

```sql
CREATE OR REPLACE FORCE VIEW v_orf AS SELECT dummy FROM SYS_DUMMY;
CREATE OR REPLACE FORCE VIEW v_orf AS SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM v_orf;
DROP VIEW v_orf;
CREATE FORCE VIEW v_fro WITH READ ONLY AS SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM v_fro;
DROP VIEW v_fro;
```

### schema.view_name

视图名。省略 `schema` 时，视图创建在当前用户模式中。同一模式中，视图与表共享命名空间，不能与已有表同名。

未加引号的视图名按大写保存。在其他用户模式中创建视图时，需要更高权限。视图名必须符合对象命名规则。

下面的语句在当前模式中创建视图，并按视图名查询：

```sql
CREATE TABLE v_name2 (id INT, name VARCHAR2(20));
INSERT INTO v_name2 VALUES (1, 'A');
CREATE VIEW v_name2_v AS SELECT id, name FROM v_name2;
SELECT id, name FROM v_name2_v;
DROP VIEW v_name2_v;
DROP TABLE v_name2;
```

### 查询视图定义

视图名和列数可以从 `MY_VIEWS` 读取。

```sql
CREATE VIEW dict_v AS SELECT dummy FROM SYS_DUMMY;
SELECT VIEW_NAME, COLUMN_COUNT FROM MY_VIEWS WHERE VIEW_NAME = 'DICT_V';
DROP VIEW dict_v;
```

视图列名、类型和列顺序可以从 `MY_VIEW_COLUMNS` 读取。视图依赖的基表可以从 `MY_DEPENDENCIES` 读取。

```sql
CREATE TABLE dep_t (id INT);
CREATE VIEW dep_v AS SELECT id FROM dep_t;
SELECT VIEW_NAME, COLUMN_NAME, DATA_TYPE, COLUMN_ID FROM MY_VIEW_COLUMNS WHERE VIEW_NAME = 'DEP_V';
SELECT NAME, TYPE, REFERENCED_NAME, REFERENCED_TYPE FROM MY_DEPENDENCIES WHERE NAME = 'DEP_V';
DROP VIEW dep_v;
DROP TABLE dep_t;
```

### column_name

为视图列指定名称。省略时，使用查询结果的列名或别名。如果选择列表包含表达式，建议显式给出列名或在查询中使用别名。列名个数必须与查询结果列数一致。

显式列清单中的列名必须唯一。后续查询视图时，使用这些列名引用结果列。

下面的语句为视图列指定名称：

```sql
CREATE TABLE v_col2 (id INT, name VARCHAR2(20));
INSERT INTO v_col2 VALUES (1, 'A');
CREATE VIEW v_col2_v (emp_id, emp_name) AS SELECT id, name FROM v_col2;
SELECT emp_id, emp_name FROM v_col2_v;
DROP VIEW v_col2_v;
DROP TABLE v_col2;
```

### subquery

定义视图的查询。可以包含 `DISTINCT`、连接、过滤、分组、`HAVING`、表达式、`ORDER BY`、`LIMIT`、集合操作和 `WITH` 子句。视图定义中不要引用尚未创建的对象，除非使用 `FORCE`。

查询视图等价于执行其定义查询。基表数据变化后，再次查询视图可以看到新的结果。定义查询中的表达式应给出别名，或在视图名后写出列名。定义查询中的 `ORDER BY` 和 `LIMIT` 会作用在查询该视图时。需要稳定顺序时，查询视图时仍建议再写 `ORDER BY`。

下面的语句用带过滤条件的查询定义视图：

```sql
CREATE TABLE v_sub2 (id INT, dept_id INT);
INSERT INTO v_sub2 VALUES (1, 10);
INSERT INTO v_sub2 VALUES (2, 20);
CREATE VIEW v_sub2_v AS SELECT id FROM v_sub2 WHERE dept_id = 10;
SELECT id FROM v_sub2_v;
DROP VIEW v_sub2_v;
DROP TABLE v_sub2;
```

定义查询可以写出 `ORDER BY`、`LIMIT`、`UNION` 或 `WITH`：

```sql
CREATE VIEW v_ord AS SELECT dummy FROM SYS_DUMMY ORDER BY dummy;
SELECT dummy FROM v_ord;
DROP VIEW v_ord;
CREATE VIEW v_lim AS SELECT dummy FROM SYS_DUMMY LIMIT 1;
SELECT dummy FROM v_lim;
DROP VIEW v_lim;
CREATE VIEW v_un AS SELECT dummy FROM SYS_DUMMY UNION SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM v_un;
DROP VIEW v_un;
CREATE VIEW v_with AS WITH q AS (SELECT dummy FROM SYS_DUMMY) SELECT dummy FROM q;
SELECT dummy FROM v_with;
DROP VIEW v_with;
```

### WITH READ ONLY

视图只读。不能通过该视图插入、更新或删除数据。`WITH READ ONLY` 写在视图名或列清单之后、`AS` 之前。

只读视图仍可查询。需要通过视图修改数据时，不要写出 `WITH READ ONLY`，并为该视图创建 `INSTEAD OF` 触发器。

下面的语句创建只读视图并查询：

```sql
CREATE TABLE v_ro2 (id INT, name VARCHAR2(20));
INSERT INTO v_ro2 VALUES (1, 'A');
CREATE VIEW v_ro2_v WITH READ ONLY AS SELECT id, name FROM v_ro2;
SELECT id, name FROM v_ro2_v;
DROP VIEW v_ro2_v;
DROP TABLE v_ro2;
```

### 查询与更新

查询视图等价于执行其定义查询。对简单视图的更新是否允许，取决于视图定义是否能唯一映射到基表行。对视图执行 `INSERT` 时，需要基于 `INSTEAD OF` 触发器。

删除基表后，依赖该表的视图会失效。

更新视图定义时使用 `OR REPLACE`。

## 示例

### 创建并查询视图

```sql
CREATE TABLE v_emp (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO v_emp VALUES (1, 'A', 10);
INSERT INTO v_emp VALUES (2, 'B', 20);
CREATE VIEW v_emp_v AS SELECT id, name FROM v_emp WHERE dept_id = 10;
SELECT * FROM v_emp_v;
CREATE OR REPLACE VIEW v_emp_v (emp_id, emp_name) AS
SELECT id, name FROM v_emp;
SELECT * FROM v_emp_v ORDER BY emp_id;
CREATE VIEW v_emp_ro WITH READ ONLY AS SELECT id, name FROM v_emp;
SELECT * FROM v_emp_ro ORDER BY id;
DROP VIEW v_emp_ro;
DROP VIEW v_emp_v;
DROP TABLE v_emp;
```

### 使用 FORCE 创建视图

`FORCE` 允许在基表尚不存在时先创建视图。基表尚不存在时必须写出列清单。下面的语句用已存在的 `SYS_DUMMY` 演示 `FORCE` 写法：

```sql
CREATE FORCE VIEW v_force AS SELECT dummy FROM SYS_DUMMY;
SELECT * FROM v_force;
DROP VIEW v_force;
```

`OR REPLACE` 可以和 `FORCE` 一起写出，用于替换已有视图定义：

```sql
CREATE OR REPLACE FORCE VIEW v_orf2 AS SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM v_orf2;
DROP VIEW v_orf2;
```

### 查询只读视图

```sql
CREATE TABLE v_emp3 (id INT, name VARCHAR2(20));
INSERT INTO v_emp3 VALUES (1, 'A');
CREATE VIEW v_emp3_ro WITH READ ONLY AS SELECT id, name FROM v_emp3;
SELECT id, name FROM v_emp3_ro;
DROP VIEW v_emp3_ro;
DROP TABLE v_emp3;
```

### 基于连接创建视图

```sql
CREATE TABLE v_dept (dept_id INT, dept_name VARCHAR2(20));
CREATE TABLE v_emp4 (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO v_dept VALUES (10, 'ACCOUNTING');
INSERT INTO v_emp4 VALUES (1, 'A', 10);
CREATE VIEW v_emp_dept AS
SELECT e.id, e.name, d.dept_name
FROM v_emp4 e, v_dept d
WHERE e.dept_id = d.dept_id;
SELECT * FROM v_emp_dept;
DROP VIEW v_emp_dept;
DROP TABLE v_emp4;
DROP TABLE v_dept;
```

### 使用限制

- 视图名在同一模式中不能与已有表或视图同名。
- 显式给出列清单时，列数必须与查询结果列数一致。
- 查询选择列表中的表达式应给出别名，或在视图名后写出列名。
- `WITH READ ONLY` 视图不能通过该视图插入、更新或删除数据。
- 删除基表后，依赖该表的视图会失效。
- 省略 `FORCE` 时，基表必须已经存在。
- 基表尚不存在时，`FORCE` 视图必须写出列清单。

### 通过简单视图查询基表变化

```sql
CREATE TABLE v_emp5 (id INT, name VARCHAR2(20));
INSERT INTO v_emp5 VALUES (1, 'A');
CREATE VIEW v_emp5_v AS SELECT id, name FROM v_emp5;
INSERT INTO v_emp5 VALUES (2, 'B');
SELECT id, name FROM v_emp5_v ORDER BY id;
DROP VIEW v_emp5_v;
DROP TABLE v_emp5;
```

查询视图时执行其定义查询，因此能看到基表后来插入的行。

### 用列清单创建只读视图

```sql
CREATE TABLE v_emp6 (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO v_emp6 VALUES (1, 'A', 10);
INSERT INTO v_emp6 VALUES (2, 'B', 20);
CREATE VIEW v_emp6_v (emp_id, emp_name) WITH READ ONLY AS
SELECT id, name FROM v_emp6 WHERE dept_id = 10;
SELECT emp_id, emp_name FROM v_emp6_v;
DROP VIEW v_emp6_v;
DROP TABLE v_emp6;
```

显式列清单必须与查询结果列数一致。`WITH READ ONLY` 视图只能查询，不能通过该视图修改基表数据。

### 简单视图的更新限制

查询视图等价于执行其定义查询。对简单视图执行 `UPDATE` 时，需要基于 `INSTEAD OF` 触发器。没有该触发器时，更新失败。

```sql
CREATE TABLE v_upd (id INT, name VARCHAR2(20));
INSERT INTO v_upd VALUES (1, 'A');
CREATE VIEW v_upd_v AS SELECT id, name FROM v_upd;
SELECT id, name FROM v_upd_v;
-- UPDATE v_upd_v SET name = 'A1' WHERE id = 1;
DROP VIEW v_upd_v;
DROP TABLE v_upd;
```

需要通过视图修改数据时，先为该视图创建 `INSTEAD OF` 触发器。只读视图不能通过该视图插入、更新或删除数据。

### 基于分组查询创建视图

视图定义可以包含分组。下面的语句创建按部门统计人数的视图：

```sql
CREATE TABLE v_grp (id INT, dept_id INT);
INSERT INTO v_grp VALUES (1, 10);
INSERT INTO v_grp VALUES (2, 10);
INSERT INTO v_grp VALUES (3, 20);
CREATE VIEW v_grp_v (dept_id, cnt) AS
SELECT dept_id, COUNT(*) FROM v_grp GROUP BY dept_id;
SELECT dept_id, cnt FROM v_grp_v ORDER BY dept_id;
DROP VIEW v_grp_v;
DROP TABLE v_grp;
```

分组视图的列名应显式给出，或在查询中使用别名。这类视图通常只用于查询。定义查询还可以写出 `HAVING`：

```sql
CREATE VIEW v_gb AS SELECT dummy, COUNT(*) AS cnt FROM SYS_DUMMY GROUP BY dummy HAVING COUNT(*) > 0;
SELECT dummy, cnt FROM v_gb;
DROP VIEW v_gb;
```

定义查询还可以写出 `DISTINCT`：

```sql
CREATE VIEW v_dist AS SELECT DISTINCT dummy FROM SYS_DUMMY;
SELECT dummy FROM v_dist;
DROP VIEW v_dist;
```

### 替换视图定义后重新查询

```sql
CREATE TABLE v_rep (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO v_rep VALUES (1, 'A', 10);
INSERT INTO v_rep VALUES (2, 'B', 20);
CREATE VIEW v_rep_v AS SELECT id, name FROM v_rep WHERE dept_id = 10;
SELECT * FROM v_rep_v;
CREATE OR REPLACE VIEW v_rep_v AS SELECT id, name FROM v_rep WHERE dept_id = 20;
SELECT * FROM v_rep_v;
DROP VIEW v_rep_v;
DROP TABLE v_rep;
```

`OR REPLACE` 替换视图定义后，后续查询按新定义返回结果。

### 基于过滤查询创建视图后再查询基表变化

```sql
CREATE TABLE v_chg4 (id INT, dept_id INT);
INSERT INTO v_chg4 VALUES (1, 10);
CREATE VIEW v_chg4_v AS SELECT id FROM v_chg4 WHERE dept_id = 10;
INSERT INTO v_chg4 VALUES (2, 10);
SELECT id FROM v_chg4_v ORDER BY id;
DROP VIEW v_chg4_v;
DROP TABLE v_chg4;
```

视图不单独保存业务数据。基表插入新行后，再次查询视图可以看到新行。

### 基于连接创建视图后查询

```sql
CREATE TABLE v_join_e4 (id INT, dept_id INT, name VARCHAR2(20));
CREATE TABLE v_join_d4 (dept_id INT, dept_name VARCHAR2(20));
INSERT INTO v_join_e4 VALUES (1, 10, 'A');
INSERT INTO v_join_d4 VALUES (10, '销售');
CREATE VIEW v_join4 AS SELECT e.name, d.dept_name FROM v_join_e4 e JOIN v_join_d4 d ON e.dept_id = d.dept_id;
SELECT name, dept_name FROM v_join4;
DROP VIEW v_join4;
DROP TABLE v_join_e4;
DROP TABLE v_join_d4;
```

### 用列清单创建视图

```sql
CREATE TABLE v_col6 (id INT, name VARCHAR2(20));
INSERT INTO v_col6 VALUES (1, 'A');
CREATE VIEW v_col6_v (emp_id, emp_name) AS SELECT id, name FROM v_col6;
SELECT emp_id, emp_name FROM v_col6_v;
DROP VIEW v_col6_v;
DROP TABLE v_col6;
```

列清单的列数必须与查询结果列数一致。

### 按部门汇总工资后查询视图

```sql
CREATE TABLE v_gp7 (dept_id INT, salary NUMBER);
INSERT INTO v_gp7 VALUES (10, 1000);
INSERT INTO v_gp7 VALUES (10, 2000);
CREATE VIEW v_gp7_v AS SELECT dept_id, SUM(salary) AS total FROM v_gp7 GROUP BY dept_id;
SELECT dept_id, total FROM v_gp7_v;
DROP VIEW v_gp7_v;
DROP TABLE v_gp7;
```

### 创建只读视图后查询

```sql
CREATE TABLE v_ro8b (id INT, name VARCHAR2(20));
INSERT INTO v_ro8b VALUES (1, 'A');
CREATE VIEW v_ro8b_v WITH READ ONLY AS SELECT id, name FROM v_ro8b;
SELECT id, name FROM v_ro8b_v;
DROP VIEW v_ro8b_v;
DROP TABLE v_ro8b;
```

### 用 OR REPLACE 收窄视图过滤条件

```sql
CREATE TABLE v_or9 (id INT);
INSERT INTO v_or9 VALUES (1);
CREATE VIEW v_or9_v AS SELECT id FROM v_or9;
CREATE OR REPLACE VIEW v_or9_v AS SELECT id FROM v_or9 WHERE id = 1;
SELECT id FROM v_or9_v;
DROP VIEW v_or9_v;
DROP TABLE v_or9;
```

### 用列清单为视图列指定名称

```sql
CREATE TABLE v_col10 (id INT, name VARCHAR2(20));
INSERT INTO v_col10 VALUES (1, 'A');
CREATE VIEW v_col10_v (emp_id, emp_name) AS SELECT id, name FROM v_col10;
SELECT emp_id, emp_name FROM v_col10_v;
DROP VIEW v_col10_v;
DROP TABLE v_col10;
```
