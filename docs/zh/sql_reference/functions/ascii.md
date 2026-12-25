# ASCII

## 语法

```
ASCII(char)
```

## 用途

`ASCII` 返回字符表达式首字符的编码。

- `char`：字符表达式。

对多字节字符，返回该字符在当前字符集中的编码值。空字符串返回 `NULL`。与 `ASCII` 相对的函数是 [CHR](chr.md)。

## 参数

- `char`：字符表达式。可以是字符列、字面量或返回字符的表达式。

## 返回值

返回整数编码。`ASCII('A')` 返回 65。

## 空值

`char` 为 `NULL` 或空字符串时返回 `NULL`。

## 示例

下面的语句返回字符编码：

```sql
SELECT ASCII('A') FROM SYS_DUMMY;
SELECT ASCII('ABC') FROM SYS_DUMMY;
SELECT ASCII('中') FROM SYS_DUMMY;
SELECT ASCII('') FROM SYS_DUMMY;
SELECT ASCII(NULL) FROM SYS_DUMMY;
```

下面的语句返回姓名首字符编码，并按编码过滤：

```sql
CREATE TABLE ascii_demo (id INT, name VARCHAR2(20));
INSERT INTO ascii_demo VALUES (1, 'A');
INSERT INTO ascii_demo VALUES (2, 'Bob');
INSERT INTO ascii_demo VALUES (3, NULL);
SELECT id, ASCII(name) FROM ascii_demo ORDER BY id;
SELECT id FROM ascii_demo WHERE ASCII(name) = 65;
DROP TABLE ascii_demo;
```

下面的语句把首字符编码再转回字符：

```sql
CREATE TABLE ascii_f (id INT, name VARCHAR2(20));
INSERT INTO ascii_f VALUES (1, 'ABC');
SELECT id, CHR(ASCII(name)) FROM ascii_f;
DROP TABLE ascii_f;
```

