# DROP TYPE

## 用途

`DROP TYPE` 删除用户定义类型。删除后，不能再使用该类型声明列、变量或参数。

仍被表列、其他类型或子程序引用的类型不能直接删除。需要先删除或修改这些依赖对象，或写出 `FORCE`。

## 前提条件

- 删除自己的类型需要相应权限。
- 删除其他用户的类型需要更高权限。
- 类型必须已经存在。

## 语法

```
DROP TYPE [IF EXISTS] [schema.]type_name [FORCE]
```

## 语义

### IF EXISTS

类型不存在时不报错。省略时，类型不存在会报错。

### schema.type_name

要删除的类型名。省略 `schema` 时，删除当前用户模式中的类型。省略 `IF EXISTS` 时，类型不存在会报错。

仍被表列、其他类型或子程序引用的类型不能直接删除。需要先删除或修改这些依赖对象，或写出 `FORCE`。

### FORCE

强制删除类型。仍有依赖对象时，使用 `FORCE` 删除该类型。

### 事务

`DROP TYPE` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除类型

下面的语句创建集合类型后删除：

```sql
CREATE OR REPLACE TYPE ty_drop AS TABLE OF INT;
/
DROP TYPE ty_drop;
```

### 删除对象类型

```sql
CREATE OR REPLACE TYPE ty_obj AS OBJECT (id INT, name VARCHAR2(20));
/
DROP TYPE ty_obj;
```

### 类型不存在时不报错

```sql
DROP TYPE IF EXISTS ty_missing;
```

## 使用限制

- 类型必须已经存在。
- 仍有对象依赖该类型时，删除可能失败。
- 删除后，使用该类型的过程或函数需要一并检查。

### 删除后再次创建同名类型

```sql
CREATE OR REPLACE TYPE ty_dropq AS TABLE OF INT;
/
DROP TYPE ty_dropq;
CREATE OR REPLACE TYPE ty_dropq AS TABLE OF VARCHAR2(20);
/
DROP TYPE ty_dropq;
```

重新创建同名类型后，可以改用新的元素类型。仍被其他对象引用的类型需要先解除依赖再删除。

### 删除后同名类型可以重新创建

```sql
CREATE OR REPLACE TYPE ty_re AS TABLE OF INT;
/
DROP TYPE ty_re;
CREATE OR REPLACE TYPE ty_re AS TABLE OF INT;
/
DROP TYPE ty_re;
```

删除后，同名类型可以重新创建。仍被表列或其他对象引用的类型需要先解除依赖再删除。

### 删除类型后可以重新创建

```sql
CREATE OR REPLACE TYPE ty_gone4 AS TABLE OF INT;
/
DROP TYPE ty_gone4;
CREATE OR REPLACE TYPE ty_gone4 AS TABLE OF INT;
/
DROP TYPE ty_gone4;
```

### 删除对象类型后可以重新创建

```sql
CREATE OR REPLACE TYPE ty_gone4b AS OBJECT (id INT, name VARCHAR2(20));
/
DROP TYPE ty_gone4b;
```

### 删除类型后不能再引用

删除类型后，不能再按原名称引用。需要继续使用时，重新创建该类型。

### 删除后再创建同名对象类型

```sql
CREATE OR REPLACE TYPE ty_re7 AS OBJECT (id INT);
/
DROP TYPE ty_re7;
CREATE OR REPLACE TYPE ty_re7 AS OBJECT (id INT);
/
DROP TYPE ty_re7;
```

删除类型前，先确认没有表列或函数仍引用该类型。

### 使用 FORCE 删除类型

```sql
CREATE OR REPLACE TYPE ty_fc AS OBJECT (id INT);
/
DROP TYPE ty_fc FORCE;
```
