# ALTER TRIGGER

## 用途

`ALTER TRIGGER` 启用或禁用触发器。

## 前提条件

修改自己的触发器需要相应权限。修改其他用户的触发器需要更高权限。触发器必须已经存在。

## 语法

```
ALTER TRIGGER [schema.]trigger_name { ENABLE | DISABLE }
```

## 语义

### schema.trigger_name

要修改的触发器。省略 `schema` 时，修改当前用户模式中的触发器。

### ENABLE

启用触发器。启用后，对应 DML 会再次执行该触发器。新建触发器默认启用。

### DISABLE

禁用触发器。禁用后，对应 DML 不再触发该触发器，触发器定义仍保留。

### 与 DROP TRIGGER 的关系

临时停止触发器时使用 `DISABLE`。不再需要触发器时使用 [DROP TRIGGER](drop_trigger.md)。

## 示例

### 禁用并重新启用触发器

下面的语句禁用触发器后再启用：

```sql
CREATE TABLE at_demo (id INT);
CREATE OR REPLACE TRIGGER at_demo_bi BEFORE INSERT ON at_demo FOR EACH ROW BEGIN NULL; END;
/
ALTER TRIGGER at_demo_bi DISABLE;
ALTER TRIGGER at_demo_bi ENABLE;
DROP TRIGGER at_demo_bi;
DROP TABLE at_demo;
```

触发器状态可以从 `MY_TRIGGERS` 读取。禁用后状态为 `DISABLED`，重新启用后状态为 `ENABLED`。

```sql
CREATE TABLE trg_st (id INT);
CREATE OR REPLACE TRIGGER trg_st_bi BEFORE INSERT ON trg_st FOR EACH ROW BEGIN NULL; END;
/
ALTER TRIGGER trg_st_bi DISABLE;
SELECT TRIGGER_NAME, STATUS FROM MY_TRIGGERS WHERE TRIGGER_NAME = 'TRG_ST_BI';
ALTER TRIGGER trg_st_bi ENABLE;
SELECT TRIGGER_NAME, STATUS FROM MY_TRIGGERS WHERE TRIGGER_NAME = 'TRG_ST_BI';
DROP TRIGGER trg_st_bi;
DROP TABLE trg_st;
```

### 禁用后再插入

```sql
CREATE TABLE at_flag (id INT, flag INT);
CREATE OR REPLACE TRIGGER at_flag_bi BEFORE INSERT ON at_flag FOR EACH ROW BEGIN :NEW.flag := 1; END;
/
ALTER TRIGGER at_flag_bi DISABLE;
INSERT INTO at_flag (id) VALUES (1);
ALTER TRIGGER at_flag_bi ENABLE;
INSERT INTO at_flag (id) VALUES (2);
SELECT id, flag FROM at_flag ORDER BY id;
DROP TRIGGER at_flag_bi;
DROP TABLE at_flag;
```

## 使用限制

- 触发器必须已经存在。
- 禁用后，对应 DML 不再执行该触发器，定义仍保留。
- 重新启用后，后续 DML 再次执行该触发器。

### 禁用期间插入后再启用

```sql
CREATE TABLE at_q (id INT, flag INT);
CREATE OR REPLACE TRIGGER at_q_bi BEFORE INSERT ON at_q FOR EACH ROW BEGIN :NEW.flag := 9; END;
/
ALTER TRIGGER at_q_bi DISABLE;
INSERT INTO at_q (id) VALUES (1);
ALTER TRIGGER at_q_bi ENABLE;
INSERT INTO at_q (id) VALUES (2);
SELECT id, flag FROM at_q ORDER BY id;
DROP TRIGGER at_q_bi;
DROP TABLE at_q;
```

### 禁用后再启用触发器

```sql
CREATE TABLE trg_altq (id INT);
CREATE OR REPLACE TRIGGER trg_altq_bi BEFORE INSERT ON trg_altq FOR EACH ROW BEGIN NULL; END;
/
ALTER TRIGGER trg_altq_bi DISABLE;
ALTER TRIGGER trg_altq_bi ENABLE;
DROP TRIGGER trg_altq_bi;
DROP TABLE trg_altq;
```

禁用触发器不会删除触发器定义。重新启用后，对应 DML 再次执行该触发器。

### 禁用期间已有行不会被补触发

禁用触发器只影响后续 DML。禁用前已经插入的行不会因为重新启用而被再次触发。

```sql
CREATE TABLE at_keep4 (id INT, flag INT);
CREATE OR REPLACE TRIGGER at_keep4_bi BEFORE INSERT ON at_keep4 FOR EACH ROW BEGIN :NEW.flag := 1; END;
/
INSERT INTO at_keep4 (id) VALUES (1);
ALTER TRIGGER at_keep4_bi DISABLE;
INSERT INTO at_keep4 (id) VALUES (2);
ALTER TRIGGER at_keep4_bi ENABLE;
INSERT INTO at_keep4 (id) VALUES (3);
SELECT id, flag FROM at_keep4 ORDER BY id;
DROP TRIGGER at_keep4_bi;
DROP TABLE at_keep4;
```

### 禁用触发器保留定义

`DISABLE` 停止触发器执行，但不删除触发器定义。重新 `ENABLE` 后，后续 DML 再次执行该触发器。

### 禁用触发器后触发表仍可插入

```sql
CREATE TABLE at_ok8 (id INT);
CREATE OR REPLACE TRIGGER at_ok8_bi BEFORE INSERT ON at_ok8 FOR EACH ROW BEGIN NULL; END;
/
ALTER TRIGGER at_ok8_bi DISABLE;
INSERT INTO at_ok8 VALUES (1);
SELECT id FROM at_ok8;
DROP TRIGGER at_ok8_bi;
DROP TABLE at_ok8;
```
