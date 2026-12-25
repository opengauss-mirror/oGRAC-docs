# INITCAP

## 语法

```
INITCAP(char)
```

## 用途

`INITCAP` 将每个单词的首字母转为大写，其余字母转为小写。

- `char`：字符表达式。

单词通常由空白分隔。全部转为大写或小写见 [UPPER](upper.md) 和 [LOWER](lower.md)。

## 参数

- `char`：字符表达式。

## 返回值

返回转换后的字符串。`INITCAP('hello world')` 返回 `Hello World`。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句转换每个单词的大小写：

```sql
SELECT INITCAP('hello world') FROM SYS_DUMMY;
SELECT INITCAP('HELLO WORLD') FROM SYS_DUMMY;
SELECT INITCAP(NULL) FROM SYS_DUMMY;
SELECT INITCAP('hello-world') FROM SYS_DUMMY;
```

下面的语句把表中的单词首字母转为大写：

```sql
CREATE TABLE ic_demo (id INT, name VARCHAR2(20));
INSERT INTO ic_demo VALUES (1, 'hello world');
INSERT INTO ic_demo VALUES (2, 'sql reference');
SELECT id, INITCAP(name) FROM ic_demo ORDER BY id;
DROP TABLE ic_demo;
```

每个单词的首字母转为大写，其余字母转为小写。单词通常以空白分隔。

下面的语句按转换后的姓名过滤：

```sql
CREATE TABLE ic_f (id INT, name VARCHAR2(20));
INSERT INTO ic_f VALUES (1, 'hello world');
INSERT INTO ic_f VALUES (2, 'sql reference');
SELECT id FROM ic_f WHERE INITCAP(name) = 'Hello World';
DROP TABLE ic_f;
```

