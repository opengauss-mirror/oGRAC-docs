# JSON_ARRAY

## 语法

```
JSON_ARRAY(expr [FORMAT JSON] [, ...]
  [NULL ON NULL | ABSENT ON NULL]
  [RETURNING { VARCHAR2 [(size)] | CLOB }])
```

## 用途

`JSON_ARRAY` 用给定表达式构造 JSON 数组。

- `expr`：数组元素。数值写成 JSON 数字，字符值写成 JSON 字符串。

- `FORMAT JSON`：声明该元素本身已经是 JSON 文本，输出时不再额外加引号。

- `ABSENT ON NULL`：元素为 `NULL` 时，结果中省略该元素。这是默认行为。

- `NULL ON NULL`：元素为 `NULL` 时，结果中保留 JSON `null`。

- `RETURNING`：指定返回类型。可写 `VARCHAR2` 或 `CLOB`。省略时返回 `VARCHAR2`。

返回 JSON 数组文本。

## 参数

- `expr`：数组元素。数值写成 JSON 数字，字符值写成 JSON 字符串。

- `FORMAT JSON`：声明该元素本身已经是 JSON 文本，输出时不再额外加引号。

- `ABSENT ON NULL`：元素为 `NULL` 时，结果中省略该元素。这是默认行为。

- `NULL ON NULL`：元素为 `NULL` 时，结果中保留 JSON `null`。

- `RETURNING`：指定返回类型。可写 `VARCHAR2` 或 `CLOB`。省略时返回 `VARCHAR2`。

## 返回值

返回 JSON 数组文本。

## 空值

元素为 `NULL` 时，默认省略该元素。指定 `NULL ON NULL` 时保留 JSON `null`。

## 示例

下面的语句构造 JSON 数组，并演示空值处理：

```sql
SELECT JSON_ARRAY(1, 2) FROM SYS_DUMMY;
SELECT JSON_ARRAY(1, 'a', NULL) FROM SYS_DUMMY;
SELECT JSON_ARRAY(1, NULL ABSENT ON NULL) FROM SYS_DUMMY;
SELECT JSON_ARRAY(1, NULL NULL ON NULL) FROM SYS_DUMMY;
SELECT JSON_ARRAY('{"a":1}' FORMAT JSON) FROM SYS_DUMMY;

CREATE TABLE ja_demo (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO ja_demo VALUES (1, 'A', 10);
INSERT INTO ja_demo VALUES (2, 'B', 10);
SELECT JSON_ARRAY(id, name) FROM ja_demo ORDER BY id;
DROP TABLE ja_demo;
```

下面的语句演示把表列写入 JSON 数组：

```sql
CREATE TABLE ja_t4 (id INT, name VARCHAR2(20));
INSERT INTO ja_t4 VALUES (1, 'A');
INSERT INTO ja_t4 VALUES (2, 'B');
SELECT JSON_ARRAY(id, name) FROM ja_t4 ORDER BY id;
DROP TABLE ja_t4;
```

下面的语句演示把多个值组成 JSON 数组：

```sql
SELECT JSON_ARRAY(1, 'A', NULL) FROM SYS_DUMMY;
```

## 失败和空值场景

`ABSENT ON NULL` 去掉空值元素。`NULL ON NULL` 保留空值元素。`FORMAT JSON` 把已有 JSON 文本按 JSON 值写入数组。

```sql
SELECT JSON_ARRAY(NULL, 1 ABSENT ON NULL) FROM SYS_DUMMY;
SELECT JSON_ARRAY(NULL, 1 NULL ON NULL) FROM SYS_DUMMY;
SELECT JSON_ARRAY(1, 2 RETURNING VARCHAR2) FROM SYS_DUMMY;
SELECT JSON_ARRAY(1, 2 RETURNING VARCHAR2(20)) FROM SYS_DUMMY;
SELECT JSON_ARRAY(1, 2 RETURNING CLOB) FROM SYS_DUMMY;
-- SELECT JSON_ARRAY('not json' FORMAT JSON) FROM SYS_DUMMY;
```

`FORMAT JSON` 要求字符串本身是合法 JSON。字符串不是合法 JSON 时，语句报错。
