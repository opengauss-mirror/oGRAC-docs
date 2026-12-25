# SQL 语句中模式对象及其部分的语法

本章说明如何在 SQL 语句中引用模式对象及其部分，包括：

- 引用对象的一般语法
- 数据库如何解析对象引用
- 如何引用其他模式中的对象
- 如何引用表分区

引用对象或其部分的一般写法如下：

```
[schema.]object[.part]
```

- `object` 是对象名。
- `schema` 是包含该对象的模式。模式限定符用于引用其他模式中的对象。引用其他模式中的对象时，当前用户必须具备相应权限。省略 `schema` 时，数据库假定引用的是当前用户模式中的对象。
- `part` 是对象的一部分，例如列名或分区名。不是所有对象都有部分。

只有模式对象可以用模式名限定。非模式对象不能用模式名限定。公共同义词可以直接用同义词名引用。

对象引用中分隔各部分的句点两侧可以有空格，习惯上省略这些空格。

```sql
CREATE TABLE obj_demo (id INT, name VARCHAR2(20));
INSERT INTO obj_demo VALUES (1, 'A');
SELECT obj_demo.id, SYS.obj_demo.name FROM SYS.obj_demo;
DROP TABLE obj_demo;
```

## 数据库如何解析模式对象引用

在 SQL 语句中引用对象时，数据库根据语句上下文，在相应命名空间中查找该对象。找到对象后，再按语句要求执行操作。如果在相应命名空间中找不到该对象，语句报错。

下面的语句向名为 `obj_demo` 的对象插入一行：

```sql
CREATE TABLE obj_demo (id INT);
INSERT INTO obj_demo VALUES (1);
DROP TABLE obj_demo;
```

根据语句上下文，`obj_demo` 可以是：

- 当前模式中的表
- 当前模式中的视图
- 指向表或视图的私有同义词
- 公共同义词

数据库总是先在当前模式的命名空间中解析对象引用，再考虑当前模式之外的命名空间。解析顺序如下：

1. 先在当前模式中查找表、视图和私有同义词。如果对象是私有同义词，数据库继续查找该同义词指向的对象。该对象可以位于当前模式、其他模式，也可以是另一个同义词。
2. 如果在该命名空间中找到对象，数据库尝试按语句操作该对象。对象类型与语句不匹配时，语句报错。例如，`INSERT` 的目标必须是表、视图，或解析到表或视图的同义词。如果该名称对应的是序列，语句报错。
3. 如果前面的命名空间中都没有该对象，数据库再查找公共同义词。找到后按语句操作该对象。对象类型与语句不匹配时，语句报错。

```sql
CREATE TABLE obj_demo (id INT);
CREATE SYNONYM syn_obj_demo FOR obj_demo;
SELECT * FROM syn_obj_demo;
CREATE PUBLIC SYNONYM pub_obj_demo FOR obj_demo;
SELECT * FROM pub_obj_demo;
DROP SYNONYM syn_obj_demo;
DROP PUBLIC SYNONYM pub_obj_demo;
DROP TABLE obj_demo;
```

对象不存在时，语句报错。例如，查询 `SYS.name_should_not_exist` 会报对象不存在。

## 引用其他模式中的对象

引用其他模式中的对象时，在对象名前加上模式名：

```
schema.object
```

```sql
CREATE TABLE obj_demo (id INT);
SELECT * FROM SYS.obj_demo;
DROP TABLE obj_demo;
```

当前用户访问自己模式中的对象时，可以省略模式名。访问其他用户模式下的同名表时，写成 `schema.obj_demo`，并把 `schema` 换成实际模式名。当前用户必须具备访问该对象的权限。

## 引用分区表

表可以分区。分区后，这些模式对象由若干分区组成，各分区具有相同的逻辑属性。例如，同一张表的各个分区共享相同的列定义和约束定义。

分区扩展名允许把分区当作访问范围，只处理某一个分区中的行。查询分区表时，可以写：

```
table PARTITION (partition_name)
```

```sql
CREATE TABLE part_demo (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO part_demo VALUES (1);
INSERT INTO part_demo VALUES (12);
SELECT * FROM part_demo PARTITION (p1);
DROP TABLE part_demo;
```

`SELECT * FROM part_demo PARTITION (p1)` 只返回分区 `p1` 中的行。

也可以不使用分区扩展名，改用 `WHERE` 按分区键限定范围。分区表的创建见 [CREATE TABLE](../statements/create_table.md)。查询写法见 [SELECT](../statements/select.md)。从分区表删除或更新时，用 `WHERE` 限定范围。
