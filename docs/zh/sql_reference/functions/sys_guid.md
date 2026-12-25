# SYS_GUID

## 语法

```
SYS_GUID()
```

## 用途

`SYS_GUID` 生成并返回一个全局唯一标识。

返回 16 字节的 `RAW` 值。查询时通常显示为 32 位十六进制字符串。每次调用返回不同值。需要把结果当作字符使用时，可以用 `RAWTOHEX` 转换。

该函数适合生成不易重复的标识。它不保证按时间递增，也不适合当作有序主键的唯一来源。

## 参数

该函数不接受参数。

## 返回值

返回 16 字节的 `RAW` 值。查询时通常显示为 32 位十六进制字符串。每次调用返回不同值。

## 空值

该函数不接受参数，返回全局唯一标识，不返回 `NULL`。

## 示例

下面的语句生成全局唯一标识：

```sql
SELECT SYS_GUID() FROM SYS_DUMMY;
SELECT RAWTOHEX(SYS_GUID()) FROM SYS_DUMMY;
SELECT LENGTH(SYS_GUID()) FROM SYS_DUMMY;
```

下面的语句为表中每一行生成一个全局唯一标识：

```sql
CREATE TABLE sg_demo (id INT);
INSERT INTO sg_demo VALUES (1);
INSERT INTO sg_demo VALUES (2);
SELECT id, SYS_GUID() FROM sg_demo ORDER BY id;
DROP TABLE sg_demo;
```

每次调用通常返回不同值。需要把生成结果写入表时，可以在 `INSERT` 中调用该函数。

下面的语句把生成的标识写入表中，并核对去重后的个数：

```sql
CREATE TABLE sg_f (id INT, gid VARCHAR2(32));
INSERT INTO sg_f VALUES (1, SYS_GUID());
INSERT INTO sg_f VALUES (2, SYS_GUID());
SELECT COUNT(DISTINCT gid) FROM sg_f;
DROP TABLE sg_f;
```

