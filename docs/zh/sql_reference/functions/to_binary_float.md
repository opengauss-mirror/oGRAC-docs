# TO_BINARY_FLOAT

## 语法

```
TO_BINARY_FLOAT(expr [, fmt [, nlsparam]])
```

## 用途

`TO_BINARY_FLOAT` 将表达式转换为单精度二进制浮点数。

- `expr`：数值或可转换为数值的字符表达式。

- `fmt`：数值格式模型。可用 `9`、`.`、`D` 和 `G`。`D` 表示小数点，`G` 表示分组分隔符。详见 [格式模型](../basic_elements/format_models.md)。

- `nlsparam`：数值字符参数。写出 `nlsparam` 时必须同时写出 `fmt`。可用 `NLS_NUMERIC_CHARACTERS='dg'`，其中 `d` 是小数点字符，`g` 是分组分隔符，两个字符不能相同。例如 `NLS_NUMERIC_CHARACTERS='.,'` 或 `NLS_NUMERIC_CHARACTERS=',.'`。

双精度转换见 [TO_BINARY_DOUBLE](to_binary_double.md)。

## 参数

- `expr`：数值或可转换为数值的字符表达式。

- `fmt`：数值格式模型。可用 `9`、`.`、`D` 和 `G`。

- `nlsparam`：数值字符参数。可用 `NLS_NUMERIC_CHARACTERS='dg'`。

## 返回值

返回单精度浮点数。

## 空值

`expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句转换为单精度浮点数：

```sql
SELECT TO_BINARY_FLOAT('1.25') FROM SYS_DUMMY;
SELECT TO_BINARY_FLOAT(NULL) FROM SYS_DUMMY;
SELECT TO_BINARY_FLOAT(1.25) FROM SYS_DUMMY;
SELECT TO_BINARY_FLOAT('1.25', '9D99') FROM SYS_DUMMY;
SELECT TO_BINARY_FLOAT('1,234.5', '9G999D9') FROM SYS_DUMMY;
SELECT TO_BINARY_FLOAT('1,234.5', '9G999D9', 'NLS_NUMERIC_CHARACTERS=''.,''') FROM SYS_DUMMY;
SELECT TO_BINARY_FLOAT('1.234,5', '9G999D9', 'NLS_NUMERIC_CHARACTERS='',.''') FROM SYS_DUMMY;
```

下面的语句把表中的字符数值转换成单精度浮点数：

```sql
CREATE TABLE tbf_demo (id INT, n VARCHAR2(20));
INSERT INTO tbf_demo VALUES (1, '1.25');
INSERT INTO tbf_demo VALUES (2, 'NaN');
SELECT id, TO_BINARY_FLOAT(n) FROM tbf_demo ORDER BY id;
DROP TABLE tbf_demo;
```

可以转换普通数值文本，也可以转换 `Inf`、`-Inf` 和 `NaN`。双精度转换见 [TO_BINARY_DOUBLE](to_binary_double.md)。

下面的语句把 NaN 转换结果替换成默认值：

```sql
CREATE TABLE tbf_f (id INT, n VARCHAR2(20));
INSERT INTO tbf_f VALUES (1, '1.25');
INSERT INTO tbf_f VALUES (2, 'NaN');
SELECT id, NANVL(TO_BINARY_FLOAT(n), 0) FROM tbf_f ORDER BY id;
DROP TABLE tbf_f;
```
