# 简单表达式

简单表达式指定列、伪列、常量、序列值或空值。

```
[schema.][table.]column
[schema.]table.ROWID
[schema.]sequence.NEXTVAL
[schema.]sequence.CURRVAL
literal
NULL
```

## 列

列名可以单独写出，也可以用表名、视图名或别名限定。需要引用其他模式中的对象时，再在前面加上模式名。

多表查询中列名重复时，必须限定列名。省略限定时，数据库按当前语句可见的对象解析该名称。对象引用规则见 [SQL 语句中模式对象及其部分的语法](../basic_elements/schema_object_references.md)。

```sql
CREATE TABLE emp_demo (id INT, name VARCHAR2(20));
INSERT INTO emp_demo VALUES (1, 'SMITH');
SELECT name FROM emp_demo;
SELECT emp_demo.name FROM emp_demo;
SELECT e.name FROM emp_demo e;
DROP TABLE emp_demo;
```

## 伪列

`ROWID` 用表名或视图名限定。`ROWSCN` 用表名限定，不能从视图中选择。未限定时，只能在单表查询中直接写 `ROWID` 或 `ROWSCN`。伪列用法见 [ROWID 伪列](../pseudocolumns/rowid_pseudocolumn.md)、[ROWNUM 伪列](../pseudocolumns/rownum_pseudocolumn.md) 和 [ROWSCN 伪列](../pseudocolumns/rowscn_pseudocolumn.md)。

```sql
CREATE TABLE emp_demo (id INT, name VARCHAR2(20));
INSERT INTO emp_demo VALUES (1, 'SMITH');
SELECT ROWID, emp_demo.ROWID, ROWNUM, ROWSCN FROM emp_demo;
DROP TABLE emp_demo;
```

层次查询伪列 `LEVEL`、`CONNECT_BY_ISLEAF`、`CONNECT_BY_ISCYCLE` 只能出现在带 `CONNECT BY` 的查询中。见 [层次查询伪列](../pseudocolumns/hierarchical_query_pseudocolumns.md)。

## 序列值

`NEXTVAL` 和 `CURRVAL` 必须用序列名限定。访问其他模式中的序列时，写成 `schema.sequence.NEXTVAL`。使用位置和限制见 [序列伪列](../pseudocolumns/sequence_pseudocolumns.md)。

```sql
CREATE SEQUENCE seq_demo START WITH 1;
SELECT seq_demo.NEXTVAL, seq_demo.CURRVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_demo;
```

## 常量和空值

常量包括字符、数值、日期时间和间隔字面量。写法见 [字面量](../basic_elements/literals.md)。`NULL` 表示空值，见 [NULL](../basic_elements/nulls.md)。

一些合法的简单表达式：

```
employees.last_name
'this is a text string'
10
DATE '2020-03-08'
NULL
```

```sql
SELECT dummy, 1, 'text', DATE '2020-03-08', SYSDATE, NULL FROM SYS_DUMMY;
```

## 在更新和过滤中使用简单表达式

列名和常量都可以作为简单表达式。下面的语句用常量更新一列，并按列值过滤：

```sql
CREATE TABLE sx_demo (id INT, name VARCHAR2(20));
INSERT INTO sx_demo VALUES (1, 'SMITH');
INSERT INTO sx_demo VALUES (2, 'ALLEN');
UPDATE sx_demo SET name = 'SCOTT' WHERE id = 1;
SELECT id, name FROM sx_demo WHERE name = 'SCOTT';
DROP TABLE sx_demo;
```

## 使用限制

- 多表查询中列名重复时，必须限定列名。
- `ROWID` 和 `ROWSCN` 未限定时，只能在单表查询中直接写出。
- `ROWSCN` 不能从视图中选择。
- `NEXTVAL` 和 `CURRVAL` 必须用序列名限定。
- 伪列不能插入、更新或删除。

下面的语句在单表查询中选择列、伪列和常量：

```sql
CREATE TABLE sx_lim (id INT, name VARCHAR2(20));
INSERT INTO sx_lim VALUES (1, 'A');
SELECT id, name, ROWID, ROWNUM, ROWSCN, 'X' FROM sx_lim;
DROP TABLE sx_lim;
```
