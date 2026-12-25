# UTC_DATE

## 语法

```
UTC_DATE()
```

## 用途

`UTC_DATE` 返回 UTC 当前日期时间。`GETUTCDATE` 返回同类结果。

## 参数

- 无参数。

## 返回值

返回 UTC 日期时间。一种返回形式是 `2026-12-24 14:42:42.676337 +00:00`。

## 空值

该函数不接受参数。

## 示例

下面的语句返回 UTC 当前日期时间：

```sql
SELECT UTC_DATE() FROM SYS_DUMMY;
SELECT GETUTCDATE() FROM SYS_DUMMY;
```

下面的语句把 UTC 当前时间写入表中：

```sql
CREATE TABLE utd_demo (id INT, ts TIMESTAMP);
INSERT INTO utd_demo VALUES (1, UTC_DATE());
SELECT id FROM utd_demo WHERE ts IS NOT NULL;
DROP TABLE utd_demo;
```

