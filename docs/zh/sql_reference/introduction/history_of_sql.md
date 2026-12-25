# SQL 的历史

SQL 起源于关系数据库研究。早期关系数据库论文提出用声明式语言访问数据后，结构化查询语言逐步成为关系数据库的通用访问方式。随后各数据库产品实现 SQL，标准化组织也陆续发布 SQL 标准。

SQL 把数据看成表中的行和列。用户描述要得到什么结果，而不必指定逐行处理步骤。这种声明式写法使同一条语句可以完成查询、插入、更新、删除和对象定义。

## 表、行和列

关系数据库把数据组织成表。表由行和列组成。每一列有名称和数据类型。行表示一条记录。同一张表中的行具有相同的列结构。

SQL 用集合方式处理这些行：一条查询可以一次返回多行，一条更新可以一次修改多行。过滤条件写在 `WHERE` 中，连接条件写在 `FROM` 或 `WHERE` 中，分组写在 `GROUP BY` 中。数据库根据这些子句决定访问路径。

## 从过程化访问到声明式访问

早期数据访问通常依赖过程化程序，按记录逐条读取和修改。应用程序需要自己决定先读哪一行、如何查找匹配记录。SQL 把过滤、连接、分组和排序写成语句中的子句。应用程序因此可以把注意力放在业务结果上，而不必自己实现每一种查找步骤。

声明式写法也使同一条语句可以在不同数据量下继续使用。数据分布变化后，优化器可以改选执行计划，语句文本不必跟着改写。

## 标准化

结构化查询语言成为关系数据库的通用访问方式后，标准化组织陆续发布 SQL 标准。不同产品在实现标准 SQL 的同时，通常还会提供扩展。阅读本参考时，应以本参考中的语法、语义和示例为准。

今天，应用程序和用户通过 SQL 定义对象、查询数据和修改数据。对象定义使用数据定义语句，数据修改使用数据操纵语句，事务边界使用事务控制语句。

SQL 标准的演进和兼容范围见 [SQL 标准](sql_standards_overview.md)。语句分类见 [语句类型](../statements/types_of_sql_statements.md)。词法规则见 [词法约定](lexical_conventions.md)。基本要素见 [SQL 基本要素](../basic_elements/basic_elements.md)。

阅读语句前，先确认对象名、字面量、空值和数据类型的写法。这些规则决定同一条语句在不同会话中如何解释。查询章说明如何组合过滤、连接、分组和排序。语句章按字母列出每条语句的语法和示例。函数章按类别和字母说明内置函数。条件章说明 `WHERE` 和 `HAVING` 中可用的判断写法。

```sql
SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY WHERE dummy = 'X';

CREATE TABLE hist_emp (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO hist_emp VALUES (1, 'A', 10);
INSERT INTO hist_emp VALUES (2, 'B', 20);
SELECT name FROM hist_emp WHERE dept_id = 10;
UPDATE hist_emp SET name = 'A1' WHERE id = 1;
SELECT name FROM hist_emp WHERE id = 1;
DROP TABLE hist_emp;
```

同一套声明式写法也可以完成分组和连接。下面的语句按部门统计人数，并与部门表连接：

```sql
CREATE TABLE hist_emp (id INT, name VARCHAR2(20), dept_id INT);
CREATE TABLE hist_dept (dept_id INT, dept_name VARCHAR2(20));
INSERT INTO hist_emp VALUES (1, 'A', 10);
INSERT INTO hist_emp VALUES (2, 'B', 20);
INSERT INTO hist_dept VALUES (10, '销售');
INSERT INTO hist_dept VALUES (20, '研发');
SELECT d.dept_name, COUNT(*) AS cnt
FROM hist_emp e
JOIN hist_dept d ON e.dept_id = d.dept_id
GROUP BY d.dept_name
ORDER BY d.dept_name;
DROP TABLE hist_emp;
DROP TABLE hist_dept;
```

下面的语句用过滤、分组和排序一次返回各部门人数：

```sql
CREATE TABLE hist_cnt (id INT, dept_id INT);
INSERT INTO hist_cnt VALUES (1, 10);
INSERT INTO hist_cnt VALUES (2, 10);
INSERT INTO hist_cnt VALUES (3, 20);
SELECT dept_id, COUNT(*) FROM hist_cnt GROUP BY dept_id ORDER BY dept_id;
DROP TABLE hist_cnt;
```

## 事务边界

数据操纵语句修改的是当前事务中的数据。提交后，其他会话随后执行的语句可以看到这些修改。回滚后，本事务中尚未提交的修改被撤销。

```sql
CREATE TABLE hist_tx (id INT, name VARCHAR2(20));
INSERT INTO hist_tx VALUES (1, 'A');
COMMIT;
UPDATE hist_tx SET name = 'A1' WHERE id = 1;
ROLLBACK;
SELECT name FROM hist_tx WHERE id = 1;
DROP TABLE hist_tx;
```

## 用查询观察集合处理

SQL 按集合处理数据。下面的语句一次返回满足条件的全部行：

```sql
CREATE TABLE hist_emp (id INT, dept_id INT);
INSERT INTO hist_emp VALUES (1, 10);
INSERT INTO hist_emp VALUES (2, 10);
INSERT INTO hist_emp VALUES (3, 20);
SELECT id FROM hist_emp WHERE dept_id = 10 ORDER BY id;
DROP TABLE hist_emp;
```
