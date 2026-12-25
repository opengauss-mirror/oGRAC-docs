# CREATE SYNONYM

## 用途

`CREATE SYNONYM` 为表、视图、序列、过程或其他对象创建别名。之后可以用同义词名访问目标对象。

同义词只保存名称映射，不复制目标对象。删除同义词不会删除目标对象。

## 前提条件

- 在自己的模式中创建同义词需要相应权限。
- 创建公共同义词需要更高权限。
- 创建同义词时，目标对象可以尚不存在；访问时目标对象必须存在且当前用户具备相应权限。

## 语法

```
CREATE [OR REPLACE] [PUBLIC] SYNONYM [schema.]synonym_name
  FOR [schema.]object_name
```

## 语义

### OR REPLACE

同义词已存在时替换定义。省略时，同义词已存在会报错。

### PUBLIC

创建公共同义词。公共同义词对所有用户可见，名称在公共命名空间中必须唯一。省略时创建私有同义词。

### schema.synonym_name

同义词名。私有同义词省略 `schema` 时，创建在当前用户模式中。公共同义词不写模式名。

### object_name

目标对象。可以写成 `schema.object_name`。同义词可以指向表、视图、序列、过程、函数或其他同义词。

删除同义词见 [DROP SYNONYM](drop_synonym.md)。

### 事务

`CREATE SYNONYM` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 创建并查询同义词

下面的语句为表创建同义词并查询：

```sql
CREATE TABLE syn_demo (id INT);
CREATE SYNONYM syn_demo_s FOR syn_demo;
SELECT * FROM syn_demo_s;
DROP SYNONYM syn_demo_s;
DROP TABLE syn_demo;
```

### 查询同义词定义

同义词名、目标所有者和目标对象名可以从 `MY_SYNONYMS` 读取。

```sql
CREATE SYNONYM dict_syn FOR SYS_DUMMY;
SELECT SYNONYM_NAME, TABLE_OWNER, TABLE_NAME FROM MY_SYNONYMS WHERE SYNONYM_NAME = 'DICT_SYN';
DROP SYNONYM dict_syn;
```

### 替换同义词

```sql
CREATE TABLE syn_demo2 (id INT);
CREATE SYNONYM syn_demo2_s FOR syn_demo2;
CREATE OR REPLACE SYNONYM syn_demo2_s FOR syn_demo2;
DROP SYNONYM syn_demo2_s;
DROP TABLE syn_demo2;
```

### 创建公共同义词

公共同义词对所有用户可见。下面的语句创建公共同义词并查询：

```sql
CREATE TABLE syn_pub_t (id INT);
INSERT INTO syn_pub_t VALUES (1);
CREATE PUBLIC SYNONYM syn_pub FOR syn_pub_t;
SELECT id FROM syn_pub;
DROP PUBLIC SYNONYM syn_pub;
DROP TABLE syn_pub_t;
```

### 创建同义词后查询

```sql
CREATE TABLE syn_q (id INT, name VARCHAR2(20));
INSERT INTO syn_q VALUES (1, 'A');
CREATE SYNONYM syn_q_syn FOR syn_q;
SELECT id, name FROM syn_q_syn;
DROP SYNONYM syn_q_syn;
DROP TABLE syn_q;
```

同义词为已有对象提供另一个名称。通过同义词查询时，返回原对象中的数据。

### 同义词不保存独立数据

同义词只提供另一个名称。通过同义词查询时，返回原对象中的数据。删除同义词不会删除原表。

```sql
CREATE TABLE syn_keep4 (id INT, name VARCHAR2(20));
INSERT INTO syn_keep4 VALUES (1, 'A');
CREATE SYNONYM syn_keep4_syn FOR syn_keep4;
SELECT id, name FROM syn_keep4_syn;
DROP SYNONYM syn_keep4_syn;
SELECT id, name FROM syn_keep4;
DROP TABLE syn_keep4;
```

### 同义词提供另一个名称

同义词不保存独立数据。通过同义词访问对象时，返回原对象中的数据。

### 删除同义词后原表仍然可查

```sql
CREATE TABLE syn_n7 (id INT);
INSERT INTO syn_n7 VALUES (1);
CREATE SYNONYM syn_n7_syn FOR syn_n7;
DROP SYNONYM syn_n7_syn;
SELECT id FROM syn_n7;
DROP TABLE syn_n7;
```

### 通过同义词查询原表

```sql
CREATE TABLE syn_ok8 (id INT);
INSERT INTO syn_ok8 VALUES (1);
CREATE SYNONYM syn_ok8_syn FOR syn_ok8;
SELECT id FROM syn_ok8_syn;
DROP SYNONYM syn_ok8_syn;
DROP TABLE syn_ok8;
```
