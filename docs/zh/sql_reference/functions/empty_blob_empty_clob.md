# EMPTY_BLOB, EMPTY_CLOB

## 语法

```
EMPTY_BLOB()
EMPTY_CLOB()
```

## 用途

`EMPTY_BLOB` 和 `EMPTY_CLOB` 返回空的大对象定位器，用于初始化 LOB 列。

分别返回空 `BLOB` 和空 `CLOB`。

## 参数

该函数不接受参数。

## 返回值

`EMPTY_BLOB` 和 `EMPTY_CLOB` 返回空的大对象定位器，用于初始化 LOB 列。分别返回空 `BLOB` 和空 `CLOB`。

## 空值

这两个函数不接受参数，返回空大对象定位器，不返回 `NULL`。

## 示例

下面的语句返回空大对象定位器：

```sql
SELECT EMPTY_BLOB() FROM SYS_DUMMY;
SELECT EMPTY_CLOB() FROM SYS_DUMMY;
SELECT LENGTH(EMPTY_CLOB()) FROM SYS_DUMMY;
```

空大对象与 `NULL` 不同。`EMPTY_CLOB()` 已经初始化，长度为 0；`NULL` 表示没有值。

下面的语句用空大对象初始化列，并与 NULL 区分：

```sql
CREATE TABLE lob_demo (id INT, b BLOB, c CLOB);
INSERT INTO lob_demo VALUES (1, EMPTY_BLOB(), EMPTY_CLOB());
INSERT INTO lob_demo VALUES (2, NULL, NULL);
SELECT id, LENGTH(c) FROM lob_demo ORDER BY id;
SELECT id FROM lob_demo WHERE c IS NULL;
DROP TABLE lob_demo;
```

空大对象已经初始化，长度为 0。`NULL` 表示没有值，二者不能互相替代。

下面的语句选出已经初始化且长度为 0 的空大对象：

```sql
CREATE TABLE lob_f (id INT, c CLOB);
INSERT INTO lob_f VALUES (1, EMPTY_CLOB());
INSERT INTO lob_f VALUES (2, NULL);
SELECT id FROM lob_f WHERE c IS NOT NULL AND LENGTH(c) = 0;
DROP TABLE lob_f;
```

