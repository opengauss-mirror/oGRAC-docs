# 单行函数

单行函数对查询表或视图的每一行返回一个结果。这类函数可以出现在选择列表、`WHERE` 子句、`START WITH` 和 `CONNECT BY` 子句，以及 `HAVING` 子句中。

本页按参数类型和返回值类型列出单行函数。各函数的语法、参数和限制见对应函数页。

## 数值函数

数值函数接受数值输入并返回数值。参数可以是数值类型，或能隐式转换为数值的类型。除特别说明外，参数为 `NULL` 时返回 `NULL`。

三角函数的参数和返回值使用弧度。

数值函数如下：

- [ABS](abs.md)
- [ACOS](acos.md)
- [ASIN](asin.md)
- [ATAN](atan.md)
- [ATAN2](atan2.md)
- [BITAND](bitand.md)
- [BITOR](bitor.md)
- [BITXOR](bitxor.md)
- [CEIL](ceil.md)
- [COS](cos.md)
- [COSH](cosh.md)
- [EXP](exp.md)
- [FLOOR](floor.md)
- [LN](ln.md)
- [LOG](log.md)
- [MOD](mod.md)
- [NANVL](nanvl.md)
- [PI](pi.md)
- [POWER](power.md)
- [RADIANS](radians.md)
- [RAND](rand.md)
- [REMAINDER](remainder.md)
- [ROUND (number)](round_number.md)
- [SIGN](sign.md)
- [SIN](sin.md)
- [SINH](sinh.md)
- [SQRT](sqrt.md)
- [TAN](tan.md)
- [TANH](tanh.md)
- [TRUNC (number)](trunc_number.md)

```sql
SELECT ABS(-15), CEIL(3.2), FLOOR(3.8), ROUND(3.1415, 2) FROM SYS_DUMMY;
SELECT MOD(11, 4), POWER(2, 3), SQRT(144) FROM SYS_DUMMY;
SELECT SIN(0), COS(0), TAN(0) FROM SYS_DUMMY;
SELECT LN(1), LOG(10, 100), EXP(1) FROM SYS_DUMMY;
```

## 返回字符值的字符函数

返回字符值的字符函数接受字符参数，并返回字符值。除非函数页另有说明：

- 输入参数是 `CHAR` 或 `VARCHAR2` 时，返回值是 `VARCHAR2`。

- 输入参数是 `NCHAR` 或 `NVARCHAR2` 时，返回值是 `NVARCHAR2`。

返回值长度受返回数据类型最大长度限制。当前字符类型最大长度为 8000。

字符长度默认按字符计算。需要按字节计算时，使用名称以 `B` 结尾的函数，例如 `SUBSTRB`。

除特别说明外，参数为 `NULL` 时返回 `NULL`。

返回字符值的字符函数如下：

- [CHAR](char.md)
- [CHR](chr.md)
- [CONCAT](concat.md)
- [CONCAT_WS](concat_ws.md)
- [HEX](hex.md)
- [INITCAP](initcap.md)
- [INSERT](insert.md)
- [LEFT](left.md)
- [LOWER](lower.md)
- [LPAD](lpad.md)
- [LTRIM](ltrim.md)
- [NCHR](nchr.md)
- [REGEXP_REPLACE](regexp_replace.md)
- [REGEXP_SUBSTR](regexp_substr.md)
- [REPEAT](repeat.md)
- [REPLACE](replace.md)
- [REVERSE](reverse.md)
- [RIGHT](right.md)
- [RPAD](rpad.md)
- [RTRIM](rtrim.md)
- [SOUNDEX](soundex.md)
- [SPACE](space.md)
- [SUBSTR](substr.md)
- [SUBSTRB](substrb.md)
- [SUBSTRING](substring.md)
- [SUBSTRING_INDEX](substring_index.md)
- [UNHEX](unhex.md)
- [TRANSLATE](translate.md)
- [TRIM](trim.md)
- [UPPER](upper.md)

```sql
SELECT UPPER('abc'), LOWER('ABC'), INITCAP('hello world') FROM SYS_DUMMY;
SELECT SUBSTR('abcdef', 2, 3), SUBSTRB('abcdef', 2, 3) FROM SYS_DUMMY;
SELECT TRIM('  abc  '), LPAD('ab', 5, '*') FROM SYS_DUMMY;
SELECT CONCAT('Hello', 'World'), REPLACE('abc', 'b', 'x') FROM SYS_DUMMY;
```

## 返回数值的字符函数

返回数值的字符函数可以接受任何字符数据类型作为参数，并返回数值。

字符长度默认按字符计算。需要按字节计算时，使用名称以 `B` 结尾的函数。

除特别说明外，参数为 `NULL` 时返回 `NULL`。

返回数值的字符函数如下：

- [ASCII](ascii.md)
- [CHAR_LENGTH](char_length.md)
- [FIND_IN_SET](find_in_set.md)
- [INSTR](instr.md)
- [INSTRB](instrb.md)
- [LENGTH](length.md)
- [LENGTHB](lengthb.md)
- [LOCATE](locate.md)
- [REGEXP_COUNT](regexp_count.md)
- [REGEXP_INSTR](regexp_instr.md)

```sql
SELECT LENGTH('abcdef'), INSTR('abcdef', 'cd') FROM SYS_DUMMY;
SELECT LENGTH('中'), LENGTHB('中') FROM SYS_DUMMY;
SELECT ASCII('A'), INSTRB('abcdef', 'cd') FROM SYS_DUMMY;
SELECT REGEXP_COUNT('a1b2', '[0-9]'), REGEXP_INSTR('abc123', '[0-9]') FROM SYS_DUMMY;
```

## 日期时间函数

日期时间函数处理日期、时间戳和间隔值。可用类型包括 `DATE`、`TIMESTAMP`、`TIMESTAMP WITH TIME ZONE`、`TIMESTAMP WITH LOCAL TIME ZONE`、`INTERVAL DAY TO SECOND` 和 `INTERVAL YEAR TO MONTH`。

一部分函数按 `DATE` 设计，例如 `ADD_MONTHS`、`CURRENT_DATE`、`LAST_DAY` 和 `NEXT_DAY`。如果给这些函数传入时间戳，数据库会先把输入转换成 `DATE`，再返回 `DATE`。例外是 `MONTHS_BETWEEN`，它返回数值；以及 `ROUND` 和 `TRUNC`，它们按函数页说明处理日期值。

其余日期时间函数可以接受日期、时间戳或间隔，并返回这三类值之一。

返回当前系统日期时间信息的函数，例如 `SYSDATE`、`SYSTIMESTAMP`、`CURRENT_TIMESTAMP`，在一条 SQL 语句中只计算一次，无论该语句引用它们多少次。

除特别说明外，参数为 `NULL` 时返回 `NULL`。

日期时间函数如下：

- [ADD_MONTHS](add_months.md)
- [CURDATE](curdate.md)
- [CURRENT_DATE](current_date.md)
- [CURRENT_TIMESTAMP](current_timestamp.md)
- [DBTIMEZONE](dbtimezone.md)
- [EXTRACT (datetime)](extract_datetime.md)
- [FROM_TZ](from_tz.md)
- [FROM_UNIXTIME](from_unixtime.md)
- [GETUTCDATE](getutcdate.md)
- [LAST_DAY](last_day.md)
- [LOCALTIMESTAMP](localtimestamp.md)
- [MONTHS_BETWEEN](months_between.md)
- [NEXT_DAY](next_day.md)
- [NOW](now.md)
- [NUMTODSINTERVAL](numtodsinterval.md)
- [NUMTOYMINTERVAL](numtoyminterval.md)
- [ROUND (date)](round_date.md)
- [SESSIONTIMEZONE](sessiontimezone.md)
- [SYS_EXTRACT_UTC](sys_extract_utc.md)
- [SYSDATE](sysdate.md)
- [SYSTIMESTAMP](systimestamp.md)
- [TIMESTAMPADD](timestampadd.md)
- [TIMESTAMPDIFF](timestampdiff.md)
- [TO_CHAR (datetime)](to_char_datetime.md)
- [TO_CHAR (interval)](to_char_interval.md)
- [TO_DSINTERVAL](to_dsinterval.md)
- [TO_TIMESTAMP](to_timestamp.md)
- [TO_YMINTERVAL](to_yminterval.md)
- [TRUNC (date)](trunc_date.md)
- [UNIX_TIMESTAMP](unix_timestamp.md)
- [UTC_DATE](utc_date.md)
- [UTC_TIMESTAMP](utc_timestamp.md)

```sql
SELECT SYSDATE, CURRENT_DATE, SYSTIMESTAMP FROM SYS_DUMMY;
SELECT ADD_MONTHS(DATE '2020-01-31', 1) FROM SYS_DUMMY;
SELECT LAST_DAY(DATE '2020-02-01') FROM SYS_DUMMY;
SELECT EXTRACT(YEAR FROM DATE '2020-03-08') FROM SYS_DUMMY;
SELECT MONTHS_BETWEEN(DATE '2020-03-08', DATE '2020-01-08') FROM SYS_DUMMY;
SELECT NUMTODSINTERVAL(1, 'DAY'), NUMTOYMINTERVAL(1, 'MONTH') FROM SYS_DUMMY;
```

## 一般比较函数

一般比较函数从一组值中确定最大值或最小值。参数类型应兼容。字符比较按字符比较规则进行。详见 [数据类型比较规则](../basic_elements/comparison_rules.md)。

一般比较函数如下：

- [GREATEST](greatest.md)
- [LEAST](least.md)

任一参数为 `NULL` 时，这两个函数返回 `NULL`。使用前应先用 `NVL` 处理空值。

```sql
SELECT GREATEST(1, 3, 2) FROM SYS_DUMMY;
SELECT LEAST('b', 'a', 'c') FROM SYS_DUMMY;
SELECT GREATEST(DATE '2020-03-08', DATE '2020-03-09') FROM SYS_DUMMY;
SELECT GREATEST(1, NULL, 3) FROM SYS_DUMMY;
```

## 转换函数

转换函数把一种数据类型的值转换成另一种数据类型。函数名通常遵循“源类型 `TO` 目标类型”的约定。建议在类型可能不一致时显式转换，不要依赖隐式转换。隐式转换规则见 [数据类型比较规则](../basic_elements/comparison_rules.md#数据转换)。

转换函数如下：

- [ASCIISTR](asciistr.md)
- [BIN2HEX](bin2hex.md)
- [CAST](cast.md)
- [CHARTOROWID](chartorowid.md)
- [CONVERT](convert.md)
- [HEX2BIN](hex2bin.md)
- [HEXTORAW](hextoraw.md)
- [NUMTODSINTERVAL](numtodsinterval.md)
- [NUMTOYMINTERVAL](numtoyminterval.md)
- [RAWTOHEX](rawtohex.md)
- [ROWIDTOCHAR](rowidtochar.md)
- [ROWIDTONCHAR](rowidtonchar.md)
- [TO_BIGINT](to_bigint.md)
- [TO_BINARY_DOUBLE](to_binary_double.md)
- [TO_BINARY_FLOAT](to_binary_float.md)
- [TO_BLOB](to_blob.md)
- [TO_CHAR (character)](to_char_character.md)
- [TO_CHAR (datetime)](to_char_datetime.md)
- [TO_CHAR (number)](to_char_number.md)
- [TO_CLOB](to_clob.md)
- [TO_DATE](to_date.md)
- [TO_DSINTERVAL](to_dsinterval.md)
- [TO_INT](to_int.md)
- [TO_MULTI_BYTE](to_multi_byte.md)
- [TO_NCHAR (character)](to_nchar_character.md)
- [TO_NCHAR (datetime)](to_nchar_datetime.md)
- [TO_NCHAR (interval)](to_nchar_interval.md)
- [TO_NCHAR (number)](to_nchar_number.md)
- [TO_NUMBER](to_number.md)
- [TO_SINGLE_BYTE](to_single_byte.md)
- [TO_TIMESTAMP](to_timestamp.md)
- [TO_YMINTERVAL](to_yminterval.md)

`CHARTOROWID` 可以把合法的 `ROWID` 字符串转换成 `ROWID` 值。`ROWIDTOCHAR` 可以把 `ROWID` 值转换成 18 位字符串。输入必须符合当前 `ROWID` 格式。

```sql
SELECT CAST('123' AS NUMBER) FROM SYS_DUMMY;
SELECT TO_NUMBER('123.45') FROM SYS_DUMMY;
SELECT TO_DATE('2020-03-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_CHAR(SYSDATE, 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT HEXTORAW('A1B2'), RAWTOHEX(HEXTORAW('A1B2')) FROM SYS_DUMMY;
SELECT TO_BINARY_FLOAT('3.5'), TO_BINARY_DOUBLE('3.5') FROM SYS_DUMMY;
SELECT ASCIISTR('ABC'), TO_SINGLE_BYTE('ABC'), TO_MULTI_BYTE('ABC') FROM SYS_DUMMY;
```

## 大对象函数

大对象函数处理大对象。大对象函数用于创建空的 LOB 定位器，便于后续写入大对象列。

大对象函数如下：

- [EMPTY_BLOB, EMPTY_CLOB](empty_blob_empty_clob.md)

大对象与字符、二进制值之间的转换见本页 [转换函数](#转换函数) 中的 `TO_BLOB` 和 `TO_CLOB`。

```sql
SELECT EMPTY_CLOB(), EMPTY_BLOB() FROM SYS_DUMMY;

CREATE TABLE lob_func_demo (c CLOB);
INSERT INTO lob_func_demo VALUES (EMPTY_CLOB());
UPDATE lob_func_demo SET c = 'hello';
SELECT c FROM lob_func_demo;
DROP TABLE lob_func_demo;
```

## 层次函数

层次函数把层次路径信息应用到结果集。这类函数只能在层次查询中使用。层次查询写法见 [层次查询](../queries/queries_hierarchical.md)。

层次函数如下：

- [SYS_CONNECT_BY_PATH](sys_connect_by_path.md)

```sql
SELECT LEVEL, SYS_CONNECT_BY_PATH(dummy, '/')
FROM SYS_DUMMY
CONNECT BY LEVEL <= 3;
```

## JSON 函数

JSON 函数用于查询和生成 JSON 数据。JSON 文本保存在字符列或字符字面量中。保存方式见 [JSON 数据](../basic_elements/data_types.md#json-数据)。

用于查询 JSON 数据的函数如下：

- [JSON_QUERY](json_query.md)
- [JSON_VALUE](json_value.md)

用于生成 JSON 数据的函数如下：

- [JSON_ARRAY](json_array.md)
- [JSON_OBJECT](json_object.md)

下列 JSON 函数也可以使用：

- [JSON_EXISTS](json_exists.md)：判断路径是否存在
- [JSON_MERGEPATCH](json_mergepatch.md)：按补丁合并 JSON
- [JSON_SET](json_set.md)：设置 JSON 路径上的值
- [JSON_ARRAY_LENGTH](json_array_length.md)：返回 JSON 数组长度
- [JSON_TABLE](json_table.md)：把 JSON 文本展开成关系行
- [JSONB_VALUE](jsonb_value.md)：从 `JSONB` 值取出标量
- [JSONB_QUERY](jsonb_query.md)：从 `JSONB` 值取出对象或数组
- [JSONB_EXISTS](jsonb_exists.md)：判断 `JSONB` 路径是否存在
- [JSONB_SET](jsonb_set.md)：设置 `JSONB` 路径上的值
- [JSONB_MERGEPATCH](jsonb_mergepatch.md)：按补丁合并 `JSONB` 值
- [JSONB_ARRAY_LENGTH](jsonb_array_length.md)：返回 `JSONB` 数组长度
- [JSONB_TABLE](jsonb_table.md)：把 `JSONB` 值展开成关系行

`JSON_EXISTS` 也可以出现在 `WHERE` 中。条件用法见 [JSON 条件](../conditions/sql_json_conditions.md)。

```sql
SELECT JSON_OBJECT('a' IS 1) FROM SYS_DUMMY;
SELECT JSON_ARRAY(1, 2) FROM SYS_DUMMY;
SELECT JSON_VALUE('{"a":1}', '$.a') FROM SYS_DUMMY;
SELECT JSON_QUERY('{"a":{"b":2}}', '$') FROM SYS_DUMMY;
SELECT JSON_EXISTS('{"a":1}', '$.a') FROM SYS_DUMMY;
```

## 编码和解码函数

编码和解码函数用于检查和解码数据库中的数据。

编码和解码函数如下：

- [DECODE](decode.md)
- [HASH](hash.md)
- [MD5](md5.md)
- [OG_HASH](og_hash.md)
- [SHA](sha.md)
- [SHA1](sha1.md)
- [VSIZE](vsize.md)

`DECODE` 按搜索值返回对应结果。比较时把两个 `NULL` 视为相等。`VSIZE` 返回表达式内部表示的字节数。

```sql
SELECT DECODE(1, 1, 'Y', 'N') FROM SYS_DUMMY;
SELECT DECODE(NULL, NULL, 'null', 'not null') FROM SYS_DUMMY;
SELECT VSIZE(123), VSIZE('abc') FROM SYS_DUMMY;
```

## NULL 相关函数

`NULL` 相关函数用于处理空值。普通比较不能判断 `NULL`，需要替换空值或按空值分支处理时，使用本组函数。空值规则见 [NULL](../basic_elements/nulls.md)。

`NULL` 相关函数如下：

- [COALESCE](coalesce.md)
- [IF](if.md)
- [IFNULL](ifnull.md)
- [LNNVL](lnnvl.md)
- [NANVL](nanvl.md)
- [NULLIF](nullif.md)
- [NVL](nvl.md)
- [NVL2](nvl2.md)

`NANVL` 在参数为非数值时返回替代值，否则返回原值。它也列在本页 [数值函数](#数值函数) 中。

```sql
SELECT NVL(NULL, 0), NVL2(NULL, 1, 2), COALESCE(NULL, NULL, 3) FROM SYS_DUMMY;
SELECT NULLIF(1, 1), NULLIF(1, 2) FROM SYS_DUMMY;
SELECT NANVL(BINARY_FLOAT_NAN, 0) FROM SYS_DUMMY;
```

## 环境和标识符函数

环境和标识符函数返回实例、会话或唯一标识信息。

环境和标识符函数如下：

- [CONNECTION_ID](connection_id.md)
- [FOUND_ROWS](found_rows.md)
- [LAST_INSERT_ID](last_insert_id.md)
- [OBJECT_ID](object_id.md)
- [PAGE_MASTERID](page_masterid.md)
- [SERIAL_LASTVAL](serial_lastval.md)
- [SYS_CONTEXT](sys_context.md)
- [SYS_GUID](sys_guid.md)
- [TYPE_ID2NAME](type_id2name.md)
- [USER](user.md)
- [USERENV](userenv.md)
- [UUID](uuid.md)
- [VERSION](version.md)

触发器中还可以使用 [INSERTING](inserting.md)、[UPDATING](updating.md) 和 [DELETING](deleting.md) 判断当前触发事件。

`SYS_CONTEXT` 返回指定命名空间中的属性值。`USERENV` 返回当前会话环境信息。`USERENV` 命名空间下可用参数为 `SID`、`TERMINAL`、`CURRENT_SCHEMA`、`CURRENT_SCHEMAID`、`DB_NAME`、`OS_USER`、`TENANT_NAME` 和 `TENANT_ID`。

```sql
SELECT USER FROM SYS_DUMMY;
SELECT SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA') FROM SYS_DUMMY;
SELECT SYS_GUID() FROM SYS_DUMMY;
SELECT USERENV('CURRENT_SCHEMA') FROM SYS_DUMMY;
```

## 锁、等待和转换辅助函数

下列函数也可以使用：

- [GET_LOCK](get_lock.md)、[TRY_GET_LOCK](try_get_lock.md)、[RELEASE_LOCK](release_lock.md)
- [GET_SHARED_LOCK](get_shared_lock.md)、[TRY_GET_SHARED_LOCK](try_get_shared_lock.md)、[RELEASE_SHARED_LOCK](release_shared_lock.md)
- [GET_XACT_LOCK](get_xact_lock.md)、[TRY_GET_XACT_LOCK](try_get_xact_lock.md)
- [GET_XACT_SHARED_LOCK](get_xact_shared_lock.md)、[TRY_GET_XACT_SHARED_LOCK](try_get_xact_shared_lock.md)
- [SLEEP](sleep.md)
- [SCN2DATE](scn2date.md)、[GSCN2DATE](gscn2date.md)
- [ARRAY_LENGTH](array_length.md)
- [INET_ATON](inet_aton.md)、[INET_NTOA](inet_ntoa.md)
- [ISNUMERIC](isnumeric.md)
- [VALUES](values.md)

`VALUES` 用在 `INSERT ... ON DUPLICATE KEY UPDATE` 中。锁函数使用完毕后应释放对应锁。

```sql
SELECT GET_LOCK('doc_cat_lk', 1) FROM SYS_DUMMY;
SELECT RELEASE_LOCK('doc_cat_lk') FROM SYS_DUMMY;
SELECT INET_ATON('127.0.0.1'), INET_NTOA(2130706433) FROM SYS_DUMMY;
SELECT ISNUMERIC('12') FROM SYS_DUMMY;
```

