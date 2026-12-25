# SCN2DATE

## 语法

```
SCN2DATE(scn)
```

## 用途

`SCN2DATE` 把系统变更号转换成对应时间。

## 参数

- `scn`：系统变更号。

## 返回值

返回日期时间。

## 空值

`scn` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把系统变更号转成时间：

```sql
SELECT SCN2DATE(1) FROM SYS_DUMMY;
SELECT SCN2DATE(NULL) FROM SYS_DUMMY;
```

下面的语句把表中保存的系统变更号转成时间：

```sql
CREATE TABLE scn_demo (id INT, scn NUMBER);
INSERT INTO scn_demo VALUES (1, 1);
INSERT INTO scn_demo VALUES (2, 2);
SELECT id, SCN2DATE(scn) FROM scn_demo ORDER BY id;
DROP TABLE scn_demo;
```

