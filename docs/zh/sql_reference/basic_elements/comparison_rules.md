# 数据类型比较规则

本章说明各类数据类型的值如何比较，以及类型不一致时如何转换。比较主要用于 `WHERE`、`HAVING`、`CASE`、连接条件和 `ORDER BY`。

选择列表中的裸比较表达式不能直接作为布尔结果返回。应把比较放在条件子句中，或使用 `CASE` 转换成可见值。

```sql
SELECT CASE WHEN 3 > 2 THEN 1 ELSE 0 END AS result FROM SYS_DUMMY;
```

## 数值

较大的数值大于较小的数值。所有负数都小于 0，也小于任何正数。因此 `-1 < 100`，`-100 < -1`。

```sql
SELECT 1 FROM SYS_DUMMY WHERE 3 > 2;
SELECT 1 FROM SYS_DUMMY WHERE -1 > -2;
SELECT 1 FROM SYS_DUMMY WHERE 3.14 = 3.14;
SELECT 1 FROM SYS_DUMMY WHERE -100 < -1;
```

比较不同数值类型时，先按数值优先级转换，再比较。优先级从高到低为 `BINARY_DOUBLE`、`BINARY_FLOAT`、`NUMBER`。详见 [数值数据类型](data_types.md#数值数据类型)。

二进制浮点中的非数值和无穷可以出现在查询结果中。普通数值和无穷按大小比较。非数值与自身做相等比较时，结果为假。需要替换非数值时，使用 [NANVL](../functions/nanvl.md)。详见 [比较条件](../conditions/comparison_conditions.md#浮点比较条件)。

## 日期时间

较晚的日期或时间戳大于较早的日期或时间戳。例如，`2020-03-08` 大于 `2020-03-07`；`2020-03-08 12:00:00` 大于 `2020-03-08 11:59:59`。带时间的值还要比较时、分、秒和小数秒。

```sql
SELECT 1 FROM SYS_DUMMY WHERE DATE '2020-03-08' > DATE '2020-03-07';
SELECT 1 FROM SYS_DUMMY WHERE TIMESTAMP '2020-03-08 12:00:00' > TIMESTAMP '2020-03-08 11:59:59';
```

字符字面量与日期比较时，字符串必须能按当前日期格式转换成日期。格式不匹配会报错。建议显式使用 `DATE` 字面量或 `TO_DATE`。

带时区的时间戳比较时，先换算到同一时刻再比较。两个显示时间不同但表示同一时刻的值相等。

## 二进制

`RAW`、`BINARY` 和 `VARBINARY` 值是字节序列。比较两个二进制值时，从第一个字节开始逐字节比较。某个位置字节数值较小的一方更小。前面字节都相同而长度不同时，较短的值更小。

```sql
SELECT 1 FROM SYS_DUMMY WHERE HEXTORAW('A1') < HEXTORAW('A2');
SELECT 1 FROM SYS_DUMMY WHERE HEXTORAW('A1') < HEXTORAW('A100');
SELECT 1 FROM SYS_DUMMY WHERE CAST(HEXTORAW('A1') AS BINARY(2)) < CAST(HEXTORAW('A2') AS VARBINARY(4));
SELECT 1 FROM SYS_DUMMY WHERE X'A1' < X'A2';
SELECT 1 FROM SYS_DUMMY WHERE 0xa1 < 0xa100;
```

`BLOB` 不能直接出现在普通比较条件中。

## 字符

字符比较同时受排序方式和填充语义影响。

### 二进制排序

默认按字符编码后的字节序列比较。对英文字母，大写字母的编码通常小于小写字母，因此二进制排序可能得到：

```
MacDonald
MacIntosh
Macdonald
Macintosh
```

多数用户期望的顺序是：

```
MacDonald
Macdonald
MacIntosh
Macintosh
```

这说明二进制排序即使对英文也不一定符合词典顺序。需要按语言规则排序时，应在确认当前排序设置后再使用相应功能。

### 填充比较语义

使用填充语义时，如果两个值长度不同，先在较短值末尾补空格，使长度相等，再逐字符比较到第一个不同字符。该位置字符较大的一方更大。如果直到结束都没有不同字符，则两个值相等。因此，两个值如果只是末尾空格个数不同，则视为相等。

仅当比较双方都是 `CHAR`、`NCHAR`、文本字面量，或都属于填充类型时，才使用填充语义。

```sql
SELECT 1 FROM SYS_DUMMY WHERE 'A' = 'A   ';
```

`CHAR(4)` 列写入 `'A'` 后，与字面量 `'A'` 相等。

### 非填充比较语义

使用非填充语义时，逐字符比较到第一个不同字符。该位置字符较大的一方更大。如果较短值是较长值的前缀，则较长的值更大。只要比较双方中有一侧是 `VARCHAR2` 或 `NVARCHAR2`，就使用非填充语义。

```sql
SELECT 1 FROM SYS_DUMMY WHERE 'A' < 'A   ';
```

因此，`CHAR(4)` 列中的 `'A'` 与 `VARCHAR2` 列中的 `'A'` 不相等。前者实际保存为 `'A   '`。

使用不同比较语义时，结果可能不同。下表给出五组字符值在两种语义下的比较结果。多数情况下两种语义结果相同。最后一行体现了二者的差别。

| 填充比较 | 非填充比较 |
| --- | --- |
| `'ac' > 'ab'` | `'ac' > 'ab'` |
| `'ab' > 'a '` | `'ab' > 'a '` |
| `'ab' > 'a'` | `'ab' > 'a'` |
| `'ab' = 'ab'` | `'ab' = 'ab'` |
| `'a ' = 'a'` | `'a ' > 'a'` |

## 数据类型优先级

数据库按数据类型优先级决定隐式转换，详见下一节。优先级从高到低为：

1. 日期时间和间隔类型
2. `BINARY_DOUBLE`
3. `BINARY_FLOAT`
4. `NUMBER`
5. 字符类型
6. 其他内置类型

字符值与数值比较时，字符值转换为数值。字符值与日期比较时，字符值转换为日期。

## 数据转换

一般情况下，同一表达式中的值应具有兼容类型。例如，不能先把 5 与 10 相乘，再与 `'JAMES'` 相加。数据库支持把一种类型的值转换成另一种类型，转换可以是隐式的，也可以是显式的。

### 隐式转换与显式转换

建议优先使用显式转换，原因如下：

- 使用显式转换函数后，SQL 语句更容易阅读。
- 隐式转换可能影响性能。尤其当列值被转换成常量类型，而不是把常量转换成列类型时，索引可能无法按原列类型使用。
- 隐式转换依赖上下文，不一定在每种情况下都得到相同结果。例如，日期时间转成 `VARCHAR2` 时，结果受 `NLS_DATE_FORMAT` 影响。
- 显式转换的结果更可预期。

### 隐式转换

当一种转换有意义时，数据库会自动把值从一种类型转换成另一种类型。下表列出内置类型之间可能发生的隐式转换。`X` 表示对应行列类型之间可以隐式转换，不区分转换方向和上下文。

| 数据类型 | CHAR | VARCHAR2 | NCHAR | NVARCHAR2 | DATE | 日期时间/间隔 | NUMBER | BINARY_FLOAT | BINARY_DOUBLE | LONG | RAW | ROWID | CLOB | BLOB | NCLOB |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `CHAR` | – | X | X | X | X | X | X | X | X | X | X | X | X | X | X |
| `VARCHAR2` | X | – | X | X | X | X | X | X | X | X | X | X | X | – | X |
| `NCHAR` | X | X | – | X | X | X | X | X | X | X | X | X | X | – | X |
| `NVARCHAR2` | X | X | X | – | X | X | X | X | X | X | X | X | X | – | X |
| `DATE` | X | X | X | X | – | – | – | – | – | – | – | – | – | – | – |
| 日期时间/间隔 | X | X | X | X | – | – | – | – | – | X | – | – | – | – | – |
| `NUMBER` | X | X | X | X | – | – | – | X | X | – | – | – | – | – | – |
| `BINARY_FLOAT` | X | X | X | X | – | – | X | – | X | – | – | – | – | – | – |
| `BINARY_DOUBLE` | X | X | X | X | – | – | X | X | – | – | – | – | – | – | – |
| `LONG` | X | X | X | X | – | X | – | – | – | – | X | – | X | – | X |
| `RAW` | X | X | X | X | – | – | – | – | – | X | – | – | – | X | – |
| `ROWID` | X | X | X | X | – | – | – | – | – | – | – | – | – | – | – |
| `CLOB` | X | X | X | X | – | – | – | – | – | X | – | – | – | – | X |
| `BLOB` | – | – | – | – | – | – | – | – | – | – | X | – | – | – | – |
| `NCLOB` | X | X | X | X | – | – | – | – | – | X | – | – | X | – | – |

`LONG` 不能直接转换成间隔类型。可以先把间隔值转成字符，再把字符值转成间隔。

#### 隐式转换规则

- `INSERT` 和 `UPDATE` 时，输入值转换为目标列类型。
- 查询结果写入目标变量时，列值转换为目标变量类型。
- 处理数值时，数据库通常调整精度和标度，结果类型可能与基表中的数值类型不同。
- 字符值与数值比较时，字符值转换为数值。
- 字符值或 `NUMBER` 与二进制浮点互相转换时，结果可能不精确。字符类型和 `NUMBER` 使用十进制精度，二进制浮点使用二进制精度。
- 把 `CLOB` 转成 `VARCHAR2` 等字符类型，或把 `BLOB` 转成 `RAW` 时，如果源值超过目标类型长度，语句报错。
- 时间戳转换为 `DATE` 时，小数秒被截断。
- `BINARY_FLOAT` 转换为 `BINARY_DOUBLE` 是精确的。
- `BINARY_DOUBLE` 转换为 `BINARY_FLOAT` 时，如果源值精度超过单精度可表示范围，结果不精确。
- 字符值与 `DATE` 比较时，字符值转换为日期。
- 函数或操作符收到的参数类型与其接受类型不同时，参数转换为可接受类型。
- 赋值时，右侧值转换为左侧目标类型。
- 连接运算时，非字符值转换为 `CHAR` 或 `NCHAR`。
- 字符类型与非字符类型做算术运算或比较时，字符值按需要转换为数值、日期或 `ROWID`。`CHAR`/`VARCHAR2` 与 `NCHAR`/`NVARCHAR2` 做算术运算时，转换为 `NUMBER`。
- 多数字符函数可以接受 `CLOB` 参数，并在 `CLOB` 与字符类型之间隐式转换。尚未直接支持 `CLOB` 的函数，会先把 `CLOB` 转成 `CHAR` 或 `VARCHAR2`。
- `RAW` 或 `LONG RAW` 与字符互相转换时，二进制数据按十六进制表示，每个十六进制字符对应 4 个二进制位。详见 [RAW 和 LONG RAW 数据类型](data_types.md#raw-和-long-raw-数据类型)。
- `CHAR` 与 `VARCHAR2`、`NCHAR` 与 `NVARCHAR2` 比较时，可能涉及不同字符集。默认转换方向是从数据库字符集转到国家字符集。

字符类型之间的转换方向如下：

| 源类型 | 目标为 `CHAR` | 目标为 `VARCHAR2` | 目标为 `NCHAR` | 目标为 `NVARCHAR2` |
| --- | --- | --- | --- | --- |
| `CHAR` | 保持 | `VARCHAR2` | `NCHAR` | `NVARCHAR2` |
| `VARCHAR2` | `VARCHAR2` | 保持 | `NVARCHAR2` | `NVARCHAR2` |
| `NCHAR` | `NCHAR` | `NCHAR` | 保持 | `NVARCHAR2` |
| `NVARCHAR2` | `NVARCHAR2` | `NVARCHAR2` | `NVARCHAR2` | 保持 |

只要一侧是变长类型，结果按变长类型处理。集合类型不能隐式转换。

日期字符串必须符合当前会话的 `NLS_DATE_FORMAT`，否则应使用 `TO_DATE` 或 `DATE` 字面量。

```sql
SELECT TO_DATE('2020-03-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT DATE '2020-03-08' FROM SYS_DUMMY;
```

### 隐式转换示例

#### 文本字面量

文本 `'10'` 的类型是 `CHAR`。它出现在数值表达式中时，转换为数值 `10`。

```sql
SELECT 10 + '10' FROM SYS_DUMMY;
```

#### 字符值与数值

条件中同时出现字符值和 `NUMBER` 时，字符值转换为数值，而不是把数值转换成字符。下面的条件把 `'200'` 转换成 `200`：

```sql
SELECT 1 FROM SYS_DUMMY WHERE 200 = '200';
```

#### 日期

字符值与日期比较时，字符值按当前会话日期格式转换成日期。

```sql
SELECT 1 FROM SYS_DUMMY WHERE DATE '2020-03-08' = '2020-03-08';
```

### 显式转换

可以用 SQL 转换函数明确指定目标类型。下表列出显式转换函数。

| 源类型 | 到字符类型 | 到 `NUMBER` | 到日期时间/间隔 | 到 `RAW` | 到 `ROWID` | 到大对象 | 到 `BINARY_FLOAT` | 到 `BINARY_DOUBLE` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 字符类型 | `TO_CHAR`、`TO_NCHAR` | `TO_NUMBER`、`TO_INT`、`TO_BIGINT` | `TO_DATE`、`TO_TIMESTAMP`、`TO_YMINTERVAL`、`TO_DSINTERVAL` | `HEXTORAW` | `CHARTOROWID` | `TO_CLOB` | `TO_BINARY_FLOAT` | `TO_BINARY_DOUBLE` |
| `NUMBER` | `TO_CHAR`、`TO_NCHAR` | `TO_INT`、`TO_BIGINT` | `NUMTOYMINTERVAL`、`NUMTODSINTERVAL` | – | – | – | `TO_BINARY_FLOAT` | `TO_BINARY_DOUBLE` |
| 日期时间/间隔 | `TO_CHAR`、`TO_NCHAR` | – | – | – | – | – | – | – |
| `RAW` | `RAWTOHEX` | – | – | – | – | `TO_BLOB` | – | – |
| `CLOB`、`NCLOB`、`BLOB` | `TO_CHAR`、`TO_NCHAR` | – | – | – | – | `TO_CLOB` | – | – |
| `BINARY_FLOAT` | `TO_CHAR`、`TO_NCHAR` | `TO_NUMBER` | – | – | – | – | `TO_BINARY_FLOAT` | `TO_BINARY_DOUBLE` |
| `BINARY_DOUBLE` | `TO_CHAR`、`TO_NCHAR` | `TO_NUMBER` | – | – | – | – | `TO_BINARY_FLOAT` | `TO_BINARY_DOUBLE` |

任意可转换类型也可以使用 `CAST(expr AS type)`。

```sql
SELECT CAST('12' AS INT) FROM SYS_DUMMY;
SELECT TO_NUMBER('123.45') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSDATE, 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_CHAR(1234.5, '9999.99') FROM SYS_DUMMY;
SELECT HEXTORAW('A1B2') FROM SYS_DUMMY;
```

无法转换的值会报错。例如，把 `'ABC'` 转为数值会失败，把非法日期字符串转为日期也会失败。

## 数据转换的安全注意

日期时间值转换成文本时，如果没有指定格式模型，格式由会话参数决定。源类型不同时，参数分别是 `NLS_DATE_FORMAT`、`NLS_TIMESTAMP_FORMAT` 或 `NLS_TIMESTAMP_TZ_FORMAT`。这些参数可以在客户端环境中设置，也可以用 `ALTER SESSION` 修改。

如果把这种未指定格式模型的转换结果拼进动态 SQL，会话参数变化可能改变语句文本。动态 SQL 指先把片段拼接成语句文本，再交给数据库执行的语句。任何能修改会话全球化参数的用户，都可能改变上述转换产生的文本。动态 SQL 中应显式指定格式模型，不要依赖会话默认格式。

```sql
SELECT TO_CHAR(SYSDATE, 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

`TO_BINARY_FLOAT` 和 `TO_BINARY_DOUBLE` 可以使用 `nlsparam` 指定 `NLS_NUMERIC_CHARACTERS`。该参数定义小数点和分组分隔符。例如 `NLS_NUMERIC_CHARACTERS='.,'` 表示小数点为 `.`、分组分隔符为 `,`。

## 限制

- 选择列表中不能直接写 `3 > 2` 这类裸比较。
- 日期字符串必须符合当前会话日期格式，否则报错。
- `BLOB` 不能直接比较。
