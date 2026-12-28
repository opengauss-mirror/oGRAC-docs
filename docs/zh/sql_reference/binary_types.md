# Binary Types

**表 1**  二进制类型

| 名称  | 描述  | 存储空间  |
| :------------ | :------------ | :------------ |
| BINARY(size)  | 存储定长的二进制数据。<br>1. 若输入长度小于size，则右边补0  |  1 ~ 8000字节   |
| VARBINARY(size)  | 存储变长的二进制数据。  |  1 ~ 8000字节   |
| IMAGE  | VARBINARY的大对象类型，用于存储大对象数据  |  0 ~ (4G-1)   |
| RAW(size)  | 存储变长的二进制数据  |  1 ~ 8000字节   |
| BLOB/BYTEA  | RAW的大对象类型，用于存储变长大对象二进制数据。输入为16进制字符串  |  0 ~ (4G-1)   |
| LONG RAW（方言A）  | A 兼容模式下 LONG RAW 的写法，映射为 BLOB。  | 0 ~ (4G-1)   |
| LONG（方言A）  | A 兼容模式下 LONG 的写法，映射为 CLOB。  | 0 ~ (4G-1)   |

示例：

```
--创建表。
SQL> CREATE TABLE blob_type_t1 
(
    a INTEGER,
    b BLOB,
    c RAW(10),
    d BYTEA,
    e binary(10),
    f varbinary(10),
    g image
) ;

--插入数据。
SQL> INSERT INTO blob_type_t1 VALUES(10,empty_blob(),
HEXTORAW('DE'),'\xDEADBEEF', '\xDEADBEEF', '\xDEADBEEF', '\xDEADBEEF');

--查询表中的数据。
SQL>  SELECT * FROM blob_type_t1;

A                                        B                                                                C                                                                D                                                                E                                                                F                                                                G
---------------------------------------- ---------------------------------------------------------------- ---------------------------------------------------------------- ---------------------------------------------------------------- ---------------------------------------------------------------- ---------------------------------------------------------------- ----------------------------------------------------------------
10                                                                                                        DE                                                               DEADBEEF                                                         \xDEADBEEF                                                       \xDEADBEEF                                                       \xDEADBEEF

1 rows fetched.

--删除表。
SQL> DROP TABLE blob_type_t1;

```

## LONG 与 LONG RAW（方言 A）

方言 A 支持将 `LONG` 映射为 CLOB、将 `LONG RAW` 映射为 BLOB：

```sql
SQL> create table long_demo(c_long long, c_raw long raw);

Succeed.

SQL> desc long_demo;

Name                                Null?    Type
----------------------------------- -------- ------------------------------------
C_LONG                                       CLOB
C_RAW                                        BLOB
```

`clob raw`、`text raw`、`nchar raw` 不是合法类型写法，会报语法错误。`long` 仍可作为列名使用。
