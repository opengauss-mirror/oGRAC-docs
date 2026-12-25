# REPEAT

## 语法

```
REPEAT(char, n)
```

## 用途

`REPEAT` 把字符串重复 `n` 次后返回。`n` 小于等于 0 时返回空串。

## 参数

- `char`：要重复的字符串。
- `n`：重复次数。

## 返回值

返回重复后的字符串。`REPEAT('ab', 3)` 返回 `ababab`。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句重复字符串：

```sql
SELECT REPEAT('ab', 3) FROM SYS_DUMMY;
SELECT REPEAT('x', 1) FROM SYS_DUMMY;
SELECT REPEAT('a', NULL) FROM SYS_DUMMY;
```

下面的语句按表中的次数重复指定字符：

```sql
CREATE TABLE rpt_demo (id INT, n INT);
INSERT INTO rpt_demo VALUES (1, 2);
INSERT INTO rpt_demo VALUES (2, 3);
SELECT id, REPEAT('A', n) FROM rpt_demo ORDER BY id;
DROP TABLE rpt_demo;
```

