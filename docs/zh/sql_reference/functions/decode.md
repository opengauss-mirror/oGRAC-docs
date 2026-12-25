# DECODE

## 语法

```
DECODE(expr, search, result [, search, result]... [, default])
```

## 用途

`DECODE` 把表达式与各个搜索值逐一比较。表达式等于某个搜索值时，返回对应结果。全部不匹配时，返回默认值。省略默认值时，返回 `NULL`。

- `expr`：待比较的表达式。

- `search`：搜索值。

- `result`：匹配时返回的值。

- `default`：全部不匹配时的返回值。

参数可以是数值类型或字符类型。

字符比较使用非填充语义。数值比较前，先按数值优先级转换参数。

`DECODE` 把两个 `NULL` 视为相等。如果 `expr` 为 `NULL`，则返回第一个同样为 `NULL` 的搜索值对应的结果。

数据库只在需要比较时才计算对应的搜索值。前面的搜索值已经匹配后，不再计算后续搜索值。

返回值转换为第一个 `result` 的类型。如果第一个 `result` 是 `CHAR` 或 `NULL`，返回类型为 `VARCHAR2`。

## 参数

- `expr`：待比较的表达式。

- `search`：搜索值。

- `result`：匹配时返回的值。

- `default`：全部不匹配时的返回值。

## 返回值

表达式等于某个搜索值时，返回对应结果。全部不匹配时，返回默认值。返回值转换为第一个 `result` 的类型。

## 空值

`DECODE` 把两个 `NULL` 视为相等。如果 `expr` 为 `NULL`，则返回第一个同样为 `NULL` 的搜索值对应的结果。全部不匹配且省略默认值时，返回 `NULL`。

## 限制

`DECODE` 的参数总数，包括 `expr`、搜索值、结果和默认值，最多 255 个。

## 示例

下面的语句按匹配结果返回对应值：

```sql
SELECT DECODE(1, 1, 'Y', 'N') FROM SYS_DUMMY;
SELECT DECODE(3, 1, 'A', 2, 'B', 3, 'C', 'OTHER') FROM SYS_DUMMY;
SELECT DECODE(NULL, NULL, 'Y', 'N') FROM SYS_DUMMY;

CREATE TABLE decode_demo (id INT, dept_id INT);
INSERT INTO decode_demo VALUES (1, 10);
INSERT INTO decode_demo VALUES (2, 20);
INSERT INTO decode_demo VALUES (3, 30);
SELECT id, DECODE(dept_id, 10, 'ACCOUNTING', 20, 'RESEARCH', 'OTHER') AS dname
FROM decode_demo
ORDER BY id;
DROP TABLE decode_demo;
```

下面的语句演示按列值返回不同结果：

```sql
CREATE TABLE dec_t4 (id INT, status VARCHAR2(10));
INSERT INTO dec_t4 VALUES (1, 'A');
INSERT INTO dec_t4 VALUES (2, 'B');
SELECT id, DECODE(status, 'A', '有效', '其他') FROM dec_t4 ORDER BY id;
DROP TABLE dec_t4;
```

下面的语句演示没有匹配值时返回默认值：

```sql
SELECT DECODE(2, 1, 'A', 2, 'B', 'OTHER') FROM SYS_DUMMY;
SELECT DECODE(3, 1, 'A', 2, 'B', 'OTHER') FROM SYS_DUMMY;
```
