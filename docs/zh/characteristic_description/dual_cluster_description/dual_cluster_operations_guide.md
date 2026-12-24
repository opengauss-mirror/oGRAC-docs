# oGRAC 双集群操作说明

## 1. 文档说明

本文以主备各两个节点的物理双集群为例。可按第 3.1 节查询 `ENABLE_PARA_LOG_FLUSH` 的运行值，`FALSE` 表示串行刷盘，`TRUE` 表示并行刷盘。

### 刷盘模式与适用范围

| 操作 | 串行刷盘 | 并行刷盘 |
|---|---|---|
| 检查复制状态 | [发送流和接收流](#41-串行刷盘) | [复制源和日志分组](#42-并行刷盘) |
| 页级并行回放（PP） | 可按需配置 | 不支持，保持 `_RCY_PAGE_PARALLEL=0` |
| 主备切换与旧主重建 | 第 8～10 节 | 不支持 Switchover 和 Failover（含 FORCE），跳过第 8～10 节 |

两种模式均可按第 5、6 节配置保护模式和调整路由。搭建或重建备库时，均须在备集群 node0 执行全量 BUILD，不支持增量 BUILD 和修复 BUILD，详见第 7 节。

### 使用说明

配套文档：

- 首次搭建：[双集群搭建指南](./dual_cluster_setup_guide.md)

核心原则：

1. 所有操作都在对应节点的数据库操作系统用户下手工执行，先确认本地角色、实例状态和当前配置。
2. 同一备集群内，同一源节点同一时刻只能有一个活动接收者，不允许同源实时双写。
3. 任何 BUILD、Switchover、Failover 都不要并发执行。
4. Failover 前必须先完成旧主集群外部隔离，避免双主写入。

本文中的 `<P0_IP>`、`<P1_IP>`、`<S0_IP>`、`<S1_IP>`、`<data>`、`<LOG_HOME>` 均为占位符，执行前按现场实际值替换。`<data>` 为数据目录，按 `config_params_lun.json` 的 `data_root` 拼接为 `{data_root}/local/ograc/tmp/data`；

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


---

## 2. 拓扑与角色

### 2.1 节点

| 集群 | 节点 | IP | 复制监听 |
|---|---|---|---|
| 主集群 | P0（node0） | `<P0_IP>` | `<P0_IP>:19600` |
| 主集群 | P1（node1） | `<P1_IP>` | `<P1_IP>:19600` |
| 备集群 | S0（node0） | `<S0_IP>` | `<S0_IP>:19700` |
| 备集群 | S1（node1） | `<S1_IP>` | `<S1_IP>:19700` |

表中 `<P0_IP>`、`<P1_IP>`、`<S0_IP>`、`<S1_IP>` 为占位符，按现场实际地址替换。

### 2.2 拓扑

主、备集群各两个节点，日志按节点一一对应发送：

```text
P0 --redo--> S0
P1 --redo--> S1
```

两个主节点都向同一个备节点发送日志：

```text
P0 --\
      +--> S0
P1 --/
```

说明：

- 节点一一对应：每个主节点向对应的备节点发送日志，例如 P0 → S0、P1 → S1。
- 多节点汇聚：多个主节点向同一个备节点发送日志，该备节点上会有多个日志接收流。
- 同一源在同一备集群中只允许一个活动接收者；备用目的端设为 `DEFER` 或 `ALTERNATE`，后者可由发送端自动选择，见第 6.3 节。

### 2.3 角色

- 主集群节点：`PRIMARY / OPEN / READ WRITE`
- 备集群节点：`PHYSICAL_STANDBY / OPEN / READ ONLY`
- 复制方向：主集群到备集群单向复制
- 备库不支持 DML/DDL

---

## 3. 操作前检查

### 3.1 每个节点执行

以数据库 OS 用户登录对应节点，执行以下检查。

实例与角色：

```sql
SELECT INSTANCE_ID, INSTANCE_NAME, STATUS, STARTUP_TIME
FROM SYS.DV_INSTANCE;

SELECT DATABASE_ROLE, DATABASE_CONDITION, SWITCHOVER_STATUS
FROM SYS.DV_REPL_STATUS;
```

参数：

```sql
SELECT NAME, VALUE, RUNTIME_VALUE
FROM SYS.DV_PARAMETERS
WHERE NAME IN ('ENABLE_DUAL_CLUSTER', 'REPL_ADDR', 'REPL_PORT',
               'ENABLE_PARA_LOG_FLUSH', 'PARA_LOG_DUAL_CLUSTER_CHANNELS',
               '_RCY_PAGE_PARALLEL',
               'REPL_TRUST_HOST', 'PRIMARY_REPL_ADDR',
               'ARCHIVE_DEST_2', 'ARCHIVE_DEST_STATE_2',
               'ARCHIVE_DEST_3', 'ARCHIVE_DEST_STATE_3');
```

系统层：

```bash
# 复制端口监听，端口按现场值替换
ss -lntp | grep 19600
ss -lntp | grep 19700

# 本地数据库进程
ps -ef | grep "[o]gracd"
```

### 3.2 期望状态

以下为主备各两个节点、日志一一对应的拓扑。多源汇聚时按实际路由逐源检查。首次 BUILD、Failover 和旧主重建分别参见第 7、9、10 节。空闲时水位可能保持不变。

主库 P0/P1：

- `DATABASE_ROLE=PRIMARY`
- `OPEN_STATUS=READ WRITE`
- `DEST_2`、`DEST_3` 符合当前拓扑

备库 S0/S1：

- `DATABASE_ROLE=PHYSICAL_STANDBY`
- `OPEN_STATUS=READ ONLY`
- 当前 reform master 上的 MRP 为 `OPEN`

复制链路按刷盘方式检查，详见第 4.1、4.2 节。日志接收和回放进度应分别核对。

### 3.3 操作前确认清单

| 项目 | 确认内容 |
|---|---|
| 变更窗口 | 已获得窗口和操作授权 |
| 当前角色 | SQL 查询的 `DATABASE_ROLE` 与预期一致 |
| 复制状态 | 按第 4 节逐源核对发送和接收状态，确认无 `NEED_REPAIR` |
| 延迟 | `FLUSH_LAG`、`REPLAY_LAG` 可接受 |
| 参数 | 主备所有实例的 `ENABLE_DUAL_CLUSTER` 运行值为 `TRUE`；其余参数取值、运行值和路由符合现场拓扑 |
| 归档空间 | 主库归档目录有足够空间 |
| 备份 | 关键配置、当前路由已记录 |
| 业务 | 已通知应用方，必要时已停写/摘流 |
| 互斥 | 没有正在执行的 BUILD、Switchover、Failover |

### 3.4 参数生效的判断

在线修改按下表处理：

| 参数 | 在线修改方式与生效时机 |
|---|---|
| `ENABLE_DUAL_CLUSTER`、`PRIMARY_REPL_ADDR` | 保存配置后，重启对应数据库实例生效 |
| `REPL_ADDR`、`REPL_PORT` | 普通参数设置需重启；`ALTER SYSTEM SET REPLICATION ON 'host:port'` 可在线更新监听 |
| `RCY_NODE_READ_BUF_SIZE`、`DTC_RCY_PARAL_BUF_LIST_SIZE` | 保存配置后，重启对应数据库实例生效 |
| `_RCY_PAGE_PARALLEL`、`LOG_REPLAY_PROCESSES`、`PARA_LOG_DUAL_CLUSTER_CHANNELS` | 保存配置后，重启对应数据库实例生效 |
| `REPL_TRUST_HOST`、`REPL_WAIT_TIMEOUT`、`ARCHIVE_DEST_n`、`ARCHIVE_DEST_STATE_n` | 使用 `SCOPE=BOTH` 更新运行值并保存；目的端变更须满足角色、路由和保护模式限制 |
| `_RCY_PP_PARSERS` | 在线设置可更新参数值，但新的解析线程数在下次启动页级并行回放时采用，建议重启 |

重启参数在线保存使用 `SCOPE=PFILE`。直接编辑 `<data>/cfg/ogracd.ini` 应先停库，下次启动时加载；重启 CMS 或 DSS 不能代替数据库实例重启。各实例须分别配置和核验。

BUILD 前完成备端配置，再启动 node0 到 `NOMOUNT`；若需更改重启参数，先停库修改，再重新启动。

检查要求：

- 主备每个实例的 `ENABLE_DUAL_CLUSTER` 运行值必须为 `TRUE`。
- `REPL_ADDR`、`REPL_PORT`、`REPL_TRUST_HOST` 必须符合本机监听与主备互信要求；备侧 node0 的 `PRIMARY_REPL_ADDR` 必须指向当前主集群 reform master。
- 目的端地址、状态和复制属性必须符合当前角色、拓扑与保护模式。
- 运行值不可用时须补查；显示“使用默认值”时，仍须确认默认值符合目标。

最后核对复制视图、实际监听和错误日志，确认复制正常。

---

## 4. 日常巡检

### 4.1 串行刷盘

#### 主库

P0、P1 分别执行：

```sql
SELECT THREAD#, STATUS, LOCAL_HOST, ROLE_VALID, NET_MODE,
       PEER_HOST, PEER_PORT, LOCAL_SEND_POINT, PEER_FLUSH_POINT,
       PEER_CONTFLUSH_POINT, PEER_BUILDING, LOCAL_LFN, LOCAL_LSN,
       PEER_LFN, PEER_LSN, FLUSH_LAG, REPLAY_LAG
FROM SYS.DV_HA_SYNC_INFO;

SELECT DEST_NAME, STATUS, DESTINATION
FROM SYS.DV_ARCHIVE_DEST_STATUS
WHERE DEST_NAME IN ('ARCHIVE_DEST_2', 'ARCHIVE_DEST_3');
```

重点：

- 活动发送流是否为 `SHIFTING`
- `NET_MODE` 是否与复制目的端配置的传输模式（`SYNC` 或 `ASYNC`）一致
- `PEER_FLUSH_POINT` 是否推进
- `FLUSH_LAG`、`REPLAY_LAG` 是否持续增大
- `DEST_2` 是否指向正确的备节点
- 通过第 4.3.3 节的参数查询确认 `DEST_3` 处于 `DEFER` 或 `ALTERNATE`

#### 备库

在 S0、S1 分别检查本机接收流。

```sql
SELECT NODE_ID, STATUS, PRIMARY_CURR_POINT, FLUSH_POINT
FROM SYS.DV_STANDBYS
WHERE PROCESS = 'RFS';

```

通过 `cms stat` 查看 `db` 资源的 `REFORMER`，在该节点检查回放进度。

```sql
SELECT STATUS, REPLAY_POINT, REPLAY_LSN
FROM SYS.DV_STANDBYS
WHERE PROCESS = 'MRP';
```

重点：

- 每个源是否有对应 RFS
- RFS 是否 `STREAMING`
- 当前 reform master 上的 MRP 是否为 `OPEN`
- `REPLAY_POINT`、`REPLAY_LSN` 是否推进
- 是否存在 `NEED_REPAIR`

#### 回放水位的解释

- RFS 的 `NODE_ID` 表示主集群 redo 源节点。正常分路复制时，S0、S1 分别显示本机接收的源流。
- `REPLAY_LSN` 为各源回放游标中最小的 LSN，`REPLAY_POINT` 为对应的日志位置。其他源推进时，这两个值可能暂时不变。
- `SWITCHOVER_STATUS=TO PRIMARY` 表示当前数据库为物理备库。切换前还需核对各源水位、延迟和集群状态。

### 4.2 并行刷盘

#### 检查复制源状态

在 P0、P1 和 S0、S1 分别查询，按 `SOURCE_NODE_ID` 核对日志来源。

```sql
SELECT DIRECTION, SOURCE_NODE_ID, STATUS, NEED_REPAIR
  FROM SYS.DV_PARA_REPL_STATUS;
```

- 在主库查看 `DIRECTION` 为 `SEND` 的记录。`CATCHING_UP` 表示仍有日志分组在追赶，`STREAMING` 表示发送端已确认所有分组追平。
- 在备库查看 `DIRECTION` 为 `RECEIVE` 的记录。按 P0 → S0、P1 → S1 部署时，S0 和 S1 的 `SOURCE_NODE_ID` 应分别为 0 和 1。`RECEIVING` 表示接收就绪，回放进度需单独检查。

#### 检查日志分组与回放进度

在接收日志的备节点上执行以下查询。主库持续写入时，多次查询并比较结果。

```sql
SELECT SOURCE_NODE_ID, LANE_ID, CHANNEL_ID, CONNECTED,
       LOCAL_DURABLE_POINT, APPLIED_LSN
  FROM SYS.DV_PARA_REPL_LANES
 WHERE DIRECTION = 'RECEIVE'
 ORDER BY SOURCE_NODE_ID, LANE_ID;
```

| 检查项 | 判读方法 |
|---|---|
| 通道连接 | 通过 `CHANNEL_ID` 和 `CONNECTED` 检查各日志分组（`LANE_ID`）对应的通道是否已连接。 |
| 日志持久化 | 对照同一源、同一分组的 `LOCAL_DURABLE_POINT`，观察有新日志的分组是否持续推进。 |
| 日志回放 | 按源节点观察 `APPLIED_LSN` 的变化。同一源的多个分组可显示相同的回放进度。 |

没有新日志时，持久化位置和回放进度可能保持不变。若多次查询时发现同一源的持久化位置持续推进，而 `APPLIED_LSN` 始终不变，请检查备库运行日志中的回放错误。

### 4.3 双集群相关视图

本节介绍双集群各源复制链路的检查方法，以及 `DV_STANDBYS` 的多源接收和回放字段。

#### 4.3.1 视图用途与查询位置

| 视图 | 用途及关键字段 | 双集群查询位置 |
|---|---|---|
| `SYS.DV_HA_SYNC_INFO` | 主端发送链路及同步进度；查看 `STATUS`、`NET_MODE`、`PEER_HOST`、`PEER_PORT`、`LOCAL_SEND_POINT`、`PEER_FLUSH_POINT`、`FLUSH_LAG`、`REPLAY_LAG` | P0、P1 分别查询，核对各自的发送目标和进度 |
| `SYS.DV_ARCHIVE_DEST_STATUS` | 归档及复制目的端状态；查看 `DEST_NAME`、`STATUS`、`DESTINATION` | P0、P1 分别查询，核对活动目的端与备用目的端 |
| `SYS.DV_STANDBYS` | 备端接收与回放进度；查看 `PROCESS`、`STATUS`、`NODE_ID` 及接收、回放水位 | S0、S1 分别检查本机 RFS；在备集群当前 reform master 上检查 MRP |
| `SYS.DV_PARA_REPL_STATUS` | 并行刷盘下各复制源的复制方向、状态、通道数和日志分组数 | 主、备节点分别查询 |
| `SYS.DV_PARA_REPL_LANES` | 并行刷盘下各日志分组（lane）对应的通道、连接状态和本地持久化位置 | 主、备节点分别查询 |

各主节点独立发送本源日志，需逐源检查复制链路。切换后应按当前主备角色选择查询节点，P0/P1、S0/S1 仅表示本文初始拓扑。

#### 4.3.2 `DV_STANDBYS` 的双集群扩展

以下 RFS 状态和日志点示例对应第 4.1 节的串行刷盘巡检。并行刷盘时按第 4.2 节检查各源的接收进度。

`DV_STANDBYS` 本身是通用主备视图。为支持双集群多源复制，新增了 `NODE_ID`、`REPLAY_LSN` 列，并扩展了 RFS 行和集群 MRP 水位的展示逻辑。

视图按进程展示以下行：

- **RFS**：在使用 CMS 的双集群中，每条已绑定且持有有效写权的主端源流对应一行，展示接收状态和水位。正常分路复制时，各备节点显示本机承接的源流。
- **MRP**：展示回放线程状态和备集群聚合回放游标，在当前 reform master 上检查。
- **ARCH**：展示本地第一个归档上下文的线程状态和最近归档文件信息。
- **FAL**：保留占位行，固定显示 `UNUSED`，巡检时可忽略。

字段说明：

| 字段 | 含义与判读规则 |
|---|---|
| `PROCESS` | 进程类型：RFS、MRP、ARCH、FAL |
| `STATUS` | 对应进程的状态，取值见下表 |
| `NODE_ID` | RFS 行为主端 redo 源节点 ID；MRP、ARCH、FAL 行为 `-1` |
| `FLUSH_POINT` | 当前 RFS 源流的接收处理水位，与同一行的 `PRIMARY_CURR_POINT` 对照。异步写入时可能领先于实际落盘进度 |
| `PRIMARY_CURR_POINT` | 当前 RFS 源流所记录的主端当前日志水位 |
| `REPLAY_POINT`、`REPLAY_LSN` | MRP 行选择各源回放点中 LSN 最小的一个，展示其日志位置和 LSN，表示备集群的聚合回放游标；RFS 行分别为空字符串和 `0` |
| `THREAD#` | 当前行对应线程 ID 的十六进制字符串，线程关闭时为 `0` |
| `RESETLOG_ID`、`SEQUENCE#` | RFS 行取该源接收水位的 resetlogs ID 和日志文件序号；MRP 行取本地 redo 信息，可能与聚合 `REPLAY_POINT` 中的值不同。检查回放进度使用 `REPLAY_POINT`、`REPLAY_LSN` |

MRP、ARCH、FAL 行的 `FLUSH_POINT`、`PRIMARY_CURR_POINT` 为空；ARCH、FAL 行的回放点为空、回放 LSN 为 `0`。线程关闭时，`RESETLOG_ID`、`SEQUENCE#` 为无效值。以上值表示字段不适用或线程未运行。

`STATUS` 按进程类型判读：

| 进程 | 状态 | 含义 |
|---|---|---|
| RFS | `OPEN` | 接收线程存在，连接尚未准备好；包括断连状态 |
| RFS | `CONNECTED` | 已进入连接准备阶段 |
| RFS | `CATCHING_UP` | 接收端的 resetlogs ID 较小，或两端 resetlogs ID 相同且接收端文件序号较小 |
| RFS | `STREAMING` | 已进入接收就绪状态，按 resetlogs ID 和文件序号判断未落后；同一文件内的积压需结合水位检查 |
| RFS | `NEED_REPAIR` | 源流需要修复，按故障排查章节检查日志缺口 |
| RFS | `DETACHED` | 源流已移除或停用 |
| RFS | `UNUSED` | 接收线程已关闭，保留水位可能是历史值 |
| MRP、ARCH | `OPEN` / `UNUSED` | 线程未关闭 / 已关闭。连续采样回放水位，确认 MRP 是否推进 |

串行刷盘模式下，日志点字符串按 `resetlogs_id-asn/block_id/lfn` 展示。同一源内按 LFN 检查进度，跨源聚合使用 LSN。MRP 状态和聚合水位在备集群当前 reform master 上检查；各源进度不一致时，聚合值可能暂时不变。

#### 4.3.3 主端发送与目的端状态

**`DV_HA_SYNC_INFO` 的串行发送状态**

在 P0、P1 分别核对 `PEER_HOST` 和 `PEER_PORT`，再到目标备节点按 `DV_STANDBYS.NODE_ID` 查找对应源流。`DV_HA_SYNC_INFO.THREAD#` 是查询结果的行号。

| `STATUS` | 含义 |
|---|---|
| `NOT RUNNING` | 发送线程未运行或已停用 |
| `DISCONNECTED` | 连接已断开 |
| `CONNECTED` | 已连接，正在查询对端状态 |
| `SHIFTING` | 已进入日志传输阶段 |

在 `SHIFTING` 状态下，对照 `LOCAL_SEND_POINT`（本端发送位置）与 `PEER_FLUSH_POINT`（对端反馈的落盘位置），连续观察 `FLUSH_LAG` 和 `REPLAY_LAG`（毫秒）。`FLUSH_LAG=-1` 表示尚无有效的对端落盘信息。其他状态下，水位可能为空，延迟可能显示默认值 `0`，无法据此判断是否追平。

**`DV_ARCHIVE_DEST_STATUS`**

远端目的端已启用，且 `ROLE_VALID` 为主库上的 `PRIMARY_ROLE` 或物理备库上的 `STANDBY_ROLE` 时，`STATUS` 显示 `VALID`。配置为 `ALL_ROLES` 时，即使链路正在传输，该列也显示 `INACTIVE`。请结合 `DV_HA_SYNC_INFO` 的目标地址和发送状态判断实际路由。

`DEFER` 和 `ALTERNATE` 均显示为 `INACTIVE`。在各主节点查询 `ARCHIVE_DEST_STATE_n` 的运行值，区分两种配置。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE
FROM SYS.DV_PARAMETERS
WHERE NAME IN ('ARCHIVE_DEST_STATE_2', 'ARCHIVE_DEST_STATE_3');
```

#### 4.3.4 常用查询

主库：

```sql
-- 检查当前保护模式
SELECT PROTECTION_MODE FROM SYS.DV_DATABASE;

-- 检查复制目的端地址和启用状态
SELECT * FROM SYS.DV_ARCHIVE_DEST_STATUS;

-- 检查发送链路、对端水位和复制延迟
SELECT * FROM SYS.DV_HA_SYNC_INFO;
```

备库：

```sql
-- 检查各源日志接收状态和回放进度
SELECT * FROM SYS.DV_STANDBYS;

-- 检查数据库角色、运行条件和切换状态
SELECT * FROM SYS.DV_REPL_STATUS;
```

### 4.4 系统层

- 复制端口是否监听：`REPL_PORT`
- 主备网络是否可达
- 归档目录、redo 目录空间
- `ogracd.rlog` 是否有复制相关错误
- CMS 中 `db` 资源是否 `ONLINE`

---

## 5. 复制模式配置

以下说明和示例采用默认配置 `QUORUM_ANY=0`（未启用 quorum 确认）。启用 quorum 确认后，各主实例分别统计其复制目的端的确认数量，提交等待规则随之变化；最大保护模式下须保留足够数量的已启用目的端。

### 5.1 三个维度

| 维度 | 取值 | 含义 |
|---|---|---|
| 传输方式 | `SYNC` / `ASYNC` | `SYNC` 目的端可参与提交确认等待；`ASYNC` 的发送与主库提交解耦 |
| 确认属性 | `AFFIRM` / `NOAFFIRM` | 参与主端确认等待对象及数量的选择；当前双集群接收端没有 NOAFFIRM 专用的落盘前 ACK 路径 |
| 保护模式 | `MAXIMIZE PROTECTION` / `AVAILABILITY` / `PERFORMANCE` | 库级提交等待策略 |

注意：

- `AFFIRM/NOAFFIRM` 在同步提交等待中参与目的端筛选；`ASYNC` 下写 `AFFIRM` 不会使主库提交等待该目的端落盘。ASYNC 的 LSND 线程执行网络写时仍可能等待或超时。
- 目的端未写 `SYNC/ASYNC` 时，普通 SERVICE 目的端默认 `SYNC + NOAFFIRM`。
- 主库提交是否等待远端确认，由保护模式与目的端属性共同决定；`MAXIMIZE PERFORMANCE` 下即使目的端配置 `SYNC AFFIRM`，提交也不等待该远端确认。

#### 5.1.1 复制属性与保护模式

复制属性规定日志传输方式及主端确认等待对象，保护模式规定“主库提交是否等待远端确认，以及等不到时怎么办”。两者需要一起判断，不能只看 `SYNC AFFIRM` 就认定提交具有远端落盘保护。

- `SYNC/ASYNC`、`AFFIRM/NOAFFIRM` 配置在各节点的 `ARCHIVE_DEST_n` 上，是目的端属性。
- `SYNC` 表示同步传输，该目的端可参与提交确认等待；`ASYNC` 表示主库提交不等待这一路备端确认。
- 需要等待远端确认时，最大保护按已配置的 SYNC AFFIRM 目的端集合等待，最大可用按当前已建立的 SYNC AFFIRM 目的端集合等待；存在相应 AFFIRM 集合时，NOAFFIRM 目的端不参与该次确认计数。没有相应 AFFIRM 目的端且仍需同步等待时，须至少一个符合条件的 SYNC 目的端返回 ACK；最大可用在没有已建立的同步目的端或满足降级放行条件时，可以继续提交。`SYNC NOAFFIRM` 仍参与同步提交等待。
- 当前双集群接收端先完成日志写入和持久化处理，再发送 ACK，没有按 `AFFIRM/NOAFFIRM` 分成两条确认路径。
- 采用并行刷盘时，若事务需要等待远端确认，主库会检查该事务涉及的各日志分组在备库的持久化进度。
- 每个主节点配置一个活动目的端时，在保护模式、连接状态等条件相同且需要同步等待的情况下，`SYNC AFFIRM` 和 `SYNC NOAFFIRM` 均等待该备端的持久化确认。
- 保护模式是数据库级设置。两节点主集群仍需逐节点核对目的端属性和实际保护状态，不能只检查其中一个源。

#### 5.1.2 三种保护模式的提交与故障行为

下表以主节点已配置可用的同步目的端为前提；生产环境需要同步落盘保护时，建议显式配置 `SYNC AFFIRM`，并逐源验证确认状态。

| 保护模式 | 正常提交时 | 同步备端不可用或不能及时确认时 |
|---|---|---|
| 最大保护 `MAXIMIZE PROTECTION` | 等待满足同步保护条件 | 优先维持保护要求，不按最大可用模式超时降级来保证持续可写；提交可能持续等待，不能同时承诺故障期间业务不受影响 |
| 最大可用 `MAXIMIZE AVAILABILITY` | 同步目的端正常时等待确认 | 达到降级条件后允许业务继续，期间存在远端副本未覆盖已提交日志的窗口 |
| 最大性能 `MAXIMIZE PERFORMANCE` | 提交不等待远端确认 | 主库继续运行，备端恢复后再追赶；尚未传到备端或尚未持久化的日志可能在主库故障时丢失 |

最大可用模式的等待受复制超时及降级逻辑影响；同步目的端恢复后还需核对追赶与实际模式，不要仅凭配置值认定已经恢复同步保护。

#### 5.1.3 理解 SYNC AFFIRM

当保护模式要求等待同步确认、且目的端为 `SYNC AFFIRM` 时，可按下面的过程理解提交：

```text
主库产生 redo，并在本地持久化
    ↓
向备端传输 redo
    ↓
备端持久化 redo，返回确认
    ↓
满足本次提交所需的远端确认条件
    ↓
主库提交返回成功
```

本地持久化与日志发送可流水执行。最大性能模式下，提交不等待远端确认；`NOAFFIRM` 的确认规则见第 5.1.1 节。

备库持久化 redo 后返回确认，随后继续回放日志。同步提交成功时，备库可能尚未回放该事务的日志。查询备库数据前，按第 4.1 或 4.2 节检查回放进度。

### 5.2 推荐配置

| 场景 | 目的端 | 保护模式 |
|---|---|---|
| 同城/低时延，以 RPO=0 为目标 | `SYNC AFFIRM` | `MAXIMIZE PROTECTION` |
| 一般容灾，兼顾可用性 | `SYNC AFFIRM` | `MAXIMIZE AVAILABILITY` |
| 跨地域/高时延，性能优先 | `ASYNC` | `MAXIMIZE PERFORMANCE` |
| 不推荐 | `SYNC NOAFFIRM` | `MAXIMIZE PROTECTION` |

P0、P1 建议使用相同的复制属性。以 RPO=0 为目标时，须逐源验证同步落盘保护，并结合故障范围评估数据完整性。

### 5.3 修改目的端模式

执行前先按 5.5 节检查保护模式；涉及停用最后一个 SYNC 目的端时，先按变更方案降级保护模式。

在对应主节点执行：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';

ALTER SYSTEM SET ARCHIVE_DEST_2='service=<S0_IP>:19700 SYNC AFFIRM';

ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';
```

P1 指向 S1 时，把 `service=<S0_IP>:19700` 替换为 `service=<S1_IP>:19700`。

### 5.4 修改保护模式

保护模式是库级设置。新建并行刷盘集群首次以主库启用双集群时，如未显式设置保护模式，默认采用最大保护。变更后分别连接 P0、P1 查询 `SYS.DV_DATABASE.PROTECTION_MODE`，确认运行值均为目标模式。结果不一致时，暂停后续路由变更并排查。

`ALTER DATABASE` 使用 `MAXIMIZE PROTECTION`、`MAXIMIZE AVAILABILITY`、`MAXIMIZE PERFORMANCE`，`DV_DATABASE.PROTECTION_MODE` 依次返回 `MAXIMUM_PROTECTION`、`MAXIMUM_AVAILABILITY`、`MAXIMUM_PERFORMANCE`。

```sql
-- 最大保护
ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE PROTECTION;

-- 最大可用
ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE AVAILABILITY;

-- 最大性能
ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE PERFORMANCE;
```

### 5.5 最大保护的约束

`MAXIMIZE PROTECTION` 下：

- 要求至少一个已启用 SYNC 目的端；
- 不能把最后一个已启用 SYNC 目的端置为 `DEFER`；
- 需要改目的端时，先把保护模式降到 `PERFORMANCE` 或 `AVAILABILITY`，改完再升回；
- 以“提交等待备库落盘”为保护目标时，生产建议显式配置 `SYNC + AFFIRM`，并验证每个源的保护状态；
- `SYNC + NOAFFIRM` 可通过同步目的端配置检查，接收端在持久化后返回 ACK。RPO=0 还需逐源验证保护模式和实际确认状态。

临时降级时应记录原保护模式和开始时间。降为最大性能期间，新提交不再享有原来的远端确认等待保证，即使目的端字符串仍是 `SYNC AFFIRM`。恢复原保护模式前，先逐源确认目的端地址、`ENABLE` 状态、同步及确认属性，等待复制连接恢复、日志追赶完成；恢复后再次查询 `PROTECTION_MODE` 并核对复制状态，记录降级结束时间。

### 5.6 修改后验证

在对应节点执行：

```sql
SELECT DEST_NAME, STATUS, DESTINATION
FROM SYS.DV_ARCHIVE_DEST_STATUS
WHERE DEST_NAME IN ('ARCHIVE_DEST_2', 'ARCHIVE_DEST_3');
```

确认：

- 按第 4.3.3 节核对配置的首选目的端为 `ENABLE`；实际发送目标可能为 `ALTERNATE` 地址。
- 按第 4.1 或 4.2 节逐源核对复制状态。主库持续写入时，检查备库的日志持久化位置和回放进度是否推进。
- 没有重复目的端

---

## 6. 路由调整

以下命令在当前主库执行。操作前记录所有相关目的端的完整字符串、状态和保护模式，确认新目标可用。如果处于 `MAXIMIZE PROTECTION` 且需要停用最后一个 SYNC 目的端，先按 5.5 节降级；复制恢复并通过验证后再恢复原保护模式。记录降级期间的保护能力变化。

### 6.1 节点一一对应

```text
P0 -> S0
P1 -> S1
```

P1 从 S0 切到 S1：

```sql
-- 仅在 P1 执行
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_2='service=<S1_IP>:19700 SYNC AFFIRM';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';
```

P0 保持指向 S0。

### 6.2 多个主节点汇聚到一个备节点

P0、P1 都指向 S0：

```sql
-- P0、P1 分别执行
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_2='service=<S0_IP>:19700 SYNC AFFIRM';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';
```

结果：

- S0 上有两个 RFS/LRCV
- S1 没有该源的接收流
- 两个源仍然独立

### 6.3 备用目的端 DEST_3

候选路由必须在 BUILD 成功、S1 正常 ONLINE、节点一一对应的路由稳定后再配置。BUILD 前和 BUILD 期间 `DEST_3` 只保持 `DEFER`，不要设 `ALTERNATE`。

配置候选目的端：

```sql
-- P0 配置指向 S1，P1 配置指向 S0
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_3='service=<S1_IP>:19700 SYNC AFFIRM';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3='ALTERNATE';
```

P1 对应改为：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3='DEFER';
ALTER SYSTEM SET ARCHIVE_DEST_3='service=<S0_IP>:19700 SYNC AFFIRM';
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3='ALTERNATE';
```

在双集群日志传输场景下，建议每个主集群节点配置一个 ENABLE 目的端，其余备用地址设为 ALTERNATE，暂不使用的设为 DEFER。虽然 SQL 允许不同 SERVICE 地址同时设为 ENABLE，但同一源日志流不能由多个备集群节点同时写入。

ALTERNATE 地址可用于自动接管和重平衡，其同步模式、确认模式和压缩算法须与首选目的端一致。常规故障接管时，系统须确认原接收节点已退出备集群的稳定在线成员集合，并由新接收节点取得写权。

备节点加入、退出或目的端配置变化等事件可触发重平衡检查。检查时，主备集群成员状态须稳定，系统须通过已配置的首选或 ALTERNATE 地址确认所有在线备节点的状态，且每个在线主节点的日志流都只有一个接收者。当一个备节点比另一个备节点多接收至少两条日志流时，系统才可能迁移一条。例如，两条流集中在 S0 时，可迁移一条到 S1；已各接收一条时，不再为恢复原节点对应关系而迁移。

手工切换时：

1. 停旧目的端；
2. 启用备用目的端；
3. 按第 4.1 或 4.2 节核对新目标的源节点编号，确认新目标已接收该源的日志。
4. 确认同一备集群内，每个源只有一个活动接收者。

### 6.4 路由调整验证

在主库查询 `DV_ARCHIVE_DEST_STATUS`，核对 `ARCHIVE_DEST_2`、`ARCHIVE_DEST_3` 的目标地址和启用状态。再按第 4.1 或 4.2 节检查主、备节点的复制状态。

确认：

- 每个源只有一个活动接收者
- 新流从持久化水位续传
- 没有重复日志、没有回退

### 6.5 路由变更失败与回退

本节只适用于未发生角色切换、BUILD 覆盖或数据分叉的路由变更。变更前保存每个源的完整目的端字符串（包括属性）、状态及保护模式，并约定复制恢复的等待上限。

1. 新路由超时未建立或出现错误时，停止后续节点变更，保存 SQL 查询结果和复制日志。
2. 如原接收节点仍健康且日志连续，先将新目的端置为 `DEFER`，确认新发送流停止。
3. 先单独执行对应的 `ALTER SYSTEM SET ARCHIVE_DEST_STATE_n='DEFER';`，确认发送停止，再恢复原 `ARCHIVE_DEST_n` 地址及完整属性，最后仅启用原活动目的端；其余候选目的端恢复原 `DEFER`/`ALTERNATE` 状态。
4. 确认每源只有一个活动接收者、原流恢复且延迟收敛后，再恢复原保护模式。
5. 原目标也不可用、出现 `NEED_REPAIR`、日志缺口或角色不明确时，停止回退并排查；不得同时启用两个目的端尝试恢复。

---

## 7. 全量 BUILD

### 7.1 适用场景

- 首次搭建备集群
- 备集群重建
- Failover 后旧主作为新备重建
- 备库损坏，需要重新构建

### 7.2 前置条件

- 在备集群 **node0** 执行；
- 集群模式仅支持全量 BUILD，不支持 `INCREMENT`、`REPAIR`；
- 实例处于 `NOMOUNT`；
- `INSTANCE_ID=0`；
- `ENABLE_DUAL_CLUSTER=TRUE`；
- `REPL_ADDR`、`REPL_PORT`、`REPL_TRUST_HOST`、`PRIMARY_REPL_ADDR` 已加载；
- `PRIMARY_REPL_ADDR` 指向当前主集群 reform master；
- 备集群有两个节点时，S1 的 `ogracd` 保持停止；
- 已确认目标存储，BUILD 会覆盖备集群数据；
- 已有数据库文件的目标，先按第 7.5 节清理，再启动到 `NOMOUNT`；
- 并行刷盘时，BUILD 期间及归档日志交接完成前不得清理归档日志；
- 主集群正常；另一备节点的安装、配置、存储和 CMS 已准备好，但其 `ogracd` 在 BUILD 完成前保持停止。

如果当前保护模式是 `MAXIMIZE PROTECTION`，先把保护模式降到 `MAXIMIZE PERFORMANCE`，否则可能无法 `DEFER` 最后一个 SYNC 目的端。BUILD 完成并恢复复制后，再按 5.4 节升回。

### 7.3 首次 BUILD 流程

1. P0、P1 配置临时目的端，指向 S0，并保持 `DEFER`：

   ```sql
   -- P0、P1 分别执行
   ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';
   ALTER SYSTEM SET ARCHIVE_DEST_2='service=<S0_IP>:19700';
   ```

2. 确认主集群当前 reform master，记录其节点、IP 和复制端口，不能默认是 P0。

   停止 S0 数据库后，编辑 S0 的配置文件：

   ```text
   <data>/cfg/ogracd.ini
   ```

   设置：

   ```properties
   REPL_ADDR = <S0_IP>
   REPL_PORT = 19700
   REPL_TRUST_HOST = <P0_IP>,<P1_IP>
   PRIMARY_REPL_ADDR = <当前主集群_reform_master_IP>:19600
   ```

   当前 master 为 P0 时填 `<P0_IP>:19600`，为 P1 时填 `<P1_IP>:19600`。依据当前集群状态及最近一次成功 reform 的日志确认 master；无法确认时停止 BUILD 准备，不按节点编号推断。

   配置完成后按部署流程启动 S0 到 `NOMOUNT`：

   ```bash
   ogracd nomount -D <data> &
   ```

   S1 保持停止。

3. S0 手工检查：

   ```sql
   SELECT INSTANCE_ID, STATUS FROM SYS.DV_INSTANCE;

   SELECT NAME, VALUE, RUNTIME_VALUE
   FROM SYS.DV_PARAMETERS
   WHERE NAME IN ('ENABLE_DUAL_CLUSTER', 'REPL_ADDR', 'REPL_PORT',
                  'REPL_TRUST_HOST', 'PRIMARY_REPL_ADDR');

   SELECT NAME, VALUE, RUNTIME_VALUE
   FROM SYS.DV_PARAMETERS
   WHERE NAME IN ('ARCHIVE_DEST_2', 'ARCHIVE_DEST_STATE_2');
   ```

   确认：

   - `INSTANCE_ID=0`
   - `STATUS=NOMOUNT`
   - `ENABLE_DUAL_CLUSTER=TRUE`
   - `PRIMARY_REPL_ADDR` 指向当前 master
   - `REPL_ADDR`、`REPL_PORT`、`REPL_TRUST_HOST` 与现场一致
   - 配置文件中的显式参数已加载到运行值

4. 在 S0 以数据库 OS 用户通过 `ogsql / as sysdba` 执行 BUILD：

   ```sql
   BUILD STANDBY DATABASE PARALLELISM 4;
   ```

5. 在另一终端观察本次 BUILD 输出和新增日志，检测到本次基线标记（不能使用历史日志中的同名标记）：

   ```text
   build baseline ctrl fields
   ```

   日志观察示例：

   ```bash
   tail -n 0 -F <LOG_HOME>/run/ogracd.rlog
   ```

   检测到标记后，立即在 P0、P1 分别执行：

   ```sql
   ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';
   ```

   建议在 BUILD SQL 返回前完成。BUILD 终端继续运行，操作者须提前准备好 P0、P1 的执行终端。

6. BUILD 成功后，确认 S0：

   ```sql
   SELECT STATUS, OPEN_STATUS, DATABASE_ROLE
   FROM SYS.DV_DATABASE;
   ```

   期望：

   ```text
   STATUS=OPEN
   OPEN_STATUS=READ ONLY
   DATABASE_ROLE=PHYSICAL_STANDBY
   ```

7. 手工通过 CMS 启动 S1：

   ```bash
   cms res -start db -node 1
   cms stat -res db
   ```

8. S1 就绪后，P1 切换正式路由到 S1：

   ```sql
   -- 仅在 P1 执行
   ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='DEFER';
   ALTER SYSTEM SET ARCHIVE_DEST_2='service=<S1_IP>:19700 SYNC AFFIRM';
   ALTER SYSTEM SET ARCHIVE_DEST_STATE_2='ENABLE';
   ```

9. 验证节点一一对应的复制：

   - P0 发送到 S0
   - P1 发送到 S1
   - 按第 4.1 或 4.2 节核对两路复制状态

### 7.4 BUILD 失败处理

- 前置检查失败：按 SQL 查询结果修正；
- 基线标记未出现：检查 `ogracd.rlog` 和 BUILD SQL 输出，不要假设传输已启用；
- SQL 超时：结果未知，先查 `SYS.DV_INSTANCE`、`SYS.DV_DATABASE`、`SYS.DV_STANDBYS`；
- 本地未核对到只读备库：不要启动 S1；
- S1 未 ONLINE：查 CMS 和 S1 日志。

BUILD 失败后，先定位原因并确认原任务已经结束。SQL 超时或连接中断时，核对数据库状态和本次运行日志，确认实际结果。决定重新全量构建后，按第 7.5 节清理目标，再从第 7.3 节开始执行。

BUILD 过程日志至少保留：

- BUILD SQL 终端输出；
- `<LOG_HOME>/run/ogracd.rlog`；
- CMS 启动 `db` 资源的输出。

### 7.5 重新 BUILD 前清理

以下场景按放弃原 BUILD、重新全量构建处理：

- BUILD 成功后，需要再次重建备集群。
- BUILD 失败或中断后，决定重新发起构建。
- Failover 后，原主集群作为新备集群加入。

1. 保存目标集群的配置、数据库文件清单和排障日志，确认旧数据允许删除。Failover 后的原主保持业务入口隔离。
2. 在当前主集群暂停发往重建目标的各源日志传输。最大保护模式下需要停用最后一个同步目的端时，先按第 5.5 节调整保护模式。
3. 停止重建目标两个节点的数据库实例，确认原 BUILD 已结束，CMS 不会自动拉起数据库。保持 DSS 服务可用。
4. 以数据库 OS 用户，在目标集群一个节点核对 DSS 存储和文件清单。同一套共享存储清理一次。以下卷组名称按实际配置替换，有子目录时逐层查看：

   ```bash
   # 核对控制文件路径
   grep 'CONTROL_FILES' <data>/cfg/ogracd.ini

   # 查看数据、redo 和归档文件
   dsscmd ls -p +vg1
   dsscmd ls -p +vg2
   dsscmd ls -p +vg3
   ```

5. 按清单删除目标旧控制文件、数据文件和 redo 文件，包括上次失败 BUILD 的残留文件。删除前，逐一核对清单中的控制文件路径与目标库的 `CONTROL_FILES` 配置是否一致。旧归档按留存要求备份后清理。每条删除命令填写已核对的完整文件路径：

   ```bash
   dsscmd rm -p '+vg1/<旧控制文件或数据文件名>'
   dsscmd rm -p '+vg2/<旧redo文件名>'
   dsscmd rm -p '+vg3/<旧归档目录>/<旧归档文件名>'
   ```

   也可使用以下脚本批量清理。**脚本会删除 `dirs` 中所有直属普通文件，各目录须由本次重建目标独占。** 按实际配置调整路径。

   在 Bash 终端复制整段脚本执行。目录和 `.recycle` 保留，需清理的子目录加入 `dirs`。列目录、解析或删除失败时，脚本立即停止。

   ```bash
   (
   set -euo pipefail
   dirs=(+vg1 +vg2 +vg3/archive)
   files=()

   # 全部目录读取成功后再开始删除
   for dir in "${dirs[@]}"; do
       listing=$(LC_ALL=C dsscmd ls -p "$dir")
       names=$(printf '%s\n' "$listing" | awk '
           $1 == "-" {
               if (NF != 8) {
                   print "无法解析 DSS 文件行，请核对 ls 输出格式" > "/dev/stderr"
                   exit 1
               }
               print $6
           }')
       while IFS= read -r name; do
           [ -z "$name" ] && continue
           files+=("${dir%/}/$name")
       done <<< "$names"
   done

   for path in "${files[@]}"; do
       printf '删除 %s\n' "$path"
       dsscmd rm -p "$path"
   done
   printf '已删除 %s 个文件\n' "${#files[@]}"
   )
   ```

   仅清理清单中已确认属于重建目标的数据库文件。保留 DSS 卷组、系统目录和 CMS/GCC 文件，无需格式化 LUN 或重新创建卷组。

6. 登录重建目标 node0，将 `data_dir` 替换为该节点实际数据目录，删除旧 BUILD 进度文件：

   ```bash
   (
       set -euo pipefail
       data_dir='<data>'
       if [ ! -f "$data_dir/cfg/ogracd.ini" ]; then
           printf '数据目录无效，请检查 data_dir\n' >&2
           exit 1
       fi
       rm -f -- "$data_dir/bak_process_file"
       test ! -e "$data_dir/bak_process_file"
       printf '旧 BUILD 进度文件已清理\n'
   )
   ```

7. 查询清理过的 DSS 目录。以下命令按实际路径调整，有子目录时逐层检查：

   ```bash
   dsscmd ls -p +vg1
   dsscmd ls -p +vg2
   dsscmd ls -p +vg3/archive
   ```

   各查询应成功返回，按清理方式验收：

   - 批量清理后，`dirs` 中各目录应无以 `-` 开头的普通文件行，`.recycle` 和子目录保留。
   - 按指定文件清理后，确认目标旧文件均已消失，其他保留文件与清理前清单一致。
   - 归档需查询 `+vg3/archive` 内部，确认旧归档已清空。

8. 验证通过后，从第 7.3 节第 1 步开始执行，按该流程配置并启动目标 node0。node1 保持停库，待 node0 构建成功并作为只读物理备库打开后再启动。

---

## 8. Switchover

### 8.1 适用场景

计划内主备切换的常见场景包括：

- 机房维护
- 硬件升级
- 版本升级
- 演练

### 8.2 前置条件

通过 `SELECT STATUS FROM SYS.DV_INSTANCE;` 核对实例状态，通过 `cms stat` 和最近一次 reform 日志确认成员及 reform 状态。

- 执行实例必须处于 `OPEN / PHYSICAL_STANDBY`，未启用 RAFT；不能在 `NOMOUNT` 或 `MOUNT` 状态提交切换；
- 备集群当前 reform 已完成、成员视图稳定；节点正在加入、退出或 master 变化时，待集群稳定后重新检查；
- 没有其他 BUILD、Switchover、Failover 正在执行；上次切换结果不明、提升失败或仍在回放收尾时，先核对各节点角色和日志并完成恢复，不直接重试；
- 备集群当前在线成员均已完成 BUILD，处于 `OPEN / PHYSICAL_STANDBY`；

- 主备复制已追平；
- 已通过 `cms stat` 确认备集群 `db` 资源当前的 `REFORMER` 节点，且连接的是该节点的数据库实例；
- 备库 `SWITCHOVER_STATUS=TO PRIMARY`；
- 业务已停止写入或已摘流；
- 没有 BUILD、Failover 在执行；
- 已确认目标集群具备接管条件、应用入口切换方案已准备；目标此时仍为只读备库，切换成功后再验证新主可写并恢复业务。

### 8.3 执行

Switchover 必须在备集群当前的 reform master 执行。先以数据库用户通过 `cms stat` 查看 `db` 资源的 `REFORMER` 节点，再连接该节点的数据库实例。执行前确认：

```sql
SELECT STATUS, DATABASE_ROLE, DATABASE_CONDITION, SWITCHOVER_STATUS
FROM SYS.DV_DATABASE;
```

确认 `STATUS=OPEN`、`DATABASE_ROLE=PHYSICAL_STANDBY`、`SWITCHOVER_STATUS=TO PRIMARY`。复制进度和集群状态按第 8.2 节单独核对。

在 reform master 节点执行：

```sql
ALTER DATABASE SWITCHOVER;
```

执行后核对本地角色变为 `PRIMARY`。

### 8.4 切换后操作

1. 确认新主集群两个节点：

   ```sql
   SELECT DATABASE_ROLE, STATUS, OPEN_STATUS, DATABASE_CONDITION
   FROM SYS.DV_DATABASE;
   ```

   需要是 `PRIMARY / OPEN / READ WRITE`。

2. 确认原主集群两个节点：

   需要是 `PHYSICAL_STANDBY / OPEN / READ ONLY`。

3. 配置反向复制：

   - 如果新主仍是 `MAXIMIZE PROTECTION`，先降到 `MAXIMIZE PERFORMANCE`，避免无法 `DEFER` 最后一个 SYNC 目的端；
   - 在新主节点上配置 `ARCHIVE_DEST_2` 指向新备节点；
   - 每个源只能有一个活动目的端；
   - 先 `DEFER`，改目的端，再 `ENABLE`；
   - 确认新主发送流为 `SHIFTING`、新备对应 RFS 为 `STREAMING`，日志追平后按需恢复保护模式。

4. 切换应用入口：

   - VIP/DNS
   - 负载均衡
   - 连接串
   - 应用写入

5. 验证：

   - 新主两路发送流 `SHIFTING`
   - 新备两路 RFS `STREAMING`
   - 延迟收敛
   - 业务读写正常

### 8.5 注意

- 手工 Switchover 完成后，按第 8.4 节配置反向复制；
- 如果 `SWITCHOVER_STATUS` 不是 `TO PRIMARY`，不要执行；
- Switchover 失败时不要直接 Failover，先查状态和日志；
- SQL 超时、连接中断或本地角色核对失败时，操作结果可能未知。保持业务停写，在两集群各可访问节点查询角色并检查数据库/CMS 日志，确认实际角色和切换进度；未查明前不重复提交切换，不自动转为 Failover；
- 原主未全部成为只读备库、角色不一致或反向复制未恢复时，不开放业务写入口，先处理异常。

---

## 9. Failover

### 9.1 适用场景

主集群整体不可用，无法完成计划内 Switchover。

### 9.2 前置条件

通过 `SELECT STATUS FROM SYS.DV_INSTANCE;` 核对实例状态，通过 `cms stat` 和最近一次 reform 日志确认成员及 reform 状态。`FORCE` 允许 redo 流仍连接时提升备库，执行前仍须满足以下条件。

- 执行实例必须处于 `OPEN / PHYSICAL_STANDBY`，未启用 RAFT；不能在 `NOMOUNT` 或 `MOUNT` 状态提交切换；
- 备集群当前 reform 已完成、成员视图稳定；节点正在加入、退出或 master 变化时，待集群稳定后重新检查；
- 没有其他 BUILD、Switchover、Failover 正在执行；上次切换结果不明、提升失败或仍在回放收尾时，先核对各节点角色和日志并完成恢复，不直接重试；
- 已通过 `cms stat` 确认备集群 `db` 资源当前的 `REFORMER` 节点，普通 Failover 和 `FAILOVER FORCE` 均须连接该节点的数据库实例执行；
- 普通 Failover 要求 redo 接收流均已断开；已评估并接受可能的数据丢失；

- 旧主集群确认不可达；
- **旧主集群已完成外部隔离**；
- 确认不会出现双主写入；
- 备集群至少一个节点可用；
- 在交互式终端执行。

### 9.3 外部隔离

至少确认：

- 业务入口：VIP/DNS/负载均衡/防火墙已摘除旧主；
- 主机：旧主已下电，或通过 BMC/虚拟化平台隔离；
- 存储：旧主对共享 LUN/DSS 无写权限；
- 集群：旧主已失去 CMS/quorum/lease；
- 监控：旧主无心跳、无写入、无业务连接；
- 记录：确认人、时间、依据。

普通 Failover 适用于旧主不可达且 redo 流已断开的场景。如果普通 Failover 因 redo 流仍连接而被拒绝，按 9.5 节评估 `FORCE`；任何情况下 `FORCE` 都不能代替外部隔离。

### 9.4 普通 Failover

先以数据库 OS 用户执行 `cms stat`，确认备集群 `db` 资源当前的 `REFORMER` 节点，再连接该节点的数据库实例执行一次。普通 Failover 和 `FAILOVER FORCE` 均要求在备集群当前 reform master 执行。执行前先确认本地状态和角色：

```sql
SELECT STATUS, DATABASE_ROLE, DATABASE_CONDITION
FROM SYS.DV_DATABASE;
```

要求实例处于 `OPEN`、`DATABASE_ROLE=PHYSICAL_STANDBY`，并确认旧主已完成外部隔离。

在 reform master 节点执行：

```sql
ALTER DATABASE FAILOVER;
```

执行后核对本地角色变为 `PRIMARY`。

### 9.5 强制 Failover（FORCE）

**适用场景**

只有同时满足以下条件时才考虑：

- 旧主集群确认不可达，且已完成 9.3 节外部隔离；
- 备库 `DATABASE_ROLE=PHYSICAL_STANDBY`；
- 普通 `ALTER DATABASE FAILOVER` 被拒绝，提示仍有 redo 流连接或无法确认旧主断开；
- 现场已明确接受可能丢失更多未确认 redo 的后果。

**执行步骤**

1. 再次确认旧主外部隔离：业务入口、主机、存储、CMS/quorum 均已隔离，旧主没有写入路径。

2. 以数据库 OS 用户执行 `cms stat`，确认备集群 `db` 资源当前的 `REFORMER` 节点，连接该节点的数据库实例查询；`FORCE` 同样要求在当前 reform master 执行：

   ```sql
   SELECT STATUS, DATABASE_ROLE, DATABASE_CONDITION, FAILOVER_STATUS
   FROM SYS.DV_DATABASE;
   ```

   要求本地实例处于 `OPEN`、角色为 `PHYSICAL_STANDBY`，并保存查询结果作为变更记录。 `FAILOVER_STATUS=TO PRIMARY` 表示当前角色为非主库，旧主隔离和集群稳定性需单独核实。

3. 确认外部隔离和现场决策，确认该节点仍是备集群当前 reform master 后，以数据库 OS 用户通过 `ogsql / as sysdba` 连接该实例，执行一次：

   ```sql
   ALTER DATABASE FAILOVER FORCE;
   ```

   不要在两个备节点同时执行。

4. 执行后核对本地角色：

   ```sql
   SELECT DATABASE_ROLE, STATUS, OPEN_STATUS, DATABASE_CONDITION
   FROM SYS.DV_DATABASE;
   ```

   期望提升节点变为 `PRIMARY / OPEN / READ WRITE`。

**风险与约束**

- 执行 `FORCE` 前，先完成旧主隔离（确保原主集群不能再接受业务写入，避免两个集群同时被写，可能造成数据分叉），确认旧主已无法接受业务写入。
- 强制提升可能在部分已接收日志尚未完成回放时继续执行，因此可能丢失数据。执行前应明确可接受的数据丢失范围，不能承诺零丢失。
- 执行超时或连接中断时，结果可能未知；保持旧主隔离和业务停写，在两集群查询角色及日志，确认前不要重复执行。
- 旧主不得直接回切；必须保持隔离，按第 10 节全量 BUILD 重建为新备。
- 只有在普通 Failover 不可用且现场明确接受风险时才使用；不能把 `FORCE` 作为常规切换步骤。

### 9.6 切换后

1. 确认提升节点为 `PRIMARY / OPEN / READ WRITE`；
2. 启动或确认新主集群另一个节点，逐节点核对角色、状态及 CMS 资源；
3. 检查新主保护模式和目的端配置。旧主重建前，记录当前无异地备库保护。若最大保护模式阻碍业务恢复，按故障恢复方案选择临时保护模式并记录降级情况。
4. 确认旧主仍被隔离、业务入口唯一指向新主，并接受当前无异地副本保护的状态后，再恢复业务；
5. 旧主按第 10 节全量 BUILD 重建为新备后，才验收两路复制流并恢复目标保护模式。

SQL 超时、连接中断或角色核对失败时，保持旧主隔离和业务停写，检查新主候选集群各节点角色及日志。未确认实际提升结果前，不在另一个节点重复执行 Failover。

### 9.7 RPO

- `SYNC + AFFIRM` 且切换前已确认的日志，丢失窗口最小；
- `ASYNC` 或最大可用降级期间，存在已提交日志尚未获得远端持久化确认的丢失窗口；当前 `SYNC NOAFFIRM` 接收端仍走持久化后 ACK 路径，不能因其名称就推断已确认日志尚未落盘；
- 普通 Failover 和 `FAILOVER FORCE` 均不能仅凭日志已接收或落盘就承诺 RPO=0。存在未回放日志或日志缺口时，普通 Failover 也可能丢失数据。

---

## 10. 旧主隔离与重建

### 10.1 为什么不能直接回切

Failover 后旧主可能仍然认为自己是主库。如果网络恢复后直接接入：

```text
旧主继续接受写
新主也在接受写
→ 双主
→ 数据分叉
```

### 10.2 重建步骤

下列“新主”是 Failover 后承载业务的集群，“重建目标”是原主集群。按第 7.3 节完整 BUILD 时序执行，节点和端口替换为切换后的实际值。

原主已有数据库文件，启动 `NOMOUNT` 前须完成第 7.5 节的清理，包括旧数据库文件和本地 BUILD 进度文件。清理目标为原主自己的存储，业务入口保持隔离。

1. 保留原主业务入口隔离，停止原主两个节点数据库，确认 CMS 不会将其按旧主状态自动拉起；重建目标 node1 在 BUILD 完成前保持停止。
2. 确认重建目标使用原主自己的存储，与新主底层 LUN 分离；确认允许覆盖原主数据，保存配置及排障所需日志。
3. 在业务入口仍隔离、旧主数据库已停止的条件下，受控恢复重建所需的主机、CMS/DSS、目标存储访问和复制网络；只允许重建所需访问，不恢复旧业务写入口，不让旧主以原 PRIMARY 状态重新 OPEN。
4. 停库状态下配置重建目标：两个节点的 `ENABLE_DUAL_CLUSTER=TRUE`、本机 `REPL_ADDR`/`REPL_PORT` 和面向新主的 `REPL_TRUST_HOST`；node0 的 `PRIMARY_REPL_ADDR` 指向新主当前 reform master。
5. 检查新主保护模式，需要时先降为 `MAXIMIZE PERFORMANCE`。新主各源节点的临时目的端指向重建目标 node0，保持 `DEFER`，其他候选目的端不得同时活动。
6. 仅将重建目标 node0 按部署流程启动到 `NOMOUNT`，手工检查：`INSTANCE_ID=0`、`STATUS=NOMOUNT`、`ENABLE_DUAL_CLUSTER=TRUE`、复制参数已加载；人工确认 node1 停止、目标存储和源 master 地址正确。
7. 在重建目标 node0 执行全量 BUILD。出现本次 `build baseline ctrl fields` 标记后，立即在新主各源节点启用临时目的端，建议在 BUILD SQL 返回前完成，命令和观察方式见第 7.3 节。
8. BUILD 成功且 node0 已核对为只读物理备库后，手工通过 CMS 启动 node1：

   ```bash
   cms res -start db -node 1
   cms stat -res db
   ```

9. node1 就绪后按第 6 节恢复节点一一对应的复制路由，确保每源仅一个活动接收者；验收两路复制、延迟和数据一致性，再恢复目标保护模式。原主作为新备运行，业务入口保持指向新主。

集群模式下 `INCREMENT`、`REPAIR` 不支持，旧主重建使用全量 BUILD。

---

## 11. 常见故障处理

| 现象 | 可能原因 | 处理 |
|---|---|---|
| RFS 长期 `CONNECTED` | 主库空闲、没有新 redo；链路尚未就绪 | 核对发送流实际目标和复制日志；产生少量写入后再看是否 `STREAMING` |
| RFS `NEED_REPAIR` | 归档缺口、日志缺失、源身份变化 | 查缺口；必要时全量 BUILD，不要跳过缺口 |
| 并行刷盘下重连后复制进度停滞 | 续传所需的在线日志已被复用，且相应归档日志不可用 | 通过 `SYS.DV_PARA_REPL_LANES` 检查各分组的持久化进度，确认续传所需的归档日志是否可用 |
| `FLUSH_LAG` 持续增大 | 网络抖动、备库 IO 慢、主库写入过高 | 查网络、备库磁盘、RFS 日志；必要时降级保护模式 |
| `MAXIMIZE PROTECTION` 无法 `DEFER` | 最后一个 SYNC 目的端 | 先降为 `PERFORMANCE`/`AVAILABILITY`，改完再升回 |
| `ARCHIVE_DEST` in use | 目的端仍 `ENABLE` | 先 `DEFER`，再改 `ARCHIVE_DEST_n` |
| `SWITCHOVER_STATUS` 不是 `TO PRIMARY` | 当前数据库角色不是物理备库 | 核对连接的实例和 `DATABASE_ROLE`，确认已连接备集群当前 reform master |
| BUILD 未出现基线标记 | 日志路径不对、BUILD 早期失败 | 查 `ogracd.rlog` 和 BUILD SQL 输出 |
| S1 未 ONLINE | CMS 资源、S1 启动失败 | `cms stat -res db`、查 S1 日志、手工 `cms res -start db -node 1` |
| 旧主仍可写 | 外部隔离未完成 | 立即隔离；不要在新主恢复写业务 |
| 同一源多个目的端同时 `ENABLE` | 未按候选路由配置 | 保留所需的一个 `ENABLE`，其余按需设为 `ALTERNATE` 或 `DEFER`，并核对实际接收者 |

---

## 12. 操作清单与禁止项

本清单中的两路复制要求适用于主备各两个节点、日志一一对应的拓扑的计划变更。首次 BUILD、多节点汇聚、Failover 故障现场和旧主重建按第 3.2、7、9、10 节调整验收项。Failover 后尚未重建新备时，应记录无异地副本保护，不能勾选“两路复制正常”。

### 12.1 变更前

- [ ] 确认当前主备角色
- [ ] 按第 4 节核对各源的复制状态
- [ ] 确认延迟可接受
- [ ] 记录当前 `ARCHIVE_DEST_n`、`STATE_n`、保护模式
- [ ] 确认没有 BUILD/Switchover/Failover 在执行
- [ ] 通知应用方
- [ ] 准备回退方案

### 12.2 变更中

- [ ] BUILD、Switchover、Failover 一次只做一个操作
- [ ] 先 `DEFER`，再改目的端，再 `ENABLE`
- [ ] 变更后逐源核对主库的发送目标和备库的接收来源是否与新路由一致
- [ ] 记录每一步输出

### 12.3 变更后

- [ ] 主库两路发送流正常
- [ ] 备库对应 RFS 正常
- [ ] 延迟收敛
- [ ] 数据一致性抽查
- [ ] 应用读写正常
- [ ] 更新操作记录

### 12.4 禁止项

- 禁止在旧主未隔离时执行 Failover 并恢复写业务
- 禁止 BUILD、Switchover、Failover 并发
- 禁止直接修改正在 `ENABLE` 的 `ARCHIVE_DEST_n`
- 禁止仅凭 `SYNC + NOAFFIRM` 配置判定 RPO=0，应核对各源保护模式、实际确认状态及切换时的日志完整性
- 禁止跳过 `NEED_REPAIR` 缺口
- 禁止旧主 Failover 后直接回切，必须先重建

---

## 13. 附录

### 13.1 常用手工命令

查询角色和复制状态：

```sql
SELECT DATABASE_ROLE, DATABASE_CONDITION, SWITCHOVER_STATUS
FROM SYS.DV_REPL_STATUS;

SELECT * FROM SYS.DV_ARCHIVE_DEST_STATUS;
SELECT * FROM SYS.DV_HA_SYNC_INFO;
SELECT * FROM SYS.DV_STANDBYS;
```

BUILD：

```sql
BUILD STANDBY DATABASE PARALLELISM 4;
```

Switchover：

```sql
ALTER DATABASE SWITCHOVER;
```

Failover：

```sql
ALTER DATABASE FAILOVER;
```

CMS：

```bash
cms node -list
cms stat -res db
cms res -start db -node 1
cms res -stop db -node 1
```

### 13.2 常用 SQL

```sql
-- 角色、状态、保护模式
SELECT DATABASE_ROLE, DATABASE_CONDITION, SWITCHOVER_STATUS, PROTECTION_MODE
FROM SYS.DV_DATABASE;

-- 目的端
SELECT * FROM SYS.DV_ARCHIVE_DEST_STATUS;

-- 主库发送流
SELECT * FROM SYS.DV_HA_SYNC_INFO;

-- 备库接收/回放
SELECT * FROM SYS.DV_STANDBYS;

-- 参数
SELECT NAME, VALUE, RUNTIME_VALUE
FROM SYS.DV_PARAMETERS
WHERE NAME LIKE 'ARCHIVE_DEST%'
   OR NAME LIKE 'REPL_%'
   OR NAME IN ('ENABLE_DUAL_CLUSTER', 'PRIMARY_REPL_ADDR',
               'RCY_NODE_READ_BUF_SIZE', 'DTC_RCY_PARAL_BUF_LIST_SIZE');
```

### 13.3 CMS 常用命令

```bash
cms node -list
cms stat -res db
cms res -start db -node 1
cms res -stop db -node 1
```

CMS 命令按现场权限执行。
