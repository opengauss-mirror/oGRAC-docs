# FLASHBACK TABLE

## 用途

`FLASHBACK TABLE` 把表恢复到指定 SCN、时间点，或从回收站恢复已删除、已清空的表。

## 前提条件

闪回自己的表需要相应权限。闪回其他用户的表需要更高权限。从回收站闪回要求实例已开启回收站。

## 语法

```
FLASHBACK TABLE [schema_name.]table_name
  [ { PARTITION | SUBPARTITION } partition_name ]
  TO { SCN scn_expr | TIMESTAMP ts_expr | BEFORE { DROP [RENAME TO table_name] | TRUNCATE [FORCE] } }
```

## 语义

### schema_name.table_name

要闪回的表。省略 `schema_name` 时，使用当前用户模式中的表。

### TO SCN

把表恢复到指定 SCN 对应的一致性点。该时间点之后的修改会被撤销。

### TO TIMESTAMP

把表恢复到指定时间戳对应的一致性点。

### BEFORE DROP

从回收站恢复已删除的表。`RENAME TO` 可在恢复时使用新表名。`SYS` 删除的表不会进入回收站，因此不能按 `BEFORE DROP` 恢复。

### PARTITION / SUBPARTITION

闪回指定分区或子分区。分区名必须已经存在。`TRUNCATE PARTITION` 之后，可以用 `FLASHBACK TABLE ... PARTITION partition_name TO BEFORE TRUNCATE` 恢复该分区。`TRUNCATE SUBPARTITION` 之后，可以用 `FLASHBACK TABLE ... SUBPARTITION subpartition_name TO BEFORE TRUNCATE` 恢复该子分区。

### BEFORE TRUNCATE

从回收站恢复被 `TRUNCATE` 清空的表或分区。可以写出 `FORCE`。普通用户清空的表或分区可以进入回收站。`SYS` 清空的表或分区不会进入回收站，因此不能按 `BEFORE TRUNCATE` 恢复。

### 回收站

从回收站闪回要求实例已开启回收站。回收站开关可以从 `DV_PARAMETERS` 读取。回收站中的对象名和原名可以从 `SYS_RECYCLEBIN` 读取。

## 示例

### 按时间点闪回表

下面的语句提交一行后，把表闪回到当前时间点：

```sql
CREATE TABLE fb_demo (id INT);
INSERT INTO fb_demo VALUES (1);
COMMIT;
FLASHBACK TABLE fb_demo TO TIMESTAMP SYSTIMESTAMP;
SELECT id FROM fb_demo;
DROP TABLE fb_demo;
```

### 按 SCN 闪回表

`TO SCN` 需要写入具体的 SCN 值。下面的过程先记下当前 SCN，再插入第二行，然后把表闪回到记下的 SCN：

```sql
CREATE TABLE fb_scn_demo (id INT);
INSERT INTO fb_scn_demo VALUES (1);
COMMIT;
DECLARE
  v NUMBER;
BEGIN
  SELECT CURRENT_SCN INTO v FROM DV_DATABASE;
  INSERT INTO fb_scn_demo VALUES (2);
  COMMIT;
  EXECUTE IMMEDIATE 'FLASHBACK TABLE fb_scn_demo TO SCN ' || v;
END;
/
SELECT id FROM fb_scn_demo ORDER BY id;
DROP TABLE fb_scn_demo;
```

闪回成功后，第二行不再出现。也可以先执行 `SELECT CURRENT_SCN FROM DV_DATABASE`，再把读到的值写入 `FLASHBACK TABLE ... TO SCN`。

## 使用限制

- 从回收站闪回要求实例已开启回收站。
- `SYS` 删除的表不会进入回收站。
- 闪回到指定 SCN 或时间点后，该时间点之后的修改会被撤销。

### 闪回前确认回收站状态

普通用户删除的表可以进入回收站。`SYS` 删除的表不会进入回收站。闪回前，先确认目标对象仍在回收站中。回收站开关可以从 `DV_PARAMETERS` 读取。回收站中的对象名和原名可以从 `SYS_RECYCLEBIN` 读取。

```sql
SELECT NAME, VALUE FROM DV_PARAMETERS WHERE NAME = 'RECYCLEBIN';
SELECT NAME, ORG_NAME FROM SYS_RECYCLEBIN;
```

对象被 `PURGE` 后，不能再闪回。回收站操作见 [PURGE](purge.md)。

### 闪回后查询当前行

按时间点闪回后，该时间点之后的修改会被撤销。下面的语句提交一行后，把表闪回到当前时间点，再查询当前行：

```sql
CREATE TABLE fb_now4 (id INT);
INSERT INTO fb_now4 VALUES (1);
COMMIT;
FLASHBACK TABLE fb_now4 TO TIMESTAMP SYSTIMESTAMP;
SELECT id FROM fb_now4;
DROP TABLE fb_now4;
```

### 闪回按一致性点恢复表

按 SCN 或时间戳闪回后，该时间点之后的修改会被撤销。从回收站闪回要求目标对象仍在回收站中。

### 闪回后可以继续插入

```sql
CREATE TABLE fb_in7 (id INT);
INSERT INTO fb_in7 VALUES (1);
COMMIT;
FLASHBACK TABLE fb_in7 TO TIMESTAMP SYSTIMESTAMP;
INSERT INTO fb_in7 VALUES (2);
SELECT id FROM fb_in7 ORDER BY id;
DROP TABLE fb_in7;
```

### 按当前时间点闪回后查询

```sql
CREATE TABLE fb_ok8c (id INT);
INSERT INTO fb_ok8c VALUES (1);
COMMIT;
FLASHBACK TABLE fb_ok8c TO TIMESTAMP SYSTIMESTAMP;
SELECT id FROM fb_ok8c;
DROP TABLE fb_ok8c;
```

### 闪回被清空的表

普通用户清空表后，可以从回收站恢复。下面的语句由普通用户执行：

```sql
CREATE TABLE fb_tr (id INT);
INSERT INTO fb_tr VALUES (1);
COMMIT;
TRUNCATE TABLE fb_tr;
FLASHBACK TABLE fb_tr TO BEFORE TRUNCATE;
SELECT id FROM fb_tr;
DROP TABLE fb_tr;
```

也可以写出 `FORCE`：

```sql
CREATE TABLE fb_trf (id INT);
INSERT INTO fb_trf VALUES (1);
COMMIT;
TRUNCATE TABLE fb_trf;
FLASHBACK TABLE fb_trf TO BEFORE TRUNCATE FORCE;
SELECT id FROM fb_trf;
DROP TABLE fb_trf;
```

### 闪回被清空的分区

普通用户清空分区后，可以从回收站恢复。下面的语句由普通用户执行：

```sql
CREATE TABLE fb_pt (id INT)
PARTITION BY RANGE (id) (
  PARTITION p1 VALUES LESS THAN (10),
  PARTITION p2 VALUES LESS THAN (20)
);
INSERT INTO fb_pt VALUES (1);
INSERT INTO fb_pt VALUES (12);
COMMIT;
ALTER TABLE fb_pt TRUNCATE PARTITION p1;
FLASHBACK TABLE fb_pt PARTITION p1 TO BEFORE TRUNCATE;
SELECT id FROM fb_pt ORDER BY id;
DROP TABLE fb_pt;
```

### 闪回被清空的子分区

普通用户清空子分区后，可以从回收站恢复。下面的语句由普通用户执行：

```sql
CREATE TABLE fb_spu (id INT, c1 INT)
PARTITION BY RANGE (id)
SUBPARTITION BY HASH (c1) (
  PARTITION p1 VALUES LESS THAN (10)
    (SUBPARTITION sp1, SUBPARTITION sp2)
);
INSERT INTO fb_spu VALUES (1, 1);
INSERT INTO fb_spu VALUES (1, 2);
COMMIT;
ALTER TABLE fb_spu TRUNCATE SUBPARTITION sp1;
FLASHBACK TABLE fb_spu SUBPARTITION sp1 TO BEFORE TRUNCATE;
SELECT id, c1 FROM fb_spu ORDER BY c1;
DROP TABLE fb_spu;
```

### 闪回已删除的表并改名

普通用户删除表后，可以从回收站恢复，并用 `RENAME TO` 指定新表名。下面的语句由普通用户执行：

```sql
CREATE TABLE fb_drop (id INT);
INSERT INTO fb_drop VALUES (1);
DROP TABLE fb_drop;
FLASHBACK TABLE fb_drop TO BEFORE DROP RENAME TO fb_drop2;
SELECT id FROM fb_drop2;
DROP TABLE fb_drop2;
```

恢复后，原表名不再指向该表，查询使用新表名。
