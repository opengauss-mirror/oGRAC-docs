# INSTRB

## 语法

```
INSTRB(string, substring [, position [, occurrence]])
```

## 用途

`INSTRB` 按字节位置返回子串起始位置。

- `string`：源字符串。

- `substring`：要查找的子串。

- `position`：起始字节位置。

- `occurrence`：第几次出现。

找到时返回字节位置，未找到时返回 0。

## 参数

- `string`：源字符串。

- `substring`：要查找的子串。

- `position`：起始字节位置。

- `occurrence`：第几次出现。

## 返回值

`INSTRB` 按字节位置返回子串起始位置。找到时返回字节位置，未找到时返回 0。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句按字节查找子串位置：

```sql
SELECT INSTRB('ABC', 'B') FROM SYS_DUMMY;
```

下面的语句按字节查找子串位置：

```sql
CREATE TABLE ib_demo (id INT, name VARCHAR2(20));
INSERT INTO ib_demo VALUES (1, 'corporate floor');
INSERT INTO ib_demo VALUES (2, 'warehouse');
SELECT id, INSTRB(name, 'or') FROM ib_demo ORDER BY id;
SELECT id FROM ib_demo WHERE INSTRB(name, 'or') > 0;
DROP TABLE ib_demo;
```

下面的语句指定起始位置和第几次出现：

```sql
SELECT INSTRB('corporate floor', 'or', 3) FROM SYS_DUMMY;
SELECT INSTRB('corporate floor', 'or', 1, 2) FROM SYS_DUMMY;
SELECT INSTRB('corporate floor', 'or', -1) FROM SYS_DUMMY;
SELECT INSTRB('corporate floor', 'or', -1, 2) FROM SYS_DUMMY;
SELECT INSTRB('corporate floor', 'xy') FROM SYS_DUMMY;

CREATE TABLE ib_f (id INT, name VARCHAR2(20));
INSERT INTO ib_f VALUES (1, 'corporate floor');
INSERT INTO ib_f VALUES (2, 'warehouse');
SELECT id, INSTRB(name, 'or', 1, 2) FROM ib_f ORDER BY id;
DROP TABLE ib_f;
```

