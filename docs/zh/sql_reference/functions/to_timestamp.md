# TO_TIMESTAMP

## 语法

```
TO_TIMESTAMP(char [, fmt])
```

## 用途

`TO_TIMESTAMP` 把字符串转换为 `TIMESTAMP`。

- `char`：时间戳字符串。

- `fmt`：格式模型。省略时，字符串必须符合会话默认时间戳格式。

返回 `TIMESTAMP`。`char` 为 `NULL` 时返回 `NULL`。格式不匹配时报错。小数秒精度最大为 6。

## 参数

- `char`：时间戳字符串。

- `fmt`：格式模型。省略时，字符串必须符合会话默认时间戳格式。

## 返回值

返回 `TIMESTAMP`。格式不匹配时报错。小数秒精度最大为 6。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符串转换为时间戳：

```sql
SELECT TO_TIMESTAMP('2020-03-08 12:00:00', 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('2020-03-08 12:00:00') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('2020-03-08 12:00:00.123456', 'YYYY-MM-DD HH24:MI:SS.FF') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('2020-03-08 12:00:00', NULL) FROM SYS_DUMMY;
SELECT TO_TIMESTAMP(NULL, 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;

CREATE TABLE tts_demo (id INT, ts VARCHAR2(30));
INSERT INTO tts_demo VALUES (1, '2020-03-08 12:00:00');
INSERT INTO tts_demo VALUES (2, '2020-03-08 12:00:00.123456');
SELECT id, TO_TIMESTAMP(ts, 'YYYY-MM-DD HH24:MI:SS.FF') FROM tts_demo ORDER BY id;
DROP TABLE tts_demo;
```

小数秒精度最大为 6。日期转换见 [TO_DATE](to_date.md)。

需要转换成日期时，使用 [TO_DATE](to_date.md)。

下面的语句按转换后的时间戳过滤：

```sql
CREATE TABLE tts_f (id INT, ts VARCHAR2(30));
INSERT INTO tts_f VALUES (1, '2020-03-08 12:00:00');
INSERT INTO tts_f VALUES (2, '2020-03-09 08:00:00');
SELECT id FROM tts_f WHERE TO_TIMESTAMP(ts, 'YYYY-MM-DD HH24:MI:SS') >= TIMESTAMP '2020-03-09 00:00:00';
DROP TABLE tts_f;
```

只给出日期部分时，时、分、秒和小数秒补为 0：

```sql
SELECT TO_TIMESTAMP('2020-03-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_TIMESTAMP('08-MAR-2020', 'DD-MON-YYYY') FROM SYS_DUMMY;
```

