# 连接操作符

连接操作符处理字符串和大对象字符数据。

| 操作符 | 用途 | 示例 |
| --- | --- | --- |
| `\|\|` | 连接字符串和大对象字符数据 | `SELECT 'Name is ' \|\| dummy FROM SYS_DUMMY;` |

## 结果类型和长度

连接两个字符串的结果仍是字符串。两个操作数都是 `CHAR` 时，结果保留两侧的填充空格，长度等于两侧长度之和。任一操作数是 `VARCHAR2` 或文本字面量时，结果按变长字符串返回。任一操作数是大对象时，结果按大对象返回。

当前字符结果的最大长度为 8000。需要保存更长的字符数据时，使用 `CLOB` 或 `NCLOB`。

连接时保留末尾空格，与操作数是 `CHAR` 还是 `VARCHAR2` 无关。

## 空值

任一操作数为 `NULL` 时，结果等于另一个操作数。两个操作数都是 `NULL` 时，结果为 `NULL`。长度为 0 的字符串按 `NULL` 处理，因此 `'A' || ''` 的结果是 `'A'`。需要把可能为空的表达式明确转换成空串再连接时，使用 `NVL`。

字符值与数值连接时，数值先转换成字符。

也可以使用 [CONCAT](../functions/concat.md) 连接一个或多个字符串。在竖线字符不便书写的环境中，可以用 `CONCAT` 代替 `||`。

## 示例

```sql
SELECT 'Hello' || 'World' FROM SYS_DUMMY;
SELECT 'A' || NULL FROM SYS_DUMMY;
SELECT NULL || NULL FROM SYS_DUMMY;
SELECT 'A' || '' FROM SYS_DUMMY;
SELECT 'A' || 1 FROM SYS_DUMMY;
SELECT TO_CLOB('A') || 'B' FROM SYS_DUMMY;
SELECT CAST('ab' AS CHAR(4)) || CAST('cd' AS CHAR(4)) FROM SYS_DUMMY;
SELECT LENGTH(CAST('ab' AS CHAR(4)) || CAST('cd' AS CHAR(4))) FROM SYS_DUMMY;
SELECT LENGTH(RPAD('a', 4000, 'a') || RPAD('b', 4000, 'b')) FROM SYS_DUMMY;

CREATE TABLE tab1 (col1 VARCHAR2(6), col2 CHAR(6), col3 VARCHAR2(6), col4 CHAR(6));
INSERT INTO tab1 (col1, col2, col3, col4) VALUES ('abc', 'def   ', 'ghi   ', 'jkl');
SELECT col1 || col2 || col3 || col4 AS concatenation FROM tab1;
DROP TABLE tab1;
```

`CHAR(4)` 的 `'ab'` 与另一个 `CHAR(4)` 的 `'cd'` 连接后，长度为 8，中间保留填充空格。最后一条表查询返回 `abcdef   ghi   jkl`，`CHAR` 列和带末尾空格的 `VARCHAR2` 值中的空格都被保留。两个长度为 4000 的字符串连接后，长度为 8000。

连接结果也可以用于过滤：

```sql
CREATE TABLE concat_emp (id INT, first_name VARCHAR2(20), last_name VARCHAR2(20));
INSERT INTO concat_emp VALUES (1, 'A', 'B');
INSERT INTO concat_emp VALUES (2, 'C', NULL);
SELECT id, first_name || last_name AS full_name FROM concat_emp ORDER BY id;
SELECT id FROM concat_emp WHERE first_name || NVL(last_name, '') = 'AB';
DROP TABLE concat_emp;
```

下面的语句连接三个字符串，并按连接结果排序：

```sql
SELECT 'A' || 'B' || 'C' FROM SYS_DUMMY;

CREATE TABLE concat_s (id INT, first_name VARCHAR2(20), last_name VARCHAR2(20));
INSERT INTO concat_s VALUES (1, 'A', 'B');
INSERT INTO concat_s VALUES (2, 'C', 'D');
SELECT id, first_name || '-' || last_name AS full_name FROM concat_s ORDER BY full_name;
DROP TABLE concat_s;
```

## 在更新中使用连接操作符

连接操作符可以写在 `UPDATE` 的 `SET` 子句中。下面的语句把两列连接后写回姓名列：

```sql
CREATE TABLE concat_upd (id INT, first_name VARCHAR2(20), last_name VARCHAR2(20), full_name VARCHAR2(40));
INSERT INTO concat_upd VALUES (1, 'A', 'B', NULL);
UPDATE concat_upd SET full_name = first_name || last_name WHERE id = 1;
SELECT id, full_name FROM concat_upd;
DROP TABLE concat_upd;
```

## 使用限制

- 任一操作数为 `NULL` 时，结果等于另一个操作数。
- 两个操作数都是 `NULL` 时，结果为 `NULL`。
- 长度为 0 的字符串按 `NULL` 处理。
- 当前字符结果的最大长度为 8000。
- `CONCAT` 可以连接一个或多个字符串。

## 连接三个以上字符串

```sql
SELECT 'A' || 'B' || 'C' FROM SYS_DUMMY;
SELECT CONCAT('A', 'B', 'C') FROM SYS_DUMMY;
SELECT CONCAT(CONCAT('A', 'B'), 'C') FROM SYS_DUMMY;
```

`||` 可以连续连接多个字符串。`CONCAT` 也可以一次写出多个参数。
