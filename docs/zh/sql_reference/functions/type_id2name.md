# TYPE_ID2NAME

## 语法

```
TYPE_ID2NAME(type_id)
```

## 用途

`TYPE_ID2NAME` 把内部类型编号转换成类型名。无法识别的编号返回 `UNKNOWN_TYPE`。

## 参数

- `type_id`：类型编号。

## 返回值

返回类型名。

## 空值

`type_id` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把类型编号转成类型名：

```sql
SELECT TYPE_ID2NAME(1) FROM SYS_DUMMY;
SELECT TYPE_ID2NAME(NULL) FROM SYS_DUMMY;
```

下面的语句把表中保存的类型编号转成类型名：

```sql
CREATE TABLE tid_demo (id INT, type_id INT);
INSERT INTO tid_demo VALUES (1, 1);
INSERT INTO tid_demo VALUES (2, 2);
SELECT id, TYPE_ID2NAME(type_id) FROM tid_demo ORDER BY id;
DROP TABLE tid_demo;
```

