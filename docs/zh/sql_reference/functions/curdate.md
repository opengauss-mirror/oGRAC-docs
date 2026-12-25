# CURDATE

## 语法

```
CURDATE
```

## 用途

`CURDATE` 返回会话时区中的当前日期时间。它与 [CURRENT_DATE](current_date.md) 返回同类结果。

返回 `DATE`，包含年、月、日、时、分、秒，不含小数秒。会话时区变化后，同一时刻的返回值可能不同。数据库服务器当前日期时间见 [SYSDATE](sysdate.md)。

在同一条 SQL 语句中，`CURDATE` 通常返回同一个值。

## 参数

该函数不接受参数。

## 返回值

返回 `DATE`。显示格式受会话参数 `NLS_DATE_FORMAT` 影响。需要固定显示格式时，使用 `TO_CHAR`。

## 空值

该函数不接受参数，返回会话时区中的当前日期时间，不返回 `NULL`。

## 示例

下面的语句返回会话时区中的当前日期，并与 `CURRENT_DATE` 对照：

```sql
SELECT CURDATE FROM SYS_DUMMY;
SELECT CURDATE, CURRENT_DATE FROM SYS_DUMMY;
SELECT TO_CHAR(CURDATE, 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

下面的语句把当前会话日期和表中的入职日期一起返回：

```sql
CREATE TABLE curd_demo (id INT, hire_date DATE);
INSERT INTO curd_demo VALUES (1, DATE '2020-03-08');
SELECT id, hire_date, CURDATE FROM curd_demo;
SELECT id FROM curd_demo WHERE hire_date < CURDATE;
DROP TABLE curd_demo;
```
