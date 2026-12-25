# NVL

## 语法

```
NVL(expr1, expr2)
```

## 用途

`NVL` 用于在查询结果中把空值替换成指定值。如果 `expr1` 为 `NULL`，`NVL` 返回 `expr2`。如果 `expr1` 不为 `NULL`，`NVL` 返回 `expr1`。

- `expr1`：待检查的表达式。

- `expr2`：`expr1` 为 `NULL` 时返回的替代值。

两个参数可以是任何数据类型。类型不同时，数据库尝试隐式转换；无法转换时报错。

- `expr1` 为字符类型时，数据库先把 `expr2` 转换成 `expr1` 的类型，再返回结果。

- `expr1` 为数值类型时，数据库按数值优先级转换另一个参数，并返回该类型。

- 两个参数都为 `NULL` 时，返回 `NULL`。

## 参数

- `expr1`：待检查的表达式。

- `expr2`：`expr1` 为 `NULL` 时返回的替代值。

## 返回值

如果 `expr1` 不为 `NULL`，返回 `expr1`。如果 `expr1` 为 `NULL`，返回 `expr2`。

## 空值

`expr1` 为 `NULL` 时返回 `expr2`。两个参数都为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把空佣金显示为指定文本：

```sql
SELECT NVL(NULL, 0) FROM SYS_DUMMY;
SELECT NVL(10, 0) FROM SYS_DUMMY;
SELECT NVL(NULL, 'N/A') FROM SYS_DUMMY;
```

下面的语句在表中把空佣金替换为 0：

```sql
CREATE TABLE nvl_demo (id INT, comm NUMBER);
INSERT INTO nvl_demo VALUES (1, NULL);
INSERT INTO nvl_demo VALUES (2, 100);
SELECT id, NVL(comm, 0) FROM nvl_demo ORDER BY id;
DROP TABLE nvl_demo;
```

两个参数都为 `NULL` 时返回 `NULL`。下面的语句按替换后的结果过滤：

```sql
SELECT NVL(NULL, NULL) FROM SYS_DUMMY;
SELECT NVL('A', 'B') FROM SYS_DUMMY;

CREATE TABLE nvl_f (id INT, comm NUMBER);
INSERT INTO nvl_f VALUES (1, NULL);
INSERT INTO nvl_f VALUES (2, 100);
SELECT id FROM nvl_f WHERE NVL(comm, 0) = 0;
DROP TABLE nvl_f;
```

`NVL` 也可以出现在选择列表、`WHERE` 和 `ORDER BY` 中。两个参数类型不同时，数据库尝试隐式转换。下面的语句把空姓名显示为指定文本，并按替换后的佣金排序：

```sql
CREATE TABLE nvl_ord (id INT, name VARCHAR2(20), comm NUMBER);
INSERT INTO nvl_ord VALUES (1, NULL, NULL);
INSERT INTO nvl_ord VALUES (2, 'B', 50);
SELECT id, NVL(name, 'N/A') AS name, NVL(comm, 0) AS comm
FROM nvl_ord
ORDER BY NVL(comm, 0), id;
DROP TABLE nvl_ord;
```

下面的语句演示在过滤中替换空值：

```sql
CREATE TABLE nvl_f6 (id INT, comm NUMBER);
INSERT INTO nvl_f6 VALUES (1, NULL);
INSERT INTO nvl_f6 VALUES (2, 50);
SELECT id FROM nvl_f6 WHERE NVL(comm, 0) > 0;
DROP TABLE nvl_f6;
```
