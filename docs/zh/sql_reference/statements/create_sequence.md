# CREATE SEQUENCE

## 用途

使用 `CREATE SEQUENCE` 创建序列生成器，用于产生递增或递减的数值。序列常用于生成主键或业务流水号。

## 前提条件

在自己的模式中创建序列需要相应权限。在其他用户模式中创建需要更高权限。

## 语法

```
CREATE SEQUENCE [schema.]sequence_name
  [INCREMENT BY increment_value]
  [START WITH start_value]
  [{ MINVALUE min_value | NOMINVALUE }]
  [{ MAXVALUE max_value | NOMAXVALUE }]
  [{ CYCLE | NOCYCLE }]
  [{ CACHE cache_size | NOCACHE }]
  [{ ORDER | NOORDER }]
```

## 语义

### schema.sequence_name

序列名。省略 `schema` 时，序列创建在当前用户模式中。同一模式中序列名必须唯一。

### INCREMENT BY

步长，默认 1。正数生成递增序列，负数生成递减序列。步长不能为 0。

### START WITH

起始值。省略时，递增序列从最小值开始，递减序列从最大值开始。起始值必须落在最小值和最大值之间。

### MINVALUE / NOMINVALUE

指定最小值。省略或指定 `NOMINVALUE` 时，递增序列默认最小值为 1，递减序列默认最小值为 `-2^63+1`。

### MAXVALUE / NOMAXVALUE

指定最大值。省略或指定 `NOMAXVALUE` 时，递增序列默认最大值为 `2^63-1`，递减序列默认最大值为 `-1`。最大值必须大于最小值。

### CYCLE / NOCYCLE

`CYCLE` 允许序列到达边界后循环。循环后不能保证序列值唯一。`NOCYCLE` 在到达边界后再取下一个值会报错。默认 `NOCYCLE`。

### CACHE / NOCACHE

`CACHE` 指定内存中预分配的序列号个数。缓存可以提高取号性能，但实例异常退出时可能丢失部分序列号。`CACHE` 的最小值通常为 2。`NOCACHE` 每次从数据库读取序列值。

### ORDER / NOORDER

`ORDER` 要求按请求顺序生成序列值。`NOORDER` 不保证顺序。默认 `NOORDER`。

### NEXTVAL 和 CURRVAL

`sequence.NEXTVAL` 返回下一个值，`sequence.CURRVAL` 返回当前会话最近一次取得的值。当前会话尚未调用 `NEXTVAL` 时，不能使用 `CURRVAL`。

## 示例

### 创建并取下一个序列值

```sql
CREATE SEQUENCE seq_demo START WITH 1 INCREMENT BY 1;
SELECT seq_demo.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_demo;
```

### 查询序列定义

序列名、最小值、增量和缓存大小可以从 `MY_SEQUENCES` 读取。

```sql
CREATE SEQUENCE dict_s START WITH 1 INCREMENT BY 1;
SELECT SEQUENCE_NAME, MIN_VALUE, INCREMENT_BY, CACHE_SIZE FROM MY_SEQUENCES WHERE SEQUENCE_NAME = 'DICT_S';
DROP SEQUENCE dict_s;
```

### 创建带缓存和循环的序列

```sql
CREATE SEQUENCE seq_q INCREMENT BY 10 START WITH 1000 CACHE 2 MAXVALUE 10000 CYCLE;
SELECT seq_q.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_q;
```

### 创建递减序列

```sql
CREATE SEQUENCE seq_neg INCREMENT BY -1 START WITH 10 MAXVALUE 10 MINVALUE 1;
SELECT seq_neg.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_neg;
```

### 创建序列后连续取值

```sql
CREATE SEQUENCE seq_q START WITH 1 INCREMENT BY 1;
SELECT seq_q.NEXTVAL FROM SYS_DUMMY;
SELECT seq_q.NEXTVAL FROM SYS_DUMMY;
SELECT seq_q.CURRVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_q;
```

`NEXTVAL` 生成下一个序列值。`CURRVAL` 返回当前会话最近一次生成的序列值。

### 各参数如何共同决定下一个值

`START WITH` 给出第一个值。`INCREMENT BY` 给出步长。`MINVALUE` 和 `MAXVALUE` 给出边界。`CYCLE` 允许到达边界后循环。`CACHE` 指定预分配个数。`ORDER` 要求按请求顺序生成。当前会话第一次取号前，不能使用 `CURRVAL`。

```sql
CREATE SEQUENCE seq_rule4 INCREMENT BY 2 START WITH 2 MINVALUE 2 MAXVALUE 10 NOCYCLE CACHE 2;
SELECT seq_rule4.NEXTVAL FROM SYS_DUMMY;
SELECT seq_rule4.NEXTVAL FROM SYS_DUMMY;
SELECT seq_rule4.CURRVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_rule4;
```

### 序列生成数值

`NEXTVAL` 返回下一个序列值。`CURRVAL` 返回当前会话最近一次取得的值。当前会话尚未调用 `NEXTVAL` 时，不能使用 `CURRVAL`。

### 创建序列后连续取号

```sql
CREATE SEQUENCE seq_n7 START WITH 5 INCREMENT BY 5;
SELECT seq_n7.NEXTVAL FROM SYS_DUMMY;
SELECT seq_n7.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_n7;
```

### 创建带最大值的序列

```sql
CREATE SEQUENCE seq_ok8 START WITH 1 MAXVALUE 10;
SELECT seq_ok8.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_ok8;
```

### 创建不缓存、不排序且不设边界的序列

```sql
CREATE SEQUENCE seq_nc2 START WITH 1 NOCACHE;
SELECT seq_nc2.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_nc2;

CREATE SEQUENCE seq_no2 START WITH 1 NOORDER;
SELECT seq_no2.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_no2;

CREATE SEQUENCE seq_nv2 START WITH 1 NOMINVALUE NOMAXVALUE;
SELECT seq_nv2.NEXTVAL FROM SYS_DUMMY;
DROP SEQUENCE seq_nv2;
```
