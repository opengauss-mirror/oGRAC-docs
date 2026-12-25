# 字面量

字面量和常量指 SQL 中直接写出的固定值。`'JACK'`、`'BLUE ISLAND'` 和 `'101'` 是字符字面量，`5001` 是数值字面量。字符字面量用单引号括起，以便与对象名区分。

本章描述：

- 文本字面量
- 数值字面量
- 十六进制字面量
- 日期时间字面量
- 间隔字面量
- 布尔字面量

## 文本字面量

文本字面量用单引号括起。字面量内部的单引号写成两个单引号。

```
'text'
```

```sql
SELECT 'Hello' FROM SYS_DUMMY;
SELECT 'Jackie''s raincoat' FROM SYS_DUMMY;
SELECT '09-MAR-98' FROM SYS_DUMMY;
```

文本字面量同时具有 `CHAR` 和 `VARCHAR2` 的部分性质：

- 在表达式和条件中，文本字面量按填充比较语义处理。因此 `'A' = 'A   '` 成立。
- 文本字面量的最大长度受字符列上限约束。当前字符列最大长度为 8000。

需要包含单引号时，使用两个单引号。

## 数值字面量

数值字面量用于指定整数、小数和科学计数法数值。

### 整数

整数由可选符号和一位或多位数字组成。

```sql
SELECT 7, +255, -1 FROM SYS_DUMMY;
```

### NUMBER 字面量

```
[ + | - ] digit [digit]... [ . digit [digit]... ] [ e [ + | - ] digit [digit]... ]
```

- 省略符号时默认为正数。
- `e` 或 `E` 表示科学计数法。
- 数值字面量的小数点始终是句点 `.`，不受会话数值格式影响。
- `NUMBER` 最多保存 38 位有效数字。

```sql
SELECT 25, +6.34, 0.5, 25e-03, -1 FROM SYS_DUMMY;
```

如果在需要数值的位置写入文本字面量，数据库会按会话数值格式做隐式转换。脚本中应优先使用数值字面量，避免依赖会话设置。

需要二进制浮点值时，使用 `CAST`、`TO_BINARY_FLOAT` 或 `TO_BINARY_DOUBLE`。

### 浮点特殊常量

下列常量可用于表示无法写成普通数值字面量的值：

| 常量 | 含义 |
| --- | --- |
| `BINARY_FLOAT_NAN` | 单精度非数值 |
| `BINARY_FLOAT_INFINITY` | 单精度正无穷 |
| `BINARY_DOUBLE_NAN` | 双精度非数值 |
| `BINARY_DOUBLE_INFINITY` | 双精度正无穷 |

```sql
SELECT BINARY_FLOAT_NAN, BINARY_DOUBLE_INFINITY FROM SYS_DUMMY;
SELECT BINARY_FLOAT_INFINITY, BINARY_DOUBLE_NAN FROM SYS_DUMMY;
```

## 十六进制字面量

十六进制字面量直接写出二进制值，结果类型为 `RAW`。可以写成 `X'hex'`，也可以写成 `0xhex`。

```
X'hexdigit [hexdigit]...'
0xhexdigit [hexdigit]...
```

- `X'...'` 中的 `X` 必须大写。引号内必须是偶数个十六进制数字。
- `0x` 中的 `x` 必须小写。数字个数可以是奇数；奇数时在左侧补一个 `0`。
- 十六进制数字可以是 `0` 到 `9`、`A` 到 `F` 或 `a` 到 `f`。
- 空字面量 `X''` 表示长度为 0 的二进制值。

十六进制字面量可以写入 `RAW`、`BINARY` 和 `VARBINARY` 列，也可以与这些类型比较。需要把普通十六进制字符串转换成 `RAW` 时，使用 [HEXTORAW](../functions/hextoraw.md)。

```sql
SELECT X'4142', 0x4142 FROM SYS_DUMMY;
SELECT RAWTOHEX(X'4142'), LENGTH(X'4142') FROM SYS_DUMMY;
SELECT RAWTOHEX(0xA), RAWTOHEX(0x414) FROM SYS_DUMMY;
SELECT X'41' || X'42' FROM SYS_DUMMY;
```

```sql
CREATE TABLE hx_demo (b RAW(4), c BINARY(2), d VARBINARY(4));
INSERT INTO hx_demo VALUES (X'4142', X'4142', 0x4142);
SELECT RAWTOHEX(b), RAWTOHEX(c), RAWTOHEX(d) FROM hx_demo;
DROP TABLE hx_demo;
```

## 日期时间字面量

日期时间字面量包括 `DATE` 和 `TIMESTAMP`。`TIMESTAMP WITH TIME ZONE` 和 `TIMESTAMP WITH LOCAL TIME ZONE` 用字符串、`FROM_TZ` 或 `CAST` 写入。

### DATE 字面量

ANSI 日期字面量格式固定为 `YYYY-MM-DD`，不含时间部分。写入后时间部分为 `00:00:00`。

```sql
SELECT DATE '2020-03-08' FROM SYS_DUMMY;
```

也可以使用符合会话默认格式的字符串，或使用 `TO_DATE`：

```sql
SELECT TO_DATE('2020-03-08 12:30:00', 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

只给出日期、不给出时间时，默认时间为零点。只给出年份时，默认日期为当前月的 1 日。详见 [日期时间和间隔数据类型](data_types.md#日期时间和间隔数据类型)。

`DATE` 列始终包含时间。按日查询时，如果列中可能保存非零点时间，应使用范围条件或 `TRUNC`。

### TIMESTAMP 字面量

```sql
SELECT TIMESTAMP '2020-03-08 12:30:00.123456' FROM SYS_DUMMY;
```

小数秒最多 6 位。

### TIMESTAMP WITH TIME ZONE

带时区的值可以用字符串写入对应列：

```sql
CREATE TABLE tstz_demo (c1 TIMESTAMP WITH TIME ZONE);
INSERT INTO tstz_demo VALUES ('2020-03-08 12:30:00.123456 +08:00');
SELECT c1 FROM tstz_demo;
DROP TABLE tstz_demo;
```

带时区的时间戳用字符串写入对应列，或先写入不带时区的时间戳再用 [FROM_TZ](../functions/from_tz.md) 组合时区。`TIMESTAMP` 字面量本身只接受不带时区偏移的时间戳文本。

### TIMESTAMP WITH LOCAL TIME ZONE

该类型没有单独字面量。可用 `DATE`、`TIMESTAMP`、字符串或 `SYSTIMESTAMP` 写入。读取时按会话时区显示。

## 间隔字面量

间隔字面量表示一段时间，包括 `YEAR TO MONTH` 和 `DAY TO SECOND`。

### INTERVAL YEAR TO MONTH

```
INTERVAL 'year [-month]' YEAR[(precision)] [TO MONTH]
```

- 前导字段精度默认 2，最大 4。
- 指定了 `TO MONTH` 时，月字段取值 0 到 11。
- 尾随字段必须比前导字段更小。

```sql
SELECT INTERVAL '1-2' YEAR TO MONTH FROM SYS_DUMMY;
SELECT INTERVAL '123-2' YEAR(3) TO MONTH FROM SYS_DUMMY;
SELECT INTERVAL '4' YEAR FROM SYS_DUMMY;
SELECT INTERVAL '50' MONTH FROM SYS_DUMMY;
```

`INTERVAL '4' YEAR` 等价于 4 年 0 个月。`INTERVAL '50' MONTH` 规范化为 4 年 2 个月。默认年精度为 2 时，`INTERVAL '123' YEAR` 会因位数超过默认精度而失败，应写成 `INTERVAL '123' YEAR(3)`。

两个年月间隔可以相加减。

### INTERVAL DAY TO SECOND

```
INTERVAL 'day [hour:minute:second[.frac]]' DAY[(precision)] [TO SECOND[(frac_precision)]]
```

- 日精度默认 2，最大 7。
- 小数秒精度默认 6，最大 6。
- 尾随字段必须比前导字段更小。

```sql
SELECT INTERVAL '1 02:03:04' DAY TO SECOND FROM SYS_DUMMY;
SELECT INTERVAL '4 5:12:10.222' DAY TO SECOND(3) FROM SYS_DUMMY;
SELECT INTERVAL '4' DAY FROM SYS_DUMMY;
SELECT INTERVAL '10' HOUR FROM SYS_DUMMY;
```

尾随字段的合法范围：

- `HOUR`：0 到 23
- `MINUTE`：0 到 59
- `SECOND`：0 到 59，可带小数秒

两个日时间隔可以相加减。

## 布尔字面量

布尔字面量写成 `TRUE` 或 `FALSE`。它们可以出现在选择列表、`WHERE` 条件，以及布尔列的写入值中。

```sql
SELECT TRUE, FALSE FROM SYS_DUMMY;
SELECT CAST(TRUE AS INT), CAST(FALSE AS INT) FROM SYS_DUMMY;
SELECT 1 FROM SYS_DUMMY WHERE TRUE;
```

`TRUE` 转换成整数时为 `1`，`FALSE` 转换成整数时为 `0`。布尔类型说明见 [布尔数据类型](data_types.md#布尔数据类型)。
