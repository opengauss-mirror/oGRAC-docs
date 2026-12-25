# GSCN2DATE

## 语法

```
GSCN2DATE(gscn)
```

## 用途

`GSCN2DATE` 把全局系统变更号转换成对应时间。

## 参数

- `gscn`：全局系统变更号。

## 返回值

返回日期时间。

## 空值

`gscn` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把全局系统变更号转成时间：

```sql
SELECT GSCN2DATE(1) FROM SYS_DUMMY;
SELECT GSCN2DATE(NULL) FROM SYS_DUMMY;
```

下面的语句把表中保存的全局系统变更号转成时间：

```sql
CREATE TABLE gscn_demo (id INT, gscn NUMBER);
INSERT INTO gscn_demo VALUES (1, 1);
INSERT INTO gscn_demo VALUES (2, 2);
SELECT id, GSCN2DATE(gscn) FROM gscn_demo ORDER BY id;
DROP TABLE gscn_demo;
```

