# ROWID 伪列

对表中的每一行，`ROWID` 返回该行的地址。通常一个 `ROWID` 能唯一标识表中的一行。查询返回的 `ROWID` 值具有 `ROWID` 数据类型。`ROWID` 以 18 位字符串形式显示。数据类型说明见 [ROWID 数据类型](../basic_elements/data_types.md#rowid-数据类型)。

`ROWID` 保存定位一行所需的地址信息。查询返回的 `ROWID` 可在同一语句或后续语句中再次用于定位该行。

可以在表查询中选择 `ROWID`。基于单表的视图查询也可以返回基表行的 `ROWID`。多表连接查询中，应使用表名限定 `ROWID`，写成 `table.ROWID`。

## 用途

- 快速访问单行。按 `ROWID` 定位单行通常是最快的访问方式。
- 观察行的存储位置。同一张表中相邻插入的行，`ROWID` 通常也相邻。
- 作为当前行的临时标识。

不要把 `ROWID` 当作表的主键。删除后重新插入、导入导出或表重组后，`ROWID` 可能变化。删除一行后，数据库可能把该 `ROWID` 分配给后来插入的新行。

可以在 `SELECT` 和 `WHERE` 中使用 `ROWID`，但不能插入、更新或删除伪列 `ROWID` 的值。简单表达式中的 `ROWID` 写法见 [简单表达式](../expressions/simple_expressions.md)。

## 示例

```sql
CREATE TABLE pseudo_demo (id INT, name VARCHAR2(20));
INSERT INTO pseudo_demo VALUES (1, 'A');
INSERT INTO pseudo_demo VALUES (2, 'B');
SELECT ROWID, LENGTH(ROWID), id, name FROM pseudo_demo;
SELECT id FROM pseudo_demo WHERE ROWID = (SELECT ROWID FROM pseudo_demo WHERE id = 1);
UPDATE pseudo_demo SET name = 'A1' WHERE ROWID = (SELECT ROWID FROM pseudo_demo WHERE id = 1);
SELECT pseudo_demo.ROWID, name FROM pseudo_demo;
DROP TABLE pseudo_demo;
```

`LENGTH(ROWID)` 返回 18。`CHARTOROWID` 可以把合法的 `ROWID` 字符串转换为 `ROWID` 值。输入字符串必须符合当前 `ROWID` 格式。

## 在连接中限定 ROWID

多表查询中，`ROWID` 必须带表名或别名：

```sql
CREATE TABLE rid_a (id INT, name VARCHAR2(20));
CREATE TABLE rid_b (id INT, val VARCHAR2(20));
INSERT INTO rid_a VALUES (1, 'A');
INSERT INTO rid_b VALUES (1, 'X');
SELECT a.ROWID, a.name, b.val
FROM rid_a a, rid_b b
WHERE a.id = b.id;
DROP TABLE rid_b;
DROP TABLE rid_a;
```

按 `ROWID` 更新单行时，先查出目标行的 `ROWID`，再在 `WHERE` 中使用该值。`ROWIDTOCHAR` 和 `CHARTOROWID` 见对应函数页。

## 按 ROWID 删除单行

```sql
CREATE TABLE rid_del (id INT, name VARCHAR2(20));
INSERT INTO rid_del VALUES (1, 'A');
INSERT INTO rid_del VALUES (2, 'B');
DELETE FROM rid_del WHERE ROWID = (SELECT ROWID FROM rid_del WHERE id = 1);
SELECT id, name FROM rid_del;
DROP TABLE rid_del;
```

## 在视图中返回 ROWID

基于单表的视图查询也可以返回基表行的 `ROWID`：

```sql
CREATE TABLE rid_v (id INT, name VARCHAR2(20));
INSERT INTO rid_v VALUES (1, 'A');
CREATE VIEW rid_v_view AS SELECT id, name FROM rid_v;
SELECT ROWID, id, name FROM rid_v_view;
DROP VIEW rid_v_view;
DROP TABLE rid_v;
```

## 使用限制

- `ROWID` 不能插入、更新或删除。
- 多表查询中必须限定 `ROWID`。
- 不要把 `ROWID` 当作表的主键。
- 删除后重新插入、导入导出或表重组后，`ROWID` 可能变化。
- `ROWID` 以 18 位字符串形式显示。

## 按 ROWID 查询单行

```sql
CREATE TABLE rid_q (id INT, name VARCHAR2(20));
INSERT INTO rid_q VALUES (1, 'A');
INSERT INTO rid_q VALUES (2, 'B');
SELECT id, name FROM rid_q WHERE ROWID = (SELECT ROWID FROM rid_q WHERE id = 2);
DROP TABLE rid_q;
```

按 `ROWID` 定位单行通常是最快的访问方式。需要要求优化器按 `ROWID` 访问时，可以使用 Hint `ROWID(table)`。Hint 写法见 [Hints](../basic_elements/comments.md#hints)。

```sql
CREATE TABLE rid_hint (id INT, name VARCHAR2(20));
INSERT INTO rid_hint VALUES (1, 'A');
SELECT /*+ ROWID(rid_hint) */ id, name FROM rid_hint WHERE ROWID = (SELECT ROWID FROM rid_hint WHERE id = 1);
DROP TABLE rid_hint;
```
