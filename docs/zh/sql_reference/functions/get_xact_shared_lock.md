# GET_XACT_SHARED_LOCK

## 语法

```
GET_XACT_SHARED_LOCK(lock_name [, timeout])
```

## 用途

`GET_XACT_SHARED_LOCK` 获取事务级共享用户锁。锁在当前事务结束时释放。

## 参数

- `lock_name`：锁名。
- `timeout`：等待秒数。可以省略。

## 返回值

获取成功时返回 `1`。

## 空值

锁名为 `NULL` 时报错。

## 示例

下面的语句获取并释放锁：

```sql
SELECT GET_XACT_SHARED_LOCK('doc_xslk1', 1) FROM SYS_DUMMY;
SELECT GET_XACT_SHARED_LOCK('doc_xslk1') FROM SYS_DUMMY;
```

下面的语句在表操作前后使用同一把锁：

```sql
CREATE TABLE get_xact_shared_lock_demo (id INT);
INSERT INTO get_xact_shared_lock_demo VALUES (1);
SELECT GET_XACT_SHARED_LOCK('doc_xslk1b', 1) FROM SYS_DUMMY;
SELECT id FROM get_xact_shared_lock_demo;
DROP TABLE get_xact_shared_lock_demo;
```

