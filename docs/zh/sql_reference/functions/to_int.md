# TO_INT

## 语法

```
TO_INT(expr)
```

## 用途

`TO_INT` 把表达式转换成整数。输入必须能转换成合法整数。

## 参数

- `expr`：源表达式。

## 返回值

返回整数。`TO_INT('12')` 返回 12。

## 空值

`expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把表达式转成整数：

```sql
SELECT TO_INT(1) FROM SYS_DUMMY;
SELECT TO_INT('12') FROM SYS_DUMMY;
SELECT TO_INT(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的文本转成整数：

```sql
CREATE TABLE tint_demo (id INT, v VARCHAR2(10));
INSERT INTO tint_demo VALUES (1, '10');
INSERT INTO tint_demo VALUES (2, '20');
SELECT id, TO_INT(v) FROM tint_demo ORDER BY id;
DROP TABLE tint_demo;
```

