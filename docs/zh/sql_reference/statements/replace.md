# REPLACE

## 用途

使用 `REPLACE` 向表中写入行。目标表存在主键或唯一约束，并且新行与已有行冲突时，数据库先删除冲突行，再插入新行。没有冲突时，按普通插入写入新行。

`REPLACE` 适合按主键或唯一键整行覆盖。只改部分列时，使用 [UPDATE](update.md)。冲突时改为更新已有行时，使用 [INSERT](insert.md) 的 `ON DUPLICATE KEY UPDATE`。

向分区表写入时，数据库按分区键把新行放入对应分区。

## 前提条件

- 向自己的表写入行，表必须在当前模式中，或者当前用户对该表具有 `INSERT` 对象权限。
- 向其他用户的表写入行，需要相应对象权限或更高系统权限。
- `REPLACE ... SELECT` 还需要对源对象具有 `SELECT` 权限。
- 目标表需要主键或唯一约束，冲突替换才会发生。

## 语法

```
replace ::=
  REPLACE [hint] [INTO] table_name [alias | AS alias]
    { [ ( column [, column]... ) ] { VALUES ( expr [, expr]... ) [, ...] | query }
    | SET column = expr [, column = expr]... }
```

## 语义

### hint

可以在 `REPLACE` 之后写入 Hint，向优化器传递执行计划指令。Hint 写法见 [Hints](../basic_elements/comments.md#hints)。

Hint 只影响执行计划，不改变替换的逻辑结果。


下面的语句在 `REPLACE` 中写入 Hint 后写入一行：

```sql
CREATE TABLE repl_hint2 (id INT PRIMARY KEY, v INT);
REPLACE /*+ THROW_DUPLICATE */ INTO repl_hint2 (id, v) VALUES (1, 10);
SELECT id, v FROM repl_hint2;
DROP TABLE repl_hint2;
```

### INTO

`INTO` 可以省略。写出或省略 `INTO` 时，后面都跟目标表名。


下面的语句省略 `INTO` 后写入一行：

```sql
CREATE TABLE repl_into2 (id INT PRIMARY KEY, v INT);
REPLACE repl_into2 (id, v) VALUES (1, 10);
SELECT id, v FROM repl_into2;
DROP TABLE repl_into2;
```

目标表名后面可以指定别名，也可以写成 `AS alias`。

```sql
CREATE TABLE repl_al2 (id INT PRIMARY KEY, v INT);
REPLACE INTO repl_al2 a VALUES (1, 10);
REPLACE INTO repl_al2 AS a VALUES (1, 20);
SELECT id, v FROM repl_al2;
DROP TABLE repl_al2;
```

### 列清单和 VALUES

列清单指定要写入的列。省略列清单时，`VALUES` 必须按表定义顺序为每一列提供值。一次可以写入多行。

省略的列使用默认值。没有默认值且声明了 `NOT NULL` 时，语句失败。


下面的语句按列清单写入一行，并在主键冲突时整行覆盖：

```sql
CREATE TABLE repl_val2 (id INT PRIMARY KEY, v INT DEFAULT 9, name VARCHAR2(20) DEFAULT 'X');
REPLACE INTO repl_val2 (id, v) VALUES (1, 10);
REPLACE INTO repl_val2 (id, v) VALUES (1, 20);
SELECT id, v, name FROM repl_val2;
DROP TABLE repl_val2;
```

下面的语句一次写入多行，同一主键后写入的值覆盖先写入的值：

```sql
CREATE TABLE repl_mul2 (id INT PRIMARY KEY, v INT);
REPLACE INTO repl_mul2 (id, v) VALUES (1, 10), (1, 20), (2, 30);
SELECT id, v FROM repl_mul2 ORDER BY id;
DROP TABLE repl_mul2;
```

### SET

`SET` 按列名赋值。这种写法一次写入一行。`SET` 不能与列清单同时使用。


下面的语句用 `SET` 覆盖已有行：

```sql
CREATE TABLE repl_set2 (id INT PRIMARY KEY, v INT);
INSERT INTO repl_set2 VALUES (1, 10);
REPLACE INTO repl_set2 SET id = 1, v = 50;
SELECT id, v FROM repl_set2;
DROP TABLE repl_set2;
```

### query

用查询提供要写入的行。查询选择列表的列数必须与列清单一致。省略列清单时，查询必须为表中每一列提供值。查询中可以写出 `WITH` 命名子查询。


下面的语句把查询结果写入目标表：

```sql
CREATE TABLE repl_qsrc2 (id INT PRIMARY KEY, v INT);
CREATE TABLE repl_qdst2 (id INT PRIMARY KEY, v INT);
INSERT INTO repl_qsrc2 VALUES (1, 10);
INSERT INTO repl_qdst2 VALUES (1, 1);
REPLACE INTO repl_qdst2 (id, v) SELECT id, v FROM repl_qsrc2;
SELECT id, v FROM repl_qdst2;
DROP TABLE repl_qdst2;
DROP TABLE repl_qsrc2;
```

下面的语句用 `WITH` 命名子查询提供写入行：

```sql
CREATE TABLE repl_w3 (id INT PRIMARY KEY, v INT);
REPLACE INTO repl_w3 WITH q AS (SELECT 1 AS id, 8 AS v FROM SYS_DUMMY) SELECT id, v FROM q;
SELECT id, v FROM repl_w3;
DROP TABLE repl_w3;
```

### 主键和唯一约束

目标表存在主键或唯一约束时，新行与已有行在这些键上冲突，数据库删除冲突行后再插入新行。没有主键或唯一约束时，`REPLACE` 按普通插入写入，不会删除已有行。


下面的语句在唯一约束冲突时覆盖已有行：

```sql
CREATE TABLE repl_uk2 (id INT UNIQUE, v INT);
INSERT INTO repl_uk2 VALUES (1, 10);
REPLACE INTO repl_uk2 (id, v) VALUES (1, 30);
SELECT id, v FROM repl_uk2;
DROP TABLE repl_uk2;
```

### 分区表

向分区表写入时，数据库按分区键把新行放入对应分区。查询时可以用 `PARTITION` 读取指定分区。


下面的语句向分区表写入一行并读取该分区：

```sql
CREATE TABLE repl_part2 (id INT PRIMARY KEY, v INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
REPLACE INTO repl_part2 (id, v) VALUES (12, 1);
SELECT id, v FROM repl_part2 PARTITION (p2);
DROP TABLE repl_part2;
```

### 事务

`REPLACE` 在当前事务中生效，提交后才永久保存。回滚会撤销尚未提交的替换。当前会话可以查询到本事务中尚未提交的结果。

## 示例

### 冲突时覆盖已有行

```sql
CREATE TABLE repl_demo2 (id INT PRIMARY KEY, v INT);
INSERT INTO repl_demo2 VALUES (1, 10);
REPLACE INTO repl_demo2 (id, v) VALUES (1, 30);
REPLACE INTO repl_demo2 (id, v) VALUES (2, 40);
SELECT id, v FROM repl_demo2 ORDER BY id;
DROP TABLE repl_demo2;
```

### 没有冲突时按插入写入

```sql
CREATE TABLE repl_new2 (id INT PRIMARY KEY, v INT);
REPLACE INTO repl_new2 VALUES (1, 10);
SELECT id, v FROM repl_new2;
DROP TABLE repl_new2;
```
