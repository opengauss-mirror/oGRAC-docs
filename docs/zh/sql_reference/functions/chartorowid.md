# CHARTOROWID

## 语法

```
CHARTOROWID(char)
```

## 用途

`CHARTOROWID` 将合法的 `ROWID` 字符串转换为 `ROWID` 值。

- `char`：表示 `ROWID` 的字符表达式。

输入必须符合 `ROWID` 格式。`ROWID` 以 18 位字符串显示。逆转换见 [ROWIDTOCHAR](rowidtochar.md)。

## 参数

- `char`：表示 `ROWID` 的字符表达式。

## 返回值

返回 `ROWID`。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把 `ROWID` 字符串转换为 `ROWID` 值：

```sql
SELECT CHARTOROWID('AAAAB0AABAAAABUAAA') FROM SYS_DUMMY;
SELECT CHARTOROWID(NULL) FROM SYS_DUMMY;
SELECT ROWIDTOCHAR(CHARTOROWID('AAAAB0AABAAAABUAAA')) FROM SYS_DUMMY;
```

下面的语句把表中保存的 ROWID 字符串转换成 ROWID 值：

```sql
CREATE TABLE ctor_demo (id INT, rid VARCHAR2(18));
INSERT INTO ctor_demo VALUES (1, 'AAAAB0AABAAAABUAAA');
INSERT INTO ctor_demo VALUES (2, NULL);
SELECT id, CHARTOROWID(rid) FROM ctor_demo ORDER BY id;
DROP TABLE ctor_demo;
```

输入字符串必须是 18 位合法 `ROWID` 文本。转换后再用 `ROWIDTOCHAR` 可以核对往返结果。

下面的语句核对往返转换后的字符串长度：

```sql
CREATE TABLE ctor_f (id INT, rid VARCHAR2(18));
INSERT INTO ctor_f VALUES (1, 'AAAAB0AABAAAABUAAA');
SELECT id FROM ctor_f WHERE LENGTH(ROWIDTOCHAR(CHARTOROWID(rid))) = 18;
DROP TABLE ctor_f;
```

下面的语句演示合法 ROWID 字符串可以转换：

```sql
SELECT CHARTOROWID('AAAAB0AABAAAABUAAA') FROM SYS_DUMMY;
```
