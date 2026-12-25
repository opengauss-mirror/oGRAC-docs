# TO_NCHAR (character)

## 语法

```
TO_NCHAR(char)
```

## 用途

`TO_NCHAR` 将字符数据转换为国家字符集字符串。

- `char`：字符表达式。

数值转换见 [TO_NCHAR (number)](to_nchar_number.md)。日期时间转换见 [TO_NCHAR (datetime)](to_nchar_datetime.md)。间隔转换见 [TO_NCHAR (interval)](to_nchar_interval.md)。

## 参数

- `char`：字符表达式。

## 返回值

返回国家字符集字符串。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符数据转换为国家字符集字符串：

```sql
SELECT TO_NCHAR('abc') FROM SYS_DUMMY;
SELECT TO_NCHAR(NULL) FROM SYS_DUMMY;
SELECT TO_NCHAR('ABC') FROM SYS_DUMMY;
```

下面的语句把表中的字符值转换成国家字符集字符：

```sql
CREATE TABLE tnc_demo (id INT, name VARCHAR2(20));
INSERT INTO tnc_demo VALUES (1, 'ABC');
INSERT INTO tnc_demo VALUES (2, 'XYZ');
SELECT id, TO_NCHAR(name) FROM tnc_demo ORDER BY id;
DROP TABLE tnc_demo;
```

返回国家字符集字符串。日期和数值的对应转换见另外两页 `TO_NCHAR`。

下面的语句把国家字符集结果再转回普通字符后比较：

```sql
CREATE TABLE tnc_f (id INT, name VARCHAR2(20));
INSERT INTO tnc_f VALUES (1, 'ABC');
INSERT INTO tnc_f VALUES (2, 'XYZ');
SELECT id FROM tnc_f WHERE TO_CHAR(TO_NCHAR(name)) = 'ABC';
DROP TABLE tnc_f;
```

