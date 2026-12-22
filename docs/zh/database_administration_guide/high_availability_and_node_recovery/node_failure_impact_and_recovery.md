# 节点故障影响与恢复

本文介绍双节点集群中各类故障对集群可用性的影响、系统自动恢复的过程，以及需要人工介入时的恢复步骤。

## 故障场景与集群可用性

| 故障场景 | 存活节点 | 系统自动处理 | 是否需要人工介入 |
| --- | --- | --- | --- |
| ogracd进程异常退出 | 继续服务（reform的remaster期间页面和锁访问基本阻塞，业务短时不可用） | CMS判定db资源离线，对端发起reform接管；CMS按`RESTART_TIMES`自动拉起本节点dss、db，db以join方式重新加入。 | 自动重启次数耗尽仍失败时需要 |
| dssserver进程异常 | 本节点db因I/O通路断开失败或挂起；对端继续服务 | CMS判定dss资源离线并按策略重启；对端DSS接管元数据。 | 自动重启失败时需要 |
| 节点宕机（掉电、panic） | 对端继续服务 | 心跳丢失后投票仲裁，对端IO fence故障节点并发起reform，接管其redo与未提交事务。 | 需要修复并启动故障节点 |
| 网络分区（心跳网络中断） | 仲裁胜出的一侧继续服务 | 见[故障检测、仲裁与隔离](./failure_detection_and_isolation.md)。 | 被淘汰节点需要手工启用CMS守护 |
| 单节点与共享存储断开 | 存储正常的节点继续服务 | 断开侧CMS磁盘探测超时（部署值100秒）后停止资源并退出，对端仲裁后接管。 | 需要修复存储链路并启用CMS守护 |
| 共享存储整体故障 | 集群不可用 | 各节点CMS探测超时退出。 | 存储恢复后按集群重启处理 |
| 全集群宕机 | 不可用 | - | 按“全集群重启”处理 |

> [!NOTE]说明
>
> 双节点集群没有多数派仲裁，仅一个节点存活时集群仍可提供完整读写服务，此时集群处于单节点运行状态，没有冗余，应尽快恢复故障节点。

## 集群可用性变化示意

下图以双节点集群中一个节点故障为例，展示数据库可用性随时间的变化。“部分”表示仅有存活的单节点提供读写服务。阶段3～5的耗时以[故障检测、仲裁与隔离](./failure_detection_and_isolation.md)中的参考值为准，实际受共享存储响应、负载和故障节点redo量影响；阶段6的时长取决于故障节点的修复时间。

![节点故障期间的集群可用性变化](figures/node_failure_availability.svg)

## 自动恢复过程

### CMS层

1. 判定故障节点资源`OFFLINE`并广播。
2. 必要时执行IO fence，释放DSS master锁（参见[故障检测、仲裁与隔离](./failure_detection_and_isolation.md)）。
3. 选出新的reformer（优先选择状态为`ONLINE`且已加入集群的节点）。

### DSS层

存活节点获得DSS master锁，重放元数据redo，恢复到一致状态后恢复读写。

### 数据库层（reform）

存活节点上的reformer发起reform，主要阶段如下：

| 阶段 | 说明 |
| --- | --- |
| 冻结 | 暂停与故障节点相关的缓存一致性请求，建立存活节点间的通信通道。 |
| remaster | 重新分配资源master。故障节点原先作为master的缓存页、锁资源重新分配给存活节点，各节点上报本地缓存的页和持有的锁，重建资源状态。 |
| 日志恢复 | 存活节点从故障节点最近检查点开始，并行分析并回放其redo。已在存活节点缓存中持有最新版本的页面无需回放，只有最新版本在故障节点上的页面才需要回放。 |
| 回滚 | 接管故障节点的undo/事务区，回滚其未提交事务。 |
| 检查点 | 触发增量检查点，把恢复产生的脏页落盘。 |
| 完成 | reform状态置为`DONE`，节点`WORK_STAT`恢复为`1`（已加入）。 |

数据一致性保证：

- 已提交的事务不会丢失：其redo已写入共享存储，由存活节点回放。
- 未提交的事务被回滚。

业务影响：

- 存活节点上已建立的会话不会被踢出，但reform期间业务并非持续可用：
  - 故障检测和仲裁期间，涉及故障节点所管理资源的访问可能阻塞，其余访问不受影响。
  - remaster期间，页面和锁的访问请求被阻塞，集群基本不可用，直到remaster完成。
  - remaster完成后进入redo回放和回滚阶段，不涉及待恢复页面的访问可以先继续，需要恢复的页面等待回放完成。
  - 被阻塞的会话不会报错，恢复后继续执行。日志中表现为`dcs not readable, session is hanging`。
- 与故障节点建立的连接会断开，事务丢失（未提交事务被回滚）。
- 阻塞时间主要取决于故障节点需要回放的redo量和并行度（参数`LOG_REPLAY_PROCESSES`、`_TX_ROLLBACK_PROC_NUM`）。

### 节点重新加入

故障节点重启后，以join方式重新加入：存活节点把部分资源master迁回该节点，无需重新回放redo（其崩溃前的redo已在故障reform中由存活节点回放完毕）。完成后该节点`WORK_STAT`变为`1`。

## 应用处理

oGRAC驱动在建立新连接时具备节点选择与故障切换能力，但不支持已有连接断开后的自动重连，也不支持事务重放。

- 应用应在连接串中配置多个节点地址，或使用VIP/SCAN VIP接入，参见[VIP/SCAN概述](../../characteristic_description/vip_scan_description/vip_scan_overview.md)。
- 发生连接断开时，应用需要重新建立连接，并重试失败的事务。
- 查询超时时间应大于预期的reform阻塞时间，避免把短暂阻塞当作故障。

## 恢复操作

### 1. 确认集群状态

在存活节点切换到集群用户后执行：

```bash
su -s /bin/bash - ograc
cms stat -node
cms stat
```

确认故障节点的db、dss资源`STAT`为`OFFLINE`，存活节点的db、dss为`ONLINE`且`WORK_STAT`为`1`。

查看reform进度和耗时：

```sql
SELECT * FROM SYS.DV_REFORM_STATS;
SELECT * FROM SYS.DV_REFORM_DETAIL;
```

`DV_REFORM_STATS`记录reform状态、reformer、类型、版本和各阶段统计，`DV_REFORM_DETAIL`记录remaster、日志恢复、回滚、检查点等各子阶段的起止时间和耗时（`TIME_COST_US`，微秒）。

### 2. 排除故障原因

在故障节点上先修复根因，再恢复集群：

| 故障 | 处理 |
| --- | --- |
| 网络故障 | 恢复网卡/交换机，确认两节点`cms_ip`互通（`ping`）。 |
| 存储链路故障 | 恢复链路，确认GCC盘及DSS卷在本节点可见、可读写。 |
| 节点宕机 | 重启操作系统，确认时间与对端同步。 |
| 进程异常 | 查看CMS、DSS、ogracd日志确认根因。 |

### 3. 恢复被淘汰节点的CMS

CMS因被仲裁淘汰、GCC盘探测超时或IO fence失败而退出时，会删除`cms_enable`标记，守护进程不会再拉起CMS。确认故障已排除后，在该节点以集群用户执行（默认安装路径为`/opt/ograc`）：

```bash
sh /opt/ograc/action/cms/cms_reg.sh enable
```

该命令会清理残留的dssserver进程并创建`cms_enable`标记。守护进程检测到标记后，重新注册本节点的IO fence key（`dsscmd reghl`）并启动CMS。

> [!WARNING]注意
>
> 被IO fence踢出后，本节点在共享LUN上的注册key已被移除。若不使用守护进程而是手工启动CMS（`cms server -start &`），需要先执行`dsscmd reghl -D $DSS_HOME`重新注册，否则本节点无法写共享盘。

确认CMS已恢复：

```bash
ps -ef | grep 'cms server'
cms stat -server
cms stat -node
```

### 4. 拉起dss和db资源

CMS恢复后，会根据`RESTART_TIMES`、`RESTART_INTERVAL`策略自动拉起离线资源，且db会等待dss就绪（最长600秒）。查看资源状态：

```bash
cms stat -res
```

如果资源仍为`OFFLINE`（例如自动重启次数已耗尽），按“先dss、后db”的顺序手工启动：

```bash
cms res -start dss -node <节点ID>
cms res -start db -node <节点ID>
```

> [!NOTE]说明
>
> 手工启动db前，请通过`ps ux | grep dssserver | grep -v grep`确认dssserver进程存活，参见[实例启停](../basic_management_of_database_system/instance_start_and_stop.md)。

### 5. 验证恢复结果

1. `cms stat -node`中两个节点均存在，`cms stat -res`中两个节点的db、dss均为`ONLINE`，`WORK_STAT`为`1`。
2. 查询`SYS.DV_REFORM_STATS`，确认reform状态为完成（`DONE`）。
3. 两节点分别执行业务查询，确认结果一致：

   ```bash
   ogsql / as sysdba -q -D "$OGDB_DATA" -c "select count(*) from <业务表>;"
   ```
4. 如应用连接已全部落在单个节点，按需重新均衡连接。

### 全集群重启

所有节点均宕机后：

1. 确认共享存储和网络均正常。
2. 各节点执行`cms_reg.sh enable`（或随操作系统自启动的守护进程），CMS启动并重新选出CMS server。
3. 按“先dss、后db”的顺序启动各节点资源。启动时没有处于`ONLINE`且已加入集群的节点，集群执行全量恢复：回放所有节点的redo，完成后打开数据库。

### 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| `cms res -start`报`OG-00332`、`start resource failed` | 本机CMS或ogracd未运行。先确认CMS进程，再确认`cms_enable`标记是否存在。 |
| CMS反复退出、被拉起 | 检查CMS日志。守护进程连续拉起次数有上限，超过后不再拉起，需排除根因后手工恢复。 |
| 节点反复被淘汰 | 检查心跳网络丢包、时间同步、共享存储时延。 |
| db长时间处于`OFFLINE`，dss为`ONLINE` | 查看ogracd日志中`[RC]`关键字；确认对端reform已完成。 |
| 安装或重启后LUN注册冲突 | 参见[DSS LUN注册冲突导致安装失败](../../troubleshooting/issues_during_the_installation_phase/installation_failure_due_to_dss_lun_registration_conflict.md)。 |

## 相关文档

- [高可用架构](./ha_architecture.md)
- [故障检测、仲裁与隔离](./failure_detection_and_isolation.md)
- [集群状态查询](../basic_management_of_database_system/cluster_status_query.md)
