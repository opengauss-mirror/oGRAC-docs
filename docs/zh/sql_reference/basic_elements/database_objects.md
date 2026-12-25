# 数据库对象

数据库识别两类对象：属于某个模式的对象，以及不属于任何模式的对象。

## 模式对象

模式是一组逻辑数据结构，也就是模式对象的集合。模式由数据库用户拥有，并且与该用户同名。每个用户拥有一个模式。模式对象可用 SQL 创建和维护。模式对象包括：

- 表
- 视图
- 索引
- 序列
- 同义词
- 约束
- 触发器
- 过程
- 函数
- 包
- 类型
- 外部过程库

各类对象的创建语句见对应的 `CREATE` 章节。例如，表见 [CREATE TABLE](../statements/create_table.md)，索引见 [CREATE INDEX](../statements/create_index.md)，同义词见 [CREATE SYNONYM](../statements/create_synonym.md)。

## 非模式对象

下列对象也保存在数据库中，可用 SQL 创建和维护，但不属于某个业务模式：

- 用户
- 角色
- 表空间
- 目录
- 概要文件
- 租户

用户见 [CREATE USER](../statements/create_user.md)。角色见 [CREATE ROLE](../statements/create_role.md)。表空间见 [CREATE TABLESPACE](../statements/create_tablespace.md)。

创建大多数数据库对象时必须提供名称。命名规则见 [数据库对象名和限定符](database_object_names.md)。在 SQL 语句中引用对象及其部分的写法见 [SQL 语句中模式对象及其部分的语法](schema_object_references.md)。

## 示例

下面的语句创建一张表和一个视图。表属于当前模式，视图基于该表：

```sql
CREATE TABLE obj_demo (id INT, name VARCHAR2(20));
INSERT INTO obj_demo VALUES (1, 'A');
CREATE VIEW obj_demo_v AS SELECT id, name FROM obj_demo;
SELECT * FROM obj_demo_v;
DROP VIEW obj_demo_v;
DROP TABLE obj_demo;
```

同一模式中，表名和视图名不能重复。删除表后，依赖该表的视图会失效。

序列和同义词也属于模式对象。下面的语句创建序列和同义词，再通过同义词查询原表：

```sql
CREATE TABLE obj_demo (id INT, name VARCHAR2(20));
INSERT INTO obj_demo VALUES (1, 'A');
CREATE SEQUENCE obj_demo_seq START WITH 1;
CREATE SYNONYM obj_demo_syn FOR obj_demo;
SELECT obj_demo_seq.NEXTVAL FROM SYS_DUMMY;
SELECT id, name FROM obj_demo_syn;
DROP SYNONYM obj_demo_syn;
DROP SEQUENCE obj_demo_seq;
DROP TABLE obj_demo;
```

## 索引和约束也属于模式对象

索引和约束随表一起保存在模式中。下面的语句创建带主键的表，并查询该表：

```sql
CREATE TABLE obj_pk (id INT PRIMARY KEY, name VARCHAR2(20));
INSERT INTO obj_pk VALUES (1, 'A');
SELECT id, name FROM obj_pk;
DROP TABLE obj_pk;
```

## 使用限制

- 同一模式中，表名和视图名不能重复。
- 模式对象属于创建它的用户模式。
- 用户、角色、表空间、目录、概要文件和租户不属于业务模式。
- 删除表后，依赖该表的视图会失效。
- 对象命名规则见 [数据库对象名和限定符](database_object_names.md)。

## 按模式查询当前用户的表

```sql
CREATE TABLE obj_my (id INT, name VARCHAR2(20));
INSERT INTO obj_my VALUES (1, 'A');
SELECT table_name FROM my_tables WHERE table_name = 'OBJ_MY';
DROP TABLE obj_my;
```

`MY_TABLES` 列出当前用户拥有的表。删除表后，该表不再出现在结果中。
