# NUMTODSINTERVAL

## 语法

```
NUMTODSINTERVAL(n, interval_unit)
```

## 用途

`NUMTODSINTERVAL` 将数值转换为 `INTERVAL DAY TO SECOND`。

- `n`：数值。

- `interval_unit`：单位，取 `DAY`、`HOUR`、`MINUTE` 或 `SECOND`。

返回日秒间隔。

## 参数

- `n`：数值。

- `interval_unit`：单位，取 `DAY`、`HOUR`、`MINUTE` 或 `SECOND`。

## 返回值

返回日秒间隔。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把数值转换为日间隔：

```sql
SELECT NUMTODSINTERVAL(1, 'DAY') FROM SYS_DUMMY;
SELECT NUMTODSINTERVAL(1, NULL) FROM SYS_DUMMY;
```

下面的语句把表中的天数转换成日秒间隔，再加到日期上：

```sql
CREATE TABLE nds_demo (id INT, n NUMBER);
INSERT INTO nds_demo VALUES (1, 1);
INSERT INTO nds_demo VALUES (2, 2);
SELECT id, NUMTODSINTERVAL(n, 'DAY') FROM nds_demo ORDER BY id;
SELECT id, DATE '2020-03-08' + NUMTODSINTERVAL(n, 'DAY') FROM nds_demo ORDER BY id;
DROP TABLE nds_demo;
```

单位可以是 `DAY`、`HOUR`、`MINUTE` 或 `SECOND`。转换后的间隔可以加到日期上。

下面的语句按小时、分钟和秒转换，并按转换结果过滤：

```sql
SELECT NUMTODSINTERVAL(2, 'HOUR') FROM SYS_DUMMY;
SELECT NUMTODSINTERVAL(30, 'MINUTE') FROM SYS_DUMMY;
SELECT NUMTODSINTERVAL(15, 'SECOND') FROM SYS_DUMMY;

CREATE TABLE nds_f (id INT, n NUMBER);
INSERT INTO nds_f VALUES (1, 1);
INSERT INTO nds_f VALUES (2, 3);
SELECT id FROM nds_f WHERE NUMTODSINTERVAL(n, 'DAY') > NUMTODSINTERVAL(1, 'DAY');
DROP TABLE nds_f;
```

