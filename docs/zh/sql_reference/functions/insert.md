# INSERT

## 语法

```
INSERT(str, pos, len, newstr)
```

## 用途

`INSERT` 从字符串的指定位置开始，删除指定长度的子串，再插入新字符串。位置从 1 开始。这里的 `INSERT` 是函数，不是 [INSERT](../statements/insert.md) 语句。

## 参数

- `str`：源字符串。
- `pos`：起始位置。
- `len`：要替换的长度。
- `newstr`：插入的新字符串。

## 返回值

返回替换后的字符串。`INSERT('abcd', 2, 1, 'xy')` 返回 `axycd`。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句替换字符串中的一段：

```sql
SELECT INSERT('abcd', 2, 1, 'x') FROM SYS_DUMMY;
SELECT INSERT('abcd', 2, 1, 'xy') FROM SYS_DUMMY;
SELECT INSERT(NULL, 2, 1, 'x') FROM SYS_DUMMY;
```

下面的语句替换表中文本的一段：

```sql
CREATE TABLE insf_demo (id INT, name VARCHAR2(20));
INSERT INTO insf_demo VALUES (1, 'abcd');
INSERT INTO insf_demo VALUES (2, 'wxyz');
SELECT id, INSERT(name, 2, 1, 'Q') FROM insf_demo ORDER BY id;
DROP TABLE insf_demo;
```

