# LNNVL

## 语法

```
LNNVL(condition)
```

## 用途

`LNNVL` 对条件取反，并把 `NULL` 条件视为真。

- `condition`：比较条件。

普通 `NOT` 遇到未知结果时仍返回未知。`LNNVL` 在条件为未知时返回真，适合在条件可能为 `NULL` 时筛选行。

## 参数

- `condition`：比较条件。

## 返回值

返回布尔值。`LNNVL(1 = 1)` 返回假。`LNNVL(1 = 2)` 返回真。

## 空值

条件结果为未知时，`LNNVL` 返回真。

## 示例

下面的语句对条件取反：

```sql
SELECT LNNVL(1 = 1) FROM SYS_DUMMY;
SELECT LNNVL(1 = 2) FROM SYS_DUMMY;
SELECT LNNVL(1 = NULL) FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY WHERE LNNVL(dummy = 'Y');
```

下面的语句用 LNNVL 选出佣金为空或不满足条件的行：

```sql
CREATE TABLE lnnvl_demo (id INT, comm NUMBER);
INSERT INTO lnnvl_demo VALUES (1, NULL);
INSERT INTO lnnvl_demo VALUES (2, 100);
INSERT INTO lnnvl_demo VALUES (3, 0);
SELECT id FROM lnnvl_demo WHERE LNNVL(comm >= 100) ORDER BY id;
SELECT id FROM lnnvl_demo WHERE NOT (comm >= 100) ORDER BY id;
DROP TABLE lnnvl_demo;
```

下面的语句用 `LNNVL` 选出佣金为空或不满足条件的行：

```sql
CREATE TABLE lnnvl_f (id INT, comm NUMBER);
INSERT INTO lnnvl_f VALUES (1, NULL);
INSERT INTO lnnvl_f VALUES (2, 100);
INSERT INTO lnnvl_f VALUES (3, 0);
SELECT id FROM lnnvl_f WHERE LNNVL(comm >= 100) ORDER BY id;
DROP TABLE lnnvl_f;
```

