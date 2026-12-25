# NVL2

## 语法

```
NVL2(expr1, expr2, expr3)
```

## 用途

`NVL2` 根据第一个参数是否为空，返回另外两个参数之一。

- `expr1`：待检查的表达式。

- `expr2`：`expr1` 非空时的返回值。

- `expr3`：`expr1` 为空时的返回值。

- `expr1` 不为 `NULL` 时返回 `expr2`。

- `expr1` 为 `NULL` 时返回 `expr3`。

`expr2` 和 `expr3` 的类型应兼容。

## 参数

- `expr1`：待检查的表达式。

- `expr2`：`expr1` 非空时的返回值。

- `expr3`：`expr1` 为空时的返回值。

## 返回值

`expr1` 不为 `NULL` 时返回 `expr2`。`expr1` 为 `NULL` 时返回 `expr3`。

## 空值

`expr1` 为 `NULL` 时返回 `expr3`。`expr1` 不为 `NULL` 时返回 `expr2`。

## 示例

下面的语句按第一个参数是否为空选择返回值：

```sql
SELECT NVL2(NULL, 1, 0) FROM SYS_DUMMY;
SELECT NVL2(10, 1, 0) FROM SYS_DUMMY;
SELECT NVL2(comm, 'Y', 'N') FROM (SELECT NULL AS comm FROM SYS_DUMMY);
```

下面的语句按佣金是否为空返回不同标记：

```sql
CREATE TABLE nvl2_demo (id INT, comm NUMBER);
INSERT INTO nvl2_demo VALUES (1, NULL);
INSERT INTO nvl2_demo VALUES (2, 100);
SELECT id, NVL2(comm, 'Y', 'N') FROM nvl2_demo ORDER BY id;
DROP TABLE nvl2_demo;
```

下面的语句按 `NVL2` 结果过滤，并同时返回原值和标记：

```sql
SELECT NVL2(NULL, 'Y', 'N'), NVL2(1, 'Y', 'N') FROM SYS_DUMMY;

CREATE TABLE nvl2_f (id INT, comm NUMBER);
INSERT INTO nvl2_f VALUES (1, NULL);
INSERT INTO nvl2_f VALUES (2, 100);
SELECT id, comm, NVL2(comm, 'Y', 'N') FROM nvl2_f ORDER BY id;
SELECT id FROM nvl2_f WHERE NVL2(comm, 'Y', 'N') = 'N';
DROP TABLE nvl2_f;
```

下面的语句演示按是否为空返回不同值：

```sql
SELECT NVL2(NULL, 'Y', 'N') FROM SYS_DUMMY;
SELECT NVL2(1, 'Y', 'N') FROM SYS_DUMMY;
```
