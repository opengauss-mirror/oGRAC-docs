# Numeric Types

**表 1**  整数类型

| 名称  | 描述  | 存储空间  | 范围  |
| :------------ | :------------ | :------------ | :------------ |
| BINARY_INTEGER  | 存储32位有符号整数  |  4字节   |  -2^31 ~ 2^31 - 1   |
| BINARY_UINT32  | 存储32位无符号整数  |  4字节   |  0 ~ 2^32 - 1   |
| BINARY_BIGINT  | 存储64位有符号整数  | 8字节   |  -2^63 ~ 2^63 - 1   |

示例：

```
-- 创建具有BINARY_INTEGER、BINARY_UINT32、BINARY_BIGINT类型数据的表。
SQL> CREATE TABLE int_type_t2 
(
    a BINARY_INTEGER, 
    b BINARY_UINT32,
    c BINARY_BIGINT
);

-- 插入数据。
SQL> INSERT INTO int_type_t2 VALUES(100, 10, 1000);

-- 查看数据。
SQL> SELECT * FROM int_type_t2;

A            B                                        C
------------ ---------------------------------------- --------------------
100          10                                       1000

1 rows fetched.

-- 删除表。
SQL> DROP TABLE int_type_t2;
```

**表 2** 浮点类型

| 名称  | 描述  | 存储空间  | 范围  |
| :------------ | :------------ | :------------ | :------------ |
| BINARY_DOUBLE  | 存储64位双精度浮点数  |  8字节   |  [-1.79E+308, +1.79E+308]   |

> **说明：**
>
>- 该数据类型是不精确的，意味着一些数值不能精确地转换成内部格式并且是以近似值存储的，因此存储后再把数据打印出来可能有一些差异。如果想用不精确的类型做任何重要的复杂计算，尤其是那些对范围情况（无穷/下溢）严重依赖的事情，应该仔细评估SQL和应用实现，直接拿两个浮点数值进行比较，不一定总是能得到预期的结果。
>- 支持f/d结尾的数字写法，不区分大小写，均表示八字节浮点数，取值范围同BINARY_DOUBLE；普通SQL语句接收以f/d结尾的浮点数由GUC参数use_bison_parser控制，该参数默认值为false。如需使用该语法，需将use_bison_parser设置为true。

示例：

```
-- 创建浮点类型数据的表。
SQL> CREATE TABLE float_type_t2 
(
    a BINARY_DOUBLE
);

-- 插入数据。
SQL> INSERT INTO float_type_t2 VALUES(1234567.89);

SQL> alter system set use_bison_parser = false;

SQL> INSERT INTO float_type_t2 VALUES(1234567.89F);

OG-00636, [1:34]Invalid number 

SQL> alter system set use_bison_parser = true;

SQL> INSERT INTO float_type_t2 VALUES(1234567.89F);
SQL> INSERT INTO float_type_t2 VALUES(1234567.89f);
SQL> INSERT INTO float_type_t2 VALUES(1234567.89D);
SQL> INSERT INTO float_type_t2 VALUES(1234567.89d);

-- 查看数据。
SQL> SELECT * FROM float_type_t2;

A
--------------------
1234567.89
1234567.89
1234567.89
1234567.89
1234567.89

5 rows fetched.

-- 删除表。
SQL> DROP TABLE float_type_t2;
```

**表 3** 高精度数值类型

| 名称  | 描述  | 存储空间  | 范围  |
| :------------ | :------------ | :------------ | :------------ |
| NUMBER/DECIMAL/NUMERIC[(p[,s])]  | 存储高精度浮点数<br>1. p取值范围[1,38]，表示能存储的最大精度<br>2. s取值范围[-84,127]，表示小数点后面有效数字个数，若为负数，则将小数点左边对应个数的数字约掉<br>3. 若不指定p和s，表示不对小数点后面的数值做限制，最大能存储40位有效数字<br>4. 若指定了p且未指定s或指定s=0，表示number类型没有小数部分  |  4~24字节   |  (-1.0E128, 1.0E128)   |

示例：

```
-- 创建不同精度、小数位类型数据的表。
SQL> CREATE TABLE number_type_t2 
(
    a NUMBER, 
    b NUMBER(12),
    c NUMBER(12, 3),
    d NUMBER(12, -2)
);

-- 插入数据。
SQL> INSERT INTO number_type_t2 VALUES(1234567.89, 1234567.89, 1234567.89, 1234567.89);

-- 查看数据。
SQL> SELECT * FROM number_type_t2;

A                                        B                                        C                                        D                                  
---------------------------------------- ---------------------------------------- ---------------------------------------- ----------------------------------------
1234567.89                               1234568                                  1234567.89                               1234600                            

1 rows fetched.

-- 设置参数。
SQL> alter system set use_bison_parser = true;

-- 插入数据。
SQL> INSERT INTO number_type_t2 VALUES(1234567.89f, 1234567.89F, 1234567.89d, 1234567.89D);

-- 查看数据。
SQL> SELECT * FROM number_type_t2;

A                                        B                                        C                                        D                                       
---------------------------------------- ---------------------------------------- ---------------------------------------- ----------------------------------------
1234567.89                               1234568                                  1234567.89                               1234600                                 
1234567.89                               1234568                                  1234567.89                               1234600                                 

2 rows fetched.

-- 删除表。
SQL> DROP TABLE number_type_t2;
```

> **说明：**
>
>- 表4列出了在USE_NATIVE_DATATYPE参数控制下，数据类型关键字实际映射的数据类型。该参数为布尔类型，用于解决不同数据库间的兼容性，区分数值类型的关键字，默认值为TRUE。
>
>- 部分关键字不受USE_NATIVE_DATATYPE参数影响，包括：BINARY_INTEGER、BINARY_BIGINT、BINARY_DOUBLE。

**表 4**  数据类型关键字映射表

| 关键字  | USE_NATIVE_DATATYPE=FALSE时映射的数据类型  | USE_NATIVE_DATATYPE=TRUE时映射的数据类型  |
| :------------ | :------------ | :------------ |
| BIGINT  | NUMBER(38)  | BINARY_BIGINT   |
| DOUBLE  | NUMBER  |  BINARY_DOUBLE   |
| FLOAT  | NUMBER  |  BINARY_DOUBLE   |
| INT/INTEGER  | NUMBER(38)  |  BINARY_INTEGER   |
| UINT/INTEGER UNSIGNED  | NUMBER(38)  |  BINARY_UINT32   |
| REAL  | NUMBER  |  BINARY_DOUBLE   |
| SMALLINT  | NUMBER(38)  |  BINARY_INTEGER   |
| TINYINT  | NUMBER(38)  |  BINARY_INTEGER   |

## A 兼容数值类型（方言 A）

### DEC 与 FLOAT(p)

方言 A 下，`DEC(p[,s])` 可替代 `DECIMAL(p[,s])` 使用。`FLOAT(p)` 的 p 以二进制位计，取值范围为 1~126。类型映射使用 `NUMERIC(max(1, ceil(p*0.30103)))` 计算十进制有效位，scale 未指定；DESC 中显示为 `NUMBER(p',-100)`，其中 p' 为向上取整后的有效位数。

插入或更新数据时，按 p' 位有效数字进行四舍五入，而不是按固定 scale 取整。SHOW CREATE 则保留声明时的原始 p，确保导出的 DDL 可以原样重建，不做精度反规范化。

```sql
SQL> create table float_demo(f10 float(10), f53 float(53), f126 float(126));

Succeed.

SQL> desc float_demo;

Name                                Null?    Type
----------------------------------- -------- ------------------------------------
F10                                          NUMBER(4, -100)
F53                                          NUMBER(16, -100)
F126                                         NUMBER(38, -100)

SQL> show create table float_demo;

CREATE TABLE "FLOAT_DEMO"
(
  "F10" FLOAT(10),
  "F53" FLOAT(53),
  "F126" FLOAT(126)
)

SQL> insert into float_demo values(1.23456789, 123456.789, 9.999);

1 rows affected.

SQL> select * from float_demo;

F10                                      F53                                      F126
---------------------------------------- ---------------------------------------- ----------------------------------------
1.235                                    123456.789                               9.999

1 rows fetched.
```

上例中，`FLOAT(10)` 为 4 位有效数字，因此 `1.23456789` 舍入为 `1.235`；`FLOAT(53)` 为 16 位有效数字，`123456.789` 保持不变；`9.999` 本身只有 4 位有效数字，也保持不变。`FLOAT(127)` 超出支持范围，会报 `precision must between 1 and 126`。

上述映射和舍入规则在 `USE_BISON_PARSER` 与 `USE_NATIVE_DATATYPE` 的四种配置组合下保持一致。`DECIMAL` 的既有精度规则不变。例如，`DECIMAL(38,127)` 仍按 scale 检查精度，插入超出精度的值会报 `OG-00635 Value error: value larger than specified precision`。

### binary_float/binary_double 特殊值

方言 A 支持以下特殊值常量：

| 常量  | 返回值  |
| :------------ | :------------ |
| BINARY_FLOAT_INFINITY  | inf  |
| BINARY_FLOAT_NAN  | nan  |
| BINARY_DOUBLE_INFINITY  | inf  |
| BINARY_DOUBLE_NAN  | nan  |

```sql
SQL> select binary_float_infinity, binary_double_nan;

BINARY_FLOAT_INFINITY BINARY_DOUBLE_NAN
--------------------- --------------------
inf                   nan

1 rows fetched.

SQL> select binary_double_infinity + cast(1 as number);

BINARY_DOUBLE_INFINITY + CAST(1 AS NUMBER)
------------------------------------------
inf

1 rows fetched.
```

如果表中存在同名列，则优先读取列值；只有无法将名称解析为列时，才按上述常量处理。例如：

```sql
SQL> create table special_demo(binary_float_infinity number, binary_double_nan int);

Succeed.

SQL> insert into special_demo values(42, 7);

1 rows affected.

SQL> select binary_float_infinity, binary_double_nan from special_demo;

BINARY_FLOAT_INFINITY BINARY_DOUBLE_NAN
--------------------- --------------------
42                    7

1 rows fetched.
```
