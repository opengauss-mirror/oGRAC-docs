# GUC参数

## **_INDEX_BUFFER_SIZE**

**参数描述**  
用于存储索引热点页（当前主要指B树索引根节点页面）只读副本的全局缓存。该缓存旨在减少对高并发访问索引页的争用，从而提升系统并发性能。

**取值范围**

- 最小值：`16K` （16,384 字节）
  
- 最大值：`32T` （35,184,372,088,832 字节）
  
- 单位：字节
  
**默认值**  
`8M` （8,388,608 字节）

## **_OPT_CBO_STAT_SAMPLING_LEVEL**

**参数描述**
设置动态采样等级，用于优化器收集统计信息。该参数决定了优化器在缺失统计信息或统计信息过时的情况下生成执行计划时，是否采用动态采样以及采样的比率大小。

**取值范围**

- 整数

- 最小值：`0`，表示关闭动态采样功能。

- 最大值：`9`

**默认值**
`0`

## **_PREFETCH_ROWS**

**参数描述**  
设置在数据检索过程中，系统提前预读取到缓存中的行数。

**取值范围**

- 整数
  
- 最小值：`1`
  
- 最大值：`2^32 - 1`
  
**默认值**  
`100`

## **CHECKPOINT_PERIOD**

**参数描述**  
设置系统执行两次checkpoint之间的最大时间间隔。当达到此预设的时间间隔时，将自动触发一次checkpoint。

**特性**

- **别名**：`CHECKPOINT_TIMEOUT`（不建议修改）。

**取值范围**

- 整数，单位：秒
  
- 最小值：`1` 
  
- 最大值：`2^32 - 1` 
  
**默认值**  
`300` 

## **CHECKPOINT_PAGES**

**参数描述**  
设定触发checkpoint的脏页数量阈值。当数据库缓冲区中的脏页数量达到此设定值时，将自动触发一次checkpoint。

**特性**

- **别名**：`CHECKPOINT_INTERVAL`（不建议修改）。

**取值范围**

- 整数，单位：页
  
- 最小值：`1` 
  
- 最大值：`2^32 - 1` 
  
**默认值**  
`100,000` 

## **REACTOR_THREADS**

**参数描述**  
设置用于处理I/O侦听的线程数量。这些线程负责接收并分发来自客户端的连接请求和网络数据包。

**配置建议**

- **推荐值**：`OPTIMIZED_WORKER_THREADS / 50`。
  
- **风险提示**：
  
  1. 设置过大会额外消耗CPU、内存及线程资源。在系统资源不足时，可能导致数据库运行异常。
    
  2. 设置值不允许大于Agent线程的总数。
    
**取值范围**  
[1, 10000]

**默认值**  
`1`

## **OPTIMIZED_WORKER_THREADS**

**参数描述**  
设置数据库最优工作线程的数量。此参数决定了系统在会话与线程之间是采用**绑定模式**还是**分离模式**。

**工作模式**

- 当会话数 > OPTIMIZED_WORKER_THREADS，系统切换为会话和线程分离模式，否则为绑定模式。
  
**与 MAX_WORKER_THREADS 的关系**

1. **启动时**：若配置文件中 `OPTIMIZED_WORKER_THREADS > MAX_WORKER_THREADS`，则自动将 `MAX_WORKER_THREADS` 调整为与本参数值相等。
  
2. **启动后**：
  
    - 可在线将其设置为小于或等于当前 `MAX_WORKER_THREADS`的任意值。
      
    - 若尝试设置为大于当前 `MAX_WORKER_THREADS` 的值，系统将报错。
    
3. **重启后**：`MAX_WORKER_THREADS` 将保持原值，不会因本参数的修改而改变。
  
**配置建议与约束**

- **最大值上限**：不建议超过 `SESSIONS` 参数的配置值，否则会造成线程资源闲置浪费。
  
- **资源消耗**：
  
  - 每个工作线程约占用 **0.5 M+** 的内存。
    
  - 设置过大会显著增加 CPU 和内存开销，在资源不足时可能导致数据库异常。
    
- **绝对上限**：因受安全函数内存限制（传入内存上限为2G），本参数最大值为 **10000**。
  
**取值范围**  
[2, 10000]

**默认值**  
`100`

## **MAX_WORKER_THREADS**

**参数描述**  
设置数据库工作线程池的最大容量。

**与 OPTIMIZED_WORKER_THREADS 的关系**

1. **数值关系**：本参数值**必须大于或等于** `OPTIMIZED_WORKER_THREADS`。若尝试将其设置为小于当前 `OPTIMIZED_WORKER_THREADS` 的值，系统将报错。
  
2. **线程扩展**：当活跃会话数超过 `OPTIMIZED_WORKER_THREADS` 时，工作线程数可以从最优值继续扩展，直到达到本参数设定的**最大值**。即可额外扩展的线程数为 `MAX_WORKER_THREADS - OPTIMIZED_WORKER_THREADS`。
  
**配置建议与约束**

- **最大值参考**：`OPTIMIZED_WORKER_THREADS` 不建议超过 `SESSIONS` 参数的配置值，否则会造成线程资源浪费。
  
- **资源消耗**：
  
  - 每个工作线程约占用 **0.5 M+** 的内存。
    
  - 设置过大会显著增加 CPU 和线程管理开销，在资源不足时可能导致数据库异常。
    
- **绝对上限**：受系统安全函数内存限制，本参数最大值为 **10000**。
  
**取值范围**  
[2, 10000]

**默认值**  
`100`

## **STATS_LEVEL**

**参数描述**  
控制是否收集并统计对表进行的DML（数据操作语言）操作信息。

**特性**

- **别名**：`STATISTICS_LEVEL`（不建议修改）。

**取值范围与行为**

| 取值  | 含义与行为 |
|  |  |
| **TYPICAL** 或 **ALL** | 启用表监控（Table-monitoring）。<br>• 系统将收集对表执行的DML操作的统计信息。<br>• 收集到的统计信息会在约 15分钟后展示在系统表 `SYS_DML_STATS`中。 |
| **BASIC** | 禁用Table-monitoring。<br>• 不收集上述DML操作统计信息。 |

**默认值**  
`TYPICAL`

## use\_bison\_parser<a name="use_bison_parser"></a>

**参数说明**：是否使用Bison解析器解析普通SQL语句。

该参数设置后立即生效，请参考[配置数据库系统参数](../database_administration_guide/basic_management_of_database_system/configuring_the_database_system.md#配置数据库系统参数)中对应设置方法进行设置。

**取值范围**：布尔型

- `true`表示使用Bison解析器。
- `false`表示使用原生解析器。
- `on`/`off`仅在Bison解析器已启用时可用于设置该参数。

**默认值**：false

>[!NOTE]说明
>
>普通SQL语句中，以f/d结尾的浮点数字面量由该参数控制。

### **BUF_POOL_NUM**

**参数描述**  
设置数据缓冲区（data buffer）的分区数量。

**取值范围**  
[0, 1024]

**默认值**  
`0`

**特殊说明**

- 当该参数**未配置**或**显式设置为 `0`** 时，系统会根据 `DATA_BUFFER_SIZE` 的实际值**自动计算并调整**一个合理的分区数。

## `BUFFER_PAGE_CLEAN_PERIOD`

**参数说明**：控制 Page Clean 定时任务的执行间隔（单位：秒）。  
Page Clean 是一种快速清理 Buffer 中脏页的机制。在常规业务场景中，通常无需启用该定时任务，脏页清理可由 Buffer 淘汰机制自动触发。但在如 TPC-C、Sysbench 等持续高负载的性能测试场景中，若磁盘 I/O 能力较强，可开启此定时任务以加速脏页刷盘。

**取值范围**：整数，[0, 2³² − 1]  
**默认值**：0（表示不启用定时清理）

## `INTERCONNECT_CHANNEL_NUM`

**参数说明**：配置内部通信（MES）连接通道的数量。  
**取值范围**：整数，[1, 32]  
**默认值**：4

## `LOG_BUFFER_COUNT`

**参数说明**：设置 Log Buffer 的数量。  
**取值范围**：整数，(0, 16]  
**默认值**：4  

## `LOG_BUFFER_SIZE`

**参数说明**：定义每个 Log Buffer 的大小，用于缓存 REDO 日志。  
适当增大该值有助于提升数据写入性能，应根据实际可用内存进行调整。

**取值范围**：整数，[1M, 128M]（单位：字节）  
**默认值**：4M  

## `TIMED_STATS`（别名：`TIMED_STATISTICS`，不推荐使用）

**参数说明**：控制是否收集与时间相关的统计信息。  

- **TRUE**：收集并存储时间相关的统计信息（可查询 `DV_SYS_STATS` 动态视图或跟踪文件）  
- **FALSE**：所有时间相关统计值置为 0  

**默认值**：TRUE

## `SQL_STAT`

**参数说明**：控制 SQL 性能统计视图的开关，参数说明范围为整个数据库实例。  

- **TRUE**：开启 SQL 性能统计  
- **FALSE**：关闭 SQL 性能统计  

**默认值**：TRUE

## `MES_ELAPSED_SWITCH`

**参数说明**：是否启用 MES 内部通信的时延统计功能。  

- **TRUE**：开启时延统计  
- **FALSE**：关闭时延统计  

**默认值**：FALSE

## `SESSIONS`

**参数说明**：设置数据库实例中并发会话（Session）的最大数量。实际运行时的并发会话数不得超过此值。

### 会话组成说明

- **系统预留会话**：
  - 固定 32 个：用于内部任务（如资源回收、Checkpoint 等）
  - `PARALLEL_MAX_THREADS` 个：用于 SQL 并行执行框架
- **EMERG 用户会话**：数量由 `SUPER_USER_RESERVED_SESSIONS` 参数控制
- **普通用户会话**：
  - 至少需配置 1 个，否则数据库无法启动
  - **未开启并行回放时**：  
    普通用户会话数 = `SESSIONS − 32 − PARALLEL_MAX_THREADS − SUPER_USER_RESERVED_SESSIONS`
  - **开启并行回放时（仅备机）**：  
    可用会话数 = `SESSIONS − 32 − PARALLEL_MAX_THREADS − SUPER_USER_RESERVED_SESSIONS − LOG_REPLAY_PROCESSES − REPLAY_PRELOAD_PROCESSES`  
    （主机行为与未开启并行回放时一致）

### 配置建议

- 一般建议设为 `OPTIMIZED_WORKER_THREADS × 1.2`
- 在 DN 节点上，建议 `SESSIONS < OPTIMIZED_WORKER_THREADS`

### 修改生效方式

- **立即生效**：新值 ≥ 初始值 `init_count` 且 ≤ `1.5 × init_count`
- **需重启生效**：新值 < `init_count` 或 > `1.5 × init_count`（但 ≤ 16320）  
  > 其中 `init_count` 为数据库启动时的 `SESSIONS` 值。系统默认预留 50% 的扩容空间用于动态调整，因此实时调整仅支持扩容，不支持缩容。

### 注意事项

1. 修改 `SUPER_USER_RESERVED_SESSIONS` 后需重启生效。
2. 调整 `SESSIONS` 前，请确保 `_MAX_RM_COUNT` 满足约束条件。
3. 若 `SESSIONS > 13600`，则 `_MAX_RM_COUNT` 必须为 64 的倍数、大于 `SESSIONS`，建议设为 16320。

**取值范围**：整数，  
下限 = `33 + PARALLEL_MAX_THREADS + SUPER_USER_RESERVED_SESSIONS`，  
上限 = 16320  
**默认值**：200  

## **USE_RBP**

**参数描述**  
RBP 总开关。开启后，数据库可与 RBPS 配合保存和读取恢复所需页面，用于缩短实例或节点故障后的恢复时间。

默认关闭：未部署 RBPS 或不需要恢复加速时，关闭该能力可以避免引入额外资源开销。

**取值范围**

- `TRUE`：启用 RBP。
- `FALSE`：关闭 RBP。

**默认值**  
`FALSE`

**生效方式**  
重启生效。

**配置建议**

- 未部署 RBPS 或只进行普通恢复时，保持默认值。
- 需要使用 RBPS 进行恢复加速时，所有相关数据库节点均应设置为 `TRUE`，并确认 RBPS 服务已部署且网络可达。

## **RBP_FOR_RECOVERY**

**参数描述**  
控制恢复阶段是否允许使用 RBP 加速。该参数需要与 `USE_RBP=TRUE` 同时成立；当 RBPS 可用且满足恢复条件时，数据库可使用 RBPS 中的页面缩短恢复时间。

默认开启：用户显式开启 RBP 后，通常希望恢复阶段直接使用加速能力；同时保留独立开关，便于临时关闭恢复加速。

**取值范围**

- `TRUE`：恢复阶段允许使用 RBP。
- `FALSE`：恢复阶段不使用 RBP。

**默认值**  
`TRUE`

**生效方式**  
重启生效。

**配置建议**

- 常规恢复加速场景保持默认值。
- 需要临时关闭 RBP 恢复加速时，可设置为 `FALSE` 后重启实例。

## **RBP_IP**

**参数描述**  
配置数据库连接 RBPS 的目标地址列表，最多可配置 8 个 IPv4 地址。

在两节点 DTC 部署中，数据库侧通常配置为连接对端 RBPS。RBP 通信建议与业务访问使用不同网卡。

**取值范围**

- 非空字符串。
- 可配置英文逗号分隔的 IPv4 地址列表，最多 8 个地址。
- 地址列表不支持空项或分号分隔。

**默认值**  
`127.0.0.1`

**生效方式**  
重启生效。

**配置建议**

- 根据部署规划填写 RBPS 路由目标地址，例如 `node1_rbp_ip,node0_rbp_ip`；配置时需将示例占位符替换为实际 IPv4 地址。
- 按节点编号配置地址列表时，确保地址顺序与部署规划中的节点和 RBPS 路由关系一致。
- 如果 RBP 使用独立网卡，建议配置 RBP 网络上的地址，而不是业务访问地址。

## **RBP_PORT**

**参数描述**  
配置数据库连接 RBPS 的 TCP 端口。该端口必须与 RBPS 服务端 `rbps.conf` 中的监听端口一致。


**取值范围**  
整数，`[1024, 65535]`

**默认值**  
`2611`

**生效方式**  
重启生效。

**配置建议**

- 如需变更端口，需要同步修改所有数据库节点的 `RBP_PORT` 和所有相关 RBPS 的服务端监听端口，并重启对应组件。

## **LOCAL_RBP_HOST**

**参数描述**  
配置当前数据库实例上报给 RBPS 的本地地址。该参数用于 RBPS 侧日志、状态记录和读写阶段通知中识别数据库节点来源；它不决定数据库连接哪个 RBPS，连接目标由 `RBP_IP` 决定。

默认值为本机回环地址。

**取值范围**  
非空字符串。该参数仅支持配置单个 IPv4 地址，不支持主机名、逗号分隔列表或分号分隔列表。

**默认值**  
`127.0.0.1`

**生效方式**  
重启生效。

**配置建议**

- 集群部署中配置为当前数据库节点对 RBPS 可识别、可区分的 RBP 通信 IPv4 地址。
- 如果 RBP 使用独立网卡，建议配置独立网卡对应的地址。

## **RBP_RT_ANALYSIS**

**参数描述**  
控制是否开启 DTC RBP 运行期分析能力。开启后，数据库会在运行期间提前准备部分恢复所需信息，从而减少故障发生后的恢复准备时间。

默认关闭：运行期分析会引入额外资源开销，适合在明确需要缩短故障恢复时间的场景中按需开启。

**取值范围**

- `TRUE`：开启运行期分析。
- `FALSE`：关闭运行期分析。

**默认值**  
`FALSE`

**生效方式**  
重启生效。

**配置建议**

- 该参数需要 `USE_RBP=TRUE`、`RBP_FOR_RECOVERY=TRUE` 才有实际意义。
- 对运行期资源消耗敏感，或不属于 DTC 恢复加速场景时，保持默认值。

## **RBP_RT_PARSE_WORKERS**

**参数描述**  
配置 DTC RBP 运行期分析的解析工作线程数量。

默认值为 `2` ：在两节点场景中，两个解析工作线程可以兼顾分析效率和 CPU 占用，避免初始部署时引入过多后台开销。

**取值范围**  
整数，`[1, 8]`

**默认值**  
`2`

**生效方式**  
重启生效。

**配置建议**

- 如果运行期分析处理速度不足，且 CPU 资源充足，可适当调大。
- 如果 CPU 压力较高或分析压力较小，可保持默认或调低。

## **RBP_RT_PAGE_OWNER_WORKERS**

**参数描述**  
配置 DTC RBP 运行期分析的页面归属处理工作线程数量。

默认值为 `4` ：页面归属处理通常需要比解析阶段更高的并发度，适当增加工作线程可以降低恢复信息处理积压风险。

**取值范围**  
整数，`[1, 8]`

**默认值**  
`4`

**生效方式**  
重启生效。

**配置建议**

- 一般保持默认值。
- 如果运行期分析处理积压明显，且内存和 CPU 资源充足，可适当调大。

## **ENABLE_PARA_LOG_FLUSH**

**参数描述**  
配置是否开启并行持久化REDO，需要在安装数据库时指定。开启后安装数据库时会自动根据当前主机环境的NUMA Cluster数量创建Redo文件。Redo文件数量等于（NUMA Cluster数量 * Redo Number * 2）。比如一个40个Cluster的主机，安装时设置Redo file number为3，如果安装双节点环境，需要40 * 3 * 2 = 240个Redo file。开启后会创建多个刷盘线程刷盘。相对地会占用较多的系统资源。

默认不开启。

**取值范围**

- `TRUE`：启用并行刷盘。
- `FALSE`：关闭并行刷盘。

**默认值**  
`FALSE`

**生效方式**  
安装时指定。

**配置建议**

- 一般保持默认值。

## **ENABLE_PARA_LOG_DFX**

**参数描述**  
配置是否开启并行持久化REDO运行时的详细运行日志打印，需要配合开启并行刷盘一起使用。打开后会在ogracd.rlog中打印更详细的运行日志，记录并行刷盘时redo写入和flush的详细信息，方便运维人员监控和进行问题分析。

默认不开启。

**取值范围**

- `TRUE`：启用并行刷盘详细日志打印。
- `FALSE`：关闭并行刷盘详细日志打印。

**默认值**  
`FALSE`

**生效方式**  
打开并行刷盘的前提下，修改后实时生效。

**配置建议**

- 一般保持默认值。

## **RBP_ASSEMBLE_MAX_SCAN**

**参数描述**  
配置 RBP 写入页面时单次最多扫描的候选项数量。适当放大该值可以提高页面批量发送效率，但也可能增加扫描开销。

默认值为 `300` ：该值可以在批量发送效率和运行期开销之间取得折中，适合大多数场景。

**取值范围**  
整数，`[100, 1000000]`

**默认值**  
`300`

**生效方式**  
立即生效。

**配置建议**

- 一般保持默认值。

## **_TABLE_COMPRESS_ALGO**

**参数描述**

设置新建表的默认压缩算法。`NONE` 表示不启用默认压缩，`ZSTD` 表示默认使用 ZSTD 压缩。显式指定的压缩算法优先于该默认值。

**类型与取值范围**

`OG_TYPE_VARCHAR`；`NONE`、`ZSTD`。

**默认值**

`NONE`。

**生效方式**

实例级，立即生效。新建对象时读取该值，修改不会自动重写或解压已有表。

**设置示例**

以下使用 `SCOPE=MEMORY` 临时修改；持久化配置使用 `SCOPE=BOTH`。测试后恢复修改前记录的运行值。

```sql
ALTER SYSTEM SET _TABLE_COMPRESS_ALGO = ZSTD SCOPE=MEMORY;
SHOW PARAMETERS _TABLE_COMPRESS_ALGO;
```

**配置建议**

默认压缩适用于用户位图表空间中的普通堆表，不适用于临时表及子分区表等不满足条件的对象。不符合默认压缩条件的表不会因将此参数设为 `ZSTD` 而自动获得压缩能力。结合实际数据评估压缩率、CPU 开销和读写性能。

实际写入压缩表还要求表空间具有可用于压缩的数据文件。7.0.0 的集群模式不支持创建 `COMPRESS` 数据文件，参见 [CREATE TABLESPACE](../sql_reference/create_tablespace.md)。单个运行节点也可能启用了集群模式，应查询 `CLUSTER_DATABASE` 确认。参数设置成功或表元数据显示 `ZSTD`，均不能单独证明压缩数据写入可用。

## **_TABLE_COMPRESS_BUFFER_SIZE**

**参数描述**

设置表页面压缩操作预留缓冲区的大小。启用缓冲区时，从临时内存池分配 VM 页，用于压缩操作的临时缓冲。

**类型与取值范围**

`OG_TYPE_INTEGER`，单位为字节，支持容量单位；`[16M, MIN(1G, TEMP_BUFFER_SIZE)]`，边界均包含。

**默认值**

`16M`。

**生效方式**

实例级，修改后重启生效。

**设置示例**

使用 `SCOPE=PFILE` 写入配置文件，重启后核对 `RUNTIME_VALUE`。修改前备份配置，回退时恢复配置并重启。

```sql
SHOW PARAMETERS TEMP_BUFFER_SIZE;
ALTER SYSTEM SET _TABLE_COMPRESS_BUFFER_SIZE = '32M' SCOPE=PFILE;
-- 重启实例后核对实际生效值。
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS
WHERE NAME = '_TABLE_COMPRESS_BUFFER_SIZE';
```

**配置建议**

与 `_TABLE_COMPRESS_ENABLE_BUFFER` 配合使用。上调前应为临时表、排序等其他临时内存使用者保留空间。即使缓冲开关关闭，配置值仍须满足大小约束；不能直接将 `1G` 作为所有实例均可设置的上限。

## **_TABLE_COMPRESS_ENABLE_BUFFER**

**参数描述**

控制是否为表页面压缩预留缓冲区。`TRUE` 表示预留并优先使用缓冲区；`FALSE` 表示不预留，压缩操作按需申请临时内存。预留缓冲区不足时，压缩路径仍可尝试从系统内存分配缓冲。

**类型与取值范围**

`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**

`FALSE`。

**生效方式**

实例级，修改后重启生效。

**设置示例**

使用 `SCOPE=PFILE` 写入配置文件，重启后核对 `RUNTIME_VALUE`。修改前备份配置，回退时恢复配置并重启。

```sql
ALTER SYSTEM SET _TABLE_COMPRESS_ENABLE_BUFFER = TRUE SCOPE=PFILE;
-- 重启实例后查询 RUNTIME_VALUE。
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS
WHERE NAME = '_TABLE_COMPRESS_ENABLE_BUFFER';
```

**配置建议**

该开关控制压缩缓冲分配方式，不决定表是否压缩。启用前检查 `_TABLE_COMPRESS_BUFFER_SIZE` 与 `TEMP_BUFFER_SIZE`，结合压缩并发和临时内存占用评估。

缓冲区开关和大小参数不会解除表压缩对表空间、数据文件及部署模式的限制。

## **_TEMPTABLE_SUPPORT_BATCH_INSERT**

**参数描述**

控制会话级和事务级临时表是否允许使用批量插入执行路径。`TRUE` 允许临时表进入该路径，`FALSE` 关闭此项支持。

**类型与取值范围**

`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**

`FALSE`。

**生效方式**

实例级，立即生效。

**设置示例**

以下使用 `SCOPE=MEMORY` 临时修改；持久化配置使用 `SCOPE=BOTH`。测试后恢复修改前记录的运行值。

```sql
ALTER SYSTEM SET _TEMPTABLE_SUPPORT_BATCH_INSERT = TRUE SCOPE=MEMORY;
SHOW PARAMETERS _TEMPTABLE_SUPPORT_BATCH_INSERT;
```

**配置建议**

实际是否采用批量路径还取决于执行器、表类型及其他限制。存在需执行的触发器或启用表级逻辑复制时，相关检查会禁止批量路径。验证时检查批量写入的数据正确性；一次普通 `INSERT` 成功不能证明使用了批量路径。

启用前应覆盖会话级和事务级临时表的多行写入、提交、回滚及连接退出场景，并检查实例日志。未完成目标构建版本的回归验证前，建议保持默认值 `FALSE`。

## **_THREAD_STACK_SIZE**

**参数描述**

设置内核相关线程所使用的线程栈大小，启动时也用于初始化 reactor 线程的栈大小。

**类型与取值范围**

`OG_TYPE_INTEGER`，单位为字节，支持容量单位；配置校验范围为 `[256K, 7.5M]`。在 Linux 上，启动时还要求不超过 `MIN(RLIMIT_STACK, 8M) - 512K`；`RLIMIT_STACK` 为无限制时按 `8M` 参与计算。

**默认值**

`512K`。

**生效方式**

实例级，修改后重启生效。

**设置示例**

使用 `SCOPE=PFILE` 写入配置文件，重启后核对 `RUNTIME_VALUE`。修改前备份配置，回退时恢复配置并重启。

在启动数据库的操作系统用户环境中执行 `ulimit -s`，确认线程栈限制后修改：

```sql
ALTER SYSTEM SET _THREAD_STACK_SIZE = '1M' SCOPE=PFILE;
-- 重启实例后查询 RUNTIME_VALUE。
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS
WHERE NAME = '_THREAD_STACK_SIZE';
```

**配置建议**

栈过小可能无法满足调用深度需求，过大会增加线程内存开销。`7.5M` 是配置上限，不代表当前操作系统设置允许以该值启动。调整前同时评估线程数和内存预算。

## **_TX_ROLLBACK_PROC_NUM**

**参数描述**

设置后台事务回滚工作线程数量，用于后台回滚及恢复相关工作，不是用户事务中单条 `ROLLBACK` 的并行度开关。

**类型与取值范围**

`OG_TYPE_INTEGER`；`1`、`2`。

**默认值**

`2`。

**生效方式**

实例级，修改后重启生效。

**设置示例**

使用 `SCOPE=PFILE` 写入配置文件，重启后核对 `RUNTIME_VALUE`。修改前备份配置，回退时恢复配置并重启。

```sql
ALTER SYSTEM SET _TX_ROLLBACK_PROC_NUM = 1 SCOPE=PFILE;
-- 重启实例后查询 RUNTIME_VALUE。
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS
WHERE NAME = '_TX_ROLLBACK_PROC_NUM';
```

**配置建议**

结合后台回滚负载、恢复耗时和资源占用评估。合法值设置及回读仅证明配置生效，后台回滚能力应在隔离测试环境中单独验证。

## **_UNDO_ACTIVE_SEGMENTS**

**参数描述**

设置事务分配可使用的活动 UNDO 段数量，不改变数据库已经配置的 UNDO 总段数。

**类型与取值范围**

`OG_TYPE_INTEGER`；`[2, MIN(4096, _UNDO_SEGMENTS)]`，允许等于 `_UNDO_SEGMENTS`。

**默认值**

内核默认 `32`；标准安装脚本配置为 `64`，以实际安装配置为准。

**生效方式**

数据库级，立即生效。

**设置示例**

以下使用 `SCOPE=MEMORY` 临时修改；持久化配置使用 `SCOPE=BOTH`。测试后恢复修改前记录的运行值。

```sql
SHOW PARAMETERS _UNDO_SEGMENTS;
-- 确认 _UNDO_SEGMENTS 不小于 32 后执行。
ALTER SYSTEM SET _UNDO_ACTIVE_SEGMENTS = 32 SCOPE=MEMORY;
SHOW PARAMETERS _UNDO_ACTIVE_SEGMENTS;
```

**配置建议**

结合事务并发和段争用评估。`_UNDO_SEGMENTS` 是 UNDO 总段数，不能为测试此参数而随意修改。启用自治事务独立段绑定时，应使活动段数大于 `_UNDO_AUTON_TRANS_SEGMENTS`，以保留普通事务与自治事务分段的效果。缩小活动段数不等于立即回收所有对应空间。

## **_UNDO_AUTON_BIND_OWN_SEGMENT**

**参数描述**

控制自治事务是否绑定独立的 UNDO 段集合。为 `TRUE` 且 `_UNDO_ACTIVE_SEGMENTS` 大于 `_UNDO_AUTON_TRANS_SEGMENTS` 时，自治事务从预留段集合分配 UNDO 段，普通事务使用其余活动段。

**类型与取值范围**

`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**

`FALSE`。

**生效方式**

实例级，立即生效。

**设置示例**

以下使用 `SCOPE=MEMORY` 临时修改；持久化配置使用 `SCOPE=BOTH`。测试后恢复修改前记录的运行值。

```sql
SHOW PARAMETERS _UNDO_ACTIVE_SEGMENTS;
SHOW PARAMETERS _UNDO_AUTON_TRANS_SEGMENTS;
ALTER SYSTEM SET _UNDO_AUTON_BIND_OWN_SEGMENT = TRUE SCOPE=MEMORY;
SHOW PARAMETERS _UNDO_AUTON_BIND_OWN_SEGMENT;
```

**配置建议**

若活动段数小于或等于自治事务预留段数，UNDO 段分配会使用共享活动段集合，不能仅凭开关值为 `TRUE` 判断已实现独立绑定。调整前核对活动段数、预留段数及自治事务并发量。

## **_UNDO_AUTON_TRANS_SEGMENTS**

**参数描述**

设置自治事务使用的事务段数量；启用独立 UNDO 段绑定时，该值还决定自治事务预留的 UNDO 段集合大小。

**类型与取值范围**

`OG_TYPE_INTEGER`；校验逻辑要求 `1 <= 值 < MIN(4096, _UNDO_SEGMENTS)`，即 `[1, MIN(4095, _UNDO_SEGMENTS - 1)]`。对于标准安装脚本中的 `_UNDO_SEGMENTS=1024`，可用范围为 `[1, 1023]`。

**默认值**

`1`。

**生效方式**

数据库级，立即生效。

**设置示例**

以下使用 `SCOPE=MEMORY` 临时修改；持久化配置使用 `SCOPE=BOTH`。测试后恢复修改前记录的运行值。

```sql
SHOW PARAMETERS _UNDO_SEGMENTS;
ALTER SYSTEM SET _UNDO_AUTON_TRANS_SEGMENTS = 1 SCOPE=MEMORY;
SHOW PARAMETERS _UNDO_AUTON_TRANS_SEGMENTS;
```

**配置建议**

必须小于 UNDO 总段数，避免挤占普通事务可用的事务段。若需要独立 UNDO 段绑定，还应使其小于 `_UNDO_ACTIVE_SEGMENTS`。7.0.0 参数视图声明范围为 `[1, 1024)`；实际可用范围还须满足上述校验条件。

## 数据库参数配置说明

### 1. 全局共享内存

#### `TEMP_BUFFER_SIZE`

**作用**：配置临时缓冲区（Temporary Buffer）的总大小，用于支持物化表创建、数据排序等临时操作。

- 系统在启动时会根据 `TEMP_BUFFER_SIZE`（总大小）和 `TEMP_POOL_NUM`（临时池数量）将缓冲区均分为多个临时池（Temp Pool）。
- 单个临时池的最小大小为 **2 GB**。若 `TEMP_BUFFER_SIZE < 2 GB`，则仅创建一个临时池。
- 支持**在线动态调大**：
  - 每次扩展的空间必须 ≥ `temp_buffer_extend_threshold`（临时缓冲区扩展阈值）。
  - 新增临时池数量 = `MIN(扩展值 / 单个临时池大小, 1)`。
  - 临时池总数上限为 **128**。
- **不支持在线调小**：若需减小该参数，需通过修改数据库配置文件或使用 `SCOPE=PFILE` 方式修改，并**重启数据库**生效。

**取值范围**：整数，[32M, 4T]（单位：Byte）  
**默认值**：32M  
**安装脚本默认值**：使用 `install.py` 安装时，自动设为 **1G**

#### `DATA_BUFFER_SIZE`

**作用**：设置数据缓冲区（Data Buffer）的大小，用于缓存最近访问的数据页，提升数据访问效率。

- 应根据服务器物理内存合理配置。
- **重启生效**，当前版本不支持在线调大或在线调小。执行 `ALTER SYSTEM SET DATA_BUFFER_SIZE = ...` 后，`SHOW PARAMETERS DATA_BUFFER_SIZE` 中的配置值 `VALUE` 可以更新，但当前进程使用的 `RUNTIME_VALUE` 不会改变，`EFFECTIVE` 显示为 `reboot`；重启数据库后才按新配置重新分配数据缓冲区。
- 参数值在配置阶段按取值范围校验，并在数据库启动时加载。规划调整时应同时评估物理内存以及其他共享内存参数的占用，确保数据库能够正常重启。

**取值范围**：整数，[64M, 32T]，支持单位：B / K / M / G / T（无单位时默认为字节）

**缺省值说明**：

  - 数据库内核未从配置文件读取到该参数时，使用 128M 作为回退值。该值不等同于安装后的实际初始值。
  - 随包配置模板 `pkg/cfg/ogracd.ini` 中预置为 2G。
  - 使用默认 LUN 部署配置时，内存自动调优默认开启，部署工具会根据物理内存计算该参数，当前算法将 4G 作为下限，因此安装后可能为 4G 或更大的值。
  - 其他部署方式或管理员显式配置可能覆盖上述值。该参数没有统一的安装后固定值，请以 `SHOW PARAMETERS DATA_BUFFER_SIZE` 的查询结果为准。

**配置建议**：

  - 修改前确认集群各节点的物理内存和配置一致性，并安排数据库重启窗口。
  - `SHOW PARAMETERS` 显示的具体值可能来自随包配置模板、部署工具或管理员后续配置。

#### `SHARED_POOL_SIZE`

**作用**：配置共享池（Shared Pool）的总大小，包含 Lock Pool、SQL Pool 和 DC Pool 等共享内存结构。

- **最小值受 `init_lock_pool_pages` 影响**：
  - 仅当 `init_lock_pool_pages = 128` 时，才允许将 `SHARED_POOL_SIZE` 设为最小值 **68M**。
- 备机的 `SHARED_POOL_SIZE` **必须 ≥ 主机值**，否则无法使用 68M 最小配置。
- 调大该参数后，建议评估是否需同步增大 `init_lock_pool_pages`。
- **动态调整限制**：
  - 仅支持**在线调大**，不支持在线收缩。
  - 单次扩展量（`expand_size`）必须 ≥ `MIN(512M, 当前 SHARED_POOL_SIZE)`，否则需重启生效。
  - 最多支持 **15 次**动态扩展；超过次数后，后续修改需重启数据库生效。

**取值范围**：整数，[68M, 32T]（单位：Byte）  
**默认值**：128M  
**配置建议**：

  - 如需调小，必须通过修改配置文件或使用 `SCOPE=PFILE`，并**重启数据库**生效。  
**安装脚本默认值**：使用 `install.py` 安装时，自动设为 **1G**

### 2. 检查点（Checkpoint）

#### `CHECKPOINT_IO_CAPACITY`

**作用**：控制每次 Checkpoint 触发时写入磁盘的脏页数量（以页为单位）。

**取值范围**：整数，[1, 4096]  
**默认值**：1024

#### `_CHECKPOINT_TIMED_TASK_DELAY`

**作用**：设置两次定时 Checkpoint 任务之间的间隔时间（毫秒）。

- 定时 Checkpoint 由 `checkpoint_pages` 和 `checkpoint_period` 共同控制，本参数用于调节执行频率。

**取值范围**：整数，[0, 2³² − 1]（单位：毫秒）  
**默认值**：100

### 3. 事务类

#### `_UNDO_AUTO_SHRINK`

**参数描述**

控制系统监控线程是否周期性执行 UNDO 段自动收缩。`TRUE` 开启，`FALSE` 关闭。

**类型与取值范围**

`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**

内核默认 `TRUE`；标准安装脚本配置为 `FALSE`，以实际安装配置为准。

**生效方式**

实例级，立即生效。

**设置示例**

以下使用 `SCOPE=MEMORY` 临时修改；持久化配置使用 `SCOPE=BOTH`。测试后恢复修改前记录的运行值。

```sql
ALTER SYSTEM SET _UNDO_AUTO_SHRINK = TRUE SCOPE=MEMORY;
SHOW PARAMETERS _UNDO_AUTO_SHRINK;
```

**配置建议**

自动收缩由后台周期任务触发，还取决于段和页面是否满足回收条件。开启后不会立即缩小 UNDO 数据文件的物理大小。应结合 UNDO 使用量和长期查询需求观察效果；本参数与 `_UNDO_AUTO_SHRINK_INACTIVE` 控制的非活动段收缩不等同。

### 4. 进程类

#### `DBWR_PROCESSES`

**作用**：设置后台写脏页（DBWR）线程的数量。

- 增大该值可提升 I/O 并发能力，但会增加 CPU 和内存开销。
- **默认配置因安装包类型而异**：
  - 共享存储安装包：默认设为 **36**
  - 其他类型安装包：默认设为 **8**
- **特殊建议**：当 `FILE_OPTIONS = ASYNCH` 或 `SETALL`（即启用异步 I/O）时，建议将该参数设为 **1**，因为异步 I/O 本身已具备高并发能力，无需额外增加 DBWR 线程。

**取值范围**：整数，[1, 36]  
**默认值**：1

### 5. 会话级参数

#### `_DOUBLEWRITE`

**作用**：控制是否启用双写（Double Write）机制，用于提升数据写入的可靠性，防止部分写（Partial Write）问题。

**取值**：

- `TRUE`：启用双写
- `FALSE`：关闭双写

**默认值**：`TRUE`

> **说明**：所有"仅支持在线调大"的参数，若需缩小，必须通过配置文件或 `SCOPE=PFILE` 修改，并**重启数据库实例**后生效。
