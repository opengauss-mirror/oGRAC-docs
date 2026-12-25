# VSIZE

## 语法

```
VSIZE(expr)
```

## 用途

`VSIZE` 返回表达式内部表示的字节数。它反映存储长度，不一定等于显示长度。

- `expr`：任意表达式。

返回字节数。`expr` 为 `NULL` 时返回 `NULL`。

## 参数

- `expr`：任意表达式。

## 返回值

返回字节数。

## 空值

`expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回表达式内部表示的字节数：

```sql
SELECT VSIZE(1) FROM SYS_DUMMY;
SELECT VSIZE(123) FROM SYS_DUMMY;
SELECT VSIZE('abc') FROM SYS_DUMMY;
SELECT VSIZE(NULL) FROM SYS_DUMMY;
```

下面的语句返回字符和数值的内部存储字节数：

```sql
CREATE TABLE vs_demo (id INT, name VARCHAR2(20), n NUMBER);
INSERT INTO vs_demo VALUES (1, 'ABC', 123);
INSERT INTO vs_demo VALUES (2, 'XYZ', 8);
SELECT id, VSIZE(name), VSIZE(n) FROM vs_demo ORDER BY id;
DROP TABLE vs_demo;
```

返回内部存储字节数。字符长度见 [LENGTH](length.md)，字节长度见 [LENGTHB](lengthb.md)。

下面的语句按内部存储字节数过滤：

```sql
CREATE TABLE vs_f (id INT, name VARCHAR2(20));
INSERT INTO vs_f VALUES (1, 'ABC');
INSERT INTO vs_f VALUES (2, 'XYZ');
SELECT id FROM vs_f WHERE VSIZE(name) = 3;
DROP TABLE vs_f;
```

