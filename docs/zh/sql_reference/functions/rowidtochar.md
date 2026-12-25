# ROWIDTOCHAR

## 语法

```
ROWIDTOCHAR(rowid)
```

## 用途

`ROWIDTOCHAR` 将 `ROWID` 值转换为 18 位字符串。

- `rowid`：`ROWID` 表达式。

逆转换见 [CHARTOROWID](chartorowid.md)。`ROWID` 伪列见 [ROWID 伪列](../pseudocolumns/rowid_pseudocolumn.md)。

## 参数

- `rowid`：`ROWID` 表达式。可以是表的 `ROWID` 伪列，也可以是 `CHARTOROWID` 的返回值。

## 返回值

返回 18 位字符串。`LENGTH(ROWIDTOCHAR(...))` 返回 18。

## 空值

`rowid` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把 `ROWID` 值转换为字符串：

```sql
SELECT ROWIDTOCHAR(CHARTOROWID('AAAAB0AABAAAABUAAA')) FROM SYS_DUMMY;
SELECT LENGTH(ROWIDTOCHAR(CHARTOROWID('AAAAB0AABAAAABUAAA'))) FROM SYS_DUMMY;
SELECT ROWIDTOCHAR(NULL) FROM SYS_DUMMY;
```

下面的语句把表中保存的 ROWID 值再转回 18 位字符串：

```sql
CREATE TABLE rtc_demo (id INT, rid VARCHAR2(18));
INSERT INTO rtc_demo VALUES (1, 'AAAAB0AABAAAABUAAA');
SELECT id, ROWIDTOCHAR(CHARTOROWID(rid)), LENGTH(ROWIDTOCHAR(CHARTOROWID(rid))) FROM rtc_demo;
DROP TABLE rtc_demo;
```

返回 18 位字符串。逆转换见 [CHARTOROWID](chartorowid.md)。

输入为 `NULL` 时返回 `NULL`。

需要把字符串再转回 `ROWID` 时，使用 [CHARTOROWID](chartorowid.md)。

下面的语句按转换后的字符串长度过滤：

```sql
CREATE TABLE rtc_f (id INT, rid VARCHAR2(18));
INSERT INTO rtc_f VALUES (1, 'AAAAB0AABAAAABUAAA');
SELECT id FROM rtc_f WHERE LENGTH(ROWIDTOCHAR(CHARTOROWID(rid))) = 18;
DROP TABLE rtc_f;
```

