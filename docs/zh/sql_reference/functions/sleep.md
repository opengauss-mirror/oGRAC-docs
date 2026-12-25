# SLEEP

## 语法

```
SLEEP(seconds)
```

## 用途

`SLEEP` 让当前语句等待指定秒数，然后返回。等待时间必须是正数。`0` 和负数会报错。

## 参数

- `seconds`：等待秒数。必须是正数。

## 返回值

等待结束后返回空结果。

## 空值

`seconds` 为 `NULL` 时返回 `NULL`，并且不等待。

## 示例

下面的语句等待 1 秒后返回：

```sql
SELECT SLEEP(1) FROM SYS_DUMMY;
```

下面的语句在查询表之前等待 1 秒：

```sql
CREATE TABLE slp_demo (id INT);
INSERT INTO slp_demo VALUES (1);
SELECT SLEEP(1) FROM SYS_DUMMY;
SELECT id FROM slp_demo;
DROP TABLE slp_demo;
```

