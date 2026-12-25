# TO_BLOB

## 语法

```
TO_BLOB(raw)
```

## 用途

`TO_BLOB` 将 `RAW` 或兼容二进制值转换为 `BLOB`。

- `raw`：`RAW` 表达式。

字符转大对象见 [TO_CLOB](to_clob.md)。空 `BLOB` 见 [EMPTY_BLOB](empty_blob_empty_clob.md)。

## 参数

- `raw`：`RAW` 表达式。

## 返回值

返回 `BLOB`。

## 空值

`raw` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把 `RAW` 转换为 `BLOB`：

```sql
SELECT TO_BLOB(HEXTORAW('A1B2')) FROM SYS_DUMMY;
SELECT TO_BLOB(NULL) FROM SYS_DUMMY;
SELECT LENGTH(TO_BLOB(HEXTORAW('A1B2'))) FROM SYS_DUMMY;
```

下面的语句把表中的 RAW 转换成 BLOB，并返回长度：

```sql
CREATE TABLE tbl_demo (id INT, r RAW(4));
INSERT INTO tbl_demo VALUES (1, HEXTORAW('A1B2'));
INSERT INTO tbl_demo VALUES (2, HEXTORAW('FF'));
SELECT id, LENGTH(TO_BLOB(r)) FROM tbl_demo ORDER BY id;
DROP TABLE tbl_demo;
```

输入是 `RAW` 值。字符转大对象见 [TO_CLOB](to_clob.md)。

下面的语句把转换后的大对象写入表列：

```sql
CREATE TABLE tbl_f (id INT, b BLOB);
INSERT INTO tbl_f VALUES (1, TO_BLOB(HEXTORAW('A1B2')));
SELECT id, LENGTH(b) FROM tbl_f;
DROP TABLE tbl_f;
```

`TO_BLOB` 的输入必须是 `RAW` 或兼容二进制值。下面的语句比较不同长度的 `RAW` 转换结果：

```sql
SELECT LENGTH(TO_BLOB(HEXTORAW('AA'))), LENGTH(TO_BLOB(HEXTORAW('AABB'))) FROM SYS_DUMMY;

CREATE TABLE tbl_len (id INT, r RAW(4));
INSERT INTO tbl_len VALUES (1, HEXTORAW('AA'));
INSERT INTO tbl_len VALUES (2, HEXTORAW('AABB'));
SELECT id, LENGTH(TO_BLOB(r)) FROM tbl_len ORDER BY id;
DROP TABLE tbl_len;
```

