# 基于内存语义的全局缓冲池（GBP）

## 可获得性<a name="section3480125215575"></a>

本特性自oGRAC版本开始引入。总开关为`_ENABLE_GBP`，默认`FALSE`，修改后需重启生效。关闭时行为与原有DTC缓冲一致。运行前需具备可用的UB/UBS共享内存环境，并成功加载UBS SDK。

## 特性简介<a name="section5814521587"></a>

GBP（Global Buffer Pool）基于UB/UBS共享内存，在集群节点间提供跨实例可直接访问的全局热页缓冲。热页进入GBP后，节点通过共享映射读写同一页映像，减少MES传页与反复ownership乒乓。

## 客户价值<a name="section148987345811"></a>

本特性能够降低热点页跨节点传输与锁转换开销，同时保留集群一致性：页锁、ckpt、回收、reform仍受DRC/DCS约束。参数、动态视图与统计可用于排查页归属、锁状态与水位。

## 特性描述<a name="section117041846581"></a>

oGRAC新增GBP全局热页缓冲能力。GBP基于UB/UBS共享内存，将热点数据页迁入跨实例可直接访问的共享池。热页进入GBP后，各节点通过共享映射与UB分布式读写锁访问同一页映像，减少MES传页与反复ownership乒乓。`_ENABLE_GBP`为总开关，默认`FALSE`；关闭时行为与原有DTC缓冲一致。未进入GBP的页仍走原有MES/DRC路径。

### 热页迁入GBP

DRC统计页热度（如owner变更次数）。当热度达到`_GBP_PAGE_HOT_THRESHOLD`，且在`_GBP_PAGE_HOT_TIMEOUT`窗口内满足条件时，尝试分配GBP槽位，将页迁入共享池，并标记该页已进入GBP。池满时可淘汰冷页，淘汰时带屏障LSN，避免脏读旧本地副本。

### 共享页访问

GBP页携带页面元数据与UB分布式原子读写锁。节点经映射加锁后本地访问共享页体，减少ping-pong owner。

### Checkpoint协同

刷盘前先完成GBP与本地缓冲的协同准备：对齐本地与共享LSN，处理存储栅栏与刷盘水位；必要时将页追平，或从GBP加载最新页映像。元数据缺失的残留页走DRC屏障保护，避免把非法脏页刷盘。

### Txn Hot（事务快照加速）

在远程SGA中布局txn-hot区，本节点发布事务状态，对端可直接读hot slot获取事务和快照信息，减少MES问询；失败时回落远程路径。

### 容量与拓扑

- `DTC_REMOTE_SGA_SIZE`：共享池总容量，默认`8G`，范围`[1G, 200G]`，重启生效。运行时按`128M`向上对齐后作为远程共享池映射大小。
- `DTC_REMOTE_DATA_BUF_SIZE`：数据区大小，默认`128M`，范围`[64M, 100G]`，重启生效。
- `DTC_REMOTE_BUF_POOL_NUM`：GBP pool个数，默认`1`，范围`[1, 128]`，重启生效。当pool个数大于`1`且数据区小于`1G`乘以pool个数时，实际pool个数会下调，保证每个pool不小于`1G`。
- `GBP_UBS_CLUSTER_HOSTS`：UB/UBS集群主机列表，用于建立共享内存。主机名需在各节点可解析。
- 上述容量与pool参数的独立条目请参见[基于内存语义的GBP参考](../../database_reference/gbp_reference/gbp_parameters.md)和[GUC参数](../../database_reference/database_reference.md)。

### 运维与观测

- `DV_GBP_BUFFER_CTRL`：已加载的GBP ctrl信息（pool/slot、页号、meta/page/锁地址、owner、引用/热度、脏页、本地DRC锁模式等）。GBP未加载时返回空结果。
- `DV_GBP_LOCK_INFO`：页级分布式原子锁信息（状态、X owner、写等待、readonly fence等）。GBP未加载时返回空结果。
- `_ENABLE_GBP_STATS`：路径命中与回落计数。
- ogracd日志：UB/UBS共享内存库未加载时，会出现`_ENABLE_GBP ignored: UB shared memory library is not loaded`等告警。
- `ubsectl display cluster`、`ubsectl display memory -t borrow_detail`：检查当前节点是否支持UB Memory。需使用`root`或`ubse`用户执行。

## 特性增强<a name="section21149265913"></a>

无。

## 特性约束<a name="section51513617597"></a>

- 依赖多节点集群与UB/UBS共享内存环境，并需成功加载UBS SDK；库未加载时开启GBP会被忽略或告警。
- `_ENABLE_GBP`、主机列表等参数需重启生效；热度类参数可立即生效。
- Reform期间部分DCS作废/IO会暂停，以保证重整安全。
- 未进入GBP的页仍走原有MES/DRC路径。

## 依赖关系<a name="section20491151513592"></a>

依赖多节点集群部署与UB/UBS共享内存环境。运行前需成功加载UBS SDK，默认库路径为`/usr/local/ubs_mem/lib/libubsm_sdk.so`，也可通过环境变量`OGRAC_UB_SDK_LIB`指定。仅将`_ENABLE_GBP`设置为`TRUE`不会自动安装或启动UB/UBS环境。GBP仅在UBS SDK已加载且`_ENABLE_GBP`开启时生效。

启用GBP前，使用`root`或`ubse`用户执行以下命令，检查当前节点是否支持UB Memory：

```shell
ubsectl display cluster
ubsectl display memory -t borrow_detail
```

`ubsectl display cluster`用于确认UBSE集群可查询。`ubsectl display memory -t borrow_detail`用于确认UB Memory能力可用；若返回`ERROR: Memory feature is not supported.`，则当前环境不支持UB Memory。账本为空只表示当前尚无借用记录，不能据此判断不支持UB Memory。

UB/UBS未就绪时，ogracd日志会出现`_ENABLE_GBP ignored: UB shared memory library is not loaded`或`UB shared memory is unavailable, disable GBP/SCN UB features for this instance`，且`DV_GBP_BUFFER_CTRL`、`DV_GBP_LOCK_INFO`返回空结果。可通过ogracd日志和上述视图判断GBP是否真正加载。

## 相关文档

参数与动态视图说明请参见[基于内存语义的GBP参考](../../database_reference/gbp_reference/gbp_parameters.md)。
