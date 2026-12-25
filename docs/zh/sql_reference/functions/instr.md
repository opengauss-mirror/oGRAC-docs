# INSTR

## 语法

```
INSTR(string, substring [, position [, occurrence]])
```

## 用途

`INSTR` 返回子串在源字符串中的起始位置。位置从 1 开始计数。按字节查找时使用 [INSTRB](instrb.md)。

- `string`：源字符串。

- `substring`：要查找的子串。

- `position`：起始查找位置，默认为 1。正数从开头向后查找，负数从末尾向前查找。

- `occurrence`：第几次出现，默认为 1。

找到时返回位置，未找到时返回 0。任一必需参数为 `NULL` 时返回 `NULL`。

## 参数

- `string`：源字符串。

- `substring`：要查找的子串。

- `position`：起始查找位置，默认为 1。正数从开头向后查找，负数从末尾向前查找。

- `occurrence`：第几次出现，默认为 1。

## 返回值

`INSTR` 返回子串在源字符串中的起始位置。找到时返回位置，未找到时返回 0。

## 空值

任一必需参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句查找子串位置：

```sql
SELECT INSTR('corporate floor', 'or') FROM SYS_DUMMY;
SELECT INSTR('corporate floor', 'or', 3) FROM SYS_DUMMY;
SELECT INSTR('corporate floor', 'or', 1, 2) FROM SYS_DUMMY;
SELECT INSTR('corporate floor', 'xy') FROM SYS_DUMMY;

CREATE TABLE instr_demo (id INT, name VARCHAR2(20));
INSERT INTO instr_demo VALUES (1, 'corporate floor');
INSERT INTO instr_demo VALUES (2, 'warehouse');
SELECT id, INSTR(name, 'or') FROM instr_demo ORDER BY id;
DROP TABLE instr_demo;
```

`position` 为负数时，从字符串末尾向前查找。`INSTR('corporate floor', 'or', -1)` 返回 14。`INSTR('corporate floor', 'or', -1, 2)` 返回 5。

```sql
SELECT INSTR('corporate floor', 'or', -1) FROM SYS_DUMMY;
SELECT INSTR('corporate floor', 'or', -1, 2) FROM SYS_DUMMY;
```

下面的语句按是否包含子串过滤：

```sql
CREATE TABLE instr_f (id INT, name VARCHAR2(20));
INSERT INTO instr_f VALUES (1, 'corporate floor');
INSERT INTO instr_f VALUES (2, 'warehouse');
SELECT id FROM instr_f WHERE INSTR(name, 'or') > 0;
DROP TABLE instr_f;
```

