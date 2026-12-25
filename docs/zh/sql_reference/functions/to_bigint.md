# TO_BIGINT

## 语法

```
TO_BIGINT(expr)
```

## 用途

`TO_BIGINT` 把表达式转换成 `BIGINT`。输入必须能转换成合法整数。

## 参数

- `expr`：源表达式。

## 返回值

返回 `BIGINT` 值。`TO_BIGINT('12')` 返回 12。

## 空值

`expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把表达式转成 `BIGINT`：

```sql
SELECT TO_BIGINT(1) FROM SYS_DUMMY;
SELECT TO_BIGINT('12') FROM SYS_DUMMY;
SELECT TO_BIGINT(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的文本转成 `BIGINT`：

```sql
CREATE TABLE tbi_demo (id INT, v VARCHAR2(10));
INSERT INTO tbi_demo VALUES (1, '10');
INSERT INTO tbi_demo VALUES (2, '20');
SELECT id, TO_BIGINT(v) FROM tbi_demo ORDER BY id;
DROP TABLE tbi_demo;
```

