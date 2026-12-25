# FIND_IN_SET

## 语法

```
FIND_IN_SET(str, strlist)
```

## 用途

`FIND_IN_SET` 在逗号分隔的字符串列表中查找目标值，返回从 1 开始的位置。找不到时返回 0。

## 参数

- `str`：要查找的字符串。
- `strlist`：用逗号分隔的字符串列表。

## 返回值

返回目标值在列表中的位置。`FIND_IN_SET('b', 'a,b,c')` 返回 2。找不到时返回 0。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句在列表中查找字符串：

```sql
SELECT FIND_IN_SET('b', 'a,b,c') FROM SYS_DUMMY;
SELECT FIND_IN_SET('d', 'a,b,c') FROM SYS_DUMMY;
SELECT FIND_IN_SET(NULL, 'a,b,c') FROM SYS_DUMMY;
```

下面的语句按表中的标签列表查找指定值：

```sql
CREATE TABLE fis_demo (id INT, tags VARCHAR2(40));
INSERT INTO fis_demo VALUES (1, 'a,b,c');
INSERT INTO fis_demo VALUES (2, 'x,y');
SELECT id, FIND_IN_SET('b', tags) FROM fis_demo ORDER BY id;
DROP TABLE fis_demo;
```

