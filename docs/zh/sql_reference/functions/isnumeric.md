# ISNUMERIC

## 语法

```
ISNUMERIC(expr)
```

## 用途

`ISNUMERIC` 判断表达式能否转换成数值。能转换时返回 1，否则返回 0。

## 参数

- `expr`：待检查的表达式。

## 返回值

返回 1 或 0。`ISNUMERIC('12')` 返回 1。`ISNUMERIC('a')` 返回 0。

## 空值

`expr` 为 `NULL` 时返回 0。

## 示例

下面的语句判断表达式是否为数值：

```sql
SELECT ISNUMERIC('12') FROM SYS_DUMMY;
SELECT ISNUMERIC('a') FROM SYS_DUMMY;
SELECT ISNUMERIC(NULL) FROM SYS_DUMMY;
```

下面的语句筛出表中可以转换成数值的文本：

```sql
CREATE TABLE isn_demo (id INT, v VARCHAR2(10));
INSERT INTO isn_demo VALUES (1, '12');
INSERT INTO isn_demo VALUES (2, 'ab');
SELECT id FROM isn_demo WHERE ISNUMERIC(v) = 1;
DROP TABLE isn_demo;
```

