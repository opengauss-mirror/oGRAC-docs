# UPDATING

## 语法

```
UPDATING
```

## 用途

`UPDATING` 用在触发器中，判断当前触发事件是否为更新。更新时为真，否则为假。触发器写法见 [CREATE TRIGGER](../statements/create_trigger.md)。

## 参数

- 无参数。

## 返回值

当前语句是更新时返回真，否则返回假。

## 空值

该函数不接受参数。

## 示例

下面的语句在更新触发器中判断当前事件：

```sql
CREATE TABLE upd_demo (id INT, v INT);
INSERT INTO upd_demo VALUES (1, 10);
CREATE OR REPLACE TRIGGER upd_demo_trg
BEFORE UPDATE ON upd_demo
FOR EACH ROW
BEGIN
  IF UPDATING THEN
    :NEW.v := :NEW.v;
  END IF;
END;
/
UPDATE upd_demo SET v = 20 WHERE id = 1;
SELECT v FROM upd_demo;
DROP TRIGGER upd_demo_trg;
DROP TABLE upd_demo;
```

下面的语句再次用更新触发器改写新值：

```sql
CREATE TABLE upd_demo2 (id INT, v INT);
INSERT INTO upd_demo2 VALUES (1, 10);
CREATE OR REPLACE TRIGGER upd_demo2_trg
BEFORE UPDATE ON upd_demo2
FOR EACH ROW
BEGIN
  IF UPDATING THEN
    :NEW.v := :NEW.v + 1;
  END IF;
END;
/
UPDATE upd_demo2 SET v = 20 WHERE id = 1;
SELECT v FROM upd_demo2;
DROP TRIGGER upd_demo2_trg;
DROP TABLE upd_demo2;
```

