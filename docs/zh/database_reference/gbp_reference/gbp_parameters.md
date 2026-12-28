# 基于内存语义的GBP参考

**目录**

1. [概述](#1-概述)
2. [参数](#2-参数)
3. [视图](#3-视图)

## 1. 概述

本节说明基于内存语义的GBP（Global Buffer Pool）相关数据库参数与动态视图。参数用于控制是否启用GBP、共享池总容量、共享数据区容量、缓冲池个数、热页迁入阈值与超时，以及UB/UBS共享内存集群主机列表。GBP运行依赖可用的UB/UBS共享内存环境。动态视图用于查看已加载的GBP缓冲控制信息和页级分布式锁状态。

特性说明请参见[基于内存语义的全局缓冲池（GBP）](../../characteristic_description/global_buffer_pool/memory_semantic_gbp.md)。

## 2. 参数

### **_ENABLE_GBP**

**参数描述**  
GBP总开关。开启后才会将热页迁入共享池，并启用GBP页锁以及检查点刷盘前的协同准备；关闭时走普通集群缓冲路径，行为与原有DTC缓冲一致。

**前提条件**

- 需具备可用的UB/UBS共享内存环境，并成功加载UBS SDK。默认库路径为`/usr/local/ubs_mem/lib/libubsm_sdk.so`；也可通过环境变量`OGRAC_UB_SDK_LIB`指定库路径。
- 仅将`_ENABLE_GBP`设置为`TRUE`不会自动安装或启动UB/UBS环境。UB/UBS未就绪时，GBP会被忽略；参数设置成功只表示开关配置已写入，不能据此判断GBP已生效。

启用GBP前，使用`root`或`ubse`用户执行以下命令，检查当前节点是否支持UB Memory：

```shell
ubsectl display cluster
ubsectl display memory -t borrow_detail
```

`ubsectl display cluster`用于确认UBSE集群可查询，并能看到在位节点信息。`ubsectl display memory -t borrow_detail`用于确认UB Memory能力可用：命令执行成功即表示当前环境支持内存借用/共享查询；若返回`ERROR: Memory feature is not supported.`，则当前环境不支持UB Memory，此时即使设置`_ENABLE_GBP=TRUE`，GBP也不会生效。账本为空只表示当前尚无借用记录，不能据此判断不支持UB Memory。

**取值范围**

- 布尔值：`FALSE` / `TRUE`

**默认值**  
`FALSE`

**生效方式**  
需重启。修改后需重启数据库实例才能生效。UB/UBS共享内存库未加载时，重启后运行时仍按GBP关闭处理。

**生效说明**

- `_ENABLE_GBP`为重启参数，不能在线生效。
- UB/UBS未就绪时，ogracd日志会出现`_ENABLE_GBP ignored: UB shared memory library is not loaded`，或`UB shared memory is unavailable, disable GBP/SCN UB features for this instance`。
- 可通过ogracd日志，以及`DV_GBP_BUFFER_CTRL`、`DV_GBP_LOCK_INFO`是否有数据，判断GBP是否真正加载。GBP未生效时，这两个视图返回空结果。

### **DTC_REMOTE_SGA_SIZE**

**参数描述**  
远程/GBP共享池总容量，对应远程SGA/UB共享内存的映射大小。数据区、分布式队列、页锁、刷盘LSN、SCN槽位以及Txn Hot等区域均从该池中布局。运行时按`128M`向上对齐后作为实际映射大小。

**取值范围**

- 最小值：`1G`

- 最大值：`200G`

- 单位：字节

**默认值**  
`8G`

**生效方式**  
需重启（`EFFECTIVE=reboot`）。修改后需重启数据库实例才能生效。

**生效说明**

- `_ENABLE_GBP`为`FALSE`时仍可设置本参数，参数写入成功后提示仅在`_ENABLE_GBP`为`TRUE`时生效。
- `ALTER SYSTEM`可更新`VALUE`，`RUNTIME_VALUE`需重启实例后才更新。`SCOPE=MEMORY`只改内存配置，`SCOPE=PFILE`只写参数文件，`SCOPE=BOTH`可持久化；重启前运行值保持原值。
- `DTC_REMOTE_SGA_SIZE`需覆盖`DTC_REMOTE_DATA_BUF_SIZE`对应的数据区，以及分布式队列、页锁、刷盘LSN、SCN槽位和Txn Hot等布局区域；布局超出总池大小时启动失败。

### **DTC_REMOTE_DATA_BUF_SIZE**

**参数描述**  
远程/GBP数据缓冲区域大小，决定共享池中可承载的数据页容量。

**取值范围**

- 最小值：`64M`

- 最大值：`100G`

- 单位：字节

**默认值**  
`128M`

**生效方式**  
需重启（`EFFECTIVE=reboot`）。修改后需重启数据库实例才能生效。

**生效说明**

- `_ENABLE_GBP`为`FALSE`时仍可设置本参数，参数写入成功后提示仅在`_ENABLE_GBP`为`TRUE`时生效。
- `ALTER SYSTEM`可更新`VALUE`，远程数据区大小需重启后才按新值布局；`RUNTIME_VALUE`在重启前保持原值。`SCOPE=MEMORY`只改内存配置，`SCOPE=PFILE`只写参数文件，`SCOPE=BOTH`可持久化。
- `_ENABLE_GBP`开启时，启动阶段按本参数划分远程数据区。数据区需落入`DTC_REMOTE_SGA_SIZE`，并容纳页元数据、页体、控制块与哈希桶；单个pool分区小于页开销，或布局超出总池大小时，启动失败。

### **DTC_REMOTE_BUF_POOL_NUM**

**参数描述**  
远程/GBP缓冲池（buf_set）个数，对应动态视图中的`POOL#`。

**取值范围**

- 整数

- 最小值：`1`

- 最大值：`128`

**默认值**  
`1`

**生效方式**  
需重启（`EFFECTIVE=reboot`）。修改后需重启数据库实例才能生效。

**生效说明**

- `_ENABLE_GBP`为`FALSE`时仍可设置本参数，参数写入成功后提示仅在`_ENABLE_GBP`为`TRUE`时生效。
- `ALTER SYSTEM`可更新`VALUE`，实际pool个数需重启后才生效。`SCOPE=MEMORY`只改内存配置，`SCOPE=PFILE`只写参数文件，`SCOPE=BOTH`可持久化；重启前运行值保持原值。
- `_ENABLE_GBP`开启时，启动阶段按本参数划分远程缓冲池。当`DTC_REMOTE_BUF_POOL_NUM`大于`1`，且`DTC_REMOTE_DATA_BUF_SIZE`小于`1G`乘以pool个数时，实际pool个数会下调，保证每个pool不小于`1G`，并在ogracd日志中给出告警。
- 生效后的pool编号对应`DV_GBP_BUFFER_CTRL`、`DV_GBP_LOCK_INFO`中的`POOL#`。

### **_GBP_PAGE_HOT_THRESHOLD**

**参数描述**  
页升温进入GBP的热度阈值。页的owner变更次数超过该值后，才考虑将该页迁入共享池。

**取值范围**

- 整数

- 最小值：`1`

- 最大值：`10000`

**默认值**  
`100`

**生效方式**  
在线生效（`EFFECTIVE=immediately`）。修改后立即生效，不需要重启。

**生效说明**

- `_ENABLE_GBP`为`FALSE`时仍可设置本参数，参数写入成功后提示仅在`_ENABLE_GBP`为`TRUE`时生效。
- 修改后立即更新运行时阈值，后续热页判定按新值执行。
- `_ENABLE_GBP`开启时，页的owner变更次数超过本阈值，才会尝试将该页迁入共享池。GBP未真正加载时，本参数不参与热页迁入。

### **_GBP_PAGE_HOT_TIMEOUT**

**参数描述**  
热度统计窗口超时时间。超时后热度可衰减或重新计算，避免页热度长期虚高。

**取值范围**

- 整数，单位：秒

- 最小值：`1`

- 最大值：`1000`

**默认值**  
`2`

**生效方式**  
在线生效（`EFFECTIVE=immediately`）。修改后立即生效，不需要重启。

**生效说明**

- `_ENABLE_GBP`为`FALSE`时仍可设置本参数，参数写入成功后提示仅在`_ENABLE_GBP`为`TRUE`时生效。
- 修改后立即更新运行时窗口，后续热度统计按新值执行。
- `_ENABLE_GBP`开启时，热度统计窗口超过本超时时间后，才用窗口内owner变更次数与`_GBP_PAGE_HOT_THRESHOLD`比较，决定是否尝试迁入GBP。GBP未真正加载时，本参数不参与热页迁入。

### **GBP_UBS_CLUSTER_HOSTS**

**参数描述**  
UB/UBS共享内存集群主机列表。仅在UB/UBS共享内存环境可用时，创建GBP共享池、连接UBS会使用该列表；为空则无法正确建立共享内存。列表中的主机名需与各节点实际主机名一致，并在集群各节点上均可解析。多个主机名使用英文逗号分隔。

**前提条件**

- 依赖已部署并可用的UB/UBS共享内存环境，以及成功加载的UBS SDK。

**取值范围**

- 字符串，缓冲约`1024`字节

**默认值**  
空串

**生效方式**  
需重启（`EFFECTIVE=reboot`）。修改后需重启数据库实例才能生效。

**生效说明**

- `_ENABLE_GBP`为`FALSE`时仍可设置本参数，参数写入成功后提示仅在`_ENABLE_GBP`为`TRUE`时生效。
- 修改后`VALUE`立即更新，主机列表需重启后才加载到实例。
- 参数长度达到或超过实例缓冲上限（`1024`字节）时，加载失败。空串可以写入，但按节点下标解析主机时会记录`GBP_UBS_CLUSTER_HOSTS is not configured`；列表未覆盖对应节点下标时，会记录`host index not found in GBP_UBS_CLUSTER_HOSTS`。

## 3. 视图

### **DV_GBP_BUFFER_CTRL**

查看本节点已加载的GBP缓冲控制块：pool/slot、页号、meta/page/锁地址、GBP owner、head LSN、引用/热度、脏页、本地DRC锁模式等，用于排查页是否在GBP、映射与归属。`_ENABLE_GBP`未生效或GBP未加载时，本视图返回空结果。

字段说明：

| 序号 | 字段名 | 说明 | 相对本地缓冲视图 |
| --- | --- | --- | --- |
| 0 | ID | 视图行序号 | 原有 |
| 1 | ADDR | 本节点上该缓冲控制块的内存地址 | 原有 |
| 2 | POOL# | GBP缓冲池编号（第几个pool） | 新增 |
| 3 | SLOT# | 该pool内槽位/控制块下标 | 新增 |
| 4 | TS# | 表空间号 | 原有 |
| 5 | FILE# | 数据文件号 | 原有 |
| 6 | DBABLK# | 数据块页号 | 原有 |
| 7 | GBP_META_ADDR | GBP共享页元数据地址 | 新增 |
| 8 | GBP_PAGE_ADDR | 页体内存地址 | 原有（对应原BA，改名） |
| 9 | GBP_LOCK_ADDR | 该页分布式读写锁地址（0表示未初始化） | 新增 |
| 10 | GBP_OWNER | 当前声称持有该GBP页的实例号（无元数据时为255） | 新增 |
| 11 | META_HEAD_LSN | 共享页元数据中的头LSN水位 | 新增 |
| 12 | REF_NUM | 页面引用计数 | 原有 |
| 13 | TOUCH_NUM | 页面热度计数 | 原有 |
| 14 | LOAD_STATUS | 页面加载状态：`0`需要加载，`1`已加载，`2`加载失败，`3`需从GBP加载。本视图仅列出已加载页 | 原有 |
| 15 | IS_DIRTY | 页面是否为脏页：`0`否，非`0`是 | 原有 |
| 16 | LOCK_MODE | 本地DRC锁模式：`0` NULL，`1` SHARE，`2` EXCLUSIVE。与`DV_GBP_LOCK_INFO.LOCK_MODE`（UB分布式锁模式字符串）含义不同 | 原有 |

### **DV_GBP_LOCK_INFO**

按槽位查看GBP页分布式读写锁实时快照：锁地址、原子状态、X持有节点、写等待、锁模式字符串、页号、GBP owner、只读fence持有者等。用于查锁占用与争用。`_ENABLE_GBP`未生效或GBP未加载时，本视图返回空结果。

可按锁地址与`DV_GBP_BUFFER_CTRL.GBP_LOCK_ADDR`关联查询：

```sql
SELECT * FROM DV_GBP_LOCK_INFO WHERE LOCK_ADDR = 'a0020000000';
```

字段说明：

| 序号 | 字段名 | 说明 |
| --- | --- | --- |
| 0 | ID | 视图行序号 |
| 1 | POOL# | GBP缓冲池编号（第几个pool） |
| 2 | SLOT# | 该pool内槽位下标 |
| 3 | LOCK_ADDR | 该页分布式读写锁地址（十六进制字符串，可与`DV_GBP_BUFFER_CTRL.GBP_LOCK_ADDR`对应） |
| 4 | ATOMIC_STATE | 锁原子状态原始值：`0`表示空闲，大于`0`表示共享持有计数，`INT32_MIN`表示排他 |
| 5 | X_OWNER_NODE | 排他锁持有节点号 |
| 6 | WRITE_WAITERS | 写等待者数量 |
| 7 | LOCK_MODE | 锁模式字符串：`FREE` / `FREE_WRWAIT` / `SHARED` / `SHARED_WRWAIT` / `EXCLUSIVE` / `UNKNOWN` |
| 8 | FILE# | 数据文件号 |
| 9 | PAGE# | 数据块页号 |
| 10 | TS# | 表空间号 |
| 11 | GBP_OWNER | 当前声称持有该GBP页的实例号 |
| 12 | THREAD_ID | 当前锁持有线程ID |
| 13 | READONLY | 是否处于只读fence（存储栅栏）状态 |
| 14 | READONLY_OWNER_NODE | 只读fence持有节点号 |
| 15 | READONLY_OWNER_TID | 只读fence持有线程ID |
