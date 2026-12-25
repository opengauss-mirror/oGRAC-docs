# COMMENT

## 用途

使用 `COMMENT` 为表、视图或列添加注释。注释保存在数据字典中，不影响对象定义和查询结果。把注释设为空串可以清除已有注释。

语句内部的 `--` 和 `/* */` 注释见 [注释](../basic_elements/comments.md)。

## 前提条件

- 为自己的对象添加注释，不需要额外权限。
- 为其他用户的表或视图添加注释，需要 `COMMENT ANY TABLE` 或同等权限。
- 目标表、视图或列必须已经存在。

## 语法

```
comment ::=
  COMMENT ON { TABLE [schema.]table_or_view
             | COLUMN [schema.]table.column }
  IS 'comment'
```

## 语义

### TABLE

使用 `COMMENT ON TABLE` 为表或视图添加注释。省略模式名时，使用当前用户模式。

表注释和视图注释可通过 `MY_TAB_COMMENTS` 查询。管理员还可通过 `ADM_TAB_COMMENTS` 查询。

### COLUMN

使用 `COMMENT ON COLUMN` 为表或视图的列添加注释。列必须属于指定的表或视图。

列注释可通过 `MY_COL_COMMENTS` 查询。管理员还可通过 `ADM_COL_COMMENTS` 查询。

建表时也可以在列定义中写 `COMMENT`。见 [CREATE TABLE](create_table.md)。

### IS 'comment'

指定注释文本。注释文本使用字符字面量，最大长度为 4000 字节。再次执行 `COMMENT ON` 会覆盖原注释。`IS ''` 清除已有注释。

### 限制

数据库重启或回滚期间不能执行该语句。

## 示例

### 为表和列添加注释

下面的语句为表和列写入注释，并查询结果：

```sql
CREATE TABLE cmt_demo (id INT, name VARCHAR2(20));
COMMENT ON TABLE cmt_demo IS 'demo';
COMMENT ON COLUMN cmt_demo.name IS 'name';
SELECT comments FROM my_tab_comments WHERE table_name = 'CMT_DEMO';
SELECT comments FROM my_col_comments WHERE table_name = 'CMT_DEMO' AND column_name = 'NAME';
DROP TABLE cmt_demo;
```

### 清除表注释

```sql
CREATE TABLE cmt_clr (id INT);
COMMENT ON TABLE cmt_clr IS 'temp';
COMMENT ON TABLE cmt_clr IS '';
DROP TABLE cmt_clr;
```

## 使用限制

- 目标表、视图或列必须已经存在。
- 再次执行 `COMMENT ON` 会覆盖原注释。
- `IS ''` 清除已有注释。

### 为视图和视图列添加注释

```sql
CREATE TABLE cmt_v (id INT, name VARCHAR2(20));
CREATE VIEW cmt_v_view AS SELECT id, name FROM cmt_v;
COMMENT ON TABLE cmt_v_view IS 'view comment';
COMMENT ON COLUMN cmt_v_view.name IS 'view column';
SELECT comments FROM my_tab_comments WHERE table_name = 'CMT_V_VIEW';
DROP VIEW cmt_v_view;
DROP TABLE cmt_v;
```

### 为列添加注释后查询

```sql
CREATE TABLE cmt_q (id INT, name VARCHAR2(20));
COMMENT ON COLUMN cmt_q.name IS 'employee name';
SELECT comments FROM my_col_comments WHERE table_name = 'CMT_Q' AND column_name = 'NAME';
DROP TABLE cmt_q;
```

注释保存在数据字典中，不参与查询计算。再次写入注释会覆盖原注释。

### 再次写入会覆盖原注释

```sql
CREATE TABLE cmt_ov4 (id INT, name VARCHAR2(20));
COMMENT ON TABLE cmt_ov4 IS 'first';
COMMENT ON TABLE cmt_ov4 IS 'second';
SELECT comments FROM my_tab_comments WHERE table_name = 'CMT_OV4';
COMMENT ON COLUMN cmt_ov4.name IS 'employee name';
SELECT comments FROM my_col_comments WHERE table_name = 'CMT_OV4' AND column_name = 'NAME';
DROP TABLE cmt_ov4;
```

表注释和列注释分别保存。覆盖表注释不会清除列注释。

### 注释不影响查询结果

`COMMENT ON` 把注释写入数据字典。注释不参与查询计算。再次写入会覆盖原注释。

### 清除列注释

```sql
CREATE TABLE cmt_n7 (id INT, name VARCHAR2(20));
COMMENT ON COLUMN cmt_n7.name IS 'name';
COMMENT ON COLUMN cmt_n7.name IS '';
DROP TABLE cmt_n7;
```

### 为表添加注释后查询

```sql
CREATE TABLE cmt_ok8 (id INT);
COMMENT ON TABLE cmt_ok8 IS 'demo';
SELECT comments FROM my_tab_comments WHERE table_name = 'CMT_OK8';
DROP TABLE cmt_ok8;
```
