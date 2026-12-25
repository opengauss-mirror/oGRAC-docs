# CALL

## 用途

使用 `CALL` 从 SQL 中执行例程。例程可以是独立过程或函数，也可以是包中定义的过程或函数。

## 前提条件

对独立例程，或定义该例程的包，需要 `EXECUTE` 权限。

## 语法

```
call ::=
  CALL { routine_clause | object_access_expression }
  [INTO host_variable]
```

```
routine_clause ::=
  [schema.] [ package. ] routine_name
  [ ( argument [, argument]... ) ]
```

## 语义

可以用两种方式执行例程：按名称调用例程本身，即使用 `routine_clause`；或者按包名限定调用包中的例程，即使用 `object_access_expression`。

### routine_clause

指定要调用的函数、过程，或解析为函数或过程的同义词。

独立过程可以直接用 `CALL` 调用。函数在 SQL 表达式中按名称调用，例如 `SELECT f_demo() FROM SYS_DUMMY`。`INTO` 只用于把函数返回值写入宿主变量。

#### schema

指定独立例程，或包含该例程的包所属模式。省略时，使用当前用户模式。

#### package

指定定义该例程的包。

### object_access_expression

包中的过程和函数可以写成 `package.routine_name`。独立例程按名称调用。

### argument

如果例程需要参数，指定一个或多个实参。可以使用位置记法、命名记法或混合记法。参数声明了默认值时，调用可以省略对应实参。

```
CALL my_procedure(3, 4)
CALL my_procedure(arg1 => 3, arg2 => 4)
CALL my_procedure(3, arg2 => 4)
```

#### 参数限制

- `IN OUT` 或 `OUT` 参数必须对应宿主变量。
- 参数个数受上限约束。

### INTO host_variable

`INTO` 只适用于函数调用，指定保存函数返回值的宿主变量。

### 过程化文本

过程定义以单独一行的 `/` 结束。

## 示例

### 调用存储过程

下面的语句创建过程并调用：

```sql
CREATE OR REPLACE PROCEDURE call_demo AS
BEGIN
  NULL;
END;
/
CALL call_demo();
DROP PROCEDURE call_demo;
```

### 调用包中的过程

下面的语句创建包并调用其中的过程：

```sql
CREATE OR REPLACE PACKAGE call_pkg AS
  PROCEDURE p;
END;
/
CREATE OR REPLACE PACKAGE BODY call_pkg AS
  PROCEDURE p AS
  BEGIN
    NULL;
  END;
END;
/
CALL call_pkg.p();
DROP PACKAGE call_pkg;
```

### 调用过程后查询结果

`CALL` 调用已有过程。过程执行完成后，可以继续查询过程修改过的表。

```sql
CREATE TABLE call_t4 (id INT);
CREATE OR REPLACE PROCEDURE call_p4 AS
BEGIN
  INSERT INTO call_t4 VALUES (1);
END;
/
CALL call_p4();
SELECT id FROM call_t4;
DROP PROCEDURE call_p4;
DROP TABLE call_t4;
```

### 调用无参数过程

```sql
CREATE OR REPLACE PROCEDURE call_ok8 AS
BEGIN
  NULL;
END;
/
CALL call_ok8();
DROP PROCEDURE call_ok8;
```
