# TO_YMINTERVAL

## 语法

```
TO_YMINTERVAL('years-months')
```

## 用途

`TO_YMINTERVAL` 把字符值转换成 `INTERVAL YEAR TO MONTH`。

- 输入格式为 `years-months`，例如 `'01-02'` 表示 1 年 2 个月。

返回年月间隔。日时间隔见 [TO_DSINTERVAL](to_dsinterval.md)。

## 参数

- 输入格式为 `years-months`，例如 `'01-02'` 表示 1 年 2 个月。

## 返回值

返回年月间隔。

## 空值

输入为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把字符串转换成年月间隔：

```sql
SELECT TO_YMINTERVAL('01-02') FROM SYS_DUMMY;
SELECT TO_YMINTERVAL(NULL) FROM SYS_DUMMY;
SELECT TO_YMINTERVAL('00-03') FROM SYS_DUMMY;
```

下面的语句把表中的年月字符串转换成间隔：

```sql
CREATE TABLE tym_demo (id INT, s VARCHAR2(20));
INSERT INTO tym_demo VALUES (1, '1-2');
INSERT INTO tym_demo VALUES (2, '0-3');
SELECT id, TO_YMINTERVAL(s) FROM tym_demo ORDER BY id;
DROP TABLE tym_demo;
```

输入格式通常是 `年-月`。日秒间隔见 [TO_DSINTERVAL](to_dsinterval.md)。

下面的语句把转换后的年月间隔加到日期上：

```sql
CREATE TABLE tym_f (id INT, s VARCHAR2(20));
INSERT INTO tym_f VALUES (1, '1-2');
SELECT id, DATE '2020-03-08' + TO_YMINTERVAL(s) FROM tym_f;
DROP TABLE tym_f;
```

下面的语句演示把年月间隔文本转换成间隔值：

```sql
SELECT TO_YMINTERVAL('01-02') FROM SYS_DUMMY;
```
