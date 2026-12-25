# 格式模型

格式模型是描述日期时间或数值文本格式的字符字面量。格式模型不改变数据库中的内部值。把字符串转换成日期或数值时，格式模型决定如何解释该字符串。把日期或数值转换成字符串时，格式模型决定输出形式。

```sql
SELECT TO_CHAR(SYSDATE, 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_DATE('2020-03-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_CHAR(1234.5, '9999.99') FROM SYS_DUMMY;
```

默认日期时间格式由会话参数决定。默认值如下：

| 参数 | 默认值 |
| --- | --- |
| `NLS_DATE_FORMAT` | `YYYY-MM-DD HH24:MI:SS` |
| `NLS_TIMESTAMP_FORMAT` | `YYYY-MM-DD HH24:MI:SS.FF` |
| `NLS_TIMESTAMP_TZ_FORMAT` | `YYYY-MM-DD HH24:MI:SS.FF TZH:TZM` |
| `NLS_TIMESTAMP_TZ_FORMAT2` | `YYYY-MM-DD HH24:MI:SS TZH:TZM` |
| `NLS_TIME_FORMAT` | `HH:MI:SS.FF AM` |
| `NLS_TIME_TZ_FORMAT` | `HH:MI:SS.FF AM TZR` |

可用 `ALTER SESSION` 修改当前会话的默认格式。详见 [ALTER SESSION](../statements/alter_session.md)。当前会话格式可以从 `NLS_SESSION_PARAMETERS` 读取。

```sql
SELECT PARAMETER, VALUE FROM NLS_SESSION_PARAMETERS;
```

```sql
ALTER SESSION SET NLS_DATE_FORMAT = 'YYYY-MM-DD';
SELECT SYSDATE FROM SYS_DUMMY;
```

## 数值格式模型

数值格式模型可用于 `TO_CHAR` 和 `TO_NCHAR`，把数值转换成字符串。`TO_BINARY_FLOAT` 和 `TO_BINARY_DOUBLE` 也可以使用数值格式模型解释输入文本。

### 数值格式元素

| 元素 | 说明 |
| --- | --- |
| `9` | 数字位。正数前保留一个空格位置，负数前显示负号。 |
| `0` | 前导零或尾随零。 |
| `.` | 小数点。 |
| `D` | 小数点。用于 `TO_BINARY_FLOAT` 和 `TO_BINARY_DOUBLE` 的输入格式。 |
| `G` | 分组分隔符。用于 `TO_BINARY_FLOAT` 和 `TO_BINARY_DOUBLE` 的输入格式。 |
| `FM` | 去掉前导空格和多余尾随字符。 |

```sql
SELECT TO_CHAR(1234.5, '9999.99') FROM SYS_DUMMY;
SELECT TO_CHAR(1234.5, 'FM9999.99') FROM SYS_DUMMY;
SELECT TO_CHAR(1234.5, '09999.00') FROM SYS_DUMMY;
```

第一条返回带前导空格的 `1234.50`。第二条返回 `1234.5`。第三条返回带前导空格和前导零的 `01234.50`。`TO_CHAR(80, 'FM9999.99')` 返回 `80.`。

负数使用同样的格式模型。`TO_CHAR(-1234.5, '9999.99')` 在数字前显示负号。格式模型中的数字位不够容纳数值时，返回与格式宽度对应的 `#` 字符串。

未指定格式时，`TO_CHAR(number)` 按默认形式输出。

```sql
SELECT TO_CHAR(1234.5) FROM SYS_DUMMY;
SELECT TO_CHAR(-12.3, '999.99') FROM SYS_DUMMY;
SELECT TO_CHAR(12, '0009') FROM SYS_DUMMY;
```

`TO_CHAR(-12.3, '999.99')` 在数字前显示负号。`TO_CHAR(12, '0009')` 用前导零补足位数。格式模型中的数字位不够容纳数值时，返回与格式宽度对应的 `#` 字符串。

## 日期时间格式模型

日期时间格式模型可用于 `TO_CHAR`、`TO_DATE` 和 `TO_TIMESTAMP`。

### 日期时间格式元素

| 元素 | 可用于输入转换 | 说明 |
| --- | --- | --- |
| `- / , . ; :` 和空格 | 是 | 分隔符按原样匹配或输出。 |
| `YYYY` | 是 | 四位年。 |
| `YY` | 否 | 两位年。可用于 `TO_CHAR` 输出。 |
| `Y,YYY` | 否 | 带逗号的年。 |
| `CC`、`SCC` | 否 | 世纪。 |
| `Q` | 否 | 季度，1 到 4。 |
| `MM` | 是 | 月，01 到 12。 |
| `MON` | 是 | 月份缩写，例如 `MAR`。 |
| `MONTH` | 是 | 月份全称，例如 `MARCH`。 |
| `DD` | 是 | 日，01 到 31。 |
| `DDD` | 否 | 一年中的第几天，001 到 366。 |
| `D` | 否 | 一周中的第几天。 |
| `DY` | 是 | 星期缩写，例如 `TUE`。 |
| `DAY` | 是 | 星期全称，例如 `SUNDAY`。 |
| `WW` | 否 | 一年中的第几周。 |
| `W` | 否 | 一月中的第几周。 |
| `RM` | 否 | 罗马数字月份。 |
| `HH24` | 是 | 24 小时制，00 到 23。 |
| `HH`、`HH12` | 否 | 12 小时制，01 到 12。可用于 `TO_CHAR` 输出。 |
| `MI` | 是 | 分，00 到 59。 |
| `SS` | 是 | 秒，00 到 59。 |
| `SSSSS` | 否 | 从午夜开始的秒数。 |
| `AM`、`PM`、`A.M.` | 否 | 上午或下午标记。可用于 `TO_CHAR` 输出。 |
| `FF`、`FF3` | 是 | 小数秒。用于时间戳，不用于 `DATE`。`FF3` 输出 3 位小数秒。 |
| `TZH` | 否 | 时区小时偏移。 |
| `TZM` | 否 | 时区分钟偏移。 |
| `TZH:TZM` | 否 | 时区偏移，例如 `+08:00`。 |

```sql
SELECT TO_CHAR(SYSDATE, 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSDATE, 'DD-MON-YYYY') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSDATE, 'HH24:MI:SS') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSDATE, 'HH12:MI:SS AM') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSDATE, 'DAY') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSDATE, 'DY') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSDATE, 'MONTH') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'YY-MM-DD') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'Q') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'DDD') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'RM') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'CC') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'D') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'W') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'Y,YYY') FROM SYS_DUMMY;
SELECT TO_CHAR(TIMESTAMP '2020-03-08 12:34:56', 'SSSSS') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'A.M.') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSTIMESTAMP, 'FF3') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSTIMESTAMP, 'TZH:TZM') FROM SYS_DUMMY;
SELECT TO_DATE('2020-03-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_DATE('08-MAR-2020', 'DD-MON-YYYY') FROM SYS_DUMMY;
SELECT TO_DATE('20200308', 'YYYYMMDD') FROM SYS_DUMMY;
SELECT TO_DATE('2020/03/08', 'YYYY/MM/DD') FROM SYS_DUMMY;
SELECT TO_DATE('08-03-2020 13:14:15', 'DD-MM-YYYY HH24:MI:SS') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('2020-03-08 13:14:15.123456', 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('2020-03-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
```

`TO_CHAR(DATE '2020-03-08', 'CC')` 返回 `21`。`D` 返回一周中的第几天。`W` 返回一月中的第几周。`Y,YYY` 返回带逗号的年。`SSSSS` 返回从午夜开始的秒数，`12:34:56` 对应 `45296`。只给出日期部分时，`TO_TIMESTAMP` 把时、分、秒和小数秒补为 0。

建议始终使用四位年 `YYYY`，避免两位年带来的世纪歧义。输入日期时使用 `YYYY`。

### 大小写

月份名和星期名的大小写跟随格式元素本身。`DAY` 输出 `SUNDAY`，`MONTH` 输出 `MARCH`。当前输出不带尾随空格填充。

### 输入匹配

`TO_DATE` 按格式模型解释输入字符串。分隔符和字段宽度需要与格式模型一致。`YYYYMMDD` 可以匹配 `'20200308'`。格式不匹配时报错。

输入转换可用 `YYYY`、`MM`、`DD`、`MON`、`HH24`、`MI`、`SS` 和 `FF`。

分隔符需要与输入字符串一致。`'2020-03-08'` 对应 `'YYYY-MM-DD'`，`'2020/03/08'` 对应 `'YYYY/MM/DD'`。`TO_CHAR(DATE '2020-03-08', 'YYYY/MM/DD')` 返回 `2020/03/08`。

`TO_TIMESTAMP` 可以使用与 `TO_DATE` 相同的日期字段。只给出日期部分时，时、分、秒补为 0，小数秒补为 0。

下列输出元素可用于 `TO_CHAR`，但不能用于 `TO_DATE` 输入：

- `Q`：季度。`TO_CHAR(DATE '2020-03-08', 'Q')` 返回 `1`。
- `DDD`：一年中的第几天。`TO_CHAR(DATE '2020-03-08', 'DDD')` 返回 `068`。
- `DAY`：星期全称。`TO_CHAR(DATE '2020-03-08', 'DAY')` 返回 `SUNDAY`。
- `WW`：一年中的第几周。`TO_CHAR(DATE '2020-03-08', 'WW')` 返回 `10`。
- `YY`：两位年。输入日期时使用 `YYYY`。
- `CC`：世纪。`TO_CHAR(DATE '2020-03-08', 'CC')` 返回 `21`。
- `D`：一周中的第几天。
- `W`：一月中的第几周。
- `SSSSS`：从午夜开始的秒数。
- `HH12`、`AM`：12 小时制和上下午标记。

`YYYY`、`MM`、`DD`、`HH24`、`MI`、`SS` 既可以输出，也可以用于输入转换。`FF` 用于时间戳小数秒，不用于 `DATE`。`TZH`、`TZM` 用于带时区时间戳的输出。

下面的语句按季度、年积日、星期和秒数输出固定日期：

```sql
SELECT TO_CHAR(DATE '2020-03-08', 'Q') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'DDD') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'DAY') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'WW') FROM SYS_DUMMY;
SELECT TO_CHAR(TIMESTAMP '2020-03-08 00:00:00', 'SSSSS') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'DY') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

`DY` 返回星期缩写。`DATE` 值按带时分秒的格式输出时，缺省时分秒为 `00:00:00`。

## 字符串转日期规则

把字符串转换成日期或时间戳时，按下列规则处理：

- 指定格式模型时，字符串必须与格式模型匹配。
- 省略格式模型时，字符串必须符合会话默认格式。
- 格式模型省略了部分字段时，`TO_DATE` 按下列规则补齐：缺少年使用当前年，缺少月使用当前月，缺少日使用当月 1 日，缺少时、分、秒时全部为 0。
- 输入日期时优先使用与数据一致的显式格式模型。

```sql
SELECT TO_DATE('2020', 'YYYY') FROM SYS_DUMMY;
SELECT TO_DATE('2020-03', 'YYYY-MM') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('2020-03-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
```

`TO_DATE('2020', 'YYYY')` 使用当前月的 1 日，时分秒为 0。`TO_DATE('2020-03', 'YYYY-MM')` 使用当月 1 日。`TO_TIMESTAMP('2020-03-08', 'YYYY-MM-DD')` 把时、分、秒和小数秒补为 0。

## 格式模型修饰符

`FM` 用于去掉填充。数值输出中，`FM` 去掉前导空格。

```sql
SELECT TO_CHAR(1234.5, 'FM9999.99') FROM SYS_DUMMY;
```

## 格式模型示例

```sql
SELECT TO_CHAR(SYSDATE, 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
SELECT TO_CHAR(1234.5, '9999.99') FROM SYS_DUMMY;
SELECT TO_DATE('2020-03-08 13:14:15', 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('2020-03-08 13:14:15.123456', 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
```

表中的日期列和数值列也可以使用格式模型：

```sql
CREATE TABLE fmt_t (id INT, hire_date DATE, salary NUMBER);
INSERT INTO fmt_t VALUES (1, DATE '2020-03-08', 1234.5);
SELECT id, TO_CHAR(hire_date, 'YYYY-MM-DD'), TO_CHAR(salary, 'FM9999.99') FROM fmt_t;
DROP TABLE fmt_t;
```

修改会话默认日期格式后，省略格式模型的日期显示会跟着变化：

```sql
ALTER SESSION SET NLS_DATE_FORMAT = 'YYYY-MM-DD';
SELECT SYSDATE FROM SYS_DUMMY;
ALTER SESSION SET NLS_DATE_FORMAT = 'YYYY-MM-DD HH24:MI:SS';
```

查询结束后，应把会话格式恢复为后续语句期望的默认值。

## 使用建议

- 输入日期时，优先使用与数据一致的显式格式模型。
- 输出日期时，显式指定格式，避免会话默认格式变化影响结果。
- 动态 SQL 中不要把未指定格式的日期转换结果直接拼进语句文本。

## 按格式化结果过滤

格式模型转换后的字符串可以用于过滤。下面的语句按日期字符串和数值字符串过滤：

```sql
CREATE TABLE fmt_q (id INT, hire_date DATE, salary NUMBER);
INSERT INTO fmt_q VALUES (1, DATE '2020-03-08', 1234.5);
INSERT INTO fmt_q VALUES (2, DATE '2020-03-09', 80);
SELECT id FROM fmt_q WHERE TO_CHAR(hire_date, 'YYYY-MM-DD') = '2020-03-08';
SELECT id FROM fmt_q WHERE TO_CHAR(salary, 'FM9999.99') = '1234.5';
DROP TABLE fmt_q;
```

## 格式不匹配时的失败场景

指定格式模型后，输入字符串必须与格式模型匹配。下面给出失败写法，文档示例不执行这些会报错的语句：

```sql
-- SELECT TO_DATE('2020/03/08', 'YYYY-MM-DD') FROM SYS_DUMMY;
-- SELECT TO_DATE('2020-13-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_CHAR(12345, '999') FROM SYS_DUMMY;
```

分隔符不一致或月份超出范围时，日期转换失败。数值格式位不够时，`TO_CHAR` 返回 `#` 字符串。输入日期时，优先使用与数据一致的显式格式模型。

## 在更新中使用格式模型

格式模型转换结果可以写入表列。下面的语句把格式化后的日期字符串写入字符列：

```sql
CREATE TABLE fmt_upd (id INT, hire_date DATE, hire_text VARCHAR2(20));
INSERT INTO fmt_upd VALUES (1, DATE '2020-03-08', NULL);
UPDATE fmt_upd SET hire_text = TO_CHAR(hire_date, 'YYYY-MM-DD') WHERE id = 1;
SELECT id, hire_text FROM fmt_upd;
DROP TABLE fmt_upd;
```

`TO_CHAR` 按格式模型生成字符串。写入字符列前，先确认目标列长度足够。

## 数值输出的边界

数值格式模型使用 `9`、`0`、`.` 和 `FM`。

```sql
SELECT TO_CHAR(12, '9999') FROM SYS_DUMMY;
SELECT LENGTH(TO_CHAR(12, '9999')) FROM SYS_DUMMY;
SELECT TO_CHAR(-12, '9999') FROM SYS_DUMMY;
SELECT TO_CHAR(0.5, '9.99') FROM SYS_DUMMY;
SELECT TO_CHAR(0.5, '0.99') FROM SYS_DUMMY;
SELECT TO_CHAR(12.36, '99.9') FROM SYS_DUMMY;
SELECT TO_CHAR(12345, '9999') FROM SYS_DUMMY;
SELECT TO_CHAR(1234.56, '999.99') FROM SYS_DUMMY;
```

`TO_CHAR(12, '9999')` 返回带前导空格的结果，长度为 5。正数前保留一个符号位置。`TO_CHAR(0.5, '9.99')` 返回 `.50`。`TO_CHAR(0.5, '0.99')` 返回 `0.50`。`TO_CHAR(12.36, '99.9')` 按小数位四舍五入，返回 `12.4`。

整数位或整数加小数位不够容纳数值时，`TO_CHAR` 返回与格式宽度对应的 `#` 字符串，不报错。`TO_CHAR(12345, '9999')` 返回 `#####`。`TO_CHAR(1234.56, '999.99')` 返回 `#######`。

## 日期时间格式的补充规则

`MON` 输入不区分大小写。`TO_DATE('08-MAR-2020', 'DD-MON-YYYY')` 和 `TO_DATE('08-mar-2020', 'DD-MON-YYYY')` 都可以转换。`DAY` 不能单独作为 `TO_DATE` 的输入格式。`FM` 当前用于数值输出，日期时间格式中写出 `FM` 会报格式无效。

```sql
SELECT TO_DATE('08-mar-2020', 'DD-MON-YYYY') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'YYYYMMDD') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-01-01', 'D') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('2020-03-08 12:00:00.123', 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
-- SELECT TO_CHAR(DATE '2020-03-08', 'FMYYYY-MM-DD') FROM SYS_DUMMY;
-- SELECT TO_DATE('SUNDAY', 'DAY') FROM SYS_DUMMY;
```

`TO_NUMBER` 当前接受数值文本，不接受数值格式模型。需要按格式输出数值时，使用 `TO_CHAR`。

## 固定日期的逐元素输出

下面的语句对 `DATE '2020-03-08'` 分别输出常用日期时间元素：

```sql
SELECT TO_CHAR(DATE '2020-03-08', 'YYYY') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'YY') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'MM') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'MON') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'MONTH') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'DD') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'DY') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'DAY') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'HH24') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'HH12') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'AM') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'SCC') FROM SYS_DUMMY;
```

`YYYY` 返回 `2020`，`YY` 返回 `20`，`MM` 返回 `03`，`MON` 返回 `MAR`，`MONTH` 返回 `MARCH`，`DD` 返回 `08`。`DY` 返回 `SUN`，`DAY` 返回 `SUNDAY`。`DATE` 值的缺省时分秒为 0，因此 `HH24` 返回 `00`，`HH12` 返回 `12`，`AM` 返回 `AM`。`SCC` 返回 `21`。

`TIMESTAMP '2020-03-08 13:14:15'` 的 `HH12` 返回 `01`，`AM` 返回 `PM`。

```sql
SELECT TO_CHAR(TIMESTAMP '2020-03-08 13:14:15', 'HH12') FROM SYS_DUMMY;
SELECT TO_CHAR(TIMESTAMP '2020-03-08 13:14:15', 'AM') FROM SYS_DUMMY;
SELECT TO_DATE('2020-MAR-08', 'YYYY-MON-DD') FROM SYS_DUMMY;
SELECT TO_DATE('2020-03-08 13:14:15', 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

## 组合格式的输入和输出

下面的语句用组合格式输出日期时间，并按相同格式把字符串转回日期：

```sql
SELECT TO_CHAR(DATE '2020-03-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_CHAR(TIMESTAMP '2020-03-08 13:14:15', 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
SELECT TO_DATE('2020-03-08 13:14:15', 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('2020-03-08 13:14:15.123', 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
```

组合格式中的分隔符必须与输入字符串一致。输出时，分隔符按格式模型原样写出。

## 数值格式的填充和舍入细则

`9` 表示数字位。正数前保留一个符号位置，因此 `TO_CHAR(12, '9999')` 的长度为 5。`0` 用前导零或尾随零补足位数。`.` 指定小数点位置。小数位不够时，按指定小数位四舍五入。

```sql
SELECT TO_CHAR(12, '9999') FROM SYS_DUMMY;
SELECT LENGTH(TO_CHAR(12, '9999')) FROM SYS_DUMMY;
SELECT TO_CHAR(12, '0009') FROM SYS_DUMMY;
SELECT TO_CHAR(12.36, '99.9') FROM SYS_DUMMY;
SELECT TO_CHAR(0.5, '9.99') FROM SYS_DUMMY;
SELECT TO_CHAR(0.5, '0.99') FROM SYS_DUMMY;
SELECT TO_CHAR(80, 'FM9999.99') FROM SYS_DUMMY;
```

`FM` 去掉前导空格。`TO_CHAR(80, 'FM9999.99')` 返回 `80.`。整数位不够时，返回与格式宽度对应的 `#` 字符串。

## 日期时间格式的字段宽度

`YYYY`、`MM`、`DD`、`HH24`、`MI`、`SS` 按固定宽度输出。`MON`、`DY` 输出缩写。`MONTH`、`DAY` 输出全称。输入时，`MON` 不区分大小写。`YY`、`Q`、`DDD`、`DAY`、`HH12`、`AM` 可用于输出，不用于 `TO_DATE` 输入。

```sql
SELECT TO_CHAR(DATE '2020-03-08', 'YYYYMMDD') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'DD-MON-YYYY') FROM SYS_DUMMY;
SELECT TO_DATE('08-mar-2020', 'DD-MON-YYYY') FROM SYS_DUMMY;
SELECT TO_CHAR(TIMESTAMP '2020-03-08 13:14:15', 'HH24:MI:SS') FROM SYS_DUMMY;
```

## 在查询和过滤中使用格式模型

```sql
CREATE TABLE fmt_q4 (id INT, hire_date DATE, salary NUMBER);
INSERT INTO fmt_q4 VALUES (1, DATE '2020-03-08', 1234.5);
INSERT INTO fmt_q4 VALUES (2, DATE '2020-03-09', 80);
SELECT id, TO_CHAR(hire_date, 'YYYY-MM-DD'), TO_CHAR(salary, 'FM9999.99') FROM fmt_q4 ORDER BY id;
SELECT id FROM fmt_q4 WHERE TO_CHAR(hire_date, 'YYYY-MM-DD') = '2020-03-08';
DROP TABLE fmt_q4;
```

格式化后的字符串可以用于显示，也可以用于过滤。输入日期时，优先使用与数据一致的显式格式模型。

## 时间戳小数秒和带时区输出

```sql
SELECT TO_CHAR(TIMESTAMP '2020-03-08 13:14:15.123456', 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_CHAR(TIMESTAMP '2020-03-08 13:14:15.123456', 'FF3') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSTIMESTAMP, 'TZH:TZM') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('2020-03-08 13:14:15.123', 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
```

`FF` 输出小数秒。`FF3` 输出 3 位小数秒。`TZH:TZM` 输出时区偏移。

## 数值转字符串和字符串转数值

```sql
SELECT TO_CHAR(1234.5, '9999.99') FROM SYS_DUMMY;
SELECT TO_CHAR(1234.5, 'FM9999.99') FROM SYS_DUMMY;
SELECT TO_NUMBER('1234.5') FROM SYS_DUMMY;
SELECT TO_NUMBER('1234.50') FROM SYS_DUMMY;
SELECT TO_BINARY_FLOAT('1,234.5', '9G999D9') FROM SYS_DUMMY;
SELECT TO_BINARY_DOUBLE('1,234.5', '9G999D9', 'NLS_NUMERIC_CHARACTERS=''.,''') FROM SYS_DUMMY;
```

`TO_CHAR` 按格式模型把数值转换成字符串。`TO_NUMBER` 把合法数值文本转换成数值。

## 月份全称、星期全称和输入匹配

```sql
SELECT TO_CHAR(DATE '2020-03-08', 'MONTH') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'DAY') FROM SYS_DUMMY;
SELECT TO_DATE('08-MAR-2020', 'DD-MON-YYYY') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

`MONTH` 输出月份全称。`DAY` 输出星期全称。`MON` 输入不区分大小写。

## 12 小时制、星期缩写和季度

```sql
SELECT TO_CHAR(TIMESTAMP '2020-03-08 13:14:15', 'HH12:MI:SS AM') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'DY') FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'Q') FROM SYS_DUMMY;
```

`HH12` 和 `AM` 用于 12 小时制输出。`DY` 输出星期缩写。`Q` 输出季度。

## 小数补零、四舍五入和缺省日期字段

```sql
SELECT TO_CHAR(0.5, '0.99') FROM SYS_DUMMY;
SELECT TO_CHAR(12.36, '99.9') FROM SYS_DUMMY;
SELECT TO_DATE('2020-03', 'YYYY-MM') FROM SYS_DUMMY;
```

`0.99` 用前导零补足小数。`99.9` 按指定小数位四舍五入。`TO_DATE('2020-03', 'YYYY-MM')` 使用当月 1 日。

## 无分隔符日期和数值溢出

```sql
SELECT TO_CHAR(DATE '2020-03-08', 'YYYYMMDD') FROM SYS_DUMMY;
SELECT TO_DATE('20200308', 'YYYYMMDD') FROM SYS_DUMMY;
SELECT TO_CHAR(12345, '999') FROM SYS_DUMMY;
```

`YYYYMMDD` 可以匹配 `'20200308'`。数值格式位不够时，返回与格式宽度对应的 `#` 字符串。
