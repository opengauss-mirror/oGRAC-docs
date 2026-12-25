# 空值条件

判断空值只能使用 `IS NULL` 和 `IS NOT NULL`。比较操作符不能判断空值。

```
expr IS [NOT] NULL
```

| 条件 | 运算 | 示例 |
| --- | --- | --- |
| `IS NULL` | 表达式为空时为真 | `SELECT 1 FROM SYS_DUMMY WHERE NULL IS NULL;` |
| `IS NOT NULL` | 表达式不为空时为真 | `SELECT 1 FROM SYS_DUMMY WHERE 1 IS NOT NULL;` |

## IS NULL

`expr IS NULL` 在 `expr` 为 `NULL` 时为真，否则为假。该条件本身不会得到未知。

```sql
SELECT 1 FROM SYS_DUMMY WHERE NULL IS NULL;
SELECT 1 FROM SYS_DUMMY WHERE 1 IS NULL;
```

第一条语句返回一行。第二条语句不返回行。

## IS NOT NULL

`expr IS NOT NULL` 在 `expr` 不为 `NULL` 时为真，否则为假。

```sql
SELECT 1 FROM SYS_DUMMY WHERE 1 IS NOT NULL;
SELECT 1 FROM SYS_DUMMY WHERE NULL IS NOT NULL;
```

## 不要用等号判断空值

`= NULL` 和 `!= NULL` 的结果都是未知，`WHERE` 不会返回行。即使两侧都是 `NULL`，`NULL = NULL` 也不是真。

```sql
SELECT 1 FROM SYS_DUMMY WHERE NULL = NULL;
SELECT 1 FROM SYS_DUMMY WHERE NULL != NULL;
SELECT 1 FROM SYS_DUMMY WHERE NULL IS NULL;
```

前两条语句不返回行。第三条语句返回一行。

## 表中的空值

列值为空时，只能用空值条件选出这些行。

```sql
CREATE TABLE null_demo (id INT, comm NUMBER);
INSERT INTO null_demo VALUES (1, NULL);
INSERT INTO null_demo VALUES (2, 100);
SELECT id FROM null_demo WHERE comm IS NULL;
SELECT id FROM null_demo WHERE comm IS NOT NULL;
DROP TABLE null_demo;
```

空值在函数、比较和条件中的其他规则见 [NULL](../basic_elements/nulls.md)。

## 与其他条件组合

空值条件可以和比较条件一起使用。下面的语句选出佣金为空，或佣金不为空且大于 100 的行：

```sql
CREATE TABLE null_demo (id INT, comm NUMBER);
INSERT INTO null_demo VALUES (1, NULL);
INSERT INTO null_demo VALUES (2, 100);
INSERT INTO null_demo VALUES (3, 200);
SELECT id FROM null_demo WHERE comm IS NULL OR comm > 100 ORDER BY id;
SELECT id, NVL(comm, 0) FROM null_demo ORDER BY id;
DROP TABLE null_demo;
```

需要把空值当成 0 再比较时，使用 `NVL`。`comm IS NULL` 只判断是否为空，不会把空值改成 0。

## 使用限制

- 判断空值只能使用 `IS NULL` 和 `IS NOT NULL`。
- `= NULL` 和 `!= NULL` 的结果都是未知。
- `IS NULL` 和 `IS NOT NULL` 本身不会得到未知。
- 空值行不会出现在 `NOT BETWEEN`、普通比较或 `IN` 的匹配结果中。

## 在更新中使用空值条件

```sql
CREATE TABLE null_upd (id INT, comm NUMBER);
INSERT INTO null_upd VALUES (1, NULL);
INSERT INTO null_upd VALUES (2, 100);
UPDATE null_upd SET comm = 0 WHERE comm IS NULL;
SELECT id, comm FROM null_upd ORDER BY id;
DROP TABLE null_upd;
```

`comm IS NULL` 选出空值行。更新后，这些行不再为空。
