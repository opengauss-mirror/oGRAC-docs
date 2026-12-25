# SERIAL_LASTVAL

## 语法

```
SERIAL_LASTVAL(schema_name, table_name)
```

## 用途

`SERIAL_LASTVAL` 返回指定表最近一次生成的自增值。表必须包含自增列。

## 参数

- `schema_name`：模式名。
- `table_name`：表名。

## 返回值

返回最近一次自增值。

## 空值

任一参数为 `NULL` 时返回错误或空值。调用时给出非空模式名和表名。

## 示例

下面的语句读取自增表最近生成的值：

```sql
CREATE TABLE slv_demo (id SERIAL PRIMARY KEY, name VARCHAR2(20));
INSERT INTO slv_demo (name) VALUES ('A');
SELECT SERIAL_LASTVAL('SYS', 'SLV_DEMO') FROM SYS_DUMMY;
DROP TABLE slv_demo;
```

下面的语句连续插入两行后再次读取：

```sql
CREATE TABLE slv_demo2 (id SERIAL PRIMARY KEY, name VARCHAR2(20));
INSERT INTO slv_demo2 (name) VALUES ('A');
INSERT INTO slv_demo2 (name) VALUES ('B');
SELECT SERIAL_LASTVAL('SYS', 'SLV_DEMO2') FROM SYS_DUMMY;
DROP TABLE slv_demo2;
```

