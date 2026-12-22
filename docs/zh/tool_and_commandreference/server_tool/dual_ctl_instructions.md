# dual_ctl 使用说明

`dual_ctl` 是 oGRAC 双集群的本地运维工具。

参数设置、状态查询及切换 SQL 针对本地实例；需要逐节点配置和检查时，应分别登录对应节点执行 `dual_ctl`。`build` 是例外：本地 BUILD 成功并核对为只读备库后，工具会通过 CMS 尝试启动本集群 node1，执行前须确认该节点已准备好且允许启动。

示例中的 `<P0_IP>`、`<P1_IP>`、`<S0_IP>`、`<S1_IP>`、`<DB_OS_USER>`、`<DUAL_CTL_DIR>`、`<OGDB_DATA_PATH>`、`<OGRAC_DATA_ROOT_PATH>` 为占位符，按现场实际值替换。

## 术语约定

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

## 1. 适用场景

主备切换命令适用于串行刷盘双集群。其他操作的适用范围见[双集群操作说明](../../characteristic_description/dual_cluster_description/dual_cluster_operations_guide.md#刷盘模式与适用范围)。

| 命令 | 作用 | 是否修改环境 |
|---|---|---|
| `stat` | 查询本地实例、数据库角色、发送流/接收流/回放状态 | 否 |
| `check` | 检查数据目录、配置、`ogsql`、SQL 连通性和角色 | 否 |
| `show-params` | 对比双集群参数的配置值、运行值、生效方式和生效状态 | 否 |
| `set-params` | 设置本地实例的双集群参数 | 是 |
| `build` | 在备集群 node0 执行全量 BUILD，成功后通过 CMS 拉起 node1 | 是 |
| `switchover` | 在本地物理备库提交 `ALTER DATABASE SWITCHOVER` | 是 |
| `failover` | 在本地物理备库提交 `ALTER DATABASE FAILOVER` | 是 |
| `help` | 查看全部功能，或查看指定命令的参数和示例 | 否 |

---

## 2. 运行前准备

### 2.1 使用数据库操作系统用户

不要用 root 执行：

```bash
su - <DB_OS_USER>
```

如果以 root 运行，工具会直接报错：

```text
错误：请以数据库操作系统用户运行 dual_ctl
```

### 2.2 加载数据库用户环境

工具的数据目录按以下顺序确定：

1. 命令行 `-D/--data-dir`
2. 环境变量 `OGDB_DATA`
3. `OGRAC_DATA_ROOT/local/ograc/tmp/data`

示例：

```bash
export OGDB_DATA=<OGDB_DATA_PATH>
```

或：

```bash
export OGRAC_DATA_ROOT=<OGRAC_DATA_ROOT_PATH>
```

也可以每次显式指定：

```bash
./dual_ctl -D <OGDB_DATA_PATH> stat
```

数据目录必须是**绝对路径**，且目录存在。

### 2.3 确认 ogsql 和 cms 可用

`dual_ctl` 会按以下顺序查找 `ogsql` 和 `cms`：

1. `dual_ctl` 同目录
2. `PATH`

检查：

```bash
which ogsql
which cms
```

如果找不到，把 `ogsql`、`cms` 放到 `dual_ctl` 同目录，或加入 `PATH`。

### 2.4 进入工具目录

```bash
cd <DUAL_CTL_DIR>
```

---

## 3. 命令总览

```text
dual_ctl [-D DATA_DIR] 命令 ...

命令：
  stat          查询本地实例、数据库角色和复制状态
  check         只读检查本地数据目录、配置、SQL 连通性和角色
  show-params   查看双集群相关参数的配置值、运行值、生效方式和生效状态
  set-params    设置本地实例的双集群参数
  build         在本地备集群 node0 执行 BUILD STANDBY DATABASE
  switchover    在本地物理备库提交 ALTER DATABASE SWITCHOVER
  failover      在本地物理备库提交 ALTER DATABASE FAILOVER
  help          查看功能、命令参数和用法示例
```

### 3.1 help

查看全部命令：

```bash
./dual_ctl help
```

查看指定命令的参数和示例：

```bash
./dual_ctl help set-params
./dual_ctl help build
./dual_ctl help switchover
```

`help` 不需要数据目录、实例环境或数据库角色，适合在操作前确认参数。

退出码：

| 退出码 | 含义 |
|---|---|
| `0` | 命令流程正常结束；Switchover/Failover 仍须人工核对最终角色及集群状态，见第 9、10 节 |
| `1` | 执行失败或前置条件不满足 |
| `2` | 命令行参数无效 |

---

## 4. stat：查看本地状态

### 4.1 基本用法

```bash
./dual_ctl stat
```

### 4.2 串行刷盘输出示例

#### 主库节点

主库节点会显示：

```text
---------------- 实例 ----------------
INSTANCE_ID
INSTANCE_NAME
STATUS
STARTUP_TIME

---------------- 数据库 ----------------
OPEN_STATUS
LOG_MODE
DATABASE_ROLE
DATABASE_CONDITION
SWITCHOVER_STATUS

---------------- 发送流 ----------------
THREAD#
STATUS
LOCAL_HOST
ROLE_VALID
NET_MODE
PEER_HOST
PEER_PORT
LOCAL_SEND_POINT
PEER_FLUSH_POINT
PEER_CONTFLUSH_POINT
PEER_BUILDING
LOCAL_LFN
LOCAL_LSN
PEER_LFN
PEER_LSN
FLUSH_LAG
REPLAY_LAG

---------------- 归档目标（DEST_2/DEST_3） ----------------
DEST_NAME
STATUS
DESTINATION
```

重点看：

- `DATABASE_ROLE` 是否为 `PRIMARY`
- `STATUS` 是否为 `STREAMING`
- `NET_MODE` 是 `SYNC` 还是 `ASYNC`
- `FLUSH_LAG`、`REPLAY_LAG` 是否收敛
- `DEST_2/DEST_3` 是否符合当前拓扑

#### 备库节点

备库节点会显示：

```text
---------------- 接收流（RFS） ----------------
NODE_ID
STATUS
PRIMARY_CURR_POINT
FLUSH_POINT

---------------- 回放（MRP） ----------------
STATUS
REPLAY_POINT
REPLAY_LSN
```

重点看：

- 每个 `NODE_ID` 是否有对应 RFS
- RFS 是否为 `STREAMING`
- `PRIMARY_CURR_POINT` 和 `FLUSH_POINT` 是否推进
- MRP 是否为 `OPEN`，`REPLAY_POINT` 是否推进

### 4.3 并行刷盘输出说明

在主、备节点分别执行 `dual_ctl stat`，先查看并行复制源状态，再按日志分组检查各通道的复制进度。状态判读见[并行刷盘巡检步骤](../../characteristic_description/dual_cluster_description/dual_cluster_operations_guide.md#42-并行刷盘)。

### 4.4 特殊情况

实例 `NOMOUNT`：

```text
数据库角色 : 暂不可查询（实例处于 NOMOUNT）
复制状态   : 暂不可查询（实例处于 NOMOUNT）
```

实例停库：

```text
本地实例状态 : 停库（未发现该数据目录的 ogracd 进程）
```

`stat` 在停库场景返回 `0`，不视为命令失败。

---

## 5. check：只读检查

### 5.1 基本检查

```bash
./dual_ctl check
```

检查项：

- 数据目录是否存在、可访问
- `cfg/ogracd.ini` 是否存在、可读
- `ogsql` 是否可用
- 本地 SQL 是否连通
- 本地实例 ID、状态
- 数据库角色、状态、`SWITCHOVER_STATUS`

最后输出：

```text
[检查结果] 全部通过
[提示] check 通过只代表本节点通过
```

### 5.2 BUILD 前置检查

```bash
./dual_ctl check --for build
```

在基本检查之外，还会检查：

- `INSTANCE_ID=0`
- `STATUS=NOMOUNT`
- `ENABLE_DUAL_CLUSTER=TRUE`
- `REPL_ADDR` 合法
- `REPL_PORT` 合法
- `REPL_TRUST_HOST` 合法
- `PRIMARY_REPL_ADDR` 合法
- `cfg/ogracd.ini` 中显式配置的复制参数已加载到运行值

注意：

- 只检查本地节点；
- 不检查主集群是否可达；
- 不检查另一备节点是否已停止；
- 这些需要按现场流程人工确认。

---

## 6. show-params：查看参数

```bash
./dual_ctl show-params
```

输出列：

| 列 | 含义 |
|---|---|
| 参数名称 | 双集群参数名 |
| 配置值 | `cfg/ogracd.ini` 中的值；没有则显示“使用默认值” |
| 运行值 | `SYS.DV_PARAMETERS.RUNTIME_VALUE` |
| 生效方式 | 需重启实例 / 无需重启 |
| 生效状态 | 已生效 / 配置尚未生效 / 使用默认值 / 未知 |

注意：

- `show-params` 会列出 `ARCHIVE_DEST_1` 至 `ARCHIVE_DEST_10` 及对应的 `ARCHIVE_DEST_STATE_n`，表会比较长；
- `stat` 仍然只展示 `DEST_2/DEST_3`，其他槽位请用 `show-params` 或 SQL 查看。

重点判断：

- **配置值 ≠ 运行值**：参数已写入配置，但还没重启或还没加载。
- **运行值不可用**：实例停库、SQL 查询失败，或该参数没有返回运行值。NOMOUNT 下可查询参数运行值，`check --for build` 正是基于这些值检查。
- **使用默认值**：配置文件中没有显式配置。
- **已生效**：显式配置值与运行值比较后一致，不检查重启记录，也不证明参数取值正确。`ENABLE_DUAL_CLUSTER` 两者均为 `FALSE` 时也显示“已生效”，必须另外确认运行值为 `TRUE`。

示例：

```text
参数名称                 配置值                  运行值                  生效方式      生效状态
REPL_PORT                19600                   19600                   需重启实例    已生效
ARCHIVE_DEST_2           service=<S0_IP>:19700  同左                 无需重启      已生效
```

---

## 7. set-params：设置参数

### 7.1 基本语法

```bash
./dual_ctl set-params [--role primary|standby] KEY=VALUE [KEY=VALUE ...]
```

注意：

- 参数名会转成大写；
- 值两端的单引号/双引号会被去掉；
- 一次可以设置多个参数，在线时逐项串行执行；中途失败会停止后续设置，已成功项不会自动回滚；
- 设置顺序由工具控制，所有 `ARCHIVE_DEST_STATE_n` 会先执行。

### 7.2 参数表

| 参数 | 适用角色 | 生效方式 | 说明 |
|---|---|---|---|
| `ENABLE_DUAL_CLUSTER` | 主/备 | 重启 | `TRUE/FALSE` |
| `PARA_LOG_DUAL_CLUSTER_CHANNELS` | 主/备 | 重启 | 0～24，默认 0，控制并行刷盘时发送端的 redo 复制通道数 |
| `REPL_ADDR` | 主/备 | 重启 | 本机复制监听地址，IP 列表 |
| `REPL_PORT` | 主/备 | 重启 | 1024–65535 |
| `REPL_TRUST_HOST` | 主/备 | 立即 | 允许的复制对端 IP 列表 |
| `PRIMARY_REPL_ADDR` | 仅备集群 node0 | 重启 | 主集群 reform master 的 `host:port` |
| `RCY_NODE_READ_BUF_SIZE` | 主/备 | 重启 | 2–10 |
| `DTC_RCY_PARAL_BUF_LIST_SIZE` | 主/备 | 重启 | 2–8192，且必须是 2 的幂 |
| `REPL_WAIT_TIMEOUT` | 主/备 | 立即 | 3–4294967295 |
| `_RCY_PAGE_PARALLEL` | 主/备配置，备端回放使用 | 重启 | 0 表示关闭，1 表示开启。并行刷盘双集群仅支持 0 |
| `LOG_REPLAY_PROCESSES` | 主/备 | 重启 | 双集群 1–512；未开启双集群时数据库上限 128 |
| `_RCY_PP_PARSERS` | 主/备配置，备端回放使用 | 在线更新 | 1–16；解析线程数在下次启动页级并行回放时采用 |
| `ARCHIVE_DEST_n` | 仅主库 | 立即 | `n=1–10`；`location=path` 或 `service=host:port [属性]` |
| `ARCHIVE_DEST_STATE_n` | 仅主库 | 立即 | `n=1–10`；`ENABLE/DEFER/ALTERNATE` |

说明：

- 表中“立即”及“在线更新”指通过受支持的在线 SQL 修改；直接编辑配置文件不会更新运行值，停库后编辑的参数在下次启动时加载。`set-params` 不会自动重启数据库实例，重启 CMS 或 DSS 也不能代替数据库实例重启。
- `REPL_ADDR`、`REPL_PORT` 在本工具中按重启参数处理，在线使用 `SCOPE=PFILE` 保存。搭建指南中的 `ALTER SYSTEM SET REPLICATION ON 'host:port'` 是专门在线更新复制监听的另一种操作，不能据此认为 `dual_ctl set-params REPL_ADDR=... REPL_PORT=...` 也会立即更新监听。
- 双集群通常使用 `ARCHIVE_DEST_2` 和 `ARCHIVE_DEST_3`；
- 工具支持 `ARCHIVE_DEST_1` 至 `ARCHIVE_DEST_10`；
- `ARCHIVE_DEST_1` 常被本地归档使用，修改前先确认用途；
- 归档目的地参数仅限主库；`PRIMARY_REPL_ADDR` 仅限备集群 node0。

#### 回放参数的版本与配置要求

执行 `dual_ctl help set-params` 确认支持的参数。列表中没有上述参数时，使用数据库支持的 SQL，或停库后编辑配置文件。以下开启页级并行回放的示例仅适用于串行刷盘双集群。

```bash
./dual_ctl set-params \
  _RCY_PAGE_PARALLEL=1 \
  LOG_REPLAY_PROCESSES=256 \
  _RCY_PP_PARSERS=4
./dual_ctl show-params
```

页级并行回放要求 `LOG_REPLAY_PROCESSES > 1`，开启后备库拒绝普通用户读服务，不应再按可对外查询的只读备库验收。修改 `_RCY_PP_PARSERS` 不会立即重建正在运行的解析线程，新的线程数在下次启动页级并行回放时采用。

### 7.3 在线实例

实例 `OPEN` 时：

- 无需重启的参数：`ALTER SYSTEM SET ... SCOPE=BOTH`，立即生效；
- 需要重启的参数：`ALTER SYSTEM SET ... SCOPE=PFILE`，保存到配置，重启后生效。

工具会分别提示：

```text
[已生效] REPL_TRUST_HOST = ...
[已保存] REPL_PORT = ...（重启实例后生效）
```

### 7.4 停库实例

实例停止时，工具会原子更新：

```text
<data>/cfg/ogracd.ini
```

参数在下次启动时生效。

### 7.5 NOMOUNT 实例

`NOMOUNT` 状态下 `set-params` 会拒绝：

```text
实例处于 NOMOUNT，请先按部署流程停库后再设置参数
```

如果 BUILD 需要 `NOMOUNT`，应先把参数设置好并重启到 `NOMOUNT`。

### 7.6 设置 ARCHIVE_DEST_n

`ARCHIVE_DEST_n` 支持 `n=1–10`，值可以是：

- `location=path`
- `service=host:port [属性]`

其中 `[属性]` 会原样保留，由数据库校验完整语法，例如：

- `SYNC AFFIRM`
- `SYNC NOAFFIRM`
- `ASYNC`

修改任意 `ARCHIVE_DEST_n` 时，必须在**同一批参数**中把对应的状态置为 `DEFER`：

```bash
./dual_ctl set-params --role primary \
  ARCHIVE_DEST_STATE_3=DEFER \
  "ARCHIVE_DEST_3=service=<S1_IP>:19700 SYNC AFFIRM"
```

注意：

- 值里有空格，必须用引号包住整个 `KEY=VALUE`；
- 不要只写 `ARCHIVE_DEST_3=...` 而不带 `ARCHIVE_DEST_STATE_3=DEFER`；
- 工具会先执行所有 `ARCHIVE_DEST_STATE_n`，再改目的地。

设置完成后再单独启用：

```bash
./dual_ctl set-params --role primary ARCHIVE_DEST_STATE_3=ENABLE
```

如果缺少 `DEFER`，会报：

```text
修改 ARCHIVE_DEST_3 时须在同一批参数中设置 ARCHIVE_DEST_STATE_3=DEFER
```

本地归档示例：

```bash
./dual_ctl set-params --role primary \
  ARCHIVE_DEST_STATE_1=DEFER \
  "ARCHIVE_DEST_1=location=/archivelog"
```

注意：

- 归档目的地参数仅限主库；
- `ARCHIVE_DEST_1` 常被本地归档使用，修改前先确认用途；
- 双集群通常只改 `ARCHIVE_DEST_2`、`ARCHIVE_DEST_3`；
- 数据库会对 `SYNC/AFFIRM/NOAFFIRM` 等属性做最终校验，非法组合会在 SQL 执行时失败。

### 7.7 设置 PRIMARY_REPL_ADDR

`PRIMARY_REPL_ADDR` 只能在**备集群 node0** 设置：

```bash
./dual_ctl set-params --role standby \
  PRIMARY_REPL_ADDR=<P0_IP>:19600
```

工具会检查：

- 本地角色必须是 `PHYSICAL_STANDBY`
- `INSTANCE_ID` 必须为 `0`

在 node1 设置会报：

```text
PRIMARY_REPL_ADDR 只能在备集群 node0 设置
```

该参数需要重启实例生效。

### 7.8 角色确认

`set-params` 会尝试自动查询本地角色。

如果本地角色无法确认，而参数又是主库/备库专属参数，需要显式指定：

```bash
./dual_ctl set-params --role primary ...
./dual_ctl set-params --role standby ...
```

如果 `--role` 与本地实际角色不一致，工具会拒绝执行。

### 7.9 示例

主库 P0：

```bash
./dual_ctl set-params --role primary \
  REPL_ADDR=<P0_IP> \
  REPL_PORT=19600 \
  REPL_TRUST_HOST=<S0_IP>,<S1_IP>
```

主库 P1：

```bash
./dual_ctl set-params --role primary \
  REPL_ADDR=<P1_IP> \
  REPL_PORT=19600 \
  REPL_TRUST_HOST=<S0_IP>,<S1_IP>
```

备库 S0：

```bash
./dual_ctl set-params --role standby \
  PRIMARY_REPL_ADDR=<P0_IP>:19600
```

主库 P1 把 `ARCHIVE_DEST_3` 指向 S1，并配置同步确认：

```bash
./dual_ctl set-params --role primary \
  ARCHIVE_DEST_STATE_3=DEFER \
  "ARCHIVE_DEST_3=service=<S1_IP>:19700 SYNC AFFIRM"
./dual_ctl set-params --role primary ARCHIVE_DEST_STATE_3=ENABLE
```

设置后复核：

```bash
./dual_ctl show-params
```

---

## 8. build：全量 BUILD

### 8.1 运行位置

`build` 只能在**备集群 node0（S0）**执行。

### 8.2 前置条件

- 以数据库 OS 用户运行；
- 本地实例是 `NOMOUNT`；
- `INSTANCE_ID=0`；
- `ENABLE_DUAL_CLUSTER=TRUE`；
- `REPL_ADDR`、`REPL_PORT`、`REPL_TRUST_HOST`、`PRIMARY_REPL_ADDR` 已加载；
- `PRIMARY_REPL_ADDR` 指向当前主集群 reform master；
- 备集群有两个节点时，S1 的 `ogracd` 保持停止；
- 已确认备集群目标存储，BUILD 会覆盖目标数据；
- 主集群和另一备节点已按现场流程准备好。

> BUILD 前不要把备用目的端 `ARCHIVE_DEST_STATE_3` 设为 `ALTERNATE`。BUILD 期间 S1 未启动，候选路由可能触发探测/切换，干扰 BUILD，甚至导致 BUILD 失败。候选路由应在 BUILD 成功、S1 正常 ONLINE 后再配置。

先执行：

```bash
./dual_ctl check --for build
```

### 8.3 执行

```bash
./dual_ctl build --parallelism 4
```

参数：

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--parallelism` | `4` | BUILD 并行度，1–16。并行刷盘时，redo 复制通道数由主节点的 `PARA_LOG_DUAL_CLUSTER_CHANNELS` 单独控制 |
| `--timeout` | `86400` | 等待 BUILD SQL 返回的秒数，0 表示不超时 |
| `--verify-timeout` | `120` | BUILD 返回后核对本地备库状态的秒数 |
| `--s1-timeout` | `600` | 等待 S1 db 资源 ONLINE 的秒数 |
| `--yes` | 无 | 跳过交互确认 |

未指定 `--parallelism` 时，`dual_ctl build` 的默认并行度为 4。指定该参数后，工具按指定的并行度执行。使用 `--yes` 可跳过交互确认。直接执行 SQL 语句 `BUILD STANDBY DATABASE;` 时，默认并行度为 1。

### 8.4 BUILD 流程

1. 做本地 BUILD 前置检查；
2. 提交：

   ```sql
   BUILD STANDBY DATABASE PARALLELISM 4;
   ```

3. 同时观察 SQL 输出和 `ogracd.rlog`，等待基线标记：

   ```text
   build baseline ctrl fields
   ```

4. 检测到标记后，工具会提示到**主集群发送节点**执行：

   ```bash
   ./dual_ctl set-params --role primary ARCHIVE_DEST_STATE_2=ENABLE
   ```

   - 在每个发送日志的主库节点分别执行；
   - 本文两个主节点的示例中，P0、P1 都要执行；
   - 看到本次基线标记后及时启用传输，保持 BUILD 会话运行；待 BUILD 成功、本地备库正常只读打开后再继续后续操作。

5. BUILD SQL 成功后，核对本地是否为：

   ```text
   STATUS=OPEN
   OPEN_STATUS=READ ONLY
   DATABASE_ROLE=PHYSICAL_STANDBY
   ```

6. 如果本集群存在 node1，工具会自动执行：

   ```bash
   cms res -start db -node 1
   ```

   并轮询 `cms stat -res db`，等待 S1 的 db 资源 `ONLINE`。

   CMS `ONLINE` 仅是资源状态，不等同于已验证 S1 的数据库角色、只读打开状态和复制监听。到 S1 查询 `SYS.DV_DATABASE`，确认 `OPEN / READ ONLY / PHYSICAL_STANDBY`，并确认复制端口可达后，才能将 P1 的日志路由切到 S1。若工具无法确认 CMS 中是否存在 node1，会跳过自动启动并打印提示，需要人工确认后处理。

### 8.5 日志

BUILD 日志写入：

```text
<data>/log/dual_ctl/build_<时间>_<pid>.log
```

同时有构建锁：

```text
<data>/log/dual_ctl/build.lock
```

避免同一节点并发执行 BUILD。

### 8.6 失败处理

- 前置检查失败：按输出修正，不要直接重试；
- BUILD SQL 失败：查看 BUILD 日志和 `ogracd.rlog`；
- 未及时启用主库传输：先确认 BUILD 结果；若本地备库已正常只读打开，启用后检查接收流、日志缺口和追赶状态；若 BUILD 未成功，不要直接启动另一备节点；
- 等待超时：SQL 结果未知，先用 `dual_ctl stat` 核对本地状态；
- 未检测到基线标记：确认 `ogracd.rlog` 路径和 BUILD 输出，不要假设传输已启用；
- 本地未核对到只读备库：不会自动启动 S1，先 `dual_ctl stat` 确认；
- S1 未 ONLINE：到 S1 本机执行 `dual_ctl stat`，必要时手工：

  ```bash
  cms res -start db -node 1
  ```

---

## 9. switchover：计划内切换

### 9.1 运行位置

在**备集群当前 reform master 的本地物理备库实例**执行。先以数据库 OS 用户通过 `cms stat` 确认 `db` 资源的 `REFORMER` 节点，再到该节点运行工具；reform master 不固定为 node0。提交前若 master 变化，应到新的 master 重新检查。

### 9.2 前置条件

- 主备集群均采用串行刷盘；
- 执行实例必须处于 `OPEN / PHYSICAL_STANDBY`，未启用 RAFT；不能在 `NOMOUNT` 或 `MOUNT` 状态提交切换；
- 备集群当前 reform 已完成、成员视图稳定；节点正在加入、退出或 master 变化时，待集群稳定后重新检查；
- 没有其他 BUILD、Switchover、Failover 正在执行；上次切换结果不明、提升失败或仍在回放收尾时，先核对各节点角色和日志并完成恢复，不直接重试；
- 本地角色是 `PHYSICAL_STANDBY`；
- `SWITCHOVER_STATUS=TO PRIMARY`；
- 主备复制已追平，现场确认可以切换；
- 备集群当前在线成员均已完成 BUILD，处于 `OPEN / PHYSICAL_STANDBY`。

检查：

```bash
./dual_ctl stat
```

### 9.3 执行

```bash
./dual_ctl switchover
```

跳过确认：

```bash
./dual_ctl switchover --yes
```

工具会：

1. 检查本地角色和 `SWITCHOVER_STATUS`；
2. 提交：

   ```sql
   ALTER DATABASE SWITCHOVER;
   ```

3. 轮询本地角色，期望变为 `PRIMARY`。

### 9.4 注意

- 工具只检查本地角色及 `SWITCHOVER_STATUS`，不会代替人工确认 reform master、成员稳定性及所有源的复制水位；这些条件仍须按操作说明核对。
- 当前实现提交 SQL 后核对本地角色，默认等待 60 秒；未核对到 `PRIMARY` 时会打印提示，但命令仍可能返回 0。不能仅凭退出码判断整个集群切换完成，应逐节点核对角色和打开状态，复制恢复后再开放业务。
- `switchover` 只负责提交切换和核对本地角色；
- 不会自动配置反向复制；
- 切换后需要按现场流程重新配置 `ARCHIVE_DEST_2`、`ARCHIVE_DEST_STATE_2` 和反向流；
- 如果 `SWITCHOVER_STATUS` 不是 `TO PRIMARY`，工具会拒绝执行。

---

## 10. failover：故障切换

### 10.1 运行位置

在**备集群当前 reform master 的本地物理备库实例**执行。先以数据库 OS 用户通过 `cms stat` 确认 `db` 资源的 `REFORMER` 节点，再到该节点运行工具；reform master 不固定为 node0。提交前若 master 变化，应到新的 master 重新检查。

### 10.2 前置条件

- 主备集群均采用串行刷盘；
- 执行实例必须处于 `OPEN / PHYSICAL_STANDBY`，未启用 RAFT；不能在 `NOMOUNT` 或 `MOUNT` 状态提交切换；
- 备集群当前 reform 已完成、成员视图稳定；节点正在加入、退出或 master 变化时，待集群稳定后重新检查；
- 没有其他 BUILD、Switchover、Failover 正在执行；上次切换结果不明、提升失败或仍在回放收尾时，先核对各节点角色和日志并完成恢复，不直接重试；
- 本地角色是 `PHYSICAL_STANDBY`；
- **旧主集群已完成外部隔离**；
- 确认不会出现双主写入；
- 普通 Failover 要求 redo 接收流均已断开；已评估并接受可能的数据丢失；
- 必须在交互式终端执行。

### 10.3 执行

```bash
./dual_ctl failover
```

工具会：

1. 打印本地角色和告警；
2. 要求输入：

   ```text
   确认旧主集群已隔离后，输入 FAILOVER 继续：
   ```

3. 输入 `FAILOVER` 后提交：

   ```sql
   ALTER DATABASE FAILOVER;
   ```

4. 轮询本地角色，期望变为 `PRIMARY`。

### 10.4 注意

- 工具提交的是普通 `ALTER DATABASE FAILOVER`，没有 `--force` 选项。若需评估 `FAILOVER FORCE`，按《双集群操作说明》第 9.5 节手工执行，并遵守相同的 reform master、实例状态和外部隔离要求。
- 工具不会代替人工确认 reform master、成员稳定性和旧主隔离是否完成。提交 SQL 后默认等待 60 秒核对本地角色；未核对到 `PRIMARY` 时会打印提示，但命令仍可能返回 0。必须逐节点核对实际角色和打开状态，不能仅凭退出码恢复业务。
- `failover` 没有 `--yes`，必须在 TTY 中显式输入 `FAILOVER`；
- 不会自动隔离旧主，也不会自动重建旧主；
- 旧主恢复时必须按现场流程隔离后重新 BUILD；
- 非交互式执行会报：

  ```text
  failover 需要在交互式终端中显式确认
  ```

---

## 11. 主备集群各两个节点的典型操作顺序

以下以主集群 P0/P1、备集群 S0/S1 为例。四个节点均须完成[双集群搭建指南](../../characteristic_description/dual_cluster_description/dual_cluster_setup_guide.md)中的前置准备，包括并行刷盘时对同步目的端的配置要求。先在四个实例的 `cfg/ogracd.ini` 设置文本 `ENABLE_DUAL_CLUSTER = TRUE`；主节点重启后核对运行值，备节点在 NOMOUNT 启动前配置完成。

### 11.1 主集群配置复制监听

P0：

```bash
./dual_ctl set-params --role primary \
  REPL_ADDR=<P0_IP> \
  REPL_PORT=19600 \
  REPL_TRUST_HOST=<S0_IP>,<S1_IP>
```

P1：

```bash
./dual_ctl set-params --role primary \
  REPL_ADDR=<P1_IP> \
  REPL_PORT=19600 \
  REPL_TRUST_HOST=<S0_IP>,<S1_IP>
```

其中 `REPL_ADDR`、`REPL_PORT` 是重启生效参数，工具仅保存配置；`REPL_TRUST_HOST` 在本例的在线实例上立即生效并保存。按现场流程重启对应数据库实例后，分别执行 `dual_ctl show-params` 核对运行值，并检查实际监听端口，再进入下一步。

### 11.2 主集群配置临时目的端

P0、P1 都先指向 S0：

```bash
./dual_ctl set-params --role primary \
  ARCHIVE_DEST_STATE_2=DEFER \
  ARCHIVE_DEST_2=service=<S0_IP>:19700
```

以同步落盘保护为目标时，推荐显式配置 `SYNC AFFIRM`，给完整目的端值加引号：

```bash
./dual_ctl set-params --role primary \
  ARCHIVE_DEST_STATE_2=DEFER \
  "ARCHIVE_DEST_2=service=<S0_IP>:19700 SYNC AFFIRM"
```

提交是否等待远端确认，还须结合保护模式和各源实际状态判断；最大性能模式下，即使配置 `SYNC AFFIRM`，提交也不等待远端确认。在本指南一源一路、`QUORUM_ANY=0` 的拓扑下，当前接收端对 AFFIRM 和 NOAFFIRM 均在持久化处理后 ACK；其他条件相同且需要同步等待时，`SYNC NOAFFIRM` 与 `SYNC AFFIRM` 都等待唯一备端，没有提前 ACK 的性能收益。完整说明见[《双集群操作说明》第 5 节](../../characteristic_description/dual_cluster_description/dual_cluster_operations_guide.md#5-复制模式配置)。

BUILD 基线完成后再启用：

```bash
./dual_ctl set-params --role primary ARCHIVE_DEST_STATE_2=ENABLE
```

### 11.3 备集群配置并启动 S0 到 NOMOUNT

先停止 S0、S1 数据库，确认 CMS 不会提前拉起 S1。DSS、CMS 保持可用。在 S0 设置：

```bash
./dual_ctl set-params --role standby \
  ENABLE_DUAL_CLUSTER=TRUE \
  REPL_ADDR=<S0_IP> \
  REPL_PORT=19700 \
  REPL_TRUST_HOST=<P0_IP>,<P1_IP> \
  PRIMARY_REPL_ADDR=<当前主集群_reform_master_IP>:19600
```

在 S1 设置：

```bash
./dual_ctl set-params --role standby \
  ENABLE_DUAL_CLUSTER=TRUE \
  REPL_ADDR=<S1_IP> \
  REPL_PORT=19700 \
  REPL_TRUST_HOST=<P0_IP>,<P1_IP>
```

依据当前集群状态和成功 reform 日志确认 master，不能默认是 P0。仅在 S0 以数据库 OS 用户按部署流程启动：

```bash
ogracd nomount -D <OGDB_DATA_PATH> &
```

确认 `INSTANCE_ID=0`、`STATUS=NOMOUNT`，参数已随启动加载；S1 的 `ogracd` 保持停止，再执行下一节。

### 11.4 BUILD

在 S0：

```bash
./dual_ctl check --for build
./dual_ctl build --parallelism 4
```

检测到基线标记后，在 P0、P1 分别执行：

```bash
./dual_ctl set-params --role primary ARCHIVE_DEST_STATE_2=ENABLE
```

BUILD 成功后，工具自动启动 S1。

### 11.5 切换 P1 到 S1

仅 P1：

```bash
./dual_ctl set-params --role primary \
  ARCHIVE_DEST_STATE_2=DEFER \
  ARCHIVE_DEST_2=service=<S1_IP>:19700
./dual_ctl set-params --role primary ARCHIVE_DEST_STATE_2=ENABLE
```

P0 保持指向 S0。

### 11.6 验证

P0、P1：

```bash
./dual_ctl stat
```

S0、S1：

```bash
./dual_ctl stat
```

按[日常巡检](../../characteristic_description/dual_cluster_description/dual_cluster_operations_guide.md#4-日常巡检)中对应刷盘模式的步骤，逐源核对两路复制状态、回放进度及数据一致性。

---

## 12. 常见问题

### 12.1 以 root 运行被拒绝

```text
错误：请以数据库操作系统用户运行 dual_ctl
```

处理：

```bash
su - <DB_OS_USER>
```

### 12.2 找不到数据目录

```text
请加载数据库用户环境，设置 OGDB_DATA 或 OGRAC_DATA_ROOT，或用 -D 指定数据目录
```

处理：

```bash
export OGDB_DATA=<OGDB_DATA_PATH>
```

或：

```bash
./dual_ctl -D <OGDB_DATA_PATH> stat
```

### 12.3 找不到 ogsql / cms

```text
找不到 ogsql
找不到 cms
```

处理：

```bash
which ogsql
which cms
```

把两个二进制放到 `dual_ctl` 同目录，或加入 `PATH`。

### 12.4 无法确认本地角色

```text
无法确认本地数据库角色，请显式指定 --role primary 或 --role standby
```

处理：

```bash
./dual_ctl set-params --role primary ...
```

或：

```bash
./dual_ctl set-params --role standby ...
```

### 12.5 修改 ARCHIVE_DEST_n 被拒绝

```text
修改 ARCHIVE_DEST_3 时须在同一批参数中设置 ARCHIVE_DEST_STATE_3=DEFER
```

处理：

```bash
./dual_ctl set-params --role primary \
  ARCHIVE_DEST_STATE_3=DEFER \
  "ARCHIVE_DEST_3=service=<S1_IP>:19700 SYNC AFFIRM"
```

### 12.6 PRIMARY_REPL_ADDR 设置失败

```text
PRIMARY_REPL_ADDR 只能在备集群 node0 设置
```

确认：

- 当前节点是备集群 node0；
- `INSTANCE_ID=0`；
- 不要在 S1 上设置。

### 12.7 NOMOUNT 下不能 set-params

```text
实例处于 NOMOUNT，请先按部署流程停库后再设置参数
```

处理：

1. 停库；
2. 用停库模式设置参数；
3. 启动到 `NOMOUNT`；
4. 再执行 `check --for build` / `build`。

### 12.8 BUILD 目标不是 NOMOUNT

```text
BUILD 目标必须处于 NOMOUNT 且本地 SQL 可用
```

确认：

```bash
./dual_ctl stat
```

实例必须是 `NOMOUNT`，且 `INSTANCE_ID=0`。

### 12.9 SWITCHOVER_STATUS 不满足

```text
SWITCHOVER_STATUS 为 ...，当前不满足切换条件
```

处理：

- 检查主备复制是否追平；
- 检查 `DV_REPL_STATUS`；
- 等状态变为 `TO PRIMARY` 再切换。

### 12.10 failover 无法确认

```text
failover 需要在交互式终端中显式确认
```

处理：

- 直接在终端执行，不要放在后台或管道中；
- 输入 `FAILOVER` 才会继续。

---

## 13. 安全注意事项

1. `build` 会覆盖备集群目标数据，执行前确认目标存储和节点身份。
2. `failover` 可能导致双主写入，必须先完成旧主外部隔离。
3. `switchover` 不会自动配置反向复制，切换后要按现场流程补路由。
4. 重启生效参数不会自动重启实例，需要按部署流程操作。
5. 不要把 `dual_ctl` 当远程批量工具；它只操作本地实例。
6. 生产操作前先在低峰窗口执行 `stat`、`check`、`show-params`，确认现状。
