# SYS_DUMMY

`SYS_DUMMY` 是只有一行的系统表，用于计算不依赖业务表的表达式。`SYS_DUMMY` 属于 `SYS` 模式，所有用户都可以通过名称 `SYS_DUMMY` 访问。它有一列 `DUMMY`，值为 `X`。因为只有一行，常量表达式只返回一次。

也可以从任意表选择常量、伪列或表达式，但返回次数等于该表的行数。需要保证只计算一次时，使用 `SYS_DUMMY`。

## 选择常量和表达式

从 `SYS_DUMMY` 中可以选择常量、函数、算术表达式和伪列。这类查询常用于查看函数结果、计算表达式，或为 `INSERT` 提供一行值。

```sql
SELECT 1 + 1 FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY;
SELECT UPPER('abc') FROM SYS_DUMMY;
SELECT SYSDATE FROM SYS_DUMMY;
```

## 与其他表的差别

`SYS_DUMMY` 不能插入、更新或删除。对 `SYS_DUMMY` 执行 DML 会失败。`SYS_DUMMY` 也不是分区表，不能使用 `PARTITION` 子句。

只计算表达式、不读取 `DUMMY` 列时，执行计划可以把对 `SYS_DUMMY` 的访问优化掉。读取 `DUMMY` 列时，仍会访问该表。

```sql
SELECT dummy FROM SYS_DUMMY WHERE dummy = 'X';
```

## 在其他语句中使用

`SYS_DUMMY` 可以作为子查询、`INSERT ... SELECT` 的源，或 `CREATE TABLE AS` 的查询来源。也可以在 `WHERE` 中用 `SYS_DUMMY` 计算条件表达式。

```sql
SELECT dummy FROM SYS_DUMMY WHERE EXISTS (SELECT 1 FROM SYS_DUMMY);
CREATE TABLE dual_demo AS SELECT 1 AS id FROM SYS_DUMMY;
DROP TABLE dual_demo;
SELECT 1 FROM SYS_DUMMY WHERE 1 = 1;
CREATE TABLE dual_ins (id INT);
INSERT INTO dual_ins SELECT 1 FROM SYS_DUMMY;
SELECT id FROM dual_ins;
DROP TABLE dual_ins;
```

`SYS_DUMMY` 也常用于给已有表补一行计算结果，或在 `UPDATE` 中提供常量表达式：

```sql
CREATE TABLE dual_emp (id INT, name VARCHAR2(20), bonus NUMBER);
INSERT INTO dual_emp VALUES (1, 'A', NULL);
INSERT INTO dual_emp SELECT 2, UPPER('b'), 100 FROM SYS_DUMMY;
UPDATE dual_emp SET bonus = NVL(bonus, (SELECT 0 FROM SYS_DUMMY)) WHERE id = 1;
SELECT id, name, bonus FROM dual_emp ORDER BY id;
DROP TABLE dual_emp;
```

`SYS_DUMMY` 也可以用来计算条件表达式，或把函数结果写入新表：

```sql
SELECT CASE WHEN dummy = 'X' THEN 1 ELSE 0 END FROM SYS_DUMMY;
CREATE TABLE dual_calc AS SELECT UPPER('abc') AS name, NVL(NULL, 0) AS n FROM SYS_DUMMY;
SELECT name, n FROM dual_calc;
DROP TABLE dual_calc;
```

## 与业务表组合

`SYS_DUMMY` 可以和业务表一起出现在子查询中，用来提供常量或只计算一次的表达式。

```sql
CREATE TABLE dual_join (id INT, name VARCHAR2(20));
INSERT INTO dual_join VALUES (1, 'A');
SELECT d.id, d.name, s.dummy
FROM dual_join d, SYS_DUMMY s
ORDER BY d.id;
SELECT id FROM dual_join WHERE EXISTS (SELECT 1 FROM SYS_DUMMY WHERE dummy = 'X');
DROP TABLE dual_join;
```

`SYS_DUMMY` 只有一行，因此与业务表组合时不会放大业务表的行数。需要只计算一次常量表达式时，优先从 `SYS_DUMMY` 查询。

## 使用限制

- `SYS_DUMMY` 不能插入、更新或删除。
- `SYS_DUMMY` 不是分区表，不能使用 `PARTITION` 子句。
- 从业务表选择常量时，返回次数等于该表行数。需要只计算一次时，使用 `SYS_DUMMY`。
- 读取 `DUMMY` 列时，仍会访问该表。只计算表达式时，执行计划可以把对 `SYS_DUMMY` 的访问优化掉。

## 用 SYS_DUMMY 生成一行计算结果

下面的语句用 `SYS_DUMMY` 计算表达式，并把结果写入新表：

```sql
CREATE TABLE dual_one AS
SELECT UPPER('abc') AS name, NVL(NULL, 0) AS n, SYSDATE AS ts FROM SYS_DUMMY;
SELECT name, n FROM dual_one;
DROP TABLE dual_one;
```

`SYS_DUMMY` 只有一行，因此这类 `CREATE TABLE AS` 只生成一行结果。

## 用 SYS_DUMMY 计算日期和空值

```sql
SELECT SYSDATE, NVL(NULL, 0), UPPER('abc') FROM SYS_DUMMY;
SELECT CASE WHEN dummy = 'X' THEN 'Y' ELSE 'N' END FROM SYS_DUMMY;
```

`SYS_DUMMY` 只有一行，因此这类常量表达式只返回一次。
