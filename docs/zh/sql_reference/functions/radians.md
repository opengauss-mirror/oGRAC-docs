# RADIANS

## 语法

```
RADIANS(n)
```

## 用途

`RADIANS` 把角度转换成弧度。`RADIANS(180)` 等于 [PI](pi.md) 的返回值。

## 参数

- `n`：角度值。

## 返回值

返回弧度。

## 空值

`n` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句把角度转成弧度：

```sql
SELECT RADIANS(180) FROM SYS_DUMMY;
SELECT RADIANS(90) FROM SYS_DUMMY;
SELECT RADIANS(NULL) FROM SYS_DUMMY;
```

下面的语句把表中的角度转成弧度：

```sql
CREATE TABLE rad_demo (id INT, deg NUMBER);
INSERT INTO rad_demo VALUES (1, 180);
INSERT INTO rad_demo VALUES (2, 90);
SELECT id, RADIANS(deg) FROM rad_demo ORDER BY id;
DROP TABLE rad_demo;
```

