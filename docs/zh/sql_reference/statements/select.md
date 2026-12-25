# SELECT

## 用途

使用 `SELECT` 语句或子查询从一个或多个表、视图中检索数据。该语句只读取数据，不修改已存储的数据，但可以在返回结果前对检索到的数据进行运算、过滤、分组、排序和限制行数。

顶层 `SELECT` 称为查询。嵌套在其他语句中的 `SELECT` 称为子查询。查询的一般用法见 [SQL 查询和子查询](../queries/queries.md)。

`SELECT` 可以完成下列工作：

- 从一张或多张表、视图中取出列或表达式
- 按条件过滤行
- 连接多个数据源
- 按层次展开父子关系
- 分组聚合并过滤分组结果
- 用集合操作合并多个查询结果
- 把多列转成多行
- 把多行转成多列
- 把 JSON 文本展开成关系行
- 把集合函数展开成关系行
- 排序、限制返回行数
- 按过去某个一致性点读取数据
- 锁定选中行，供后续更新使用

一条查询可以只完成其中一项，也可以按处理顺序组合多项。例如，可以先连接两张表，再过滤、分组、排序，最后用 `LIMIT` 限制返回行数。

## 前提条件

- 从表中选取数据时，该表必须在当前模式中，或者当前用户对该表具有 `SELECT` 权限。
- 从视图中选取行时，当前用户必须对该视图具有 `SELECT` 权限，并且视图所属模式的所有者必须对基表具有 `SELECT` 权限。
- 具有 `SELECT ANY TABLE` 系统权限时，可以从任何表或任何视图的基表选取数据。
- 指定 `FOR UPDATE` 时，还需要相应的更新权限。`SELECT ANY TABLE` 不允许单独使用 `FOR UPDATE`。
- 闪回查询读取的是指定时间点已经提交的数据。目标对象必须支持按 SCN 或时间戳读取历史版本。
- 查询其他模式中的对象时，需要写出模式名，并且当前用户对该对象具有相应权限。

## 语法

```
select ::=
  [with_clause]
  query_block
  [ { { UNION | INTERSECT | EXCEPT } [ALL] | MINUS } select ]
  [order_by_clause]
  [row_limiting_clause]
  [for_update_clause]
```

```
with_clause ::=
  WITH query_name AS ( subquery ) [, query_name AS ( subquery )]...
```

```
query_block ::=
  SELECT [hint] [SQL_CALC_FOUND_ROWS] [DISTINCT] select_list
  FROM table_reference [, table_reference]...
  [where_clause]
  [hierarchical_query_clause]
  [group_by_clause]
  [HAVING condition]
```

```
select_list ::=
  { * | { [schema.] { table | view | alias }.* | expr } [AS alias] }
  [, ...]
```

```
table_reference ::=
  { [schema.] { table | view }
      [flashback_query_clause]
      [ { PARTITION ( partition_name )
        | SUBPARTITION ( subpartition_name )
        | PARTITION FOR ( value [, ...] )
        | SUBPARTITION FOR ( value [, ...] ) } ]
    | ( subquery ) [alias | AS alias] [( column_alias [, ...] )]
    | json_table_clause
    | TABLE ( CAST ( collection_expr AS collection_type ) ) }
    [pivot_clause]
    [unpivot_clause]
    [alias | AS alias]
  | table_reference join_clause

json_table_clause ::=
  JSON_TABLE(json_text [FORMAT JSON], path
    [ { ERROR | NULL } ON ERROR | DEFAULT expr ON ERROR ]
    COLUMNS ( json_table_column [, ...] ))
  | JSONB_TABLE(jsonb_expr, path
    [ { ERROR | NULL } ON ERROR | DEFAULT expr ON ERROR ]
    COLUMNS ( json_table_column [, ...] ))

pivot_clause ::=
  PIVOT ( aggregate_function ( expr ) [AS alias] [, ...]
          FOR { column | ( column [, ...] ) }
          IN ( { expr | ( expr [, ...] ) } [AS alias] [, ...] ) )

unpivot_clause ::=
  UNPIVOT [ { INCLUDE | EXCLUDE } NULLS ]
    ( { column | ( column [, ...] ) }
      FOR { column | ( column [, ...] ) }
      IN ( { column | ( column [, ...] ) } [AS { literal | ( literal [, ...] ) }]
           [, ...] ) )
```

```
flashback_query_clause ::=
  AS OF { SCN scn_expr | TIMESTAMP timestamp_expr }
```

```
join_clause ::=
  [INNER] JOIN table_reference [ON condition]
  | { LEFT | RIGHT | FULL } [OUTER] JOIN table_reference ON condition
  | CROSS JOIN table_reference
```

```
where_clause ::=
  WHERE condition
```

```
hierarchical_query_clause ::=
  [START WITH condition] CONNECT BY [NOCYCLE] condition
  | CONNECT BY [NOCYCLE] condition [START WITH condition]
```

```
group_by_clause ::=
  GROUP BY { column | expr } [, ...]
  | GROUP BY { ROLLUP | CUBE } ( column [, ...] )
  | GROUP BY GROUPING SETS ( grouping_set [, ...] )
```

```
order_by_clause ::=
  ORDER [SIBLINGS] BY { expr | position | alias } [ASC | DESC] [NULLS FIRST | NULLS LAST]
  [, ...]
```

```
row_limiting_clause ::=
  LIMIT { count | offset, count }
  | LIMIT count OFFSET offset
  | OFFSET offset [LIMIT count]
```

```
for_update_clause ::=
  FOR UPDATE [OF column [, column]...] [NOWAIT | WAIT n | SKIP LOCKED]
```

语法中的方括号表示可选子句。省略 `FROM` 时，查询按单行常量计算。集合操作把多个查询块组合成一个结果。`ORDER BY`、`LIMIT` 和 `FOR UPDATE` 写在整个查询之后。

## 语义

### with_clause

可以在查询前用 `WITH` 定义一个或多个命名子查询，并在主查询中按名称引用。命名子查询也称为子查询因子。主查询可以像引用表一样引用该名称。

- 每个 `query_name` 在同一条 `WITH` 中必须唯一。
- 后面的命名子查询可以引用前面已经定义的名称。
- 命名子查询只在当前语句中可见。语句结束后，该名称不再可用。
- `WITH` 可以出现在顶层查询中，也可以出现在子查询中。
- 命名子查询的选择列表决定主查询可以引用的列。表达式应给出别名。
- 同一个命名子查询可以在主查询中引用多次。

`WITH` 适合把复杂查询拆成可读的步骤。先定义过滤后的中间结果，再在主查询中连接、分组或集合运算。详见 [子查询](../queries/queries_subqueries.md)。


下面的语句用命名子查询过滤后再查询：

```sql
CREATE TABLE sel_wt4 (id INT, dept_id INT);
INSERT INTO sel_wt4 VALUES (1, 10);
INSERT INTO sel_wt4 VALUES (2, 20);
WITH d10 AS (SELECT id FROM sel_wt4 WHERE dept_id = 10)
SELECT id FROM d10;
DROP TABLE sel_wt4;
```

#### query_name

命名子查询的名称。主查询可以在 `FROM` 中按该名称引用，也可以写成 `query_name.*`。

`query_name` 的命名规则与普通标识符相同。未加引号的名称按大写保存。主查询引用该名称时，可以再给它指定别名。指定别名后，同一查询块中应使用别名限定列。

同一条 `WITH` 中，`query_name` 必须唯一。后面的命名子查询可以引用前面已经定义的名称。语句结束后，该名称不再可用。

命名子查询只在当前语句中可见。主查询可以多次引用同一个名称。表达式列应给出别名，便于外层按名称引用。

### hint

可以在 `SELECT` 之后写入 Hint，向优化器传递执行计划指令。Hint 必须写成注释形式 `/*+ ... */`。Hint 写法见 [Hints](../basic_elements/comments.md#hints)。

Hint 紧跟在 `SELECT` 关键字之后。一条查询可以写多个 Hint。Hint 只影响优化器选择执行计划的方式，不改变查询的逻辑结果。Hint 中引用的表名或别名必须与当前查询块中的名称一致。

Hint 拼写错误、没有紧跟 `SELECT`，或若干 Hint 互相冲突时，数据库忽略这些 Hint，并且不报错。应先收集统计信息，并用 [EXPLAIN PLAN](explain_plan.md) 查看未加 Hint 的计划。

Hint 写在 `SELECT` 之后。需要查看是否采用该 Hint 时，使用 [EXPLAIN PLAN](explain_plan.md)。

### SQL_CALC_FOUND_ROWS

`SQL_CALC_FOUND_ROWS` 写在 Hint 之后、`DISTINCT` 之前。写出该关键字后，即使查询再用 `LIMIT` 限制返回行数，`FOUND_ROWS()` 仍返回未限制前找到的行数。省略时，`FOUND_ROWS()` 返回上一条查询实际返回的行数。详见 [FOUND_ROWS](../functions/found_rows.md)。

```sql
CREATE TABLE sel_cfr (id INT);
INSERT INTO sel_cfr VALUES (1);
INSERT INTO sel_cfr VALUES (2);
INSERT INTO sel_cfr VALUES (3);
SELECT SQL_CALC_FOUND_ROWS id FROM sel_cfr LIMIT 1;
SELECT FOUND_ROWS() FROM SYS_DUMMY;
DROP TABLE sel_cfr;
```

上面的查询返回 1 行，随后 `FOUND_ROWS()` 返回 `3`。`FOUND_ROWS()` 必须在同一会话中紧接着调用。

### DISTINCT

指定 `DISTINCT` 时，重复行只返回一份。重复行是指选择列表中每个表达式的值都相同的行。`DISTINCT` 会比较选择列表中的全部表达式，不只比较第一列。

省略 `DISTINCT` 时，返回全部选中行，包括重复行。

`DISTINCT` 不能与选择列表中的大对象列一起使用。需要去重时，先把大对象转换成可比较的标量，或改用其他过滤方式。

`DISTINCT` 在选择列表计算之后执行。因此 `SELECT DISTINCT dept_id FROM t` 按部门编号去重，而 `SELECT DISTINCT dept_id, name FROM t` 按部门和姓名的组合去重。`DISTINCT` 可以与 `ORDER BY` 一起使用。`ORDER BY` 中的表达式应出现在选择列表中，或能由选择列表确定。

空值在 `DISTINCT` 比较中视为相同。选择列表中两行对应表达式都为空时，这两行按重复行处理。

`DISTINCT` 与聚合函数一起使用时，先按选择列表去重，再计算聚合，或按聚合函数自身的 `DISTINCT` 规则处理。`COUNT(DISTINCT dept_id)` 统计的是部门编号的不同取值个数。


下面的语句按部门去重：

```sql
CREATE TABLE sel_di4 (id INT, dept_id INT);
INSERT INTO sel_di4 VALUES (1, 10);
INSERT INTO sel_di4 VALUES (2, 10);
INSERT INTO sel_di4 VALUES (3, 20);
SELECT DISTINCT dept_id FROM sel_di4 ORDER BY dept_id;
DROP TABLE sel_di4;
```

### select_list

选择列表指定要返回的列。选择列表决定结果集的列数、列顺序和列名。

选择列表至少包含一项。多项之间用逗号分隔。结果列的顺序与选择列表的书写顺序一致。

选择列表可以包含星号、限定星号、列、表达式和标量子查询。表达式应给出别名，便于后续引用。多表查询中，同名列必须限定。选择列表在 `WHERE`、`GROUP BY` 和 `HAVING` 之后计算，因此这些子句不能使用选择列表别名。

选择列表中的大对象列不能与 `DISTINCT` 一起使用。需要去重时，先把大对象转换成可比较的标量。

#### *

星号返回 `FROM` 子句中所有表或视图的全部列。多表查询中，`*` 按 `FROM` 中表的出现顺序依次展开各表的列。星号不返回伪列。需要 `ROWID`、`ROWNUM` 或 `LEVEL` 时，必须在选择列表中显式写出。

星号可以单独使用，也可以与其他表达式一起使用。多表查询中单独写 `*` 时，同名列会重复出现。需要区分这些列时，改用 `table.*` 或显式列出列名。

星号按当前表定义展开列。建表后新增的列会出现在后续 `SELECT *` 的结果中。视图如果用 `SELECT *` 定义，基表后来新增的列不会自动出现在该视图中。

只需要部分列时，显式列出列名。这样结果列更稳定，也便于后续按列名引用。


下面的语句用星号返回表中全部列：

```sql
CREATE TABLE sel_star3 (id INT, name VARCHAR2(20));
INSERT INTO sel_star3 VALUES (1, 'A');
SELECT * FROM sel_star3;
DROP TABLE sel_star3;
```

#### table.*

`table.*`、`view.*` 或 `alias.*` 返回指定表或视图的全部列。列顺序与建表或建视图时的列顺序一致。

`query_name.*` 返回命名子查询的全部列。指定表别名后，应写 `alias.*`，不要再写原表名加 `.*`。

限定星号适合在连接查询中只展开其中一张表的全部列，再显式列出另一张表需要的列。限定名必须能在当前 `FROM` 中解析。

多表查询中，`alias.*` 只展开该别名对应的列。需要同时返回伪列时，另外显式写出伪列名。

#### expr

表达式可以包含列、字面量、函数、操作符和标量子查询。选择列表中的裸比较表达式不能直接返回布尔值。需要显示比较结果时，使用 `CASE`。

多表查询中，如果两张表有同名列，选择该列时必须用表名或别名限定。

表达式可以引用伪列、序列值和 `NULL`。标量子查询返回单行单列；返回 0 行时结果为 `NULL`，返回多于一行时报错。详见 [标量子查询表达式](../expressions/scalar_subquery_expressions.md)。

表达式可以嵌套函数和子查询。返回类型由表达式本身决定。需要改变类型时，使用 `CAST` 或转换函数。


下面的语句在选择列表中计算表达式：

```sql
CREATE TABLE sel_ex3 (id INT, salary NUMBER);
INSERT INTO sel_ex3 VALUES (1, 1000);
SELECT id, salary * 1.1 AS new_salary FROM sel_ex3;
DROP TABLE sel_ex3;
```

#### AS alias

列别名改变输出标题，并且可以在 `ORDER BY` 中使用。`AS` 可以省略。别名不能用于同一查询的 `WHERE`、`GROUP BY` 或 `HAVING` 子句，因为这些子句在选择列表别名生效之前计算。需要按别名过滤时，把查询放进子查询，再在外层过滤。

别名可以是未加引号的标识符，也可以是加双引号的标识符。加双引号后，别名按原样保存并区分大小写。集合查询的结果列名取自第一个分支的选择列表或别名。

表达式没有别名时，输出标题通常来自表达式本身。需要稳定、可读的结果列名时，为表达式写出别名。

别名只改变输出标题，不改变表达式的计算结果。`ORDER BY` 可以使用别名，`WHERE` 不能使用别名。


下面的语句为表达式指定别名，并在 `ORDER BY` 中使用该别名：

```sql
CREATE TABLE sel_al3 (id INT, salary NUMBER);
INSERT INTO sel_al3 VALUES (1, 1000);
INSERT INTO sel_al3 VALUES (2, 2000);
SELECT id, salary * 1.1 AS new_salary FROM sel_al3 ORDER BY new_salary;
DROP TABLE sel_al3;
```

### FROM

`FROM` 指定数据源。可以是表、视图、内联视图、`JSON_TABLE`，或多个数据源的连接。读取常量时可以使用 `SYS_DUMMY`，也可以省略 `FROM`。详见 [SYS_DUMMY](../queries/queries_sys_dummy.md)。

多表查询中，同名列必须用表名或别名限定。

`FROM` 中列出多个表且没有连接条件时，结果是这些表的笛卡尔积。需要按业务关系组合行时，写出连接条件。

省略 `FROM` 时，查询返回一行常量结果。这种写法适合计算表达式。需要与业务表组合时，仍应写出 `FROM`。


下面的语句从一张表读取数据：

```sql
CREATE TABLE sel_from3 (id INT, name VARCHAR2(20));
INSERT INTO sel_from3 VALUES (1, 'A');
SELECT id, name FROM sel_from3;
DROP TABLE sel_from3;
```

#### schema.table | view

指定表或视图及其所属模式。省略模式时，使用当前用户模式。可以给表或视图指定别名，也可以写成 `AS alias`。指定别名后，同一查询块中应使用别名限定列，不要再混用原表名。

查询分区表时，可以写 `table PARTITION (partition_name)` 只读取指定分区。查询复合分区表时，可以写 `table SUBPARTITION (subpartition_name)` 只读取指定子分区。分区名和子分区名必须已经存在。指定分区或子分区后，仍可以写别名。

也可以按分区键取值定位分区或子分区：

- `table PARTITION FOR (value [, ...])`：按分区键取值读取对应分区。范围分区、列表分区和哈希分区都可以使用。多列分区键按列顺序写出同等数量的取值。
- `table SUBPARTITION FOR (value [, ...])`：按分区键和子分区键取值读取对应子分区。复合分区表写出分区键取值和子分区键取值。

同时使用闪回查询时，先写 `AS OF`，再写 `PARTITION`、`SUBPARTITION`、`PARTITION FOR` 或 `SUBPARTITION FOR`。

分区名和子分区名按对象命名规则解析。指定不存在的分区或子分区时，语句报错。读取分区或子分区后，仍可以继续写 `WHERE`、`GROUP BY` 和 `ORDER BY`。


下面的语句按表名查询，并给表指定别名：

```sql
CREATE TABLE sel_tv3 (id INT, name VARCHAR2(20));
INSERT INTO sel_tv3 VALUES (1, 'A');
SELECT e.id, e.name FROM sel_tv3 e;
SELECT e.id, e.name FROM sel_tv3 AS e;
DROP TABLE sel_tv3;
```

#### flashback_query_clause

按过去某个一致性点读取表数据。

- `AS OF SCN`：使用系统变更号。`scn_expr` 必须能计算出数值，不能为 `NULL`。可以先从 `DV_DATABASE` 读取 `CURRENT_SCN`，再把该数值写入 `AS OF SCN`。
- `AS OF TIMESTAMP`：使用时间戳。`timestamp_expr` 必须能计算出时间戳，不能为 `NULL`。常用写法是 `SYSTIMESTAMP` 或明确的时间戳字面量。

查询结果反映该时间点已经提交的数据，不包含之后提交的修改。闪回查询有下列限制：

- 不能与 `FOR UPDATE` 一起使用。
- `AS OF` 表达式不能是列表达式。
- 同时读取指定分区或子分区时，`AS OF` 写在 `PARTITION`、`SUBPARTITION`、`PARTITION FOR` 或 `SUBPARTITION FOR` 之前。
- 把表恢复到过去状态时，使用 [FLASHBACK TABLE](flashback_table.md)。闪回查询只读取历史数据，不改写表。

`AS OF TIMESTAMP SYSTIMESTAMP` 读取当前一致性点已经提交的数据。需要读取更早时间点时，写出明确的时间戳或 SCN。闪回查询可以作用在普通表和分区表上。

#### subquery

`FROM` 中的子查询也称为内联视图。内联视图必须有别名，也可以写成 `AS alias`。外层查询按别名引用内联视图的列。内联视图中可以继续嵌套子查询。

内联视图的选择列表决定外层可以引用的列。表达式应给出别名。内联视图中可以写 `WHERE`、`GROUP BY`、`ORDER BY` 和 `LIMIT`。外层查询再按内联视图的结果继续过滤或连接。

别名后面可以再写列别名清单，例如 `(SELECT id, name FROM t) v (x, y)`。列别名个数必须与子查询结果列数一致。写出列别名后，外层按这些名称引用列。

内联视图适合先计算分析函数、先排序再限制行数，或先按别名整理列名。外层 `WHERE` 可以使用内联视图给出的别名。


下面的语句用内联视图先过滤，再在外层查询：

```sql
CREATE TABLE sel_iv2 (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO sel_iv2 VALUES (1, 'A', 10);
INSERT INTO sel_iv2 VALUES (2, 'B', 20);
SELECT v.id, v.name
FROM (SELECT id, name FROM sel_iv2 WHERE dept_id = 10) v;
DROP TABLE sel_iv2;
```

下面的语句为内联视图指定列别名：

```sql
CREATE TABLE sel_ivc (id INT, name VARCHAR2(20));
INSERT INTO sel_ivc VALUES (1, 'A');
INSERT INTO sel_ivc VALUES (2, 'B');
SELECT v.x, v.y FROM (SELECT id, name FROM sel_ivc) v (x, y) ORDER BY v.x;
SELECT v.x, v.y FROM (SELECT id, name FROM sel_ivc) AS v (x, y) ORDER BY v.x;
DROP TABLE sel_ivc;
```

#### json_table_clause

`JSON_TABLE` 把 JSON 文本按路径展开成关系行。它可以写在 `FROM` 中，用法类似表。列定义、路径和示例见 [JSON_TABLE](../functions/json_table.md)。

`JSON_TABLE` 可以指定结果列名和类型。`FOR ORDINALITY` 生成从 1 开始的行号列。文本不是合法 JSON 时，不返回行。路径没有匹配到值时，对应列返回 `NULL`。写出 `DEFAULT expr ON ERROR` 时，路径没有匹配到值或列值无法转换，该列返回默认常量。`JSON_TABLE` 的结果可以继续与其他表连接，也可以再写 `WHERE` 和 `ORDER BY`。

`JSON_TABLE` 必须给出列定义。数组行路径会为每个元素返回一行。对象路径通常返回一行。需要按表中每一行的 JSON 列展开时，把该列写进 `JSON_TABLE`。

`JSON_TABLE` 写在 `FROM` 中。它可以指定别名，也可以与其他表连接。列路径没有匹配到值时，对应列返回 `NULL`。

`JSONB_TABLE` 把 `JSONB` 值按路径展开成关系行。它可以写在 `FROM` 中。列定义可以写出 `FOR ORDINALITY`、`FORMAT JSON`、`EXISTS` 和 `ON ERROR`。表级也可以写出 `DEFAULT expr ON ERROR`。详见 [JSONB_TABLE](../functions/jsonb_table.md)。

```sql
CREATE TABLE sel_jbt13 (id INT, j JSONB);
INSERT INTO sel_jbt13 VALUES (1, '{"a":1}');
SELECT a FROM sel_jbt13, JSONB_TABLE(j, '$' COLUMNS (a VARCHAR2(10) PATH '$.a'));
SELECT n, a FROM sel_jbt13, JSONB_TABLE(j, '$' COLUMNS (n FOR ORDINALITY, a VARCHAR2(10) PATH '$.a'));
DROP TABLE sel_jbt13;
```

#### TABLE ( CAST ( collection_expr AS collection_type ) )

把集合表达式展开成关系行。`collection_expr` 通常是返回集合类型的函数。`collection_type` 必须是已经创建的嵌套表或可变数组类型。

标量集合展开后，结果列名为 `COLUMN_VALUE`。元素是对象类型时，结果列是该对象的属性名。展开结果可以指定别名，也可以继续写 `WHERE`、与其他表连接。

集合类型见 [CREATE TYPE](create_type.md)。`CAST` 见 [CAST](../functions/cast.md)。

```sql
CREATE OR REPLACE TYPE ty_sel AS TABLE OF INT;
/
CREATE OR REPLACE FUNCTION f_sel RETURN ty_sel AS
BEGIN
  RETURN ty_sel(10, 20);
END;
/
SELECT COLUMN_VALUE FROM TABLE(CAST(f_sel() AS ty_sel)) ORDER BY COLUMN_VALUE;
SELECT t.COLUMN_VALUE FROM TABLE(CAST(f_sel() AS ty_sel)) t WHERE t.COLUMN_VALUE > 10;
DROP FUNCTION f_sel;
DROP TYPE ty_sel;
```

对象集合展开后，按属性名读取各列：

```sql
CREATE OR REPLACE TYPE ty_sel_obj AS OBJECT (id INT, name VARCHAR2(20));
/
CREATE OR REPLACE TYPE ty_sel_objs AS TABLE OF ty_sel_obj;
/
CREATE OR REPLACE FUNCTION f_sel_objs RETURN ty_sel_objs AS
BEGIN
  RETURN ty_sel_objs(ty_sel_obj(1, 'A'), ty_sel_obj(2, 'B'));
END;
/
SELECT id, name FROM TABLE(CAST(f_sel_objs() AS ty_sel_objs)) ORDER BY id;
DROP FUNCTION f_sel_objs;
DROP TYPE ty_sel_objs;
DROP TYPE ty_sel_obj;
```

#### pivot_clause

`PIVOT` 把多行转成多列。`FOR` 列中的取值变成结果列，度量值由聚合函数计算。未出现在 `IN` 列表中的 `FOR` 取值不会生成结果列。未出现在 `FOR` 列表和聚合表达式中的列，作为分组列保留。

- 聚合函数可以是 `SUM`、`COUNT`、`AVG`、`MAX`、`MIN` 等。一次可以写多个聚合函数。
- 聚合函数后可以用 `AS` 指定结果列名后缀。
- `IN` 列表中可以用 `AS` 指定结果列名。省略时，结果列名来自 `IN` 列表中的值。
- 某个分组在对应 `FOR` 取值上没有行时，`SUM`、`AVG`、`MAX`、`MIN` 返回 `NULL`，`COUNT` 返回 0。

`PIVOT` 可以作用在表、视图或内联视图上。转置之后仍可以写别名，也可以继续与其他数据源连接。把多列转回多行时，使用 `UNPIVOT`。

`IN` 列表中的值必须能与 `FOR` 列比较。一次写出多个聚合函数时，结果列名由 `IN` 列表别名和聚合函数别名组合而成。`PIVOT` 之后的选择列表可以只返回需要的结果列。

#### unpivot_clause

`UNPIVOT` 把一行中的多列转成多行。原来的列名或指定字面量写入 `FOR` 后面的列，原来的列值写入度量列。未出现在 `IN` 列表中的列保持不变，并在每一行结果中重复出现。

- 省略空值子句或写出 `EXCLUDE NULLS` 时，度量值为 `NULL` 的结果行被去掉。这是默认行为。
- `INCLUDE NULLS`：保留度量值为 `NULL` 的结果行。
- `IN` 列表中可以用 `AS` 指定写入 `FOR` 列的字面量。省略时，使用原列名。
- 一次可以转置多列。此时度量列和 `FOR` 列都写成列清单，`IN` 列表中的每一组列数必须与度量列数一致。

`UNPIVOT` 可以作用在表、视图或内联视图上。转置之后仍可以写别名，也可以继续与其他数据源连接。

`IN` 列表中的列必须属于被转置的数据源，并且类型兼容。转置后的行数等于原行数乘以实际保留的 `IN` 列表项数。需要保留空值行时，写出 `INCLUDE NULLS`。

### join_clause

连接从两个或多个表、视图或子查询中组合行。

连接可以写在 `FROM` 中，使用 `JOIN` 语法；也可以在 `FROM` 中列出多个表，再把连接条件写在 `WHERE` 中。两种写法都可以返回匹配行。外连接建议使用 `LEFT JOIN`、`RIGHT JOIN` 和 `FULL JOIN`。详见 [连接](../queries/queries_joins.md)。

多表查询中，同名列必须限定。连接条件应能把需要组合的行对应起来。没有连接条件时，结果是笛卡尔积。连接之后仍可以写 `WHERE`、`GROUP BY`、`ORDER BY` 和 `LIMIT`。

连接条件为未知时，对应组合不会作为内连接匹配行返回。外连接在没有匹配时用 `NULL` 填充另一侧的列。


下面的语句连接两张表：

```sql
CREATE TABLE sel_j3e (id INT, dept_id INT, name VARCHAR2(20));
CREATE TABLE sel_j3d (dept_id INT, dept_name VARCHAR2(20));
INSERT INTO sel_j3e VALUES (1, 10, 'A');
INSERT INTO sel_j3d VALUES (10, '销售');
SELECT e.name, d.dept_name FROM sel_j3e e JOIN sel_j3d d ON e.dept_id = d.dept_id;
DROP TABLE sel_j3e;
DROP TABLE sel_j3d;
```

#### inner_cross_join_clause

内连接只返回满足连接条件的行。连接条件写在 `ON` 之后。省略 `INNER` 时仍按内连接处理。`CROSS JOIN` 返回笛卡尔积，不写 `ON`。`[INNER] JOIN` 省略 `ON` 时，也按笛卡尔积返回两侧行的全部组合。外连接不能省略 `ON`。

内连接的连接条件可以是等值比较，也可以是其他比较条件。多表内连接按书写顺序依次组合。`CROSS JOIN` 的结果行数等于两侧行数的乘积。

内连接不会保留没有匹配的行。需要保留一侧或两侧未匹配行时，使用外连接。`ON` 条件为未知时，对应组合不会作为匹配行返回。

内连接可以使用 `JOIN ... ON`，也可以在 `FROM` 中列出多个表后把条件写在 `WHERE` 中。`CROSS JOIN` 不写 `ON`。`JOIN` 或 `INNER JOIN` 也可以省略 `ON`，此时结果与笛卡尔积相同。

#### outer_join_clause

外连接还返回一侧或两侧没有匹配行的记录，没有匹配时另一侧的列以 `NULL` 填充。

- `LEFT [OUTER] JOIN`：保留左表全部行。
- `RIGHT [OUTER] JOIN`：保留右表全部行。
- `FULL [OUTER] JOIN`：保留两表全部行。

`WHERE` 中的 `(+)` 也可以表示外连接。建议优先使用 `LEFT JOIN`、`RIGHT JOIN` 和 `FULL JOIN`。详见 [连接](../queries/queries_joins.md)。

外连接的过滤条件要区分“连接条件”和“连接后的过滤条件”。把右表过滤条件写在 `WHERE` 中时，没有匹配的左表行可能被去掉，结果接近内连接。需要保留未匹配行时，把右表过滤条件写在 `ON` 中。


下面的语句用左外连接保留左表全部行：

```sql
CREATE TABLE sel_oj4e (id INT, dept_id INT, name VARCHAR2(20));
CREATE TABLE sel_oj4d (dept_id INT, dept_name VARCHAR2(20));
INSERT INTO sel_oj4e VALUES (1, 10, 'A');
INSERT INTO sel_oj4e VALUES (2, 30, 'B');
INSERT INTO sel_oj4d VALUES (10, '销售');
SELECT e.name, d.dept_name
FROM sel_oj4e e LEFT JOIN sel_oj4d d ON e.dept_id = d.dept_id
ORDER BY e.id;
DROP TABLE sel_oj4e;
DROP TABLE sel_oj4d;
```

全外连接保留两表全部行。没有匹配时，另一侧的列以 `NULL` 填充。

```sql
CREATE TABLE sel_fj5e (id INT, dept_id INT, name VARCHAR2(20));
CREATE TABLE sel_fj5d (dept_id INT, dept_name VARCHAR2(20));
INSERT INTO sel_fj5e VALUES (1, 10, 'A');
INSERT INTO sel_fj5e VALUES (2, 30, 'B');
INSERT INTO sel_fj5d VALUES (10, '销售');
INSERT INTO sel_fj5d VALUES (20, '研发');
SELECT e.name, d.dept_name
FROM sel_fj5e e FULL JOIN sel_fj5d d ON e.dept_id = d.dept_id
ORDER BY e.id, d.dept_id;
DROP TABLE sel_fj5e;
DROP TABLE sel_fj5d;
```

### where_clause

`WHERE` 过滤行。只有条件为真的行进入后续处理。条件为假或未知的行被丢弃。条件写法见 [条件](../conditions/conditions.md)。

`WHERE` 在分组之前计算，因此不能在 `WHERE` 中使用聚合函数。按聚合结果过滤时，使用 `HAVING`。

`WHERE` 可以使用比较、逻辑、空值、`BETWEEN`、`IN`、`EXISTS` 和模式匹配条件。条件中可以引用 `FROM` 中的列，也可以包含子查询。`WHERE` 不能使用选择列表别名，因为别名在选择列表阶段才生效。需要按别名过滤时，把查询放进内联视图，再在外层写 `WHERE`。

`WHERE` 中的空值比较结果为未知，对应行不会返回。判断空值时使用 `IS NULL` 或 `IS NOT NULL`。分析函数不能直接写在 `WHERE` 中。需要按分析函数结果过滤时，先在内联视图中计算，再在外层过滤。


下面的语句用 `WHERE` 过滤行：

```sql
CREATE TABLE sel_wh3 (id INT, dept_id INT);
INSERT INTO sel_wh3 VALUES (1, 10);
INSERT INTO sel_wh3 VALUES (2, 20);
SELECT id FROM sel_wh3 WHERE dept_id = 10;
DROP TABLE sel_wh3;
```

### hierarchical_query_clause

层次查询按层次顺序返回行。`START WITH` 指定根行，`CONNECT BY` 指定父子关系。`NOCYCLE` 允许数据存在环时继续返回结果。层次深度不能超过 256。

层次查询中可以使用 `LEVEL`、`CONNECT_BY_ISLEAF`、`CONNECT_BY_ISCYCLE` 和 `CONNECT_BY_ROOT`。详见 [层次查询](../queries/queries_hierarchical.md)。

层次查询中不要用普通 `ORDER BY` 或 `GROUP BY` 破坏层次顺序。需要排列同一父行下的兄弟行时，使用 `ORDER SIBLINGS BY`。

`CONNECT BY` 条件中至少有一个表达式要用 `PRIOR` 限定。省略 `START WITH` 时，表中每一行都作为根行。`START WITH` 可以写在 `CONNECT BY` 之前，也可以写在 `CONNECT BY` 之后。数据成环且未指定 `NOCYCLE` 时，层次查询报错。层次查询可以与 `WHERE` 一起使用：先按层次展开，再按其余条件过滤。


下面的语句按父子关系展开层次：

```sql
CREATE TABLE sel_hq3 (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO sel_hq3 VALUES (1, NULL, 'King');
INSERT INTO sel_hq3 VALUES (2, 1, 'A');
SELECT emp_id, name, LEVEL FROM sel_hq3 START WITH manager_id IS NULL CONNECT BY PRIOR emp_id = manager_id ORDER BY emp_id;
SELECT emp_id, name, LEVEL FROM sel_hq3 CONNECT BY PRIOR emp_id = manager_id START WITH manager_id IS NULL ORDER BY emp_id;
DROP TABLE sel_hq3;
```

### group_by_clause

`GROUP BY` 按指定列或表达式分组。同一组中，分组表达式取值相同。`HAVING` 过滤分组结果。

带 `GROUP BY` 的查询中，选择列表只能包含：

- 常量
- 聚合函数
- 与 `GROUP BY` 表达式相同的表达式
- 由上述成分组成的表达式

`ROLLUP` 生成小计和总计。`CUBE` 生成各分组组合的小计。`GROUPING SETS` 按多组分组表达式分别聚合。识别超聚合行时，使用 `GROUPING` 或 `GROUPING_ID`。

省略 `GROUP BY` 时，选择列表中的聚合函数作用于全部选中行，整个结果是一组。

`GROUP BY` 可以使用列，也可以使用表达式。`GROUP BY dept_id, EXTRACT(YEAR FROM hire_date)` 按部门和年份组合分组。分组表达式中的空值自成一组。`ROLLUP`、`CUBE` 和 `GROUPING SETS` 生成的超聚合行中，未参与该层分组的列显示为 `NULL`。需要区分“分组列本身为空”和“超聚合行”时，使用 `GROUPING` 或 `GROUPING_ID`。

`GROUP BY` 不能使用选择列表别名。需要按别名分组时，把查询放进内联视图，再在外层分组。`GROUP BY` 之后仍可以写 `HAVING`、`ORDER BY` 和 `LIMIT`。


下面的语句按部门分组并计算平均工资：

```sql
CREATE TABLE sel_gb4 (id INT, dept_id INT, salary NUMBER);
INSERT INTO sel_gb4 VALUES (1, 10, 1000);
INSERT INTO sel_gb4 VALUES (2, 10, 2000);
INSERT INTO sel_gb4 VALUES (3, 20, 1500);
SELECT dept_id, AVG(salary) FROM sel_gb4 GROUP BY dept_id ORDER BY dept_id;
DROP TABLE sel_gb4;
```

`ROLLUP` 在分组结果之外再生成小计和总计。超聚合行中，未参与该层分组的列显示为 `NULL`。

```sql
CREATE TABLE sel_ru5 (dept_id INT, salary NUMBER);
INSERT INTO sel_ru5 VALUES (10, 1000);
INSERT INTO sel_ru5 VALUES (10, 2000);
INSERT INTO sel_ru5 VALUES (20, 1500);
SELECT dept_id, SUM(salary) FROM sel_ru5 GROUP BY ROLLUP (dept_id) ORDER BY dept_id;
DROP TABLE sel_ru5;
```

### HAVING condition

`HAVING` 过滤分组后的结果。它可以包含聚合函数。`HAVING` 在 `GROUP BY` 之后、选择列表最终输出之前计算。没有 `GROUP BY` 时，`HAVING` 把全部选中行当作一组。

没有 `GROUP BY` 时，仍可以写 `HAVING COUNT(*) > 0` 这类条件。此时整份结果当作一组，条件为假时不返回行。

`HAVING` 可以使用比较、逻辑和空值条件，也可以包含子查询。`HAVING` 不能使用选择列表别名。需要按聚合别名过滤时，把分组查询放进内联视图，再在外层过滤。`HAVING` 在 `WHERE` 之后计算，因此可以同时使用 `WHERE` 过滤明细行，再用 `HAVING` 过滤分组结果。

`HAVING` 在分组之后计算。它可以包含聚合函数。没有 `GROUP BY` 时，`HAVING` 把全部选中行当作一组。


下面的语句先分组，再用 `HAVING` 过滤分组结果：

```sql
CREATE TABLE sel_hv3 (id INT, dept_id INT);
INSERT INTO sel_hv3 VALUES (1, 10);
INSERT INTO sel_hv3 VALUES (2, 10);
INSERT INTO sel_hv3 VALUES (3, 20);
SELECT dept_id, COUNT(*) FROM sel_hv3 GROUP BY dept_id HAVING COUNT(*) >= 2;
DROP TABLE sel_hv3;
```

### 集合操作

`UNION`、`UNION ALL`、`INTERSECT`、`INTERSECT ALL`、`MINUS`、`EXCEPT` 和 `EXCEPT ALL` 把两个查询的结果组合成一个结果。各分支选择列表的列数必须相同，类型必须兼容。规则见 [集合操作符](../operators/set_operators.md)。

多个集合操作从左到右计算，除非用括号指定顺序。集合查询的 `ORDER BY` 只能出现在最后一个分支之后。

- `UNION` 返回并集并去掉重复行。
- `UNION ALL` 返回并集并保留重复行。
- `INTERSECT` 返回交集并去掉重复行。
- `INTERSECT ALL` 返回交集，并按重复次数保留。
- `MINUS` 和 `EXCEPT` 返回第一个查询有、第二个查询没有的行，并去掉重复行。
- `EXCEPT ALL` 返回差集，并按重复次数保留。

各分支的结果列名取自第一个分支。集合查询可以与 `WITH` 一起使用。需要稳定顺序时，在最后一个分支之后写 `ORDER BY`。


下面的语句用 `UNION` 合并两个查询结果：

```sql
CREATE TABLE sel_un4 (id INT, name VARCHAR2(20));
INSERT INTO sel_un4 VALUES (1, 'A');
INSERT INTO sel_un4 VALUES (2, 'B');
SELECT id FROM sel_un4 WHERE id = 1
UNION
SELECT id FROM sel_un4 WHERE id = 2
ORDER BY id;
DROP TABLE sel_un4;
```

### order_by_clause

`ORDER BY` 排列返回行。没有 `ORDER BY` 时，不保证多次执行同一查询会按相同顺序返回行。需要稳定顺序时，应显式写出 `ORDER BY`。

可以按表达式、选择列表位置或列别名排序。位置从 1 开始。`ASC` 为升序，是默认值。`DESC` 为降序。`NULLS FIRST` 和 `NULLS LAST` 指定空值排在前面还是后面。升序省略空值位置时，空值排在后面。降序省略空值位置时，空值排在前面。

`ORDER SIBLINGS BY` 只在层次查询中有效，它在保持层次的前提下排列兄弟行。

集合查询的 `ORDER BY` 应使用列位置或别名，并且只能写在最后一个分支之后。

`DISTINCT` 与 `ORDER BY` 一起使用时，排序列应能由选择列表确定。`ORDER BY salary DESC NULLS LAST` 把空工资排在最后。多个排序项按书写顺序比较，前一项相等时再比较后一项。

`ORDER BY` 可以使用列、表达式、位置和别名。位置超出选择列表列数时，语句报错。`ORDER BY` 在选择列表之后计算，因此可以使用选择列表别名。层次查询中使用普通 `ORDER BY` 会重排全部结果行。


下面的语句按工资降序返回结果：

```sql
CREATE TABLE sel_ob4 (id INT, salary NUMBER);
INSERT INTO sel_ob4 VALUES (1, 1000);
INSERT INTO sel_ob4 VALUES (2, 2000);
SELECT id, salary FROM sel_ob4 ORDER BY salary DESC;
DROP TABLE sel_ob4;
```

`NULLS FIRST` 和 `NULLS LAST` 指定空值位置。

```sql
CREATE TABLE sel_nl5 (id INT, salary NUMBER);
INSERT INTO sel_nl5 VALUES (1, 1000);
INSERT INTO sel_nl5 VALUES (2, NULL);
INSERT INTO sel_nl5 VALUES (3, 2000);
SELECT id, salary FROM sel_nl5 ORDER BY salary DESC NULLS LAST;
SELECT id, salary FROM sel_nl5 ORDER BY salary ASC NULLS FIRST;
DROP TABLE sel_nl5;
```

### row_limiting_clause

`LIMIT` 限制返回行数。

- `LIMIT count`：返回前 `count` 行。
- `LIMIT offset, count`：跳过前 `offset` 行后再返回 `count` 行。
- `LIMIT count OFFSET offset`：先跳过 `offset` 行，再返回 `count` 行。
- `OFFSET offset LIMIT count`：与上一种写法等价。
- `OFFSET offset`：跳过前 `offset` 行后返回其余行。

需要稳定的前若干行时，先 `ORDER BY` 再限制行数。没有 `ORDER BY` 时，`LIMIT` 返回的行不确定。

`ROWNUM` 与 `ORDER BY` 同时出现在同一层查询时，返回行不一定是排序后的前若干行。需要先排序再限制行数时，把排序放进子查询，或使用 `LIMIT`。

`count` 和 `offset` 必须是非负整数。`LIMIT 0` 不返回行。`LIMIT` 在 `ORDER BY` 之后计算。需要分页时，先写出稳定的 `ORDER BY`，再写出偏移量和行数。

需要在限制行数后仍取得未限制前的行数时，在 `SELECT` 后写出 `SQL_CALC_FOUND_ROWS`，再调用 `FOUND_ROWS()`。


下面的语句先排序，再限制返回两行：

```sql
CREATE TABLE sel_lm4 (id INT, salary NUMBER);
INSERT INTO sel_lm4 VALUES (1, 1000);
INSERT INTO sel_lm4 VALUES (2, 2000);
INSERT INTO sel_lm4 VALUES (3, 1500);
SELECT id, salary FROM sel_lm4 ORDER BY salary DESC LIMIT 2;
DROP TABLE sel_lm4;
```

下面的语句用 `OFFSET` 跳过第一行后再取一行：

```sql
CREATE TABLE sel_off5 (id INT, salary NUMBER);
INSERT INTO sel_off5 VALUES (1, 1000);
INSERT INTO sel_off5 VALUES (2, 2000);
INSERT INTO sel_off5 VALUES (3, 1500);
SELECT id FROM sel_off5 ORDER BY id LIMIT 1 OFFSET 1;
SELECT id FROM sel_off5 ORDER BY id OFFSET 1 LIMIT 1;
SELECT id FROM sel_off5 ORDER BY id OFFSET 1;
SELECT id FROM sel_off5 ORDER BY id LIMIT 1, 1;
DROP TABLE sel_off5;
```

### for_update_clause

`FOR UPDATE` 锁定选中行，供后续更新使用。锁定持续到事务结束。其他会话不能修改这些行，直到当前事务提交或回滚。

- `NOWAIT`：无法立即获得锁时立即失败。
- `WAIT n`：最多等待 `n` 秒。
- `SKIP LOCKED`：跳过已被其他事务锁定的行，只返回并锁定当前能获得锁的行。
- `FOR UPDATE OF column`：指定要锁定的列。多表查询中，写出某表的列可以只锁定该表对应的行。

`SKIP LOCKED` 不能与 `WAIT` 或 `NOWAIT` 同时写出。

`FOR UPDATE` 只能用于顶层 `SELECT`，不能用于子查询。不能与闪回查询一起使用。

`FOR UPDATE` 必须在事务中使用。查询返回后，当前事务仍持有这些行的锁，直到 `COMMIT` 或 `ROLLBACK`。没有写出 `NOWAIT`、`WAIT` 或 `SKIP LOCKED` 时，语句等待锁可用。`WAIT n` 中的 `n` 是等待秒数。


下面的语句锁定选中行后提交事务：

```sql
CREATE TABLE sel_fu4 (id INT, name VARCHAR2(20));
INSERT INTO sel_fu4 VALUES (1, 'A');
SELECT id, name FROM sel_fu4 WHERE id = 1 FOR UPDATE;
COMMIT;
DROP TABLE sel_fu4;
```

### 处理顺序

`SELECT` 的逻辑处理顺序如下：

1. 计算 `FROM` 和连接，得到候选行。
2. 如果指定了闪回查询子句，按指定 SCN 或时间戳读取数据。
3. 计算 `WHERE`，过滤行。
4. 如果存在层次查询子句，按层次展开。
5. 计算 `GROUP BY` 和聚合。
6. 计算 `HAVING`，过滤分组。
7. 计算选择列表。
8. 如果存在集合操作，组合各分支结果。
9. 计算 `ORDER BY`。
10. 计算 `LIMIT`。
11. 如果指定了 `FOR UPDATE`，锁定返回行。

这个顺序说明了为什么 `WHERE` 不能使用选择列表别名，也说明了为什么 `HAVING` 可以使用聚合函数而 `WHERE` 不能。

`WITH` 中的命名子查询在主查询之前准备好。`PIVOT`、`UNPIVOT` 和 `JSON_TABLE` 在 `FROM` 阶段生成中间结果。`DISTINCT` 在选择列表计算之后去掉重复行。理解这个顺序后，可以判断某个表达式应该写在 `WHERE`、`HAVING` 还是外层查询中。

## 示例

### 简单查询

下面的语句返回部门 10 的员工编号和姓名：

```sql
CREATE TABLE sel_emp (id INT, name VARCHAR2(20), dept_id INT, salary NUMBER(10, 2));
INSERT INTO sel_emp VALUES (1, 'A', 10, 1000);
INSERT INTO sel_emp VALUES (2, 'B', 20, 2000);
INSERT INTO sel_emp VALUES (3, 'C', 10, 1500);
SELECT id, name FROM sel_emp WHERE dept_id = 10 ORDER BY id;
```

### 省略 FROM 计算常量

```sql
SELECT 1 + 1;
SELECT UPPER('abc');
SELECT dummy FROM SYS_DUMMY;
```

省略 `FROM` 时，查询返回一行常量结果。从 `SYS_DUMMY` 查询也可以得到同样的单行结果。

### 去重和列别名

```sql
SELECT DISTINCT dept_id FROM sel_emp ORDER BY dept_id;
SELECT id AS emp_id, name AS emp_name FROM sel_emp ORDER BY emp_id;
SELECT e.* FROM sel_emp e WHERE e.dept_id = 10;
SELECT * FROM sel_emp ORDER BY id;
```

`SELECT DISTINCT dept_id` 按部门编号去重。`e.*` 返回别名 `e` 对应表的全部列。

### 命名子查询

下面的语句用 `WITH` 定义命名子查询后再查询：

```sql
WITH q AS (SELECT id, name FROM sel_emp WHERE dept_id = 10)
SELECT id, name FROM q ORDER BY id;
WITH q AS (SELECT id, name FROM sel_emp WHERE dept_id = 10)
SELECT q.* FROM q ORDER BY id;
```

`query_name.*` 返回命名子查询的全部列。

### 分组查询

下面的语句按部门统计人数和平均工资，并只保留人数大于 1 的部门：

```sql
SELECT dept_id, COUNT(*), AVG(salary)
FROM sel_emp
GROUP BY dept_id
HAVING COUNT(*) > 1;
```

### 连接查询

下面的语句把员工表和部门表按部门编号内连接：

```sql
CREATE TABLE sel_dept (dept_id INT, dname VARCHAR2(20));
INSERT INTO sel_dept VALUES (10, 'ACCOUNTING');
INSERT INTO sel_dept VALUES (20, 'RESEARCH');
SELECT e.id, e.name, d.dname
FROM sel_emp e INNER JOIN sel_dept d ON e.dept_id = d.dept_id
ORDER BY e.id;
```

### 外连接

下面的语句分别演示左外连接、全外连接和 `(+)` 外连接：

```sql
CREATE TABLE sel_oj_emp (id INT, dept_id INT, name VARCHAR2(20));
CREATE TABLE sel_oj_dept (dept_id INT, dname VARCHAR2(20));
INSERT INTO sel_oj_emp VALUES (1, 10, 'A');
INSERT INTO sel_oj_emp VALUES (2, 20, 'B');
INSERT INTO sel_oj_dept VALUES (10, 'SALES');
INSERT INTO sel_oj_dept VALUES (30, 'HR');
SELECT e.id, d.dname
FROM sel_oj_emp e LEFT JOIN sel_oj_dept d ON e.dept_id = d.dept_id
ORDER BY e.id;
SELECT e.id, d.dname
FROM sel_oj_emp e FULL JOIN sel_oj_dept d ON e.dept_id = d.dept_id
ORDER BY e.id, d.dname;
SELECT e.id, d.dname
FROM sel_oj_emp e LEFT OUTER JOIN sel_oj_dept d ON e.dept_id = d.dept_id
ORDER BY e.id;
SELECT e.id, d.dname
FROM sel_oj_emp e, sel_oj_dept d
WHERE e.dept_id = d.dept_id(+)
ORDER BY e.id;
DROP TABLE sel_oj_emp;
DROP TABLE sel_oj_dept;
```

左外连接保留员工表全部行。没有匹配部门时，`dname` 为空。全外连接还返回没有员工的部门。

### 层次查询

下面的语句按层次返回两层结果，并按兄弟顺序排列：

```sql
SELECT LEVEL, dummy
FROM SYS_DUMMY
START WITH dummy = 'X'
CONNECT BY LEVEL <= 2;
SELECT LEVEL, dummy
FROM SYS_DUMMY
START WITH dummy = 'X'
CONNECT BY LEVEL <= 2
ORDER SIBLINGS BY dummy;
```

### 子查询

下面的语句返回工资高于平均工资的员工：

```sql
SELECT id, name
FROM sel_emp
WHERE salary > (SELECT AVG(salary) FROM sel_emp);
```

### 限制返回行数

下面的语句按工资降序返回前 2 行，以及跳过第 1 行后的 2 行：

```sql
SELECT id, name
FROM sel_emp
ORDER BY salary DESC
LIMIT 2;

SELECT id, name
FROM sel_emp
ORDER BY salary DESC
LIMIT 1, 2;
```

### 分组小计

下面的语句用 `ROLLUP`、`CUBE` 和 `GROUPING SETS` 生成分组结果：

```sql
SELECT dept_id, COUNT(*)
FROM sel_emp
GROUP BY ROLLUP (dept_id)
ORDER BY dept_id;

SELECT dept_id, COUNT(*)
FROM sel_emp
GROUP BY CUBE (dept_id)
ORDER BY dept_id;

SELECT dept_id, COUNT(*)
FROM sel_emp
GROUP BY GROUPING SETS (dept_id, ())
ORDER BY dept_id;

SELECT dept_id, GROUPING(dept_id), COUNT(*)
FROM sel_emp
GROUP BY ROLLUP (dept_id)
ORDER BY dept_id;
```

`GROUPING(dept_id)` 在超聚合行上返回 1，在普通分组行上返回 0。

### 集合查询

```sql
SELECT dept_id FROM sel_emp
UNION
SELECT dept_id FROM sel_dept
ORDER BY 1;
SELECT dept_id FROM sel_emp
UNION ALL
SELECT dept_id FROM sel_dept
ORDER BY 1;
SELECT dept_id FROM sel_emp
INTERSECT
SELECT dept_id FROM sel_dept
ORDER BY 1;
SELECT dept_id FROM sel_dept
MINUS
SELECT dept_id FROM sel_emp
ORDER BY 1;
```

`UNION` 去掉重复部门编号。`UNION ALL` 保留重复部门编号。`INTERSECT` 返回两表共有的部门编号。`MINUS` 返回部门表有、员工表没有的部门编号。

### 锁定选中行

下面的语句锁定查询返回的行：

```sql
SELECT id FROM sel_emp FOR UPDATE OF id NOWAIT;
COMMIT;
SELECT id FROM sel_emp FOR UPDATE WAIT 1;
COMMIT;
SELECT id FROM sel_emp FOR UPDATE SKIP LOCKED;
COMMIT;
DROP TABLE sel_emp;
DROP TABLE sel_dept;
```

### 读取指定分区和子分区

下面的语句分别读取一个分区和一个子分区：

```sql
CREATE TABLE sel_part (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2),
  PARTITION p2 VALUES LESS THAN (20)
    (SUBPARTITION sp3, SUBPARTITION sp4)
);
INSERT INTO sel_part VALUES (1, 1);
INSERT INTO sel_part VALUES (3, 3);
INSERT INTO sel_part VALUES (12, 1);
SELECT id, c1 FROM sel_part PARTITION (p1);
SELECT id, c1 FROM sel_part SUBPARTITION (sp1);
SELECT id, c1 FROM sel_part PARTITION FOR (1);
SELECT id, c1 FROM sel_part SUBPARTITION FOR (1, 1);
DROP TABLE sel_part;
```

下面的语句按分区键取值读取列表分区和哈希分区：

```sql
CREATE TABLE sel_pf_l (region VARCHAR2(10), name VARCHAR2(20))
PARTITION BY LIST (region) (
  PARTITION east VALUES ('EAST'),
  PARTITION west VALUES ('WEST')
);
INSERT INTO sel_pf_l VALUES ('EAST', 'A');
INSERT INTO sel_pf_l VALUES ('WEST', 'B');
SELECT name FROM sel_pf_l PARTITION FOR ('EAST');
DROP TABLE sel_pf_l;

CREATE TABLE sel_pf_h (id INT, name VARCHAR2(20))
PARTITION BY HASH (id) (
  PARTITION p1, PARTITION p2
);
INSERT INTO sel_pf_h VALUES (1, 'A');
SELECT name FROM sel_pf_h PARTITION FOR (1);
DROP TABLE sel_pf_h;
```

范围子分区和列表子分区也可以按子分区名读取：

```sql
CREATE TABLE sel_rr11 (id INT, dt DATE)
PARTITION BY RANGE (id)
SUBPARTITION BY RANGE (dt) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1 VALUES LESS THAN (DATE '2020-02-01'),
     SUBPARTITION sp2 VALUES LESS THAN (MAXVALUE))
);
INSERT INTO sel_rr11 VALUES (1, DATE '2020-01-15');
SELECT id, dt FROM sel_rr11 SUBPARTITION (sp1);
DROP TABLE sel_rr11;
```

### 把多列转成多行

下面的语句把季度列转成行，并演示空值处理和字面量别名：

```sql
CREATE TABLE sel_unpivot (id INT, q1 INT, q2 INT, q3 INT);
INSERT INTO sel_unpivot VALUES (1, 10, 20, NULL);
INSERT INTO sel_unpivot VALUES (2, 30, NULL, 40);
SELECT id, quarter, sales
FROM sel_unpivot UNPIVOT (sales FOR quarter IN (q1, q2, q3));
SELECT id, quarter, sales
FROM sel_unpivot UNPIVOT INCLUDE NULLS (sales FOR quarter IN (q1, q2, q3));
SELECT id, quarter, sales
FROM sel_unpivot UNPIVOT EXCLUDE NULLS (sales FOR quarter IN (q1, q2, q3));
SELECT id, quarter, sales
FROM sel_unpivot UNPIVOT (sales FOR quarter IN (q1 AS 'Q1', q2 AS 'Q2', q3 AS 'Q3'));
DROP TABLE sel_unpivot;
```

下面的语句一次把两列转成多行：

```sql
CREATE TABLE sel_unp_m (id INT, a1 INT, a2 INT, b1 INT, b2 INT);
INSERT INTO sel_unp_m VALUES (1, 10, 20, 30, 40);
SELECT id, k, a, b FROM sel_unp_m UNPIVOT ((a, b) FOR k IN ((a1, b1) AS '1', (a2, b2) AS '2'));
DROP TABLE sel_unp_m;
```

### 把多行转成多列

下面的语句把季度行转成列：

```sql
CREATE TABLE sel_pivot (id INT, q VARCHAR2(2), sales INT);
INSERT INTO sel_pivot VALUES (1, 'Q1', 10);
INSERT INTO sel_pivot VALUES (1, 'Q2', 20);
INSERT INTO sel_pivot VALUES (2, 'Q1', 30);
SELECT * FROM sel_pivot PIVOT (SUM(sales) FOR q IN ('Q1' AS q1, 'Q2' AS q2));
SELECT id, q1, q2 FROM sel_pivot PIVOT (SUM(sales) FOR q IN ('Q1' AS q1, 'Q2' AS q2));
SELECT * FROM sel_pivot PIVOT (SUM(sales), COUNT(sales) FOR q IN ('Q1' AS q1, 'Q2' AS q2));
SELECT * FROM sel_pivot PIVOT (SUM(sales) AS s FOR q IN ('Q1' AS q1, 'Q2' AS q2));
SELECT * FROM sel_pivot PIVOT (AVG(sales) FOR q IN ('Q1' AS q1, 'Q2' AS q2));
SELECT * FROM sel_pivot PIVOT (MAX(sales) FOR q IN ('Q1' AS q1, 'Q2' AS q2));
SELECT * FROM sel_pivot PIVOT (MIN(sales) FOR q IN ('Q1' AS q1, 'Q2' AS q2));
SELECT * FROM sel_pivot PIVOT (COUNT(sales) FOR q IN ('Q1' AS q1, 'Q2' AS q2));
SELECT * FROM sel_pivot PIVOT (SUM(sales) FOR q IN ('Q1', 'Q2'));
DROP TABLE sel_pivot;
```

下面的语句按两列组合转置：

```sql
CREATE TABLE sel_piv_mc (g INT, y INT, q VARCHAR2(2), v INT);
INSERT INTO sel_piv_mc VALUES (1, 2020, 'Q1', 10);
INSERT INTO sel_piv_mc VALUES (1, 2020, 'Q2', 20);
SELECT * FROM sel_piv_mc PIVOT (SUM(v) FOR (y, q) IN ((2020, 'Q1') AS y2020q1, (2020, 'Q2') AS y2020q2));
DROP TABLE sel_piv_mc;
```

### 把 JSON 文本展开成关系行

下面的语句用 `JSON_TABLE` 读取 JSON 对象和数组：

```sql
SELECT * FROM JSON_TABLE('{"a":1}', '$' COLUMNS (a VARCHAR2(10) PATH '$.a'));
SELECT * FROM JSON_TABLE('[{"a":1},{"a":2}]', '$[*]' COLUMNS (n FOR ORDINALITY, a VARCHAR2(10) PATH '$.a'));
```

### 把集合函数展开成关系行

下面的语句把返回嵌套表的函数展开成多行：

```sql
CREATE OR REPLACE TYPE ty_sel2 AS TABLE OF INT;
/
CREATE OR REPLACE FUNCTION f_sel2 RETURN ty_sel2 AS
BEGIN
  RETURN ty_sel2(1, 2, 3);
END;
/
SELECT COLUMN_VALUE FROM TABLE(CAST(f_sel2() AS ty_sel2)) ORDER BY COLUMN_VALUE;
DROP FUNCTION f_sel2;
DROP TYPE ty_sel2;
```

### 组合过滤、分组和限制行数

下面的语句先按部门分组，再用 `HAVING` 过滤，最后排序并限制行数：

```sql
CREATE TABLE sel_combo (id INT, dept_id INT, salary NUMBER);
INSERT INTO sel_combo VALUES (1, 10, 1000);
INSERT INTO sel_combo VALUES (2, 10, 2000);
INSERT INTO sel_combo VALUES (3, 20, 1500);
SELECT dept_id, AVG(salary)
FROM sel_combo
GROUP BY dept_id
HAVING AVG(salary) >= 1500
ORDER BY dept_id;
SELECT id
FROM (SELECT id, salary FROM sel_combo) v
WHERE salary >= 1500
ORDER BY id;
SELECT a.id, b.id
FROM sel_combo a CROSS JOIN (SELECT 1 AS id FROM SYS_DUMMY) b
ORDER BY a.id;
SELECT a.id, b.id
FROM sel_combo a JOIN (SELECT 1 AS id FROM SYS_DUMMY) b
ORDER BY a.id;
DROP TABLE sel_combo;
```

内联视图中的 `salary` 可以在外层 `WHERE` 中使用。`CROSS JOIN` 把左表每一行与右表每一行组合。

下面的语句演示去重、空值排序和分组过滤：

```sql
CREATE TABLE sel_d (id INT, dept_id INT, name VARCHAR2(20), salary NUMBER);
INSERT INTO sel_d VALUES (1, 10, 'A', 1000);
INSERT INTO sel_d VALUES (2, 10, 'B', NULL);
INSERT INTO sel_d VALUES (3, 20, 'C', 1500);
SELECT DISTINCT dept_id, name FROM sel_d ORDER BY dept_id, name;
SELECT id, salary FROM sel_d ORDER BY salary DESC NULLS LAST;
SELECT dept_id, COUNT(*) FROM sel_d GROUP BY dept_id HAVING COUNT(*) > 1;
DROP TABLE sel_d;
```

### 闪回查询

下面的语句读取指定时间点的表数据：

```sql
CREATE TABLE sel_fb (id INT);
INSERT INTO sel_fb VALUES (1);
COMMIT;
SELECT id FROM sel_fb AS OF TIMESTAMP SYSTIMESTAMP;
DROP TABLE sel_fb;
```

下面的语句按 SCN 读取指定时间点的表数据。先记下当前 SCN，再插入第二行。按记下的 SCN 查询时，第二行不会出现：

```sql
CREATE TABLE sel_fb_scn (id INT);
INSERT INTO sel_fb_scn VALUES (1);
COMMIT;
DECLARE
  v NUMBER;
  n INT;
BEGIN
  SELECT CURRENT_SCN INTO v FROM DV_DATABASE;
  INSERT INTO sel_fb_scn VALUES (2);
  COMMIT;
  EXECUTE IMMEDIATE 'SELECT COUNT(*) FROM sel_fb_scn AS OF SCN ' || v INTO n;
END;
/
SELECT id FROM sel_fb_scn ORDER BY id;
DROP TABLE sel_fb_scn;
```

下面的语句按过去时间点读取指定分区：

```sql
CREATE TABLE sel_fb_part (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO sel_fb_part VALUES (1);
COMMIT;
SELECT id FROM sel_fb_part AS OF TIMESTAMP SYSTIMESTAMP PARTITION (p1);
SELECT id FROM sel_fb_part AS OF TIMESTAMP SYSTIMESTAMP PARTITION FOR (1);
DROP TABLE sel_fb_part;
```

### 别名、空值排序和多段命名子查询

选择列表别名可以用于 `ORDER BY`，不能用于同一查询块的 `WHERE`。需要按别名过滤时，把查询放进内联视图。

```sql
CREATE TABLE sel_alias (id INT, salary NUMBER);
INSERT INTO sel_alias VALUES (1, 100);
INSERT INTO sel_alias VALUES (2, NULL);
INSERT INTO sel_alias VALUES (3, 200);
SELECT salary AS sal FROM sel_alias ORDER BY sal DESC NULLS LAST;
SELECT id, sal
FROM (SELECT id, salary AS sal FROM sel_alias) v
WHERE sal > 100
ORDER BY id;
WITH d10 AS (SELECT id FROM sel_alias WHERE salary = 100),
     d20 AS (SELECT id FROM sel_alias WHERE salary = 200)
SELECT id FROM d10
UNION ALL
SELECT id FROM d20
ORDER BY 1;
DROP TABLE sel_alias;
```

后面的命名子查询可以引用前面已经定义的名称。`WITH` 中的查询名只在当前语句中可见。`NULLS LAST` 把空工资排在降序结果的最后。

### 按分析函数结果过滤

分析函数不能直接写在 `WHERE` 中。需要按前一行工资过滤时，先在内联视图中计算，再在外层过滤：

```sql
CREATE TABLE sel_lag (id INT, salary NUMBER);
INSERT INTO sel_lag VALUES (1, 1000);
INSERT INTO sel_lag VALUES (2, 1500);
INSERT INTO sel_lag VALUES (3, 1200);
SELECT id, salary, prev_sal
FROM (
  SELECT id, salary, LAG(salary, 1) OVER (ORDER BY id) AS prev_sal
  FROM sel_lag
)
WHERE prev_sal IS NOT NULL
ORDER BY id;
DROP TABLE sel_lag;
```

### 没有 GROUP BY 时使用 HAVING

```sql
CREATE TABLE sel_hv (id INT, dept_id INT, salary NUMBER);
INSERT INTO sel_hv VALUES (1, 10, 1000);
INSERT INTO sel_hv VALUES (2, 10, 2000);
SELECT AVG(salary) FROM sel_hv HAVING AVG(salary) > 1000;
SELECT COUNT(*) FROM sel_hv HAVING COUNT(*) > 0;
DROP TABLE sel_hv;
```

没有 `GROUP BY` 时，`HAVING` 对全部选中行计算聚合。平均工资大于 1000 时返回一行。

### 限制返回行数

下面的语句先按编号排序，再返回前两行：

```sql
CREATE TABLE sel_lim (id INT, name VARCHAR2(20));
INSERT INTO sel_lim VALUES (1, 'A');
INSERT INTO sel_lim VALUES (2, 'B');
INSERT INTO sel_lim VALUES (3, 'C');
SELECT id, name FROM sel_lim ORDER BY id LIMIT 2;
SELECT id, name FROM sel_lim ORDER BY id LIMIT 1, 2;
DROP TABLE sel_lim;
```

`LIMIT 2` 返回排序后的前两行。`LIMIT 1, 2` 跳过第一行后再返回两行。没有 `ORDER BY` 时，`LIMIT` 返回哪些行不确定。

### 锁定选中行

```sql
CREATE TABLE sel_fu (id INT, name VARCHAR2(20));
INSERT INTO sel_fu VALUES (1, 'A');
INSERT INTO sel_fu VALUES (2, 'B');
COMMIT;
SELECT id, name FROM sel_fu WHERE id = 1 FOR UPDATE;
ROLLBACK;
DROP TABLE sel_fu;
```

`FOR UPDATE` 锁定选中行，直到事务提交或回滚。它只能用于顶层查询，不能与闪回查询一起使用。

### DISTINCT 与 ORDER BY

```sql
CREATE TABLE sel_dist (dept_id INT, name VARCHAR2(20));
INSERT INTO sel_dist VALUES (10, 'A');
INSERT INTO sel_dist VALUES (10, 'B');
INSERT INTO sel_dist VALUES (20, 'C');
SELECT DISTINCT dept_id FROM sel_dist ORDER BY dept_id;
DROP TABLE sel_dist;
```

`DISTINCT` 去掉重复行。与 `ORDER BY` 一起使用时，排序列应能由选择列表确定。

### 空值过滤和 CASE 表达式

```sql
CREATE TABLE sel_null (id INT, name VARCHAR2(20), comm NUMBER);
INSERT INTO sel_null VALUES (1, 'A', NULL);
INSERT INTO sel_null VALUES (2, 'B', 100);
SELECT id, CASE WHEN comm IS NULL THEN 0 ELSE comm END AS comm_n
FROM sel_null
WHERE name IS NOT NULL
ORDER BY id;
DROP TABLE sel_null;
```

`IS NULL` 判断空值。`CASE` 可以按条件返回不同结果。空值规则见 [NULL](../basic_elements/nulls.md)。

### 标量子查询

```sql
CREATE TABLE sel_sq (id INT, salary NUMBER);
INSERT INTO sel_sq VALUES (1, 100);
INSERT INTO sel_sq VALUES (2, 200);
SELECT id, (SELECT MAX(salary) FROM sel_sq) AS max_sal FROM sel_sq ORDER BY id;
SELECT id FROM sel_sq WHERE salary = (SELECT MAX(salary) FROM sel_sq);
DROP TABLE sel_sq;
```

标量子查询返回单行单列。返回 0 行时结果为 `NULL`。返回多于一行时报错。

### 使用 Hint 查询

```sql
CREATE TABLE sel_hint (id INT, name VARCHAR2(20));
INSERT INTO sel_hint VALUES (1, 'A');
SELECT /*+ FULL(sel_hint) */ id, name FROM sel_hint WHERE id = 1;
DROP TABLE sel_hint;
```

Hint 写在 `SELECT` 之后。它影响执行计划，不改变查询返回的逻辑结果。

### 使用限制

查询时，下列限制经常导致语句失败或结果与预期不同：

- 多表查询中列名重复时，必须限定列名。
- `WHERE` 不能使用选择列表别名。
- `HAVING` 可以使用聚合函数，`WHERE` 不能。
- `FOR UPDATE` 只能用于顶层查询，不能与闪回查询一起使用。
- 没有 `ORDER BY` 时，`LIMIT` 返回哪些行不确定。
- `DISTINCT` 与 `ORDER BY` 一起使用时，排序列应能由选择列表确定。
- `DISTINCT` 不能与选择列表中的大对象列一起使用。
- 内联视图必须有别名。
- 集合查询各分支的列数必须相同，类型必须兼容。
- 层次查询的 `CONNECT BY` 条件中至少有一个表达式要用 `PRIOR` 限定。

### 子句组合时的边界

一条查询可以同时使用过滤、分组、排序和限制行数。写这些子句时，按处理顺序检查：

- `WHERE` 只能过滤明细行，不能使用聚合函数，也不能使用选择列表别名。
- `HAVING` 过滤分组结果，可以使用聚合函数。
- `ORDER BY` 可以使用选择列表别名和位置。
- `LIMIT` 在 `ORDER BY` 之后计算。需要稳定分页时，先写出能唯一确定顺序的排序项。
- `FOR UPDATE` 写在整个查询最后，并且只能用于顶层查询。

下面的语句同时使用 `WHERE`、`GROUP BY`、`HAVING`、`ORDER BY` 和 `LIMIT`：

```sql
CREATE TABLE sel_bound (id INT, dept_id INT, salary NUMBER);
INSERT INTO sel_bound VALUES (1, 10, 1000);
INSERT INTO sel_bound VALUES (2, 10, 2000);
INSERT INTO sel_bound VALUES (3, 20, 1500);
INSERT INTO sel_bound VALUES (4, 20, 1800);
SELECT dept_id, AVG(salary) AS avg_sal
FROM sel_bound
WHERE salary >= 1000
GROUP BY dept_id
HAVING AVG(salary) >= 1500
ORDER BY avg_sal DESC
LIMIT 2;
DROP TABLE sel_bound;
```

`WHERE salary >= 1000` 先去掉明细行。`HAVING AVG(salary) >= 1500` 再过滤分组。`ORDER BY avg_sal DESC` 使用选择列表别名。`LIMIT 2` 返回排序后的前两行。

### 多表查询中的列限定

多表查询中，同名列必须限定。下面的语句用别名限定员工编号和部门编号：

```sql
CREATE TABLE sel_q_emp (id INT, dept_id INT, name VARCHAR2(20));
CREATE TABLE sel_q_dept (dept_id INT, name VARCHAR2(20));
INSERT INTO sel_q_emp VALUES (1, 10, 'A');
INSERT INTO sel_q_dept VALUES (10, '销售');
SELECT e.id, e.name, d.name AS dept_name
FROM sel_q_emp e JOIN sel_q_dept d ON e.dept_id = d.dept_id;
DROP TABLE sel_q_emp;
DROP TABLE sel_q_dept;
```

两张表都有 `name` 列。选择列表和连接条件都用别名限定后，结果列不会互相混淆。

### 先过滤再分组

```sql
CREATE TABLE sel_fg3 (id INT, dept_id INT, salary NUMBER);
INSERT INTO sel_fg3 VALUES (1, 10, 1000);
INSERT INTO sel_fg3 VALUES (2, 10, 2000);
INSERT INTO sel_fg3 VALUES (3, 20, 1500);
SELECT dept_id, AVG(salary)
FROM sel_fg3
WHERE salary >= 1000
GROUP BY dept_id
HAVING AVG(salary) >= 1500
ORDER BY dept_id;
DROP TABLE sel_fg3;
```

`WHERE` 先过滤明细行。`GROUP BY` 再分组。`HAVING` 过滤分组结果。`ORDER BY` 最后排序。

### 分组后按聚合结果排序

```sql
CREATE TABLE sel_gs4 (dept_id INT, salary NUMBER);
INSERT INTO sel_gs4 VALUES (10, 1000);
INSERT INTO sel_gs4 VALUES (10, 2000);
INSERT INTO sel_gs4 VALUES (20, 1500);
SELECT dept_id, SUM(salary) AS total
FROM sel_gs4
GROUP BY dept_id
ORDER BY total DESC;
DROP TABLE sel_gs4;
```

`ORDER BY` 可以使用选择列表别名。`total` 是 `SUM(salary)` 的别名。

### 用 INTERSECT 取两个查询的交集

```sql
CREATE TABLE sel_in4 (id INT, dept_id INT);
INSERT INTO sel_in4 VALUES (1, 10);
INSERT INTO sel_in4 VALUES (2, 20);
INSERT INTO sel_in4 VALUES (3, 10);
SELECT id FROM sel_in4 WHERE dept_id = 10
INTERSECT
SELECT id FROM sel_in4 WHERE id <= 2
ORDER BY id;
DROP TABLE sel_in4;
```

### 右外连接保留右表全部行

```sql
CREATE TABLE sel_rj_e (id INT, dept_id INT, name VARCHAR2(20));
CREATE TABLE sel_rj_d (dept_id INT, dept_name VARCHAR2(20));
INSERT INTO sel_rj_e VALUES (1, 10, 'A');
INSERT INTO sel_rj_d VALUES (10, '销售');
INSERT INTO sel_rj_d VALUES (20, '研发');
SELECT e.name, d.dept_name FROM sel_rj_e e RIGHT JOIN sel_rj_d d ON e.dept_id = d.dept_id ORDER BY d.dept_id;
DROP TABLE sel_rj_e;
DROP TABLE sel_rj_d;
```

### 交叉连接返回笛卡尔积

```sql
CREATE TABLE sel_cj_a (id INT);
CREATE TABLE sel_cj_b (id INT);
INSERT INTO sel_cj_a VALUES (1);
INSERT INTO sel_cj_b VALUES (2);
SELECT a.id, b.id FROM sel_cj_a a CROSS JOIN sel_cj_b b;
DROP TABLE sel_cj_a;
DROP TABLE sel_cj_b;
```

### 用 MINUS 取差集

```sql
CREATE TABLE sel_mi4 (id INT);
INSERT INTO sel_mi4 VALUES (1);
INSERT INTO sel_mi4 VALUES (2);
INSERT INTO sel_mi4 VALUES (3);
SELECT id FROM sel_mi4 WHERE id <= 2
MINUS
SELECT id FROM sel_mi4 WHERE id = 2
ORDER BY id;
DROP TABLE sel_mi4;
```

### 用 UNION ALL 保留重复行

```sql
CREATE TABLE sel_ua4 (id INT);
INSERT INTO sel_ua4 VALUES (1);
INSERT INTO sel_ua4 VALUES (1);
SELECT id FROM sel_ua4
UNION ALL
SELECT id FROM sel_ua4
ORDER BY id;
DROP TABLE sel_ua4;
```

### 在 FROM 中使用子查询

```sql
CREATE TABLE sel_sq4 (id INT, dept_id INT);
INSERT INTO sel_sq4 VALUES (1, 10);
INSERT INTO sel_sq4 VALUES (2, 20);
SELECT id FROM (SELECT id, dept_id FROM sel_sq4 WHERE dept_id = 10) t;
DROP TABLE sel_sq4;
```

内联视图必须有别名。

### 层次查询中排列兄弟行

```sql
CREATE TABLE sel_sib4 (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO sel_sib4 VALUES (1, NULL, 'King');
INSERT INTO sel_sib4 VALUES (2, 1, 'B');
INSERT INTO sel_sib4 VALUES (3, 1, 'A');
SELECT emp_id, name FROM sel_sib4 START WITH manager_id IS NULL CONNECT BY PRIOR emp_id = manager_id ORDER SIBLINGS BY name;
DROP TABLE sel_sib4;
```

### 无法立即获得锁时立即失败

```sql
CREATE TABLE sel_nw4 (id INT);
INSERT INTO sel_nw4 VALUES (1);
SELECT id FROM sel_nw4 WHERE id = 1 FOR UPDATE NOWAIT;
COMMIT;
DROP TABLE sel_nw4;
```

### 用 EXISTS 判断相关行是否存在

```sql
CREATE TABLE sel_ex5 (id INT, dept_id INT);
INSERT INTO sel_ex5 VALUES (1, 10);
INSERT INTO sel_ex5 VALUES (2, 20);
SELECT id FROM sel_ex5 e WHERE EXISTS (SELECT 1 FROM sel_ex5 x WHERE x.dept_id = e.dept_id AND x.id <> e.id);
DROP TABLE sel_ex5;
```

### 分组后用 HAVING 过滤

```sql
CREATE TABLE sel_hv5 (dept_id INT, salary NUMBER);
INSERT INTO sel_hv5 VALUES (10, 1000);
INSERT INTO sel_hv5 VALUES (10, 2000);
INSERT INTO sel_hv5 VALUES (20, 1500);
SELECT dept_id, COUNT(*) FROM sel_hv5 GROUP BY dept_id HAVING COUNT(*) >= 2;
DROP TABLE sel_hv5;
```

### 用 CUBE 生成各分组组合

```sql
CREATE TABLE sel_cu5 (dept_id INT, salary NUMBER);
INSERT INTO sel_cu5 VALUES (10, 1000);
INSERT INTO sel_cu5 VALUES (20, 1500);
SELECT dept_id, SUM(salary) FROM sel_cu5 GROUP BY CUBE (dept_id) ORDER BY dept_id;
DROP TABLE sel_cu5;
```

### 用 GROUPING SETS 分别聚合

```sql
CREATE TABLE sel_gs6 (dept_id INT, job VARCHAR2(10), salary NUMBER);
INSERT INTO sel_gs6 VALUES (10, 'CLERK', 1000);
INSERT INTO sel_gs6 VALUES (10, 'MGR', 2000);
INSERT INTO sel_gs6 VALUES (20, 'CLERK', 1500);
SELECT dept_id, job, SUM(salary) FROM sel_gs6 GROUP BY GROUPING SETS ((dept_id), (job), ()) ORDER BY dept_id, job;
DROP TABLE sel_gs6;
```

### 锁定选中行并限制等待时间

```sql
CREATE TABLE sel_wt6 (id INT);
INSERT INTO sel_wt6 VALUES (1);
SELECT id FROM sel_wt6 WHERE id = 1 FOR UPDATE WAIT 5;
COMMIT;
DROP TABLE sel_wt6;
```

### 只读取指定分区

```sql
CREATE TABLE sel_pt6 (id INT, name VARCHAR2(20))
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO sel_pt6 VALUES (1, 'A');
INSERT INTO sel_pt6 VALUES (12, 'B');
SELECT id, name FROM sel_pt6 PARTITION (p1);
SELECT id, name FROM sel_pt6 PARTITION FOR (1);
DROP TABLE sel_pt6;
```

### 把行转成列

```sql
CREATE TABLE sel_pv6 (id INT, dept_id INT, salary NUMBER);
INSERT INTO sel_pv6 VALUES (1, 10, 1000);
INSERT INTO sel_pv6 VALUES (2, 20, 1500);
SELECT * FROM sel_pv6 PIVOT (SUM(salary) FOR dept_id IN (10 AS d10, 20 AS d20));
DROP TABLE sel_pv6;
```

### 展开 JSON 对象中的多个字段

```sql
SELECT * FROM JSON_TABLE('{"id":1,"name":"A"}', '$' COLUMNS (id VARCHAR2(10) PATH '$.id', name VARCHAR2(20) PATH '$.name'));
```

### 用 EXCEPT 取差集

```sql
CREATE TABLE sel_ex7 (id INT);
INSERT INTO sel_ex7 VALUES (1);
INSERT INTO sel_ex7 VALUES (2);
INSERT INTO sel_ex7 VALUES (3);
SELECT id FROM sel_ex7 WHERE id <= 2
EXCEPT
SELECT id FROM sel_ex7 WHERE id = 2
ORDER BY id;
DROP TABLE sel_ex7;
```

### 用 INTERSECT ALL 保留交集中的重复行

```sql
CREATE TABLE sel_ia7 (id INT);
INSERT INTO sel_ia7 VALUES (1);
INSERT INTO sel_ia7 VALUES (1);
SELECT id FROM sel_ia7
INTERSECT ALL
SELECT id FROM sel_ia7
ORDER BY id;
DROP TABLE sel_ia7;
```

### 用 EXCEPT ALL 按重复次数保留差集

```sql
CREATE TABLE sel_ea7 (id INT);
INSERT INTO sel_ea7 VALUES (1);
INSERT INTO sel_ea7 VALUES (1);
INSERT INTO sel_ea7 VALUES (2);
CREATE TABLE sel_eb7 (id INT);
INSERT INTO sel_eb7 VALUES (1);
SELECT id FROM sel_ea7
EXCEPT ALL
SELECT id FROM sel_eb7
ORDER BY id;
DROP TABLE sel_ea7;
DROP TABLE sel_eb7;
```

### 在 WITH 中定义多个命名子查询

```sql
CREATE TABLE sel_wm7 (id INT, dept_id INT);
INSERT INTO sel_wm7 VALUES (1, 10);
INSERT INTO sel_wm7 VALUES (2, 20);
WITH d10 AS (SELECT id FROM sel_wm7 WHERE dept_id = 10),
     d20 AS (SELECT id FROM sel_wm7 WHERE dept_id = 20)
SELECT id FROM d10
UNION ALL
SELECT id FROM d20
ORDER BY id;
DROP TABLE sel_wm7;
```

### 用 IN 子查询过滤

```sql
CREATE TABLE sel_in7 (id INT, dept_id INT);
INSERT INTO sel_in7 VALUES (1, 10);
INSERT INTO sel_in7 VALUES (2, 20);
SELECT id FROM sel_in7 WHERE dept_id IN (SELECT dept_id FROM sel_in7 WHERE id = 1);
DROP TABLE sel_in7;
```

### 在选择列表中使用 CASE

```sql
CREATE TABLE sel_cs7 (id INT, salary NUMBER);
INSERT INTO sel_cs7 VALUES (1, 1000);
INSERT INTO sel_cs7 VALUES (2, 2000);
SELECT id, CASE WHEN salary >= 1500 THEN 'H' ELSE 'L' END AS grade FROM sel_cs7 ORDER BY id;
DROP TABLE sel_cs7;
```

### 层次查询中使用 NOCYCLE

```sql
CREATE TABLE sel_nc8 (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO sel_nc8 VALUES (1, 2, 'A');
INSERT INTO sel_nc8 VALUES (2, 1, 'B');
SELECT emp_id, name, LEVEL FROM sel_nc8 START WITH emp_id = 1 CONNECT BY NOCYCLE PRIOR emp_id = manager_id ORDER BY emp_id;
DROP TABLE sel_nc8;
```

### 识别层次查询中的叶子行

```sql
CREATE TABLE sel_lf8 (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO sel_lf8 VALUES (1, NULL, 'King');
INSERT INTO sel_lf8 VALUES (2, 1, 'A');
SELECT emp_id, name, CONNECT_BY_ISLEAF FROM sel_lf8 START WITH manager_id IS NULL CONNECT BY PRIOR emp_id = manager_id ORDER BY emp_id;
DROP TABLE sel_lf8;
```

### 按部门计算工资排名

```sql
CREATE TABLE sel_an8 (id INT, dept_id INT, salary NUMBER);
INSERT INTO sel_an8 VALUES (1, 10, 1000);
INSERT INTO sel_an8 VALUES (2, 10, 2000);
INSERT INTO sel_an8 VALUES (3, 20, 1500);
SELECT id, dept_id, salary, RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rk FROM sel_an8 ORDER BY dept_id, rk;
DROP TABLE sel_an8;
```

### 用左外连接找出没有匹配的行

```sql
CREATE TABLE sel_oj9e (id INT, dept_id INT);
CREATE TABLE sel_oj9d (dept_id INT);
INSERT INTO sel_oj9e VALUES (1, 10);
INSERT INTO sel_oj9e VALUES (2, 30);
INSERT INTO sel_oj9d VALUES (10);
SELECT e.id, d.dept_id FROM sel_oj9e e LEFT JOIN sel_oj9d d ON e.dept_id = d.dept_id WHERE d.dept_id IS NULL;
DROP TABLE sel_oj9e;
DROP TABLE sel_oj9d;
```

### 分组时区分 COUNT(*) 和 COUNT(列)

```sql
CREATE TABLE sel_gb9 (dept_id INT, salary NUMBER);
INSERT INTO sel_gb9 VALUES (10, 1000);
INSERT INTO sel_gb9 VALUES (10, NULL);
INSERT INTO sel_gb9 VALUES (20, 1500);
SELECT dept_id, COUNT(*), COUNT(salary), SUM(salary) FROM sel_gb9 GROUP BY dept_id ORDER BY dept_id;
DROP TABLE sel_gb9;
```

### 跳过一行后再取两行

```sql
CREATE TABLE sel_lm9 (id INT);
INSERT INTO sel_lm9 VALUES (1);
INSERT INTO sel_lm9 VALUES (2);
INSERT INTO sel_lm9 VALUES (3);
SELECT id FROM sel_lm9 ORDER BY id LIMIT 1, 2;
DROP TABLE sel_lm9;
```

### 用 UNION 合并两个查询并去掉重复行

```sql
CREATE TABLE sel_un10 (id INT);
INSERT INTO sel_un10 VALUES (1);
INSERT INTO sel_un10 VALUES (2);
SELECT id FROM sel_un10 WHERE id = 1
UNION
SELECT id FROM sel_un10 WHERE id = 2
ORDER BY id;
DROP TABLE sel_un10;
```

### 分组后按平均工资过滤

```sql
CREATE TABLE sel_hv10 (dept_id INT, salary NUMBER);
INSERT INTO sel_hv10 VALUES (10, 1000);
INSERT INTO sel_hv10 VALUES (10, 2000);
INSERT INTO sel_hv10 VALUES (20, 1500);
SELECT dept_id, AVG(salary) FROM sel_hv10 GROUP BY dept_id HAVING AVG(salary) >= 1500 ORDER BY dept_id;
DROP TABLE sel_hv10;
```

### 降序排序时把空值放在最后

```sql
CREATE TABLE sel_ob10 (id INT, salary NUMBER);
INSERT INTO sel_ob10 VALUES (1, NULL);
INSERT INTO sel_ob10 VALUES (2, 2000);
INSERT INTO sel_ob10 VALUES (3, 1000);
SELECT id, salary FROM sel_ob10 ORDER BY salary DESC NULLS LAST;
DROP TABLE sel_ob10;
```
