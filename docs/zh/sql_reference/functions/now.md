# NOW

## 语法

```
NOW([fractional_seconds_precision])
```

## 用途

`NOW` 返回当前日期时间，包含小数秒和时区。可以写出小数秒精度，取值 0 到 6。它与 [CURRENT_TIMESTAMP](current_timestamp.md) 返回同类结果。同一条语句中多次调用时，返回同一时刻。

## 参数

- `fractional_seconds_precision`：小数秒精度，取值 0 到 6。省略时使用默认精度。

## 返回值

返回当前时间戳，包含小数秒和时区。一种返回形式是 `2026-12-24 22:40:49.706501 +08:00`。

## 空值

该函数返回当前时间戳，不返回 `NULL`。

## 示例

下面的语句返回当前时间：

```sql
SELECT NOW() FROM SYS_DUMMY;
SELECT NOW(0) FROM SYS_DUMMY;
SELECT NOW(3) FROM SYS_DUMMY;
SELECT NOW(6) FROM SYS_DUMMY;
```

下面的语句把当前时间写入表中：

```sql
CREATE TABLE now_demo (id INT, ts TIMESTAMP);
INSERT INTO now_demo VALUES (1, NOW());
SELECT id FROM now_demo WHERE ts IS NOT NULL;
DROP TABLE now_demo;
```

