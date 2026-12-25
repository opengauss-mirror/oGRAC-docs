# CONNECTION_ID

## 语法

```
CONNECTION_ID()
```

## 用途

`CONNECTION_ID` 返回当前会话的连接标识。同一会话中多次调用返回同一值。

## 参数

- 无参数。

## 返回值

返回连接标识。同一会话中多次调用返回同一值。不同会话返回不同值。

## 空值

该函数不接受参数。

## 示例

下面的语句返回当前连接标识：

```sql
SELECT CONNECTION_ID() FROM SYS_DUMMY;
SELECT CONNECTION_ID() FROM SYS_DUMMY;
```

下面的语句把连接标识与表中的行一起查询：

```sql
CREATE TABLE cid_demo (id INT);
INSERT INTO cid_demo VALUES (1);
SELECT id, CONNECTION_ID() FROM cid_demo;
DROP TABLE cid_demo;
```

