# VALIDATE

## 用途

`VALIDATE DATAFILE` 检查指定数据文件中的指定页面。检查通过时语句成功返回。页面损坏、文件编号无效或页面编号越界时，语句失败。

## 前提条件

- 执行者需要相应管理权限。
- 数据库处于打开状态。
- 数据文件编号和页面编号必须落在数据库允许的范围内。

## 语法

```
VALIDATE DATAFILE file_id PAGE page_id
```

## 语义

### file_id

数据文件编号。编号与 `DV_DATA_FILES.ID` 一致。可以先查询该视图，确认目标文件处于 `ONLINE` 状态。

```sql
SELECT ID, FILE_NAME, STATUS FROM DV_DATA_FILES WHERE ROWNUM <= 5;
```

### page_id

页面编号。取值从 1 开始。`0` 不是合法页面编号。

### 检查结果

页面可读且校验通过时，语句成功。文件编号不存在、页面编号越界或页面损坏时，语句失败。该语句只检查页面，不修改数据文件。

## 示例

### 检查系统数据文件页面

下面的语句检查数据文件 `0` 和 `1` 的第 1 页：

```sql
VALIDATE DATAFILE 0 PAGE 1;
VALIDATE DATAFILE 1 PAGE 1;
```

### 先查看数据文件再检查页面

```sql
SELECT ID, FILE_NAME, STATUS FROM DV_DATA_FILES WHERE ID = 0;
VALIDATE DATAFILE 0 PAGE 1;
```

## 使用限制

- 页面编号从 1 开始。
- 数据文件编号必须是数据库中已有的文件编号。
- 该语句只检查指定页面，不修复页面。
- 已打开的业务实例上可以执行该检查语句。
