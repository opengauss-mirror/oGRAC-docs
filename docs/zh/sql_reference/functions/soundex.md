# SOUNDEX

## 语法

```
SOUNDEX(char)
```

## 用途

`SOUNDEX` 返回字符串的语音编码，用于按发音比较。

- `char`：字符表达式。

发音相近的英文单词通常得到相同编码。该函数主要用于英文字符。

## 参数

- `char`：字符表达式。

## 返回值

返回语音编码字符串。`SOUNDEX('SMITH')` 与 `SOUNDEX('SMYTH')` 通常相同。

## 空值

`char` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回语音编码：

```sql
SELECT SOUNDEX('SMITH') FROM SYS_DUMMY;
SELECT SOUNDEX('SMYTH') FROM SYS_DUMMY;
SELECT SOUNDEX(NULL) FROM SYS_DUMMY;
SELECT SOUNDEX('SMITH'), SOUNDEX('SMYTH') FROM SYS_DUMMY;
```

下面的语句比较发音相近的姓名：

```sql
CREATE TABLE sx_demo (id INT, name VARCHAR2(20));
INSERT INTO sx_demo VALUES (1, 'Smith');
INSERT INTO sx_demo VALUES (2, 'Smythe');
INSERT INTO sx_demo VALUES (3, 'Jones');
SELECT id, SOUNDEX(name) FROM sx_demo ORDER BY id;
SELECT id FROM sx_demo WHERE SOUNDEX(name) = SOUNDEX('Smith');
DROP TABLE sx_demo;
```

下面的语句按发音编码过滤：

```sql
CREATE TABLE sx_f (id INT, name VARCHAR2(20));
INSERT INTO sx_f VALUES (1, 'Smith');
INSERT INTO sx_f VALUES (2, 'Smythe');
INSERT INTO sx_f VALUES (3, 'Jones');
SELECT id FROM sx_f WHERE SOUNDEX(name) = SOUNDEX('Smythe');
DROP TABLE sx_f;
```

