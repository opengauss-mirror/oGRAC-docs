# 大小子句

大小子句用整数和可选单位表示容量。

## 语法

```
size_clause ::= integer [K | M | G | T]
```

## 语义

`K`、`M`、`G`、`T` 分别表示千、兆、吉、太字节单位。未写单位时按字节解释。

| 写法 | 含义 |
| --- | --- |
| `integer` | 字节 |
| `integer K` | 千字节 |
| `integer M` | 兆字节 |
| `integer G` | 吉字节 |
| `integer T` | 太字节 |

整数必须是非负整数。单位字母可以大写。大小子句可用于表空间数据文件、存储子句等需要指定容量的位置。

存储子句中的 `INITIAL` 和 `MAXSIZE` 都使用大小子句。`INITIAL` 最小 64K，`MAXSIZE` 最小 1M。详见 [存储子句](ddl_storage_clause.md)。

## 示例

```sql
CREATE TABLE size_demo (id INT)
STORAGE (INITIAL 64K MAXSIZE 1M);
DROP TABLE size_demo;
```

下面的语句创建表空间时指定数据文件大小：

```sql
CREATE TABLESPACE ts_size DATAFILE '+vg1/ts_size.dat' SIZE 8M;
DROP TABLESPACE ts_size INCLUDING CONTENTS AND DATAFILES;
```

下面的语句用不同单位指定容量：

```sql
CREATE TABLE size_unit (id INT)
STORAGE (INITIAL 64K MAXSIZE 1M);
DROP TABLE size_unit;
```

`INITIAL` 不能小于 64K，`MAXSIZE` 不能小于 1M。下面的语句同时写出初始大小和最大大小：

```sql
CREATE TABLE size_both (id INT)
STORAGE (INITIAL 64K MAXSIZE 16M);
DROP TABLE size_both;
```

### 修改表的最大大小

```sql
CREATE TABLE size_alt (id INT)
STORAGE (INITIAL 64K MAXSIZE 16M);
ALTER TABLE size_alt STORAGE (MAXSIZE 64M);
DROP TABLE size_alt;
```

未写单位时按字节解释。`K`、`M`、`G`、`T` 分别表示千、兆、吉、太字节。大小子句只描述容量，不改变对象的逻辑结构。

### 使用限制

- 未写单位时按字节解释。
- `INITIAL` 最小 64K，`MAXSIZE` 最小 1M。
- `MAXSIZE` 不能小于 `INITIAL`。
- 用户数据文件最小为 1M。

### 按字节和单位对照

未写单位时按字节解释。`64K` 与按字节写出的等价容量表示同一大小。大小子句只描述容量，不改变对象的逻辑结构。

```sql
CREATE TABLE size_byte (id INT)
STORAGE (INITIAL 65536 MAXSIZE 1048576);
DROP TABLE size_byte;
```

### 大小子句只描述容量

大小子句可用于表空间数据文件、存储子句等需要指定容量的位置。它不改变对象的逻辑结构。指定容量后，仍可按普通方式创建和使用对象。

### 用兆字节指定容量

```sql
CREATE TABLE size_m (id INT)
STORAGE (INITIAL 64K MAXSIZE 1M);
DROP TABLE size_m;
```

`K` 表示千字节，`M` 表示兆字节。未写单位时按字节解释。
