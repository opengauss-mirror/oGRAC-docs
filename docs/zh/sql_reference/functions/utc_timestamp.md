# UTC_TIMESTAMP

## 语法

```
UTC_TIMESTAMP()
```

## 用途

`UTC_TIMESTAMP` 返回 UTC 当前时间戳。同一条语句中多次调用时，返回同一时刻。

## 参数

- 无参数。

## 返回值

返回 UTC 时间戳。一种返回形式是 `2026-12-24 14:45:09`。

## 空值

该函数不接受参数。

## 示例

下面的语句返回 UTC 当前时间：

```sql
SELECT UTC_TIMESTAMP() FROM SYS_DUMMY;
SELECT UTC_TIMESTAMP() FROM SYS_DUMMY;
```

下面的语句把 UTC 当前时间写入表中：

```sql
CREATE TABLE uts_demo (id INT, ts TIMESTAMP);
INSERT INTO uts_demo VALUES (1, UTC_TIMESTAMP());
SELECT id FROM uts_demo WHERE ts IS NOT NULL;
DROP TABLE uts_demo;
```

