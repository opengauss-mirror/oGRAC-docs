# DROP VIEW

## 用途

`DROP VIEW` 删除视图。删除视图不会删除其基表或基视图。

删除视图后，依赖该视图的查询、其他视图和同义词会失效。需要继续使用这些对象时，应先改写依赖，再删除视图。

## 前提条件

- 删除自己的视图需要相应权限。
- 删除其他用户的视图需要更高权限。
- 视图必须已经存在，除非指定 `IF EXISTS`。

## 语法

```
DROP VIEW [IF EXISTS] [schema.]view_name [CASCADE CONSTRAINTS]
```

## 语义

### IF EXISTS

视图不存在时不报错。省略时，视图不存在会报错。

### schema.view_name

要删除的视图名。省略 `schema` 时，删除当前用户模式中的视图。

删除视图后，依赖该视图的其他视图会失效。视图上的注释和权限一并失效。视图本身不保存业务数据，因此删除视图不会删除基表中的行。

### CASCADE CONSTRAINTS

同时处理依赖该视图的约束关系。省略时，按普通方式删除视图。

### 事务

`DROP VIEW` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除视图

下面的语句创建视图后删除该视图：

```sql
CREATE TABLE dv_demo (id INT);
CREATE VIEW dv_demo_v AS SELECT id FROM dv_demo;
DROP VIEW dv_demo_v;
DROP TABLE dv_demo;
```

### 视图不存在时不报错

```sql
DROP VIEW IF EXISTS dv_missing_v;
```

### 删除视图后基表仍在

```sql
CREATE TABLE dv_base (id INT, name VARCHAR2(20));
INSERT INTO dv_base VALUES (1, 'A');
CREATE VIEW dv_base_v AS SELECT id, name FROM dv_base;
SELECT * FROM dv_base_v;
DROP VIEW dv_base_v;
SELECT id, name FROM dv_base;
DROP TABLE dv_base;
```

## 使用限制

- 视图必须已经存在。
- 删除视图不会删除基表。
- 删除后，依赖该视图的其他视图可能失效。

### 删除视图后继续查询基表

```sql
CREATE TABLE dv_q (id INT, name VARCHAR2(20));
INSERT INTO dv_q VALUES (1, 'A');
CREATE VIEW dv_q_v AS SELECT id, name FROM dv_q;
DROP VIEW dv_q_v;
SELECT id, name FROM dv_q;
DROP TABLE dv_q;
```

### 删除基于连接的视图

```sql
CREATE TABLE dv_e (id INT, dept_id INT);
CREATE TABLE dv_d (dept_id INT, dept_name VARCHAR2(20));
INSERT INTO dv_e VALUES (1, 10);
INSERT INTO dv_d VALUES (10, '销售');
CREATE VIEW dv_ed AS
SELECT e.id, d.dept_name FROM dv_e e, dv_d d WHERE e.dept_id = d.dept_id;
SELECT * FROM dv_ed;
DROP VIEW dv_ed;
SELECT id FROM dv_e;
DROP TABLE dv_e;
DROP TABLE dv_d;
```

删除连接视图后，两张基表仍然保留，基表数据不受影响。

### 删除视图不会删除基表

```sql
CREATE TABLE dv_t4 (id INT);
INSERT INTO dv_t4 VALUES (1);
CREATE VIEW dv_t4_v AS SELECT id FROM dv_t4;
DROP VIEW dv_t4_v;
SELECT id FROM dv_t4;
DROP TABLE dv_t4;
```

### 删除视图不删除基表

删除视图后，基表和基表中的数据仍然保留。

### 删除后可以重新创建同名视图

```sql
CREATE TABLE dv_n7 (id INT);
CREATE VIEW dv_n7_v AS SELECT id FROM dv_n7;
DROP VIEW dv_n7_v;
CREATE VIEW dv_n7_v AS SELECT id FROM dv_n7;
DROP VIEW dv_n7_v;
DROP TABLE dv_n7;
```

### 使用 CASCADE CONSTRAINTS 删除视图

```sql
CREATE TABLE dv_cas (id INT);
CREATE VIEW dv_cas_v AS SELECT id FROM dv_cas;
DROP VIEW dv_cas_v CASCADE CONSTRAINTS;
DROP TABLE dv_cas;
```
