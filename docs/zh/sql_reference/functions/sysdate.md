# SYSDATE

## 语法

```
SYSDATE
```

## 用途

`SYSDATE` 返回数据库服务器当前日期和时间。

返回 `DATE` 类型的当前时间，包含年、月、日、时、分、秒，不含小数秒和时区。显示格式受会话参数 `NLS_DATE_FORMAT` 影响。会话时区中的当前日期时间见 [CURRENT_DATE](current_date.md)。

在同一条 SQL 语句中，`SYSDATE` 通常返回同一个值。

## 参数

该函数不接受参数。

## 返回值

返回 `DATE` 类型的当前时间，包含年、月、日、时、分、秒，不含小数秒和时区。显示格式受会话参数 `NLS_DATE_FORMAT` 影响。需要固定显示格式时，使用 `TO_CHAR`。

日期加减数值时，数值表示天数。因此 `SYSDATE + 1` 表示明天的同一时刻。

## 空值

该函数不接受参数，返回数据库当前日期时间，不返回 `NULL`。

## 示例

下面的语句返回当前日期时间，并演示日期加减：

```sql
SELECT SYSDATE FROM SYS_DUMMY;
SELECT TO_CHAR(SYSDATE, 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
SELECT SYSDATE + 1 FROM SYS_DUMMY;
```

下面的语句用当前日期过滤尚未到期的行，并计算入职天数：

```sql
CREATE TABLE sd_demo (id INT, hire_date DATE);
INSERT INTO sd_demo VALUES (1, DATE '2020-03-08');
INSERT INTO sd_demo VALUES (2, SYSDATE + 1);
SELECT id, hire_date, SYSDATE - hire_date AS days FROM sd_demo ORDER BY id;
SELECT id FROM sd_demo WHERE hire_date <= SYSDATE;
DROP TABLE sd_demo;
```

下面的语句按截断后的当前日期过滤：

```sql
CREATE TABLE sd_f (id INT, hire_date DATE);
INSERT INTO sd_f VALUES (1, DATE '2020-03-08');
INSERT INTO sd_f VALUES (2, SYSDATE + 1);
SELECT id FROM sd_f WHERE hire_date < TRUNC(SYSDATE);
DROP TABLE sd_f;
```

下面的语句返回明天和昨天的日期：

```sql
SELECT SYSDATE + 1, SYSDATE - 1 FROM SYS_DUMMY;
SELECT TO_CHAR(SYSDATE + 1, 'YYYY-MM-DD') FROM SYS_DUMMY;
```

下面的语句演示日期加减：

```sql
SELECT SYSDATE FROM SYS_DUMMY;
SELECT SYSDATE + 1 FROM SYS_DUMMY;
SELECT SYSDATE - 1 FROM SYS_DUMMY;
```

下面的语句演示把当前日期写入表列：

```sql
CREATE TABLE sd_t4 (id INT, ts DATE);
INSERT INTO sd_t4 VALUES (1, SYSDATE);
SELECT id FROM sd_t4 WHERE ts IS NOT NULL;
DROP TABLE sd_t4;
```

下面的语句演示用当前日期过滤：

```sql
CREATE TABLE sd_f6 (id INT, ts DATE);
INSERT INTO sd_f6 VALUES (1, SYSDATE);
SELECT id FROM sd_f6 WHERE ts <= SYSDATE;
DROP TABLE sd_f6;
```
