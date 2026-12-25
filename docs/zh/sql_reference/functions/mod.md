# MOD

## 语法

```
MOD(n1, n2)
```

## 用途

`MOD` 返回 `n2` 除 `n1` 的余数。

- `n1`：被除数。

- `n2`：除数。`n2` 为 0 时返回 `n1`。

返回余数。余数符号与被除数相同。整数除法也可以使用除法操作符，但除法操作符在除数为 0 时报错。

## 参数

- `n1`：被除数。

- `n2`：除数。`n2` 为 0 时返回 `n1`。

## 返回值

返回余数。`MOD(11, 4)` 返回 3。`MOD(11, 0)` 返回 11。

## 空值

任一参数为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回余数：

```sql
SELECT MOD(11, 4) FROM SYS_DUMMY;
SELECT MOD(11, 0) FROM SYS_DUMMY;
SELECT MOD(-11, 4) FROM SYS_DUMMY;
SELECT MOD(11, NULL) FROM SYS_DUMMY;
```

下面的语句计算余数，并筛出偶数编号：

```sql
CREATE TABLE mod_demo (id INT, a NUMBER, b NUMBER);
INSERT INTO mod_demo VALUES (1, 11, 4);
INSERT INTO mod_demo VALUES (2, 10, 3);
INSERT INTO mod_demo VALUES (3, 8, 2);
SELECT id, MOD(a, b) FROM mod_demo ORDER BY id;
SELECT id FROM mod_demo WHERE MOD(a, 2) = 0;
DROP TABLE mod_demo;
```

除数为 0 时返回被除数。负数被除数的余数符号与被除数相同。

```sql
SELECT MOD(11, 0) FROM SYS_DUMMY;
SELECT MOD(-11, 4) FROM SYS_DUMMY;
SELECT MOD(11.5, 4) FROM SYS_DUMMY;

CREATE TABLE mod_f (id INT, a NUMBER);
INSERT INTO mod_f VALUES (1, 11);
INSERT INTO mod_f VALUES (2, -11);
SELECT id, MOD(a, 4) FROM mod_f ORDER BY id;
DROP TABLE mod_f;
```

