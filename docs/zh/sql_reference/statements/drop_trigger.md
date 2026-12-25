# DROP TRIGGER

## 用途

`DROP TRIGGER` 删除触发器。删除触发器不会删除其所属表或视图。

删除后，对应表或视图上的 DML 不再执行该触发器体。需要保留触发逻辑时，应先改写调用方，再删除触发器。

## 前提条件

- 删除自己的触发器需要相应权限。
- 删除其他用户的触发器需要更高权限。
- 触发器必须已经存在，除非指定 `IF EXISTS`。

## 语法

```
DROP TRIGGER [IF EXISTS] [schema.]trigger_name
```

## 语义

### IF EXISTS

触发器不存在时不报错。省略时，触发器不存在会报错。

### schema.trigger_name

要删除的触发器。省略 `schema` 时，删除当前用户模式中的触发器。

删除后，对应表或视图上的 DML 不再执行该触发器体。表或视图上的其他触发器不受影响。

### 事务

`DROP TRIGGER` 属于 DDL，成功后隐式提交当前事务。

## 示例

### 删除触发器

下面的语句创建触发器后删除该触发器：

```sql
CREATE TABLE dt_demo (id INT);
CREATE OR REPLACE TRIGGER dt_demo_bi BEFORE INSERT ON dt_demo FOR EACH ROW BEGIN NULL; END;
/
DROP TRIGGER dt_demo_bi;
DROP TABLE dt_demo;
```

### 触发器不存在时不报错

```sql
DROP TRIGGER IF EXISTS dt_missing_bi;
```

## 使用限制

- 触发器必须已经存在。
- 删除触发器不会删除触发表。
- 删除后，对应 DML 不再执行该触发器。

### 删除触发器后继续插入

```sql
CREATE TABLE dt_q (id INT);
CREATE OR REPLACE TRIGGER dt_q_bi BEFORE INSERT ON dt_q FOR EACH ROW BEGIN NULL; END;
/
DROP TRIGGER dt_q_bi;
INSERT INTO dt_q VALUES (1);
SELECT id FROM dt_q;
DROP TABLE dt_q;
```

删除触发器后，触发表仍可继续插入。需要临时停止触发器时，使用 [ALTER TRIGGER](alter_trigger.md)。

### 删除其中一个触发器后其他触发器仍可保留

```sql
CREATE TABLE dt_two (id INT);
CREATE OR REPLACE TRIGGER dt_two_bi BEFORE INSERT ON dt_two FOR EACH ROW BEGIN NULL; END;
/
CREATE OR REPLACE TRIGGER dt_two_ai AFTER INSERT ON dt_two FOR EACH ROW BEGIN NULL; END;
/
DROP TRIGGER dt_two_bi;
DROP TRIGGER dt_two_ai;
DROP TABLE dt_two;
```

删除一个触发器不会删除同一张表上的其他触发器。

### 删除触发器不会删除触发表

删除触发器后，触发表仍可继续插入。同一张表上的其他触发器不受影响。

```sql
CREATE TABLE trg_keep4 (id INT);
CREATE OR REPLACE TRIGGER trg_keep4_bi BEFORE INSERT ON trg_keep4 FOR EACH ROW BEGIN NULL; END;
/
DROP TRIGGER trg_keep4_bi;
INSERT INTO trg_keep4 VALUES (1);
SELECT id FROM trg_keep4;
DROP TABLE trg_keep4;
```

### 删除后可以重新创建同名触发器

```sql
CREATE TABLE trg_keep4b (id INT);
CREATE OR REPLACE TRIGGER trg_keep4b_bi BEFORE INSERT ON trg_keep4b FOR EACH ROW BEGIN NULL; END;
/
DROP TRIGGER trg_keep4b_bi;
CREATE OR REPLACE TRIGGER trg_keep4b_bi BEFORE INSERT ON trg_keep4b FOR EACH ROW BEGIN NULL; END;
/
DROP TRIGGER trg_keep4b_bi;
DROP TABLE trg_keep4b;
```

### 删除触发器不删除触发表

删除触发器后，触发表仍可继续插入。同一张表上的其他触发器不受影响。

### 删除触发器后触发表仍可插入

```sql
CREATE TABLE trg_dp8 (id INT);
CREATE OR REPLACE TRIGGER trg_dp8_bi BEFORE INSERT ON trg_dp8 FOR EACH ROW BEGIN NULL; END;
/
DROP TRIGGER trg_dp8_bi;
INSERT INTO trg_dp8 VALUES (1);
SELECT id FROM trg_dp8;
DROP TABLE trg_dp8;
```
