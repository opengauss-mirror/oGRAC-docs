# ALTER SEQUENCE

## 用途

`ALTER SEQUENCE` 修改序列的步长、边界、循环、缓存或顺序属性，也可以把序列重新开始。

## 前提条件

修改自己的序列需要相应权限。修改其他用户的序列需要更高权限。序列必须已经存在。

## 语法

```
ALTER SEQUENCE [schema.]sequence_name
  [INCREMENT BY increment_value]
  [START WITH start_value]
  [{ MINVALUE min_value | NOMINVALUE }]
  [{ MAXVALUE max_value | NOMAXVALUE }]
  [{ CYCLE | NOCYCLE }]
  [{ CACHE cache_size | NOCACHE }]
  [{ ORDER | NOORDER }]
  [RESTART]
```

## 语义

### schema.sequence_name

要修改的序列。省略 `schema` 时，修改当前用户模式中的序列。

### INCREMENT BY、MINVALUE、MAXVALUE、CYCLE、CACHE、ORDER

参数含义与 `CREATE SEQUENCE` 相同。详见 [CREATE SEQUENCE](create_sequence.md)。修改后的最小值必须小于最大值，当前序列值必须仍落在新的边界内。

单独写出 `START WITH` 会失败。`START WITH` 只能与 `RESTART` 一起使用，用来指定重新开始后的第一个值。

### RESTART

把序列重新开始。省略 `START WITH` 时，递增序列从 `MINVALUE` 重新开始，递减序列从 `MAXVALUE` 重新开始。写出 `START WITH start_value` 时，重新开始后的第一个值是 `start_value`，该值必须落在 `MINVALUE` 和 `MAXVALUE` 之间。

```sql
CREATE SEQUENCE seq_rstv START WITH 5 MINVALUE 1 MAXVALUE 10;
SELECT seq_rstv.NEXTVAL FROM SYS_DUMMY;
ALTER SEQUENCE seq_rstv RESTART;
SELECT seq_rstv.NEXTVAL FROM SYS_DUMMY;
ALTER SEQUENCE seq_rstv RESTART START WITH 7;
SELECT seq_rstv.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_rstv;
```

修改后的增量可以从 `MY_SEQUENCES` 读取。

```sql
CREATE SEQUENCE seq_altq START WITH 1 INCREMENT BY 1;
ALTER SEQUENCE seq_altq INCREMENT BY 5;
SELECT SEQUENCE_NAME, INCREMENT_BY FROM MY_SEQUENCES WHERE SEQUENCE_NAME = 'SEQ_ALTQ';
DROP SEQUENCE seq_altq;
```

### 已发出的序列值

修改序列不会改写已经写入表中的序列值。如果新步长或新边界与已有业务键冲突，需要另行处理。

## 示例

### 修改序列步长和边界

下面的语句把序列步长改为 2，并允许循环：

```sql
CREATE SEQUENCE seq_alt START WITH 1 INCREMENT BY 1 MINVALUE 1 MAXVALUE 100 NOCYCLE CACHE 2;
SELECT seq_alt.NEXTVAL FROM SYS_DUMMY;
ALTER SEQUENCE seq_alt INCREMENT BY 2 MAXVALUE 200 CYCLE;
DROP SEQUENCE seq_alt;
```

### 重新开始序列

```sql
CREATE SEQUENCE seq_rst START WITH 1;
SELECT seq_rst.NEXTVAL FROM SYS_DUMMY;
ALTER SEQUENCE seq_rst RESTART;
SELECT seq_rst.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_rst;
```

## 使用限制

- 单独写出 `START WITH` 会失败。`START WITH` 只能与 `RESTART` 一起使用。
- `RESTART START WITH` 的取值必须落在 `MINVALUE` 和 `MAXVALUE` 之间。
- 修改后的最小值必须小于最大值。
- 修改序列不会改写已经写入表中的序列值。

### 修改缓存和循环属性

```sql
CREATE SEQUENCE seq_cache START WITH 1 INCREMENT BY 1 CACHE 2 NOCYCLE;
SELECT seq_cache.NEXTVAL FROM SYS_DUMMY;
ALTER SEQUENCE seq_cache CACHE 4 CYCLE;
SELECT seq_cache.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_cache;
```

### 修改增量后继续取值

```sql
CREATE SEQUENCE seq_altq START WITH 1 INCREMENT BY 1;
SELECT seq_altq.NEXTVAL FROM SYS_DUMMY;
ALTER SEQUENCE seq_altq INCREMENT BY 2;
SELECT seq_altq.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_altq;
```

修改增量后，后续 `NEXTVAL` 按新增量生成。已经生成的序列值不会被改写。

### 修改最大值后继续取值

```sql
CREATE SEQUENCE seq_maxq START WITH 1 INCREMENT BY 1 MAXVALUE 10;
SELECT seq_maxq.NEXTVAL FROM SYS_DUMMY;
ALTER SEQUENCE seq_maxq MAXVALUE 20;
SELECT seq_maxq.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_maxq;
```

修改最大值后，后续 `NEXTVAL` 按新上限生成。已经生成的序列值不会被改写。

### 关闭缓存后继续取号

```sql
CREATE SEQUENCE seq_nc6 START WITH 1 CACHE 2;
ALTER SEQUENCE seq_nc6 NOCACHE;
SELECT seq_nc6.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_nc6;
```

`NOCACHE` 让后续取号不再使用预分配缓存。已经生成的序列值不会被改写。

### 改为按请求顺序取号

```sql
CREATE SEQUENCE seq_or8 START WITH 1 NOORDER;
ALTER SEQUENCE seq_or8 ORDER;
SELECT seq_or8.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_or8;
```

### 修改最小值、边界和顺序属性

```sql
CREATE SEQUENCE seq_altm START WITH 1 MINVALUE 1 MAXVALUE 10;
ALTER SEQUENCE seq_altm MINVALUE 1;
ALTER SEQUENCE seq_altm NOMINVALUE;
ALTER SEQUENCE seq_altm NOMAXVALUE;
ALTER SEQUENCE seq_altm NOCYCLE;
ALTER SEQUENCE seq_altm NOORDER;
SELECT seq_altm.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_altm;
```
