# NUMTOYMINTERVAL

## 语法

```
NUMTOYMINTERVAL(n, interval_unit)
```

## 用途

`NUMTOYMINTERVAL` 将数值转换为 `INTERVAL YEAR TO MONTH`。

- `n`：数值。

- `interval_unit`：单位，取 `YEAR` 或 `MONTH`。

返回年月间隔。

## 参数

- `n`：数值。

- `interval_unit`：单位，取 `YEAR` 或 `MONTH`。

## 返回值

返回年月间隔。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把数值转换为月间隔：

```sql
SELECT NUMTOYMINTERVAL(1, 'MONTH') FROM SYS_DUMMY;
SELECT NUMTOYMINTERVAL(1, NULL) FROM SYS_DUMMY;
SELECT NUMTOYMINTERVAL(1, 'YEAR') FROM SYS_DUMMY;
```

下面的语句把表中的年数转换成年月间隔：

```sql
CREATE TABLE nym_demo (id INT, n NUMBER);
INSERT INTO nym_demo VALUES (1, 1);
INSERT INTO nym_demo VALUES (2, 2);
SELECT id, NUMTOYMINTERVAL(n, 'YEAR') FROM nym_demo ORDER BY id;
DROP TABLE nym_demo;
```

单位可以是 `YEAR` 或 `MONTH`。转换后的间隔可以加到日期上。

下面的语句把年月间隔加到日期上，并按转换结果过滤：

```sql
SELECT DATE '2020-03-08' + NUMTOYMINTERVAL(1, 'MONTH') FROM SYS_DUMMY;
SELECT DATE '2020-03-08' + NUMTOYMINTERVAL(1, 'YEAR') FROM SYS_DUMMY;

CREATE TABLE nym_f (id INT, n NUMBER);
INSERT INTO nym_f VALUES (1, 1);
INSERT INTO nym_f VALUES (2, 14);
SELECT id, DATE '2020-03-08' + NUMTOYMINTERVAL(n, 'MONTH') FROM nym_f ORDER BY id;
SELECT id FROM nym_f WHERE NUMTOYMINTERVAL(n, 'MONTH') > NUMTOYMINTERVAL(1, 'YEAR');
DROP TABLE nym_f;
```

