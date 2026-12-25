# RAND

## 语法

```
RAND([seed])
```

## 用途

`RAND` 返回 0 到 1 之间的随机数。给出相同种子时，返回值可以复现。

## 参数

- `seed`：随机种子。省略时使用当前随机序列。

## 返回值

返回随机数。

## 空值

需要固定结果时给出非空种子。

## 示例

下面的语句返回随机数：

```sql
SELECT RAND() FROM SYS_DUMMY;
SELECT RAND(1) FROM SYS_DUMMY;
SELECT RAND(1) FROM SYS_DUMMY;
```

下面的语句为表中每一行生成随机数：

```sql
CREATE TABLE rand_demo (id INT);
INSERT INTO rand_demo VALUES (1);
INSERT INTO rand_demo VALUES (2);
SELECT id, RAND(id) FROM rand_demo ORDER BY id;
DROP TABLE rand_demo;
```

