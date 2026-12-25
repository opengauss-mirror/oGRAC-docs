# LAST_INSERT_ID

## 语法

```
LAST_INSERT_ID([expr])
```

## 用途

`LAST_INSERT_ID` 返回最近一次插入生成的自增值。给出参数时，把该值设为后续返回值。

## 参数

- `expr`：可选。给出时，把该值设为 `LAST_INSERT_ID` 的当前值。

## 返回值

返回最近一次自增值，或返回刚设置的值。当前会话尚未插入自增值时，`LAST_INSERT_ID()` 返回 `0`。

## 空值

`expr` 为 `NULL` 时按空值处理。

## 示例

下面的语句读取并设置最近插入标识：

```sql
SELECT LAST_INSERT_ID() FROM SYS_DUMMY;
SELECT LAST_INSERT_ID(5) FROM SYS_DUMMY;
SELECT LAST_INSERT_ID() FROM SYS_DUMMY;
```

下面的语句在插入自增列后读取最近标识：

```sql
CREATE TABLE lid_demo (id SERIAL PRIMARY KEY, name VARCHAR2(20));
INSERT INTO lid_demo (name) VALUES ('A');
SELECT LAST_INSERT_ID() FROM SYS_DUMMY;
DROP TABLE lid_demo;
```

