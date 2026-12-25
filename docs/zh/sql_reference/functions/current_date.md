# CURRENT_DATE

## 语法

```
CURRENT_DATE
```

## 用途

`CURRENT_DATE` 返回会话时区中的当前日期时间。同类写法见 [CURDATE](curdate.md)。

返回 `DATE`，包含年、月、日、时、分、秒，不含小数秒。会话时区变化后，同一时刻的返回值可能不同。数据库服务器当前日期时间见 [SYSDATE](sysdate.md)。

在同一条 SQL 语句中，`CURRENT_DATE` 通常返回同一个值。

## 参数

该函数不接受参数。

## 返回值

返回 `DATE`。显示格式受会话参数 `NLS_DATE_FORMAT` 影响。需要固定显示格式时，使用 `TO_CHAR`。

## 空值

该函数不接受参数，返回会话时区中的当前日期时间，不返回 `NULL`。

## 示例

下面的语句返回会话时区中的当前日期，并按固定格式显示：

```sql
SELECT CURRENT_DATE FROM SYS_DUMMY;
SELECT TO_CHAR(CURRENT_DATE, 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
SELECT CURRENT_DATE, SYSDATE FROM SYS_DUMMY;
```

下面的语句把当前会话日期和表中的入职日期一起返回：

```sql
CREATE TABLE cd_demo (id INT, hire_date DATE);
INSERT INTO cd_demo VALUES (1, DATE '2020-03-08');
SELECT id, hire_date, CURRENT_DATE FROM cd_demo;
SELECT id FROM cd_demo WHERE hire_date < CURRENT_DATE;
DROP TABLE cd_demo;
```

同一条语句中，`CURRENT_DATE` 通常返回同一个值。需要固定显示格式时，使用 `TO_CHAR`。

下面的语句把当前会话日期截断到天，并按固定格式显示：

```sql
CREATE TABLE cd_f (id INT, hire_date DATE);
INSERT INTO cd_f VALUES (1, DATE '2020-03-08');
SELECT id, TO_CHAR(TRUNC(CURRENT_DATE), 'YYYY-MM-DD'), CURRENT_DATE - hire_date AS days FROM cd_f;
DROP TABLE cd_f;
```

日期加减数值时，数值表示天数。下面的语句返回明天和昨天的会话日期：

```sql
SELECT CURRENT_DATE + 1, CURRENT_DATE - 1 FROM SYS_DUMMY;
SELECT TO_CHAR(CURRENT_DATE + 1, 'YYYY-MM-DD') FROM SYS_DUMMY;
```

