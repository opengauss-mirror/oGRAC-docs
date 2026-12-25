# PI

## 语法

```
PI()
```

## 用途

`PI` 返回圆周率。三角函数的参数和返回值使用弧度，见 [单行函数](single_row_functions.md)。

## 参数

- 无参数。

## 返回值

返回圆周率。

## 空值

该函数不接受参数。

## 示例

下面的语句返回圆周率：

```sql
SELECT PI() FROM SYS_DUMMY;
SELECT RADIANS(180) FROM SYS_DUMMY;
```

下面的语句用圆周率计算表中半径对应的圆面积：

```sql
CREATE TABLE pi_demo (id INT, r NUMBER);
INSERT INTO pi_demo VALUES (1, 1);
INSERT INTO pi_demo VALUES (2, 2);
SELECT id, PI() * r * r FROM pi_demo ORDER BY id;
DROP TABLE pi_demo;
```

