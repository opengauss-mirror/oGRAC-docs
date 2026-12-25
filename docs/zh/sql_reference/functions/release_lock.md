# RELEASE_LOCK

## 语法

```
RELEASE_LOCK(lock_name)
```

## 用途

`RELEASE_LOCK` 释放当前会话持有的用户锁。锁名应与 [GET_LOCK](get_lock.md) 或 [TRY_GET_LOCK](try_get_lock.md) 获取时使用的名称一致。

## 参数

- `lock_name`：锁名。

## 返回值

释放成功时返回 `1`。

## 空值

锁名为 `NULL` 时报错。

## 示例

下面的语句获取锁后立即释放：

```sql
SELECT GET_LOCK('doc_lk3', 1) FROM SYS_DUMMY;
SELECT RELEASE_LOCK('doc_lk3') FROM SYS_DUMMY;
```

下面的语句在表操作后释放锁：

```sql
CREATE TABLE rlk_demo (id INT);
INSERT INTO rlk_demo VALUES (1);
SELECT GET_LOCK('doc_lk3b', 1) FROM SYS_DUMMY;
SELECT id FROM rlk_demo;
SELECT RELEASE_LOCK('doc_lk3b') FROM SYS_DUMMY;
DROP TABLE rlk_demo;
```

