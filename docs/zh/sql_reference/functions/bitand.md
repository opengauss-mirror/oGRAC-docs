# BITAND

## 语法

```
BITAND(n1, n2)
```

## 用途

`BITAND` 对两个整数做按位与运算。

- `n1`、`n2`：整数表达式。

返回按位与的整数结果。两个对应位都为 1 时，结果位为 1，否则为 0。

## 参数

- `n1`、`n2`：整数表达式。

## 返回值

返回按位与的整数结果。`BITAND(6, 3)` 返回 2，因为 6 的二进制是 `110`，3 的二进制是 `011`。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回按位与结果：

```sql
SELECT BITAND(6, 3) FROM SYS_DUMMY;
SELECT BITAND(7, 3) FROM SYS_DUMMY;
SELECT BITAND(6, NULL) FROM SYS_DUMMY;
```

下面的语句对表中的两个整数做按位与：

```sql
CREATE TABLE bitand_demo (id INT, a INT, b INT);
INSERT INTO bitand_demo VALUES (1, 6, 3);
INSERT INTO bitand_demo VALUES (2, 5, 1);
INSERT INTO bitand_demo VALUES (3, 7, 0);
SELECT id, BITAND(a, b) FROM bitand_demo ORDER BY id;
SELECT id FROM bitand_demo WHERE BITAND(a, b) > 0;
DROP TABLE bitand_demo;
```

结果只保留两个操作数对应位都为 1 的位。任一参数为 `NULL` 时返回 `NULL`。

下面的语句按按位与结果过滤：

```sql
CREATE TABLE bit_f (id INT, a INT, b INT);
INSERT INTO bit_f VALUES (1, 6, 3);
INSERT INTO bit_f VALUES (2, 5, 1);
SELECT id FROM bit_f WHERE BITAND(a, b) = 2;
DROP TABLE bit_f;
```

