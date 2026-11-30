# 基于内存语义的GBP参考

**目录**

1. [概述](#1-概述)
2. [参数](#2-参数)
3. [视图](#3-视图)

## 1. 概述

本节说明基于内存语义的GBP（Global Buffer Pool）相关数据库参数与动态视图。参数用于控制是否启用GBP、共享数据区容量、缓冲池个数、热页迁入阈值与超时，以及UBS共享内存集群主机列表。动态视图用于查看已加载的GBP缓冲控制信息和页级分布式锁状态。

特性说明请参见[基于内存语义的全局缓冲池（GBP）](../../characteristic_description/global_buffer_pool/memory_semantic_gbp.md)。

## 2. 参数

### **_ENABLE_GBP**

**参数描述**  
GBP总开关。开启后才会将热页迁入共享池，并启用GBP页锁以及检查点刷盘前的协同准备；关闭时走普通集群缓冲路径，行为与原有DTC缓冲一致。

**取值范围**

- 布尔值：`FALSE` / `TRUE`

**默认值**  
`FALSE`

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
需重启。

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
需重启。

### **_GBP_PAGE_HOT_THRESHOLD**

**参数描述**  
页升温进入GBP的热度阈值。页的owner变更次数或热度达到该值后，才考虑将该页迁入共享池。

**取值范围**

- 整数

- 最小值：`1`

- 最大值：`10000`

**默认值**  
`100`

**生效方式**  
在线生效。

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
在线生效。

### **GBP_UBS_CLUSTER_HOSTS**

**参数描述**  
UBS共享内存集群主机列表。创建GBP共享池、连接UBS时使用该列表；为空则无法正确建立共享内存。

**取值范围**

- 字符串，缓冲约`1024`字节

**默认值**  
空串

**生效方式**  
需重启。

## 3. 视图

### **DV_GBP_BUFFER_CTRL**

查看本节点已加载的GBP缓冲控制块：pool/slot、页号、meta/page/锁地址、GBP owner、head LSN、引用/热度、脏页、本地DRC锁模式等，用于排查页是否在GBP、映射与归属。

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

### **DV_GBP_LOCK_INFO**

按槽位查看GBP页分布式读写锁实时快照：锁地址、原子状态、X持有节点、写等待、锁模式字符串、页号、GBP owner、只读fence持有者等。用于查锁占用与争用。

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
