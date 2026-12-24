# oGRAC 双集群搭建指南

## 文档说明

本文指导用户在四台物理机上搭建一套主集群、备集群各含两个节点的 oGRAC 物理双集群：主集群 P0、P1 对外提供读写，备集群 S0、S1 作为物理备库接收并回放 redo。

适合读者：

- 负责 oGRAC 部署、实施的数据库工程师；
- 已具备 Linux、共享存储、CMS/GCC 和 oGRAC 基础操作经验的运维人员。

搭建目标：

- P0、P1 正常运行，角色为 `PRIMARY / OPEN / READ WRITE`；
- S0、S1 作为 `PHYSICAL_STANDBY / OPEN / READ ONLY`；
- 通过 S0 完成首次全量 BUILD；
- 最终形成 `P0 → S0`、`P1 → S1` 的两路节点一一对应的 redo 复制；
- 主库持续写入时，两路日志均能传输到对应的备节点，备库回放进度持续推进。

阅读约定：

- `P0`、`P1` 表示主集群两个节点，`S0`、`S1` 表示备集群两个节点；
- `<P0_IP>`、`<P1_IP>`、`<S0_IP>`、`<S1_IP>` 为 IP 占位符，执行前按现场替换；
- 数据目录按 `config_params_lun.json` 的 `data_root` 拼接为 `{data_root}/local/ograc/tmp/data`；
- 命令默认以数据库操作系统用户执行，路径按现场实际安装目录调整；
- `19600`、`19700` 是示例复制端口，可按现场规划调整。

前置条件：

四台物理机已完成 oGRAC 安装和基础集群配置，且分别达到以下状态（安装步骤可参考[《oGRAC 两节点部署指南》](../../installation_guide/two_nodes_guide/ograc_two_node_installation.md)）：

- **P0**：主集群 node0 部署完成；DSS、CMS、GCC 正常；实例为 `PRIMARY / OPEN / READ WRITE`；数据库为 `ARCHIVELOG`。主集群可正常读写，不需要提前建立到备集群的复制关系。
- **P1**：主集群 node1 部署完成；DSS、CMS、GCC 正常；实例为 `PRIMARY / OPEN / READ WRITE`；数据库为 `ARCHIVELOG`。与 P0 组成正常主集群。
- **S0**：备集群软件安装和基础配置完成（DSS、CMS、GCC、节点注册、共享存储可见）；数据库软件和配置准备完成，数据库进程保持停止。确认 BUILD 入口 node0 为 `INSTANCE_ID=0`；本文第 4 节再启动到 `NOMOUNT`。
- **S1**：备集群软件安装和基础配置完成，数据库进程保持停止。首次 BUILD 期间保持 `ogracd` 停止；BUILD 成功后再按第 6 节启动。

其他前置条件：

- 未启用 RAFT（默认未启用）；本文的双集群 BUILD、Switchover、Failover 不支持 RAFT 模式。
- 安装前核对[刷盘模式与适用范围](dual_cluster_operations_guide.md#刷盘模式与适用范围)。如需主备切换或页级并行回放（PP），请选择串行刷盘；
- 主备各节点须采用相同的刷盘模式。采用并行刷盘时，安装前须确认各节点的 CPU Group 数量一致，以保证日志分组布局一致。建议主备节点采用相同的硬件配置和 NUMA 拓扑；
- 并行刷盘双集群不支持 DBStor 和 RBP 运行时分析（`RBP_RT_ANALYSIS`）；
- 每个集群有独立的 `vg1`（数据）、`vg2`（redo）、`vg3`（归档）和 `gcc_home`；
- 主备集群使用不同的底层 LUN，避免 DSS/SCSI-PR 冲突；
- 主备网络可达，复制端口已在防火墙/安全组放通；
- 所有实例已设置 `ENABLE_DUAL_CLUSTER=TRUE`；
- 已确认备集群目标存储可被覆盖，首次 BUILD 会恢复备集群数据。

注意：首次 BUILD 会覆盖备集群目标数据；首次 BUILD 期间 S1 的 `ogracd` 必须保持停止。建议先在测试环境验证，再在生产执行。

搭建完成后的日常巡检、Switchover、Failover 等操作，见 [双集群操作说明文档](dual_cluster_operations_guide.md)；`dual_ctl` 命令用法见 [dual_ctl使用说明](../../tool_and_commandreference/server_tool/dual_ctl_instructions.md)。

| 集群 | 节点 | IP | 复制监听地址 |
| --- | --- | --- | --- |
| 主集群 | P0（node0） | `<P0_IP>` | `<P0_IP>:19600` |
| 主集群 | P1（node1） | `<P1_IP>` | `<P1_IP>:19600` |
| 备集群 | S0（node0，BUILD 目标） | `<S0_IP>` | `<S0_IP>:19700` |
| 备集群 | S1（node1） | `<S1_IP>` | `<S1_IP>:19700` |

表中 `<P0_IP>`、`<P1_IP>`、`<S0_IP>`、`<S1_IP>` 为 IP 占位符，按现场实际地址替换。


### 术语约定

| 术语 | 本文含义 |
|---|---|
| redo | 数据库产生的重做日志，用于备库恢复数据 |
| BUILD | 将主集群数据全量构建到备集群的操作，会覆盖备端目标数据 |
| reform master | 当前负责集群协调的节点，不固定为 node0；配置 BUILD 源地址前应确认当前节点 |
| RFS | 日志接收流；视图中的 `NODE_ID` 表示主端日志源节点 |
| MRP | 日志回放状态；集群回放进度应在当前 reform master 上检查 |
| RPO | 可接受的数据丢失范围；RPO=0 表示目标为零数据丢失 |
| ACK | 接收端返回的确认消息 |

### 端口选择说明

`REPL_PORT` 是**本机复制监听端口**，`REPL_ADDR` 是**本机复制监听地址**。本文示例中：

- 主集群 P0、P1 使用 `19600`；
- 备集群 S0、S1 使用 `19700`。

端口选择原则：

- 使用 `1024–65535` 范围内未被占用的 TCP 端口；
- 同一集群的两个节点可以使用相同的 `REPL_PORT`，因为节点 IP 不同；本文 P0/P1 都用 `19600`，S0/S1 都用 `19700`；
- 主备集群可以使用相同端口；示例分别使用 `19600` 和 `19700`，区分排障，不是强制要求；
- 并行刷盘时，复制通道使用 TCP 或 TLS，共用同一复制监听端口。通道数由主节点的 `PARA_LOG_DUAL_CLUSTER_CHANNELS` 控制；
- `ARCHIVE_DEST_n` 的 `service=host:port` 中，`host:port` 填写**目标备节点**的 `REPL_ADDR:REPL_PORT`；
- `PRIMARY_REPL_ADDR` 是主集群当前 reform master 的 `REPL_ADDR:REPL_PORT`；
- `REPL_TRUST_HOST` 填写对端复制源 IP 地址；
- 修改 `REPL_PORT` 前先确认端口空闲，例如 `ss -lntp | grep 19600`；修改后需要重启实例，并同步更新所有对端的 `ARCHIVE_DEST_n` 或 `PRIMARY_REPL_ADDR`；
- 主备之间的防火墙/安全组需要放通对应 TCP 端口；
- 同一台物理机运行多套实例时，必须为每套实例分配不同端口，并避免 `_SHM_KEY` 冲突。



### 1. 准备四个节点和存储
+ 主集群 P0、P1 完成部署，两个数据库实例都正常运行。备集群 S0、S1 完成安装和集群基础配置，准备接收首次全量 BUILD。
+ 每个集群准备各自的 `vg1`（数据）、`vg2`（redo）、`vg3`（归档）和 `gcc_home`（CMS/GCC）。同一集群的两个节点按部署配置访问该集群的共享存储。主备两套集群使用不同的底层 LUN，避免 DSS/SCSI-PR 冲突和数据覆盖。
+ 首次全量 BUILD 会恢复备集群的控制文件和数据。操作前确认目标是 S0，且备集群数据盘专用于此次搭建。
+ 每台物理机使用本机实际的 `ograc_home` 和 `data_root`。独立主机可以使用相同的路径字符串、复制端口号和 `_SHM_KEY`。同一主机运行多套实例时，要区分目录，并避免监听端点和共享内存键冲突。

采用并行刷盘时，按下表逐节点核对。已启动的实例可按[操作前检查](dual_cluster_operations_guide.md#31-每个节点执行)查询运行值。尚未启动的备节点先检查配置文件，启动后再核对运行值。

| 检查项 | 要求 |
|---|---|
| CPU Group 数量 | 核对各节点启动日志中的 `hw_topo` 记录。若记录包含 `cluster`，取其值；否则取 `numa` 的值。四个节点的分组数须一致。 |
| `ENABLE_PARA_LOG_FLUSH` | 主备各节点均为 `TRUE`，安装时指定。 |
| `ENABLE_DUAL_CLUSTER` | 主备各节点均为 `TRUE`，主节点按第 2 节配置，备节点按第 4 节配置。 |
| `_RCY_PAGE_PARALLEL` | 保持为 `0`，并行刷盘双集群不支持页级并行回放。 |

### 2. 配置 P0、P1 的复制监听

参数生效规则见[《双集群操作说明》第 3.4 节](dual_cluster_operations_guide.md#34-参数生效的判断)。`ENABLE_DUAL_CLUSTER`、`PRIMARY_REPL_ADDR`、`RCY_NODE_READ_BUF_SIZE`、`DTC_RCY_PARAL_BUF_LIST_SIZE` 均需重启对应数据库实例生效。普通参数设置修改 `REPL_ADDR`、`REPL_PORT` 也需重启；下文的 `REPLICATION ON` 是专门在线更新监听的操作。直接编辑 `ogracd.ini` 不会更新运行值，即使参数本身支持在线修改，也应在下一次启动后核验，或改用受支持的在线 SQL。

下列两种监听配置方法任选其一。先在 P0、P1 的 `cfg/ogracd.ini` 中设置 `ENABLE_DUAL_CLUSTER = TRUE`。

新建并行刷盘集群首次启用双集群时，如未显式指定保护模式，默认采用最大保护。按本文的 `QUORUM_ANY=0` 配置，**首次重启前**须为每个主节点配置并启用至少一个适用于主库角色的 `SYNC` 目的端。若使用第 3 节的临时路由，确认 `DEST_2` 可用于本次部署后，在 P0、P1 的配置文件中分别设置：

```properties
ARCHIVE_DEST_2 = service=<S0_IP>:19700
ARCHIVE_DEST_STATE_2 = ENABLE
```

采用方法一时，完成监听配置后重启实例。采用方法二时，先重启实例，再执行监听配置 SQL。重启后查询 `SYS.DV_PARAMETERS`，确认 `ENABLE_DUAL_CLUSTER` 的 `RUNTIME_VALUE` 为 `TRUE`。核对主集群当前的 reform master，后续将 S0 的 `PRIMARY_REPL_ADDR` 设置为该节点的复制监听地址。

#### 方法一：修改配置文件
在 P0、P1 的 `ogracd.ini` 中分别设置各自的监听 IP。完成本节所有文件参数修改后，按部署流程重启对应数据库实例，再核对运行值和监听端口。若前面已为 `ENABLE_DUAL_CLUSTER` 重启过，但随后又修改了文件，仍需重新启动以加载后续修改。

P0（`<P0_IP>`）：

```properties
ENABLE_DUAL_CLUSTER = TRUE
REPL_ADDR = <P0_IP>
REPL_PORT = 19600
REPL_TRUST_HOST = <S0_IP>,<S1_IP>
RCY_NODE_READ_BUF_SIZE = 10
REPL_WAIT_TIMEOUT = 15
```

P1（`<P1_IP>`）：

```properties
ENABLE_DUAL_CLUSTER = TRUE
REPL_ADDR = <P1_IP>
REPL_PORT = 19600
REPL_TRUST_HOST = <S0_IP>,<S1_IP>
RCY_NODE_READ_BUF_SIZE = 10
REPL_WAIT_TIMEOUT = 15
```

`RCY_NODE_READ_BUF_SIZE`、`REPL_WAIT_TIMEOUT` 为可选调优参数，默认值分别为 4、10。示例值 10、15 可按负载调整；`RCY_NODE_READ_BUF_SIZE` 重启生效；`REPL_WAIT_TIMEOUT` 在线通过 SQL 修改可立即生效，直接编辑配置文件仍需加载才能改变运行值。

#### 方法二：动态执行 SQL
P0（`<P0_IP>`）：

```sql
ALTER SYSTEM SET REPL_TRUST_HOST='<S0_IP>,<S1_IP>';
ALTER SYSTEM SET REPLICATION ON '<P0_IP>:19600';
```

P1（`<P1_IP>`）：

```sql
ALTER SYSTEM SET REPL_TRUST_HOST='<S0_IP>,<S1_IP>';
ALTER SYSTEM SET REPLICATION ON '<P1_IP>:19600';
```

`REPLICATION ON` 成功后会直接更新复制监听，不需要为这次修改额外重启。信任列表填写复制连接使用的实际对端地址。如果使用专用网卡，按实际复制地址调整。

`RCY_NODE_READ_BUF_SIZE`、`DTC_RCY_PARAL_BUF_LIST_SIZE` 和 `REPL_WAIT_TIMEOUT` 为可选调优参数，示例值不适用于所有负载，应按实际资源与性能测试结果设置。

复制属性（`SYNC/ASYNC`、`AFFIRM/NOAFFIRM`）与数据库保护模式共同决定提交等待行为，备端回放进度需另行检查。提交等待、故障降级和配置组合的解释见 [《双集群操作说明》第 5 节](dual_cluster_operations_guide.md#5-复制模式配置)。

### 3. 在两个主节点准备临时路由

以下示例采用 `QUORUM_ANY=0`。目的端仅配置 `service=host:port` 时，默认属性为 `SYNC + NOAFFIRM`，接收端在持久化后返回确认。新建环境应按保护目标显式配置复制属性，并逐主节点核对保护模式；调整路由、配置反向复制或重建旧主时，保留原目的端的完整属性（如 `SYNC AFFIRM`）。
在本文每个主节点仅一个活动目的端的拓扑下，保护模式、连接状态及其他条件相同时，`SYNC AFFIRM` 与 `SYNC NOAFFIRM` 在需要同步等待时都等待唯一备端的持久化确认，生产环境建议显式配置 `SYNC AFFIRM`。

先在 P0、P1 分别查询并记录当前保护模式：

```sql
SELECT PROTECTION_MODE FROM SYS.DV_DATABASE;
```

若返回 `MAXIMUM_PROTECTION`，且下列 `DEFER` 操作会停用最后一个同步目的端，须先按[保护模式变更步骤](dual_cluster_operations_guide.md#54-修改保护模式)临时降为 `MAXIMIZE PERFORMANCE`，记录保护降级。两路复制恢复并通过第 8 节验证后，再恢复原保护模式。

BUILD 期间 S1 尚未启动，P0 和 P1 先将 redo 日志发送到 S0。确认 `DEST_2` 和 `DEST_3` 专用于本次部署后，在 P0、P1 上分别执行以下操作。修改已有目的端地址时，保留原有复制属性。

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_2='service=<S0_IP>:19700';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3='DEFER';
```

`DEFER` 保留地址并暂停发送，`ENABLE` 启用该目的端的日志传输。首次 BUILD 期间 `DEST_3` 保持 `DEFER`，完成后按第 6.1 节配置候选路由。

分别在两个主节点核对运行值，并确认实际端口在监听：

```sql
SELECT NAME, VALUE, RUNTIME_VALUE
FROM SYS.DV_PARAMETERS
WHERE NAME IN ('REPL_ADDR', 'REPL_PORT', 'REPL_TRUST_HOST',
               'ARCHIVE_DEST_2', 'ARCHIVE_DEST_STATE_2', 'ARCHIVE_DEST_STATE_3');
```

### 4. 配置备集群并以 NOMOUNT 启动 S0

已有数据库文件的目标，先按[重新 BUILD 前清理](dual_cluster_operations_guide.md#75-重新-build-前清理)清理，再执行本节。BUILD 成功后再次重建，以及失败或中断后重新构建，均按放弃原 BUILD、重新全量构建处理。
在备端数据库进程启动前，分别修改本机的 `ogracd.ini`。

S0（`<S0_IP>`）：

```properties
ENABLE_DUAL_CLUSTER = TRUE
REPL_ADDR = <S0_IP>
REPL_PORT = 19700
REPL_TRUST_HOST = <P0_IP>,<P1_IP>
PRIMARY_REPL_ADDR = <P0_IP>:19600
RCY_NODE_READ_BUF_SIZE = 10
DTC_RCY_PARAL_BUF_LIST_SIZE = 256
REPL_WAIT_TIMEOUT = 15
```

上例假定 P0 是主集群当前 reform master。如果当前 master 是 P1，把 `PRIMARY_REPL_ADDR` 改为 `<P1_IP>:19600`。该参数随实例启动加载。

S0、S1 的文件参数均须在各自数据库进程停止时配置；下次启动时加载。若 S0 已处于 `NOMOUNT`，不能仅修改文件后继续 BUILD，应先停库、修正配置，再重新启动到 `NOMOUNT` 并核对运行值。S1 保持停库，直到第 6 节启动后核验其配置。

S1（`<S1_IP>`）：

```properties
ENABLE_DUAL_CLUSTER = TRUE
REPL_ADDR = <S1_IP>
REPL_PORT = 19700
REPL_TRUST_HOST = <P0_IP>,<P1_IP>
RCY_NODE_READ_BUF_SIZE = 10
DTC_RCY_PARAL_BUF_LIST_SIZE = 256
REPL_WAIT_TIMEOUT = 15
```

按现有部署方式启动 S0、S1 的 DSS 和 CMS。首次 BUILD 期间保持 **S1 的 `ogracd` 停止**。在 S0 确认没有其他数据库进程占用目标数据目录，首次安装时以数据库用户执行：

```bash
ogracd nomount -D {data_root}/local/ograc/tmp/data &
```

上例使用 S0 的数据目录。连接 S0 后查询 `SYS.DV_INSTANCE`，确认实际 `INSTANCE_ID=0`、`STATUS=NOMOUNT`。集群全量 BUILD 的入口只允许实例 ID 为 0 的备节点。

### 5. 在 S0 执行 BUILD，基线完成后启用两路 redo
在 S0 的 `ogsql` 会话执行：

```sql
BUILD STANDBY DATABASE PARALLELISM 4;
```

示例使用并行度 `4`，与 `dual_ctl build` 的默认值一致。可在 `1–16` 范围内按 CPU、磁盘 IO、网络带宽和主库业务负载调整；增大并行度可能增加资源竞争，需通过测试确认效果。

手工 SQL 也可以省略并行度，此时服务端默认并行度为 **1**；这与 `dual_ctl build` 默认并行度 **4** 不同：

```sql
BUILD STANDBY DATABASE;
```

配套更新服务端、`ogsql` 和客户端库后，基线控制字段写入时会立即回显：

```text
[BUILD] build baseline ctrl fields saved. BUILD is still running.
```

看到**本次 BUILD** 的 `build baseline ctrl fields` 后，在 **P0 和 P1 各执行一次**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';
```

此时两个主节点都将 redo 发往 S0，`DEST_3` 保持 `DEFER`。看到本次基线标记后及时启用传输，让 S0 接收恢复所需的日志。保持 BUILD 会话运行，待 BUILD SQL 成功返回、S0 正常只读打开后再启动 S1。

如果未能在 BUILD 运行期间启用传输，先核对 BUILD 结果。只有确认 S0 已正常只读打开，才能继续启用后续复制；同时检查 RFS、复制延迟和是否存在日志缺口。若 BUILD 未成功，不要直接启动 S1，应先检查 BUILD 输出和运行日志。

### 6. 启动 S1，将两个主节点分别连接到对应备节点
S0 的 BUILD 成功后，在备集群通过现有部署方式启动 S1 数据库。例如，已由 CMS 注册为 `db` 资源时可在备集群执行：

```bash
cms res -start db -node 1
```

确认 S1 已作为物理备库只读打开，`<S1_IP>:19700` 在监听且 P1 可达。随后仅在主集群 P1（`<P1_IP>`）执行：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_2='service=<S1_IP>:19700';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';
```

P0 继续发往 `<S0_IP>:19700`。如果 S1 无法打开或监听不可用，保持两路发往 S0，待 S1 可用后再切换。此时两个主节点都向同一个备节点发送日志。


#### 6.1 候选路由配置（BUILD 完成后）

满足以下条件后配置 `ALTERNATE`：

- BUILD SQL 已成功返回；
- S0 已作为物理备库 `OPEN READ ONLY`；
- S1 已作为物理备库 `OPEN READ ONLY`，且 `<S1_IP>:19700` 在监听；
- P0 → S0、P1 → S1 两个主节点的 `DEST_2` 已完成切换并正常复制。

如果 BUILD 前已经设置过 `ALTERNATE`，先改回 `DEFER` 再执行 BUILD；BUILD 成功后再按下面配置。

P0：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_3='service=<S1_IP>:19700';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3='ALTERNATE';
```

P1：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_3='service=<S0_IP>:19700';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3='ALTERNATE';
```

配置后确认 `DEST_3` 为 `ALTERNATE`，每个源保持一个活动接收者。自动接管与重平衡条件见[操作说明第 6.3 节](dual_cluster_operations_guide.md#63-备用目的端-dest_3)。

### 7. 验证复制状态

字段含义和状态判读见[双集群相关视图](dual_cluster_operations_guide.md#43-双集群相关视图)。

在 P0 和 P1 分别检查发送目标：

```sql
SELECT * FROM SYS.DV_ARCHIVE_DEST_STATUS;
```

预期 P0 的活动目标是 `<S0_IP>:19700`，P1 的活动目标是 `<S1_IP>:19700`，且两路均可用。

在 S0 和 S1 分别检查数据库状态：

```sql
SELECT * FROM SYS.DV_REPL_STATUS;

SELECT NAME, STATUS, OPEN_STATUS, DATABASE_ROLE, LOG_MODE FROM SYS.DV_DATABASE;
```

预期两台备库均为 `OPEN`、`READ ONLY`、`PHYSICAL_STANDBY`，日志模式为 `ARCHIVELOG`。

### 8. 验证复制进度

核对 P0 的发送目标为 `<S0_IP>:19700`、P1 的发送目标为 `<S1_IP>:19700`。根据刷盘方式选择以下一种检查方法。

#### 串行刷盘

在 P0、P1 分别查询：

```sql
SELECT * FROM SYS.DV_HA_SYNC_INFO;
```

两路活动发送流应为 `SHIFTING`，`NET_MODE` 与配置一致。有写入时连续观察 `PEER_FLUSH_POINT` 和延迟变化。`FLUSH_LAG=-1` 表示尚无有效落盘信息。其他发送状态下的零延迟可能是默认值。回放进度在备集群当前 reform master 上查看 MRP。

在 S0、S1 分别查询：

```sql
SELECT PROCESS, STATUS, FLUSH_POINT, PRIMARY_CURR_POINT, REPLAY_POINT, REPLAY_LSN, NODE_ID FROM SYS.DV_STANDBYS;
```

在 `DV_STANDBYS` 中，S0 的活动 `RFS / STREAMING` 来自 `NODE_ID=0`，S1 的来自 `NODE_ID=1`。`NODE_ID` 表示主端 redo 源节点。

#### 并行刷盘

按[并行刷盘巡检步骤](dual_cluster_operations_guide.md#42-并行刷盘)检查两路复制。确认 S0 接收来自 P0 的日志，S1 接收来自 P1 的日志，并检查各日志分组的持久化进度。

#### 核对保护模式

若第 3 节临时调整过保护模式，完成上述两路复制检查后，请按[修改保护模式](dual_cluster_operations_guide.md#54-修改保护模式)恢复原设置。在 P0、P1 上分别查询 `SYS.DV_DATABASE.PROTECTION_MODE`，确认与变更前的记录一致。

### 9. 串行刷盘下的主备切换

#### 9.1 switchover

**1. 切换前检查**

先以数据库 OS 用户执行 `cms stat`，确认备集群 `db` 资源当前的 `REFORMER` 节点。连接查询到的 reform master 实例执行 Switchover。

在备集群 reform master 上执行：

```sql
SELECT STATUS, DATABASE_ROLE, DATABASE_CONDITION, SWITCHOVER_STATUS
FROM SYS.DV_DATABASE;
```

要求：

- `DATABASE_ROLE=PHYSICAL_STANDBY`；
- `SWITCHOVER_STATUS=TO PRIMARY` 表示当前角色为物理备库。
- 按第 7、8 节逐源核对接收水位、延迟和备集群回放进度，确认复制已追平。
- 业务已停止写入或已摘流；
- 执行实例必须处于 `OPEN / PHYSICAL_STANDBY`，未启用 RAFT；不能在 `NOMOUNT` 或 `MOUNT` 状态提交切换；
- 备集群当前 reform 已完成、成员视图稳定；节点正在加入、退出或 master 变化时，待集群稳定后重新检查；
- 没有其他 BUILD、Switchover、Failover 正在执行；上次切换结果不明、提升失败或仍在回放收尾时，先核对各节点角色和日志并完成恢复，不直接重试；
- 备集群当前在线成员均已完成 BUILD，处于 `OPEN / PHYSICAL_STANDBY`。

**2. 执行切换**

提交切换前确认该节点是备集群当前的 reform master。以数据库 OS 用户通过 `ogsql / as sysdba` 连接数据库实例，执行一次：

```sql
ALTER DATABASE SWITCHOVER;
```

在 reform master 上执行一次，完成后核对：

- 原备集群节点变为 `PRIMARY / OPEN / READ WRITE`；
- 原主集群节点变为 `PHYSICAL_STANDBY / OPEN / READ ONLY`。

```sql
SELECT DATABASE_ROLE, STATUS, OPEN_STATUS, DATABASE_CONDITION
FROM SYS.DV_DATABASE;
```

**3. 切换成功后配置反向路由**

以下“新主0”“新主1”指切换后的新主集群节点；节点名和 IP 按现场实际替换。

新主0设置：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_2='service=<P0_IP>:19600';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';
```

新主1设置：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_2='service=<P1_IP>:19600';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';
```

如果新主仍处于 `MAXIMIZE PROTECTION`，先降到 `MAXIMIZE PERFORMANCE` 再修改目的端，反向复制恢复后再按需要升回。

配置完成后，在新主、新备两边分别查看角色和复制状态：

```sql
SELECT DATABASE_ROLE, DATABASE_CONDITION, SWITCHOVER_STATUS
FROM SYS.DV_REPL_STATUS;

SELECT * FROM SYS.DV_ARCHIVE_DEST_STATUS;
SELECT * FROM SYS.DV_HA_SYNC_INFO;
```

**4. 失败处理**

- `SWITCHOVER_STATUS` 不是 `TO PRIMARY` 时不要执行；
- `ALTER DATABASE SWITCHOVER` 超时或连接中断时，保持业务停写，分别在两集群查询角色和日志，确认实际状态前不要重复执行；
- Switchover 失败时不要直接转为 Failover，先查清原因。

#### 9.2 failover

**1. 执行 failover**

前提：

- 旧主集群确认不可达；
- 旧主已完成外部隔离：业务入口、主机、存储、CMS/quorum 均已隔离；
- 确认不会出现双主写入；
- 备集群至少一个节点可用。

先以数据库 OS 用户执行 `cms stat`，确认备集群 `db` 资源当前的 `REFORMER` 节点。连接查询到的 reform master 实例执行普通 Failover 或 `FAILOVER FORCE`。在该实例确认状态和角色：

```sql
SELECT STATUS, DATABASE_ROLE, DATABASE_CONDITION
FROM SYS.DV_DATABASE;
```

要求实例处于 `OPEN`、`DATABASE_ROLE=PHYSICAL_STANDBY`，且备集群当前 reform 已完成、成员视图稳定。没有其他 BUILD、Switchover、Failover 正在执行；上次切换结果不明或提升失败时，应先核对各节点角色和日志并完成恢复，不能直接重试。

普通 Failover 要求 redo 接收流均已断开。确认旧主已隔离后，以数据库 OS 用户通过 `ogsql / as sysdba` 连接该实例，执行一次：

```sql
ALTER DATABASE FAILOVER;
```

不要在两个备节点同时执行。普通 Failover 如果因 redo 流仍连接被拒绝，先重新确认旧主隔离和现场方案，不要直接把 `FORCE` 当作外部隔离的替代。

**2. 切换后核对**

- 提升节点应为 `PRIMARY / OPEN / READ WRITE`；
- 按需启动或确认新主集群另一个节点；
- 旧主保持隔离，不得直接回切；
- 旧主恢复时必须重新 BUILD 成为新备。

```sql
SELECT DATABASE_ROLE, STATUS, OPEN_STATUS, DATABASE_CONDITION
FROM SYS.DV_DATABASE;

SELECT * FROM SYS.DV_ARCHIVE_DEST_STATUS;
SELECT * FROM SYS.DV_HA_SYNC_INFO;
```

**3. 旧主重建为新备**

以下以 S0、S1 为新主集群，P0、P1 为重建目标。全量 BUILD 会覆盖目标库的旧数据。执行前，查询新主集群各节点的 `SYS.DV_DATABASE.DATABASE_ROLE`，确认均为 `PRIMARY`，并核对重建目标的存储归属及旧数据保留要求。集群模式下，在新备集群 node0 执行全量 BUILD，不支持 `INCREMENT` 和 `REPAIR`。

P0、P1 保持业务入口隔离并停止数据库实例，按[重新 BUILD 前清理](dual_cluster_operations_guide.md#75-重新-build-前清理)处理原主的旧控制文件、数据文件、redo、旧归档和本地 BUILD 进度文件，再开始以下配置与构建步骤。DSS 卷组及 CMS/GCC 基础设施保留。

**3.1 在 P0、P1 设置新备的复制参数。** 在数据库启动前修改各自数据目录下的 `cfg/ogracd.ini`。P0 是 BUILD 目标，其配置文件为 `{data_root}/local/ograc/tmp/data/cfg/ogracd.ini`。
`data_root` 取自 `config_params_lun.json`。

P0（新备 node0，假定新主的 reform master 为 S0）：

```properties
ENABLE_DUAL_CLUSTER = TRUE
REPL_ADDR = <P0_IP>
REPL_PORT = 19600
REPL_TRUST_HOST = <S0_IP>,<S1_IP>
PRIMARY_REPL_ADDR = <S0_IP>:19700
```

P1（新备 node1）：

```properties
ENABLE_DUAL_CLUSTER = TRUE
REPL_ADDR = <P1_IP>
REPL_PORT = 19600
REPL_TRUST_HOST = <S0_IP>,<S1_IP>
```

`PRIMARY_REPL_ADDR` 是 P0 全量 BUILD 的源地址，指向新主当前的 reform master。如果 master 是 S1，则在 P0 填 `<S1_IP>:19700`。`REPL_PORT` 是本机监听端口，P0/P1 继续使用 `19600`。启动 NOMOUNT 前必须确认 P0 已配置正确的 `PRIMARY_REPL_ADDR`，并在启动后核对运行值。

**3.2 在新主各节点准备临时 redo 路由。** 确认新主节点各自在本机 IP 的 `19700` 端口监听，`REPL_TRUST_HOST` 包含 `<P0_IP>,<P1_IP>`。在 S0 和 S1 各执行以下 SQL，两路先指向 P0，并在 BUILD 基线完成前暂停发送。

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_2='service=<P0_IP>:19600';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3='DEFER';
```

**3.3 在 P0 做全量 BUILD，再启动 P1。** 按现有部署方式保证 P0/P1 的 DSS、CMS 可用。手工操作时，以数据库用户将 P0 启动到 `NOMOUNT`，确认 `INSTANCE_ID=0`，保持 P1 的 `ogracd` 停止。然后按第 5 节执行 `BUILD STANDBY DATABASE PARALLELISM 4;`。看到本次 BUILD 的 `build baseline ctrl fields saved` 后，在 S0、S1 各执行 `ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';`。等 BUILD SQL 成功返回，再启动 P1 的数据库。

使用工具完成上述操作时，可参考 [dual_ctl 使用说明](../../tool_and_commandreference/server_tool/dual_ctl_instructions.md)，按所用工具版本核对检查范围与自动启动行为。

**3.4 恢复节点一一对应的复制路由并验证。** 确认 P1 已作为物理备库只读打开、`<P1_IP>:19600` 在监听后，手工流程仅在 S1 执行以下 SQL。S0 继续发往 `<P0_IP>:19600`。如果已通过工具完成切路，核对结果后不要重复修改。

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_2='service=<P1_IP>:19600';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';
```

按第 7、8 节检查角色和同步进度。P0、P1 应均为 `PHYSICAL_STANDBY / OPEN / READ ONLY`，新主的两路活动目标分别为 `S0 → <P0_IP>:19600`、`S1 → <P1_IP>:19600`。P1 尚未就绪时，保持两路发往 P0，待 P1 可用再切换。
