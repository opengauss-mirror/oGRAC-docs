# TRUNC (number)

## 语法

```
TRUNC(n [, integer])
```

## 用途

`TRUNC` 将数值 `n` 截断到小数点右侧 `integer` 位。

- `n`：数值表达式。

- `integer`：保留的小数位数。省略时按 0 处理。负数表示向小数点左侧截断。

返回截断后的数值。`n` 为 `NULL` 时返回 `NULL`。

## 参数

- `n`：数值表达式。

- `integer`：保留的小数位数。省略时按 0 处理。负数表示向小数点左侧截断。

## 返回值

返回截断后的数值。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把数值截断到 1 位小数：

```sql
SELECT TRUNC(15.79, 1) FROM SYS_DUMMY;
SELECT TRUNC(15.79, NULL) FROM SYS_DUMMY;
SELECT TRUNC(15.79) FROM SYS_DUMMY;
SELECT TRUNC(-15.79, 1) FROM SYS_DUMMY;
SELECT TRUNC(155.193, -1) FROM SYS_DUMMY;
SELECT TRUNC(155.193, -2) FROM SYS_DUMMY;
```

下面的语句截断数值的小数部分：

```sql
CREATE TABLE tnu_demo (id INT, n NUMBER);
INSERT INTO tnu_demo VALUES (1, 15.79);
INSERT INTO tnu_demo VALUES (2, -15.79);
SELECT id, TRUNC(n, 1), TRUNC(n) FROM tnu_demo ORDER BY id;
DROP TABLE tnu_demo;
```

下面的语句按截断后的整数过滤：

```sql
CREATE TABLE tnu_f (id INT, n NUMBER);
INSERT INTO tnu_f VALUES (1, 15.79);
INSERT INTO tnu_f VALUES (2, 8);
SELECT id FROM tnu_f WHERE TRUNC(n) = 15;
DROP TABLE tnu_f;
```

