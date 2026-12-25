# SQL 标准

美国国家标准学会和国际标准化组织都接受 SQL 作为关系数据库的标准语言。两个组织同时发布新标准时，标准名称按各自惯例书写，内容相同。

## SQL 的工作方式

SQL 是一种数据子语言。它向关系数据库提供接口，全部 SQL 语句都是发给数据库的指令。这一点与 C 这类通用编程语言不同。SQL 的特点包括：

- 按集合处理数据，而不是逐个处理单个数据项。
- 自动完成对数据的访问路径选择。
- 单条语句本身就可以完成复杂操作。流程控制语句最初不属于 SQL 标准，现在可以在持久化存储模块中找到。PL/SQL 提供相近的过程化能力。

SQL 让用户在逻辑层处理数据。只有在需要操纵数据时，才需要关心实现细节。例如，从表中检索一组行时，只需定义过滤条件。满足条件的行一次返回，可以交给用户、另一条 SQL 语句或应用程序。不必逐行处理，也不必关心这些行如何物理存储或检索。全部 SQL 语句都经过优化器，由优化器选择访问指定数据的方式。Hint 可以影响优化器的选择。详见 [Hints](../basic_elements/comments.md#hints)。

SQL 提供完成下列任务的语句：

- 查询数据
- 在表中插入、更新和删除行
- 创建、替换、修改和删除对象
- 控制对数据库及其对象的访问
- 保证数据库一致性和完整性

SQL 把上述任务统一到同一种语言中。

语句从客户端发送到数据库后，经过解析、检查、优化和执行，并返回结果或状态。处理过程通常包括：

1. 解析语句文本，识别关键字、标识符、字面量和操作符。
2. 检查对象是否存在、权限是否足够、类型是否兼容。
3. 选择执行计划。
4. 执行计划并返回结果集或执行状态。

一条语句可以包含注释和 Hint。普通注释不影响执行。注释写法见 [注释](../basic_elements/comments.md)。大小写规则见 [词法约定](lexical_conventions.md)。对象命名规则见 [数据库对象名和限定符](../basic_elements/database_object_names.md)。

## 通用语言

主要关系数据库都支持 SQL。已经掌握的 SQL 技能可以带到另一种数据库中。用 SQL 编写的程序通常也具有可移植性，往往只需少量修改就能在不同数据库之间迁移。产品扩展会带来差异，移植时应逐条核对本参考中标明的限制。

oGRAC 兼容 SQL:2003，并对后续标准提供部分支持。ANSI 类型名映射见 [ANSI 兼容数据类型](../basic_elements/data_types.md#ansi-兼容数据类型)。

标准 SQL 的集合处理方式可以直接用查询观察：

```sql
SELECT dummy FROM SYS_DUMMY;
SELECT COUNT(*) FROM SYS_DUMMY;

CREATE TABLE std_emp (id INT, dept_id INT, salary NUMBER);
INSERT INTO std_emp VALUES (1, 10, 100);
INSERT INTO std_emp VALUES (2, 10, 200);
INSERT INTO std_emp VALUES (3, 20, 150);
SELECT dept_id, COUNT(*), AVG(salary)
FROM std_emp
GROUP BY dept_id
ORDER BY dept_id;
DROP TABLE std_emp;
```

标准 SQL 也用同一套语句完成插入、更新和删除。事务提交后，修改对后续查询可见。事务控制见 [COMMIT](../statements/commit.md) 和 [ROLLBACK](../statements/rollback.md)。

## 事务和权限

标准 SQL 还包含事务控制和权限控制。提交后修改永久生效。授权后，被授权者才能访问对应对象。事务控制见 [COMMIT](../statements/commit.md)。权限控制见 [GRANT](../statements/grant.md)。

```sql
CREATE TABLE std_tx (id INT);
INSERT INTO std_tx VALUES (1);
COMMIT;
SELECT COUNT(*) FROM std_tx;
DROP TABLE std_tx;
```

提交后，后续查询可以看到已经写入的行。回滚会撤销尚未提交的修改。权限控制决定其他用户能否访问这些对象。

## 本手册中的写法

本手册按数据库实际接受的 SQL 写法说明语句、函数和条件。示例使用 `SYS_DUMMY`、`DV_SESSIONS`、`MY_TABLES` 等原生对象。需要查看某条语句的完整语法时，进入对应语句页。

## 查询、DML 和 DDL 都属于 SQL

标准 SQL 用查询读取数据，用 DML 修改数据，用 DDL 定义对象。下面的语句分别演示这三类操作：

```sql
CREATE TABLE std_all (id INT, name VARCHAR2(20));
INSERT INTO std_all VALUES (1, 'A');
UPDATE std_all SET name = 'A1' WHERE id = 1;
SELECT id, name FROM std_all;
DELETE FROM std_all WHERE id = 1;
DROP TABLE std_all;
```

## 集合查询一次返回全部匹配行

```sql
CREATE TABLE std_set (id INT, dept_id INT);
INSERT INTO std_set VALUES (1, 10);
INSERT INTO std_set VALUES (2, 20);
INSERT INTO std_set VALUES (3, 10);
SELECT id FROM std_set WHERE dept_id = 10 ORDER BY id;
DROP TABLE std_set;
```
