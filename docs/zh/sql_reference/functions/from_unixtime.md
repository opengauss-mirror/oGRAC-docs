# FROM_UNIXTIME

## 语法

```
FROM_UNIXTIME(unix_timestamp [, fmt])
```

## 用途

`FROM_UNIXTIME` 把 Unix 时间戳转换成日期时间。`FROM_UNIXTIME(0)` 对应当前会话时区下的纪元起点。

- `unix_timestamp`：Unix 秒数。

- `fmt`：输出格式模型。省略时返回日期时间。写出格式模型时返回字符串。可用元素见 [格式模型](../basic_elements/format_models.md)。

## 参数

- `unix_timestamp`：Unix 秒数。

- `fmt`：输出格式模型。例如 `'YYYY-MM-DD'` 或 `'YYYY-MM-DD HH24:MI:SS'`。

## 返回值

省略 `fmt` 时返回日期时间。写出 `fmt` 时返回按该格式生成的字符串。

## 空值

`unix_timestamp` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把 Unix 时间戳转成日期时间：

```sql
SELECT FROM_UNIXTIME(0) FROM SYS_DUMMY;
SELECT FROM_UNIXTIME(UNIX_TIMESTAMP(DATE '2020-03-08')) FROM SYS_DUMMY;
SELECT FROM_UNIXTIME(NULL) FROM SYS_DUMMY;
SELECT FROM_UNIXTIME(0, 'YYYY-MM-DD') FROM SYS_DUMMY;
SELECT FROM_UNIXTIME(0, 'YYYY-MM-DD HH24:MI:SS') FROM SYS_DUMMY;
```

下面的语句把表中的 Unix 时间戳转成日期时间：

```sql
CREATE TABLE fut_demo (id INT, ts NUMBER);
INSERT INTO fut_demo VALUES (1, 0);
INSERT INTO fut_demo VALUES (2, 86400);
SELECT id, FROM_UNIXTIME(ts) FROM fut_demo ORDER BY id;
DROP TABLE fut_demo;
```
