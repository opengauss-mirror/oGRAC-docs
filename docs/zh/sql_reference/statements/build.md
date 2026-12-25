# BUILD

## 用途

`BUILD` 构建备库，或在挂载状态下修复数据库。`BUILD STANDBY DATABASE` 和 `BUILD CASCADED STANDBY DATABASE` 在 `NOMOUNT` 状态下执行。`BUILD REPAIR DATABASE` 在 `MOUNT` 状态下执行。

## 前提条件

- 执行者需要相应管理权限。
- 构建备库要求数据库处于 `NOMOUNT` 状态。
- 修复构建要求数据库处于 `MOUNT` 状态。

## 语法

```
build ::=
  BUILD STANDBY DATABASE [backup_option]...
  | BUILD CASCADED STANDBY DATABASE [backup_option]...
  | BUILD REPAIR DATABASE [backup_option]...
```

`backup_option` 见 [BACKUP](backup.md)。

## 语义

### BUILD STANDBY DATABASE

构建物理备库。

### BUILD CASCADED STANDBY DATABASE

构建级联备库。

### BUILD REPAIR DATABASE

在挂载状态下修复数据库。

## 示例

下面给出构建写法。已打开的实例上不执行这些语句：

```sql
-- BUILD STANDBY DATABASE;
-- BUILD CASCADED STANDBY DATABASE;
-- BUILD REPAIR DATABASE;
```

构建备库前，先确认主库和目标实例的状态。数据库状态切换见 [ALTER DATABASE](alter_database.md)。

## 使用限制

- `BUILD STANDBY DATABASE` 和 `BUILD CASCADED STANDBY DATABASE` 只能在 `NOMOUNT` 状态下执行。
- `BUILD REPAIR DATABASE` 只能在 `MOUNT` 状态下执行。
- 已打开的业务实例上不要执行构建语句。
