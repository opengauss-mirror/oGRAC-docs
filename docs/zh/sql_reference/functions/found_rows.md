# FOUND_ROWS

## 语法

```
FOUND_ROWS()
```

## 用途

`FOUND_ROWS` 返回上一条查询找到的行数。它通常紧跟在查询语句之后调用。上一条查询写出 `SQL_CALC_FOUND_ROWS` 时，即使该查询用 `LIMIT` 限制了返回行数，`FOUND_ROWS` 仍返回未限制前找到的行数。`SQL_CALC_FOUND_ROWS` 见 [SELECT](../statements/select.md)。

## 参数

- 无参数。

## 返回值

返回行数。先执行 `SELECT dummy FROM SYS_DUMMY` 后，`FOUND_ROWS()` 返回 `1`。

## 空值

该函数不接受参数。

## 示例

下面的语句先查询，再读取找到的行数：

```sql
SELECT dummy FROM SYS_DUMMY;
SELECT FOUND_ROWS() FROM SYS_DUMMY;
```

下面的语句在表查询之后读取行数：

```sql
CREATE TABLE fr_demo (id INT);
INSERT INTO fr_demo VALUES (1);
INSERT INTO fr_demo VALUES (2);
SELECT id FROM fr_demo;
SELECT FOUND_ROWS() FROM SYS_DUMMY;
DROP TABLE fr_demo;
```

下面的语句用 `SQL_CALC_FOUND_ROWS` 在限制返回行数后仍取得未限制前的行数：

```sql
CREATE TABLE fr_lim (id INT);
INSERT INTO fr_lim VALUES (1);
INSERT INTO fr_lim VALUES (2);
INSERT INTO fr_lim VALUES (3);
SELECT SQL_CALC_FOUND_ROWS id FROM fr_lim LIMIT 1;
SELECT FOUND_ROWS() FROM SYS_DUMMY;
DROP TABLE fr_lim;
```

上面的查询返回 1 行，随后 `FOUND_ROWS()` 返回 `3`。

