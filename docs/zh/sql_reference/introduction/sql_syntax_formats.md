# 巴科斯范式语法

本参考用巴科斯范式的一种简写形式描述 SQL 语法。语句页、函数页、表达式页和条件页中的语法文本，都按下列记号和约定阅读。

| 记号或约定 | 含义 |
| --- | --- |
| `[ ]` | 方括号括起可选项。方括号中的内容可以写出，也可以省略。 |
| `{ }` | 花括号括起必须选择其一的项。 |
| `\|` | 竖线分隔方括号或花括号中的备选项。 |
| `...` | 省略号表示前面的语法元素可以重复。 |
| 分隔符 | 除方括号、花括号、竖线和省略号以外的分隔符，必须按语法中的写法输入。圆括号、逗号、分号和句点都属于这类分隔符。 |
| 关键字和占位符 | 关键字必须按语法中的写法输入。本参考把关键字写成大写，把占位符写成小写。占位符需要替换成具体的名称或值。关键字实际输入时不区分大小写。大小写规则见 [词法约定](lexical_conventions.md)。 |

产生式写成 `select::=`、`query_block::=` 这种形式。先读顶层产生式，再按其中出现的子产生式继续展开。

例如，下面的语法表示：必须写出 `COUNT` 和一对圆括号；圆括号内可以写 `*`，也可以写表达式；写表达式时，`DISTINCT` 和 `ALL` 都可选。

```
COUNT({ * | [DISTINCT | ALL] expr })
```

下面的语法表示：`ORDER BY` 之后至少写出一个排序项，后续排序项前面加逗号。

```
ORDER BY expr [ASC | DESC] [, ...]
```

对应的合法语句包括：

```sql
SELECT dummy FROM SYS_DUMMY ORDER BY dummy ASC;
SELECT dummy FROM SYS_DUMMY ORDER BY dummy DESC;
```

阅读语句页时，先看顶层产生式，再按子产生式展开。可选子句省略后，语句仍须满足其余必选项。重复项可以只写一次，也可以按省略号继续写出。

下面的语法表示：`FROM` 之后至少写出一个表引用，后续表引用前面加逗号；`WHERE` 可选。

```
FROM table_reference [, table_reference]...
[WHERE condition]
```

对应的合法语句包括：

```sql
SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY WHERE dummy = 'X';
```

`SELECT` 之后可以写 `DISTINCT` 或 `ALL`。二者都在方括号中时，可以省略。省略后按默认的 `ALL` 处理。

花括号表示必须选择其一。下面的语法表示集合操作必须写出 `UNION`、`INTERSECT` 或 `EXCEPT` 之一，`ALL` 可选：

```
{ UNION | INTERSECT | EXCEPT } [ALL]
```

对应的合法语句包括：

```sql
SELECT dummy FROM SYS_DUMMY UNION SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY UNION ALL SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY EXCEPT ALL SELECT dummy FROM SYS_DUMMY;
```

省略号表示前面的元素可以重复。下面的语法表示插入值列表至少写出一个值，后续值前面加逗号：

```
VALUES (expr [, expr]...)
```

对应的合法语句包括：

```sql
CREATE TABLE fmt_demo (id INT, name VARCHAR2(20));
INSERT INTO fmt_demo VALUES (1, 'A');
DROP TABLE fmt_demo;
```

## 可选子句和重复元素

方括号表示可选子句。花括号表示必须选择其中一项。省略号表示前面的元素可以重复。下面的语句同时使用可选过滤和排序：

```sql
CREATE TABLE syn_demo (id INT, name VARCHAR2(20));
INSERT INTO syn_demo VALUES (1, 'A');
INSERT INTO syn_demo VALUES (2, 'B');
SELECT id, name FROM syn_demo WHERE id >= 1 ORDER BY id;
DROP TABLE syn_demo;
```

## 必选元素和可选元素

语法图中，方括号表示可选元素，花括号表示必选元素中的可选分支。下面的语句分别写出省略可选子句和写出可选子句的查询：

```sql
SELECT dummy FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY WHERE dummy = 'X';
SELECT dummy FROM SYS_DUMMY ORDER BY dummy;
```
