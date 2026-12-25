# SUBSTRING_INDEX

## 语法

```
SUBSTRING_INDEX(str, delim, count)
```

## 用途

`SUBSTRING_INDEX` 按分隔符截取字符串。`count` 为正数时，返回第 `count` 个分隔符之前的内容。`count` 为负数时，返回从右侧计数的对应内容。

## 参数

- `str`：源字符串。
- `delim`：分隔符。
- `count`：分隔符出现次数。

## 返回值

返回截取后的字符串。`SUBSTRING_INDEX('a,b,c', ',', 2)` 返回 `a,b`。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句按分隔符截取字符串：

```sql
SELECT SUBSTRING_INDEX('a,b,c', ',', 2) FROM SYS_DUMMY;
SELECT SUBSTRING_INDEX('a,b,c', ',', 1) FROM SYS_DUMMY;
SELECT SUBSTRING_INDEX('a,b,c', ',', -1) FROM SYS_DUMMY;
```

下面的语句从表中的路径取出前两段：

```sql
CREATE TABLE sidx_demo (id INT, path VARCHAR2(40));
INSERT INTO sidx_demo VALUES (1, 'a,b,c');
INSERT INTO sidx_demo VALUES (2, 'x,y,z');
SELECT id, SUBSTRING_INDEX(path, ',', 2) FROM sidx_demo ORDER BY id;
DROP TABLE sidx_demo;
```

