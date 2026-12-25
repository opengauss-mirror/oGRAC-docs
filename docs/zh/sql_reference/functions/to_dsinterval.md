# TO_DSINTERVAL

## 语法

```
TO_DSINTERVAL(char)
```

## 用途

`TO_DSINTERVAL` 将字符串转换为 `INTERVAL DAY TO SECOND`。

- `char`：间隔字符串，例如 `'1 02:03:04'`。

年月间隔见 [TO_YMINTERVAL](to_yminterval.md)。按数值构造间隔见 [NUMTODSINTERVAL](numtodsinterval.md)。

## 参数

- `char`：间隔字符串，例如 `'1 02:03:04'`。

## 返回值

返回日秒间隔。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把间隔字符串转换为日秒间隔：

```sql
SELECT TO_DSINTERVAL('1 02:03:04') FROM SYS_DUMMY;
SELECT TO_DSINTERVAL(NULL) FROM SYS_DUMMY;
SELECT TO_DSINTERVAL('0 01:00:00') FROM SYS_DUMMY;
```

下面的语句把表中的间隔字符串转换成日秒间隔：

```sql
CREATE TABLE tds_demo (id INT, s VARCHAR2(30));
INSERT INTO tds_demo VALUES (1, '1 02:03:04');
INSERT INTO tds_demo VALUES (2, '0 01:00:00');
SELECT id, TO_DSINTERVAL(s) FROM tds_demo ORDER BY id;
DROP TABLE tds_demo;
```

输入格式通常是 `日 时:分:秒`。年月间隔见 [TO_YMINTERVAL](to_yminterval.md)。

下面的语句把转换后的间隔加到日期上：

```sql
CREATE TABLE tds_f (id INT, s VARCHAR2(30));
INSERT INTO tds_f VALUES (1, '1 02:03:04');
SELECT id, DATE '2020-03-08' + TO_DSINTERVAL(s) FROM tds_f;
DROP TABLE tds_f;
```

下面的语句演示把日时间隔文本转换成间隔值：

```sql
SELECT TO_DSINTERVAL('1 02:03:04') FROM SYS_DUMMY;
```
