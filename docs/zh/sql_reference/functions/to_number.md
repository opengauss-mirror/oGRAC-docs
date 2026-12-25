# TO_NUMBER

## 语法

```
TO_NUMBER(expr)
```

## 用途

`TO_NUMBER` 把表达式转换为 `NUMBER`。

- `expr`：数值，或可转换为数值的字符表达式。字符值必须是合法数值文本，例如 `'123.45'`。

返回 `NUMBER`。`expr` 为 `NULL` 时返回 `NULL`。无法转换时报错。

## 参数

- `expr`：数值，或可转换为数值的字符表达式。字符值必须是合法数值文本，例如 `'123.45'`。

## 返回值

返回 `NUMBER`。无法转换时报错。

## 空值

`expr` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符数值转换为 `NUMBER`：

```sql
SELECT TO_NUMBER('123') FROM SYS_DUMMY;
SELECT TO_NUMBER('123.45') FROM SYS_DUMMY;
SELECT TO_NUMBER('-0.5') FROM SYS_DUMMY;
SELECT TO_NUMBER(NULL) FROM SYS_DUMMY;

CREATE TABLE tn_demo (id INT, n VARCHAR2(20));
INSERT INTO tn_demo VALUES (1, '123.45');
INSERT INTO tn_demo VALUES (2, '-0.5');
SELECT id, TO_NUMBER(n) FROM tn_demo ORDER BY id;
SELECT SUM(TO_NUMBER(n)) FROM tn_demo;
DROP TABLE tn_demo;
```

转换后可以继续做算术运算或聚合。需要把数值再转回字符串时，使用 [TO_CHAR (number)](to_char_number.md)。

下面的语句按转换后的数值过滤：

```sql
CREATE TABLE tn_f (id INT, n VARCHAR2(20));
INSERT INTO tn_f VALUES (1, '123.45');
INSERT INTO tn_f VALUES (2, '-0.5');
SELECT id FROM tn_f WHERE TO_NUMBER(n) > 0;
DROP TABLE tn_f;
```

转换后可以继续做加法或比较。下面的语句把转换结果加 1，并按转换后的数值排序：

```sql
SELECT TO_NUMBER('123.45') + 1 FROM SYS_DUMMY;
SELECT TO_NUMBER('10') + TO_NUMBER('2.5') FROM SYS_DUMMY;

CREATE TABLE tn_s (id INT, n VARCHAR2(20));
INSERT INTO tn_s VALUES (1, '123.45');
INSERT INTO tn_s VALUES (2, '-0.5');
SELECT id, TO_NUMBER(n) FROM tn_s ORDER BY TO_NUMBER(n);
DROP TABLE tn_s;
```

字符值不是合法数值文本时，转换失败。下面的语句转换带前导空格的数值文本，并计算平均值：

```sql
SELECT TO_NUMBER(' 12') FROM SYS_DUMMY;
SELECT TO_NUMBER('12.00') FROM SYS_DUMMY;

CREATE TABLE tn_avg (id INT, n VARCHAR2(20));
INSERT INTO tn_avg VALUES (1, '10');
INSERT INTO tn_avg VALUES (2, '20');
SELECT AVG(TO_NUMBER(n)) FROM tn_avg;
DROP TABLE tn_avg;
```

下面的语句演示把表中的数值文本转换成数值：

```sql
CREATE TABLE tn_f6 (id INT, n VARCHAR2(10));
INSERT INTO tn_f6 VALUES (1, '12.5');
SELECT id, TO_NUMBER(n) FROM tn_f6;
DROP TABLE tn_f6;
```
