# GETUTCDATE

## 语法

```
GETUTCDATE()
```

## 用途

`GETUTCDATE` 返回 UTC 当前日期时间。它与 [UTC_DATE](utc_date.md) 返回同类结果。

## 参数

- 无参数。

## 返回值

返回 UTC 日期时间。一种返回形式是 `2026-12-24 14:40:49.706708 +00:00`。

## 空值

该函数不接受参数。

## 示例

下面的语句返回 UTC 当前日期时间：

```sql
SELECT GETUTCDATE() FROM SYS_DUMMY;
SELECT UTC_DATE() FROM SYS_DUMMY;
```

下面的语句把 UTC 当前时间写入表中：

```sql
CREATE TABLE gud_demo (id INT, ts TIMESTAMP);
INSERT INTO gud_demo VALUES (1, GETUTCDATE());
SELECT id FROM gud_demo WHERE ts IS NOT NULL;
DROP TABLE gud_demo;
```

