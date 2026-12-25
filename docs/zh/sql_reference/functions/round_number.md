# ROUND (number)

## 语法

```
ROUND(n [, integer])
```

## 用途

`ROUND` 把数值 `n` 四舍五入到指定位数。日期舍入见 [ROUND (date)](round_date.md)。

- `n`：数值表达式。

- `integer`：保留的小数位数。省略时按 0 处理。负数表示向小数点左侧取整。

返回舍入后的数值。`n` 为 `NULL` 时返回 `NULL`。

## 参数

- `n`：数值表达式。

- `integer`：保留的小数位数。省略时按 0 处理。负数表示向小数点左侧取整。

## 返回值

返回舍入后的数值。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句按不同位数舍入数值：

```sql
SELECT ROUND(15.193, 1) FROM SYS_DUMMY;
SELECT ROUND(15.193) FROM SYS_DUMMY;
SELECT ROUND(15.193, 2) FROM SYS_DUMMY;
SELECT ROUND(155.193, -1) FROM SYS_DUMMY;
```

下面的语句把数值四舍五入到一位小数：

```sql
CREATE TABLE rn_demo (id INT, n NUMBER);
INSERT INTO rn_demo VALUES (1, 15.193);
INSERT INTO rn_demo VALUES (2, 15.5);
INSERT INTO rn_demo VALUES (3, -15.55);
SELECT id, ROUND(n, 1), ROUND(n) FROM rn_demo ORDER BY id;
DROP TABLE rn_demo;
```

负数位数向小数点左侧取整。下面的语句按舍入结果过滤：

```sql
SELECT ROUND(155.193, -1) FROM SYS_DUMMY;
SELECT ROUND(155.193, -2) FROM SYS_DUMMY;
SELECT ROUND(-15.55, 1) FROM SYS_DUMMY;

CREATE TABLE rn_f (id INT, n NUMBER);
INSERT INTO rn_f VALUES (1, 15.193);
INSERT INTO rn_f VALUES (2, 15.5);
SELECT id FROM rn_f WHERE ROUND(n, 1) >= 15.5;
DROP TABLE rn_f;
```

