# CONCAT

## 语法

```
CONCAT(char [, char]...)
```

## 用途

`CONCAT` 连接一个或多个字符串。它与连接操作符 `||` 类似。

- `char`：待连接的字符串。可以写出一个或多个参数。

返回连接后的字符串。任一参数为 `NULL` 时，按空串处理。全部参数都为 `NULL` 时，结果为 `NULL`。

## 参数

- `char`：待连接的字符串。可以写出一个或多个参数。

## 返回值

返回连接后的字符串。

## 空值

任一参数为 `NULL` 时，按空串处理。全部参数都为 `NULL` 时，结果为 `NULL`。

## 示例

下面的语句连接字符串，并演示空值处理：

```sql
SELECT CONCAT('Hello', 'World') FROM SYS_DUMMY;
SELECT CONCAT('Hello', NULL) FROM SYS_DUMMY;
SELECT CONCAT('A') FROM SYS_DUMMY;
SELECT CONCAT('A', 'B', 'C') FROM SYS_DUMMY;
SELECT CONCAT('A', NULL, 'C') FROM SYS_DUMMY;
SELECT CONCAT(CONCAT('A', 'B'), 'C') FROM SYS_DUMMY;
SELECT CONCAT(NULL, NULL) FROM SYS_DUMMY;
SELECT CONCAT(NULL, NULL, NULL) FROM SYS_DUMMY;
```

下面的语句连接表中的姓和名，并处理空值：

```sql
CREATE TABLE concat_demo (id INT, first_name VARCHAR2(20), last_name VARCHAR2(20));
INSERT INTO concat_demo VALUES (1, 'A', 'B');
INSERT INTO concat_demo VALUES (2, 'C', NULL);
INSERT INTO concat_demo VALUES (3, NULL, NULL);
SELECT id, CONCAT(first_name, last_name) FROM concat_demo ORDER BY id;
DROP TABLE concat_demo;
```

下面的语句按连接结果过滤：

```sql
CREATE TABLE concat_f (id INT, first_name VARCHAR2(20), last_name VARCHAR2(20));
INSERT INTO concat_f VALUES (1, 'A', 'B');
INSERT INTO concat_f VALUES (2, 'C', 'D');
SELECT id FROM concat_f WHERE CONCAT(first_name, last_name) = 'AB';
DROP TABLE concat_f;
```
