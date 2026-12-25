# VERSION

## 语法

```
VERSION()
```

## 用途

`VERSION` 返回当前数据库版本字符串。

## 参数

- 无参数。

## 返回值

返回版本字符串。

## 空值

该函数不接受参数。

## 示例

下面的语句返回版本信息：

```sql
SELECT VERSION() FROM SYS_DUMMY;
SELECT LENGTH(VERSION()) FROM SYS_DUMMY;
SELECT VERSION FROM DV_VERSION;
```

下面的语句把版本信息与常量一起查询：

```sql
CREATE TABLE ver_demo (id INT);
INSERT INTO ver_demo VALUES (1);
SELECT id, VERSION() FROM ver_demo;
DROP TABLE ver_demo;
```

