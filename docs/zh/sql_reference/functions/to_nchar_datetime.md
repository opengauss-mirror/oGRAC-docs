# TO_NCHAR (datetime)

## 语法

```
TO_NCHAR(datetime [, fmt])
```

## 用途

`TO_NCHAR` 将日期时间转换为国家字符集字符串。

- `datetime`：日期或时间戳表达式。

- `fmt`：格式模型。

返回国家字符集字符串。间隔转换见 [TO_NCHAR (interval)](to_nchar_interval.md)。

## 参数

- `datetime`：日期或时间戳表达式。

- `fmt`：格式模型。

## 返回值

返回国家字符集字符串。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把日期转换为国家字符集字符串：

```sql
SELECT TO_NCHAR(SYSDATE, 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_NCHAR(DATE '2020-03-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_NCHAR(TIMESTAMP '2020-03-08 12:34:56.123', 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_NCHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_NCHAR(CURRENT_TIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_NCHAR(LOCALTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_NCHAR(TIMESTAMP '2020-03-08 12:34:56') FROM SYS_DUMMY;
SELECT TO_NCHAR(DATE '2020-03-08') FROM SYS_DUMMY;
SELECT TO_NCHAR(SYSDATE, NULL) FROM SYS_DUMMY;
```

下面的语句把表中的日期转换成国家字符集字符串：

```sql
CREATE TABLE tnd_demo (id INT, hire_date DATE);
INSERT INTO tnd_demo VALUES (1, DATE '2020-03-08');
INSERT INTO tnd_demo VALUES (2, DATE '2020-06-01');
SELECT id, TO_NCHAR(hire_date) FROM tnd_demo ORDER BY id;
DROP TABLE tnd_demo;
```

省略格式模型时，按会话默认日期时间格式输出。

下面的语句按转换后的日期文本过滤：

```sql
CREATE TABLE tnd_f (id INT, hire_date DATE);
INSERT INTO tnd_f VALUES (1, DATE '2020-03-08');
INSERT INTO tnd_f VALUES (2, DATE '2020-06-01');
SELECT id FROM tnd_f WHERE TO_NCHAR(hire_date, 'YYYY-MM-DD') = '2020-03-08';
DROP TABLE tnd_f;
```

