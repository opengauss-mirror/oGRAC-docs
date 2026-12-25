# DELETING

## 语法

```
DELETING
```

## 用途

`DELETING` 用在触发器中，判断当前触发事件是否为删除。删除时为真，否则为假。触发器写法见 [CREATE TRIGGER](../statements/create_trigger.md)。

## 参数

- 无参数。

## 返回值

当前语句是删除时返回真，否则返回假。

## 空值

该函数不接受参数。

## 示例

下面的语句在删除触发器中判断当前事件，并把被删行写入日志表：

```sql
CREATE TABLE trg_del13 (id INT);
INSERT INTO trg_del13 VALUES (1);
CREATE TABLE trg_del13_log (id INT);
CREATE OR REPLACE TRIGGER trg_del13_ad
AFTER DELETE ON trg_del13
FOR EACH ROW
BEGIN
  IF DELETING THEN
    INSERT INTO trg_del13_log VALUES (:OLD.id);
  END IF;
END;
/
DELETE FROM trg_del13 WHERE id = 1;
SELECT id FROM trg_del13_log;
DROP TRIGGER trg_del13_ad;
DROP TABLE trg_del13;
DROP TABLE trg_del13_log;
```

下面的语句再次用删除触发器记录被删行：

```sql
CREATE TABLE trg_del14 (id INT);
INSERT INTO trg_del14 VALUES (2);
CREATE TABLE trg_del14_log (id INT);
CREATE OR REPLACE TRIGGER trg_del14_ad
AFTER DELETE ON trg_del14
FOR EACH ROW
BEGIN
  IF DELETING THEN
    INSERT INTO trg_del14_log VALUES (:OLD.id);
  END IF;
END;
/
DELETE FROM trg_del14 WHERE id = 2;
SELECT id FROM trg_del14_log;
DROP TRIGGER trg_del14_ad;
DROP TABLE trg_del14;
DROP TABLE trg_del14_log;
```

