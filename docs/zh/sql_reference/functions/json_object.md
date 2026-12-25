# JSON_OBJECT

## 语法

```
JSON_OBJECT([KEY] key IS value [FORMAT JSON] [, ...]
  [NULL ON NULL | ABSENT ON NULL]
  [RETURNING { VARCHAR2 [(size)] | CLOB }])
```

## 用途

`JSON_OBJECT` 用给定的键值对构造 JSON 对象。

- `key`：属性名。可以写成字符串字面量。`KEY` 可写可不写。

- `value`：属性值。数值写成 JSON 数字，字符值写成 JSON 字符串。

- `IS`：连接键和值。

- `FORMAT JSON`：声明该值本身已经是 JSON 文本，输出时不再额外加引号。

- `NULL ON NULL`：值为 `NULL` 时，结果中保留该键，值为 JSON `null`。这是默认行为。

- `ABSENT ON NULL`：值为 `NULL` 时，结果中省略该键。

- `RETURNING`：指定返回类型。可写 `VARCHAR2` 或 `CLOB`。省略时返回 `VARCHAR2`。

返回 JSON 对象文本。没有任何键时，`ABSENT ON NULL` 可以返回空对象 `{}`。

## 参数

- `key`：属性名。可以写成字符串字面量。`KEY` 可写可不写。

- `value`：属性值。数值写成 JSON 数字，字符值写成 JSON 字符串。

- `IS`：连接键和值。

- `FORMAT JSON`：声明该值本身已经是 JSON 文本，输出时不再额外加引号。

- `NULL ON NULL`：值为 `NULL` 时，结果中保留该键，值为 JSON `null`。这是默认行为。

- `ABSENT ON NULL`：值为 `NULL` 时，结果中省略该键。

- `RETURNING`：指定返回类型。可写 `VARCHAR2` 或 `CLOB`。省略时返回 `VARCHAR2`。

## 返回值

返回 JSON 对象文本。

## 空值

值为 `NULL` 时，默认保留该键并写入 JSON `null`。指定 `ABSENT ON NULL` 时省略该键。

## 示例

下面的语句构造 JSON 对象，并演示空值处理和 `FORMAT JSON`：

```sql
SELECT JSON_OBJECT('a' IS 1) FROM SYS_DUMMY;
SELECT JSON_OBJECT(KEY 'a' IS 1, 'b' IS 'x') FROM SYS_DUMMY;
SELECT JSON_OBJECT('a' IS NULL) FROM SYS_DUMMY;
SELECT JSON_OBJECT('a' IS NULL NULL ON NULL) FROM SYS_DUMMY;
SELECT JSON_OBJECT('a' IS NULL ABSENT ON NULL) FROM SYS_DUMMY;
SELECT JSON_OBJECT('a' IS '{"x":1}' FORMAT JSON) FROM SYS_DUMMY;
SELECT JSON_OBJECT('a' IS 1 RETURNING VARCHAR2) FROM SYS_DUMMY;
SELECT JSON_OBJECT('a' IS 1 RETURNING VARCHAR2(100)) FROM SYS_DUMMY;
SELECT JSON_OBJECT('a' IS 1 RETURNING CLOB) FROM SYS_DUMMY;

CREATE TABLE jo_demo (id INT, name VARCHAR2(20), dept_id INT);
INSERT INTO jo_demo VALUES (1, 'A', 10);
INSERT INTO jo_demo VALUES (2, 'B', 20);
SELECT JSON_OBJECT('id' IS id, 'name' IS name, 'dept_id' IS dept_id) FROM jo_demo ORDER BY id;
DROP TABLE jo_demo;
```

下面的语句演示把键值组成 JSON 对象：

```sql
SELECT JSON_OBJECT('id' IS 1, 'name' IS 'A') FROM SYS_DUMMY;
```

## 失败和空值场景

`NULL ON NULL` 保留空值键。`ABSENT ON NULL` 去掉空值键。`FORMAT JSON` 把已有 JSON 文本按 JSON 值写入对象。

```sql
SELECT JSON_OBJECT('a' IS NULL NULL ON NULL) FROM SYS_DUMMY;
SELECT JSON_OBJECT('a' IS NULL ABSENT ON NULL) FROM SYS_DUMMY;
SELECT JSON_OBJECT('a' IS '{"x":1}' FORMAT JSON) FROM SYS_DUMMY;
```
