# ASCIISTR

## 语法

```
ASCIISTR(char)
```

## 用途

`ASCIISTR` 将字符串转换为数据库字符集中的 ASCII 形式。非 ASCII 字符以转义形式表示。

- `char`：字符表达式。

ASCII 字符原样返回。非 ASCII 字符写成转义序列，便于在只支持 ASCII 的环境中保存。

## 参数

- `char`：字符表达式。

## 返回值

返回转换后的字符串。`ASCIISTR('ABC')` 返回 `ABC`。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符串转换为 ASCII 形式：

```sql
SELECT ASCIISTR('ABC') FROM SYS_DUMMY;
SELECT ASCIISTR('中') FROM SYS_DUMMY;
SELECT ASCIISTR(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的 ASCII 字符和非 ASCII 字符分别转换成 ASCII 形式：

```sql
CREATE TABLE asciistr_demo (id INT, name VARCHAR2(20));
INSERT INTO asciistr_demo VALUES (1, 'AB');
INSERT INTO asciistr_demo VALUES (2, '中');
SELECT id, ASCIISTR(name) FROM asciistr_demo ORDER BY id;
DROP TABLE asciistr_demo;
```

ASCII 字符保持原样。非 ASCII 字符写成转义序列，便于核对转换结果。

下面的语句按转换结果过滤表中的行：

```sql
CREATE TABLE asciistr_f (id INT, name VARCHAR2(20));
INSERT INTO asciistr_f VALUES (1, 'AB');
INSERT INTO asciistr_f VALUES (2, '中');
SELECT id FROM asciistr_f WHERE ASCIISTR(name) = 'AB';
DROP TABLE asciistr_f;
```

