# CREATE TRIGGER

## 用途

`CREATE TRIGGER` 创建与表或视图关联的触发器，在插入、更新或删除时自动执行。

## 前提条件

创建自己的触发器需要 `CREATE TRIGGER`。在其他用户对象上创建需要 `CREATE ANY TRIGGER`。目标表或视图必须已经存在。

## 语法

```
CREATE [OR REPLACE] TRIGGER [IF NOT EXISTS] [schema.]trigger_name
  { BEFORE | AFTER | INSTEAD OF }
  { INSERT | DELETE | UPDATE [OF column [, ...]] }
    [OR { INSERT | DELETE | UPDATE [OF column [, ...]] }]...
  ON [schema.]table_or_view
  [FOR EACH ROW]
  plsql_block
/
```

## 语义

### OR REPLACE

同名触发器已存在时替换。省略时，触发器已存在会报错。

### IF NOT EXISTS

触发器已存在时不报错，也不替换。

```sql
CREATE TABLE trg_ine (id INT, flag INT);
CREATE TRIGGER IF NOT EXISTS trg_ine_bi BEFORE INSERT ON trg_ine FOR EACH ROW BEGIN :NEW.flag := 1; END;
/
CREATE TRIGGER IF NOT EXISTS trg_ine_bi BEFORE INSERT ON trg_ine FOR EACH ROW BEGIN :NEW.flag := 2; END;
/
INSERT INTO trg_ine (id) VALUES (1);
SELECT id, flag FROM trg_ine;
DROP TRIGGER trg_ine_bi;
DROP TABLE trg_ine;
```

第二次创建被跳过，因此插入后 `flag` 仍为 1。

### trigger_name

触发器名。省略 `schema` 时，触发器创建在当前用户模式中。

### BEFORE / AFTER / INSTEAD OF

触发时机。

- `BEFORE`：在触发语句执行前运行。
- `AFTER`：在触发语句执行后运行。
- `INSTEAD OF`：替换对视图的 DML。对视图执行 `INSERT` 时，需要 `INSTEAD OF` 触发器。

### INSERT / DELETE / UPDATE

指定触发事件。`UPDATE OF column` 仅在更新列出的列时触发。多个事件用 `OR` 连接，例如 `INSERT OR UPDATE OR DELETE`。组合多个事件后，任一列出的事件发生时都会执行触发器。行级触发器中可以用 [INSERTING](../functions/inserting.md)、[UPDATING](../functions/updating.md) 和 [DELETING](../functions/deleting.md) 区分当前事件。

### ON table_or_view

指定触发器关联的表或视图。

### FOR EACH ROW

行级触发。对触发语句影响的每一行执行一次触发器体。省略时，按语句级触发，整条语句只执行一次。

### plsql_block

触发器体，以单独一行的 `/` 结束。行级触发器中可以引用当前行的新旧值，具体伪记录写法见 PL/SQL 参考中的触发器章节。触发器体中还可以用 [INSERTING](../functions/inserting.md)、[UPDATING](../functions/updating.md) 和 [DELETING](../functions/deleting.md) 判断当前触发事件。

### 启用状态

新建触发器默认启用。禁用或重新启用见 [ALTER TRIGGER](alter_trigger.md)。

## 示例

### 创建行级插入触发器

下面的语句在表上创建插入前触发器：

```sql
CREATE TABLE trg_demo (id INT);
CREATE OR REPLACE TRIGGER trg_demo_bi
BEFORE INSERT ON trg_demo
FOR EACH ROW
BEGIN
  NULL;
END;
/
DROP TRIGGER trg_demo_bi;
DROP TABLE trg_demo;
```

### 创建触发器后插入一行

```sql
CREATE TABLE trg_cq (id INT);
CREATE OR REPLACE TRIGGER trg_cq_bi BEFORE INSERT ON trg_cq FOR EACH ROW BEGIN NULL; END;
/
INSERT INTO trg_cq VALUES (1);
SELECT id FROM trg_cq;
DROP TRIGGER trg_cq_bi;
DROP TABLE trg_cq;
```

触发器定义保存在数据字典中。对表执行对应 DML 时，触发器体被执行。

### 行级触发器在插入时改写新行

`FOR EACH ROW` 触发器可以对每一行执行。`BEFORE INSERT` 触发器可以改写 `:NEW` 中的列值。

```sql
CREATE TABLE trg_bi4 (id INT, flag INT);
CREATE OR REPLACE TRIGGER trg_bi4_bi BEFORE INSERT ON trg_bi4 FOR EACH ROW BEGIN :NEW.flag := 1; END;
/
INSERT INTO trg_bi4 (id) VALUES (1);
SELECT id, flag FROM trg_bi4;
DROP TRIGGER trg_bi4_bi;
DROP TABLE trg_bi4;
```

### 触发器在 DML 时执行

触发器与表或视图关联。对应 `INSERT`、`UPDATE` 或 `DELETE` 发生时，触发器体被执行。

### 创建触发器后可以禁用再删除

```sql
CREATE TABLE trg_n7 (id INT);
CREATE OR REPLACE TRIGGER trg_n7_bi BEFORE INSERT ON trg_n7 FOR EACH ROW BEGIN NULL; END;
/
ALTER TRIGGER trg_n7_bi DISABLE;
DROP TRIGGER trg_n7_bi;
DROP TABLE trg_n7;
```

### 触发器创建后可以插入并查询

```sql
CREATE TABLE trg_ok8c (id INT);
CREATE OR REPLACE TRIGGER trg_ok8c_bi BEFORE INSERT ON trg_ok8c FOR EACH ROW BEGIN NULL; END;
/
INSERT INTO trg_ok8c VALUES (1);
SELECT id FROM trg_ok8c;
DROP TRIGGER trg_ok8c_bi;
DROP TABLE trg_ok8c;
```

### 用 OR 组合多个触发事件

```sql
CREATE TABLE trg_or14 (id INT, flag INT);
CREATE TABLE trg_or14_log (id INT, ev VARCHAR2(10));
CREATE OR REPLACE TRIGGER trg_or14_ai AFTER INSERT OR UPDATE OR DELETE ON trg_or14 FOR EACH ROW
BEGIN
  IF INSERTING THEN
    INSERT INTO trg_or14_log VALUES (:NEW.id, 'I');
  ELSIF UPDATING THEN
    INSERT INTO trg_or14_log VALUES (:NEW.id, 'U');
  ELSE
    INSERT INTO trg_or14_log VALUES (:OLD.id, 'D');
  END IF;
END;
/
INSERT INTO trg_or14 VALUES (1, 0);
UPDATE trg_or14 SET flag = 1 WHERE id = 1;
DELETE FROM trg_or14 WHERE id = 1;
SELECT id, ev FROM trg_or14_log ORDER BY ev;
DROP TRIGGER trg_or14_ai;
DROP TABLE trg_or14_log;
DROP TABLE trg_or14;
```

### 查询触发器定义

触发器名、所属表和状态可以从 `MY_TRIGGERS` 读取。

```sql
CREATE TABLE dict_tr (id INT);
CREATE OR REPLACE TRIGGER dict_trg
BEFORE INSERT ON dict_tr
FOR EACH ROW
BEGIN
  NULL;
END;
/
SELECT TRIGGER_NAME, TABLE_NAME, STATUS FROM MY_TRIGGERS WHERE TRIGGER_NAME = 'DICT_TRG';
DROP TRIGGER dict_trg;
DROP TABLE dict_tr;
```

### 在视图上创建 INSTEAD OF 触发器

```sql
CREATE TABLE trg_io_t (id INT, name VARCHAR2(20));
CREATE VIEW trg_io_v AS SELECT id, name FROM trg_io_t;
CREATE OR REPLACE TRIGGER trg_io_bi INSTEAD OF INSERT ON trg_io_v FOR EACH ROW
BEGIN
  INSERT INTO trg_io_t VALUES (:NEW.id, :NEW.name);
END;
/
INSERT INTO trg_io_v VALUES (1, 'A');
SELECT id, name FROM trg_io_t;
DROP TRIGGER trg_io_bi;
DROP VIEW trg_io_v;
DROP TABLE trg_io_t;
```

对视图执行 `INSERT` 时，`INSTEAD OF` 触发器替换该插入，并把行写入基表。
