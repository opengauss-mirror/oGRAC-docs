# 位操作符

位操作符对整数的二进制位做与、或、异或和移位运算。操作数必须是数值类型，或能隐式转换为数值类型。

| 操作符 | 用途 | 示例 |
| --- | --- | --- |
| `&` | 按位与 | `SELECT 5 & 3 FROM SYS_DUMMY;` |
| `\|` | 按位或 | `SELECT 5 \| 3 FROM SYS_DUMMY;` |
| `^` | 按位异或 | `SELECT 5 ^ 3 FROM SYS_DUMMY;` |
| `<<` | 左移 | `SELECT 1 << 3 FROM SYS_DUMMY;` |
| `>>` | 右移 | `SELECT 16 >> 2 FROM SYS_DUMMY;` |

对应函数见 [BITAND](../functions/bitand.md)、[BITOR](../functions/bitor.md) 和 [BITXOR](../functions/bitxor.md)。

## 运算规则

- `5 & 3` 返回 `1`。两个对应位都为 1 时，结果位为 1。
- `5 | 3` 返回 `7`。两个对应位只要有一个为 1，结果位为 1。
- `5 ^ 3` 返回 `6`。两个对应位不同时，结果位为 1。
- `1 << 3` 返回 `8`。左移把二进制位向左移动指定位数。
- `16 >> 2` 返回 `4`。右移把二进制位向右移动指定位数。

操作数可以是整数、能转换成整数的小数，或能转换成数值的字符串。`5.5 & 3` 返回 `2`。`'5' & '3'` 返回 `1`。

```sql
SELECT 5 & 3, 5 | 3, 5 ^ 3 FROM SYS_DUMMY;
SELECT 1 << 3, 16 >> 2 FROM SYS_DUMMY;
SELECT 5.5 & 3 FROM SYS_DUMMY;
SELECT '5' & '3' FROM SYS_DUMMY;
```

## 空值

任一操作数为 `NULL` 时，结果为 `NULL`。

```sql
SELECT 5 & NULL FROM SYS_DUMMY;
SELECT 1 << NULL FROM SYS_DUMMY;
```

## 计算顺序

位操作符低于加减。`1 + 2 & 3` 先计算 `1 + 2`，再与 `3` 做按位与，结果为 `3`。`1 | 2 + 3` 先计算 `2 + 3`，再与 `1` 做按位或，结果为 `5`。`1 + 1 << 3` 先计算 `1 + 1`，再左移 3 位，结果为 `16`。

按位与高于按位异或，按位异或高于按位或。需要改变顺序时使用括号。完整优先级见 [关于 SQL 操作符](about_sql_operators.md#操作符优先级)。

```sql
SELECT 1 + 2 & 3 FROM SYS_DUMMY;
SELECT 1 | 2 + 3 FROM SYS_DUMMY;
SELECT 1 + 1 << 3 FROM SYS_DUMMY;
SELECT (1 + 2) ^ 3 FROM SYS_DUMMY;
```

## 在过滤中使用位操作符

```sql
CREATE TABLE bit_f (id INT, flags INT);
INSERT INTO bit_f VALUES (1, 5);
INSERT INTO bit_f VALUES (2, 2);
SELECT id FROM bit_f WHERE flags & 1 = 1;
DROP TABLE bit_f;
```

## 使用限制

- 操作数必须是数值，或能隐式转换为数值。
- 任一操作数为 `NULL` 时，结果为 `NULL`。
- 位操作符低于加减，高于比较条件。
