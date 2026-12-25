# RELEASE_SHARED_LOCK

## 语法

```
RELEASE_SHARED_LOCK(lock_name)
```

## 用途

`RELEASE_SHARED_LOCK` 释放当前会话持有的共享用户锁。锁名应与获取共享锁时使用的名称一致。

## 参数

- `lock_name`：锁名。

## 返回值

释放成功时返回 `1`。

## 空值

锁名为 `NULL` 时报错。

## 示例

下面的语句获取共享锁后立即释放：

```sql
SELECT GET_SHARED_LOCK('doc_slk3', 1) FROM SYS_DUMMY;
SELECT RELEASE_SHARED_LOCK('doc_slk3') FROM SYS_DUMMY;
```

下面的语句在表操作后释放共享锁：

```sql
CREATE TABLE rslk_demo (id INT);
INSERT INTO rslk_demo VALUES (1);
SELECT GET_SHARED_LOCK('doc_slk3b', 1) FROM SYS_DUMMY;
SELECT id FROM rslk_demo;
SELECT RELEASE_SHARED_LOCK('doc_slk3b') FROM SYS_DUMMY;
DROP TABLE rslk_demo;
```

