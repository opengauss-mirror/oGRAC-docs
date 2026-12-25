# NULL

如果一行中的某一列没有值，该列就是空值，或称为包含 `NULL`。未受 `NOT NULL` 或 `PRIMARY KEY` 约束的列都可以为空。实际值未知，或某个值没有意义时，使用 `NULL`。

长度为 0 的字符串按 `NULL` 处理。`DV_USER_PARAMETERS` 中的 `EMPTY_STRING_AS_NULL` 为 `TRUE` 时，空串按 `NULL` 处理。不要用 `NULL` 表示数值 0，二者并不等价。

```sql
SELECT NAME, VALUE FROM DV_USER_PARAMETERS WHERE NAME = 'EMPTY_STRING_AS_NULL';
```

```sql
SELECT 1 FROM SYS_DUMMY WHERE '' IS NULL;
SELECT LENGTH('') FROM SYS_DUMMY;
```

`LENGTH('')` 返回空，因为空字符串按 `NULL` 处理。

## 算术运算中的 NULL

任何包含 `NULL` 的算术表达式结果都是 `NULL`。`NULL` 加 10 的结果仍是 `NULL`。除连接操作符外，其他操作符遇到 `NULL` 操作数时通常返回 `NULL`。

连接操作符对 `NULL` 的处理不同：`'A' || NULL` 的结果是 `'A'`。两个 `NULL` 连接的结果仍是 `NULL`。

```sql
SELECT 'A' || NULL FROM SYS_DUMMY;
SELECT NULL || NULL FROM SYS_DUMMY;
```

## 函数中的 NULL

除特别说明外，单行函数的参数为 `NULL` 时返回 `NULL`。聚合函数通常忽略 `NULL`，`COUNT(*)` 除外。`COUNT(column)` 不统计该列为空的行。

可用下列函数处理空值：

- [NVL](../functions/nvl.md)
- [NVL2](../functions/nvl2.md)
- [COALESCE](../functions/coalesce.md)
- [NULLIF](../functions/nullif.md)
- [LNNVL](../functions/lnnvl.md)

## 比较条件中的 NULL

判断空值只能使用 `IS NULL` 和 `IS NOT NULL`。其他比较条件遇到 `NULL` 时，结果为未知。`NULL` 既不等于任何值，也不等于另一个 `NULL`。

```sql
SELECT 1 FROM SYS_DUMMY WHERE NULL = NULL;
SELECT 1 FROM SYS_DUMMY WHERE NULL IS NULL;
```

第一条查询返回 0 行。第二条查询返回 1 行。

`DECODE` 在比较时把两个 `NULL` 视为相等。详见 [DECODE](../functions/decode.md)。

## 条件中的 NULL

结果为未知的条件在 `WHERE` 中的效果接近假：不返回对应行。未知与假的差别在于，对未知再做逻辑运算，结果仍可能是未知。`NOT FALSE` 为真，`NOT UNKNOWN` 仍为未知。

| 条件 | A 的值 | 结果 |
| --- | --- | --- |
| `a IS NULL` | `10` | 假 |
| `a IS NOT NULL` | `10` | 真 |
| `a IS NULL` | `NULL` | 真 |
| `a IS NOT NULL` | `NULL` | 假 |
| `a = NULL` | `10` | 未知 |
| `a != NULL` | `10` | 未知 |
| `a = NULL` | `NULL` | 未知 |
| `a != NULL` | `NULL` | 未知 |
| `a = 10` | `NULL` | 未知 |
| `a != 10` | `NULL` | 未知 |

逻辑条件的真值表见 [逻辑条件](../conditions/logical_conditions.md)。

## 限制

`IS NULL` 应写在条件中，不要写在选择列表里作为裸判断表达式。需要显示判断结果时，使用 `CASE`。

## 示例

```sql
CREATE TABLE null_demo (a INT, b INT);
INSERT INTO null_demo VALUES (10, NULL);
INSERT INTO null_demo VALUES (20, 5);
SELECT a FROM null_demo WHERE b IS NULL;
SELECT a, NVL(b, 0) FROM null_demo;
SELECT COUNT(*), COUNT(b) FROM null_demo;
DROP TABLE null_demo;
```

## 在连接和聚合中处理空值

连接操作符把 `NULL` 按空串处理。聚合函数通常忽略 `NULL`。需要把空值替换成具体值时，使用 `NVL`。

```sql
CREATE TABLE null_q (id INT, name VARCHAR2(20), comm NUMBER);
INSERT INTO null_q VALUES (1, 'A', NULL);
INSERT INTO null_q VALUES (2, NULL, 10);
SELECT id, name || 'X', NVL(comm, 0) FROM null_q ORDER BY id;
SELECT COUNT(*), COUNT(name), COUNT(comm) FROM null_q;
DROP TABLE null_q;
```
