# 数据类型

数据库处理的每个值都有数据类型。数据类型把一组固定属性关联到该值，因此不同类型的值按不同方式处理。例如，`NUMBER` 值可以相加，`RAW` 值不能按数值相加。

创建表时，必须为每一列指定数据类型。创建过程或函数时，必须为每个参数指定数据类型。这些类型限定了列或参数可以保存的值。随后写入列中的每个值都采用该列的数据类型。例如，把 `'2020-03-08'` 写入 `DATE` 列时，数据库先确认该字符串能转换成合法日期，再按 `DATE` 存储。

数据库提供内置数据类型，也支持若干用户定义类型。本章按下列部分组织：

- 内置数据类型
- ANSI 兼容数据类型
- 其他可用类型名
- 用户定义类型
- 布尔数据类型
- JSON 数据

数据类型比较规则见 [数据类型比较规则](comparison_rules.md)。类型转换见 [数据转换](comparison_rules.md#数据转换)。字面量写法见 [字面量](literals.md)。

## 标量类型与非标量类型

标量类型保存单个原子值。字符、数值、日期时间、间隔、`RAW`、`ROWID` 和布尔类型都属于标量类型。

大对象是一种特殊标量类型，用来保存较大的字符或二进制值。由于长度较大，大对象受一些普通标量类型没有的限制。这些限制写在大对象章节中。

非标量类型保存一组值，也称为集合类型。可变数组和嵌套表属于非标量类型。详见本章的 [可变数组](#可变数组) 和 [嵌套表](#嵌套表)。

## 内置数据类型

内置数据类型由数据库直接提供。建表时为列指定内置类型后，插入和更新的值必须符合该类型，或能按转换规则转换成该类型。

下表列出内置类型。

| 数据类型 | 说明 |
| --- | --- |
| `VARCHAR2(size [BYTE \| CHAR])` | 变长字符串，必须指定 `size`。最大长度为 8000。 |
| `NVARCHAR2(size)` | 按字符语义存储的变长字符串。最大长度为 8000。`DESC` 显示为 `VARCHAR(size CHAR)`。 |
| `NUMBER[(p [, s])]` | 精确数值。精度 `p` 为 1 到 38，标度 `s` 为 -84 到 127。 |
| `NUMBER2[(p [, s])]` | 精确数值的另一种存储形式。精度和标度写法与 `NUMBER` 相同。 |
| `FLOAT[(p)]` | `NUMBER` 的子类型。A 兼容模式下，`p` 为二进制精度，取值 1 到 126。 |
| `LONG` | 变长字符数据，用于兼容历史表结构。按 `CLOB` 保存。 |
| `DATE` | 年、月、日、时、分、秒。不含小数秒和时区。 |
| `DATETIME` | 日期时间类型名。`DESC` 显示为 `DATE`。 |
| `BINARY_FLOAT` | 单精度二进制浮点数。`DESC` 显示为 `BINARY_DOUBLE`。 |
| `BINARY_DOUBLE` | 双精度二进制浮点数。 |
| `TINYINT`、`SMALLINT`、`INTEGER`、`INT`、`SHORT`、`BINARY_INTEGER` | 32 位有符号整数。`DESC` 显示为 `BINARY_INTEGER`。这些类型名后面可以写 `SIGNED`。 |
| `BIGINT`、`BINARY_BIGINT` | 64 位有符号整数。`DESC` 显示为 `BINARY_BIGINT`。这些类型名后面可以写 `SIGNED`。 |
| `SERIAL` | 自增整数列。必须是主键或唯一索引。`DESC` 显示为 `BINARY_BIGINT`。 |
| `UINT`、`UINTEGER`、`USMALLINT`、`UTINYINT`、`USHORT`、`BINARY_UINT32` | 32 位无符号整数。`DESC` 显示为 `BINARY_UINT32`。`INT`、`INTEGER`、`SMALLINT`、`TINYINT`、`SHORT` 和 `BINARY_INTEGER` 后面写 `UNSIGNED` 时，也按无符号整数保存。 |
| `TIMESTAMP[(p)]` | 在 `DATE` 基础上保存小数秒。`p` 为 0 到 6，默认 6。 |
| `TIMESTAMP[(p)] WITH TIME ZONE` | 保存时间戳和时区偏移。 |
| `TIMESTAMP[(p)] WITH LOCAL TIME ZONE` | 写入时规范化保存，读取时按会话时区显示。 |
| `INTERVAL YEAR[(p)] TO MONTH` | 年和月组成的间隔。年精度 `p` 为 0 到 4，默认 2。 |
| `INTERVAL DAY[(p)] TO SECOND[(f)]` | 日、时、分、秒组成的间隔。日精度 `p` 为 0 到 7，小数秒精度 `f` 为 0 到 6。 |
| `RAW(size)` | 变长二进制数据，必须指定 `size`，最大 8000。 |
| `BINARY(size)` | 定长二进制数据，必须指定 `size`。 |
| `VARBINARY(size)` | 变长二进制数据，必须指定 `size`。 |
| `LONG RAW` | 较长的二进制数据，用于兼容历史表结构。按 `BLOB` 保存。 |
| `ROWID` | 行地址。 |
| `CHAR[(size [BYTE \| CHAR])]` | 定长字符串。未指定 `size` 时默认为 1。最大长度为 8000。 |
| `BPCHAR[(size)]` | 定长字符串类型名。`DESC` 显示为 `CHAR`。 |
| `NCHAR[(size)]` | 按字符语义存储的定长字符串。`DESC` 显示为 `CHAR(size CHAR)`。 |
| `NVARCHAR(size)` | 按字符语义存储的变长字符串。`DESC` 显示为 `VARCHAR(size CHAR)`。 |
| `CLOB` | 字符大对象，使用数据库字符集。 |
| `NCLOB` | 国家字符集大对象。`DESC` 显示为 `CLOB`。 |
| `TEXT`、`LONGTEXT` | 字符大对象类型名。`DESC` 显示为 `CLOB`。 |
| `BLOB` | 二进制大对象。 |
| `BYTEA` | 二进制大对象类型名。`DESC` 显示为 `BLOB`。 |
| `IMAGE`、`MEDIUMBLOB`、`LONGBLOB` | 二进制大对象类型名。`DESC` 显示为 `IMAGE`。 |
| `JSONB` | 二进制 JSON 值。写入时把 JSON 文本转换成内部格式。`DESC` 显示为 `BLOB`。 |
| `BOOLEAN` / `BOOL` | 真、假或未知。 |

`VARCHAR2`、`NVARCHAR2`、`CHAR` 和 `RAW` 的最大长度固定为 8000。超过该长度的字符数据使用 `CLOB` 或 `NCLOB`，超过该长度的二进制数据使用 `BLOB`。

### 字符数据类型

字符数据类型按数据库字符集存储字母、数字和自由文本。字符列可以保存各类字母数字值；`NUMBER` 列只能保存数值。数据库字符集使用 UTF-8 或 GBK，并同时支持单字节和多字节字符。

本章描述下列类型：

- `CHAR`
- `NCHAR`
- `VARCHAR2`
- `VARCHAR`
- `NVARCHAR2`

文本字面量写法见 [字面量](literals.md)。字符比较规则见 [数据类型比较规则](comparison_rules.md)。`LONG` 见 [LONG 数据类型](#long-数据类型)。

#### CHAR 数据类型

`CHAR` 保存定长字符串。建表时用 `size` 指定长度，并可附加长度限定词。

##### 语法

```
CHAR[(size [BYTE | CHAR])]
```

##### 长度语义

- `BYTE` 表示按字节计算长度。
- `CHAR` 表示按字符计算长度。
- 未指定限定词时，按字节语义处理。`DESC` 显示为 `CHAR(size BYTE)`。
- 建议显式写出 `BYTE` 或 `CHAR`，避免长度含义不清。

在字节语义下，`size` 是列中保存的字节数。在字符语义下，`size` 是列中保存的字符数。一个字符占用的字节数取决于数据库字符集和该字符本身。UTF-8 中，ASCII 字符占 1 字节，常见汉字占 3 字节。

未指定 `size` 时，默认值为 1。`size` 最小为 1，最大为 8000。

```sql
CREATE TABLE char_demo (
  c1 CHAR,
  c2 CHAR(4),
  c3 CHAR(4 BYTE),
  c4 CHAR(4 CHAR)
);
DROP TABLE char_demo;
```

上述定义分别对应 `CHAR(1 BYTE)`、`CHAR(4 BYTE)`、`CHAR(4 BYTE)` 和 `CHAR(4 CHAR)`。

##### 填充与存储

写入 `CHAR` 列的值如果短于声明长度，数据库用空格填充到声明长度。写入值如果超过声明长度，语句报错。

按字符语义声明时，填充保证字符个数达到声明长度，不保证各行字节长度相同。

```sql
CREATE TABLE char_pad (c CHAR(4));
INSERT INTO char_pad VALUES ('A');
SELECT LENGTH(c), LENGTHB(c) FROM char_pad;
INSERT INTO char_pad VALUES ('ABCDE');
DROP TABLE char_pad;
```

第一条查询返回 `4` 和 `4`。第二条插入因长度为 5 而失败。

##### 比较规则

`CHAR` 使用填充比较语义。两个值长度不同时，先把较短的值用空格补齐，再逐字符比较。因此 `'A'` 与 `'A   '` 相等。

`CHAR` 列与文本字面量比较时，按填充语义处理。`CHAR` 列与 `VARCHAR2` 列比较时，只要有一侧是 `VARCHAR2`，就按非填充语义处理。此时 `CHAR(4)` 中的 `'A'` 实际保存为 `'A   '`，与 `VARCHAR2` 中的 `'A'` 不相等。

```sql
CREATE TABLE char_cmp (c CHAR(4), v VARCHAR2(4));
INSERT INTO char_cmp VALUES ('A', 'A');
SELECT 1 FROM char_cmp WHERE c = 'A';
SELECT 1 FROM char_cmp WHERE c = v;
DROP TABLE char_cmp;
```

第一条条件成立，第二条条件不成立。

##### 字符语义下的容量

`CHAR(n CHAR)` 的 `n` 是字符个数上限，不是保证容量。列的绝对上限仍是 8000 字节。即使声明为 `CHAR(4 CHAR)`，写入 4 个汉字也会占用 12 字节；写入 5 个汉字会失败。

```sql
CREATE TABLE char_cs (c CHAR(4 CHAR));
INSERT INTO char_cs VALUES ('中中中中');
SELECT LENGTH(c), LENGTHB(c) FROM char_cs;
INSERT INTO char_cs VALUES ('中中中中中');
DROP TABLE char_cs;
```

##### 示例

```sql
CREATE TABLE char_demo (c1 CHAR(4), c2 CHAR(4 CHAR), c3 CHAR(4 BYTE));
INSERT INTO char_demo VALUES ('A', 'B', 'C');
SELECT c1, c2, c3, LENGTH(c1) FROM char_demo;
DROP TABLE char_demo;
```

#### NCHAR 数据类型

`NCHAR` 保存定长字符串，并按字符语义计算长度。

##### 语法

```
NCHAR[(size)]
```

##### 语义与长度规范

`NCHAR` 的行为等同于 `CHAR(size CHAR)`。未指定 `size` 时默认为 1。`NCHAR` 不接受 `BYTE` 或 `CHAR` 限定词。`NCHAR(size BYTE)` 会报语法错误。`DESC` 显示为 `CHAR(size CHAR)`。

写入值短于声明长度时，数据库按字符个数填充空格。写入值超过声明长度时报错。

```sql
CREATE TABLE nchar_demo (c1 NCHAR(4));
INSERT INTO nchar_demo VALUES ('AB');
SELECT c1, LENGTH(c1) FROM nchar_demo;
DROP TABLE nchar_demo;
```

##### 示例

```sql
CREATE TABLE nchar_demo (c1 NCHAR(4));
INSERT INTO nchar_demo VALUES ('AB');
SELECT c1 FROM nchar_demo;
DROP TABLE nchar_demo;
```

#### VARCHAR2 数据类型

`VARCHAR2` 保存变长字符串。建表时必须指定 `size`。

##### 语法

```
VARCHAR2(size [BYTE | CHAR]) [CHARACTER SET charset_name] [COLLATE collation_name]
```

`CHAR`、`NCHAR`、`NVARCHAR` 和 `NVARCHAR2` 也可以在类型名后写出 `CHARACTER SET` 和 `COLLATE`。字符集名可以写成 `UTF8` 或 `GBK`，也可以写成字符串。排序规则名可以写成 `UTF8_BIN` 或 `UTF8_GENERAL_CI`，也可以写成字符串。

##### 长度语义

- 必须指定 `size`。省略 `size` 会报错。
- `BYTE` 表示最大字节数，是默认语义。
- `CHAR` 表示最大字符数。
- `size` 最小为 1，最大为 8000。

```sql
CREATE TABLE vc_demo (
  c1 VARCHAR2(4),
  c2 VARCHAR2(4 CHAR),
  c3 VARCHAR2(4 BYTE)
);
DROP TABLE vc_demo;
```

```sql
CREATE TABLE vc_cs (
  c1 VARCHAR2(20) CHARACTER SET UTF8,
  c2 VARCHAR2(20) CHARACTER SET UTF8 COLLATE UTF8_GENERAL_CI
);
INSERT INTO vc_cs VALUES ('A', 'B');
SELECT c1, c2 FROM vc_cs;
DROP TABLE vc_cs;
```

##### 存储与比较

数据库按写入内容原样保存 `VARCHAR2` 值，不做空格填充。写入值超过声明长度时报错。

`VARCHAR2` 使用非填充比较语义。`'A'` 与 `'A   '` 不相等。较短值与较长值前面字符都相同时，较长的值更大。

```sql
CREATE TABLE vc_cmp (c VARCHAR2(4));
INSERT INTO vc_cmp VALUES ('A');
SELECT 1 FROM vc_cmp WHERE c = 'A';
SELECT 1 FROM vc_cmp WHERE c = 'A   ';
DROP TABLE vc_cmp;
```

第一条条件成立，第二条条件不成立。

##### 字符语义下的容量

`VARCHAR2(n CHAR)` 限制字符个数。绝对上限仍是 8000 字节。`VARCHAR2(4 CHAR)` 可以保存 4 个汉字，不能保存 5 个汉字。

```sql
CREATE TABLE vc_cs (c VARCHAR2(4 CHAR));
INSERT INTO vc_cs VALUES ('中中中中');
INSERT INTO vc_cs VALUES ('中中中中中');
DROP TABLE vc_cs;
```

##### 示例

```sql
CREATE TABLE varchar2_demo (c1 VARCHAR2(4), c2 VARCHAR2(4 CHAR), c3 VARCHAR2(4 BYTE));
INSERT INTO varchar2_demo VALUES ('AB', 'CD', 'EF');
SELECT c1, c2, c3 FROM varchar2_demo;
DROP TABLE varchar2_demo;
```

#### VARCHAR 数据类型

`VARCHAR` 保存变长字符串，用法与 `VARCHAR2` 兼容。新代码优先使用 `VARCHAR2`。

##### 语法

```
VARCHAR(size)
```

##### 语义

`VARCHAR` 必须指定长度，存储和比较规则与 `VARCHAR2` 相同。

##### 示例

```sql
CREATE TABLE varchar_demo (c1 VARCHAR(4));
INSERT INTO varchar_demo VALUES ('AB');
SELECT c1 FROM varchar_demo;
DROP TABLE varchar_demo;
```

#### NVARCHAR2 数据类型

`NVARCHAR2` 保存变长字符串，并按字符语义计算长度。

##### 语法

```
NVARCHAR2(size)
```

##### 语义与长度规范

`NVARCHAR2` 必须指定 `size`，行为等同于 `VARCHAR2(size CHAR)`。数据库按写入内容原样保存，不做空格填充。比较时使用非填充语义。`DESC` 显示为 `VARCHAR(size CHAR)`。

`NVARCHAR2` 不接受 `BYTE` 或 `CHAR` 限定词。

##### 示例

```sql
CREATE TABLE nvarchar2_demo (c1 NVARCHAR2(4));
INSERT INTO nvarchar2_demo VALUES ('AB');
SELECT c1, LENGTH(c1) FROM nvarchar2_demo;
DROP TABLE nvarchar2_demo;
```

### 数值数据类型

数值数据类型保存零、正数、负数，以及二进制浮点类型中的无穷和非数值。数值字面量写法见 [字面量](literals.md)。

本章描述下列类型和规则：

- `NUMBER`
- `NUMBER2`
- `FLOAT`
- 整数类型：`TINYINT`、`SMALLINT`、`INTEGER`、`BIGINT` 以及对应的二进制整数名
- 无符号整数类型：`UINT`、`BINARY_UINT32` 以及对应别名
- 二进制浮点数：`BINARY_FLOAT`、`BINARY_DOUBLE`
- 数值优先级

`INTEGER`、`DECIMAL`、`REAL` 等 ANSI 类型名见 [ANSI 兼容数据类型](#ansi-兼容数据类型)。

#### NUMBER 数据类型

`NUMBER` 保存精确数值。未指定精度和标度时，按可变精度保存输入值。

##### 语法

```
NUMBER[(precision [, scale])]
```

##### 精度与标度

- `precision` 是有效十进制位数，取值 1 到 38。
- `scale` 是小数点到最低有效位的位数，取值 -84 到 127。
- 只写 `NUMBER(p)` 时，标度为 0，等价于 `NUMBER(p, 0)`。
- 精度或标度超出范围时报错。

正标度表示小数点右侧的位数。负标度表示向小数点左侧舍入。例如 `NUMBER(6, -2)` 把数值舍入到百位。

标度可以大于精度。此时精度表示小数点右侧最多保留的有效位数，并且小数点后第一位必须为 0。例如 `NUMBER(4, 5)` 可以保存 `.01234`。

##### 舍入与溢出

指定精度和标度后：

- 输入值的整数部分超过精度允许范围时，语句报错。
- 输入值的小数位数超过标度时，按标度四舍五入。
- 指定精度和标度不会把所有值变成固定显示宽度。

| 实际值 | 列定义 | 存储结果 |
| --- | --- | --- |
| `123.89` | `NUMBER` | `123.89` |
| `123.89` | `NUMBER(3)` | `124` |
| `123.89` | `NUMBER(5, 2)` | `123.89` |
| `123.89` | `NUMBER(6, 1)` | `123.9` |
| `123.89` | `NUMBER(6, -2)` | `100` |
| `.01234` | `NUMBER(4, 5)` | `.01234` |
| `.0000012` | `NUMBER(2, 7)` | `.0000012` |

```sql
CREATE TABLE number_round (
  c1 NUMBER,
  c2 NUMBER(3),
  c3 NUMBER(5, 2),
  c4 NUMBER(6, 1),
  c5 NUMBER(6, -2),
  c6 NUMBER(4, 5)
);
INSERT INTO number_round VALUES (123.89, 123.89, 123.89, 123.89, 123.89, 0.01234);
SELECT * FROM number_round;
INSERT INTO number_round(c2) VALUES (1234);
DROP TABLE number_round;
```

最后一条插入因超出 `NUMBER(3)` 的精度而失败。

##### 建议

对金额、数量等需要约束的列，同时指定精度和标度。未指定精度的 `NUMBER` 适合保存中间计算结果。

##### 示例

```sql
CREATE TABLE number_demo (c1 NUMBER, c2 NUMBER(10), c3 NUMBER(10, 2));
INSERT INTO number_demo VALUES (1, 100, 12.34);
SELECT c1, c2, c3 FROM number_demo;
DROP TABLE number_demo;
```

#### FLOAT 数据类型

在 A 兼容模式下，`FLOAT(p)` 使用二进制精度。`p` 的取值范围是 1 到 126。`FLOAT(127)` 会报错。

##### 语法

```
FLOAT[(p)]
```

##### 语义

`FLOAT(p)` 按二进制有效位约束数值，内部按 `NUMBER` 保存。`p` 越大，可保留的十进制有效位越多。`FLOAT(10)` 大约对应 4 位十进制有效数字，`FLOAT(53)` 大约对应 16 位十进制有效数字，`FLOAT(126)` 对应 38 位十进制有效数字。`DESC` 把 `FLOAT(p)` 显示为 `NUMBER`，标度为 `-100`。例如 `FLOAT(5)` 显示为 `NUMBER(2, -100)`，`FLOAT(10)` 显示为 `NUMBER(4, -100)`，`FLOAT(53)` 显示为 `NUMBER(16, -100)`，`FLOAT(126)` 显示为 `NUMBER(38, -100)`。

`FLOAT` 与定点 `NUMBER(p, s)` 的差别可以用同一组输入观察：

```sql
CREATE TABLE float_cmp (col1 NUMBER(5, 2), col2 FLOAT(5));
INSERT INTO float_cmp VALUES (1.23, 1.23);
INSERT INTO float_cmp VALUES (123.45, 123.45);
SELECT * FROM float_cmp;
DROP TABLE float_cmp;
```

`NUMBER(5, 2)` 保留两位小数。`FLOAT(5)` 只有 5 个二进制有效位，`1.23` 保存为 `1.2`，`123.45` 保存为 `120`。

未指定精度的 `FLOAT` 按双精度二进制浮点处理，`DESC` 显示为 `BINARY_DOUBLE`。

带两个参数的 `FLOAT(p, s)` 按标度舍入，行为接近定点小数。`FLOAT(10, 2)` 写入 `1.239` 后读出 `1.24`。`DESC` 显示为 `BINARY_DOUBLE`。

##### 示例

```sql
CREATE TABLE float_demo (c1 FLOAT, c2 FLOAT(10));
INSERT INTO float_demo VALUES (1.25, 2.5);
DESC float_demo;
SELECT * FROM float_demo;
DROP TABLE float_demo;
```

`DESC float_demo` 中，`c1` 显示为 `BINARY_DOUBLE`，`c2` 显示为 `NUMBER(4, -100)`。

#### 二进制浮点数

二进制浮点数的小数点可以出现在任意位置，也可以没有小数点。数值后面可以带指数。二进制浮点不使用标度，因为小数点后的位数不受标度限制。

`NUMBER` 按十进制精度保存。`BINARY_FLOAT` 和 `BINARY_DOUBLE` 按二进制精度保存，因此不能精确表示所有十进制小数。例如 `0.1` 在二进制浮点中是近似值。金额等需要精确十进制的数据使用 `NUMBER`。

##### BINARY_FLOAT

`BINARY_FLOAT` 是 32 位单精度二进制浮点数。`DESC` 显示为 `BINARY_DOUBLE`。

```
BINARY_FLOAT
```

##### BINARY_DOUBLE

`BINARY_DOUBLE` 是 64 位双精度二进制浮点数。

```
BINARY_DOUBLE
```

这两类类型支持特殊值：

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

查询分别返回 `nan` 和 `inf`。

```sql
CREATE TABLE binary_float_demo (c1 BINARY_FLOAT, c2 BINARY_DOUBLE);
INSERT INTO binary_float_demo VALUES (1.25, 2.5);
SELECT * FROM binary_float_demo;
DESC binary_float_demo;
DROP TABLE binary_float_demo;
```

`DESC binary_float_demo` 中，`c1` 和 `c2` 都显示为 `BINARY_DOUBLE`。

##### 二进制浮点比较

比较二进制浮点值时，普通数值和无穷按大小比较。非数值与自身做相等比较时，结果为假。需要替换非数值时，使用 [NANVL](../functions/nanvl.md)。比较条件写法见 [比较条件](../conditions/comparison_conditions.md#浮点比较条件)。

#### 数值优先级

同一运算中出现多种数值类型时，按下列优先级决定结果类型：

1. `BINARY_DOUBLE`
2. `BINARY_FLOAT`
3. `NUMBER`

只要有一个操作数是 `BINARY_DOUBLE`，其他操作数先转换为 `BINARY_DOUBLE`。没有 `BINARY_DOUBLE` 但有 `BINARY_FLOAT` 时，其他操作数先转换为 `BINARY_FLOAT`。否则转换为 `NUMBER`。

如果需要的隐式转换失败，运算失败。数值类型的优先级低于日期时间类型，高于字符类型和其他类型。

#### 限制

- `NUMBER` 精度必须在 1 到 38 之间。
- `NUMBER` 标度必须在 -84 到 127 之间。
- A 兼容模式下 `FLOAT(p)` 的 `p` 必须在 1 到 126 之间。
- 不要用二进制浮点类型保存需要精确相等比较的金额。

#### NUMBER2 数据类型

`NUMBER2` 保存精确数值，精度和标度写法与 `NUMBER` 相同。未指定精度和标度时，按可变精度保存输入值。

```
NUMBER2[(precision [, scale])]
```

```sql
CREATE TABLE number2_demo (c1 NUMBER2, c2 NUMBER2(10, 2));
INSERT INTO number2_demo VALUES (12.34, 12.34);
SELECT c1, c2 FROM number2_demo;
DROP TABLE number2_demo;
```

#### 整数数据类型

`TINYINT`、`SMALLINT`、`INTEGER`、`INT`、`SHORT` 和 `BINARY_INTEGER` 按 32 位有符号整数保存。`BIGINT` 和 `BINARY_BIGINT` 按 64 位有符号整数保存。

这些类型名后面可以写 `SIGNED`，含义与省略 `SIGNED` 相同。`INT SIGNED`、`INTEGER SIGNED`、`SMALLINT SIGNED`、`TINYINT SIGNED`、`SHORT SIGNED`、`BINARY_INTEGER SIGNED`、`BIGINT SIGNED` 和 `BINARY_BIGINT SIGNED` 都可以作为列类型。

```sql
CREATE TABLE int_demo (
  c1 TINYINT,
  c2 SMALLINT,
  c3 INTEGER,
  c4 BIGINT,
  c5 BINARY_INTEGER,
  c6 BINARY_BIGINT
);
INSERT INTO int_demo VALUES (1, 2, 3, 4, 5, 6);
SELECT * FROM int_demo;
DROP TABLE int_demo;
```

```sql
CREATE TABLE int_signed_demo (
  c1 INT SIGNED,
  c2 INTEGER SIGNED,
  c3 BIGINT SIGNED
);
INSERT INTO int_signed_demo VALUES (-1, -2, -3);
SELECT c1, c2, c3 FROM int_signed_demo;
DROP TABLE int_signed_demo;
```

#### SERIAL 数据类型

`SERIAL` 把列声明为自增列。该列必须是主键或唯一索引。插入时可以省略该列，也可以写出 `DEFAULT`，数据库生成下一个值。`DESC` 显示为 `BINARY_BIGINT`。建表和自增起始值写法见 [CREATE TABLE](../statements/create_table.md)。

```sql
CREATE TABLE serial_demo (id SERIAL PRIMARY KEY, name VARCHAR2(20));
INSERT INTO serial_demo (name) VALUES ('A');
INSERT INTO serial_demo (name) VALUES ('B');
SELECT id, name FROM serial_demo ORDER BY id;
DROP TABLE serial_demo;
```

#### 无符号整数数据类型

`UINT`、`UINTEGER`、`USMALLINT`、`UTINYINT`、`USHORT` 和 `BINARY_UINT32` 按 32 位无符号整数保存。`DESC` 显示为 `BINARY_UINT32`。

`INT`、`INTEGER`、`SMALLINT`、`TINYINT`、`SHORT` 和 `BINARY_INTEGER` 后面可以写 `UNSIGNED`。`INT UNSIGNED` 与 `UINT` 保存同类值。无符号整数不能写入负数。

```sql
CREATE TABLE uint_demo (c1 UINT, c2 USMALLINT, c3 UTINYINT, c4 UINTEGER, c5 USHORT);
INSERT INTO uint_demo VALUES (1, 2, 3, 4, 5);
SELECT * FROM uint_demo;
DROP TABLE uint_demo;
```

```sql
CREATE TABLE uint_postfix_demo (
  c1 INT UNSIGNED,
  c2 INTEGER UNSIGNED,
  c3 SMALLINT UNSIGNED,
  c4 TINYINT UNSIGNED,
  c5 SHORT UNSIGNED,
  c6 BINARY_INTEGER UNSIGNED
);
INSERT INTO uint_postfix_demo VALUES (1, 2, 3, 4, 5, 6);
SELECT c1, c2, c3, c4, c5, c6 FROM uint_postfix_demo;
DROP TABLE uint_postfix_demo;
```

### LONG 数据类型

不要在新表中创建 `LONG` 列。长文本优先使用 `CLOB`。`LONG` 只用于兼容历史表结构。

`LONG` 保存变长字符串。它与 `VARCHAR2` 有相近之处，可用于保存较长文本。`LONG` 字面量按文本字面量书写。

`LONG` 按 `CLOB` 保存，`DESC` 显示为 `CLOB`。

#### 可用位置

`LONG` 列可以出现在下列位置：

- `SELECT` 选择列表
- `UPDATE` 的 `SET` 子句
- `INSERT` 的 `VALUES` 子句

```sql
CREATE TABLE long_demo (c1 LONG);
INSERT INTO long_demo VALUES ('text');
SELECT c1 FROM long_demo;
DROP TABLE long_demo;
```

#### 限制

`LONG` 列有下列用法：

- 一张表可以包含多个 `LONG` 列。
- `WHERE` 中可以比较 `LONG` 列。

仍建议遵守下列用法：

- 新应用不要再新增 `LONG` 列。
- 需要排序、分组、建立索引或参与集合运算的文本，使用 `VARCHAR2` 或 `CLOB`。
- 需要在表达式和函数中反复处理的文本，使用 `VARCHAR2` 或 `CLOB`。

```sql
CREATE TABLE long_demo (c1 LONG);
INSERT INTO long_demo VALUES ('text');
SELECT c1 FROM long_demo WHERE c1 = 'text';
DROP TABLE long_demo;
```

大对象与 `LONG` 的差别见 [大对象数据类型](#大对象数据类型)。

### 日期时间和间隔数据类型

日期时间类型保存日期和时刻。间隔类型保存两个日期时间值之间的时间长度。日期时间和间隔都由若干字段组成，字段取值决定整个值。

`DATETIME` 是日期时间类型名，`DESC` 显示为 `DATE`。写入和查询规则与 `DATE` 相同。

```sql
CREATE TABLE datetime_demo (c1 DATETIME);
INSERT INTO datetime_demo VALUES (DATE '2020-03-08');
SELECT c1 FROM datetime_demo;
DROP TABLE datetime_demo;
```

可用 `DBTIMEZONE` 和 `SESSIONTIMEZONE` 查看数据库时区和会话时区。

```sql
SELECT DBTIMEZONE, SESSIONTIMEZONE FROM SYS_DUMMY;
```

字面量写法见 [字面量](literals.md)。格式模型见 [格式模型](format_models.md)。

#### 日期时间字段

| 字段 | 日期时间有效值 | 间隔有效值 |
| --- | --- | --- |
| `YEAR` | 由具体类型和输入格式决定 | 受年精度限制的整数 |
| `MONTH` | 01 到 12 | 0 到 11 |
| `DAY` | 01 到 31，并受月份和闰年限制 | 受日精度限制的整数 |
| `HOUR` | 00 到 23 | 0 到 23 |
| `MINUTE` | 00 到 59 | 0 到 59 |
| `SECOND` | 00 到 59，时间戳还可带小数秒 | 0 到 59，可带小数秒 |
| `TIMEZONE_HOUR` / `TIMEZONE_MINUTE` | 仅 `TIMESTAMP WITH TIME ZONE` 使用 | 不适用 |

#### DATE 数据类型

`DATE` 保存年、月、日、时、分、秒。它不保存小数秒，也不保存时区。

##### 语法

```
DATE
```

##### 语义

每个 `DATE` 值都包含日期和时间两部分。即使只写入日期，时间部分也会保存为 `00:00:00`。

默认显示格式由会话参数 `NLS_DATE_FORMAT` 决定。默认格式为 `YYYY-MM-DD HH24:MI:SS`。

```sql
SELECT SYSDATE FROM SYS_DUMMY;
SELECT DATE '2020-03-08' FROM SYS_DUMMY;
SELECT TO_CHAR(DATE '2020-03-08', 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

`DATE '2020-03-08'` 的时间部分为 `00:00:00`。需要连续天数时，使用两个 `DATE` 相减得到的天数。

##### 缺省字段

用 `TO_DATE` 转换时，如果格式模型省略了部分字段，数据库按下列规则补齐：

- 缺少年：使用当前年。
- 缺少月：使用当前月。
- 缺少日：使用当月 1 日。
- 缺少时、分、秒：全部为 0。

```sql
SELECT TO_DATE('2009', 'YYYY') FROM SYS_DUMMY;
```

在 12 月执行时，结果为当年 12 月 1 日 `00:00:00`。

##### 查询注意

`DATE` 列包含时间。如果列中保存了非零点时间，`WHERE date_col = DATE '2020-03-08'` 只能匹配当天零点。需要按日匹配时，使用范围条件或 `TRUNC`。

```sql
CREATE TABLE date_demo (id INT, c1 DATE);
INSERT INTO date_demo VALUES (1, SYSDATE);
INSERT INTO date_demo VALUES (2, TRUNC(SYSDATE));
SELECT id FROM date_demo WHERE TRUNC(c1) = TRUNC(SYSDATE);
DROP TABLE date_demo;
```

##### 示例

```sql
CREATE TABLE date_demo (c1 DATE);
INSERT INTO date_demo VALUES (DATE '2020-03-08');
INSERT INTO date_demo VALUES (TO_DATE('2020-03-08 12:30:00', 'YYYY-MM-DD HH24:MI:SS'));
SELECT c1 FROM date_demo;
DROP TABLE date_demo;
```

#### TIMESTAMP 数据类型

`TIMESTAMP` 是 `DATE` 的扩展，额外保存小数秒。

##### 语法

```
TIMESTAMP[(fractional_seconds_precision)]
```

##### 语义

`fractional_seconds_precision` 指定 `SECOND` 字段小数部分的位数，取值 0 到 6，默认 6。`TIMESTAMP(9)` 会报错。

默认显示格式由 `NLS_TIMESTAMP_FORMAT` 决定。默认格式为 `YYYY-MM-DD HH24:MI:SS.FF`。

`TIMESTAMP` 不含时区。

##### 示例

```sql
CREATE TABLE ts_demo (c1 TIMESTAMP, c2 TIMESTAMP(0), c3 TIMESTAMP(6));
INSERT INTO ts_demo VALUES (
  TIMESTAMP '2020-03-08 12:30:00.123456',
  TIMESTAMP '2020-03-08 12:30:00.123456',
  TIMESTAMP '2020-03-08 12:30:00.123456'
);
SELECT c1, c2, c3 FROM ts_demo;
DROP TABLE ts_demo;
```

#### TIMESTAMP WITH TIME ZONE 数据类型

`TIMESTAMP WITH TIME ZONE` 在时间戳之外保存时区偏移。时区偏移是本地时间与协调世界时之间的小时和分钟差。

##### 语法

```
TIMESTAMP[(fractional_seconds_precision)] WITH TIME ZONE
```

##### 语义

小数秒精度取值 0 到 6，默认 6。写入时可以给出带偏移的字符串。`TIMESTAMP '...'` 字面量本身不含时区；把不带时区的时间戳写入该列时，数据库按会话时区补齐偏移。

```sql
CREATE TABLE tstz_demo (c1 TIMESTAMP WITH TIME ZONE);
INSERT INTO tstz_demo VALUES ('2020-03-08 12:30:00.123456 +08:00');
INSERT INTO tstz_demo VALUES (TIMESTAMP '2020-03-08 12:30:00.123456');
INSERT INTO tstz_demo VALUES (SYSTIMESTAMP);
SELECT c1 FROM tstz_demo;
DROP TABLE tstz_demo;
```

默认显示格式由 `NLS_TIMESTAMP_TZ_FORMAT` 决定。默认格式为 `YYYY-MM-DD HH24:MI:SS.FF TZH:TZM`。

比较两个带时区的时间戳时，先把它们换算到同一时刻再比较。

##### 限制

带时区的时间戳用字符串写入对应列，或先写入不带时区的时间戳再用 [FROM_TZ](../functions/from_tz.md) 组合时区。`TIMESTAMP` 字面量本身只接受不带时区偏移的时间戳文本。

#### TIMESTAMP WITH LOCAL TIME ZONE 数据类型

`TIMESTAMP WITH LOCAL TIME ZONE` 对时区敏感，但不把时区偏移作为列值的一部分保存。

##### 语法

```
TIMESTAMP[(fractional_seconds_precision)] WITH LOCAL TIME ZONE
```

##### 语义

写入时，数据库把值规范化后保存。读取时，按当前会话时区显示。该类型适合始终按客户端时区展示的时间。

没有单独的 `TIMESTAMP WITH LOCAL TIME ZONE` 字面量。可用 `DATE`、`TIMESTAMP`、字符串或 `SYSTIMESTAMP` 写入。

```sql
CREATE TABLE tsltz_demo (c1 TIMESTAMP WITH LOCAL TIME ZONE);
INSERT INTO tsltz_demo VALUES (SYSTIMESTAMP);
SELECT c1 FROM tsltz_demo;
DROP TABLE tsltz_demo;
```

#### INTERVAL YEAR TO MONTH 数据类型

`INTERVAL YEAR TO MONTH` 用年和月保存一段时间，适合只关心年月差的场景。

##### 语法

```
INTERVAL YEAR[(year_precision)] TO MONTH
```

##### 语义

`year_precision` 是年字段的位数，取值 0 到 4，默认 2。`INTERVAL YEAR(5) TO MONTH` 会报错。月字段取值在规范化后为 0 到 11。

```sql
CREATE TABLE ym_demo (c1 INTERVAL YEAR TO MONTH, c2 INTERVAL YEAR(4) TO MONTH);
INSERT INTO ym_demo VALUES (INTERVAL '1-2' YEAR TO MONTH, INTERVAL '1-2' YEAR TO MONTH);
SELECT c1, c2 FROM ym_demo;
DROP TABLE ym_demo;
```

默认精度下，`c1` 显示为 `+01-02`，`c2` 显示为 `+0001-02`。

#### INTERVAL DAY TO SECOND 数据类型

`INTERVAL DAY TO SECOND` 用日、时、分、秒保存一段时间，适合表示两个时刻之间的精确差。

##### 语法

```
INTERVAL DAY[(day_precision)] TO SECOND[(fractional_seconds_precision)]
```

##### 语义

- `day_precision` 是日字段位数，取值 0 到 7，默认 2。`INTERVAL DAY(9) TO SECOND` 会报错。
- `fractional_seconds_precision` 是小数秒位数，取值 0 到 6，默认 6。

```sql
CREATE TABLE ds_demo (
  c1 INTERVAL DAY TO SECOND,
  c2 INTERVAL DAY(7) TO SECOND(6)
);
INSERT INTO ds_demo VALUES (
  INTERVAL '1 02:03:04' DAY TO SECOND,
  INTERVAL '1 02:03:04.123456' DAY TO SECOND
);
SELECT * FROM ds_demo;
DROP TABLE ds_demo;
```

#### 日期时间和间隔运算

日期时间值可以与数值或间隔做加减。数值在日期运算中表示天数。`SYSDATE + 1` 表示明天，`SYSDATE + (10/1440)` 表示 10 分钟之后。两个 `DATE` 相减得到天数。

```sql
SELECT SYSDATE + 1 FROM SYS_DUMMY;
SELECT DATE '2020-03-08' - DATE '2020-03-07' FROM SYS_DUMMY;
```

日期和间隔相加时，结果按目标月份的实际天数调整。给 `2020-01-31` 加 1 个月，结果为 `2020-02-29`。给日期加若干天后，如果跨过月末，日期进入下一个月。

| 运算 | 结果 |
| --- | --- |
| `DATE + NUMBER` | `DATE` |
| `DATE - DATE` | `NUMBER` |
| `DATE + INTERVAL` | `DATE` |
| `TIMESTAMP - TIMESTAMP` | `INTERVAL` |
| `INTERVAL + INTERVAL` | `INTERVAL` |
| `INTERVAL * NUMBER` | `INTERVAL` |

日期时间值不能相乘或相除。

#### 示例

```sql
CREATE TABLE time_table (
  start_time TIMESTAMP,
  duration_1 INTERVAL DAY(6) TO SECOND(5),
  duration_2 INTERVAL YEAR TO MONTH
);
INSERT INTO time_table VALUES (
  TIMESTAMP '2020-03-08 12:30:00.123456',
  INTERVAL '1 02:03:04.12345' DAY TO SECOND,
  INTERVAL '1-2' YEAR TO MONTH
);
SELECT * FROM time_table;
DROP TABLE time_table;
```

### RAW 和 LONG RAW 数据类型

`RAW` 和 `LONG RAW` 保存二进制字节序列。在客户端与数据库之间传递时，这些值不做字符集转换。`CHAR`、`VARCHAR2` 和 `LONG` 在不同字符集之间传递时会转换。

这类类型适合保存图形、声音、报文或其他按字节解释的数据。

#### RAW 数据类型

`RAW` 保存变长二进制数据，用法类似 `VARCHAR2`，但内容按字节解释。

##### 语法

```
RAW(size)
```

##### 语义

必须指定 `size`。`size` 表示最大字节数，最小为 1，最大为 8000。`RAW(8001)` 会报错。

写入时可以使用 `HEXTORAW` 把十六进制字符串转换成 `RAW`，也可以直接写十六进制字面量 `X'...'` 或 `0x...`。读取时可以使用 `RAWTOHEX` 把 `RAW` 显示为十六进制文本。十六进制字面量写法见 [字面量](literals.md#十六进制字面量)。

把字符值隐式写入 `RAW` 列时，数据库把输入字符解释为十六进制数字。每个十六进制字符对应 4 个二进制位。输入中出现非十六进制字符时报错。

```sql
CREATE TABLE raw_demo (c1 RAW(4));
INSERT INTO raw_demo VALUES (HEXTORAW('A1B2'));
INSERT INTO raw_demo VALUES ('A1B2');
INSERT INTO raw_demo VALUES (X'A1B2');
INSERT INTO raw_demo VALUES (0xa1b2);
SELECT RAWTOHEX(c1), c1 FROM raw_demo;
DROP TABLE raw_demo;
```

##### 比较规则

比较两个 `RAW` 值时，从第一个字节开始逐字节比较。某个位置的字节数值较小的一方更小。前面字节都相同而长度不同时，较短的值更小。

##### 示例

```sql
CREATE TABLE raw_demo (c1 RAW(4));
INSERT INTO raw_demo VALUES (HEXTORAW('A1B2'));
SELECT RAWTOHEX(c1) FROM raw_demo;
DROP TABLE raw_demo;
```

#### LONG RAW 数据类型

`LONG RAW` 保存较长的二进制数据，用于兼容历史表结构。新表优先使用 `BLOB`。

##### 语法

```
LONG RAW
```

##### 语义

在 A 兼容模式下，`LONG RAW` 按二进制大对象处理。`DESC` 显示为 `BLOB`。

```sql
CREATE TABLE long_raw_demo (c1 LONG RAW);
INSERT INTO long_raw_demo VALUES (HEXTORAW('A1B2C3'));
SELECT c1 FROM long_raw_demo;
DROP TABLE long_raw_demo;
```

对 `LONG RAW` 列直接调用 `RAWTOHEX` 会报参数类型错误。需要十六进制文本时，先把值读出，或改用 `RAW` 列并调用 `RAWTOHEX`。

##### 限制

- 新应用不要再新增 `LONG RAW` 列。
- 需要检索、分段读取或事务内更新的二进制数据，使用 `BLOB`。

##### 示例

```sql
CREATE TABLE long_raw_demo (c1 LONG RAW);
DROP TABLE long_raw_demo;
```

#### BINARY 和 VARBINARY 数据类型

`BINARY(size)` 保存定长二进制数据。`VARBINARY(size)` 保存变长二进制数据。两者都必须指定 `size`。写入时可以用 `HEXTORAW` 生成二进制值，也可以直接写十六进制字面量。读取时可用 `RAWTOHEX` 查看十六进制内容。

```sql
CREATE TABLE bin_demo (c1 BINARY(4), c2 VARBINARY(8));
INSERT INTO bin_demo VALUES (HEXTORAW('01020304'), HEXTORAW('AABB'));
INSERT INTO bin_demo VALUES (X'01020304', 0xaabb);
SELECT RAWTOHEX(c1), RAWTOHEX(c2) FROM bin_demo;
DROP TABLE bin_demo;
```

### 大对象数据类型

大对象类型保存超出普通字符列或二进制列长度限制的数据，例如长文本和二进制内容。内部大对象类型是 `CLOB`、`NCLOB`、`BLOB` 和 `IMAGE`。`TEXT`、`LONGTEXT` 按 `CLOB` 保存。`BYTEA` 按 `BLOB` 保存。`MEDIUMBLOB` 和 `LONGBLOB` 按 `IMAGE` 保存。

```sql
CREATE TABLE image_demo (c1 IMAGE, c2 TEXT, c3 BYTEA);
INSERT INTO image_demo VALUES (HEXTORAW('AABB'), 'hello', HEXTORAW('CC'));
SELECT c2 FROM image_demo;
DROP TABLE image_demo;
```

大对象与 `LONG`、`LONG RAW` 的主要差别如下：

- 一张表可以定义多个大对象列。
- 可以通过 SQL 直接插入、查询和更新大对象列。
- 字符大对象可以使用 `LENGTH` 等字符函数。
- 新表应优先使用大对象，而不是 `LONG` 或 `LONG RAW`。

#### CLOB 数据类型

`CLOB` 保存字符大对象，使用数据库字符集。单字节和多字节字符都可以保存。

##### 语法

```
CLOB
```

##### 语义

可以把字符串直接插入 `CLOB` 列。查询时返回字符内容。`LENGTH(clob_col)` 返回字符个数。

```sql
CREATE TABLE clob_demo (c1 CLOB);
INSERT INTO clob_demo VALUES ('hello');
SELECT c1, LENGTH(c1) FROM clob_demo;
DROP TABLE clob_demo;
```

`TO_CLOB` 可以把字符值转换为 `CLOB`。`EMPTY_CLOB` 返回空的 `CLOB` 定位器。

##### 示例

```sql
CREATE TABLE clob_demo (c1 CLOB);
INSERT INTO clob_demo VALUES ('hello');
SELECT c1 FROM clob_demo;
UPDATE clob_demo SET c1 = 'world';
DROP TABLE clob_demo;
```

#### NCLOB 数据类型

`NCLOB` 保存国家字符集大对象。

##### 语法

```
NCLOB
```

##### 语义

`NCLOB` 的用法与 `CLOB` 类似，用于保存需要按国家字符集处理的长文本。可以把字符串直接插入 `NCLOB` 列。`DESC` 显示为 `CLOB`。

##### 示例

```sql
CREATE TABLE nclob_demo (c1 NCLOB);
INSERT INTO nclob_demo VALUES ('hello');
SELECT c1 FROM nclob_demo;
DROP TABLE nclob_demo;
```

#### BLOB 数据类型

`BLOB` 保存二进制大对象。`BLOB` 没有字符集语义，内容按字节解释。

##### 语法

```
BLOB
```

##### 语义

写入 `BLOB` 时，通常先用 `HEXTORAW` 生成二进制值。读取时可用 `TO_CHAR` 查看十六进制内容。`EMPTY_BLOB` 返回空的 `BLOB` 定位器。`TO_BLOB` 可以把 `RAW` 转换为 `BLOB`。对 `BLOB` 列直接调用 `RAWTOHEX` 会报参数类型错误。

`BLOB` 值的修改属于当前事务，可以提交或回滚。

```sql
CREATE TABLE blob_demo (c1 BLOB);
INSERT INTO blob_demo VALUES (HEXTORAW('A1B2'));
SELECT TO_CHAR(c1) FROM blob_demo;
DROP TABLE blob_demo;
```

##### 比较规则

`BLOB` 不能直接出现在普通比较条件中。需要比较二进制内容时，先转换为 `RAW`，或在过程化代码中分段读取后比较。

#### 限制

- 临时表中的 `BLOB` 按 `RAW(8000)` 处理，`CLOB` 按 `VARCHAR(8000)` 处理。
- 外部表列使用普通标量类型。
- 大对象列不能作为普通索引键。
- 集合查询的选择列表不要直接使用大对象列。

### ROWID 数据类型

数据库中的每一行都有地址。堆表中的行地址称为 `ROWID`。可以通过伪列 `ROWID` 查看该地址。查询返回的 `ROWID` 值具有 `ROWID` 数据类型。

伪列的详细用法见 [ROWID 伪列](../pseudocolumns/rowid_pseudocolumn.md)。

#### 语法

```
ROWID
```

#### 语义

`ROWID` 表示一行在表中的位置。查询返回的 `ROWID` 可在同一语句或后续语句中再次用于定位该行。按 `ROWID` 访问单行通常是最快的定位方式。

`ROWID` 以 18 位字符串形式显示。`CHARTOROWID` 可以把合法的 `ROWID` 字符串转换为 `ROWID` 值。

```sql
CREATE TABLE rowid_demo (id INT);
INSERT INTO rowid_demo VALUES (1);
SELECT ROWID, LENGTH(ROWID) FROM rowid_demo;
SELECT * FROM rowid_demo WHERE ROWID = (SELECT ROWID FROM rowid_demo WHERE id = 1);
DROP TABLE rowid_demo;
```

#### 使用场景

- 快速定位单行。
- 在调试或数据整理时标识当前行。
- 把查询得到的 `ROWID` 再用于 `WHERE` 条件。

#### 限制

- 不要把 `ROWID` 当作永久业务主键。删除后重新插入、表重组、导入导出后，`ROWID` 可能变化。
- 删除一行后，数据库可能把该 `ROWID` 分配给后来插入的新行。
- 伪列 `ROWID` 不能插入、更新或删除。

#### 示例

```sql
CREATE TABLE rowid_demo (id INT, name VARCHAR2(20));
INSERT INTO rowid_demo VALUES (1, 'A');
INSERT INTO rowid_demo VALUES (2, 'B');
SELECT ROWID, id, name FROM rowid_demo;
UPDATE rowid_demo SET name = 'A1' WHERE ROWID = (SELECT ROWID FROM rowid_demo WHERE id = 1);
DROP TABLE rowid_demo;
```

## ANSI 兼容数据类型

创建表的 SQL 语句也可以使用 ANSI 类型名。数据库识别这些与内置类型名不同的名称后，把列转换成对应的内置类型，并按内置类型保存数据。`DESC` 显示的是转换后的内部类型。

### ANSI 类型映射

| ANSI 类型 | 内置类型 |
| --- | --- |
| `CHARACTER(n)`、`CHAR(n)` | `CHAR(n BYTE)` |
| `CHARACTER VARYING(n)`、`CHAR VARYING(n)` | `VARCHAR(n BYTE)` |
| `NCHAR(n)` | `CHAR(n CHAR)` |
| `NVARCHAR2(n)` | `VARCHAR(n CHAR)` |
| `NUMERIC[(p, s)]`、`DECIMAL[(p, s)]`、`DEC[(p, s)]` | `NUMBER(p, s)` |
| `INTEGER`、`INT`、`SMALLINT` | 按 32 位整数保存，`DESC` 显示为 `BINARY_INTEGER` |
| `INTEGER SIGNED`、`INT SIGNED`、`SMALLINT SIGNED` | 与对应有符号整数相同 |
| `INTEGER UNSIGNED`、`INT UNSIGNED`、`SMALLINT UNSIGNED` | 32 位无符号整数，`DESC` 显示为 `BINARY_UINT32` |
| `BIGINT` | 64 位整数，`DESC` 显示为 `BINARY_BIGINT` |
| `BIGINT SIGNED` | 与 `BIGINT` 相同 |
| `FLOAT` | 未指定精度时按双精度二进制浮点处理，`DESC` 显示为 `BINARY_DOUBLE` |
| `DOUBLE PRECISION`、`DOUBLE` | 双精度二进制浮点，`DESC` 显示为 `BINARY_DOUBLE` |
| `REAL` | 双精度二进制浮点，`DESC` 显示为 `BINARY_DOUBLE` |

`NUMERIC` 和 `DECIMAL` 只表示定点小数。未指定标度时，标度按 0 处理。

### 字符类型映射

```sql
CREATE TABLE ansi_char (
  c1 CHARACTER(4),
  c2 CHARACTER VARYING(4),
  c3 CHAR VARYING(4)
);
DROP TABLE ansi_char;
```

`DESC` 分别显示 `CHAR(4 BYTE)`、`VARCHAR(4 BYTE)` 和 `VARCHAR(4 BYTE)`。

### 数值类型映射

| ANSI 类型 | 内部类型 |
| --- | --- |
| `NUMERIC[(p, s)]`、`DECIMAL[(p, s)]`、`DEC[(p, s)]` | `NUMBER(p, s)` |
| `INTEGER`、`INT`、`SMALLINT` | 32 位整数，`DESC` 显示为 `BINARY_INTEGER` |
| `INTEGER UNSIGNED`、`INT UNSIGNED`、`SMALLINT UNSIGNED` | 32 位无符号整数，`DESC` 显示为 `BINARY_UINT32` |
| `BIGINT`、`BIGINT SIGNED` | 64 位整数，`DESC` 显示为 `BINARY_BIGINT` |
| `FLOAT` | 未指定精度时按双精度二进制浮点处理，`DESC` 显示为 `BINARY_DOUBLE` |
| `DOUBLE PRECISION`、`DOUBLE` | 双精度二进制浮点，`DESC` 显示为 `BINARY_DOUBLE` |
| `REAL` | 双精度二进制浮点，`DESC` 显示为 `BINARY_DOUBLE` |

```sql
CREATE TABLE ansi_num (
  c1 INTEGER,
  c2 INT,
  c3 SMALLINT,
  c4 DECIMAL(8, 2),
  c5 NUMERIC(8, 2),
  c6 DEC(8, 2),
  c7 REAL,
  c8 DOUBLE PRECISION
);
DROP TABLE ansi_num;
```

`NUMERIC` 和 `DECIMAL` 只表示定点小数。需要二进制浮点时，使用 `BINARY_FLOAT`、`BINARY_DOUBLE`，或在明确精度含义后使用 `FLOAT(p)`。

### 其他可用类型名

除 ANSI 类型名外，建表时还可以使用下列类型名。`DESC` 显示转换后的内部类型。

| 类型名 | 内部类型 |
| --- | --- |
| `DATETIME` | `DATE` |
| `BPCHAR(n)` | `CHAR(n)` |
| `NVARCHAR(n)` | `VARCHAR(n CHAR)` |
| `TEXT`、`LONGTEXT` | `CLOB` |
| `BYTEA` | `BLOB` |
| `MEDIUMBLOB`、`LONGBLOB` | `IMAGE` |
| `SHORT` | `BINARY_INTEGER` |
| `USHORT` | `BINARY_UINT32` |
| `DOUBLE` | `BINARY_DOUBLE` |
| `NUMBER2[(p [, s])]` | `NUMBER2` |
| `BINARY(n)`、`VARBINARY(n)` | 同名二进制类型 |

```sql
CREATE TABLE alias_demo (
  c1 DATETIME,
  c2 NVARCHAR(8),
  c3 TEXT,
  c4 BYTEA,
  c5 BPCHAR(4),
  c6 DOUBLE
);
INSERT INTO alias_demo VALUES (DATE '2020-03-08', 'abc', 'hello', HEXTORAW('AA'), 'ab', 1.5);
SELECT c1, c2, c3, c5, c6 FROM alias_demo;
DROP TABLE alias_demo;
```

### 示例

```sql
CREATE TABLE ansi_demo (
  code CHARACTER(4),
  name CHARACTER VARYING(20),
  qty INTEGER,
  amount DECIMAL(10, 2)
);
INSERT INTO ansi_demo VALUES ('A001', 'widget', 10, 12.50);
SELECT * FROM ansi_demo;
DROP TABLE ansi_demo;
```

## 用户定义类型

用户定义类型以内置数据类型和其他用户定义类型为基础，用来描述应用中的对象结构和行为。使用 `CREATE TYPE` 创建对象类型和集合类型。

创建语法见 [CREATE TYPE](../statements/create_type.md)。

本章说明下列类别：

- 对象类型
- 可变数组
- 嵌套表

用户定义类型的比较规则见 [数据类型比较规则](comparison_rules.md)。对象值、可变数组和嵌套表按各自类型规则处理，不按普通标量列直接比较。

### 对象类型

对象类型用来抽象应用处理的实体，例如订单。对象类型是一种模式对象，包含两类成分：

- 名称，在所属模式中唯一标识该类型。
- 属性，类型可以是内置类型或其他用户定义类型。属性描述实体的结构。

#### 创建

对象类型用 `CREATE TYPE ... AS OBJECT` 创建。

```sql
CREATE OR REPLACE TYPE ty_obj AS OBJECT (id INT, name VARCHAR2(20));
/
DROP TYPE ty_obj;
```

#### 使用范围

对象类型主要用于 PL/SQL 变量、参数和返回值。

### 可变数组

数组是一组有序数据元素。同一数组中的元素类型相同。每个元素有一个下标，对应该元素在数组中的位置。

数组中的元素个数称为数组大小。可变数组的大小可以变化。声明可变数组时必须指定最大长度。

声明可变数组本身不分配业务数据空间。它定义的是一种类型，可用于：

- PL/SQL 变量、参数或函数返回类型
- 在类型已经创建后，作为其他用户定义类型的组成部分

可变数组用于 PL/SQL 变量、参数、返回值，以及作为其他用户定义类型的组成部分。需要按普通关系表列过滤、连接或建索引时，把数据拆成普通关系表。

#### 语法

```
CREATE [OR REPLACE] TYPE [IF NOT EXISTS] type_name AS VARRAY(size) OF element_type
```

PL/SQL 中也可以写：

```
TYPE type_name IS VARRAY(size) OF element_type;
```

#### 语义

可变数组的每个元素有一个从 1 开始的下标。元素个数不能超过声明时给出的 `size`。可变数组适合元素个数有明确上限、并且需要保持顺序的场景。

```sql
DECLARE
  TYPE name_list IS VARRAY(3) OF VARCHAR2(20);
  names name_list := name_list('A', 'B');
BEGIN
  NULL;
END;
/
```

元素个数变化较大时，使用 [嵌套表](#嵌套表)。需要在 SQL 中频繁过滤、连接和建索引的数据，优先拆成普通关系表。

### 嵌套表

嵌套表类型描述一组元素。元素可以是内置类型或用户定义类型。可以把嵌套表看成单列表；如果元素是对象类型，也可以看成多列表。

嵌套表定义本身不分配业务数据空间。它定义的是一种类型，可用于：

- PL/SQL 变量、参数或函数返回类型
- 在类型已经创建后，作为其他用户定义类型的组成部分

#### 语法

```
CREATE [OR REPLACE] TYPE type_name AS TABLE OF element_type
```

PL/SQL 中也可以写：

```
TYPE type_name IS TABLE OF element_type;
```

#### 语义

嵌套表按下标访问元素。可以在声明时用构造器给出初始元素。嵌套表适合元素个数事先不确定的场景。

```sql
CREATE OR REPLACE TYPE ty_demo AS TABLE OF INT;
/
DROP TYPE ty_demo;
```

```sql
DECLARE
  TYPE num_list IS TABLE OF NUMBER;
  nums num_list := num_list(1, 2, 3);
BEGIN
  NULL;
END;
/
```

#### 限制

- 嵌套表主要用于 PL/SQL 变量、参数和返回值。
- 返回嵌套表的函数可以用 `TABLE(CAST(...))` 展开成查询行。见 [SELECT](../statements/select.md)。
- 不要把嵌套表列当作普通标量列来建立索引或参与普通比较。
- 需要保持顺序且元素个数有明确上限时，使用 [可变数组](#可变数组)。

## 布尔数据类型

布尔类型保存真、假或未知。它可以直接出现在条件中。

### BOOLEAN 和 BOOL

#### 语法

```
BOOLEAN | BOOL
```

#### 语义

`BOOLEAN` 和 `BOOL` 可取 `TRUE`、`FALSE` 或 `NULL`。写入 `1` 时按真保存，写入 `0` 时按假保存。查询结果分别显示为 `TRUE` 和 `FALSE`。可以用 `CAST` 或 `CONVERT` 在布尔值与数值、字符之间转换。

在 `WHERE` 子句中可以直接使用布尔列或布尔字面量。

```sql
CREATE TABLE bool_demo (c1 BOOLEAN, c2 BOOL);
INSERT INTO bool_demo VALUES (TRUE, FALSE);
INSERT INTO bool_demo VALUES (1, 0);
SELECT c1, c2 FROM bool_demo WHERE c1;
SELECT 1 FROM SYS_DUMMY WHERE TRUE;
SELECT CAST(1 AS BOOLEAN), CAST(0 AS BOOLEAN), CAST('TRUE' AS BOOLEAN) FROM SYS_DUMMY;
SELECT CAST(1 AS BOOL), CONVERT(1, BOOL) FROM SYS_DUMMY;
SELECT CONVERT(1, BOOLEAN), CONVERT('FALSE', BOOLEAN) FROM SYS_DUMMY;
DROP TABLE bool_demo;
```

#### 与空值的关系

布尔值也可以是 `NULL`，表示未知。`NULL` 不能用 `=` 判断，应使用 `IS NULL`。三值逻辑见 [NULL](nulls.md) 和 [条件](../conditions/conditions.md)。

#### 限制

- 选择列表中的裸比较表达式不能直接作为布尔结果返回。需要显示比较结果时，使用 `CASE`。
- 不要把布尔列与字符 `'TRUE'` 混用，除非已经确认当前会话中的转换结果符合预期。优先写入 `TRUE`、`FALSE`、`1` 或 `0`。

#### 示例

```sql
CREATE TABLE bool_demo (id INT, enabled BOOLEAN);
INSERT INTO bool_demo VALUES (1, TRUE);
INSERT INTO bool_demo VALUES (2, FALSE);
INSERT INTO bool_demo VALUES (3, NULL);
SELECT id FROM bool_demo WHERE enabled;
SELECT id FROM bool_demo WHERE enabled IS NULL;
DROP TABLE bool_demo;
```

## JSON 数据

JSON 文本保存在字符列或 `CLOB` 中，并用 `IS JSON` 约束检查格式。也可以把 JSON 保存为 `JSONB` 列。

### 保存 JSON 文本

#### 语法

```
column_name VARCHAR2(size) CHECK (column_name IS JSON)
```

也可以使用 `CLOB` 保存较长的 JSON 文本，并同样加上 `IS JSON` 约束。

#### 语义

插入或更新时，数据库检查列值是否为合法 JSON 文本。合法对象、数组合法时可以写入。不合法文本会被约束拒绝。

`IS JSON` 也可以直接用在查询条件中。

```sql
SELECT 1 FROM SYS_DUMMY WHERE '{"a":1}' IS JSON;
```

#### 示例

```sql
CREATE TABLE j_purchaseorder (
  id VARCHAR2(32) NOT NULL PRIMARY KEY,
  po_document VARCHAR2(237) CONSTRAINT ensure_json CHECK (po_document IS JSON)
);
INSERT INTO j_purchaseorder VALUES ('1', '{"a":1}');
SELECT po_document FROM j_purchaseorder;
DROP TABLE j_purchaseorder;
```

### JSONB 列

`JSONB` 列保存二进制 JSON 值。插入时可以直接写入 JSON 文本，数据库把它转换成内部格式。`DESC` 显示为 `BLOB`。按路径取值、判断路径是否存在、展开成关系行时，使用 `JSONB_VALUE`、`JSONB_EXISTS`、`JSONB_QUERY`、`JSONB_SET`、`JSONB_MERGEPATCH`、`JSONB_ARRAY_LENGTH` 和 `JSONB_TABLE`。

```sql
CREATE TABLE j_bin (id INT, j JSONB);
INSERT INTO j_bin VALUES (1, '{"a":1}');
SELECT JSONB_VALUE(j, '$.a') FROM j_bin;
DROP TABLE j_bin;
```

### 限制

- JSON 文本的长度受所选字符列或 `CLOB` 限制。
- 需要按 JSON 字段过滤或取值时，使用 [JSON 函数](../functions/single_row_functions.md#json-函数)。
