# SPACE

## 语法

```
SPACE(n)
```

## 用途

`SPACE` 返回由 `n` 个空格组成的字符串。`n` 小于等于 0 时返回空串。

## 参数

- `n`：空格个数。

## 返回值

返回空格字符串。`LENGTH(SPACE(3))` 返回 3。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句生成空格字符串：

```sql
SELECT LENGTH(SPACE(3)) FROM SYS_DUMMY;
SELECT LENGTH(SPACE(1)) FROM SYS_DUMMY;
SELECT SPACE(NULL) FROM SYS_DUMMY;
```

下面的语句按表中的宽度生成空格：

```sql
CREATE TABLE spc_demo (id INT, n INT);
INSERT INTO spc_demo VALUES (1, 2);
INSERT INTO spc_demo VALUES (2, 4);
SELECT id, LENGTH(SPACE(n)) FROM spc_demo ORDER BY id;
DROP TABLE spc_demo;
```

