# DROP SYNONYM

## 用途

`DROP SYNONYM` 删除同义词。删除同义词不会删除目标对象。

删除后，原来通过该同义词访问目标对象的语句需要改用对象名或其他同义词。

## 前提条件

- 删除自己的同义词需要相应权限。
- 删除公共同义词需要更高权限。
- 同义词必须已经存在，除非指定 `IF EXISTS`。

## 语法

```
DROP [PUBLIC] SYNONYM [IF EXISTS] [schema.]synonym_name [FORCE]
```

## 语义

### PUBLIC

删除公共同义词。删除公共同义词时不要再写模式名。

### IF EXISTS

同义词不存在时不报错。省略时，同义词不存在会报错。

### schema.synonym_name

要删除的私有同义词。省略 `schema` 时，删除当前用户模式中的同义词。

删除同义词不会删除目标表、视图或其他对象。依赖该同义词的语句和对象需要另行检查。

### FORCE

强制删除同义词。目标对象已经不存在时，仍可用 `FORCE` 删除该同义词。

### 事务

`DROP SYNONYM` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除同义词

下面的语句创建同义词后删除该同义词：

```sql
CREATE TABLE ds_demo (id INT);
CREATE SYNONYM ds_demo_s FOR ds_demo;
DROP SYNONYM ds_demo_s;
DROP TABLE ds_demo;
```

### 同义词不存在时不报错

```sql
DROP SYNONYM IF EXISTS ds_missing_s;
```

### 删除公共同义词

```sql
CREATE PUBLIC SYNONYM syn_pub_gap FOR SYS_DUMMY;
DROP PUBLIC SYNONYM syn_pub_gap;
```

删除公共同义词时写出 `PUBLIC`，不要再写模式名。

### 删除后目标表仍可查询

```sql
CREATE TABLE ds_q (id INT);
INSERT INTO ds_q VALUES (1);
CREATE SYNONYM ds_q_s FOR ds_q;
SELECT id FROM ds_q_s;
DROP SYNONYM ds_q_s;
SELECT id FROM ds_q;
DROP TABLE ds_q;
```

## 使用限制

- 同义词必须已经存在。
- 删除同义词不会删除它所指向的对象。
- 删除公共同义词需要相应权限。

### 删除同义词后继续查询原表

```sql
CREATE TABLE syn_dropq (id INT);
INSERT INTO syn_dropq VALUES (1);
CREATE SYNONYM syn_dropq_s FOR syn_dropq;
DROP SYNONYM syn_dropq_s;
SELECT id FROM syn_dropq;
DROP TABLE syn_dropq;
```

### 删除同义词后原表仍在

```sql
CREATE TABLE syn_dropq (id INT);
CREATE SYNONYM syn_dropq_syn FOR syn_dropq;
DROP SYNONYM syn_dropq_syn;
SELECT COUNT(*) FROM syn_dropq;
DROP TABLE syn_dropq;
```

删除同义词不会删除原对象。原表中的数据仍然可以按原表名查询。

### 删除同义词不会删除原表

```sql
CREATE TABLE syn_gone4 (id INT);
CREATE SYNONYM syn_gone4_syn FOR syn_gone4;
DROP SYNONYM syn_gone4_syn;
DROP TABLE syn_gone4;
```

### 删除同义词不删除原对象

删除同义词后，原表或原视图仍然保留。

### 删除后可以重新创建同名同义词

```sql
CREATE TABLE syn_re7 (id INT);
CREATE SYNONYM syn_re7_syn FOR syn_re7;
DROP SYNONYM syn_re7_syn;
CREATE SYNONYM syn_re7_syn FOR syn_re7;
DROP SYNONYM syn_re7_syn;
DROP TABLE syn_re7;
```

### 删除同义词后原表仍然存在

```sql
CREATE TABLE syn_dp8 (id INT);
CREATE SYNONYM syn_dp8_syn FOR syn_dp8;
DROP SYNONYM syn_dp8_syn;
DROP TABLE syn_dp8;
```

### 使用 FORCE 删除同义词

```sql
CREATE TABLE syn_fc (id INT);
CREATE SYNONYM syn_fc_syn FOR syn_fc;
DROP TABLE syn_fc;
DROP SYNONYM syn_fc_syn FORCE;
```
