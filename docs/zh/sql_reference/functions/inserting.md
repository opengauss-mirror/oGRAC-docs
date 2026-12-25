# INSERTING

## 语法

```
INSERTING
```

## 用途

`INSERTING` 用在触发器中，判断当前触发事件是否为插入。插入时为真，否则为假。触发器写法见 [CREATE TRIGGER](../statements/create_trigger.md)。

## 参数

- 无参数。

## 返回值

当前语句是插入时返回真，否则返回假。

## 空值

该函数不接受参数。

## 示例

下面的语句在插入触发器中判断当前事件，并写入标志列：

```sql
CREATE TABLE trg_ins13 (id INT, flag INT);
CREATE OR REPLACE TRIGGER trg_ins13_bi
BEFORE INSERT ON trg_ins13
FOR EACH ROW
BEGIN
  IF INSERTING THEN
    :NEW.flag := 1;
  END IF;
END;
/
INSERT INTO trg_ins13 (id) VALUES (1);
SELECT id, flag FROM trg_ins13;
DROP TRIGGER trg_ins13_bi;
DROP TABLE trg_ins13;
```

下面的语句再次用插入触发器写入标志：

```sql
CREATE TABLE trg_ins14 (id INT, flag INT);
CREATE OR REPLACE TRIGGER trg_ins14_bi
BEFORE INSERT ON trg_ins14
FOR EACH ROW
BEGIN
  IF INSERTING THEN
    :NEW.flag := 2;
  END IF;
END;
/
INSERT INTO trg_ins14 (id) VALUES (1);
SELECT id, flag FROM trg_ins14;
DROP TRIGGER trg_ins14_bi;
DROP TABLE trg_ins14;
```

