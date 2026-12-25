# TRANSLATE

## 语法

```
TRANSLATE(expr, from_string, to_string)
```

## 用途

`TRANSLATE` 按字符映射替换字符串中的字符。

- `expr`：源字符串。

- `from_string`：要替换的字符集合。

- `to_string`：替换后的字符集合。

返回替换后的字符串。

## 参数

- `expr`：源字符串。

- `from_string`：要替换的字符集合。

- `to_string`：替换后的字符集合。

## 返回值

返回替换后的字符串。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句按字符映射替换字符：

```sql
SELECT TRANSLATE('ABC', 'A', 'X') FROM SYS_DUMMY;
SELECT TRANSLATE('ABC', 'AB', 'XY') FROM SYS_DUMMY;
SELECT TRANSLATE('ABC', NULL, 'X') FROM SYS_DUMMY;
```

下面的语句按字符映射替换表中的字符：

```sql
CREATE TABLE tr_demo (id INT, name VARCHAR2(20));
INSERT INTO tr_demo VALUES (1, 'ABC');
INSERT INTO tr_demo VALUES (2, 'CAB');
SELECT id, TRANSLATE(name, 'AB', 'XY') FROM tr_demo ORDER BY id;
DROP TABLE tr_demo;
```

`from_string` 中多出的字符会被删除。下面的语句按替换结果过滤：

```sql
SELECT TRANSLATE('ABC', 'B', '') FROM SYS_DUMMY;
SELECT TRANSLATE('ABCABC', 'AC', 'XY') FROM SYS_DUMMY;

CREATE TABLE tr_f (id INT, name VARCHAR2(20));
INSERT INTO tr_f VALUES (1, 'ABC');
INSERT INTO tr_f VALUES (2, 'CAB');
SELECT id FROM tr_f WHERE TRANSLATE(name, 'AB', 'XY') = 'XYC';
DROP TABLE tr_f;
```

