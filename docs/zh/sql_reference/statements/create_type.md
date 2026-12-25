# CREATE TYPE

## 用途

`CREATE TYPE` 创建对象类型或集合类型。创建后的类型可用作 PL/SQL 变量、参数或返回值类型。返回集合类型的函数可以用 `TABLE(CAST(...))` 展开成查询行。

## 前提条件

在自己的模式中创建类型需要相应权限。在其他用户模式中创建需要更高权限。属性类型和元素类型必须是内置数据类型，或已经存在的用户定义类型。

## 语法

```
CREATE [OR REPLACE] TYPE [IF NOT EXISTS] type_name [FORCE] AS OBJECT (attribute datatype [, ...])
/
CREATE [OR REPLACE] TYPE [IF NOT EXISTS] type_name [FORCE] AS TABLE OF element_type
/
CREATE [OR REPLACE] TYPE [IF NOT EXISTS] type_name [FORCE] AS VARRAY(size) OF element_type
/
```

## 语义

### OR REPLACE

同名类型已存在时替换。如果该类型已被其他类型引用，替换时需要写出 `FORCE`。如果该类型已被表列引用，替换会失败。

### IF NOT EXISTS

类型已存在时不报错，也不替换。

### type_name

类型名。省略模式时，类型创建在当前用户模式中。

### FORCE

类型已被其他类型引用时，替换该类型需要写出 `FORCE`。`FORCE` 写在类型名之后、`AS` 之前。

### OBJECT

创建对象类型，包含属性和数据类型。属性名在同一类型中必须唯一。

### TABLE OF

创建嵌套表集合类型，元素类型为 `element_type`。嵌套表见 [嵌套表](../basic_elements/data_types.md#嵌套表)。

### VARRAY

创建可变数组集合类型。`size` 指定最大元素个数。元素类型为 `element_type`。可变数组见 [可变数组](../basic_elements/data_types.md#可变数组)。

### 过程化文本

类型定义以单独一行的 `/` 结束。

## 示例

### 创建集合类型

下面的语句创建整数集合类型后删除：

```sql
CREATE OR REPLACE TYPE ty_demo AS TABLE OF INT;
/
DROP TYPE ty_demo;
```

### 类型已存在时跳过创建

```sql
CREATE TYPE IF NOT EXISTS ty_ine AS TABLE OF INT;
/
CREATE TYPE IF NOT EXISTS ty_ine AS TABLE OF INT;
/
DROP TYPE ty_ine;
```

### 创建对象类型

```sql
CREATE OR REPLACE TYPE ty_obj AS OBJECT (id INT, name VARCHAR2(20));
/
DROP TYPE ty_obj;
```

### 把集合函数展开成查询行

返回集合类型的函数可以用 `TABLE(CAST(...))` 展开成关系行。标量集合的结果列名为 `COLUMN_VALUE`。

```sql
CREATE OR REPLACE TYPE ty_q AS TABLE OF INT;
/
CREATE OR REPLACE FUNCTION f_q RETURN ty_q AS
BEGIN
  RETURN ty_q(1, 2);
END;
/
SELECT COLUMN_VALUE FROM TABLE(CAST(f_q() AS ty_q)) ORDER BY COLUMN_VALUE;
DROP FUNCTION f_q;
DROP TYPE ty_q;
```

### 创建可变数组类型

```sql
CREATE OR REPLACE TYPE ty_varr AS VARRAY(3) OF INT;
/
DROP TYPE ty_varr;
```

### 替换已有类型

```sql
CREATE OR REPLACE TYPE ty_rep AS TABLE OF INT;
/
CREATE OR REPLACE TYPE ty_rep AS TABLE OF VARCHAR2(20);
/
DROP TYPE ty_rep;
```

### 类型被其他类型引用时强制替换

```sql
CREATE OR REPLACE TYPE ty_in AS OBJECT (id INT);
/
CREATE OR REPLACE TYPE ty_out AS TABLE OF ty_in;
/
CREATE OR REPLACE TYPE ty_in FORCE AS OBJECT (id INT, name VARCHAR2(20));
/
DROP TYPE ty_out;
DROP TYPE ty_in;
```

## 使用限制

- 属性名在同一类型中必须唯一。
- 仍有对象依赖该类型时，替换可能失败。
- 类型定义以单独一行的 `/` 结束。

### 创建后再次替换对象类型

```sql
CREATE OR REPLACE TYPE ty_q AS OBJECT (id INT, name VARCHAR2(20));
/
CREATE OR REPLACE TYPE ty_q AS OBJECT (id INT, name VARCHAR2(40), dept_id INT);
/
DROP TYPE ty_q;
```

### 创建后再次查询类型可用性

```sql
CREATE OR REPLACE TYPE ty_q AS TABLE OF INT;
/
DROP TYPE ty_q;
```

类型创建后，可以用于声明列、变量或参数。仍被其他对象引用的类型不能删除。

### 创建集合类型后删除

```sql
CREATE OR REPLACE TYPE ty_keep4 AS TABLE OF INT;
/
DROP TYPE ty_keep4;
```

类型删除后，不能再按原名称引用。需要继续使用时，重新创建该类型。

### 类型定义以斜杠结束

集合类型和对象类型的定义以单独一行的 `/` 结束。删除类型见 [DROP TYPE](drop_type.md)。

### 创建对象类型后删除

```sql
CREATE OR REPLACE TYPE ty_ob7 AS OBJECT (id INT, name VARCHAR2(20));
/
DROP TYPE ty_ob7;
```

### 创建集合类型后在查询中使用前先确认类型已创建

```sql
CREATE OR REPLACE TYPE ty_ok8 AS TABLE OF VARCHAR2(20);
/
DROP TYPE ty_ok8;
```

### 查询类型定义

类型名、对象类型和状态可以从 `MY_OBJECTS` 读取。集合类型和对象类型的 `OBJECT_TYPE` 为 `TYPE SPEC`。

```sql
CREATE OR REPLACE TYPE ty_dict AS TABLE OF INT;
/
SELECT OBJECT_NAME, OBJECT_TYPE, STATUS FROM MY_OBJECTS WHERE OBJECT_NAME = 'TY_DICT';
DROP TYPE ty_dict;
```
