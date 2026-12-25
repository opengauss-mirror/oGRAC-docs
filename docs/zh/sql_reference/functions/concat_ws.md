# CONCAT_WS

## 语法

```
CONCAT_WS(separator, expr [, expr ...])
```

## 用途

`CONCAT_WS` 用指定分隔符拼接多个表达式。参数为 `NULL` 时跳过该值，不写入分隔符。第一个参数是分隔符，后面是待拼接的值。

## 参数

- `separator`：分隔字符串。
- `expr`：待拼接的表达式。可以给出多个。

## 返回值

返回拼接后的字符串。`CONCAT_WS('-', 'a', NULL, 'b')` 返回 `a-b`。

## 空值

分隔符为 `NULL` 时返回 `NULL`。待拼接值为 `NULL` 时跳过该值。全部待拼接值都为 `NULL` 时返回 `NULL`。

## 示例

下面的语句用分隔符拼接字符串：

```sql
SELECT CONCAT_WS('-', 'a', 'b') FROM SYS_DUMMY;
SELECT CONCAT_WS('-', 'a', NULL, 'b') FROM SYS_DUMMY;
SELECT CONCAT_WS(',', 'A', 'B', 'C') FROM SYS_DUMMY;
SELECT CONCAT_WS(NULL, 'a', 'b') FROM SYS_DUMMY;
SELECT CONCAT_WS('-', NULL, NULL) FROM SYS_DUMMY;
```

下面的语句把表中的姓名和部门拼成一列：

```sql
CREATE TABLE cws_demo (id INT, name VARCHAR2(20), dept VARCHAR2(20));
INSERT INTO cws_demo VALUES (1, 'Ann', 'HR');
INSERT INTO cws_demo VALUES (2, 'Bob', NULL);
SELECT id, CONCAT_WS('-', name, dept) FROM cws_demo ORDER BY id;
DROP TABLE cws_demo;
```

