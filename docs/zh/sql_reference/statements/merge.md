# MERGE

## 用途

使用 `MERGE` 从源对象选取行，并据此更新或插入目标表。可以指定条件，决定对目标行执行更新还是插入。

该语句把多次 `INSERT` 和 `UPDATE` 合并成一步，适合把一批变更同步到目标表。

`MERGE` 是确定性语句。同一条 `MERGE` 语句不能多次更新目标表中的同一行。

## 前提条件

- 对目标表需要 `INSERT` 和 `UPDATE` 对象权限。只写其中一个分支时，仍需具备该分支对应的权限。
- 对源对象需要 `SELECT` 对象权限。
- 源查询如果引用其他对象，还需要对这些对象具有 `SELECT` 权限。

## 语法

```
merge ::=
  MERGE [hint] INTO [schema.] table [alias | AS alias]
  USING { [schema.] { table | view } | ( query ) } [alias | AS alias]
  ON ( condition )
  { merge_update_clause [merge_insert_clause]
  | merge_insert_clause [merge_update_clause] }

merge_update_clause ::=
  WHEN MATCHED THEN UPDATE SET column = { expr | DEFAULT } [, column = { expr | DEFAULT }]...
  [WHERE condition]

merge_insert_clause ::=
  WHEN NOT MATCHED THEN INSERT [( column [, column]... )]
  VALUES ( { expr | DEFAULT } [, { expr | DEFAULT }]... )
  [WHERE condition]
```

必须至少指定 `merge_update_clause` 和 `merge_insert_clause` 中的一个。

## 语义

### hint

可以在 `MERGE` 之后写入 Hint，向优化器传递执行计划指令。Hint 写法见 [Hints](../basic_elements/comments.md#hints)。

Hint 只影响执行计划，不改变合并的逻辑结果。Hint 中引用的表名或别名必须与当前语句中的名称一致。


下面的语句在 `MERGE` 中写入 Hint 后合并：

```sql
CREATE TABLE mrg_h_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_h_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_h_t VALUES (1, 10);
INSERT INTO mrg_h_s VALUES (1, 20);
MERGE /*+ FULL(mrg_h_t) */ INTO mrg_h_t t
USING mrg_h_s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v;
SELECT id, v FROM mrg_h_t;
DROP TABLE mrg_h_t;
DROP TABLE mrg_h_s;
```

### INTO

使用 `INTO` 指定要更新或插入的目标表。

目标表必须已经存在。`INTO` 之后可以写目标表别名。后续 `ON`、`UPDATE` 和 `INSERT` 子句按该目标表解释列名。


下面的语句用 `INTO` 指定目标表并合并：

```sql
CREATE TABLE mrg_into_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_into_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_into_t VALUES (1, 10);
INSERT INTO mrg_into_s VALUES (1, 20);
INSERT INTO mrg_into_s VALUES (2, 30);
MERGE INTO mrg_into_t t
USING mrg_into_s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT id, v FROM mrg_into_t ORDER BY id;
DROP TABLE mrg_into_t;
DROP TABLE mrg_into_s;
```

### schema

指定目标表所属模式。省略时，使用当前用户模式。

合并其他用户模式中的表时，需要相应对象权限。模式名和对象名按对象命名规则解析。


下面的语句合并当前模式中的目标表：

```sql
CREATE TABLE mrg_sc_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_sc_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_sc_t VALUES (1, 10);
INSERT INTO mrg_sc_s VALUES (1, 20);
MERGE INTO mrg_sc_t t
USING mrg_sc_s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v;
SELECT id, v FROM mrg_sc_t;
DROP TABLE mrg_sc_t;
DROP TABLE mrg_sc_s;
```

### table

指定目标表。

目标表是被更新或插入的对象。源对象只读取，不被 `MERGE` 修改。目标表上的约束在更新和插入时都会检查。


下面的语句指定目标表后执行合并：

```sql
CREATE TABLE mrg_tb_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_tb_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_tb_s VALUES (1, 10);
MERGE INTO mrg_tb_t t
USING mrg_tb_s s
ON (t.id = s.id)
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT id, v FROM mrg_tb_t;
DROP TABLE mrg_tb_t;
DROP TABLE mrg_tb_s;
```

### 目标表别名

可以为目标表指定别名，供 `ON`、`UPDATE` 和 `INSERT` 子句引用。别名可以写成 `alias`，也可以写成 `AS alias`。指定别名后，后续子句应使用别名限定目标列。

源对象也可以指定别名，也可以写成 `AS alias`。目标和源都有同名列时，必须用别名限定。


下面的语句为目标表和源表指定别名：

```sql
CREATE TABLE mrg_al_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_al_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_al_t VALUES (1, 10);
INSERT INTO mrg_al_s VALUES (1, 20);
MERGE INTO mrg_al_t t
USING mrg_al_s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v;
SELECT id, v FROM mrg_al_t;
DROP TABLE mrg_al_t;
DROP TABLE mrg_al_s;
```

下面的语句用 `AS` 指定目标和源的别名：

```sql
CREATE TABLE mrg_as_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_as_s (id INT, v INT);
INSERT INTO mrg_as_t VALUES (1, 10);
INSERT INTO mrg_as_s VALUES (1, 20);
MERGE INTO mrg_as_t AS t
USING mrg_as_s AS s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v;
SELECT id, v FROM mrg_as_t;
DROP TABLE mrg_as_t;
DROP TABLE mrg_as_s;
```

### USING

使用 `USING` 指定源表、源视图或源查询。可以指定别名。源对象在语句执行期间只读取，不被 `MERGE` 修改。

对源对象需要 `SELECT` 权限。源查询如果引用其他对象，还需要对这些对象具有 `SELECT` 权限。


下面的语句用源表作为合并源：

```sql
CREATE TABLE mrg_us_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_us_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_us_t VALUES (1, 10);
INSERT INTO mrg_us_s VALUES (2, 30);
MERGE INTO mrg_us_t t
USING mrg_us_s s
ON (t.id = s.id)
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT id, v FROM mrg_us_t ORDER BY id;
DROP TABLE mrg_us_t;
DROP TABLE mrg_us_s;
```

### 源查询

源可以是括号中的查询。查询结果作为合并源。查询选择列表应提供 `ON`、`UPDATE` 和 `INSERT` 需要的列。

源查询返回 0 行时，不更新也不插入任何目标行。源查询中的表达式应给出别名，便于后续引用。源查询中可以写出 `WITH` 命名子查询。


下面的语句用查询结果作为合并源：

```sql
CREATE TABLE mrg_sq_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_sq_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_sq_t VALUES (1, 10);
INSERT INTO mrg_sq_s VALUES (1, 20);
INSERT INTO mrg_sq_s VALUES (2, 30);
MERGE INTO mrg_sq_t t
USING (SELECT id, v FROM mrg_sq_s) s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT id, v FROM mrg_sq_t ORDER BY id;
DROP TABLE mrg_sq_t;
DROP TABLE mrg_sq_s;
```

下面的语句在合并源查询中使用 `WITH`：

```sql
CREATE TABLE mrg_w3t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_w3s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_w3t VALUES (1, 1);
INSERT INTO mrg_w3s VALUES (1, 9);
MERGE INTO mrg_w3t t
USING (WITH q AS (SELECT id, v FROM mrg_w3s) SELECT id, v FROM q) s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v;
SELECT id, v FROM mrg_w3t;
DROP TABLE mrg_w3t;
DROP TABLE mrg_w3s;
```

### ON

使用 `ON` 指定匹配条件。条件必须用括号括起。对源中的每一行，数据库按该条件在目标中查找匹配行：

- 条件为真时，如果指定了 `WHEN MATCHED`，则更新目标行。
- 条件不为真时，如果指定了 `WHEN NOT MATCHED`，则按对应源行向目标插入。

条件通常比较目标表和源表的键列。如果一条源行匹配到多条目标行，或者多条源行匹配到同一条目标行并试图多次更新，语句失败。


下面的语句按 `id` 匹配后更新或插入：

```sql
CREATE TABLE mrg_on3_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_on3_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_on3_t VALUES (1, 10);
INSERT INTO mrg_on3_s VALUES (1, 20);
INSERT INTO mrg_on3_s VALUES (2, 30);
MERGE INTO mrg_on3_t t
USING mrg_on3_s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT id, v FROM mrg_on3_t ORDER BY id;
DROP TABLE mrg_on3_t;
DROP TABLE mrg_on3_s;
```

### WHEN MATCHED THEN UPDATE

指定匹配成功时写入目标行的新值。执行更新时，会触发目标表上定义的 `UPDATE` 触发器。

一次可以更新多列。更新值必须满足目标表约束。可以把匹配行的列恢复为默认值。

不要更新 `ON` 条件中引用的列。更新这些列可能导致同一目标行被再次匹配。


下面的语句只更新匹配行：

```sql
CREATE TABLE mrg_mu3_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_mu3_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_mu3_t VALUES (1, 10);
INSERT INTO mrg_mu3_s VALUES (1, 20);
MERGE INTO mrg_mu3_t t
USING mrg_mu3_s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v;
SELECT id, v FROM mrg_mu3_t;
DROP TABLE mrg_mu3_t;
DROP TABLE mrg_mu3_s;
```

下面的语句把匹配行的列恢复为默认值：

```sql
CREATE TABLE mrg_ud (id INT PRIMARY KEY, v INT DEFAULT 7);
CREATE TABLE mrg_uds (id INT, v INT);
INSERT INTO mrg_ud VALUES (1, 10);
INSERT INTO mrg_uds VALUES (1, 20);
MERGE INTO mrg_ud t
USING mrg_uds s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = DEFAULT;
SELECT id, v FROM mrg_ud;
DROP TABLE mrg_ud;
DROP TABLE mrg_uds;
```

### WHEN MATCHED 的 WHERE

只在附加条件为真时执行更新。条件可以引用源或目标。附加条件为假或未知时，该匹配行保持不变，也不会改走插入分支。

附加条件适合只更新满足业务条件的匹配行。未通过附加条件的匹配行保持原值。


下面的语句只更新满足附加条件的匹配行：

```sql
CREATE TABLE mrg_mw_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_mw_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_mw_t VALUES (1, 10);
INSERT INTO mrg_mw_s VALUES (1, 20);
MERGE INTO mrg_mw_t t
USING mrg_mw_s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v WHERE s.v > 10;
SELECT id, v FROM mrg_mw_t;
DROP TABLE mrg_mw_t;
DROP TABLE mrg_mw_s;
```

### WHEN NOT MATCHED THEN INSERT

指定匹配失败时插入的列和值。执行插入时，会触发目标表上定义的 `INSERT` 触发器。

指定插入列时，`VALUES` 中的值个数必须与列清单一致。省略列清单时，`VALUES` 中的值个数必须与目标表列数一致。可以使用表达式，也可以使用 `DEFAULT`。


下面的语句只插入未匹配行：

```sql
CREATE TABLE mrg_mi3_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_mi3_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_mi3_t VALUES (1, 10);
INSERT INTO mrg_mi3_s VALUES (2, 30);
MERGE INTO mrg_mi3_t t
USING mrg_mi3_s s
ON (t.id = s.id)
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT id, v FROM mrg_mi3_t ORDER BY id;
DROP TABLE mrg_mi3_t;
DROP TABLE mrg_mi3_s;
```

### WHEN NOT MATCHED 的 WHERE

只在附加条件为真时执行插入。条件只能引用源列。附加条件为假或未知时，该源行被忽略。

附加条件适合只插入满足业务条件的未匹配源行。被忽略的源行不会写入目标表。


下面的语句只插入满足附加条件的未匹配源行：

```sql
CREATE TABLE mrg_nw_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_nw_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_nw_t VALUES (1, 10);
INSERT INTO mrg_nw_s VALUES (1, 20);
INSERT INTO mrg_nw_s VALUES (2, 30);
MERGE INTO mrg_nw_t t
USING mrg_nw_s s
ON (t.id = s.id)
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v) WHERE s.v > 10;
SELECT id, v FROM mrg_nw_t ORDER BY id;
DROP TABLE mrg_nw_t;
DROP TABLE mrg_nw_s;
```

### 子句顺序

可以只写更新子句，只写插入子句，或两者都写。两者都写时，可以先写 `WHEN MATCHED`，也可以先写 `WHEN NOT MATCHED`。未指定的分支不执行。

必须至少指定更新子句和插入子句中的一个。只写更新子句时，未匹配源行被忽略。只写插入子句时，匹配目标行保持不变。


下面的语句同时写出更新分支和插入分支：

```sql
CREATE TABLE mrg_ord_t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_ord_s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_ord_t VALUES (1, 10);
INSERT INTO mrg_ord_s VALUES (1, 20);
INSERT INTO mrg_ord_s VALUES (2, 30);
MERGE INTO mrg_ord_t t
USING mrg_ord_s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT id, v FROM mrg_ord_t ORDER BY id;
DROP TABLE mrg_ord_t;
DROP TABLE mrg_ord_s;
```

下面的语句先写插入分支，再写更新分支：

```sql
CREATE TABLE mrg_ord_t2 (id INT, v INT);
CREATE TABLE mrg_ord_s2 (id INT, v INT);
INSERT INTO mrg_ord_t2 VALUES (1, 10);
INSERT INTO mrg_ord_s2 VALUES (1, 20);
INSERT INTO mrg_ord_s2 VALUES (2, 30);
MERGE INTO mrg_ord_t2 t
USING mrg_ord_s2 s
ON (t.id = s.id)
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v)
WHEN MATCHED THEN UPDATE SET t.v = s.v;
SELECT id, v FROM mrg_ord_t2 ORDER BY id;
DROP TABLE mrg_ord_t2;
DROP TABLE mrg_ord_s2;
```

### 事务

`MERGE` 在当前事务中生效，提交后才永久保存。回滚会撤销尚未提交的合并结果。`MERGE` 会锁定被更新或插入的目标行，直到事务结束。

当前会话可以查询到本事务中尚未提交的合并结果。其他会话在提交前看不到这些修改。

## 示例

### 匹配合并

下面的语句按 `id` 比较两张表：匹配时更新目标行，不匹配时插入新行。

```sql
CREATE TABLE t_m1 (id INT PRIMARY KEY, v INT);
CREATE TABLE t_m2 (id INT PRIMARY KEY, v INT);
INSERT INTO t_m1 VALUES (1, 10);
INSERT INTO t_m2 VALUES (1, 20);
INSERT INTO t_m2 VALUES (2, 30);
MERGE INTO t_m1 t
USING t_m2 s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT * FROM t_m1 ORDER BY id;
```

### 只更新匹配行

下面的语句只更新匹配行，不插入新行：

```sql
MERGE INTO t_m1 t
USING t_m2 s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v + 1;
SELECT * FROM t_m1 ORDER BY id;
```

### 只插入未匹配行

下面的语句只插入目标表中尚不存在的源行：

```sql
MERGE INTO t_m1 t
USING t_m2 s
ON (t.id = s.id)
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT * FROM t_m1 ORDER BY id;
```

### 带附加条件的合并

下面的语句只更新源值大于 10 的匹配行，并且只插入源值大于 10 的未匹配行：

```sql
DELETE FROM t_m1;
INSERT INTO t_m1 VALUES (1, 10);
MERGE INTO t_m1 t
USING t_m2 s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v WHERE s.v > 10
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v) WHERE s.v > 10;
SELECT * FROM t_m1 ORDER BY id;
```

### 用子查询作为源

下面的语句用查询结果作为合并源：

```sql
MERGE INTO t_m1 t
USING (SELECT id, v FROM t_m2) s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT * FROM t_m1 ORDER BY id;
DROP TABLE t_m1;
DROP TABLE t_m2;
```

### 插入分支使用默认值

`WHEN NOT MATCHED THEN INSERT` 可以使用 `DEFAULT`。对应列定义了默认值时，插入该默认值。

```sql
CREATE TABLE mrg_def (id INT PRIMARY KEY, v INT DEFAULT 7);
CREATE TABLE mrg_src (id INT, v INT);
INSERT INTO mrg_src VALUES (1, 10);
MERGE INTO mrg_def t
USING mrg_src s
ON (t.id = s.id)
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, DEFAULT);
SELECT id, v FROM mrg_def;
DROP TABLE mrg_def;
DROP TABLE mrg_src;
```

源行 `id = 1` 在目标表中不存在，因此走插入分支。`v` 使用默认值 `7`，不使用源表中的 `10`。

### 合并后按目标表查询

```sql
CREATE TABLE mrg_q1 (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_q2 (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_q1 VALUES (1, 10);
INSERT INTO mrg_q2 VALUES (1, 20);
INSERT INTO mrg_q2 VALUES (2, 30);
MERGE INTO mrg_q1 t
USING mrg_q2 s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT id, v FROM mrg_q1 ORDER BY id;
DROP TABLE mrg_q1;
DROP TABLE mrg_q2;
```

匹配行被更新，未匹配行被插入。合并完成后，目标表同时包含更新后的旧行和新插入的行。

### 只更新满足附加条件的匹配行

```sql
CREATE TABLE mrg_w4t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_w4s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_w4t VALUES (1, 10);
INSERT INTO mrg_w4s VALUES (1, 20);
MERGE INTO mrg_w4t t
USING mrg_w4s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v WHERE s.v > 15;
SELECT id, v FROM mrg_w4t;
DROP TABLE mrg_w4t;
DROP TABLE mrg_w4s;
```

### 目标表为空时只走插入分支

```sql
CREATE TABLE mrg_nm4t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_nm4s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_nm4s VALUES (1, 10);
MERGE INTO mrg_nm4t t
USING mrg_nm4s s
ON (t.id = s.id)
WHEN NOT MATCHED THEN INSERT (id, v) VALUES (s.id, s.v);
SELECT id, v FROM mrg_nm4t;
DROP TABLE mrg_nm4t;
DROP TABLE mrg_nm4s;
```

### 匹配后用源表值覆盖目标列

```sql
CREATE TABLE mrg_m7t (id INT PRIMARY KEY, v INT);
CREATE TABLE mrg_m7s (id INT PRIMARY KEY, v INT);
INSERT INTO mrg_m7t VALUES (1, 10);
INSERT INTO mrg_m7s VALUES (1, 20);
MERGE INTO mrg_m7t t
USING mrg_m7s s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.v = s.v;
SELECT id, v FROM mrg_m7t;
DROP TABLE mrg_m7t;
DROP TABLE mrg_m7s;
```
