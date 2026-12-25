# 注释

可以创建两类注释：

- 写在 SQL 语句内部的注释。这类注释随语句文本一起保存。
- 关联到模式对象或非模式对象的注释。这类注释保存在数据字典中。

## 语句内注释

注释可以让语句更容易阅读和维护。除 Hint 外，语句内注释不影响执行。Hint 见本章的 [Hints](#hints)。

注释可以出现在关键字、参数或标点之间。有两种写法：

- 以 `/*` 开始，以 `*/` 结束。注释文本可以跨越多行。起止符号不必与文本之间留空格。
- 以 `--` 开始，到行尾结束。注释文本不能跨行。

一条语句可以同时包含两种注释。注释文本可以包含数据库字符集中的可打印字符。

### 多行注释

```sql
SELECT /* 返回常量 */ 1 FROM SYS_DUMMY;
SELECT dummy /* 固定列 */, 1 FROM SYS_DUMMY;
```

### 单行注释

```sql
SELECT 1 FROM SYS_DUMMY; -- 返回常量 1
SELECT dummy, -- 固定列
       1      -- 常量
FROM SYS_DUMMY;
```

### 示例

```sql
SELECT dummy, /* 选择列表中的注释 */
       1      -- 常量
FROM SYS_DUMMY
WHERE dummy = 'X'; -- 过滤条件
```

## 对象注释

使用 `COMMENT` 语句为表、视图或列添加注释。注释保存在数据字典中，可通过 `MY_TAB_COMMENTS`、`MY_COL_COMMENTS` 等视图查询。语句细节见 [COMMENT](../statements/comment_on.md)。

```sql
CREATE TABLE comment_demo (id INT, name VARCHAR2(20));
COMMENT ON TABLE comment_demo IS 'demo table';
COMMENT ON COLUMN comment_demo.name IS 'user name';
SELECT comments FROM my_tab_comments WHERE table_name = 'COMMENT_DEMO';
SELECT comments FROM my_col_comments WHERE table_name = 'COMMENT_DEMO' AND column_name = 'NAME';
DROP TABLE comment_demo;
```

`COMMENT` 可以为表、视图和列添加注释。

## Hints

Hint 是 SQL 语句中的特殊注释，用来向优化器传递执行计划指令。优化器在条件允许时按 Hint 选择计划。

应先收集统计信息，并用 [EXPLAIN PLAN](../statements/explain_plan.md) 查看未加 Hint 的计划。只有确认默认计划不合适时，再考虑使用 Hint。数据分布、统计信息和后续版本变化都可能改变 Hint 的效果。

Hint 写在 `INSERT`、`UPDATE`、`DELETE`、`MERGE`、`REPLACE` 和 `SELECT` 语句内部。各语句页的 `hint` 子句指向本章。

### 使用 Hint

一个语句块只能有一条包含 Hint 的注释，并且该注释必须紧跟在 `SELECT`、`UPDATE`、`INSERT`、`MERGE`、`REPLACE` 或 `DELETE` 之后。Hint 语法必须紧跟在开始该语句块的关键字之后。

```
/*+ hint [hint]... */
```

- 加号使数据库把注释解释为 Hint 列表。加号必须紧跟注释起始符，中间不能有空格。
- `hint` 是本章列出的 Hint。加号与 Hint 之间的空格可选。一条注释中有多个 Hint 时，Hint 之间至少用一个空格分隔。
- 注释中可以夹杂其他说明文字。

`-- +` 写法要求整条注释位于同一行。示例统一使用 `/*+ ... */`。

下列情况中，数据库忽略 Hint，并且不报错：

- Hint 拼写错误或语法错误。同一注释中其他书写正确的 Hint 仍会被考虑。
- 包含 Hint 的注释没有紧跟 `DELETE`、`INSERT`、`MERGE`、`REPLACE`、`SELECT` 或 `UPDATE`。
- 若干 Hint 互相冲突。同一注释中其他 Hint 仍会被考虑。
- 全局 Hint 引用了多个查询块。

```sql
SELECT /*+ FULL(SYS_DUMMY) */ dummy FROM SYS_DUMMY;
```

### 指定查询块

Hint 写在它所作用的语句块内部。需要查看优化器实际采用的计划时，使用 [EXPLAIN PLAN](../statements/explain_plan.md)。

### 指定表和索引

访问路径 Hint 可以带表名或别名，索引 Hint 还可以带索引名。语句使用别名时，Hint 中也使用别名。即使语句中写了模式名，Hint 中也不要写模式名。

表名后面跟索引名时，两者之间可以写逗号，也可以不写。多个索引名之间同样可以写逗号，也可以不写。

### 按功能分类的 Hint

| 类别 | Hint |
| --- | --- |
| 优化方式 | `RULE`、`OPTIMIZER_MODE`、`DB_VERSION`、`OUTLINE_FEATURES_ENABLE` |
| 访问路径 | `FULL`、`INDEX`、`NO_INDEX`、`INDEX_ASC`、`INDEX_DESC`、`INDEX_FFS`、`INDEX_SS`、`NO_INDEX_FFS`、`NO_INDEX_SS`、`ROWID` |
| 连接顺序 | `ORDERED`、`LEADING` |
| 连接操作 | `USE_HASH`、`USE_MERGE`、`USE_NL`、`HASH_AJ`、`HASH_SJ`、`HASH_TABLE`、`NO_HASH_TABLE`、`NL_BATCH`、`NL_FULL_MTRL`、`NL_FULL_OPT` |
| 并行执行 | `PARALLEL` |
| 查询转换 | `USE_CONCAT`、`UNNEST`、`NO_UNNEST`、`INLINE`、`MATERIALIZE`、`OR_EXPAND`、`NO_OR_EXPAND`、`SEMI_TO_INNER`、`NO_PUSH_PRED` |
| 其他 | `CB_MTRL`、`NO_CB_MTRL`、`HASH_BUCKET_SIZE`、`OPT_ESTIMATE`、`OPT_PARAM`、`THROW_DUPLICATE`、`SHD_READ_MASTER`、`SQL_WHITELIST` |

## 按字母顺序排列的 Hint

下列 Hint 可以被识别。优化器是否采用该 Hint，取决于统计信息、对象结构和语句本身。

### CB_MTRL

```
CB_MTRL
```

要求对连接结果做缓存物化。

```sql
SELECT /*+ CB_MTRL */ dummy FROM SYS_DUMMY;
```

### DB_VERSION

```
DB_VERSION('version')
```

按指定数据库版本选择优化行为。

```sql
SELECT /*+ DB_VERSION('8.0') */ dummy FROM SYS_DUMMY;
```

### OUTLINE_FEATURES_ENABLE

```
OUTLINE_FEATURES_ENABLE('version')
```

按指定特性版本选择优化行为。

```sql
SELECT /*+ OUTLINE_FEATURES_ENABLE('8.0') */ dummy FROM SYS_DUMMY;
```

### FULL

```
FULL(table)
```

要求对指定表做全表扫描。即使 `WHERE` 条件可以使用索引，优化器仍按全表扫描执行。语句使用别名时，Hint 中写别名。

```sql
CREATE TABLE hint_emp (id INT, name VARCHAR2(20));
INSERT INTO hint_emp VALUES (1, 'A');
SELECT /*+ FULL(e) */ id, name FROM hint_emp e WHERE name = 'A';
DROP TABLE hint_emp;
```

同时创建索引后，仍可以用 `FULL` 要求全表扫描：

```sql
CREATE TABLE hint_full (id INT, name VARCHAR2(20));
CREATE INDEX hint_full_name ON hint_full (name);
INSERT INTO hint_full VALUES (1, 'A');
SELECT /*+ FULL(hint_full) */ id FROM hint_full WHERE name = 'A';
DROP TABLE hint_full;
```

### HASH_AJ

```
HASH_AJ
```

要求对反连接使用哈希连接。

```sql
SELECT /*+ HASH_AJ */ dummy FROM SYS_DUMMY;
```

### HASH_BUCKET_SIZE

```
HASH_BUCKET_SIZE(integer)
```

指定哈希连接的桶数量。

```sql
SELECT /*+ HASH_BUCKET_SIZE(1024) */ dummy FROM SYS_DUMMY;
```

### HASH_SJ

```
HASH_SJ
```

要求对半连接使用哈希连接。

```sql
SELECT /*+ HASH_SJ */ dummy FROM SYS_DUMMY;
```

### HASH_TABLE

```
HASH_TABLE(table)
```

要求把指定表作为哈希连接的构建端。

```sql
SELECT /*+ HASH_TABLE(SYS_DUMMY) */ dummy FROM SYS_DUMMY;
```

### INDEX

```
INDEX(table [index]...)
```

要求对指定表使用索引扫描。

- 指定一个可用索引时，数据库扫描该索引，不再考虑全表扫描或其他索引。
- 指定多个索引时，优化器比较这些索引的扫描代价，选择代价最低的路径，必要时也可以扫描多个索引并合并结果。
- 不指定索引时，优化器在该表全部可用索引中选择代价最低的索引扫描，不考虑全表扫描。

```sql
CREATE TABLE hint_emp (id INT, name VARCHAR2(20));
CREATE INDEX hint_emp_name ON hint_emp (name);
INSERT INTO hint_emp VALUES (1, 'A');
SELECT /*+ INDEX(hint_emp hint_emp_name) */ id FROM hint_emp WHERE name = 'A';
SELECT /*+ INDEX(hint_emp) */ id FROM hint_emp WHERE name = 'A';
DROP TABLE hint_emp;
```

语句使用别名时，Hint 中也写别名：

```sql
CREATE TABLE hint_idx (id INT, name VARCHAR2(20));
CREATE INDEX hint_idx_name ON hint_idx (name);
INSERT INTO hint_idx VALUES (1, 'A');
SELECT /*+ INDEX(e hint_idx_name) */ e.id FROM hint_idx e WHERE e.name = 'A';
DROP TABLE hint_idx;
```

### INDEX_ASC

```
INDEX_ASC(table [index]...)
```

要求按升序扫描指定索引。未指定索引时，优化器选择可用索引并按升序扫描。

```sql
CREATE TABLE hint_asc (id INT, name VARCHAR2(20));
CREATE INDEX hint_asc_name ON hint_asc (name);
INSERT INTO hint_asc VALUES (1, 'A');
SELECT /*+ INDEX_ASC(hint_asc hint_asc_name) */ id FROM hint_asc WHERE name = 'A';
SELECT /*+ INDEX_ASC(hint_asc) */ id FROM hint_asc WHERE name = 'A';
DROP TABLE hint_asc;
```

### INDEX_DESC

```
INDEX_DESC(table [index]...)
```

要求按降序扫描指定索引。未指定索引时，优化器选择可用索引并按降序扫描。

```sql
CREATE TABLE hint_desc (id INT, name VARCHAR2(20));
CREATE INDEX hint_desc_name ON hint_desc (name);
INSERT INTO hint_desc VALUES (1, 'A');
SELECT /*+ INDEX_DESC(hint_desc hint_desc_name) */ id FROM hint_desc WHERE name = 'A';
SELECT /*+ INDEX_DESC(hint_desc) */ id FROM hint_desc WHERE name = 'A';
DROP TABLE hint_desc;
```

### INDEX_FFS

```
INDEX_FFS(table [index]...)
```

要求快速全索引扫描。该路径按索引块顺序读取，而不是按索引键顺序读取。

```sql
CREATE TABLE hint_ffs (id INT, name VARCHAR2(20));
CREATE INDEX hint_ffs_name ON hint_ffs (name);
INSERT INTO hint_ffs VALUES (1, 'A');
SELECT /*+ INDEX_FFS(hint_ffs hint_ffs_name) */ id FROM hint_ffs WHERE name = 'A';
SELECT /*+ INDEX_FFS(hint_ffs) */ id FROM hint_ffs;
DROP TABLE hint_ffs;
```

### INDEX_SS

```
INDEX_SS(table [index]...)
```

要求索引跳跃扫描。该路径适合组合索引的前导列未出现在条件中的情况。

```sql
CREATE TABLE hint_index_ss (id INT, name VARCHAR2(20));
CREATE INDEX hint_index_ss_name ON hint_index_ss (name);
INSERT INTO hint_index_ss VALUES (1, 'A');
SELECT /*+ INDEX_SS(hint_index_ss hint_index_ss_name) */ id FROM hint_index_ss WHERE name = 'A';
SELECT /*+ INDEX_SS(hint_index_ss) */ id FROM hint_index_ss WHERE name = 'A';
DROP TABLE hint_index_ss;
```

### INLINE

```
INLINE
```

要求把 `WITH` 子查询或内联视图内联展开。

```sql
SELECT /*+ INLINE */ dummy FROM SYS_DUMMY;
```

### LEADING

```
LEADING(table [table]...)
```

指定连接顺序的前缀。列出的第一张表作为连接起点。该 Hint 比 `ORDERED` 更灵活。如果指定表无法按给定顺序先连接，该 Hint 被忽略。多个互相冲突的 `LEADING` 会被全部忽略。同时指定 `ORDERED` 时，`ORDERED` 覆盖 `LEADING`。

```sql
CREATE TABLE hint_lead_a (id INT);
CREATE TABLE hint_lead_b (id INT);
INSERT INTO hint_lead_a VALUES (1);
INSERT INTO hint_lead_b VALUES (1);
SELECT /*+ LEADING(a b) */ a.id FROM hint_lead_a a, hint_lead_b b WHERE a.id = b.id;
DROP TABLE hint_lead_b;
DROP TABLE hint_lead_a;
```

### MATERIALIZE

```
MATERIALIZE
```

要求把 `WITH` 子查询或内联视图物化。

```sql
SELECT /*+ MATERIALIZE */ dummy FROM SYS_DUMMY;
```

### NL_BATCH

```
NL_BATCH(table)
```

要求对指定表使用批量嵌套循环连接。

```sql
SELECT /*+ NL_BATCH(SYS_DUMMY) */ dummy FROM SYS_DUMMY;
```

### NL_FULL_MTRL

```
NL_FULL_MTRL(table)
```

要求对指定表使用全量物化嵌套循环。

```sql
SELECT /*+ NL_FULL_MTRL(SYS_DUMMY) */ dummy FROM SYS_DUMMY;
```

### NL_FULL_OPT

```
NL_FULL_OPT(table)
```

要求对指定表使用全量优化嵌套循环。

```sql
SELECT /*+ NL_FULL_OPT(SYS_DUMMY) */ dummy FROM SYS_DUMMY;
```

### NO_CB_MTRL

```
NO_CB_MTRL
```

要求不对连接结果做缓存物化。

```sql
SELECT /*+ NO_CB_MTRL */ dummy FROM SYS_DUMMY;
```

### NO_HASH_TABLE

```
NO_HASH_TABLE(table)
```

要求不把指定表作为哈希连接的构建端。

```sql
SELECT /*+ NO_HASH_TABLE(SYS_DUMMY) */ dummy FROM SYS_DUMMY;
```

### NO_INDEX

```
NO_INDEX(table [index]...)
```

禁止对指定表使用列出的索引。未列出索引时，禁止该表的全部索引扫描。

```sql
CREATE TABLE hint_noi (id INT, name VARCHAR2(20));
CREATE INDEX hint_noi_name ON hint_noi (name);
INSERT INTO hint_noi VALUES (1, 'A');
SELECT /*+ NO_INDEX(hint_noi hint_noi_name) */ id FROM hint_noi WHERE name = 'A';
SELECT /*+ NO_INDEX(hint_noi) */ id FROM hint_noi WHERE name = 'A';
DROP TABLE hint_noi;
```

### NO_INDEX_FFS

```
NO_INDEX_FFS(table [index]...)
```

禁止快速全索引扫描。

```sql
CREATE TABLE hint_no_index_ffs (id INT, name VARCHAR2(20));
CREATE INDEX hint_no_index_ffs_name ON hint_no_index_ffs (name);
INSERT INTO hint_no_index_ffs VALUES (1, 'A');
SELECT /*+ NO_INDEX_FFS(hint_no_index_ffs hint_no_index_ffs_name) */ id FROM hint_no_index_ffs WHERE name = 'A';
SELECT /*+ NO_INDEX_FFS(hint_no_index_ffs) */ id FROM hint_no_index_ffs WHERE name = 'A';
DROP TABLE hint_no_index_ffs;
```

### NO_INDEX_SS

```
NO_INDEX_SS(table [index]...)
```

禁止索引跳跃扫描。

```sql
CREATE TABLE hint_no_index_ss (id INT, name VARCHAR2(20));
CREATE INDEX hint_no_index_ss_name ON hint_no_index_ss (name);
INSERT INTO hint_no_index_ss VALUES (1, 'A');
SELECT /*+ NO_INDEX_SS(hint_no_index_ss hint_no_index_ss_name) */ id FROM hint_no_index_ss WHERE name = 'A';
SELECT /*+ NO_INDEX_SS(hint_no_index_ss) */ id FROM hint_no_index_ss WHERE name = 'A';
DROP TABLE hint_no_index_ss;
```

### NO_OR_EXPAND

```
NO_OR_EXPAND
```

要求不把 `OR` 条件展开成 `UNION`。

```sql
SELECT /*+ NO_OR_EXPAND */ dummy FROM SYS_DUMMY;
```

### NO_PUSH_PRED

```
NO_PUSH_PRED(view)
```

禁止把谓词推入指定视图。

```sql
CREATE TABLE hint_no_push_pred (id INT, name VARCHAR2(20));
INSERT INTO hint_no_push_pred VALUES (1, 'A');
SELECT /*+ NO_PUSH_PRED(hint_no_push_pred) */ id, name FROM hint_no_push_pred WHERE id = 1;
DROP TABLE hint_no_push_pred;
```

### NO_UNNEST

```
NO_UNNEST
```

禁止子查询展开。

```sql
CREATE TABLE hint_no_unnest (id INT, name VARCHAR2(20));
INSERT INTO hint_no_unnest VALUES (1, 'A');
SELECT /*+ NO_UNNEST */ id, name FROM hint_no_unnest WHERE id = 1;
DROP TABLE hint_no_unnest;
```

### OPTIMIZER_MODE

```
OPTIMIZER_MODE
OPTIMIZER_MODE(mode)
```

指定本语句的优化方式。`mode` 可以写成 `RULE`、`CHOOSE`、`ALL_ROWS` 或 `FIRST_ROWS`。省略 `mode` 时，只写出 `OPTIMIZER_MODE`。

```sql
SELECT /*+ OPTIMIZER_MODE(RULE) */ dummy FROM SYS_DUMMY;
SELECT /*+ OPTIMIZER_MODE(CHOOSE) */ dummy FROM SYS_DUMMY;
SELECT /*+ OPTIMIZER_MODE(ALL_ROWS) */ dummy FROM SYS_DUMMY;
SELECT /*+ OPTIMIZER_MODE(FIRST_ROWS) */ dummy FROM SYS_DUMMY;
SELECT /*+ OPTIMIZER_MODE */ dummy FROM SYS_DUMMY;
```

### OPT_ESTIMATE

```
OPT_ESTIMATE(TABLE table { SCALE_ROWS | ROWS | MIN | MAX }=number [...])
```

调整优化器对指定表的行数估计。可以写出 `SCALE_ROWS`、`ROWS`、`MIN` 或 `MAX`，也可以在同一条 Hint 中组合这些项。

```sql
SELECT /*+ OPT_ESTIMATE(TABLE SYS_DUMMY SCALE_ROWS=1) */ dummy FROM SYS_DUMMY;
SELECT /*+ OPT_ESTIMATE(TABLE SYS_DUMMY ROWS=1) */ dummy FROM SYS_DUMMY;
SELECT /*+ OPT_ESTIMATE(TABLE SYS_DUMMY SCALE_ROWS=-1 MIN=1 MAX=10) */ dummy FROM SYS_DUMMY;
```

### OPT_PARAM

```
OPT_PARAM(parameter_name, parameter_value)
```

为本语句替换优化参数。该 Hint 只影响当前语句。可用参数包括 `_OPTIM_FILTER_PUSHDOWN`、`_OPTIMIZER_AGGR_PLACEMENT`、`_OPT_CBO_STAT_SAMPLING_LEVEL`、`_OPTIM_HASH_MATERIALIZE`、`_OPTIM_JOIN_ELIMINATION`、`_OPTIM_JOIN_PRED_PUSHDOWN`、`_OPTIM_ORDER_BY_ELIMINATION`、`_OPTIM_DISTINCT_ELIMINATION`、`_OPTIM_OR_EXPANSION` 和 `_OPTIM_ORDER_BY_PLACEMENT`。

```sql
CREATE TABLE hint_opt_param (id INT, name VARCHAR2(20));
INSERT INTO hint_opt_param VALUES (1, 'A');
SELECT /*+ OPT_PARAM('_OPTIM_FILTER_PUSHDOWN' 'ON') */ id, name FROM hint_opt_param WHERE id = 1;
DROP TABLE hint_opt_param;
```

### ORDERED

```
ORDERED
```

要求按 `FROM` 子句中的表顺序连接。同时指定 `LEADING` 时，`ORDERED` 覆盖 `LEADING`。

```sql
CREATE TABLE hint_ord_a (id INT);
CREATE TABLE hint_ord_b (id INT);
INSERT INTO hint_ord_a VALUES (1);
INSERT INTO hint_ord_b VALUES (1);
SELECT /*+ ORDERED */ a.id
FROM hint_ord_a a, hint_ord_b b
WHERE a.id = b.id;
DROP TABLE hint_ord_b;
DROP TABLE hint_ord_a;
```

### OR_EXPAND

```
OR_EXPAND
```

要求把 `OR` 条件展开成 `UNION`。

```sql
SELECT /*+ OR_EXPAND */ dummy FROM SYS_DUMMY;
```

### PARALLEL

```
PARALLEL
PARALLEL(integer)
PARALLEL(table integer)
PARALLEL(DEFAULT)
PARALLEL(AUTO)
PARALLEL(MANUAL)
```

要求并行执行。可以指定并行度，也可以指定表和并行度，或使用默认、自动或手工并行设置。语句使用别名时，Hint 中写别名。

```sql
CREATE TABLE hint_par (id INT);
INSERT INTO hint_par VALUES (1);
SELECT /*+ PARALLEL(hint_par 2) */ id FROM hint_par;
SELECT /*+ PARALLEL */ id FROM hint_par;
SELECT /*+ PARALLEL(2) */ id FROM hint_par;
SELECT /*+ PARALLEL(DEFAULT) */ id FROM hint_par;
SELECT /*+ PARALLEL(AUTO) */ id FROM hint_par;
SELECT /*+ PARALLEL(MANUAL) */ id FROM hint_par;
DROP TABLE hint_par;
```

### ROWID

```
ROWID(table)
```

要求按 `ROWID` 访问指定表。查询条件使用 `ROWID` 伪列时，优化器可以按行地址定位该行。语句使用别名时，Hint 中写别名。`ROWID` 伪列见 [ROWID 伪列](../pseudocolumns/rowid_pseudocolumn.md)。

```sql
CREATE TABLE hint_rowid (id INT, name VARCHAR2(20));
INSERT INTO hint_rowid VALUES (1, 'A');
SELECT /*+ ROWID(hint_rowid) */ id FROM hint_rowid WHERE ROWID = (SELECT ROWID FROM hint_rowid WHERE id = 1);
DROP TABLE hint_rowid;
```

### RULE

```
RULE
```

要求按规则优化方式选择计划。

```sql
SELECT /*+ RULE */ dummy FROM SYS_DUMMY;
```

### SEMI_TO_INNER

```
SEMI_TO_INNER
```

要求把半连接转换成内连接。

```sql
SELECT /*+ SEMI_TO_INNER */ dummy FROM SYS_DUMMY;
```

### SHD_READ_MASTER

```
SHD_READ_MASTER
```

要求从主节点读取数据。

```sql
SELECT /*+ SHD_READ_MASTER */ dummy FROM SYS_DUMMY;
```

### SQL_WHITELIST

```
SQL_WHITELIST
```

把当前语句标记为白名单语句。

```sql
SELECT /*+ SQL_WHITELIST */ dummy FROM SYS_DUMMY;
```

### THROW_DUPLICATE

```
THROW_DUPLICATE
```

要求在主键或唯一约束冲突时直接报错。

```sql
SELECT /*+ THROW_DUPLICATE */ dummy FROM SYS_DUMMY;
```

### UNNEST

```
UNNEST
```

要求子查询展开。优化器把子查询合并进外层查询。

```sql
CREATE TABLE hint_unnest (id INT, name VARCHAR2(20));
INSERT INTO hint_unnest VALUES (1, 'A');
SELECT /*+ UNNEST */ id, name FROM hint_unnest WHERE id = 1;
DROP TABLE hint_unnest;
```

### USE_CONCAT

```
USE_CONCAT
```

要求 `OR` 扩展。优化器把带 `OR` 的条件改写成 `UNION ALL`。

```sql
CREATE TABLE hint_use_concat (id INT, name VARCHAR2(20));
INSERT INTO hint_use_concat VALUES (1, 'A');
SELECT /*+ USE_CONCAT */ id, name FROM hint_use_concat WHERE id = 1;
DROP TABLE hint_use_concat;
```

### USE_HASH

```
USE_HASH(table)
```

要求哈希连接。通常与 `LEADING` 或 `ORDERED` 一起使用。

```sql
CREATE TABLE hint_hash_a (id INT);
CREATE TABLE hint_hash_b (id INT);
INSERT INTO hint_hash_a VALUES (1);
INSERT INTO hint_hash_b VALUES (1);
SELECT /*+ LEADING(a b) USE_HASH(b) */ a.id
FROM hint_hash_a a, hint_hash_b b
WHERE a.id = b.id;
DROP TABLE hint_hash_b;
DROP TABLE hint_hash_a;
```

### USE_MERGE

```
USE_MERGE(table)
```

要求归并连接。通常与 `LEADING` 或 `ORDERED` 一起使用。

```sql
CREATE TABLE hint_mg_a (id INT);
CREATE TABLE hint_mg_b (id INT);
INSERT INTO hint_mg_a VALUES (1);
INSERT INTO hint_mg_b VALUES (1);
SELECT /*+ USE_MERGE(b) */ a.id FROM hint_mg_a a, hint_mg_b b WHERE a.id = b.id;
DROP TABLE hint_mg_b;
DROP TABLE hint_mg_a;
```

### USE_NL

```
USE_NL(table)
```

要求嵌套循环连接。通常与 `LEADING` 或 `ORDERED` 一起使用。

```sql
CREATE TABLE hint_nl_a (id INT);
CREATE TABLE hint_nl_b (id INT);
INSERT INTO hint_nl_a VALUES (1);
INSERT INTO hint_nl_b VALUES (1);
SELECT /*+ LEADING(a b) USE_NL(b) */ a.id
FROM hint_nl_a a, hint_nl_b b
WHERE a.id = b.id;
DROP TABLE hint_nl_b;
DROP TABLE hint_nl_a;
```

## 示例

下面的语句分别要求全表扫描和索引扫描：

```sql
CREATE TABLE hint_emp (id INT, name VARCHAR2(20));
CREATE INDEX hint_emp_name ON hint_emp (name);
INSERT INTO hint_emp VALUES (1, 'A');
SELECT /*+ FULL(hint_emp) */ id, name FROM hint_emp;
SELECT /*+ INDEX(hint_emp hint_emp_name) */ id FROM hint_emp WHERE name = 'A';
DROP TABLE hint_emp;
```

### 注释不影响查询结果

普通注释只用于说明语句，不改变返回结果。下面的语句分别使用多行注释和单行注释：

```sql
SELECT /* keep dummy */ dummy FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY; -- keep one row
```
