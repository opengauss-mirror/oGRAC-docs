# 故障检测、仲裁与隔离

本文介绍oGRAC如何发现节点故障、在网络分区（脑裂）时如何决定哪一侧继续提供服务，以及如何隔离故障节点。

## 故障检测

| 检测方式 | 机制 | 判定与处理 |
| --- | --- | --- |
| 节点网络心跳 | CMS节点之间每1秒互发心跳，收到对端任意消息即清零丢失计数。 | 连续丢失超过`_CMS_NODE_FAULT_THRESHOLD`（部署值6）后判定对端失联，约7秒触发脑裂仲裁。 |
| 本节点磁盘探测 | CMS每秒读取GCC盘上的探测文件并写入磁盘心跳。 | 超过`_DETECT_DISK_TIMEOUT`（部署值100秒）探测不成功、读超时或无读写权限时，CMS先停止本节点资源并禁止被拉起，然后自行退出，避免本节点在存储不可用时继续对外服务。 |
| db资源心跳 | ogracd每个心跳周期通过本机UDS向CMS上报心跳。 | 超过资源`HB_TIMEOUT`（10秒）未收到心跳，CMS判定db资源离线，先对本节点做IO fence，再置为`OFFLINE`。 |
| dss等脚本检测资源 | CMS周期执行资源脚本的`-check`。 | 检测失败则判定资源离线。 |
| SysSentry事件（可选） | 订阅操作系统panic、reboot事件。 | 亚秒级感知节点故障，直接触发踢出，见[CMS SysSentry 故障检测](../../characteristic_description/resource_pooling/cms_syssentry_fault_detection.md)。 |

> [!NOTE]说明
>
> 磁盘心跳仅用于判断对端CMS是否在线、是否整个集群重启，不直接用于踢出节点；踢出节点只由网络心跳触发的脑裂仲裁（或SysSentry事件）决定。

## 脑裂仲裁与节点隔离

`_SPLIT_BRAIN=TRUE`（部署默认）时，节点失联后按以下流程处理。

### 仲裁流程

1. 触发：任一节点发现对端心跳丢失超阈值，发起新一轮投票；其他节点在1秒内通过GCC盘上的投票触发区发现并加入。
2. 冻结：本轮投票状态置为冻结，投票窗口为4秒。
3. 投票：窗口内每500毫秒，各节点把自己对其他节点的连通性视图（`GOOD`/`BAD`）写入GCC盘中属于自己的投票槽。**投票通过共享存储传递，不依赖节点间网络。**
4. 计票：由CMS server读取所有节点的票，只统计窗口内的有效票。仅当两个节点互相都认为对方`GOOD`时才视为连通，在连通关系中求最大的全连通子集作为存活集合。
5. 平票裁决：存活集合不唯一时（例如两节点各自只能看到自己），依次比较：
   1. 集合内节点数较多者。
   2. 集合内db资源为`ONLINE`的节点较多者。
   3. 集合内`WORK_STAT`为`RC_JOINED`（已加入集群）的节点较多者。
   4. 仍相同时，取节点号较小的集合（两节点下即节点0）。
6. 执行：CMS server对不在存活集合内的节点执行IO fence，将其资源置为`OFFLINE`并广播，释放其持有的DSS master锁，投票完成。存活节点上的ogracd收到资源状态变化后发起reform。
7. 淘汰：不在存活集合内的节点上，CMS先停止本节点资源、删除`cms_enable`标记禁止守护进程拉起，然后退出。如该节点当前是CMS server，退出前先释放主节点锁。

> [!NOTE]说明
>
> 存活侧由上述规则决定，与节点当前是CMS server还是agent无关。两节点完全对称分裂时，规则最终偏向节点号较小的一侧；若其中一侧的db已经离线或尚未加入集群，则优先保留另一侧。

### IO fence

IO fence用于保证被淘汰节点即使仍在运行，也无法再写共享盘。

- 实现：基于SCSI-3 Persistent Reservation。每个节点在DSS卷上以`节点ID+1`为key注册，CMS server通过`dsscmd kickh -i <节点ID>`抢占对方key，对端注册被移除后，其对共享LUN的写入会因reservation冲突而失败。
- 范围：覆盖DSS管理的数据盘、Redo盘和归档盘。GCC盘由CMS自退出与磁盘租约锁保护。
- 重试：每个被踢节点最多尝试3次（间隔200毫秒）。3次均失败时，执行踢出动作的CMS自身也会退出，避免在无法保证隔离的情况下继续运行。
- 说明：oGRAC不通过IPMI/BMC重启故障节点，隔离手段是IO fence加CMS/ogracd自行退出。

### 被淘汰节点上的行为

1. CMS退出后，本机ogracd与CMS的UDS连接中断。ogracd连续重连6次（每次间隔1秒）仍失败，则自行退出（日志含`ABORT INFO: cms cli conn retry failed`）。
2. 本节点对共享卷的写权限已被IO fence移除。
3. 由于`cms_enable`标记已删除，守护进程不会再次拉起CMS，节点保持离线，直到运维人员处理并执行`cms_reg.sh enable`，参见[节点故障影响与恢复](./node_failure_impact_and_recovery.md)。

> [!WARNING]注意
>
> `_SPLIT_BRAIN=FALSE`时不会做投票和IO fence，仅由CMS server把失联节点的资源标记为离线，存在双边同时写共享盘的风险。生产环境必须保持`TRUE`。

## 网络分区场景

以双节点集群为例：节点A为故障节点（网卡中断，无法与B通信），节点B为对端。业务访问、CMS心跳与ogracd互联共用同一块网卡，存储网络使用独立网卡，因此A、B仍都能访问共享存储。

### 存活侧判定

| 项目 | 说明 |
| --- | --- |
| 是否依赖共享存储仲裁 | 是。投票数据、主节点锁、DSS master锁均在共享存储上，网络分区时两节点仍通过共享存储交换投票结果。 |
| 谁继续提供服务 | 由仲裁规则决定（见上文平票裁决），与A、B原先的CMS角色无关。 |
| 另一侧 | CMS退出、ogracd退出，对共享盘的写权限被IO fence移除。 |

### 时序

下表为典型时序，时间量级基于默认部署参数估算，实际受共享存储响应、负载和reform规模影响。

| 阶段 | 发生的事 | 参考耗时 |
| --- | --- | --- |
| 1. 失联检测 | A、B互相丢失心跳，计数超过阈值，双方各自发起投票。 | 约7秒 |
| 2. 投票仲裁 | 4秒投票窗口内写票，CMS server计票得出存活集合。 | 约4～5秒 |
| 3. 主节点切换（仅当原CMS server在淘汰侧） | 淘汰侧CMS server退出并释放主节点锁，存活侧在租约（10秒）过期或锁被释放后抢到锁，继续完成IO fence与状态刷新。 | 0～10秒 |
| 4. 隔离与资源下线 | IO fence对端，对端的db、dss资源置为`OFFLINE`并广播，释放DSS master锁。 | 秒级 |
| 5. DSS恢复 | 若原DSS master在淘汰侧，存活侧取得DSS master锁（租约5秒，或被CMS强制清除）后重放元数据redo，恢复读写。 | 5秒左右 |
| 6. DB reform | 存活侧ogracd收到对端`OFFLINE`通知，发起reform：remaster、回放故障节点redo、回滚未提交事务。 | 取决于故障节点redo量 |
| 7. 业务恢复 | reform完成后，存活节点恢复完整读写。 | - |

### 两种CMS角色的差异

| 场景 | 过程 | 对存活侧的影响 |
| --- | --- | --- |
| A为CMS server，B为CMS agent，B胜出 | A不在存活集合内，A先释放主节点锁再退出；B抢到主节点锁后，对A做IO fence并刷新状态。 | 多一次主节点切换，业务中断窗口相对更长。 |
| A为CMS server，B为CMS agent，A胜出 | A作为CMS server直接对B做IO fence；B退出。 | B被淘汰，A继续服务。若业务入口在B，则连到B的业务失败。 |
| B预先为CMS server，A为CMS agent | B一直持有主节点锁，直接完成计票、IO fence和资源下线。 | 无主节点切换，中断窗口相对更短。 |

### 业务短时失败是否属于预期

属于预期。网络分区期间，存活侧业务会经历以下窗口：

1. 失联检测与仲裁期间（约十几秒）：集群成员尚未确定，涉及对端缓存页、锁的访问会等待。
2. DSS恢复及reform期间：remaster期间页面和锁的访问被阻塞，业务基本不可用；之后redo回放期间，需要恢复的页面继续等待，其余访问逐步放开。
3. 如果存活侧CMS在窗口内因错过投票轮次、连续磁盘锁操作失败等原因自行退出，守护进程会把它重新拉起，期间本节点ogracd与CMS的连接和db/dss资源状态也会短暂波动，表现为CMS重启、DSS/DB状态变化。
4. 客户端设置了较短的查询超时时，上述阻塞可能表现为查询失败。

被淘汰侧的客户端连接会直接断开。oGRAC驱动没有透明的连接故障转移和事务重放，应用需要重连并重试，参见[节点故障影响与恢复](./node_failure_impact_and_recovery.md)中“应用处理”。

### 日志与状态确认

出现如下日志或现象时，可按以下方式判断：

| 日志/现象 | 含义 |
| --- | --- |
| `OG-00332, Failed to establish uds connection to <数据目录>/uds_emerg.server` | 本机客户端（如`ogsql / as sysdba`）无法连接本机ogracd的本地UDS通道，说明本机ogracd已退出或尚未启动。常见于本节点被淘汰、ogracd被CMS停止或重启过程中，不表示存活侧异常。 |
| `Based on the vote, the node is removed from the cluster` | 该节点在本轮投票中被移出集群。 |
| `self abort, notified by CMS kick-out` | ogracd收到CMS踢出通知后自行退出。 |
| `ABORT INFO: cms cli conn retry failed` | ogracd与本机CMS的连接重试失败后退出。 |
| `start resource failed`、`send message to server failed` | 本机CMS未运行或在重启，资源操作命令无法下发。 |

排查时在两节点分别执行：

```bash
cms stat -node
cms stat -res db
cms stat -res dss
```

并核对CMS、DSS、ogracd日志中上述关键字的时间先后，即可还原“心跳丢失 → 投票 → IO fence → CMS退出 → ogracd退出 → 存活侧reform”的过程。

### 网络恢复后

被淘汰节点网络恢复后，不会自动重新加入集群。需要按[节点故障影响与恢复](./node_failure_impact_and_recovery.md)中的步骤启用CMS守护并拉起资源，节点以加入（join）方式触发reform，重新加入后业务恢复完整的多节点能力。

## 相关文档

- [高可用架构](./ha_architecture.md)
- [部署建议](./deployment_recommendations.md)
