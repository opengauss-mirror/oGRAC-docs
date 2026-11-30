---
description: "介绍 oGRAC A 兼容模式下使用 Bison 解析器时的 SELECT OFFSET FETCH 语法，包括分页、按行数或百分比取行，以及结合 ORDER BY 保留边界并列行。"
keywords: [oGRAC, A 兼容模式, Bison, SELECT, OFFSET FETCH, 分页查询, PERCENT, WITH TIES, ORDER BY]
---

# OFFSET FETCH

## 功能描述

`OFFSET` 和 `FETCH` 用于限制 SELECT 返回的结果。可单独使用 `OFFSET` 跳过指定行数，单独使用 `FETCH` 取前若干行，或组合使用以实现分页。也可以用 `PERCENT` 按百分比取行；用 `WITH TIES` 与 `ORDER BY` 组合，保留与边界行并列的行。

## 注意事项

- OFFSET FETCH语法仅支持 A 兼容模式下的 Bison 解析器，需将 [use_bison_parser](../../../database_reference/database_reference.md#use_bison_parser) 设置为 `TRUE`。
- 子句作用于所在的查询块；写在集合运算的外层时，作用于集合运算的整体结果。不能与旧 `LIMIT` 或旧 `OFFSET` 语法在同一查询层混用，旧语法的行为不变。
- 不指定 `ORDER BY` 时，不保证返回哪些行及其顺序。需要稳定分页时，建议用能唯一确定行顺序的排序键。
- 与 `FOR UPDATE` 在同一查询层使用时，只支持不带 `ORDER BY`、不带显式 `OFFSET` 的按行数 `FETCH ... ONLY`。即使偏移量为 0，也不能显式写 `OFFSET`。

## 语法格式

```sql
SELECT ...
[ ORDER BY ... ]
[ OFFSET offset { ROW | ROWS } ]
[ FETCH { FIRST | NEXT }
    { [ rowcount ] | percent PERCENT }
    { ROW | ROWS } { ONLY | WITH TIES }
]
```

`[]` 内可省略，`{ A | B }` 内必选一项。`OFFSET` 和 `FETCH` 可以只写其一；同时使用时，先写 `OFFSET`，再写 `FETCH`。`FIRST` 与 `NEXT` 等价，`ROW` 与 `ROWS` 等价。

## 参数说明

| 参数 | 说明 |
| --- | --- |
| `offset` | 要跳过的行数，写 `OFFSET` 时必须提供。未写 `OFFSET` 时不跳过行；非负小数截去小数部分，负数按 0 处理，`NULL` 返回空结果。若只写 `OFFSET`，则返回跳过后的所有剩余行。 |
| `rowcount` | 按行数取行时的数量，省略时默认为 1；`NULL` 返回空结果。使用 `ONLY` 时，非负小数截去小数部分，负数按 0 处理，取 0 行时返回空结果。有序的 `WITH TIES` 使用下文的取值规则。 |
| `percent` | 取行百分比，写 `PERCENT` 时必须提供，可为小数。计算方式见下文。 |
| `ONLY` | 最多返回指定行数或按百分比算出的行数。剩余行数不足时，返回全部剩余行。 |
| `WITH TIES` | 有 `ORDER BY` 时保留与边界行排序键相同的行，返回行数可能超过指定数量。无 `ORDER BY` 时按 `ONLY` 处理。 |

数量参数支持数值、可转换为数值的字符串、`NULL`、绑定参数，以及符合限制的算术、`CASE` 和标量函数表达式。类型转换失败时报错。其中，数量表达式不能引用表列，也不能包含子查询、聚合函数、窗口函数、序列等。

## 语法变体

### PERCENT

百分比以本查询层应用 `OFFSET` 和 `FETCH` 前的实际结果行数 `M` 为基数，而不是以跳过后的剩余行数为基数。取行数按 `CEIL(M × percent / 100)` 向上取整；再从跳过 `OFFSET` 后的第一行开始取行。例如，原结果有 20 行，跳过 5 行后取 25%，取行数仍为 5。

使用 `ONLY` 时，非正百分比返回空结果。百分比为 `NULL` 时返回空结果；百分比大于或等于 100 时返回全部剩余行。为确定百分比的基数，通常需要读完整个输入结果，即使最终只返回少量行。

### WITH TIES

有 `ORDER BY` 且取行数为正时，先取指定数量的行，再返回与最后一行的**全部排序键**均相同的后续行。`OFFSET` 已跳过的行不会补回。若希望按某个业务字段保留并列行，不要再向同一层的 `ORDER BY` 添加能区分这些行的唯一键。

有 `ORDER BY` 时，行数形式用 `FLOOR(rowcount)` 向下取整，百分比形式仍使用 `CEIL`；两者都保留负值。若换算出的行数 `N` 为 0 或负数，仍可能返回被 `OFFSET` 切开的并列组：当该组首行在排序后的位置（从 1 开始）不大于「实际跳过的行数 + `N`」时，返回该组中未被跳过的行。偏移量或取行数量为 `NULL` 时仍返回空结果。

## 示例

以下示例用 `SYS.SYS_DUMMY` 生成数据，无需建表。

### 跳过指定行数并分页

```sql
-- 只跳过前两行，返回 3、4、5、6。
SELECT n
FROM (SELECT LEVEL AS n FROM SYS.SYS_DUMMY CONNECT BY LEVEL <= 6) t
ORDER BY n
OFFSET 2 ROWS;

-- 跳过前两行，取接下来的两行，返回 3、4。
SELECT n
FROM (SELECT LEVEL AS n FROM SYS.SYS_DUMMY CONNECT BY LEVEL <= 6) t
ORDER BY n
OFFSET 2 ROWS FETCH NEXT 2 ROWS ONLY;

-- 省略取行数量，默认取一行，返回 1。
SELECT n
FROM (SELECT LEVEL AS n FROM SYS.SYS_DUMMY CONNECT BY LEVEL <= 6) t
ORDER BY n
FETCH FIRST ROW ONLY;
```

### 按百分比取行

```sql
-- 按偏移前的 20 行计算：CEIL(20 × 22.5 / 100) = 5，返回 6、7、8、9、10。
SELECT n
FROM (SELECT LEVEL AS n FROM SYS.SYS_DUMMY CONNECT BY LEVEL <= 20) t
ORDER BY n
OFFSET 5 ROWS FETCH NEXT 22.5 PERCENT ROWS ONLY;

-- 不指定 ORDER BY：跳过 2 行后取 3 行，不保证返回哪些行。
SELECT n
FROM (SELECT LEVEL AS n FROM SYS.SYS_DUMMY CONNECT BY LEVEL <= 6) t
OFFSET 2 ROWS FETCH NEXT 50 PERCENT ROWS ONLY;
```

### 保留边界并列行

```sql
-- n 为 3、4 的两行排序键相同，取前三行并保留并列行，最终返回 1、2、3、4。
-- 外层 ORDER BY n 只控制展示顺序，不参与内层的并列判断。
SELECT n
FROM (
    SELECT n
    FROM (SELECT LEVEL AS n, CEIL(LEVEL / 2) AS k
          FROM SYS.SYS_DUMMY CONNECT BY LEVEL <= 6) t
    ORDER BY k
    FETCH FIRST 3 ROWS WITH TIES
) r
ORDER BY n;

-- 50% 换算为 3 行，再保留第 3 行的并列行，同样返回 1、2、3、4。
SELECT n
FROM (
    SELECT n
    FROM (SELECT LEVEL AS n, CEIL(LEVEL / 2) AS k
          FROM SYS.SYS_DUMMY CONNECT BY LEVEL <= 6) t
    ORDER BY k
    FETCH FIRST 50 PERCENT ROWS WITH TIES
) r
ORDER BY n;
```
