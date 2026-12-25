# TO_BINARY_DOUBLE

## 语法

```
TO_BINARY_DOUBLE(expr [, fmt [, nlsparam]])
```

## 用途

`TO_BINARY_DOUBLE` 将表达式转换为双精度二进制浮点数。

- `expr`：数值或可转换为数值的字符表达式。

- `fmt`：数值格式模型。可用 `9`、`.`、`D` 和 `G`。`D` 表示小数点，`G` 表示分组分隔符。详见 [格式模型](../basic_elements/format_models.md)。

- `nlsparam`：数值字符参数。写出 `nlsparam` 时必须同时写出 `fmt`。可用 `NLS_NUMERIC_CHARACTERS='dg'`，其中 `d` 是小数点字符，`g` 是分组分隔符，两个字符不能相同。例如 `NLS_NUMERIC_CHARACTERS='.,'` 或 `NLS_NUMERIC_CHARACTERS=',.'`。

单精度转换见 [TO_BINARY_FLOAT](to_binary_float.md)。精确数值转换见 [TO_NUMBER](to_number.md)。

## 参数

- `expr`：数值或可转换为数值的字符表达式。

- `fmt`：数值格式模型。可用 `9`、`.`、`D` 和 `G`。

- `nlsparam`：数值字符参数。可用 `NLS_NUMERIC_CHARACTERS='dg'`。

## 返回值

返回双精度浮点数。

## 空值

`expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句转换为双精度浮点数：

```sql
SELECT TO_BINARY_DOUBLE('1.25') FROM SYS_DUMMY;
SELECT TO_BINARY_DOUBLE(1.25) FROM SYS_DUMMY;
SELECT TO_BINARY_DOUBLE(NULL) FROM SYS_DUMMY;
SELECT TO_BINARY_DOUBLE('1.25', '9D99') FROM SYS_DUMMY;
SELECT TO_BINARY_DOUBLE('1,234.5', '9G999D9') FROM SYS_DUMMY;
SELECT TO_BINARY_DOUBLE('1,234.5', '9G999D9', 'NLS_NUMERIC_CHARACTERS=''.,''') FROM SYS_DUMMY;
SELECT TO_BINARY_DOUBLE('1.234,5', '9G999D9', 'NLS_NUMERIC_CHARACTERS='',.''') FROM SYS_DUMMY;
```

下面的语句把表中的字符数值转换成双精度浮点数：

```sql
CREATE TABLE tbd_demo (id INT, n VARCHAR2(20));
INSERT INTO tbd_demo VALUES (1, '1.25');
INSERT INTO tbd_demo VALUES (2, 'Inf');
SELECT id, TO_BINARY_DOUBLE(n) FROM tbd_demo ORDER BY id;
DROP TABLE tbd_demo;
```

可以转换普通数值文本，也可以转换 `Inf`、`-Inf` 和 `NaN`。单精度转换见 [TO_BINARY_FLOAT](to_binary_float.md)。

下面的语句把 NaN 转换结果替换成默认值：

```sql
CREATE TABLE tbd_f (id INT, n VARCHAR2(20));
INSERT INTO tbd_f VALUES (1, '1.25');
INSERT INTO tbd_f VALUES (2, 'NaN');
SELECT id, NANVL(TO_BINARY_DOUBLE(n), 0) FROM tbd_f ORDER BY id;
DROP TABLE tbd_f;
```
