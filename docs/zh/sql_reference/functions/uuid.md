# UUID

## 语法

```
UUID()
```

## 用途

`UUID` 返回一个全局唯一标识。它与 [SYS_GUID](sys_guid.md) 使用同一生成方式，返回十六进制字符串。

## 参数

- 无参数。

## 返回值

返回唯一标识字符串。一种返回形式是 `286ED488E62A0D330C63F6B1EBA1D890`。每次调用通常返回不同值。

## 空值

该函数不接受参数。

## 示例

下面的语句生成唯一标识：

```sql
SELECT UUID() FROM SYS_DUMMY;
SELECT LENGTH(UUID()) FROM SYS_DUMMY;
```

下面的语句把唯一标识写入表中：

```sql
CREATE TABLE uuid_demo (id INT, uid VARCHAR2(64));
INSERT INTO uuid_demo VALUES (1, UUID());
SELECT id FROM uuid_demo WHERE uid IS NOT NULL;
DROP TABLE uuid_demo;
```

