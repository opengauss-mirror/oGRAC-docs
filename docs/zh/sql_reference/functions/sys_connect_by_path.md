# SYS_CONNECT_BY_PATH

## 语法

```
SYS_CONNECT_BY_PATH(column, char)
```

## 用途

`SYS_CONNECT_BY_PATH` 只能用在层次查询中。它返回从根行到当前行的列值路径，各层列值之间用 `char` 分隔。

- `column`：路径中显示的列。类型可以是 `CHAR`、`VARCHAR2`、`NCHAR` 或 `NVARCHAR2`。

- `char`：路径分隔符。类型与 `column` 相同。

返回 `VARCHAR2` 字符串，字符集与 `column` 相同。层次查询写法见 [层次查询](../queries/queries_hierarchical.md)。

## 参数

- `column`：路径中显示的列。类型可以是 `CHAR`、`VARCHAR2`、`NCHAR` 或 `NVARCHAR2`。

- `char`：路径分隔符。类型与 `column` 相同。

## 返回值

它返回从根行到当前行的列值路径，各层列值之间用 `char` 分隔。返回 `VARCHAR2` 字符串，字符集与 `column` 相同。

## 空值

列值为 `NULL` 时，该层路径仍保留分隔符。

## 示例

下面的语句返回从根到当前行的姓名路径：

```sql
CREATE TABLE emp_tree (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO emp_tree VALUES (1, NULL, 'King');
INSERT INTO emp_tree VALUES (2, 1, 'A');
INSERT INTO emp_tree VALUES (3, 2, 'C');
SELECT name, SYS_CONNECT_BY_PATH(name, '/') AS path
FROM emp_tree
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
DROP TABLE emp_tree;
```

也可以用 `LEVEL` 生成路径：

```sql
SELECT LEVEL, SYS_CONNECT_BY_PATH(dummy, '/') AS path
FROM SYS_DUMMY
CONNECT BY LEVEL <= 3;
```

下面的语句按路径过滤，并同时返回层次深度：

```sql
CREATE TABLE emp_path (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO emp_path VALUES (1, NULL, 'King');
INSERT INTO emp_path VALUES (2, 1, 'A');
INSERT INTO emp_path VALUES (3, 2, 'C');
SELECT LEVEL, name, SYS_CONNECT_BY_PATH(name, '/') AS path
FROM emp_path
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
SELECT name, path
FROM (
  SELECT name, SYS_CONNECT_BY_PATH(name, '/') AS path
  FROM emp_path
  START WITH manager_id IS NULL
  CONNECT BY PRIOR emp_id = manager_id
)
WHERE path LIKE '/King%';
DROP TABLE emp_path;
```

下面的语句演示用路径结果过滤层次行：

```sql
CREATE TABLE scp_t4 (emp_id INT, manager_id INT, name VARCHAR2(20));
INSERT INTO scp_t4 VALUES (1, NULL, 'King');
INSERT INTO scp_t4 VALUES (2, 1, 'A');
SELECT name, SYS_CONNECT_BY_PATH(name, '/') AS path
FROM scp_t4
START WITH manager_id IS NULL
CONNECT BY PRIOR emp_id = manager_id;
DROP TABLE scp_t4;
```
