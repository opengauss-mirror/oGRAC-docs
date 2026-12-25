# GROUP_CONCAT

## 语法

```
GROUP_CONCAT([DISTINCT | ALL] expr [, expr ...] [ORDER BY order_by_clause] [SEPARATOR sep_char])
```

## 用途

`GROUP_CONCAT` 把一组值拼接成一个字符串。可以指定排序和分隔符。它与 [LISTAGG](listagg.md) 一样用于把多行收成一个字符串。

## 参数

- `DISTINCT`：先去掉重复值再拼接。
- `ALL`：保留重复值。省略 `DISTINCT` 和 `ALL` 时按 `ALL` 处理。
- `expr`：要拼接的表达式。可以给出多个。
- `ORDER BY`：决定拼接顺序。
- `SEPARATOR`：分隔各值的字符串。

## 返回值

返回拼接后的字符串。

## 空值

忽略 `NULL`。没有非空输入时返回 `NULL`。

## 示例

下面的语句把查询结果拼接成字符串：

```sql
SELECT GROUP_CONCAT(dummy) FROM SYS_DUMMY;
SELECT GROUP_CONCAT(ALL dummy) FROM SYS_DUMMY;
SELECT GROUP_CONCAT(dummy SEPARATOR ',') FROM SYS_DUMMY;
SELECT GROUP_CONCAT(dummy ORDER BY dummy) FROM SYS_DUMMY;
```

下面的语句按部门拼接姓名：

```sql
CREATE TABLE gc_demo (id INT, name VARCHAR2(20), dept INT);
INSERT INTO gc_demo VALUES (1, 'Ann', 10);
INSERT INTO gc_demo VALUES (2, 'Bob', 10);
INSERT INTO gc_demo VALUES (3, 'Cat', 20);
SELECT dept, GROUP_CONCAT(name ORDER BY name SEPARATOR ',') FROM gc_demo GROUP BY dept ORDER BY dept;
DROP TABLE gc_demo;
```

下面的语句用 `DISTINCT` 去掉重复姓名后再拼接：

```sql
CREATE TABLE gc_dist (id INT, name VARCHAR2(10));
INSERT INTO gc_dist VALUES (1, 'A');
INSERT INTO gc_dist VALUES (2, 'A');
INSERT INTO gc_dist VALUES (3, 'B');
SELECT GROUP_CONCAT(name) FROM gc_dist;
SELECT GROUP_CONCAT(DISTINCT name ORDER BY name SEPARATOR ';') FROM gc_dist;
DROP TABLE gc_dist;
```

