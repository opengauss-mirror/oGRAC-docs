# TO_CHAR (number)

## 语法

```
TO_CHAR(n [, fmt])
```

## 用途

`TO_CHAR` 把数值转换为字符串。指定格式模型时，按该格式输出；省略格式模型时，按默认形式输出。

- `n`：数值表达式。

- `fmt`：数值格式模型。可用 `9`、`0`、`.` 和 `FM`。详见 [格式模型](../basic_elements/format_models.md)。

返回字符串。`n` 为 `NULL` 时返回 `NULL`。

使用格式 `'9999.99'` 时，正数前保留一个空格位置，并按格式补齐小数位。使用 `FM` 时去掉这些填充。

## 参数

- `n`：数值表达式。

- `fmt`：数值格式模型。可用 `9`、`0`、`.` 和 `FM`。详见 [格式模型](../basic_elements/format_models.md)。

## 返回值

返回字符串。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把数值转换为字符串：

```sql
SELECT TO_CHAR(123) FROM SYS_DUMMY;
SELECT TO_CHAR(1234.5) FROM SYS_DUMMY;
SELECT TO_CHAR(1234.5, '9999.99') FROM SYS_DUMMY;
SELECT TO_CHAR(1234.5, 'FM9999.99') FROM SYS_DUMMY;
SELECT TO_CHAR(NULL, '9999.99') FROM SYS_DUMMY;

CREATE TABLE tcn_demo (id INT, sal NUMBER);
INSERT INTO tcn_demo VALUES (1, 1234.5);
INSERT INTO tcn_demo VALUES (2, 80);
SELECT id, TO_CHAR(sal, 'FM9999.99') FROM tcn_demo ORDER BY id;
DROP TABLE tcn_demo;
```

指定格式模型时，按该格式输出。省略格式模型时，按默认形式输出。

下面的语句输出负数，并按格式化结果过滤：

```sql
SELECT TO_CHAR(-1234.5, '9999.99') FROM SYS_DUMMY;
SELECT TO_CHAR(80, '09999.00') FROM SYS_DUMMY;

CREATE TABLE tcn_f (id INT, sal NUMBER);
INSERT INTO tcn_f VALUES (1, 1234.5);
INSERT INTO tcn_f VALUES (2, 80);
SELECT id FROM tcn_f WHERE TO_CHAR(sal, 'FM9999.99') = '80.';
DROP TABLE tcn_f;
```

下面的语句演示按格式化结果过滤：

```sql
CREATE TABLE tcn_f6 (id INT, salary NUMBER);
INSERT INTO tcn_f6 VALUES (1, 1234.5);
SELECT id FROM tcn_f6 WHERE TO_CHAR(salary, 'FM9999.99') = '1234.5';
DROP TABLE tcn_f6;
```

下面的语句演示用前导零补足位数：

```sql
SELECT TO_CHAR(12, '0009') FROM SYS_DUMMY;
SELECT TO_CHAR(12, '9999') FROM SYS_DUMMY;
```

## 溢出、舍入和填充

格式中的数字位不够容纳数值时，返回与格式宽度对应的 `#` 字符串。小数位不够时，按指定小数位四舍五入。

```sql
SELECT TO_CHAR(12345, '9999') FROM SYS_DUMMY;
SELECT TO_CHAR(12.36, '99.9') FROM SYS_DUMMY;
SELECT TO_CHAR(0.5, '0.99') FROM SYS_DUMMY;
SELECT TO_CHAR(12, '9999') FROM SYS_DUMMY;
```

`TO_CHAR(12345, '9999')` 返回 `#####`。`TO_CHAR(12.36, '99.9')` 返回 `12.4`。`TO_CHAR(12, '9999')` 在正数前保留一个空格位置。
