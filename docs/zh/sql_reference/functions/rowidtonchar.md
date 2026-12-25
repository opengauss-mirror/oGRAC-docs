# ROWIDTONCHAR

## 语法

```
ROWIDTONCHAR(rowid)
```

## 用途

`ROWIDTONCHAR` 把 `ROWID` 值转换成国家字符集字符串。输入必须符合当前 `ROWID` 格式。逆转换见 [CHARTOROWID](chartorowid.md)。

## 参数

- `rowid`：`ROWID` 表达式。

## 返回值

返回 `ROWID` 字符串。`ROWIDTONCHAR(CHARTOROWID('AAAAB0AABAAAABUAAA'))` 返回 `AAAAB0AABAAAABUAAA`。

## 空值

`rowid` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把 `ROWID` 值转换成字符串：

```sql
SELECT ROWIDTONCHAR(CHARTOROWID('AAAAB0AABAAAABUAAA')) FROM SYS_DUMMY;
SELECT ROWIDTONCHAR(NULL) FROM SYS_DUMMY;
```

下面的语句把表中保存的 `ROWID` 值转成字符串：

```sql
CREATE TABLE rtn_demo (id INT, r ROWID);
INSERT INTO rtn_demo VALUES (1, CHARTOROWID('AAAAB0AABAAAABUAAA'));
SELECT id, ROWIDTONCHAR(r) FROM rtn_demo;
DROP TABLE rtn_demo;
```

