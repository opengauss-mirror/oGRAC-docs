# TRY_GET_LOCK

## 语法

```
TRY_GET_LOCK(lock_name)
```

## 用途

`TRY_GET_LOCK` 尝试立即获取指定名称的用户锁。获取成功后用 [RELEASE_LOCK](release_lock.md) 释放。

## 参数

- `lock_name`：锁名。

## 返回值

获取成功时返回 `1`。

## 空值

锁名为 `NULL` 时报错。

## 示例

下面的语句获取并释放锁：

```sql
SELECT TRY_GET_LOCK('doc_lk2') FROM SYS_DUMMY;
SELECT RELEASE_LOCK('doc_lk2') FROM SYS_DUMMY;
```

下面的语句在表操作前后使用同一把锁：

```sql
CREATE TABLE try_get_lock_demo (id INT);
INSERT INTO try_get_lock_demo VALUES (1);
SELECT TRY_GET_LOCK('doc_lk2b') FROM SYS_DUMMY;
SELECT RELEASE_LOCK('doc_lk2b') FROM SYS_DUMMY;
SELECT id FROM try_get_lock_demo;
DROP TABLE try_get_lock_demo;
```

