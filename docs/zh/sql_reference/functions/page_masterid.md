# PAGE_MASTERID

## 语法

```
PAGE_MASTERID(page_id)
```

## 用途

`PAGE_MASTERID` 返回指定页面所属的主页面标识。

## 参数

- `page_id`：页面标识。

## 返回值

返回主页面标识。

## 空值

`page_id` 为 `NULL` 时返回 `NULL`。

## 示例

下面的语句返回页面的主页面标识：

```sql
SELECT PAGE_MASTERID(1) FROM SYS_DUMMY;
SELECT PAGE_MASTERID(NULL) FROM SYS_DUMMY;
```

下面的语句按表中保存的页面标识计算主页面标识：

```sql
CREATE TABLE pmid_demo (id INT, page_id INT);
INSERT INTO pmid_demo VALUES (1, 1);
INSERT INTO pmid_demo VALUES (2, 2);
SELECT id, PAGE_MASTERID(page_id) FROM pmid_demo ORDER BY id;
DROP TABLE pmid_demo;
```

