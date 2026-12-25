# ROWSCN 伪列

对表中的每一行，`ROWSCN` 返回与该行最近一次已提交修改相关的系统变更号。查询返回的 `ROWSCN` 是数值。系统变更号随已提交事务推进，后提交的修改通常得到更大的 `ROWSCN`。

`ROWSCN` 反映的是行级最近提交信息，不是当前查询时刻的数据库 SCN。同一事务中尚未提交的修改，查询时仍可能看到修改前的 `ROWSCN`。提交之后再查询，该行的 `ROWSCN` 会更新。

可以在表查询中选择 `ROWSCN`。多表连接查询中，应使用表名限定 `ROWSCN`，写成 `table.ROWSCN`。不能从视图中选择 `ROWSCN`。

## 用途

- 观察一行最近一次已提交修改对应的系统变更号。
- 比较两行修改的先后。较大的 `ROWSCN` 通常对应更晚提交的修改。
- 作为闪回查询或问题排查时的辅助信息。按 SCN 读取历史数据见 [SELECT](../statements/select.md) 的闪回查询子句。

不要把 `ROWSCN` 当作主键，也不要用它代替业务时间戳。批量提交、事务合并或存储重组后，多行可能得到相同或接近的 `ROWSCN`。

可以在 `SELECT` 和 `WHERE` 中使用 `ROWSCN`，但不能插入、更新或删除伪列 `ROWSCN` 的值。

## 限制

- `ROWSCN` 只能用于表，不能从视图中选择，也不能当作普通列写入。
- 多表查询中未限定表名时，语句可能报列名歧义或找不到列。
- 从 `SYS_DUMMY` 选择 `ROWSCN` 时返回 0。
- `ROWSCN` 不能出现在 `INSERT` 的列清单或 `UPDATE` 的赋值目标中。

## 示例

下面的语句查询行的 `ROWSCN`，并在提交更新后再次读取：

```sql
CREATE TABLE scn_demo (id INT, name VARCHAR2(20));
INSERT INTO scn_demo VALUES (1, 'A');
COMMIT;
SELECT id, ROWSCN FROM scn_demo;
UPDATE scn_demo SET name = 'A1' WHERE id = 1;
SELECT id, name, ROWSCN FROM scn_demo;
COMMIT;
SELECT id, name, ROWSCN FROM scn_demo;
DROP TABLE scn_demo;
```

提交更新后，该行的 `ROWSCN` 会变成新的系统变更号。更新尚未提交时，同一会话再次查询仍可能看到更新前的 `ROWSCN`。

## 在条件中使用

```sql
CREATE TABLE scn_f (id INT);
INSERT INTO scn_f VALUES (1);
COMMIT;
SELECT id FROM scn_f WHERE ROWSCN > 0;
DROP TABLE scn_f;
```

## 在连接中使用

```sql
CREATE TABLE scn_a (id INT, name VARCHAR2(20));
CREATE TABLE scn_b (id INT);
INSERT INTO scn_a VALUES (1, 'A');
INSERT INTO scn_b VALUES (1);
COMMIT;
SELECT a.ROWSCN, b.ROWSCN
FROM scn_a a, scn_b b
WHERE a.id = b.id;
DROP TABLE scn_b;
DROP TABLE scn_a;
```

连接查询中应写成 `a.ROWSCN` 和 `b.ROWSCN`。从视图中选择 `ROWSCN` 会失败。

## 不能改写 ROWSCN

```sql
CREATE TABLE scn_w (id INT, name VARCHAR2(20));
INSERT INTO scn_w VALUES (1, 'A');
-- INSERT INTO scn_w(id, name, ROWSCN) VALUES (2, 'B', 1);
-- UPDATE scn_w SET ROWSCN = 1;
DROP TABLE scn_w;
```

`ROWSCN` 由数据库维护。向该伪列插入或更新会失败。

## 使用限制

- `ROWSCN` 不能插入、更新或删除。
- `ROWSCN` 不能从视图中选择。
- 多表查询中应限定 `ROWSCN`。
- `ROWSCN` 反映行最近一次修改对应的系统变更信息。

## 查询行的 ROWSCN

```sql
CREATE TABLE scn_q (id INT, name VARCHAR2(20));
INSERT INTO scn_q VALUES (1, 'A');
SELECT id, ROWSCN FROM scn_q;
DROP TABLE scn_q;
```

`ROWSCN` 反映行最近一次修改对应的系统变更信息。它不能插入、更新或删除。
