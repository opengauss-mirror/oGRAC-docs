# CASE 表达式

`CASE` 表达式在 SQL 中实现 `IF ... THEN ... ELSE` 逻辑，不必调用过程。

```
CASE expr
  WHEN comparison_expr THEN return_expr
  [WHEN comparison_expr THEN return_expr]...
  [ELSE else_expr]
END

CASE
  WHEN condition THEN return_expr
  [WHEN condition THEN return_expr]...
  [ELSE else_expr]
END
```

## 简单 CASE

简单 `CASE` 按书写顺序查找第一个使 `expr` 等于 `comparison_expr` 的分支，并返回对应的 `return_expr`。没有任何分支匹配且存在 `ELSE` 时，返回 `else_expr`。否则返回 `NULL`。

简单 `CASE` 用相等比较选择分支。`NULL` 不等于任何值，包括另一个 `NULL`。因此 `CASE NULL WHEN NULL THEN ...` 不会进入该 `WHEN` 分支。

```sql
SELECT CASE 2 WHEN 1 THEN 'a' WHEN 2 THEN 'b' ELSE 'c' END FROM SYS_DUMMY;
SELECT CASE NULL WHEN NULL THEN 'eq' ELSE 'ne' END FROM SYS_DUMMY;
SELECT CASE 3 WHEN 1 THEN 'a' WHEN 2 THEN 'b' END FROM SYS_DUMMY;
```

第三条语句没有匹配分支，也没有 `ELSE`，结果为 `NULL`。

按业务值分类时，可以把列值与若干常量比较：

```sql
CREATE TABLE cust_demo (name VARCHAR2(20), credit_limit NUMBER);
INSERT INTO cust_demo VALUES ('Adjani', 1000);
INSERT INTO cust_demo VALUES ('Altman', 5000);
INSERT INTO cust_demo VALUES ('Alexander', 100);
SELECT name,
       CASE credit_limit
         WHEN 100 THEN 'Low'
         WHEN 5000 THEN 'High'
         ELSE 'Medium'
       END AS credit
FROM cust_demo
ORDER BY name, credit;
DROP TABLE cust_demo;
```

## 搜索 CASE

搜索 `CASE` 从左到右查找第一个为真的条件，并返回对应结果。没有条件为真且存在 `ELSE` 时，返回 `else_expr`。否则返回 `NULL`。条件为未知时，该分支不会被选中。

```sql
SELECT CASE WHEN 3 > 2 THEN 'Y' ELSE 'N' END FROM SYS_DUMMY;
SELECT CASE WHEN NULL THEN 't' ELSE 'f' END FROM SYS_DUMMY;

CREATE TABLE emp_demo (salary NUMBER);
INSERT INTO emp_demo VALUES (1500);
INSERT INTO emp_demo VALUES (2500);
SELECT AVG(CASE WHEN salary > 2000 THEN salary ELSE 2000 END) AS avg_salary FROM emp_demo;
DROP TABLE emp_demo;
```

最后一条查询把低于或等于 2000 的工资按 2000 计入平均值。

## 求值规则

不要依赖 `CASE` 跳过可能报错的返回表达式。未选中分支中的表达式仍会被计算。下面的语句仍会因除零报错：

```sql
SELECT CASE WHEN 1 = 0 THEN 1 / 0 ELSE 1 END FROM SYS_DUMMY;
```

简单 `CASE` 中，`expr` 和各个 `comparison_expr` 应具有兼容类型。全部为数值类型时，按数值优先级转换后再比较。字符值与数值比较时，数据库按转换规则处理；无法转换时报错。

```sql
SELECT CASE 1 WHEN 1.0 THEN 'n' END FROM SYS_DUMMY;
SELECT CASE 1 WHEN '1' THEN 'ok' ELSE 'no' END FROM SYS_DUMMY;
SELECT CASE 'A' WHEN 'A' THEN 1 WHEN 'B' THEN 2 END FROM SYS_DUMMY;
```

简单 `CASE` 和搜索 `CASE` 中，各个返回表达式应具有兼容类型。全部为数值类型时，按数值优先级转换，并返回该类型。返回类型不一致时，数据库按转换规则处理；无法转换时报错。需要稳定的结果类型时，用 `CAST` 或转换函数把各分支写成同一类型。

```sql
SELECT CASE WHEN 1 = 1 THEN 1 ELSE 1.5 END FROM SYS_DUMMY;
SELECT CASE WHEN 1 = 1 THEN CAST(1 AS VARCHAR2(10)) ELSE 'a' END FROM SYS_DUMMY;
SELECT CASE WHEN 1 = 1 THEN 'a' ELSE 1 END FROM SYS_DUMMY;
```

字符比较区分大小写，并遵循字符比较规则。详见 [数据类型比较规则](../basic_elements/comparison_rules.md)。

`CASE` 可以嵌套。返回表达式本身也可以是另一个 `CASE` 表达式。分支较多时，用嵌套可以让每一层保持较短。

```sql
SELECT CASE WHEN 1 = 1 THEN CASE WHEN 2 = 2 THEN 'y' ELSE 'n' END ELSE 'x' END FROM SYS_DUMMY;
```

选择列表中的裸比较表达式不能直接作为布尔结果返回。需要显示比较结果时，使用 `CASE`。

## 在更新中使用 CASE

`CASE` 可以写在 `UPDATE` 的 `SET` 子句中。下面的语句按工资高低写入等级：

```sql
CREATE TABLE case_upd (id INT, salary NUMBER, grade VARCHAR2(10));
INSERT INTO case_upd VALUES (1, 1000, NULL);
INSERT INTO case_upd VALUES (2, 2000, NULL);
UPDATE case_upd SET grade = CASE WHEN salary >= 1500 THEN '高' ELSE '低' END;
SELECT id, grade FROM case_upd ORDER BY id;
DROP TABLE case_upd;
```

`CASE` 按每一行计算。条件为真时返回对应结果，全部条件都不成立时返回 `ELSE` 结果；省略 `ELSE` 时返回 `NULL`。
