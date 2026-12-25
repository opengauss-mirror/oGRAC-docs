# RAWTOHEX

## 语法

```
RAWTOHEX(raw)
```

## 用途

`RAWTOHEX` 将 `RAW` 转换为十六进制字符串。

- `raw`：`RAW` 表达式。

逆运算见 [HEXTORAW](hextoraw.md)。

## 参数

- `raw`：`RAW` 表达式。

## 返回值

返回十六进制字符串。`RAWTOHEX(HEXTORAW('A1'))` 返回 `A1`。

## 空值

`raw` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把 `RAW` 转回十六进制字符串：

```sql
SELECT RAWTOHEX(HEXTORAW('A1')) FROM SYS_DUMMY;
SELECT RAWTOHEX(HEXTORAW('00FF')) FROM SYS_DUMMY;
SELECT RAWTOHEX(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的 RAW 转换成十六进制字符串：

```sql
CREATE TABLE rth_demo (id INT, r RAW(4));
INSERT INTO rth_demo VALUES (1, HEXTORAW('A1B2'));
INSERT INTO rth_demo VALUES (2, HEXTORAW('FF'));
SELECT id, RAWTOHEX(r) FROM rth_demo ORDER BY id;
DROP TABLE rth_demo;
```

返回十六进制字符串。逆转换见 [HEXTORAW](hextoraw.md)。

下面的语句按十六进制结果过滤：

```sql
CREATE TABLE rth_f (id INT, r RAW(4));
INSERT INTO rth_f VALUES (1, HEXTORAW('A1B2'));
INSERT INTO rth_f VALUES (2, HEXTORAW('FF'));
SELECT id FROM rth_f WHERE RAWTOHEX(r) = 'A1B2';
DROP TABLE rth_f;
```

