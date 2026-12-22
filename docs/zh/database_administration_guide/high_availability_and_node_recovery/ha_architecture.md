# 高可用架构

oGRAC资源池化集群基于共享存储实现多节点多写。集群的高可用由三个组件协同完成：

- CMS（Cluster Management Service）：负责节点成员管理、脑裂仲裁、节点隔离和资源（db、dss、vip等）的状态监控与拉起。
- DSS（Distributed Storage Service）：负责共享存储卷组的元数据管理和块访问，节点故障后由存活节点接管并恢复元数据。
- ogracd（DB实例）：负责多节点并发读写、缓存一致性、集群重配置（reform）和故障节点的事务恢复。

> [!NOTE]说明
>
> 当前部署脚本支持两节点集群（`deploy_mode=dss`，共享LUN）。本章以两节点集群为例说明，机制本身与节点数量无关。

## 整体架构

![oGRAC高可用整体架构](figures/ha_architecture.svg)

## 组件职责

### CMS

每个节点运行一个`cms server`进程，节点之间通过网络心跳互相探测，并通过共享存储上的GCC盘保存集群状态。

| 能力 | 说明 |
| --- | --- |
| 主节点（CMS server）选举 | 各节点竞争GCC盘上的磁盘租约锁，抢到锁的节点为CMS server（`cms stat -node`中`ROLE`为`server`），其余节点为agent。持锁节点异常后，租约过期，存活节点重新竞争。 |
| 节点成员管理 | 通过网络心跳和磁盘探测判断节点是否存活，维护各节点资源的`ONLINE`/`OFFLINE`状态，并通知db等资源。 |
| 脑裂仲裁 | 节点间失去心跳时，各节点把自己看到的连通情况写入GCC盘投票区，由CMS server统计，决定哪些节点留在集群中。 |
| 节点隔离（IO fence） | 对被踢出集群的节点，通过SCSI-3 Persistent Reservation移除其对共享LUN的写权限，防止其继续写盘破坏数据。 |
| 资源管理 | 通过资源脚本对db、dss、vip等资源执行启动、停止、检查，资源异常时按策略自动重启。 |
| reformer选举 | 为db、dss资源选出集群重配置的发起节点（reformer），由CMS server负责。 |

CMS server与agent的区别仅在于是否持有主节点锁：server负责统计投票、执行IO fence和刷新集群状态；agent执行本节点的心跳与资源管理。CMS server角色可随故障自动漂移，不等同于“一定是存活的一方”，详见[故障检测、仲裁与隔离](./failure_detection_and_isolation.md)。

### DSS

- DSS master由CMS提供的磁盘租约锁选举产生（租约时间5秒），持锁节点负责共享存储元数据的修改。
- 原master故障后，存活节点在租约过期（或被CMS强制清除锁）后获得锁，成为新master，并重放元数据redo完成恢复，然后恢复读写。
- DSS自身没有独立的成员管理，节点成员视图来自CMS。

### ogracd

- 多个节点同时读写同一份数据，通过DRC/DCS维护缓存和锁的一致性，每个资源有一个master节点管理其访问权限。
- 节点成员发生变化（加入、离开、故障）时，由reformer发起reform（集群重配置），对资源master重新分配（remaster），并对故障节点的redo做恢复、对未提交事务回滚。详见[节点故障影响与恢复](./node_failure_impact_and_recovery.md)。

## 共享盘

| 盘 | 用途 |
| --- | --- |
| GCC盘（`gcc_home`） | CMS的仲裁盘，保存集群节点/资源配置、集群状态、投票数据、CMS server主节点锁、DSS master锁以及磁盘探测数据。 |
| 数据盘、Redo盘、归档盘（DSS卷组） | 数据文件、各节点的在线日志和归档日志。各节点的redo都存放在共享存储上，这是存活节点能够接管故障节点日志恢复的前提。 |

两个节点必须访问同一块GCC盘，否则无法形成同一个集群。

## 关键参数

CMS相关参数位于`cms.ini`，下表默认值以部署脚本生成的值为准。代码内置默认值与部署值不同的，在备注中说明。

| 参数 | 部署值 | 说明 |
| --- | --- | --- |
| `GCC_HOME` | GCC盘设备路径 | 仲裁盘/集群配置所在位置。 |
| `GCC_TYPE` | `LUN`（DSS部署） | GCC盘存储类型，决定磁盘锁的实现方式。 |
| `_SPLIT_BRAIN` | `TRUE` | 是否启用投票仲裁和IO fence。代码内置默认为`FALSE`，此时节点失联后只由CMS server标记对端资源离线，不做投票和IO fence，生产环境不得关闭。 |
| `_CMS_NODE_FAULT_THRESHOLD` | `6` | 连续丢失心跳次数阈值，心跳周期固定1秒。代码内置默认为`5`。 |
| `_DETECT_DISK_TIMEOUT` | `100`（秒） | 磁盘探测超时。本节点磁盘探测超过该时间未成功，CMS会自行退出。代码内置默认为`3600`。 |
| `_STOP_RERUN_CMS_SCRIPT` | CMS守护控制脚本（`cms_reg.sh disable`的实际执行体） | CMS因被淘汰或磁盘异常退出前调用该脚本，禁止守护进程再次拉起CMS。 |
| `XALARM_NODE_MAP` | 空 | 配置后可接入SysSentry故障事件，快速感知panic/reboot，参见[CMS SysSentry 故障检测](../../characteristic_description/resource_pooling/cms_syssentry_fault_detection.md)。 |

资源（db、dss）的默认检测与重启属性：

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `HB_TIMEOUT` | 10000（毫秒） | db资源与CMS之间的心跳超时，超时则判定资源离线。 |
| `CHECK_INTERVAL` / `CHECK_TIMEOUT` | 1000 / 1000（毫秒） | 脚本检测类资源（如dss）的检测周期和超时。 |
| `START_TIMEOUT` / `STOP_TIMEOUT` | 5000 / 5000（毫秒） | 资源启动、停止脚本超时。 |
| `RESTART_TIMES` | 3 | 资源异常离线后CMS自动重启的最大次数。 |
| `RESTART_INTERVAL` | 45000（毫秒） | 两次自动重启之间的最小间隔。 |

## 进程守护

`ograc_daemon.sh`守护进程负责在CMS异常退出后重新拉起CMS（连续拉起次数有上限）。守护进程只在`cms_enable`标记文件存在时才会拉起CMS。以下情况CMS会先删除该标记再退出，避免被淘汰的节点重新加入集群：

- 节点被脑裂仲裁淘汰。
- 本节点GCC盘探测超时。
- IO fence连续失败。

标记删除后，需要运维人员排查并解决故障，再执行`cms_reg.sh enable`恢复，参见[节点故障影响与恢复](./node_failure_impact_and_recovery.md)。

## 相关文档

- [集群状态查询](../basic_management_of_database_system/cluster_status_query.md)
- [实例启停](../basic_management_of_database_system/instance_start_and_stop.md)
- [CMS 磁盘使用率监控与自动只读保护](../basic_management_of_database_system/disk_usage_readonly_protection.md)
