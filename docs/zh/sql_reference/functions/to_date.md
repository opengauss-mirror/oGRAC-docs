# TO_DATE

## 语法

```
TO_DATE(char [, fmt [, nlsparam]])
```

## 用途

`TO_DATE` 把字符串转换为 `DATE`。

- `char`：日期字符串。可以是 `CHAR`、`VARCHAR2`、`NCHAR` 或 `NVARCHAR2`。

- `fmt`：格式模型。省略时，字符串必须符合会话默认日期格式 `NLS_DATE_FORMAT`。

- `nlsparam`：日期语言或地区参数。写出 `nlsparam` 时必须同时写出 `fmt`。可用 `NLS_DATE_LANGUAGE=AMERICAN`、`NLS_DATE_LANGUAGE=ENGLISH`、`NLS_DATE_LANGUAGE=ENGLISH_US`、`NLS_DATE_LANGUAGE=AMERICA`，或 `NLS_TERRITORY=AMERICA`、`NLS_TERRITORY=CHINA`。两项可以同时写出，中间用逗号分隔。

返回 `DATE`。`char` 为 `NULL` 时返回 `NULL`。

如果格式模型省略了部分字段，数据库按下列规则补齐：

- 缺少年：使用当前年。

- 缺少月：使用当前月。

- 缺少日：使用当月 1 日。

- 缺少时、分、秒：全部为 0。

字符串与格式模型不匹配时报错。

## 参数

- `char`：日期字符串。可以是 `CHAR`、`VARCHAR2`、`NCHAR` 或 `NVARCHAR2`。

- `fmt`：格式模型。省略时，字符串必须符合会话默认日期格式 `NLS_DATE_FORMAT`。

- `nlsparam`：日期语言或地区参数。写出 `nlsparam` 时必须同时写出 `fmt`。可用 `NLS_DATE_LANGUAGE=AMERICAN`、`NLS_DATE_LANGUAGE=ENGLISH`、`NLS_DATE_LANGUAGE=ENGLISH_US`、`NLS_DATE_LANGUAGE=AMERICA`，或 `NLS_TERRITORY=AMERICA`、`NLS_TERRITORY=CHINA`。两项可以同时写出，中间用逗号分隔。

## 返回值

返回 `DATE`。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句按不同格式把字符串转换为日期：

```sql
SELECT TO_DATE('2020-03-08', 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT TO_DATE('2020-03-08 12:00:00') FROM SYS_DUMMY;
SELECT TO_DATE('08-MAR-2020', 'DD-MON-YYYY') FROM SYS_DUMMY;
SELECT TO_DATE('08-MAR-2020', 'DD-MON-YYYY', 'NLS_DATE_LANGUAGE=AMERICAN') FROM SYS_DUMMY;
SELECT TO_DATE('08-MAR-2020', 'DD-MON-YYYY', 'NLS_DATE_LANGUAGE=AMERICAN, NLS_TERRITORY=AMERICA') FROM SYS_DUMMY;
SELECT TO_DATE('20200308', 'YYYYMMDD') FROM SYS_DUMMY;
SELECT TO_DATE('2020-03-08 12:30:00', 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
SELECT TO_DATE('2009', 'YYYY') FROM SYS_DUMMY;
SELECT TO_DATE(NULL, 'YYYY-MM-DD') FROM SYS_DUMMY;

CREATE TABLE td_demo (id INT, d VARCHAR2(20));
INSERT INTO td_demo VALUES (1, '2020-03-08');
INSERT INTO td_demo VALUES (2, '2020-03-09');
SELECT id, TO_DATE(d, 'YYYY-MM-DD') FROM td_demo ORDER BY id;
DROP TABLE td_demo;
```

格式模型省略部分字段时，缺少年月日或时分秒按用途中的规则补齐。`TO_DATE('2009', 'YYYY')` 使用当前月的 1 日，时分秒为 0。

下面的语句按转换后的日期过滤：

```sql
CREATE TABLE td_f (id INT, d VARCHAR2(20));
INSERT INTO td_f VALUES (1, '2020-03-08');
INSERT INTO td_f VALUES (2, '2020-03-09');
SELECT id FROM td_f WHERE TO_DATE(d, 'YYYY-MM-DD') >= DATE '2020-03-09';
DROP TABLE td_f;
```

