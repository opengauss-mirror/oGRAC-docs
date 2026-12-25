# 词法约定

下列约定适用于书写 SQL 语句。其他 SQL 实现通常也接受同样的空白和大小写规则。

## 空白和注释

语句定义中凡是可以出现空格的位置，都可以写入一个或多个空格、制表符、回车或注释。因此，下面两条语句等价：

```sql
SELECT dummy, 1 FROM SYS_DUMMY WHERE dummy = 'X' ORDER BY dummy;

SELECT dummy,
       1
  FROM SYS_DUMMY
 WHERE dummy = 'X'
 ORDER BY dummy;
```

注释可以出现在关键字、参数或标点之间。多行注释以 `/*` 开始、以 `*/` 结束。单行注释以 `--` 开始，到行尾结束。详见 [注释](../basic_elements/comments.md)。

## 大小写

保留字、关键字、未加引号的标识符和参数不区分大小写。`SELECT` 与 `select` 等价。`employees` 与 `EMPLOYEES` 表示同一个未加引号的对象名。

文本字面量区分大小写。`'ABC'` 与 `'abc'` 是不同的值。

加双引号的标识符按原样保存，并且区分大小写。`"Employees"` 与 `EMPLOYEES` 不是同一个名称。

```sql
SELECT 'ABC' FROM SYS_DUMMY;
SELECT 'abc' FROM SYS_DUMMY;
```

## 标识符

未加引号的标识符按大写保存。标识符长度为 1 到 64，可以以字母或下划线开头，后续可以包含字母、数字、下划线、`$` 和 `#`。不要把保留字用作未加引号的对象名。对象命名规则见 [数据库对象名和限定符](../basic_elements/database_object_names.md)。

## 字面量和终结符

字符字面量必须放在单引号中。字面量内部的单引号写成两个单引号。详见 [字面量](../basic_elements/literals.md)。

不同客户端结束语句的方式可能不同。本参考中的示例使用分号 `;` 结束 SQL 语句。过程化文本使用单独一行的 `/` 结束。

```sql
SELECT 'It''s' FROM SYS_DUMMY;
```

未加引号的对象名在保存前转为大写。需要保留大小写或使用特殊字符时，用双引号括起对象名。文本比较区分大小写，因此 `'ABC'` 与 `'abc'` 不相等。

下面的语句创建加引号的表名，并按原样引用：

```sql
CREATE TABLE "EmpCase" (id INT);
INSERT INTO "EmpCase" VALUES (1);
SELECT id FROM "EmpCase";
DROP TABLE "EmpCase";
```

未加引号的 `EmpCase` 会按 `EMPCASE` 保存。加引号后，名称按 `EmpCase` 保存，引用时也必须加引号。

一条语句可以跨越多行。关键字、标识符和字面量之间的空白不影响语义，但字面量内部的空格属于值本身。`'A B'` 与 `'AB'` 不是同一个值。

```sql
SELECT 'A B' FROM SYS_DUMMY;
SELECT 'AB' FROM SYS_DUMMY;
```

## 注释和空白

注释可以出现在语句中间。空白不影响关键字和标识符的识别，但字面量内部的空白属于值本身。

```sql
SELECT /* keep one row */ dummy FROM SYS_DUMMY;
SELECT dummy FROM SYS_DUMMY -- trailing comment
;
```

## 标识符和字面量

未加引号的标识符按大写保存。加双引号的标识符按原样保存，并且区分大小写。字符字面量用单引号括起。注释写法见 [注释](../basic_elements/comments.md)。

## 关键字和标识符

关键字大小写不敏感。未加引号的标识符按大写保存。字符字面量中的大小写属于值本身。

```sql
select dummy from SYS_DUMMY;
SELECT DUMMY FROM sys_dummy;
SELECT 'a' FROM SYS_DUMMY;
SELECT 'A' FROM SYS_DUMMY;
```
