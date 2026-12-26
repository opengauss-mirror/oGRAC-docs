# 验证集群

## 1. 检查集群状态

在任一节点上切换至 `module_config.user` 指定的数据库运行用户，查询集群状态。以下以运行用户 `ograc` 为例。

```bash
su -s /bin/bash ograc
cms stat -res db
```

集群状态示例如下。

![查询集群状态示意图](image-集群状态.png)

查看 `STAT` 列。两个节点的状态均为 `ONLINE` 时，表示集群节点状态正常。

`PRE_STAT` 表示上一次状态，`TARGET_STAT` 表示目标状态。排查故障时，可对照这两列分析节点状态变化。

## 2. 验证跨节点读写

确认两个节点的 `STAT` 均为 `ONLINE` 后，在另一节点上按第 1 节的说明切换至数据库运行用户。然后，在两个节点上分别执行以下命令连接数据库。

```bash
ogsql / as sysdba -q
```

在节点 0 上逐条执行以下 SQL 语句，创建测试表并写入数据。若表 `ograc_cluster_check` 已存在，请在两个节点的验证和清理步骤中统一使用其他未占用的表名。若建表失败，请停止验证。

```sql
CREATE TABLE ograc_cluster_check(id INT);
INSERT INTO ograc_cluster_check VALUES(1);
COMMIT;
```

在节点 1 查询测试表。

```sql
SELECT * FROM ograc_cluster_check;
```

查询结果为 `1`，表示节点 1 可以读取节点 0 已提交的数据。验证完成后，删除本次验证创建的测试表。

```sql
DROP TABLE ograc_cluster_check;
```

两个节点的状态均为 `ONLINE` 且跨节点读写验证通过后，集群安装完成。如需在隔离的测试集群中验证多写功能，参见[验证两节点多写功能（可选）](./ograc_two_nodes_multiwrite_testdemo.md)。
