# GUC参数

本章所列的参数默认值由数据库内核定义。安装工具会根据部署方式、硬件资源和预设配置，将部分参数写入 `ogracd.ini`。数据库启动时，文件中的配置值会覆盖相应的内核默认值。

可查询 `DV_PARAMETERS` 视图，对比内核默认值（`DEFAULT_VALUE`）、配置值（`VALUE`）和当前生效值（`RUNTIME_VALUE`）。以下示例查询两个检查点参数。

```sql
SELECT NAME, DEFAULT_VALUE, VALUE, RUNTIME_VALUE
FROM DV_PARAMETERS
WHERE NAME IN ('CHECKPOINT_PERIOD', 'CHECKPOINT_PAGES')
ORDER BY NAME;
```

## **_INDEX_BUFFER_SIZE**

**参数描述**  
用于存储索引热点页（当前主要指B树索引根节点页面）只读副本的全局缓存。该缓存旨在减少对高并发访问索引页的争用，从而提升系统并发性能。

**取值范围**

- 最小值：`16K` （16,384 字节）
  
- 最大值：`32T` （35,184,372,088,832 字节）
  
- 单位：字节
  
**默认值**  
`8M` （8,388,608 字节）

## **INDEX_DEFER_RECYCLE_TIME**

**参数描述**

索引页面延迟回收的时间，**单位为秒**；`0` 表示不启用延迟回收。

该值在索引页回收判定中作为时间间隔参与比较（`btree_get_recycle_min_scn` 路径把该值赋给 `time.tv_sec`）。

**取值范围**

非负整数，单位秒。视图 `RANGE` 为 `[0, -)`，表示视图未给出上限。

**默认值**

`0`。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**

延迟回收可减少索引页反复分配与释放带来的争用，代价是空间回收滞后；按业务写压力设置秒数，`0` 为不延迟。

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

**生效方式**

立即生效（7.0.0-LTS 实测 `EFFECTIVE=immediately`）。7.0.0-LTS 实测 `ALTER SYSTEM SET CHECKPOINT_PERIOD = 0 SCOPE=MEMORY;` 报错：

```
OG-00209, The value of parameter "CHECKPOINT_PERIOD" is too small, at least 1
```

## **DTC_CKPT_NOTIFY_TASK_RATIO**

**参数描述**

设置 DTC（分布式事务集群）检查点通知任务的比例：在 MES 任务线程中分配给检查点通知消息组的线程数量为 `OGRAC_TASK_NUM × 该比例`（向下取整）。比例越高，检查点通知的调度越及时。

**类型与取值范围**：`OG_TYPE_REAL`；取值范围 `[0.001,0.999]`（闭区间）。

**默认值**

- 内核缺省值：0.125。
- 部署默认值：0.032（随包部署工具写入，见 ograc_ctl.py:610）。

**生效方式**：`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`。7.0.0-LTS 实测：`ALTER SYSTEM SET` 后 `VALUE` 立即变、`RUNTIME_VALUE` 不变；`deploy stop` 后 `deploy start` 重启，重启后 `RUNTIME_VALUE` 才等于新 `VALUE`。

**配置建议**：请按视图取值区间 `[0.001,0.999]` 设置。7.0.0-LTS 实测越界均被拒，且**报错里显示的名字是 `MES_TASK_RATIO`**（说明二者在引擎内部是同一校验对象，文档宜提示该别名关系）：

```
alter system set DTC_CKPT_NOTIFY_TASK_RATIO = 5;       ->  OG-00202, The parameter value "MES_TASK_RATIO" was invalid
alter system set DTC_CKPT_NOTIFY_TASK_RATIO = 0.0001;  ->  OG-00202, The parameter value "MES_TASK_RATIO" was invalid
```

修改需重启，请安排在维护窗口。上述试设/恢复示例使用 `SCOPE=MEMORY`，仅用于临时验证，不会写入参数配置文件；生产持久调整请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`，并安排重启后在维护窗口确认 `RUNTIME_VALUE` 更新。

**试设与恢复示例**（下列设置值取自7.0.0-LTS 实测设置过的值）：

```sql
-- 试设（7.0.0-LTS 实测设置值 0.05）
ALTER SYSTEM SET DTC_CKPT_NOTIFY_TASK_RATIO = 0.05 SCOPE=MEMORY;

-- 读回：VALUE 立即为新值，RUNTIME_VALUE 在重启前仍为旧值
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='DTC_CKPT_NOTIFY_TASK_RATIO';

-- 恢复安装后原值（7.0.0-LTS 实例安装后原值为 0.032，请与实际实例核对后再执行）
ALTER SYSTEM SET DTC_CKPT_NOTIFY_TASK_RATIO = 0.032 SCOPE=MEMORY;
-- 该参数为 reboot 生效：重启（deploy stop / deploy start）后 RUNTIME_VALUE 才恢复为新设置值
```

## **_ENABLE_GBP**

**参数描述**

GBP总开关。开启后才会将热页迁入共享池，并启用GBP页锁以及检查点刷盘前的协同准备；关闭时走普通集群缓冲路径，行为与原有DTC缓冲一致。完整说明请参见[基于内存语义的GBP参考](./gbp_reference/gbp_parameters.md)。

需具备可用的UB/UBS共享内存环境，并成功加载UBS SDK。默认库路径为 `/usr/local/ubs_mem/lib/libubsm_sdk.so`；也可通过环境变量 `OGRAC_UB_SDK_LIB` 指定库路径。仅将 `_ENABLE_GBP` 设置为 `TRUE` 不会自动安装或启动UB/UBS环境。

启用GBP前，使用 `root` 或 `ubse` 用户执行以下命令，检查当前节点是否支持UB Memory：

```shell
ubsectl display cluster
ubsectl display memory -t borrow_detail
```

`ubsectl display cluster` 用于确认UBSE集群可查询。`ubsectl display memory -t borrow_detail` 用于确认UB Memory能力可用；若返回 `ERROR: Memory feature is not supported.`，则当前环境不支持UB Memory，此时即使设置 `_ENABLE_GBP=TRUE`，GBP也不会生效。账本为空只表示当前尚无借用记录，不能据此判断不支持UB Memory。

**类型与取值范围**

`OG_TYPE_BOOLEAN`；布尔值，`FALSE,TRUE`。视图 `RANGE` 为 `FALSE,TRUE`。

**默认值**

内核注册默认值为 `FALSE`。部署工具默认写入 `FALSE`（见 `ograc_ctl.py`）。实际以实例 `VALUE`、`DEFAULT_VALUE` 和配置文件为准。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。`SCOPE=MEMORY` 只改内存配置，`SCOPE=PFILE` 只写参数文件，`SCOPE=BOTH` 可持久化；重启前运行值保持原值。

UB/UBS未就绪时，启动阶段会关闭本实例GBP，ogracd日志会出现 `UB shared memory is unavailable, disable GBP/SCN UB features for this instance`。参数设置成功只表示开关配置已写入。可通过ogracd日志，以及 `DV_GBP_BUFFER_CTRL`、`DV_GBP_LOCK_INFO` 是否有数据，判断GBP是否真正加载。GBP未生效时，这两个视图返回空结果。

**配置建议与示例**

先确认UB/UBS环境与UBS SDK可用，再开启本开关，并一并规划 `DTC_REMOTE_SGA_SIZE`、`DTC_REMOTE_DATA_BUF_SIZE`、`DTC_REMOTE_BUF_POOL_NUM` 和 `GBP_UBS_CLUSTER_HOSTS`。生产持久调整请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`，并安排重启后确认 `RUNTIME_VALUE`。修改前先查询当前实例原值；下方恢复为 `FALSE` 仅适用于原配置值为 `FALSE` 的实例。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE, DEFAULT_VALUE, RANGE, EFFECTIVE
  FROM DV_PARAMETERS WHERE NAME = '_ENABLE_GBP';
ALTER SYSTEM SET _ENABLE_GBP = TRUE SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = '_ENABLE_GBP';
-- VALUE 立即为 TRUE，RUNTIME_VALUE 在重启前仍为旧值
-- 仅当修改前配置值为 FALSE 时执行；否则改用记录的原值。
ALTER SYSTEM SET _ENABLE_GBP = FALSE SCOPE=MEMORY;
```

## **DTC_REMOTE_SGA_SIZE**

**参数描述**

设置远程/GBP共享池总容量，对应远程SGA/UB共享内存的映射大小。数据区、分布式队列、页锁、刷盘LSN、SCN槽位以及Txn Hot等区域均从该池中布局。启动时按`128M`向上对齐后作为实际映射大小。完整说明请参见[基于内存语义的GBP参考](./gbp_reference/gbp_parameters.md)。

**类型与取值范围**

`OG_TYPE_INTEGER`；容量值，单位字节。视图 `RANGE` 为 `[1G, 200G]`。

- 最小值：`1G`（1,073,741,824 字节）
- 最大值：`200G`（214,748,364,800 字节）

小于最小值会被拒绝，报错形如：

```text
OG-00601, size value is smaller than minimum(1073741824) required
```

大于最大值会被拒绝，报错形如：

```text
OG-00601, size value is bigger than maximum(214748364800) required
```

**默认值**

内核注册默认值为 `8G`（8,589,934,592 字节）。安装器或管理员可能显式写入其他数值，实际以实例 `VALUE`、`DEFAULT_VALUE` 和配置文件为准。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。`SCOPE=MEMORY` 只改内存配置，`SCOPE=PFILE` 只写参数文件，`SCOPE=BOTH` 可持久化；重启前运行值保持原值。

**配置建议与示例**

与 `DTC_REMOTE_DATA_BUF_SIZE`、`DTC_REMOTE_BUF_POOL_NUM` 一起规划：总池容量需覆盖数据区，以及分布式队列、页锁、刷盘LSN、SCN槽位和Txn Hot等布局区域；布局超出总池大小时启动失败。`_ENABLE_GBP` 为 `FALSE` 时仍可设置本参数，写入成功后提示仅在 `_ENABLE_GBP` 为 `TRUE` 时生效。生产持久调整请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`，并安排重启后确认 `RUNTIME_VALUE`。修改前先查询当前实例的 `VALUE`、`RUNTIME_VALUE`，并核对原值；下方恢复为 `8G` 仅适用于原配置值为 `8G` 的实例。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE, DEFAULT_VALUE, RANGE, EFFECTIVE
  FROM DV_PARAMETERS WHERE NAME = 'DTC_REMOTE_SGA_SIZE';
ALTER SYSTEM SET DTC_REMOTE_SGA_SIZE = 16G SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'DTC_REMOTE_SGA_SIZE';
-- VALUE 立即为 16G，RUNTIME_VALUE 在重启前仍为旧值
-- 仅当修改前配置值为 8G 时执行；否则改用记录的原值。
ALTER SYSTEM SET DTC_REMOTE_SGA_SIZE = 8G SCOPE=MEMORY;
```

## **DTC_REMOTE_DATA_BUF_SIZE**

**参数描述**

设置远程/GBP数据缓冲区域大小，决定共享池中可承载的数据页容量。启动时按本参数划分远程数据区。完整说明请参见[基于内存语义的GBP参考](./gbp_reference/gbp_parameters.md)。

**类型与取值范围**

`OG_TYPE_INTEGER`；容量值，单位字节。视图 `RANGE` 为 `[64M, 100G]`。

- 最小值：`64M`（67,108,864 字节）
- 最大值：`100G`（107,374,182,400 字节）

小于最小值会被拒绝。8.0.0-RC1 实测 `DTC_REMOTE_DATA_BUF_SIZE=1M` 返回：

```text
OG-00601, size value is smaller than minimum(67108864) required
```

大于最大值会被拒绝，报错形如：

```text
OG-00601, size value is bigger than maximum(107374182400) required
```

**默认值**

内核注册默认值为 `128M`（134,217,728 字节）。安装器或管理员可能显式写入其他数值，实际以实例 `VALUE`、`DEFAULT_VALUE` 和配置文件为准。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。`SCOPE=MEMORY` 只改内存配置，`SCOPE=PFILE` 只写参数文件，`SCOPE=BOTH` 可持久化；重启前运行值保持原值。

**配置建议与示例**

与 `DTC_REMOTE_SGA_SIZE`、`DTC_REMOTE_BUF_POOL_NUM` 一起规划。数据区需落入 `DTC_REMOTE_SGA_SIZE`，并容纳页元数据、页体、控制块与哈希桶；单个 pool 分区小于页开销，或布局超出总池大小时，启动失败。当 `DTC_REMOTE_BUF_POOL_NUM` 大于 `1`，且本参数小于 `1G` 乘以 pool 个数时，实际 pool 个数会下调。`_ENABLE_GBP` 为 `FALSE` 时仍可设置本参数，写入成功后提示仅在 `_ENABLE_GBP` 为 `TRUE` 时生效。生产持久调整请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`，并安排重启后确认 `RUNTIME_VALUE`。修改前先查询当前实例原值；下方恢复为 `128M` 仅适用于原配置值为 `128M` 的实例。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE, DEFAULT_VALUE, RANGE, EFFECTIVE
  FROM DV_PARAMETERS WHERE NAME = 'DTC_REMOTE_DATA_BUF_SIZE';
ALTER SYSTEM SET DTC_REMOTE_DATA_BUF_SIZE = 256M SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'DTC_REMOTE_DATA_BUF_SIZE';
-- VALUE 立即为 256M，RUNTIME_VALUE 在重启前仍为旧值
-- 仅当修改前配置值为 128M 时执行；否则改用记录的原值。
ALTER SYSTEM SET DTC_REMOTE_DATA_BUF_SIZE = 128M SCOPE=MEMORY;
```

## **DTC_REMOTE_BUF_POOL_NUM**

**参数描述**

设置远程/GBP缓冲池（buf_set）个数，对应动态视图中的 `POOL#`。启动时若 `DTC_REMOTE_DATA_BUF_SIZE` 不足以让每个配置分区达到 `1G`，内核会降低实际分区数，因此参数配置值不一定等于最终创建的分区数。完整说明请参见[基于内存语义的GBP参考](./gbp_reference/gbp_parameters.md)。

**类型与取值范围**

`OG_TYPE_INTEGER`；整数 `[1, 128]`。视图 `RANGE` 为 `[1, 128]`。`0` 和 `129` 不属于合法值。

8.0.0-RC1 实测 `DTC_REMOTE_BUF_POOL_NUM=0` 返回：

```text
OG-00211, The value of parameter "BUFFER_POOL_NUMBER" should be in [1, 128]
```

说明：越界报错中的参数名写作 `BUFFER_POOL_NUMBER`，因为本参数与本地缓冲池个数共用 `sql_verify_als_buf_pool_num` 校验。

**默认值**

内核注册默认值为 `1`。安装器或管理员可能显式写入同一个数值；即使 `VALUE`、`RUNTIME_VALUE` 和 `DEFAULT_VALUE` 都为 `1`，`ISDEFAULT` 也可能为 `FALSE`，应另查配置文件。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。仅设置成功或 `VALUE` 改变，不能证明当前远程缓冲池数量已改变。`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。`SCOPE=MEMORY` 只改内存配置，`SCOPE=PFILE` 只写参数文件，`SCOPE=BOTH` 可持久化；重启前运行值保持原值。

**配置建议与示例**

与 `DTC_REMOTE_DATA_BUF_SIZE` 和服务器可用共享内存一起规划。`_ENABLE_GBP` 开启，且本参数大于 `1`、同时 `DTC_REMOTE_DATA_BUF_SIZE` 小于 `1G` 乘以 pool 个数时，实际 pool 个数会下调，保证每个 pool 不小于 `1G`，并在 ogracd 日志中给出告警。生效后的 pool 编号对应 `DV_GBP_BUFFER_CTRL`、`DV_GBP_LOCK_INFO` 中的 `POOL#`。`_ENABLE_GBP` 为 `FALSE` 时仍可设置本参数，写入成功后提示仅在 `_ENABLE_GBP` 为 `TRUE` 时生效。生产持久调整请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`，并安排重启后确认 `RUNTIME_VALUE`。修改前先查询当前实例原值；下方恢复为 `1` 仅适用于原配置值为 `1` 的实例。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE, DEFAULT_VALUE, RANGE, EFFECTIVE
  FROM DV_PARAMETERS WHERE NAME = 'DTC_REMOTE_BUF_POOL_NUM';
ALTER SYSTEM SET DTC_REMOTE_BUF_POOL_NUM = 2 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'DTC_REMOTE_BUF_POOL_NUM';
-- VALUE 立即为 2，RUNTIME_VALUE 在重启前仍为旧值
-- 仅当修改前配置值为 1 时执行；否则改用记录的原值。
ALTER SYSTEM SET DTC_REMOTE_BUF_POOL_NUM = 1 SCOPE=MEMORY;
```

## **_GBP_PAGE_HOT_THRESHOLD**

**参数描述**

设置页升温进入GBP的热度阈值。页的owner变更次数超过该值后，才考虑将该页迁入共享池。完整说明请参见[基于内存语义的GBP参考](./gbp_reference/gbp_parameters.md)。

**类型与取值范围**

`OG_TYPE_INTEGER`；整数 `[1, 10000]`。视图 `RANGE` 为 `[1,10000]`。`0` 和 `10001` 不属于合法值。

越界会被拒绝，报错形如：

```text
OG-00211, The value of parameter "_GBP_PAGE_HOT_THRESHOLD" should be in [1, 10000]
```

**默认值**

内核注册默认值为 `100`。部署工具默认写入 `100`（见 `ograc_ctl.py`）。实际以实例 `VALUE`、`DEFAULT_VALUE` 和配置文件为准。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。修改后立即更新运行时阈值，后续热页判定按新值执行。`ALTER SYSTEM SET` 成功后 `VALUE` 与 `RUNTIME_VALUE` 同步更新。

**配置建议与示例**

`_ENABLE_GBP` 为 `FALSE` 时仍可设置本参数，写入成功后提示仅在 `_ENABLE_GBP` 为 `TRUE` 时生效。`_ENABLE_GBP` 开启时，页的owner变更次数超过本阈值，才会尝试将该页迁入共享池。GBP未真正加载时，本参数不参与热页迁入。生产持久调整请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`。修改前先查询当前实例原值；下方恢复为 `100` 仅适用于原配置值为 `100` 的实例。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE, DEFAULT_VALUE, RANGE, EFFECTIVE
  FROM DV_PARAMETERS WHERE NAME = '_GBP_PAGE_HOT_THRESHOLD';
ALTER SYSTEM SET _GBP_PAGE_HOT_THRESHOLD = 200 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = '_GBP_PAGE_HOT_THRESHOLD';
-- 立即生效：VALUE 与 RUNTIME_VALUE 均为 200
-- 仅当修改前配置值为 100 时执行；否则改用记录的原值。
ALTER SYSTEM SET _GBP_PAGE_HOT_THRESHOLD = 100 SCOPE=MEMORY;
```

## **_GBP_PAGE_HOT_TIMEOUT**

**参数描述**

设置热度统计窗口超时时间。窗口超时后，才用窗口内owner变更次数与 `_GBP_PAGE_HOT_THRESHOLD` 比较，决定是否尝试迁入GBP。完整说明请参见[基于内存语义的GBP参考](./gbp_reference/gbp_parameters.md)。

**类型与取值范围**

`OG_TYPE_INTEGER`；整数 `[1, 1000]`，单位秒。视图 `RANGE` 为 `[1,1000]`。`0` 和 `1001` 不属于合法值。

小于最小值会被拒绝，报错形如：

```text
OG-00209, The value of parameter "_GBP_PAGE_HOT_TIMEOUT" is too small, at least 1
```

大于最大值会被拒绝，报错形如：

```text
OG-00210, The value of parameter "_GBP_PAGE_HOT_TIMEOUT" is too large, at most 1000
```

**默认值**

内核注册默认值为 `2`。部署工具默认写入 `2`（见 `ograc_ctl.py`）。实际以实例 `VALUE`、`DEFAULT_VALUE` 和配置文件为准。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。修改后立即更新运行时窗口，后续热度统计按新值执行。`ALTER SYSTEM SET` 成功后 `VALUE` 与 `RUNTIME_VALUE` 同步更新。

**配置建议与示例**

`_ENABLE_GBP` 为 `FALSE` 时仍可设置本参数，写入成功后提示仅在 `_ENABLE_GBP` 为 `TRUE` 时生效。`_ENABLE_GBP` 开启时，热度统计窗口超过本超时时间后，才进行热页判定。GBP未真正加载时，本参数不参与热页迁入。生产持久调整请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`。修改前先查询当前实例原值；下方恢复为 `2` 仅适用于原配置值为 `2` 的实例。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE, DEFAULT_VALUE, RANGE, EFFECTIVE
  FROM DV_PARAMETERS WHERE NAME = '_GBP_PAGE_HOT_TIMEOUT';
ALTER SYSTEM SET _GBP_PAGE_HOT_TIMEOUT = 3 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = '_GBP_PAGE_HOT_TIMEOUT';
-- 立即生效：VALUE 与 RUNTIME_VALUE 均为 3
-- 仅当修改前配置值为 2 时执行；否则改用记录的原值。
ALTER SYSTEM SET _GBP_PAGE_HOT_TIMEOUT = 2 SCOPE=MEMORY;
```

## **GBP_UBS_CLUSTER_HOSTS**

**参数描述**

设置UB/UBS共享内存集群主机列表。仅在UB/UBS共享内存环境可用时，创建GBP共享池、连接UBS会使用该列表。列表中的主机名需与各节点实际主机名一致，并在集群各节点上均可解析。多个主机名使用英文逗号分隔。完整说明请参见[基于内存语义的GBP参考](./gbp_reference/gbp_parameters.md)。

**类型与取值范围**

`OG_TYPE_VARCHAR`；字符串。实例缓冲上限为 `1024` 字节（`OG_HOST_NAME_BUFFER_SIZE * 16`）。长度达到或超过该上限时，启动加载失败。空串可以写入配置，但按节点下标解析主机时会记录 `GBP_UBS_CLUSTER_HOSTS is not configured`；列表未覆盖对应节点下标时，会记录 `host index not found in GBP_UBS_CLUSTER_HOSTS`。

**默认值**

内核注册默认值为空串。部署工具默认写入 `node01,node02`（见 `ograc_ctl.py`，可通过部署参数 `gbp_ubs_cluster_hosts` 覆盖）。实际以实例 `VALUE`、`DEFAULT_VALUE` 和配置文件为准。

**生效方式**

只读参数（`MODIFIABLE=FALSE`、`EFFECTIVE=reboot`）。不能通过 `ALTER SYSTEM SET` 修改：

```text
OG-00203, GBP_UBS_CLUSTER_HOSTS is a readonly parameter
```

调整须通过配置文件完成，并重启数据库实例后生效。启动时按配置文件加载到实例。

**配置建议与示例**

依赖已部署并可用的UB/UBS共享内存环境，以及成功加载的UBS SDK。开启 `_ENABLE_GBP` 前，先在配置文件中写入与各节点实际主机名一致、且各节点均可解析的主机列表，再重启实例。查询当前值：

```sql
SELECT NAME, VALUE, RUNTIME_VALUE, DEFAULT_VALUE, RANGE, EFFECTIVE, MODIFIABLE
  FROM DV_PARAMETERS WHERE NAME = 'GBP_UBS_CLUSTER_HOSTS';
```

## **INT_SYSINDEX_TRANS**

**参数描述**

系统表索引的最大事务数（MAXTRANS）上限。

加载系统表索引时，该值会作为系统索引 `maxtrans` 的上限（`pkg/src/kernel/catalog/knl_ctlg.c` 中取 `maxtrans` 与 `init_sysindex_trans` 的较小值），范围 `[2,128]`，重启生效。

**取值范围**

整数，`[2, 128]`。

**默认值**

`2`。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

重启生效：`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。

**配置建议**

保持默认 2；需要放宽系统索引并发事务上限时再调大，并安排重启窗口。说明：越界报错中的参数名写作 `INI_SYSINDEX_TRANS`——设置 129 会报 `OG-00211, The value of parameter "INI_SYSINDEX_TRANS" should be in [2, 128]`。

## **OGRAC_TASK_NUM**

**参数说明**：设置 oGRAC 的 MES 任务线程总数。该值是 MES 任务线程分配比例的基数：检查点通知消息组分配到的线程数为 `OGRAC_TASK_NUM × DTC_CKPT_NOTIFY_TASK_RATIO`（向下取整，见 `DTC_CKPT_NOTIFY_TASK_RATIO` 小节）。

**取值范围**：整数。`CLUSTER_DATABASE=TRUE` 时，实例启动要求取值在 `[16,1000]` 内。

> **备注：** `DV_PARAMETERS.RANGE` 显示为 `[1,500]`，但 SQL 设置按无符号 32 位整数校验，未按该视图范围限制取值。

**默认值**

- 内核缺省值：`16`。
- 部署默认值：`256`（部署工具写入的常见默认值；小规格部署另有 `64` 档），以实际部署配置为准。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：本参数是 DTC 系列比例参数的计算基数——调整后 `DTC_CKPT_NOTIFY_TASK_RATIO`、`DTC_CLEAN_EDP_TASK_RATIO`、`DTC_TXN_INFO_TASK_RATIO` 对应的实际线程数会按新基数重新计算，请一并评估；修改需重启，建议在维护窗口进行。

> 设置前应备份参数配置文件。SQL 设置成功后仍须满足启动范围 `[16,1000]`，超出该范围可能导致集群实例无法启动。

**示例**：

```sql
ALTER SYSTEM SET OGRAC_TASK_NUM = 300;   -- 持久化（默认 SCOPE=BOTH）
-- 重启后读回 300 / 300
ALTER SYSTEM SET OGRAC_TASK_NUM = 256;   -- 还原（部署默认值 256；小规格部署为 64 或按实际原值）
-- 重启后读回 256 / 256
```

## **PAGE_CLEAN_MODE**

**参数描述**

设置页面清理模式。`SINGLE`：逐个 buffer set 清理脏页；`ALL`：一次性清理全部 buffer set 的脏页。`ALL` 清理更彻底但单次停顿更大，`SINGLE` 更平滑。

**类型与取值范围**：`OG_TYPE_VARCHAR`；RANGE 为枚举串 `SINGLE,ALL`。

**默认值**

- 内核缺省值：SINGLE。
- 部署默认值：ALL（随包部署工具写入，见 ograc_ctl.py:682）。

**生效方式**：`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`，修改后立即生效，不需要重启。

**配置建议**：取值必须**不带引号**。7.0.0-LTS 实测 `ALTER SYSTEM SET PAGE_CLEAN_MODE = 'SINGLE' SCOPE=MEMORY;`（带单引号）报错：

```
OG-00601, [1:36]Sql syntax error: SINGLE or ALL expected
```

写成 `ALTER SYSTEM SET PAGE_CLEAN_MODE = SINGLE;`（不带引号）则执行成功。上述示例使用 `SCOPE=MEMORY`，修改立即生效但不会持久化，重启后丢失；如需持久化，请省略 scope（默认 `SCOPE=BOTH`）。

**试设与恢复示例**（下列设置值取自7.0.0-LTS 实测设置过的值）：

```sql
-- 试设（7.0.0-LTS 实测设置值 SINGLE，注意不加引号）
ALTER SYSTEM SET PAGE_CLEAN_MODE = SINGLE SCOPE=MEMORY;

-- 读回
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='PAGE_CLEAN_MODE';

-- 恢复安装后原值（7.0.0-LTS 实例安装后原值为 ALL，请与实际实例核对后再执行）
ALTER SYSTEM SET PAGE_CLEAN_MODE = ALL SCOPE=MEMORY;
```

## **PAGE_SIZE**

**参数描述**

数据库页大小，建库时确定。

**取值范围**

`8K`、`16K`、`32K`。

**默认值**

`8K`。

**生效方式**

**只读参数**（`MODIFIABLE=FALSE`、`EFFECTIVE=reboot`）：建库后不能通过 `ALTER SYSTEM SET` 修改，设置会报 `OG-00203, PAGE_SIZE is a readonly parameter`。

**配置建议**

页大小在创建数据库时确定，建库后不可更改；规划时按行宽与 I/O 特征选择。

## **ENABLE_QUICK_CKPT**

**参数描述**：控制是否启用快速检查点处理。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：`FALSE`。

**生效方式**：重启生效（`EFFECTIVE=reboot`）。

## **ENABLE_HASH_JOIN**

**参数描述**

控制优化器是否**倾向于**选择哈希连接（Hash Join）。

关闭时并不是禁止该连接方式：CBO 在代价估算中给 Hash Join 路径增加固定惩罚代价 `CBO_DEFAULT_DISABLE_COST`（`1.0e10`，见 `pkg/src/ogsql/plan/ogsql_cbo_cost.c`），使其优先级下降；当其它连接路径代价更高或不可用时，仍可能选中 Hash Join。

**取值范围**

布尔值，`FALSE,TRUE`。

说明：本实例视图 `DEFAULT_VALUE` 为 `FALSE`；开源 v7.0.0 源码 `pkg/src/server/params/srv_param.c` 中该参数的内核缺省值为 `TRUE`，两者不一致，本文数值以实例视图为准。

**默认值**

`FALSE`。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**

关闭只降低选择倾向，不是强制禁用。依赖 Hash Join 的分析型负载应保持开启；关闭后请用执行计划确认目标 SQL 是否仍出现 Hash Join。开启后哈希表按需占用内存，大表连接场景需同时关注内存水位。

## **ENABLE_MERGE_JOIN**

**参数描述**

是否允许优化器选择排序合并连接（Merge Join）。

关闭后**不会生成** Merge Join 路径：`og_check_can_merge_join`（`pkg/src/ogsql/plan/plan_join_merge.c`）在开关关闭时直接返回 `false`，该连接方式不进入枚举；这与 `ENABLE_HASH_JOIN`/`ENABLE_NESTLOOP_JOIN` 的“加惩罚代价”处理不同。

**取值范围**

布尔值，`FALSE,TRUE`。

**默认值**

`TRUE`。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**

《oGRAC 性能调优指南》的极限性能测试脚本会将该参数设为 `FALSE`，用于减少排序开销；生产环境一般保持开启。关闭后执行计划中不会再出现 Merge Join。

## **ENABLE_NESTLOOP_JOIN**

**参数描述**

控制优化器是否**倾向于**选择嵌套循环连接（NestLoop Join）。

关闭时在代价估算中增加固定惩罚代价 `CBO_DEFAULT_DISABLE_COST`（`1.0e10`），降低该连接方式被选中的概率；不保证最终计划绝不包含 NestLoop。

**取值范围**

布尔值，`FALSE,TRUE`。

**默认值**

`TRUE`。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**

保持默认开启；确需排查计划问题时才临时关闭，并用执行计划确认效果。

## **ENABLE_OGRAC_STATS**

**参数描述**

是否开启 oGRAC 的性能统计采集（IO 统计与 CPU 频率等）。

开启时会重置 IO 统计并读取 CPU 频率，运行日志会打印 `[IO RECORD] Performance Statistic recording is OPEN. It will SEVERELY degrade performance.`——该采集对性能影响明显，不适合长期开启。

**取值范围**

字符串，`OFF,ON`。

**默认值**

`OFF`。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**

仅在需要采集性能统计时临时开启，采集完成后立即关闭；不要在生产环境长期开启。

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

**生效方式**

立即生效（7.0.0-LTS 实测 `EFFECTIVE=immediately`）。7.0.0-LTS 实测 `ALTER SYSTEM SET CHECKPOINT_PAGES = 0 SCOPE=MEMORY;` 报错：

```
OG-00209, The value of parameter "CHECKPOINT_PAGES" is too small, at least 1
```

设置 `4294967296` 报 `OG-00601, Sql syntax error: Convert uint32 failed, the number text is not in the range of uint32, text = 4294967296`，与取值范围上限 `4294967295` 一致。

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
`2`

## **REACTOR_THREAD_NUM**

**参数描述**

设置集群多实例互联（MES）中接收消息的 reactor 线程数量。该参数仅在集群部署（`CLUSTER_DATABASE=TRUE`）下生效，用于 UC/RDMA 传输方式的接收线程；与用于分发客户端连接的 `REACTOR_THREADS` 不同。

**取值范围**

- 整数，`[1, 32]`。

**默认值**

`2`

**生效方式**

重启生效。

**配置建议**

- 一般保持默认值。
- 集群消息接收压力较大、网络能力充足时，可适当调大；调大会增加线程资源占用。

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

**线程池扩展机制（通用行为说明）**

当活跃会话数超过 `OPTIMIZED_WORKER_THREADS` 时，工作线程数可以从最优值继续扩展，直到达到本参数设定的**最大值**。即可额外扩展的线程数为 `MAX_WORKER_THREADS - OPTIMIZED_WORKER_THREADS`。

**配置建议与约束**

- **最大值参考**：`OPTIMIZED_WORKER_THREADS` 不建议超过 `SESSIONS` 参数的配置值，否则会造成线程资源浪费。
- **资源消耗**：每个工作线程约占用 **0.5 M+** 的内存；设置过大会显著增加 CPU 和线程管理开销，在资源不足时可能导致数据库异常。
- **静态校验范围**：[2, 10000]（cm_defs.h:405-406、set_server.c:145）。

**取值范围**  
[2, 10000]

**默认值**  
`100`

**生效方式**

重启生效（7.0.0-LTS 实测 `EFFECTIVE=reboot`）。通过 `ALTER SYSTEM SET` 修改后，重启数据库实例后 `RUNTIME_VALUE` 更新为新值；上述试设示例使用 `SCOPE=MEMORY`，仅用于临时验证。

**7.0.0-LTS 实测补充**：实例 `OPTIMIZED_WORKER_THREADS = 2000` 时，`ALTER SYSTEM SET MAX_WORKER_THREADS = 1000 SCOPE=MEMORY;` 被拒绝：

```
OG-00209, The value of parameter "MAX_WORKER_THREADS" is too small, at least 2000
```

即该版本存在动态下限（实测不低于当时的 `OPTIMIZED_WORKER_THREADS` 值），该动态下限的来源在 master 源码中未见对应实现（master 仅做静态范围校验），**来源待确认**。另设置 `10001` 报 `OG-00202, The parameter value "MAX_WORKER_THREADS" was invalid`，与取值范围上限 `10000` 一致。

## **PARALLEL_MAX_THREADS**

**参数描述**

SQL 并行执行框架可用的最大线程数。该值同时参与会话池的内部预留，会减少普通 TCP 会话的可用容量；完整容量公式及其他内部预留项见 `SESSIONS` 小节。

**取值范围**

整数，`[0,4096]`。

**默认值**

`16`。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

重启生效：`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。

**配置建议**

并行查询较多的分析型负载可适当调大，但每个并行线程都占用会话与内存资源，需与 `SESSIONS` 一并评估。重启生效，调整需安排在维护窗口。

## **WORKER_THREADS**

**参数描述**

隐藏的工作线程数量参数。当前版本中该参数不参与工作线程池的管理，设置后不产生实际作用；工作线程数量由 `OPTIMIZED_WORKER_THREADS` 与 `MAX_WORKER_THREADS` 控制。

**取值范围**

- 整数，`[0, 10000]`。

**默认值**

`100`

**生效方式**

重启生效。

**配置建议**

- 该参数当前不生效，不建议使用。

## **WORKER_THREADS_SHRINK_THRESHOLD**

**参数描述**

设置扩展出来的工作线程（agent）空闲收缩阈值，单位为秒。工作线程在会话数超过 `OPTIMIZED_WORKER_THREADS` 扩展出来后，若空闲持续超过该阈值，会被收缩回收，以降低资源占用。

**取值范围**

- 整数，`[0, 4000000]`，单位为秒。

**默认值**

`1800`

**生效方式**

重启生效。

**配置建议**

- 一般保持默认值。
- 调小该值会更快回收空闲工作线程，降低资源占用，但并发波动时可能频繁创建与回收线程；调大则相反。

## **AUTONOMOUS_SESSIONS**

**参数描述**

设置自治会话数量。当前版本该参数仅保存与校验：可以设置、可以读回、重启后保留，但内核尚未消费该值，调整不影响运行时行为；后续版本启用后请重新确认行为。

**类型与取值范围**

`OG_TYPE_INTEGER`；取值范围 `(0,256]`（左开右闭，即大于 0 且不超过 256）。

**默认值**

8。

**生效方式**

重启生效（7.0.0-LTS 实测 `EFFECTIVE=reboot`）。通过 `ALTER SYSTEM SET` 修改后，重启数据库实例后 `RUNTIME_VALUE` 更新为新值。使用 `SCOPE=MEMORY` 仅用于临时验证、不持久化；持久化请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`。

**配置建议与示例**

`SHOW PARAMETER` 按名称模糊匹配，查询 `AUTONOMOUS_SESSIONS` 时会同时列出 `KNL_AUTONOMOUS_SESSIONS`；两者是相互独立的参数。设置 `KNL_AUTONOMOUS_SESSIONS` 越界时报错信息中出现的是 `AUTONOMOUS_SESSIONS`，因两者共用同一校验函数。越界校验证据：

```
alter system set AUTONOMOUS_SESSIONS = 9999;  ->  OG-00210, The value of parameter "AUTONOMOUS_SESSIONS" is too large, at most 256
```

**试设与恢复示例**（下列设置值取自7.0.0-LTS 实测设置过的值）：

```sql
-- 试设（7.0.0-LTS 实测设置值 16）
ALTER SYSTEM SET AUTONOMOUS_SESSIONS = 16 SCOPE=MEMORY;

-- 读回
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='AUTONOMOUS_SESSIONS';

-- 恢复安装后原值（7.0.0-LTS 实例安装后原值为 8，请与实际实例核对后再执行）
ALTER SYSTEM SET AUTONOMOUS_SESSIONS = 8 SCOPE=MEMORY;
-- 该参数为 reboot 生效：重启（deploy stop / deploy start）后 RUNTIME_VALUE 才恢复为新设置值
```

## **KNL_AUTONOMOUS_SESSIONS**

**参数描述**

设置内核侧自治会话数量。当前版本该参数仅保存与校验：可以设置、可以读回、重启后保留，但内核尚未消费该值，调整不影响运行时行为；后续版本启用后请重新确认行为。

**类型与取值范围**

`OG_TYPE_INTEGER`；取值范围 `(0,256]`（左开右闭，即大于 0 且不超过 256）。

**默认值**

8。

**生效方式**

重启生效（7.0.0-LTS 实测 `EFFECTIVE=reboot`）。通过 `ALTER SYSTEM SET` 修改后，重启数据库实例后 `RUNTIME_VALUE` 更新为新值。使用 `SCOPE=MEMORY` 仅用于临时验证、不持久化；持久化请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`。

**配置建议与示例**

`SHOW PARAMETER` 按名称模糊匹配，查询 `KNL_AUTONOMOUS_SESSIONS` 时会同时列出 `AUTONOMOUS_SESSIONS`；两者是相互独立的参数。设置 `KNL_AUTONOMOUS_SESSIONS` 越界时报错信息中出现的是 `AUTONOMOUS_SESSIONS`，因两者共用同一校验函数。越界校验证据：

```
alter system set KNL_AUTONOMOUS_SESSIONS = 9999;  ->  OG-00210, The value of parameter "AUTONOMOUS_SESSIONS" is too large, at most 256
```

**试设与恢复示例**（下列设置值取自7.0.0-LTS 实测设置过的值）：

```sql
-- 试设（7.0.0-LTS 实测设置值 16）
ALTER SYSTEM SET KNL_AUTONOMOUS_SESSIONS = 16 SCOPE=MEMORY;

-- 读回
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='KNL_AUTONOMOUS_SESSIONS';

-- 恢复安装后原值（7.0.0-LTS 实例安装后原值为 8，请与实际实例核对后再执行）
ALTER SYSTEM SET KNL_AUTONOMOUS_SESSIONS = 8 SCOPE=MEMORY;
-- 该参数为 reboot 生效：重启（deploy stop / deploy start）后 RUNTIME_VALUE 才恢复为新设置值
```

## **NORMAL_USER_RESERVED_SESSIONS_FACTOR**

**参数描述**

设置普通用户通过**应急 UDS 会话**可占用的超级用户预留会话比例：普通用户最多可使用 `SUPER_USER_RESERVED_SESSIONS × 该值`（向下取整）个应急 UDS 会话。取值 `1` 表示普通用户可占满全部预留会话，`0` 表示普通用户不可使用预留会话。

**适用连接类型**：该参数仅对应急 UDS 会话生效，不影响普通 TCP 会话，也不改变普通 TCP 会话的容量。普通用户使用 `ogsql user/password@IP:port` 通过 TCP 连接时，`factor=0` 与 `factor=1` 的普通 TCP 会话容量相同，这是预期行为，不能据此判断该参数无效。

**与 SUPER_USER_RESERVED_SESSIONS 的关系**：该参数作用于超级用户预留会话（`SUPER_USER_RESERVED_SESSIONS` 的取值与生效方式见其自身条目）；实际可用的应急 UDS 会话数随两者配置联动计算。普通 TCP 会话与应急 UDS 会话使用不同的容量核算口径，普通 TCP 会话容量见 `SESSIONS` 小节。

**普通用户应急 UDS 连接示例**（在 `ogsql` 中执行，将 `<OGDB_DATA>` 替换为实际数据目录）：

```text
SET UDS_SERVER_PATH = <OGDB_DATA>/protect/uds_emerg.server
CONNECT user/password@uds
```

验证该参数时必须使用上述 `@uds` 连接。未设置应急 UDS 路径或改用 `@IP:port` 的连接不走该校验。

**类型与取值范围**：`OG_TYPE_REAL`；取值范围 `[0,1]`（闭区间）。

**默认值**：1（7.0.0-LTS 实例 `DV_PARAMETERS.DEFAULT_VALUE`）。

**生效方式**：`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`，修改后立即生效，不需要重启。使用 `SCOPE=MEMORY` 仅用于临时验证、不持久化；持久化请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`。

**配置建议**：取值范围为 `[0,1]`，超出该区间会被拒绝。7.0.0-LTS 实测 `ALTER SYSTEM SET NORMAL_USER_RESERVED_SESSIONS_FACTOR = 2 SCOPE=MEMORY;` 报错：

```
OG-00202, The parameter value "NORMAL_USER_RESERVED_SESSIONS_FACTOR" was invalid
```

（视图取值范围 `[0,1]` 可解释该报错。）

**试设与恢复示例**（下列设置值取自7.0.0-LTS 实测设置过的值）：

```sql
-- 试设（7.0.0-LTS 实测设置值 0.5）
ALTER SYSTEM SET NORMAL_USER_RESERVED_SESSIONS_FACTOR = 0.5 SCOPE=MEMORY;

-- 读回：该参数为 immediately 生效，VALUE 与 RUNTIME_VALUE 应同时为新值
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='NORMAL_USER_RESERVED_SESSIONS_FACTOR';

-- 恢复安装后原值（7.0.0-LTS 实例安装后原值为 1，请与实际实例核对后再执行）
ALTER SYSTEM SET NORMAL_USER_RESERVED_SESSIONS_FACTOR = 1 SCOPE=MEMORY;
```

## **OPEN_CURSORS**

**参数描述**：设置单个会话可同时打开的游标数量上限（视图 `RANGE=[1,16384]`）。

**类型与取值范围**：`OG_TYPE_INTEGER`；取值范围 `[1,16384]`。

**默认值**：2000（7.0.0-LTS 实例 `DV_PARAMETERS.DEFAULT_VALUE`）。

**生效方式**：`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`，修改后立即生效，不需要重启。使用 `SCOPE=MEMORY` 仅用于临时验证、不持久化；持久化请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`。

**配置建议**：上限为 16384。7.0.0-LTS 实测 `ALTER SYSTEM SET OPEN_CURSORS = 99999999 SCOPE=MEMORY;` 报错：

```
OG-00210, The value of parameter "OPEN_CURSORS" is too large, at most 16384
```

**试设与恢复示例**（下列设置值取自7.0.0-LTS 实测设置过的值）：

```sql
-- 试设（7.0.0-LTS 实测设置值 3000）
ALTER SYSTEM SET OPEN_CURSORS = 3000 SCOPE=MEMORY;

-- 读回：该参数为 immediately 生效，VALUE 与 RUNTIME_VALUE 应同时为新值
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='OPEN_CURSORS';

-- 恢复安装后原值（7.0.0-LTS 实例安装后原值为 2000，请与实际实例核对后再执行）
ALTER SYSTEM SET OPEN_CURSORS = 2000 SCOPE=MEMORY;
```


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

## **AUTO_INHERIT_USER**

**参数描述**

控制创建用户时是否自动向 `PUBLIC` 授予对新用户的 `INHERIT PRIVILEGES` 权限。`ON` 会执行该授权；`OFF` 不执行。此参数影响后续创建的用户，不应将切换参数视为撤销已有授权。

**类型与取值范围**

`OG_TYPE_VARCHAR`；`OFF`、`ON`。

**默认值**

`OFF`。

**生效方式**

立即生效。

**配置建议**

一般保持 `OFF`。`PUBLIC` 代表所有数据库用户，开启自动授权前应审查权限继承需求及现有授权策略。可通过 `DV_PARAMETERS` 查询参数状态；仅设置成功不能证明实际权限授予行为。

## **ARRAY_STORAGE_OPTIMIZATION**

**参数说明**：数组存储优化开关。单向开关：同一次运行内由 `TRUE` 设回 `FALSE` 会被拒绝。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：`FALSE`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。`SCOPE=MEMORY` 只改内存，重启后回到配置文件中的值；以默认 scope 或 `SCOPE=PFILE` 持久化为 `TRUE` 后，重启仍为 `TRUE`。同一次运行内关闭会被拒绝：

```sql
ALTER SYSTEM SET ARRAY_STORAGE_OPTIMIZATION = FALSE;
OG-90002, [NOTICE]parameter ARRAY_STORAGE_OPTIMIZATION is TRUE now, and it is forbidden to set back to FALSE, or there is compatible problem for array data
```

**配置建议**：启用前必须确认存量数据不含数组类型。回退方式：仅以 `SCOPE=MEMORY` 启用时重启即回到配置文件值；已持久化为 `TRUE` 的，需修改参数配置文件后再重启。

## **BUILD_DATAFILE_PARALLEL**

**参数说明**：是否并行构建数据文件。并行路径在单个数据文件创建或扩展达到 `1 GiB` 时触发，小文件或普通建表不会因此加速。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：`FALSE`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：建库或大批量建表、且单文件规模达到 `1 GiB` 时开启可缩短耗时；并行度受 CPU 与 I/O 限制。

## **CBO**

**参数说明**：基于成本的优化器开关。本版本不提供基于规则的优化器，`CBO` 无法关闭，合法取值只有 `ON`。

**取值范围**：字符串，`ON`。

**默认值**：`ON`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。设为 `OFF` 会被拒绝，写成带引号的 `'OFF'` 则先报语法错误：

```sql
ALTER SYSTEM SET CBO = OFF;
OG-00101, Capability: RBO not supported

ALTER SYSTEM SET CBO = 'OFF';
OG-00601, [1:24]Sql syntax error: OFF or ON expected
```

**配置建议**：本版本只能使用 CBO，无需也无法调整。

## **CBO_HINT_ENABLED**

**参数说明**：是否启用 CBO 相关的 Hint。

**取值范围**：布尔值，`FALSE, TRUE`。

**默认值**：`TRUE`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：排查 Hint 导致的执行计划异常时可临时关闭做对照测试。

## **CBO_INDEX_CACHING**

**参数说明**：优化器**假定**的索引块缓存命中百分比。该参数只参与索引访问的成本估算，不分配缓存。

**取值范围**：整数，`[0,100]`。

**默认值**：`0`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：仅在需要让优化器更倾向走索引时调整；取值是成本模型的假设，不代表真实缓存大小。

## **CBO_PATH_CACHING**

**参数描述**

优化器执行路径缓存（path cache）的条目上限，用于缓存 SQL 的执行路径，减少重复的路径枚举与代价计算。

**取值范围**

整数，`[1,16]`（对应内核常量 `CBO_MIN_PATH_CACHING` / `CBO_MAX_PATH_CACHING`）。

说明：当前版本的越界报错把上限写成了下限——设置 17 会报 `OG-00210, The value of parameter "CBO_PATH_CACHING" is too large, at most 1`；实际 2~16 均可正常设置。

**默认值**

`3`。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**

默认值 3 可满足多数负载；同一实例上大量结构相似的 SQL 反复硬解析时，可适当调大以减少重复优化开销。上限为 16，调大后优化器内存占用增加，不宜当作通用性能开关。

## **CREATE_INDEX_PARALLELISM**

**参数描述**

创建索引时的并行度。0 表示不启用并行建索引；非 0 时按该值并行扫描、排序并构建索引。

**取值范围**

整数，`[0, 10]`。

**默认值**

`0`。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**

大表建索引可临时设为 2~4 缩短构建时间；小表或 I/O 已饱和时保持 0，避免并行放大 I/O 压力。立即生效，只影响之后发起的建索引语句，不改写已有索引。

## **CBO_INDEX_COST_ADJ**

**参数说明**：索引访问成本系数。`100` 表示不调整；小于 `100` 降低索引访问成本、更倾向走索引，大于 `100` 提高索引访问成本。

**取值范围**：整数，`[1,10000]`。

**默认值**：`100`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：用于在索引与全表扫描之间偏移成本判断；调整属调优手段，需配合执行计划分析。

## **SSL_KEY**

**参数说明**：SSL 私钥文件路径。

**取值范围**：字符串（文件路径）；参数视图未提供范围。

**默认值**：（空）

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：私钥文件按最小权限设置：运行用户可读，其他用户不可读。

## **SSL_KEY_PASSWORD**

**参数说明**：SSL 私钥密码。取值属于口令，查询结果与日志中避免明文展示。

**取值范围**：字符串（口令）；参数视图未提供范围。

**默认值**：（空）

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：私钥无密码保护时保持为空；有密码保护时通过安全渠道配置，不回显、不入文档。

## **SSL_PERIOD_DETECTION**

**参数说明**：证书检测周期，单位天。检测周期不得大于 `SSL_EXPIRE_ALERT_THRESHOLD`，超出时 SSL 初始化路径会报错并提示 SSL disabled。

**取值范围**：整数，`[1,180]`。

**默认值**：`7`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：检测越频繁越早发现问题但开销略增；设置时同时确认告警阈值不小于检测周期。

## **SSL_VERIFY_PEER**

**参数说明**：是否校验对端证书。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：`FALSE`

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：双向认证场景开启；开启前确认对端证书已被 `SSL_CA` 信任，否则建链失败。

## **BACKUP_RETRY**

**参数描述**

控制数据库备份在满足内核重试条件时是否尝试重试。源码中的重试路径还会检查失败原因、清理待重试备份集并等待集群 reform 完成；该参数不表示所有备份失败都会自动重试。

**类型与取值范围**

`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**

`TRUE`。

**生效方式**

`DV_PARAMETERS.EFFECTIVE` 标记为 `immediately`。设置及读回成功不能证明实际备份重试路径已采用新值，还需在具备重试条件的隔离环境做功能验证。

**配置建议与示例**

通常保持 `TRUE`。以下示例仅用于无备份任务时验证设置接口，假设原值为 `TRUE`；验证后立即恢复，不代表已完成备份故障重试测试。

```sql
ALTER SYSTEM SET BACKUP_RETRY = FALSE SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'BACKUP_RETRY';
ALTER SYSTEM SET BACKUP_RETRY = TRUE SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'BACKUP_RETRY';
```

## **NBU_BACKUP_TIMEOUT**

**参数描述**

向 NBU 代理**发送数据时的等待超时，单位为秒**。

`bak_agent_send`（`pkg/src/kernel/backup/bak_common.c`）把该值乘 `MILLISECS_PER_SECOND` 后作为 `cs_uds_send_timed` 的等待上限；接收侧使用另一个默认超时参数。它**不是整个备份任务的执行上限**——备份总时长超过该值不会因此直接超时。

**取值范围**

整数，`[1,4294967295]`，单位秒。

**默认值**

`90`。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**

仅在向 NBU 发送阻塞、介质背压等场景评估调大；不要按备份集大小直接调整。

## **BATCH_FLUSH_CAPACITY**

**参数描述**

仅在启用 DBStor（`ENABLE_DBSTOR=TRUE`）且启用 DBStor 批量刷盘（`ENABLE_DBSTOR_BATCH_FLUSH=TRUE`）时，限制数据库写入线程在该刷盘路径中一批异步脏页写入的数量。文件系统等未进入此路径的部署，不应把它当作通用的检查点刷盘调节参数。增大该值可能改变该路径的单批 I/O 请求规模，实际效果取决于工作负载和存储能力。

**类型与取值范围**

`OG_TYPE_INTEGER`；整数 `[1, 4096]`，单位为页。

**默认值**

`160`。

**生效方式**

重启生效。设置接口返回成功后，应分别查看 `VALUE` 与 `RUNTIME_VALUE`；配置值变化不能证明当前写入线程已采用新批次大小。

**配置建议与示例**

未启用 DBStor 批量刷盘时保持默认值；在启用该功能的部署中，调整前应评估存储 I/O 和内存负载。生产持久调整需通过 `SCOPE=PFILE` 写入配置并安排重启窗口。以下是在 7.0.0 单节点文件系统实例上验证过的临时设置接口示例，假设原值为 `160`；示例会恢复原值，不重启数据库，也未验证 DBStor 批量刷盘效果。

```sql
ALTER SYSTEM SET BATCH_FLUSH_CAPACITY = 161 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'BATCH_FLUSH_CAPACITY';
ALTER SYSTEM SET BATCH_FLUSH_CAPACITY = 160 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'BATCH_FLUSH_CAPACITY';
```

## **BLOCK_REPAIR_ENABLE**

**参数描述**

控制自动块修复开关。源码中的修复任务还要求存在有效备节点，并受 `BLOCK_REPAIR_TIMEOUT` 限制；单独打开开关不保证坏块可以修复。

**类型与取值范围**

`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**

`FALSE`。

**生效方式**

立即生效。

**配置建议与示例**

仅在具备可用备节点、已确认修复流程和超时设置时考虑启用。单节点环境无法验证自动块修复功能。以下示例假设原值为 `FALSE`，只验证参数设置和读回，不制造坏块。

```sql
ALTER SYSTEM SET BLOCK_REPAIR_ENABLE = TRUE SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'BLOCK_REPAIR_ENABLE';
ALTER SYSTEM SET BLOCK_REPAIR_ENABLE = FALSE SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'BLOCK_REPAIR_ENABLE';
```

## **BUF_POOL_NUM**

**参数描述**

设置数据缓冲区的缓冲池分区数量。启动时若 `DATA_BUFFER_SIZE` 不足以让每个配置分区达到 256 MiB，内核会降低实际分区数，因此参数配置值不一定等于最终创建的分区数。

**类型与取值范围**

`OG_TYPE_INTEGER`；整数 `[1,128]`。不支持 `0`。

**默认值**

当前版本内核注册默认值为 `1`。安装器或管理员可能显式写入同一个数值；即使 `VALUE`、`RUNTIME_VALUE` 和 `DEFAULT_VALUE` 都为 `1`，`ISDEFAULT` 也可能为 `FALSE`，应另查配置文件。

**生效方式**

重启生效。仅设置成功或 `VALUE` 改变，不能证明当前缓冲池数量已改变。

**配置建议与示例**

与 `DATA_BUFFER_SIZE` 和服务器可用内存一起规划。资源有限时不要照搬大型性能测试中的高分区数。生产持久调整需按 `SCOPE=PFILE` 和数据库重启流程处理。修改前先查询当前实例的 `VALUE`、`RUNTIME_VALUE`，并核对持久化配置中的原值；下方恢复为 `1` 仅适用于原配置值为 `1` 的实例。若原值不是 `1`，须将恢复命令中的 `1` 换成事先记录的原值。以下是在 7.0.0 实例上验证过的临时设置接口示例，不重启或重新分配缓冲池。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE, DEFAULT_VALUE FROM DV_PARAMETERS WHERE NAME = 'BUF_POOL_NUM';
ALTER SYSTEM SET BUF_POOL_NUM = 2 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'BUF_POOL_NUM';
-- 仅当修改前配置值为 1 时执行；否则改用记录的原值。
ALTER SYSTEM SET BUF_POOL_NUM = 1 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'BUF_POOL_NUM';
```

## **BUILD_DATAFILE_PREALLOCATE**

**参数描述**

控制创建、扩展或恢复数据文件时是否向底层文件操作传递预分配标志。仅切换参数不会自行创建或扩展数据文件。

**类型与取值范围**

`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**

`FALSE`。

**生效方式**

立即生效。

**配置建议与示例**

启用前应核对目标文件系统的可用空间及数据文件增长计划；预分配方式的实际磁盘效果还需结合文件系统和具体文件操作验证。以下示例假设原值为 `FALSE`，不执行任何数据文件操作。

```sql
ALTER SYSTEM SET BUILD_DATAFILE_PREALLOCATE = TRUE SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'BUILD_DATAFILE_PREALLOCATE';
ALTER SYSTEM SET BUILD_DATAFILE_PREALLOCATE = FALSE SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'BUILD_DATAFILE_PREALLOCATE';
```

## **COMMIT_MODE**

**参数描述**

控制提交路径中重做日志刷新请求的调度方式。在会话采用 `COMMIT_WAIT_LOGGING=WAIT` 且需要刷新日志时，`IMMEDIATE` 不额外等待合并刷新，`BATCH` 可短暂等待以合并请求；若会话采用 `NOWAIT`，日志提交函数在这段调度逻辑之前返回，`IMMEDIATE` 也不会因此立即发起刷盘。

**类型与取值范围**

`OG_TYPE_VARCHAR`；`BATCH`、`IMMEDIATE`。

**默认值**

`IMMEDIATE`。

**生效方式**

`DV_PARAMETERS.EFFECTIVE` 标记为 `immediately`。执行 `ALTER SYSTEM SET` 时，通知函数更新全局值和执行设置的当前会话；之后真正新初始化的会话继承全局值，已存在的其他会话保留各自原有设置。空闲会话复用时不会重新读取该值，因此仅重新连接也不能保证采用新值；应按实际会话核对，不能只凭 `RUNTIME_VALUE` 判断所有会话已切换。

**配置建议与示例**

通常保持 `IMMEDIATE`，并保持 `COMMIT_WAIT_LOGGING=WAIT`。调整前应评估事务延迟、吞吐与故障时的数据持久性要求。以下示例假设原值为 `IMMEDIATE`，只在没有业务事务的受控窗口验证设置接口，随后立即恢复；它不能证明提交性能或持久性。

```sql
ALTER SYSTEM SET COMMIT_MODE = BATCH SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'COMMIT_MODE';
ALTER SYSTEM SET COMMIT_MODE = IMMEDIATE SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'COMMIT_MODE';
```

## **COMMIT_ON_DISCONNECT**

**参数描述**

控制会话失败处理路径中的事务处置：`TRUE` 时该路径尝试调用提交；`FALSE` 时，若会话仍有未结束事务且并非强制终止，则调用回滚。具体结果还取决于此前的处理步骤：例如等待客户端连接失败时，源码先回滚，再进入会话失败处理，因此即使设为 `TRUE`，也不能提交已回滚的事务。该参数不保证断连时一律提交，不能替代应用显式执行 `COMMIT` 或 `ROLLBACK`。

**类型与取值范围**

`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**

`FALSE`。

**生效方式**

`DV_PARAMETERS.EFFECTIVE` 标记为 `reboot`。源码同时存在更新运行开关的通知函数；因此不能仅凭设置成功或元数据推断断连事务行为，变更时应在隔离环境核对运行值并做事务测试。

**配置建议**

保持 `FALSE`，由应用显式决定事务提交或回滚。开启 `TRUE` 可能提交应用原本希望回滚的未完成事务，应先评估一致性风险。生产环境变更需安排维护及恢复方案。

## **COMMIT_WAIT_LOGGING**

**参数描述**

控制提交时是否等待重做日志刷新完成。`WAIT` 等待日志写入确认；`NOWAIT` 可在等待前返回，因此实例异常时可能丢失尚未持久化的已提交事务。

**类型与取值范围**

`OG_TYPE_VARCHAR`；`WAIT`、`NOWAIT`。

**默认值**

`WAIT`。

**生效方式**

`DV_PARAMETERS.EFFECTIVE` 标记为 `immediately`。执行 `ALTER SYSTEM SET` 时，通知函数更新全局值和执行设置的当前会话；之后真正新初始化的会话继承全局值，已存在的其他会话保留各自原有设置。空闲会话复用时不会重新读取该值，因此仅重新连接也不能保证采用新值；应按实际会话核对，不能只凭 `RUNTIME_VALUE` 判断所有会话已切换。

**配置建议**

一般保持 `WAIT`。只有明确接受相应持久性风险并完成隔离环境验证时才考虑 `NOWAIT`；调整 `COMMIT_MODE` 时也应同时核对本参数。未执行提交事务的参数设置测试不能证明日志持久性。

## **CONTROL_FILES**

**参数描述**

指定数据库控制文件的路径列表。启动加载控制文件时，内核从该配置读取文件名，并尝试打开、读取和校验已有控制文件；若没有配置或所有文件均不可用，数据库无法按正常路径加载控制文件。

**类型与取值范围**

`OG_TYPE_VARCHAR`。文件系统部署可采用括号包围、逗号分隔的路径列表，例如 `(/data/ograc/ctrl1, /data/ograc/ctrl2, /data/ograc/ctrl3)`。路径应指向该实例实际使用的控制文件，并保证运行用户有相应访问权限。`DV_PARAMETERS.RANGE` 显示为 `-`，不代表可使用任意无效路径。

**默认值**

内核注册的默认字符串为空；这不是可直接启动数据库的控制文件配置。实际路径由安装或初始化配置提供，应查询当前实例的配置文件和 `DV_PARAMETERS` 确认。

**生效方式**

`DV_PARAMETERS.MODIFIABLE=FALSE`，不支持通过 `ALTER SYSTEM SET` 修改；视图标记为 `reboot`。不得为了验证设置接口而修改正在使用的路径。

**配置建议**

保持现有有效配置。涉及控制文件迁移或恢复时，应先制定完整的备份、路径校验、停机和回退方案，并在维护窗口按专门流程执行；仅查询或截图不需要改动文件。

## `BUFFER_PAGE_CLEAN_PERIOD`

**参数说明**：控制 Page Clean 定时任务的执行间隔（单位：秒）。  
Page Clean 是一种快速清理 Buffer 中脏页的机制。在常规业务场景中，通常无需启用该定时任务，脏页清理可由 Buffer 淘汰机制自动触发。但在如 TPC-C、Sysbench 等持续高负载的性能测试场景中，若磁盘 I/O 能力较强，可开启此定时任务以加速脏页刷盘。

**取值范围**：整数，[0, 2³² − 1]  
**默认值**：0（表示不启用定时清理）

## `CLUSTER_DATABASE`

**参数说明**：设置数据库是否以集群（多实例）模式部署。`TRUE` 表示集群部署，启用多实例互联（MES）并加载集群相关参数（如 `INSTANCE_ID`、`INTERCONNECT_ADDR`、`INTERCONNECT_PORT` 等）；`FALSE` 表示单实例部署，此时实例 ID 固定为 `0`，集群互联相关参数不参与加载。

**类型与取值范围**：`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**：`FALSE`。

**生效方式**：重启生效（`DV_PARAMETERS.EFFECTIVE=reboot`）。

**配置建议**：单实例部署保持 `FALSE`；集群部署需在安装阶段设置为 `TRUE`，且集群内各实例应保持一致。该开关决定了实例的集群形态，修改会影响实例启动时加载的集群参数集合，应在部署时确定、避免运行期随意变更。

## `CLUSTER_ID`

**参数说明**：设置集群 ID。同一集群内各实例共享同一集群标识；在 `UC`/`UC_RDMA` 传输或 dbstor 存储模式下，该值参与生成实例的 LSID。

**类型与取值范围**：`OG_TYPE_INTEGER`；`[0, 65535]`。

**默认值**：`0`。

**生效方式**：重启生效（`DV_PARAMETERS.EFFECTIVE=reboot`）。

**配置建议**：同一集群内各实例的 `CLUSTER_ID` 应保持一致；不同集群之间应使用不同的 ID，避免标识冲突。修改后需重启实例，建议在部署阶段一次性确定。

## `CLUSTER_NO_CMS`

**参数说明**：设置是否在无 CMS（集群管理服务）的情况下运行集群，用于标识部署形态。

**类型与取值范围**：`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**：`FALSE`。

**生效方式**：不支持通过 `ALTER SYSTEM SET` 修改（`DV_PARAMETERS.MODIFIABLE=FALSE`）；由部署形态决定，通过配置文件设置并在重启后生效。

**配置建议**：由部署形态决定，不建议手工调整。使用 CMS 管理的标准集群保持 `FALSE`；仅在明确的无 CMS 部署场景下才由安装流程写入 `TRUE`。

## `INSTANCE_NAME`

**参数说明**：设置数据库实例名。数据库安装完成后自动为每个实例设置实例名；实例名用于告警日志文件命名（`<实例名>_alarm.log`）等场景。

**类型与取值范围**：`OG_TYPE_VARCHAR`；字符串。`ALTER SYSTEM SET` 设置层上限为 1023 字节（1024 字节报 `OG-00210`，源自通用字符串校验 `OG_PARAM_BUFFER_SIZE=1024`）；实例名实际加载缓冲为 64 字节、有效长度为 63 字节，超过 63 字节会在重启加载时失败。

**默认值**：

- 内核缺省值：`oGRAC`。
- 安装部署值：`ograc`（部署脚本默认写入，见 `ALARM_LOG_DIR` 条目）。

**生效方式**：重启生效（`DV_PARAMETERS.EFFECTIVE=reboot`）。

**配置建议**：一般保持安装部署时写入的实例名。修改实例名会影响依赖实例名的日志命名等行为，建议在部署阶段确定、避免运行期变更。

## `INSTANCE_ID`

**参数说明**：设置数据库实例 ID，集群内不允许重复。非集群模式（`CLUSTER_DATABASE=FALSE`）下该值固定为 `0`。

**类型与取值范围**：`OG_TYPE_INTEGER`；`[0, 63]`。

**默认值**：`0`。

**生效方式**：重启生效（`DV_PARAMETERS.EFFECTIVE=reboot`）。

**配置建议**：集群部署时，为每个实例分配集群内唯一的 ID；单实例部署保持 `0`。实例 ID 影响集群内实例的标识与定位，应在部署阶段确定、避免运行期变更。

## `CPU_GROUP_INFO`

**参数说明**：设置实例绑定的 CPU 分组信息，用于将实例线程绑定到指定 CPU 范围。取值为空格分隔的 CPU 区间，例如 `'2-71 82-151 162-231 242-311'`；值为 `0` 时表示不进行任何 CPU 绑定（默认/保留写法）。具体范围应根据服务器实际 CPU 拓扑（可通过 `lscpu` 确定）配置，通常在每个 NUMA 对应的 CPU 范围中扣除预留核。

**类型与取值范围**：`OG_TYPE_VARCHAR`；参数视图未提供范围（`DV_PARAMETERS.RANGE` 为 `-`）。

**默认值**：`0`（表示不进行 CPU 绑定）。

**生效方式**：重启生效（`DV_PARAMETERS.EFFECTIVE=reboot`）。

**配置建议**：按服务器实际 CPU 拓扑配置，避免绑定到不存在的 CPU 区间。调整前请先确认目标 CPU 范围，并在维护窗口重启实例以生效。

## `INTERCONNECT_ADDR`

**参数说明**：设置集群内通信服务（MES）监听的地址或域名。同一实例内监听多个地址用逗号分隔，多个实例之间用分号分隔，例如 `node0_ip1,node0_ip2;node1_ip1,node1_ip2`。

**类型与取值范围**：`OG_TYPE_VARCHAR`；有效的 IP 地址或域名。

**默认值**：`127.0.0.1`。

**生效方式**：重启生效（`DV_PARAMETERS.EFFECTIVE=reboot`）。

**配置建议**：集群部署时按各实例实际网卡地址配置，多节点间地址需能互通；单实例部署保持默认值。修改后需重启实例，建议在维护窗口进行。

## `INTERCONNECT_PORT`

**参数说明**：设置集群内通信服务（MES）监听的端口，多个端口用逗号分隔。

**类型与取值范围**：`OG_TYPE_INTEGER`；每个端口 `[1024, 65535]`，多个端口用逗号分隔。

**默认值**：

- 内核缺省值：`1611`。
- 安装部署常见值：`1601` 或 `1601,1602`（与 `LSNR_PORT` 的内核缺省 1611 错开）。

**生效方式**：重启生效（`DV_PARAMETERS.EFFECTIVE=reboot`）。

**配置建议**：修改前确认新端口未被其他进程占用，且与集群内其他通信端口（如 `LSNR_PORT`）不冲突；多实例部署时各实例的端口配置需与部署规划一致。

## `INTERCONNECT_BY_PROFILE`

**参数说明**：设置 MES 初始化时是否按 profile 中的地址和端口连接其他实例。`TRUE` 时对每个其他实例调用 `mes_connect()` 建连；`FALSE` 时跳过初始化建连，但集群 reform 之后仍会另行建连（`rc_mes_connect()`）。

**类型与取值范围**：`OG_TYPE_BOOLEAN`；`FALSE`、`TRUE`。

**默认值**：`FALSE`。

**生效方式**：重启生效（`DV_PARAMETERS.EFFECTIVE=reboot`）。

**配置建议**：一般保持默认值；如需调整，请确认部署形态下通信服务建连时机的要求，并在维护窗口重启实例以生效。

## `INTERCONNECT_CHANNEL_NUM`

**参数说明**：设置内部通信（MES）连接通道的数量。

**类型与取值范围**：`OG_TYPE_INTEGER`；`[1, 32]`。

**默认值**：

- 内核缺省值：`1`。
- 安装部署值：`3`（UC/UC_RDMA 且非 file 模式）或 `32`（其他模式），由部署脚本写入。

**生效方式**：重启生效（`DV_PARAMETERS.EFFECTIVE=reboot`）。

**配置建议**：无明确需求时保持当前部署值。调大通道数可提升 MES 通信并发能力，但会增加资源占用；调整前请结合集群节点间的通信压力评估，并在维护窗口重启实例以生效。

## `INTERCONNECT_TYPE`

**参数说明**：设置节点间通信（MES）使用的协议类型。取值 `TCP`、`UC`、`UC_RDMA`，分别对应 TCP 传输、统一通信协议、统一通信协议 + RDMA；其中 `UC` 在节点内进程间使用共享内存、节点间使用 TCP。

**取值范围**：`TCP`、`UC`、`UC_RDMA`（参数视图 `RANGE` 为 `TCP,UC,UC_RDMA`）。

**默认值**

- 内核缺省值：`TCP`。
- 安装部署值随部署形态而定：随附的《数据库参数配置说明》记载"默认值 TCP，安装默认值为 UC"（见 `database_administration_guide/data_object_management/parameter_description.md` 的 INTERCONNECT_TYPE 条目），请以实际配置文件为准。

**生效方式**：重启生效（参数视图 `EFFECTIVE=reboot`）。该参数**不能通过 SQL 修改**：执行 `ALTER SYSTEM SET` 会被拒绝（报错原文见下）。修改须通过集群配置文件完成并重启。

```sql
ALTER SYSTEM SET INTERCONNECT_TYPE = 'UC';
OG-00219, The parameter "INTERCONNECT_TYPE" is not modifiable with this option
```

> 说明：参数视图中该参数的 `MODIFIABLE` 为 `TRUE`，但 SQL 修改实际被拒——`MODIFIABLE` 列不能单独作为"可通过 SQL 修改"的判据，请以实测与配置方式为准。

**配置建议**：多节点部署时各节点的协议类型须保持一致；协议变更影响节点间传输行为，修改前确认所有节点支持目标协议，并安排在维护窗口重启。

## `LSNR_ADDR`

**参数说明**：设置数据库监听地址，支持配置多个地址（英文逗号分隔，最多 8 个）。除配置文件外，还支持通过 `ALTER SYSTEM ADD/DELETE LSNR_ADDR` 语法动态增删监听地址（见 `sql_reference/alter_system.md` 的 LSNR_ADDR 条目）。

**取值范围**：有效的 IP 地址或域名，多地址用英文逗号分隔；参数视图未提供范围。

**默认值**：`127.0.0.1`。

**生效方式**：参数视图为 `EFFECTIVE=reboot`（配置文件修改后重启生效）。另有一条**动态语法路径**：`ALTER SYSTEM ADD/DELETE LSNR_ADDR` 执行后立即生效——参数读回值即时更新，`ss -ltnp` 可观察到新地址的监听套接字，无需重启。两条路径的语义不同：前者改的是参数值（重启后生效）；后者是对监听地址列表的增删，默认同时写入参数配置文件，增删后立即生效。

**配置建议**：

- 增加一个不存在于本机网卡的 IP 会直接报错（`OG-00259`）。
- 删除正在使用的监听地址会导致相关连接中断。
- `ALTER SYSTEM ADD/DELETE LSNR_ADDR` 默认按持久化处理：既更新运行时监听，也同步写入参数配置文件，一般无需再手工修改配置文件；需要回滚时反向执行 `DELETE` / `ADD` 即可。

**示例**（`192.0.2.0/24` 为文档示例网段）：

```sql
-- 边界：非本机网卡地址被拒绝
ALTER SYSTEM ADD LSNR_ADDR '192.0.2.77';
-- OG-00259, IP address 192.0.2.77 is not local ip, please check your ifconfig

-- 动态添加本机网卡地址（立即生效）
ALTER SYSTEM ADD LSNR_ADDR '<本机网卡IP>';
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='LSNR_ADDR';
-- VALUE = RUNTIME_VALUE = 127.0.0.1,<本机网卡IP>
-- ss -ltnp 可同时看到 127.0.0.1:1611 与 <本机网卡IP>:1611 两个监听

-- 动态删除（还原）
ALTER SYSTEM DELETE LSNR_ADDR '<本机网卡IP>';
```

## `LSNR_PORT`

**参数说明**：设置数据库监听端口。

**取值范围**：整数，`[1024,65535]`。

**默认值**：`1611`。

**生效方式**：重启生效（`EFFECTIVE=reboot`）。两种 scope 的语义不同：

- `SCOPE=MEMORY`：只改内存中的参数值（`VALUE=1612`、`RUNTIME_VALUE=1611`），**不写入参数配置文件，重启后不应用**（仍使用原来的 1611）。
- 默认 scope（`SCOPE=BOTH`）或 `SCOPE=PFILE`：写入参数配置文件，**重启后 `RUNTIME_VALUE` 才等于新端口**，届时需同步调整客户端连接端口。

生产环境修改请在维护窗口进行，修改前备份参数配置文件。

**配置建议**：

- 修改监听端口会导致既有连接全部需要改用新端口，请安排在维护窗口。
- 修改前确认新端口未被其他进程占用，且与集群内其他通信端口不冲突。

**示例**：

```sql
-- 语义演示（SCOPE=MEMORY：只改内存值，配置文件不变，重启后仍为 1611）
ALTER SYSTEM SET LSNR_PORT = 1612 SCOPE=MEMORY;
SELECT NAME, DATATYPE, RANGE, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='LSNR_PORT';
-- VALUE = 1612, RUNTIME_VALUE = 1611

-- 持久化修改（默认 SCOPE=BOTH：写入配置文件，重启后生效）
ALTER SYSTEM SET LSNR_PORT = 1612;
-- 重启（deploy stop / deploy start）后 RUNTIME_VALUE = 1612，同时调整客户端连接端口

-- 还原（默认 SCOPE=BOTH，重启后恢复 1611）
ALTER SYSTEM SET LSNR_PORT = 1611;
```

## `OG_CLUSTER_STRICT_CHECK`

**参数说明**：设置集群状态的严格检查开关。开启后对集群状态执行严格校验。

**取值范围**：布尔值，`FALSE` / `TRUE`。

**默认值**

- 内核缺省值：`TRUE`。
- 部署默认值：`TRUE`（安装/预装路径默认值；实际以部署配置为准）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设为 TRUE → 立即读回 `VALUE=RUNTIME_VALUE=TRUE`；还原 FALSE → 立即读回 FALSE/FALSE，无需重启。

**配置建议**：关闭严格检查会放宽集群状态校验；单节点部署与多节点部署的校验行为可能不同，调整前请确认部署形态与业务要求。修改立即生效，请评估对在线业务的影响。本次验证实例的当前值为 `FALSE`（取值来源未核实，仅作实例状态参考）。

**示例**：

```sql
ALTER SYSTEM SET OG_CLUSTER_STRICT_CHECK = TRUE;    -- 立即生效
SELECT NAME, DATATYPE, RANGE, DEFAULT_VALUE, VALUE, RUNTIME_VALUE
  FROM DV_PARAMETERS WHERE NAME='OG_CLUSTER_STRICT_CHECK';
-- DEFAULT_VALUE = TRUE, VALUE = RUNTIME_VALUE = TRUE

ALTER SYSTEM SET OG_CLUSTER_STRICT_CHECK = FALSE;   -- 还原为本次验证前的取值（该实例为 FALSE）
```

## `ALARM_LOG_DIR`

**参数说明**：设置告警日志的存储目录。告警日志文件名为 `<实例名>_alarm.log`（取值来自 `INSTANCE_NAME` 参数：内核缺省值为 `oGRAC`，部署脚本默认写入 `ograc`）；参数未配置时，告警日志写入数据目录下的 `log` 子目录。告警日志的开启条件（`_LOG_LEVEL` 大于 0）与命名规则见《日志管理》的 ALARM_LOG_DIR 条目（`database_administration_guide/data_object_management/log_management.md`）。

**取值范围**：目录路径字符串；参数视图未提供范围。

**默认值**：（空）——为空时使用上述默认目录。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。实测：设置为已存在的目录 → 重启 → 读回 `VALUE=RUNTIME_VALUE=<该目录>`，配置已应用。

**配置建议**：

- 路径**必须已存在**：指向不存在的目录会被拒绝（`OG-00601 ... is not an existing folder`）。
- 该参数**不接受空值**：以空值设置会被拒绝；如需恢复默认路径，请删除配置文件中的该键并重启。
- 目录须保证 oGRAC 运行用户有写权限；变更后建议重启后确认告警文件在新目录生成。

**示例**：

```sql
ALTER SYSTEM SET ALARM_LOG_DIR = '/path/to/alarm_log_dir';   -- 持久化（默认 SCOPE=BOTH）
-- 重启后读回 VALUE = RUNTIME_VALUE = /path/to/alarm_log_dir
```

**边界证据**：

```sql
ALTER SYSTEM SET ALARM_LOG_DIR = '';
OG-00601, [1:34]Sql syntax error: " is not an existing folder
```

## `LOG_BUFFER_COUNT`

**参数说明**：设置 Log Buffer 的数量。  
**取值范围**：整数，(0, 128]
**默认值**：4  

**生效方式**

重启生效（7.0.0-LTS 实测 `EFFECTIVE=reboot`）。执行 `ALTER SYSTEM SET` 后 `VALUE` 立即改变、`RUNTIME_VALUE` 不变，重启数据库后 `RUNTIME_VALUE` 才等于新的 `VALUE`。

## `LOG_BUFFER_SIZE`

**参数说明**：定义每个 Log Buffer 的大小，用于缓存 REDO 日志。
适当增大该值有助于提升数据写入性能，应根据实际可用内存进行调整。

**取值范围**：整数，`[1M,1024M]`（字节）。

**默认值**：`4M`。

**生效方式**：重启生效（`EFFECTIVE=reboot`）。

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

**取值范围**：布尔值，`FALSE` / `TRUE`。

**默认值**：`TRUE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设置为 FALSE 后立即读回 `VALUE=RUNTIME_VALUE=FALSE`；还原 TRUE 后立即读回 TRUE/TRUE，无需重启。

**配置建议**：默认开启（内核缺省值 `TRUE`），持续采集 MES 内部通信时延；无需统计时可关闭以降低开销，关闭后相关时延统计不再采集。调整立即生效，不影响已有连接。

**示例**：

```sql
ALTER SYSTEM SET MES_ELAPSED_SWITCH = FALSE;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='MES_ELAPSED_SWITCH';
-- FALSE / FALSE

ALTER SYSTEM SET MES_ELAPSED_SWITCH = TRUE;    -- 还原
```


## `MES_CHANNEL_DEGRADE_TIME_MS`

**参数说明**：设置 MES 通道降级判定的持续时间（毫秒）。默认值 `0` 表示使用引擎默认的 subhealth 判定阈值；当本参数与 `MES_CHANNEL_UPGRADE_TIME_MS` **两者均非 0** 时，毫秒值才换算为纳秒并作为自定义阈值生效（源码 `set_subhealth_threshold`）——仅设置其中一个、另一个仍为 0 时自定义阈值不生效。UC 传输侧的通道行为细节依赖实现，待确认。

**取值范围**：整数，单位为毫秒；参数视图未提供范围。

**默认值**：`0`。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。实测：设为 5000 → `deploy stop` / `deploy start` 重启 → 读回 `VALUE=RUNTIME_VALUE=5000`；还原为 0 → 重启 → 读回 0/0。注意两者的区别：**参数值本身被加载 ≠ 自定义阈值启用**——按上节语义，若另一个通道参数仍为 0，自定义阈值不生效。默认 scope（`SCOPE=BOTH`）下 `ALTER SYSTEM SET` 既更新内存中的参数值（`VALUE` 立即变化）又写入参数配置文件；本参数为重启生效，`RUNTIME_VALUE` 在重启后才更新为新值。

**配置建议**：参数视图未提供取值区间，调整前请在测试环境验证；单节点部署下 MES 通道的降级行为与多节点部署可能不同，无明确需求时建议保持默认值。

**示例**：

```sql
ALTER SYSTEM SET MES_CHANNEL_DEGRADE_TIME_MS = 5000;   -- 省略 scope：默认 SCOPE=BOTH，写入配置文件
-- 执行 deploy stop / deploy start 重启后读回
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='MES_CHANNEL_DEGRADE_TIME_MS';
-- 5000 / 5000

ALTER SYSTEM SET MES_CHANNEL_DEGRADE_TIME_MS = 0;      -- 还原
-- 重启后读回 0 / 0
```

## `MES_CHANNEL_UPGRADE_TIME_MS`

**参数说明**：设置 MES 通道升级判定的持续时间（毫秒）。默认值 `0` 表示使用引擎默认的 subhealth 判定阈值；与 `MES_CHANNEL_DEGRADE_TIME_MS` **两者均非 0** 时自定义阈值才生效（源码 `set_subhealth_threshold`），仅设置其中一个不生效。UC 传输侧的通道行为细节依赖实现，待确认。

**取值范围**：整数，单位为毫秒；参数视图未提供范围。

**默认值**：`0`。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。实测：设为 5000 → 重启 → 读回 `VALUE=RUNTIME_VALUE=5000`；还原为 0 → 重启 → 读回 0/0。注意两者的区别：**参数值本身被加载 ≠ 自定义阈值启用**——按上节语义，若另一个通道参数仍为 0，自定义阈值不生效。默认 scope（`SCOPE=BOTH`）下 `ALTER SYSTEM SET` 既更新内存中的参数值（`VALUE` 立即变化）又写入参数配置文件；本参数为重启生效，`RUNTIME_VALUE` 在重启后才更新为新值。

**配置建议**：同 `MES_CHANNEL_DEGRADE_TIME_MS`。

**示例**：

```sql
ALTER SYSTEM SET MES_CHANNEL_UPGRADE_TIME_MS = 5000;   -- 持久化（默认 SCOPE=BOTH）
-- 重启后读回 5000 / 5000
ALTER SYSTEM SET MES_CHANNEL_UPGRADE_TIME_MS = 0;      -- 还原
```

## `MES_CPU_INFO`

**参数说明**：设置 MES 模块使用的 CPU 信息。**可接受的取值格式未确认**：7.0.0-LTS 实测中，形如 `1-3` 的 CPU 区间与任意字符串均被拒绝（报错原文见下），该参数接受的格式需结合产品实现确认；本节仅描述参数配置接口层面的实测结果。

**取值范围**：`OG_TYPE_VARCHAR`；参数视图未提供范围。

**默认值**：（空）。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：可接受格式未确认前，请勿在生产环境调整。实例启动日志中同类参数 `CPU_GROUP_INFO` 的取值为 `1-3` 形式，可供参考，但同一形式用于本参数仍被拒绝。

**边界证据**：

```sql
ALTER SYSTEM SET MES_CPU_INFO = '1-3' SCOPE=MEMORY;
OG-00601, [1:33]Sql syntax error: expected end but '1-3' found

ALTER SYSTEM SET MES_CPU_INFO = 'grac-verify';
OG-00601, [1:33]Sql syntax error: expected end but 'grac-verify' found
```

## `MES_CRC_CHECK_SWITCH`

**参数说明**：设置 MES 消息的 CRC 校验开关。开启后对 MES 消息启用 CRC 校验；校验的覆盖范围属实现细节，**待确认**。

**取值范围**：布尔值，`FALSE` / `TRUE`（参数视图 `RANGE` 为 `FALSE,TRUE`）。

**默认值**：`TRUE`。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。实测：设为 FALSE → 重启 → 读回 `RUNTIME_VALUE=FALSE`；还原 TRUE → 重启 → 读回 TRUE/TRUE。

**配置建议**：关闭校验会失去 MES 消息的完整性校验能力。生产环境建议保持 `TRUE`；确需关闭时请评估通信环境的可信度，并在验证后恢复。

**示例**：

```sql
ALTER SYSTEM SET MES_CRC_CHECK_SWITCH = FALSE;   -- 持久化（默认 SCOPE=BOTH）
-- 重启后读回 FALSE / FALSE
ALTER SYSTEM SET MES_CRC_CHECK_SWITCH = TRUE;    -- 还原
-- 重启后读回 TRUE / TRUE
```

## `MES_POOL_SIZE`

**参数说明**：设置 MES 模块的内存池大小。该参数的具体消费方式（池数量或容量、单位换算）在 7.0.0-LTS 的公开文档与安装包中未见说明，**实现细节待确认**；本节仅描述参数配置接口层面的实测结果。

**取值范围**：整数，`[256,16384]`。

**默认值**：`256`。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。实测：设为 300 → 重启 → 读回 `RUNTIME_VALUE=300`；还原 256 → 重启 → 读回 256/256。

**配置建议**：调整会影响 MES 相关的内存占用，请结合实例总体内存余量评估；建议先小幅偏移验证，实例内存不足时可能导致启动失败，需预留回滚方案。

**示例**：

```sql
ALTER SYSTEM SET MES_POOL_SIZE = 300;   -- 持久化（默认 SCOPE=BOTH）
-- 重启后读回 300 / 300
ALTER SYSTEM SET MES_POOL_SIZE = 256;   -- 还原（下限值）
-- 重启后读回 256 / 256
```

## `MES_SSL_CRT_KEY_PATH`

**参数说明**：设置 MES 的 SSL 证书密钥路径。7.0.0-LTS 实测：**该参数要求路径指向已存在的目录**——指向已存在的目录设置成功；指向该目录下不存在的文件被拒绝。

**取值范围**：字符串路径；参数视图未提供范围。

**默认值**：（空）。单节点、未启用 SSL（`MES_SSL_SWITCH=FALSE`）的部署下为空。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：与 `MES_SSL_SWITCH`、`MES_SSL_KEY_PWD` 联动——**开启 SSL 前必须先配置有效的证书目录与密钥口令（口令须为 Base64 编码）**。7.0.0-LTS 实测：在未配置有效证书的情况下将 `MES_SSL_SWITCH` 持久化为 TRUE 并重启，ogracd 无法启动（详见 issue #62 的边界证据）；路径须为已存在目录，且 oGRAC 运行用户具备读权限。

**边界证据**：

```sql
ALTER SYSTEM SET MES_SSL_CRT_KEY_PATH = '<已存在目录>';
Succeed.

ALTER SYSTEM SET MES_SSL_CRT_KEY_PATH = '<已存在目录>/grac.crt';
OG-00601, [1:41]Sql syntax error: <已存在目录>/grac.crt is not an existing folder
```

## `MES_SSL_KEY_PWD`

**参数说明**：设置 MES 的 SSL 证书密钥口令。属敏感参数：**口令值不应写入文档、不应出现在任何公开截图或平台字段中**。7.0.0-LTS 实测：可通过 `SCOPE=MEMORY` 临时设置（不写入参数配置文件），设置返回 `Succeed.`，读回可见值——因含明文口令，不提供该参数的公开截图。

**取值须为 Base64 编码后的口令**：明文口令可被 `ALTER SYSTEM SET` 接受，但实例启动时解码失败；应填写对明文口令做 Base64 编码后的字符串。

**取值范围**：字符串；参数视图未提供范围。

**默认值**：（空）。单节点、未启用 SSL 的部署下为空。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：与 `MES_SSL_SWITCH`、`MES_SSL_CRT_KEY_PATH` 联动——开启 SSL 前必须先配置有效的证书目录与本口令。生产环境建议通过配置文件管理并控制文件权限，避免口令以明文形式出现在 SQL 历史或日志中；证书与口令须匹配同一套密钥。

**示例**（口令以占位符表示）：

```sql
-- 口令先做 Base64 编码（明文不要直接写进 SQL）
--   echo -n '<明文口令>' | base64
-- 仅用于临时验证：SCOPE=MEMORY 不写入参数配置文件，重启后失效
ALTER SYSTEM SET MES_SSL_KEY_PWD = '<BASE64 编码后的口令>' SCOPE=MEMORY;
```

## `MES_SSL_SWITCH`

**参数说明**：设置 MES 的 SSL 加密开关。开启后 MES 模块启用 SSL 加密传输。

**取值范围**：布尔值，`FALSE` / `TRUE`。

**默认值**：`FALSE`。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**重要边界（7.0.0-LTS 实测）**：在**未配置有效证书目录与密钥口令**的情况下，将本参数持久化为 `TRUE` 并重启，**ogracd 进程无法启动**（cms 正常启动，ogracd 未起来）；回滚配置文件中该参数为 `FALSE` 后重启恢复。该现象表明本开关与证书配置强耦合：**开启前必须先完成 `MES_SSL_CRT_KEY_PATH` 与 `MES_SSL_KEY_PWD` 的有效配置**。失败时的具体报错以引擎日志为准（属实现细节，待确认），本节只给出可复现的操作序列与结果。

**配置建议**：

- 单节点、未启用 SSL 的部署建议保持默认 `FALSE`。
- 确需开启时按"先配置证书目录与密钥口令 → 再置本参数为 TRUE → 重启验证"的顺序操作，并预留配置文件备份以便回滚。
- 不建议在持久化开启后首次重启前关闭已有连接；重启失败时应优先回滚本参数。

```sql
-- 可复现的操作序列（不建议在生产环境重放）
ALTER SYSTEM SET MES_SSL_SWITCH = TRUE;    -- 持久化（默认 SCOPE=BOTH）
-- deploy stop / deploy start 重启
-- 结果：cms start success，ogracd 未启动（实例不可用）
-- 回滚：配置文件中恢复 MES_SSL_SWITCH = FALSE → 重启 → 恢复
```

## `SESSIONS`

**参数说明**：设置数据库实例中并发会话（Session）的最大数量。实际运行时的并发会话数不得超过此值。

### 会话组成说明

- **系统预留会话**：
  - 固定 32 个：用于内部任务（如资源回收、Checkpoint 等）
  - `PARALLEL_MAX_THREADS` 个：用于 SQL 并行执行框架
  - 根据实例配置追加的内部预留：
    - 集群部署：`OGRAC_TASK_NUM`、`INTERCONNECT_CHANNEL_NUM`，以及 DTC SQL 和后台会话（当前实现合计 4 个）
    - RBP：启用 `USE_RBP` 时预留 8 个；集群 RBP 实时分析还会追加解析与页面属主等工作会话
    - 恢复：`LOG_REPLAY_PROCESSES > 1` 时的 `LOG_REPLAY_PROCESSES` 与 `REPLAY_PRELOAD_PROCESSES`，以及并行日志刷盘、双集群和备机页面并行恢复等配置产生的恢复会话
- **应急 UDS 会话**：
  - 使用独立的应急会话池，数量由 `SUPER_USER_RESERVED_SESSIONS` 参数控制
  - 普通用户还受 `NORMAL_USER_RESERVED_SESSIONS_FACTOR` 限制，即最多使用 `SUPER_USER_RESERVED_SESSIONS × NORMAL_USER_RESERVED_SESSIONS_FACTOR`（向下取整）个应急 UDS 会话；该 factor 不作用于普通 TCP 会话
- **普通 TCP 会话**：
  - 至少需配置 1 个，否则数据库无法启动
  - 普通 TCP 会话使用扣除全部内部预留后的剩余会话池，通用容量口径为：`普通 TCP 会话可用容量 = SESSIONS − 32 − PARALLEL_MAX_THREADS − 实际应急预留会话数 − 集群/DTC 预留 − RBP 预留 − 恢复及其他内部预留`
  - 仅在未产生上述额外预留的基础配置下，才可简化为：`SESSIONS − 32 − PARALLEL_MAX_THREADS − SUPER_USER_RESERVED_SESSIONS`

因此，不能只用基础公式推算所有部署形态下的普通 TCP 会话容量。普通 TCP 会话与应急 UDS 会话应分别验证：`NORMAL_USER_RESERVED_SESSIONS_FACTOR` 只改变后者中普通用户可占用的数量。

### 配置建议

- 一般建议设为 `OPTIMIZED_WORKER_THREADS × 1.2`
- 在 DN 节点上，建议 `SESSIONS < OPTIMIZED_WORKER_THREADS`

### 修改生效方式

- **立即生效**：新值 ≥ 初始值 `init_count` 且 ≤ `1.5 × init_count`
- **需重启生效**：新值 < `init_count` 或 > `1.5 × init_count`（但 ≤ 19380）  
  > 其中 `init_count` 为数据库启动时的 `SESSIONS` 值。系统默认预留 50% 的扩容空间用于动态调整，因此实时调整仅支持扩容，不支持缩容。

### 注意事项

1. 修改 `SUPER_USER_RESERVED_SESSIONS` 后需重启生效。
2. 调整 `SESSIONS` 前，请确认 `_MAX_RM_COUNT` 满足约束条件。
3. `_MAX_RM_COUNT` 为 0 时由系统自动计算；显式设置为非 0 值时，须为 64 的倍数，且不小于 `SESSIONS × 1.5` 与 19380 中的较小值。

**取值范围**：整数。

下限 = `32 + PARALLEL_MAX_THREADS + 实际应急预留会话数 + 当前配置的全部其他内部预留 + 1`，其中最后的 `1` 用于至少保留一个普通会话。下限随集群/DTC、RBP 和恢复等配置动态变化，不能固定按 `33 + PARALLEL_MAX_THREADS + SUPER_USER_RESERVED_SESSIONS` 计算；配置过小时，以 `OG-00209` 报错中的 `at least` 数值为准。

上限 = 19380。

**默认值**：200。

## **SUPER_USER_RESERVED_SESSIONS**

**参数描述**

设置实例为超级用户预留的应急会话数量。当普通会话资源耗尽时，超级用户（如 SYSDBA）仍可登录，用于应急处置。

**取值范围**

- 整数，`[1, 32]`。

**默认值**

`10`

**生效方式**

重启生效。

**配置建议**

- 一般保持默认值。
- 预留过大会占用会话资源，减少普通用户可用会话数；过小则可能在资源紧张时无法保证超级用户登录。

## **UNAUTH_SESSION_EXPIRE_TIME**

**参数描述**

设置未完成认证的会话允许存活的最长时间，单位为秒。会话建立后若未在该时间内完成认证，会被断开。

**取值范围**

- 无符号整数，`[0, 4294967295]`，单位为秒。

**默认值**

`60`

**生效方式**

立即生效。

**配置建议**

- 一般保持默认值。
- 取值过小可能导致正常认证流程被误断开；取值过大则未认证连接占用资源的时间变长。

## **ENABLE_ACCESS_DC**

**参数说明**：控制访问 SYS 数据字典对象时，ANY 类系统权限是否生效。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：内核默认值 `TRUE`；7.0.0-LTS 安装值为 `FALSE`（部署覆盖）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：按数据字典访问权限要求决定；调整前确认依赖 ANY 类系统权限的访问路径受影响范围。

## **ENABLE_PASSWORD_CIPHER**

**参数说明**：控制 `CREATE USER` / `ALTER USER` 是否允许使用密文口令。为 `FALSE` 时使用密文口令会被拒绝；该参数不改变口令的存储方式。

**取值范围**：布尔值，`FALSE, TRUE`。

**默认值**：`TRUE`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：保持默认 `TRUE`。关闭后不允许用密文口令建用户或改口令。

## **ENABLE_SYSDBA_LOGIN**

**参数说明**：是否允许 SYSDBA 身份登录。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：`TRUE`

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：关闭可提升安全性，但必须同时确保有其他管理通道可用；生产环境调整前先备份配置文件。

## **ENABLE_SYSDBA_REMOTE_LOGIN**

**参数说明**：是否允许 SYSDBA 远程登录。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：`FALSE`

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：默认仅允许本机 SYSDBA 登录，安全性更高；确需远程运维时再开启，并配合网络访问控制。

## **HAVE_SSL**

**参数说明**：SSL 运行状态位，由实例在 SSL 初始化成功或失败后回写；证书与套件由 `SSL_*` 系列参数配置。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：`FALSE`

**生效方式**：**只读参数**（`MODIFIABLE=FALSE`、`EFFECTIVE=reboot`），不能通过 `ALTER SYSTEM` 打开：

```sql
ALTER SYSTEM SET HAVE_SSL = TRUE;
OG-00203, HAVE_SSL is a readonly parameter
```

**配置建议**：启用 SSL 需配置 `SSL_*` 系列与证书文件，实例 SSL 初始化成功后该状态位随之为 `TRUE`。

## **KMC_KEY_FILES**

**参数说明**：KMC 密钥文件路径，由密钥管理组件维护。

**取值范围**：字符串（文件路径）；参数视图未提供范围。

**默认值**：（空）

**生效方式**：**只读参数**（`MODIFIABLE=FALSE`、`EFFECTIVE=reboot`），不能通过 `ALTER SYSTEM` 修改：

```sql
ALTER SYSTEM SET KMC_KEY_FILES = '/tmp/x.key';
OG-00203, KMC_KEY_FILES is a readonly parameter
```

**配置建议**：本参数由密钥管理组件维护，不需要手工设置。

## **REPLACE_PASSWORD_VERIFY**

**参数说明**：修改密码时的校验开关。

**取值范围**：布尔值，`FALSE, TRUE`。

**默认值**：内核默认值 `FALSE`；7.0.0-LTS 安装值为 `TRUE`（部署覆盖）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：开启后改密码需提供原密码校验，安全性更高；按运维流程要求决定。

## **REPLAY_PRELOAD_PROCESSES**

**参数说明**：回放预加载进程数。官网 `SESSIONS` 条目在计算备机可用会话数时引用了本参数。

**取值范围**：整数；`ENABLE_DUAL_CLUSTER=FALSE` 时为 `[0,128]`，为 `TRUE` 时为 `[0,512]`。

> **备注：** `DV_PARAMETERS.RANGE` 显示为 `[0,512]`，实际设置上限取决于 `ENABLE_DUAL_CLUSTER`。

**默认值**：`0`

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：备机预加载可缩短回放启动时间，按 I/O 能力取值；会增加启动期资源占用。

## **REPL_ADDR**

**参数说明**：复制的监听地址。

**取值范围**：字符串（地址）；参数视图未提供范围。

**默认值**：（空）

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：规划多节点复制时再配置，须与对端 `REPL_PORT` 和网络策略一致。

## **XA_SUSPEND_TIMEOUT**

**参数描述**

设置 XA 事务分支挂起后的默认超时时间，单位为秒。挂起分支超过其保存的超时时间后，XA 资源回收检查会对其执行回滚并释放资源。该参数也用于未显式指定专用超时时间时，恢复（resume）挂起 XA 分支的等待。

XA 接口显式指定有效的专用超时时间时，优先使用接口提供的值。该参数不是普通 SQL 执行超时，也不是所有 XA 事务阶段的统一超时。

**取值范围**

- 整数，`[1, 3600]`，单位为秒；参数视图中表示为 `(0,3600]`。
- `0` 不表示无限等待，设置时会被拒绝。

**默认值**

`60`

**生效方式**

立即生效。新发起且采用默认超时的 XA 操作读取新值；已保存超时时间的事务分支不会因为修改该参数而统一重置其超时时间。

**配置建议**

- 根据事务管理器调度、网络延迟和业务允许的挂起时长设置，避免过小导致正常挂起分支被回滚。
- 过大的值会延长挂起事务占用资源的时间。调整前检查 `DV_GLOBAL_TRANSACTIONS`，并与事务管理器的超时策略保持一致。
- 使用 `SCOPE=MEMORY` 可验证当前实例中的修改；持久化方式参见[配置数据库系统](../database_administration_guide/basic_management_of_database_system/configuring_the_database_system.md)。

## **ARCH_CLEAN_IGNORE_BACKUP**

**参数描述**

控制自动清理归档日志时，是否忽略备份恢复点对可清理归档范围的限制。

- `TRUE`：检查归档是否可清理时，不再要求其日志点早于备份恢复点。
- `FALSE`：同时检查恢复点和备份恢复点，保留不满足备份恢复点条件的归档。

该开关不会跳过所有备份保护：正在进行的备份、分阶段备份所需归档以及本地恢复点等仍有独立检查。

**取值范围**

布尔型，`FALSE`、`TRUE`。

**默认值**

`TRUE`

**生效方式**

立即生效。自动清理是否执行，还取决于归档模式、`MAX_ARCH_FILES_SIZE`、清理上下限及归档是否满足清理条件。

**配置建议**

- 需要按备份恢复点保留归档时设置为 `FALSE`，并配合备份计划、归档保存策略和容量监控。
- 设置为 `TRUE` 前，应确认需要的备份恢复链已有可靠的归档保留措施；不能将它理解为无条件删除归档的开关。

## **ARCH_CLEAN_IGNORE_STANDBY**

**参数描述**

控制归档清理受备库恢复进度限制时，是否允许进一步按本地恢复点清理。

- `FALSE`：不启用忽略备库恢复点的额外清理步骤。
- `TRUE`：先按正常恢复点约束清理；若归档大小仍超过清理上限，且本地恢复点与考虑备库后的最小恢复点不同，则允许继续按本地恢复点清理，目标为清理上限对应的容量。

该开关不会绕过本地恢复点及其他仍然适用的归档保护条件，也不表示设置后立即执行一次清理。

**取值范围**

布尔型，`FALSE`、`TRUE`。

**默认值**

`FALSE`

**生效方式**

立即生效。

**配置建议**

- 正常主备部署保持 `FALSE`，为备库追赶保留需要的归档。
- 设置为 `TRUE` 可能使落后备库缺少追赶所需归档。仅在评估容量压力、备库恢复方案及补充归档或重建代价后使用。
- 结合 `MAX_ARCH_FILES_SIZE`、`ARCH_CLEAN_UPPER_LIMIT` 和实际备库延迟评估，不能仅依据参数设置成功判断备库恢复链是否完整。

## **ARCH_CLEAN_LOWER_LIMIT**

**参数描述**

设置自动归档清理的目标低水位，按 `MAX_ARCH_FILES_SIZE` 的百分比计算：

`目标容量 = MAX_ARCH_FILES_SIZE × ARCH_CLEAN_LOWER_LIMIT / 100`

触发自动清理后，系统尝试按归档文件粒度清理至目标容量以下。恢复、备份等保护条件可能使目标无法达到；该参数不表示必须精确保留指定字节数。

**取值范围**

- 整数，`[0, 100]`，单位为百分比。
- 必须满足 `ARCH_CLEAN_LOWER_LIMIT <= ARCH_CLEAN_UPPER_LIMIT`；设置时与当前运行中的上限比较，两个值可以相等。
- 设置为 `0` 也不会绕过归档的可清理性检查。

**默认值**

`30`

**生效方式**

立即生效。

**配置建议**

- 与上限配合形成适当间隔，平衡清理频率和归档保留量。调低下限会使一次清理尝试回收更多归档，调高则倾向于保留更多归档。
- 调整时始终保持下限不大于上限。下限不是整个文件系统的已用空间百分比。
- `MAX_ARCH_FILES_SIZE=0` 时，自动清理分支不执行；不能仅调整下限就期待发生清理。

## **ARCH_CLEAN_UPPER_LIMIT**

**参数描述**

设置触发自动归档清理的高水位，按 `MAX_ARCH_FILES_SIZE` 的百分比计算：

`触发容量 = MAX_ARCH_FILES_SIZE × ARCH_CLEAN_UPPER_LIMIT / 100`

当受管理的归档大小达到或超过该高水位，且满足自动清理的其他前提时，系统尝试清理归档。通常以 `ARCH_CLEAN_LOWER_LIMIT` 对应容量为目标，但仍须满足恢复、备份等保护条件，因此该高水位不是无条件保证的容量硬上限。

**取值范围**

- 整数，`[1, 100]`，单位为百分比。
- 必须满足 `ARCH_CLEAN_UPPER_LIMIT >= ARCH_CLEAN_LOWER_LIMIT`；设置时与当前运行中的下限比较。

**默认值**

`85`

**生效方式**

立即生效。

**配置建议**

- 调高上限会推迟达到清理触发条件，应预留足够磁盘空间；调低上限前，应评估备份和备库对现有归档的需求。
- 根据可用于归档的实际空间设置 `MAX_ARCH_FILES_SIZE`，同时为其他数据库文件和持续产生的日志预留容量。高水位不是文件系统整体使用率。
- `MAX_ARCH_FILES_SIZE=0` 时不执行该自动清理分支；归档模式未开启或归档受保护时，不能仅凭阈值推断清理结果。

## **MAX_ARCH_FILES_SIZE**

**参数描述**

设置自动归档清理用于计算容量水位的基准。归档进程将已记录的归档总大小与高水位 `MAX_ARCH_FILES_SIZE × ARCH_CLEAN_UPPER_LIMIT / 100` 比较。达到高水位时，符合清理条件的归档可被清理，目标低水位由 `MAX_ARCH_FILES_SIZE × ARCH_CLEAN_LOWER_LIMIT / 100` 计算。

**类型与取值范围**

`OG_TYPE_INTEGER`。取值为 `0,(当前redo文件大小, 32T]`，单位为字节，支持容量后缀。`0` 跳过按此容量水位触发的自动清理。配置时如果不指定单位，默认单位为字节。

**默认值**

`60G`。

**生效方式**

可在线修改，`DV_PARAMETERS.EFFECTIVE` 为 `immediately`。通知函数更新实例容量基准，后续归档清理判断读取该值。是否进入清理还取决于数据库和归档状态，实际可清理的归档受恢复点以及备份、备库保护条件约束。

**配置建议**

结合启用的归档目标、文件系统实际容量、归档生成速率及恢复保留需求配置。为数据库其他文件和新增归档保留空间，并核对 `ARCH_CLEAN_UPPER_LIMIT`、`ARCH_CLEAN_LOWER_LIMIT`、`ARCH_CLEAN_IGNORE_BACKUP` 和 `ARCH_CLEAN_IGNORE_STANDBY`。降低阈值前应比较现有归档总大小与新的高水位，并核查需要保留的归档。高水位用于清理判断，磁盘余量仍需单独监测。

## **ARCH_FILE_SIZE**

**参数描述**

设置 DBStor 归档路径中单个归档文件的大小阈值，用于归档写入及结束当前归档文件的判断。

该参数的作用与存储后端有关。普通文件归档路径根据 Redo 日志文件状态选择归档对象，不能仅凭该参数的值推断文件模式下一定按该大小切分归档文件。归档总容量另由 `MAX_ARCH_FILES_SIZE` 相关逻辑管理。

**取值范围**

- 整数大小，`[512M, 10G]`，基本单位为字节，可使用大小单位后缀。
- `M`、`G` 按 1024 进制计算，下限为 536870912 字节，上限为 10737418240 字节。

**默认值**

`10G`

**生效方式**

立即更新内存中的归档大小阈值，不会重写已有归档文件；具体归档行为由适用的存储路径在后续处理时使用该值。

**配置建议**

- 在适用的存储后端上，根据归档文件管理、备份传输和恢复需求选择大小，并结合 `ARCH_SIZE` 及归档时间策略评估。
- 试设可采用 `ALTER SYSTEM SET ARCH_FILE_SIZE='1G' SCOPE=MEMORY;`。设置前记录原值，验证后恢复；参数读回成功不等同于已经验证实际文件切分行为。

## **ARCH_SIZE**

**参数描述**

设置 DBStor 归档路径按待归档 Redo 数据量触发归档的大小阈值。存在待归档数据时，如果数据量尚未达到该值且归档时间阈值也未到，则继续等待；数据量或时间条件满足后可进入归档处理。

时间条件通常由 `ARCH_TIME` 控制，逻辑复制路径使用专用归档间隔。此外，仍须满足归档空间及内部检查间隔等条件。该参数不是归档目录总容量，也不是单个归档文件大小阈值。

**取值范围**

- 整数大小，`[0, 512M]`，基本单位为字节，可使用大小单位后缀。
- 参数视图的范围字符串为 `[0,512MB]`；内核校验的上限是 536870912 字节，即 512 × 1024 × 1024。
- `0` 不表示关闭归档：存在待归档数据时，大小阈值不再要求继续等待，但其他检查条件仍然适用。

**默认值**

`512M`

**生效方式**

立即更新内存中的归档触发阈值，由适用的归档路径在后续检查时使用。

**配置建议**

- 在适用的存储后端上，较小的值可能增加归档处理频次，应结合日志产生速率和归档时间策略调整。
- 试设可采用 `ALTER SYSTEM SET ARCH_SIZE='256M' SCOPE=MEMORY;`。测试时记录原值并恢复，不需要通过生成大量日志来验证设置是否被接受。
- 文件模式下应区分参数设置验证与 DBStor 归档触发功能验证；参数视图可读回新值并不证明执行了后者。

## **ARCHIVE_CONFIG**

**参数说明**：设置归档配置，取值为逗号分隔的组合值；当前配置为 `SEND,RECEIVE,NODG_CONFIG`。

**取值范围**：字符串（参数视图未提供范围）；默认值为 `SEND,RECEIVE,NODG_CONFIG`。

**默认值**：`SEND,RECEIVE,NODG_CONFIG`。

**生效方式**：**只读参数**（`MODIFIABLE=FALSE`、`EFFECTIVE=reboot`），不能通过 SQL 修改；调整须通过配置文件完成并重启。

```sql
ALTER SYSTEM SET ARCHIVE_CONFIG = 'SEND';
OG-00203, ARCHIVE_CONFIG is a readonly parameter
```

**配置建议**：只读参数，变更前请确认归档模式与业务影响，通过配置文件修改并安排在维护窗口重启；修改前备份归档配置与数据。

## **ARCHIVE_DEST_1**

**参数说明**：设置归档目标 1，取值格式为 `location=<目录>`。

**取值范围**：字符串，格式为 `location=<目录>`；参数视图未提供范围。

**默认值**：（空）；当前实例配置为 `location=<归档目录>`（随部署写入，以实际配置为准）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：归档功能正在使用该目标时，修改会被拒绝：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_1 = 'location=/path/to/archive_dest_1';
OG-00857, ARCHIVE_DEST is in use, please disable it firstly
```

**配置建议**：修改在用的归档目标前，需先将该目标状态置为 `DEFER`（对应 `ARCHIVE_DEST_STATE_1` 参数，其文档在后续任务中补充），完成本参数修改后再恢复 `ENABLE`；否则会报 `OG-00857`。调整前备份归档数据。

## **ARCHIVE_DEST_2**

**参数说明**：设置归档目标 2，取值格式为 `location=<目录>`；当前未配置（空）。

**当前限制**：实例启动时（源码 `arch_init_single_proc_ctx`）对编号大于 1 的归档目标逐一检查；同时满足“路径非空 + 对应 `ARCHIVE_DEST_STATE_n=ENABLE`（默认 ENABLE）”即判定启动失败；状态为 `DEFER`/`ALTERNATE` 的目标不触发该检查。该检查只针对编号大于 1 的目标，`ARCHIVE_DEST_1` 不参与该判定。失败时运行日志为 `Multiple ARCHIVE_DEST not supported`；启动过程报 `OG-00130 : Operation Set multiple ARCHIVE_DEST is not supported on the situation when ARCHIVE_DEST is set`。该检查发生在实例启动阶段。

**取值范围**：字符串，格式为 `location=<目录>`；参数视图未提供范围。

**默认值**：（空）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：带 `location=` 前缀设置成功，读回 `VALUE` 与 `RUNTIME_VALUE` 同步更新；**不带 `location=` 前缀的裸路径会被拒绝**，报错中的参数名为占位名 `ARCHIVE_DEST_n`：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_2 = '/path/to/archive_dest_2';
OG-00202, The parameter value "ARCHIVE_DEST_n" was invalid
```

**配置建议**：

- 取值须为 `location=<目录>` 形式；目录应已存在并具备写权限。

**示例**：

```sql
-- 临时验证（不写入配置文件）
ALTER SYSTEM SET ARCHIVE_DEST_2 = 'location=/path/to/archive_dest_2' SCOPE=MEMORY;
SELECT NAME, DATATYPE, RANGE, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_2';
-- VALUE = RUNTIME_VALUE = location=/path/to/archive_dest_2

-- 置空（SCOPE=MEMORY 下可执行成功）
ALTER SYSTEM SET ARCHIVE_DEST_2 = '' SCOPE=MEMORY;
```

## **ARCHIVE_DEST_3**

**参数说明**：设置归档目标 3，取值格式为 `location=<目录>`；当前未配置（空）。

**当前限制**：实例启动时（源码 `arch_init_single_proc_ctx`）对编号大于 1 的归档目标逐一检查；同时满足“路径非空 + 对应 `ARCHIVE_DEST_STATE_n=ENABLE`（默认 ENABLE）”即判定启动失败；状态为 `DEFER`/`ALTERNATE` 的目标不触发该检查。该检查只针对编号大于 1 的目标，`ARCHIVE_DEST_1` 不参与该判定。失败时运行日志为 `Multiple ARCHIVE_DEST not supported`；启动过程报 `OG-00130 : Operation Set multiple ARCHIVE_DEST is not supported on the situation when ARCHIVE_DEST is set`。该检查发生在实例启动阶段。

**取值范围**：字符串，格式为 `location=<目录>`；参数视图未提供范围。

**默认值**：（空）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。取值格式与 `ARCHIVE_DEST_2` 一致：带 `location=` 前缀设置成功并立即读回；裸路径被拒绝（报错中的参数名为占位名 `ARCHIVE_DEST_n`）。

**配置建议**：同 `ARCHIVE_DEST_2`（目录须存在、注意写权限、临时验证用 `SCOPE=MEMORY`）。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_3 = 'location=/path/to/archive_dest_3' SCOPE=MEMORY;
SELECT NAME, DATATYPE, RANGE, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_3';
-- VALUE = RUNTIME_VALUE = location=/path/to/archive_dest_3

ALTER SYSTEM SET ARCHIVE_DEST_3 = '' SCOPE=MEMORY;   -- 置空
```

<a id="ARCHIVE_DEST_4"></a>
## **ARCHIVE_DEST_4**

**参数说明**：设置归档目标 4，取值格式为 `location=<目录>`；当前未配置（空）。

**当前限制**：实例启动时（源码 `arch_init_single_proc_ctx`）对编号大于 1 的归档目标逐一检查；同时满足“路径非空 + 对应 `ARCHIVE_DEST_STATE_n=ENABLE`（默认 ENABLE）”即判定启动失败；状态为 `DEFER`/`ALTERNATE` 的目标不触发该检查。该检查只针对编号大于 1 的目标，`ARCHIVE_DEST_1` 不参与该判定。失败时运行日志为 `Multiple ARCHIVE_DEST not supported`；启动过程报 `OG-00130 : Operation Set multiple ARCHIVE_DEST is not supported on the situation when ARCHIVE_DEST is set`。该检查发生在实例启动阶段。

**取值范围**：字符串，格式为 `location=<目录>`；参数视图未提供范围。

**默认值**：（空）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：带 `location=` 前缀设置成功，读回 `VALUE` 与 `RUNTIME_VALUE` 同步更新；**不带 `location=` 前缀的裸路径会被拒绝**，报错中的参数名为占位名 `ARCHIVE_DEST_n`：

```
ALTER SYSTEM SET ARCHIVE_DEST_4 = '/path/to/archive_dest_4';
OG-00202, The parameter value "ARCHIVE_DEST_n" was invalid
```

**配置建议**：取值须为 `location=<目录>` 形式；目录须已存在且具备写权限。本参数只建议用 `SCOPE=MEMORY` 做临时验证，不要写入配置文件；该方式只改内存，不会在下次启动触发。持久化为非空值且对应状态保持默认 `ENABLE` 时，重启会触发上述启动失败。`LOG_ARCHIVE_DEST_4` 是 `ARCHIVE_DEST_4` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），取值天然一致。

**示例**：

```sql
-- 临时验证（不写入配置文件）
ALTER SYSTEM SET ARCHIVE_DEST_4 = 'location=/path/to/archive_dest_4' SCOPE=MEMORY;
SELECT NAME, DATATYPE, RANGE, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_4';
-- VALUE = RUNTIME_VALUE = location=/path/to/archive_dest_4

ALTER SYSTEM SET ARCHIVE_DEST_4 = '' SCOPE=MEMORY;   -- 置空
```

## **ARCHIVE_DEST_5**

**参数说明**：设置归档目标 5，取值格式为 `location=<目录>`；当前未配置（空）。当前限制同 `ARCHIVE_DEST_4`。

**取值范围**：字符串，格式为 `location=<目录>`；参数视图未提供范围。

**默认值**：（空）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。取值格式与 `ARCHIVE_DEST_4` 一致：带 `location=` 前缀设置成功并立即读回；裸路径被拒绝（报错中的参数名为占位名 `ARCHIVE_DEST_n`）。

**配置建议**：同 `ARCHIVE_DEST_4`（目录须已存在且具备写权限；只建议 `SCOPE=MEMORY` 临时验证，不写入配置文件；该方式只改内存，不会在下次启动触发）。`LOG_ARCHIVE_DEST_5` 是 `ARCHIVE_DEST_5` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_5 = 'location=/path/to/archive_dest_5' SCOPE=MEMORY;
SELECT NAME, DATATYPE, RANGE, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_5';
-- VALUE = RUNTIME_VALUE = location=/path/to/archive_dest_5

ALTER SYSTEM SET ARCHIVE_DEST_5 = '' SCOPE=MEMORY;   -- 置空
```

## **ARCHIVE_DEST_6**

**参数说明**：设置归档目标 6，取值格式为 `location=<目录>`；当前未配置（空）。当前限制同 `ARCHIVE_DEST_4`。

**取值范围**：字符串，格式为 `location=<目录>`；参数视图未提供范围。

**默认值**：（空）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。取值格式与 `ARCHIVE_DEST_4` 一致。

**配置建议**：同 `ARCHIVE_DEST_4`（目录须已存在且具备写权限；只建议 `SCOPE=MEMORY` 临时验证，不写入配置文件；该方式只改内存，不会在下次启动触发）。`LOG_ARCHIVE_DEST_6` 是 `ARCHIVE_DEST_6` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_6 = 'location=/path/to/archive_dest_6' SCOPE=MEMORY;
SELECT NAME, DATATYPE, RANGE, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_6';
-- VALUE = RUNTIME_VALUE = location=/path/to/archive_dest_6

ALTER SYSTEM SET ARCHIVE_DEST_6 = '' SCOPE=MEMORY;   -- 置空
```

## **ARCHIVE_DEST_7**

**参数说明**：设置归档目标 7，取值格式为 `location=<目录>`；当前未配置（空）。当前限制同 `ARCHIVE_DEST_4`。

**取值范围**：字符串，格式为 `location=<目录>`；参数视图未提供范围。

**默认值**：（空）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。取值格式与 `ARCHIVE_DEST_4` 一致。

**配置建议**：同 `ARCHIVE_DEST_4`（目录须已存在且具备写权限；只建议 `SCOPE=MEMORY` 临时验证，不写入配置文件；该方式只改内存，不会在下次启动触发）。`LOG_ARCHIVE_DEST_7` 是 `ARCHIVE_DEST_7` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_7 = 'location=/path/to/archive_dest_7' SCOPE=MEMORY;
SELECT NAME, DATATYPE, RANGE, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_7';
-- VALUE = RUNTIME_VALUE = location=/path/to/archive_dest_7

ALTER SYSTEM SET ARCHIVE_DEST_7 = '' SCOPE=MEMORY;   -- 置空
```

## **ARCHIVE_DEST_8**

**参数说明**：设置归档目标 8，取值格式为 `location=<目录>`；当前未配置（空）。当前限制同 `ARCHIVE_DEST_4`。

**取值范围**：字符串，格式为 `location=<目录>`；参数视图未提供范围。

**默认值**：（空）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。取值格式与 `ARCHIVE_DEST_4` 一致。

**配置建议**：同 `ARCHIVE_DEST_4`（目录须已存在且具备写权限；只建议 `SCOPE=MEMORY` 临时验证，不写入配置文件；该方式只改内存，不会在下次启动触发）。`LOG_ARCHIVE_DEST_8` 是 `ARCHIVE_DEST_8` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_8 = 'location=/path/to/archive_dest_8' SCOPE=MEMORY;
SELECT NAME, DATATYPE, RANGE, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_8';
-- VALUE = RUNTIME_VALUE = location=/path/to/archive_dest_8

ALTER SYSTEM SET ARCHIVE_DEST_8 = '' SCOPE=MEMORY;   -- 置空
```

## **ARCHIVE_DEST_9**

**参数说明**：设置归档目标 9，取值格式为 `location=<目录>`；当前未配置（空）。当前限制同 `ARCHIVE_DEST_4`。

**取值范围**：字符串，格式为 `location=<目录>`；参数视图未提供范围。

**默认值**：（空）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。取值格式与 `ARCHIVE_DEST_4` 一致。

**配置建议**：同 `ARCHIVE_DEST_4`（目录须已存在且具备写权限；只建议 `SCOPE=MEMORY` 临时验证，不写入配置文件；该方式只改内存，不会在下次启动触发）。`LOG_ARCHIVE_DEST_9` 是 `ARCHIVE_DEST_9` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_9 = 'location=/path/to/archive_dest_9' SCOPE=MEMORY;
SELECT NAME, DATATYPE, RANGE, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_9';
-- VALUE = RUNTIME_VALUE = location=/path/to/archive_dest_9

ALTER SYSTEM SET ARCHIVE_DEST_9 = '' SCOPE=MEMORY;   -- 置空
```

## **ARCHIVE_DEST_10**

**参数说明**：设置归档目标 10，取值格式为 `location=<目录>`；当前未配置（空）。当前支持 `ARCHIVE_DEST_1` 至 `ARCHIVE_DEST_10` 共十个归档目标参数，编号连续。当前版本仅 ARCHIVE_DEST_1 可作为实际归档目标，编号大于 1 的目标限制参考[ARCHIVE_DEST_4当前限制](#ARCHIVE_DEST_4)

**当前限制**：实例启动时（源码 `arch_init_single_proc_ctx`）对编号大于 1 的归档目标逐一检查；同时满足“路径非空 + 对应 `ARCHIVE_DEST_STATE_n=ENABLE`（默认 ENABLE）”即判定启动失败；状态为 `DEFER`/`ALTERNATE` 的目标不触发该检查。该检查只针对编号大于 1 的目标，`ARCHIVE_DEST_1` 不参与该判定。失败时运行日志为 `Multiple ARCHIVE_DEST not supported`；启动过程报 `OG-00130 : Operation Set multiple ARCHIVE_DEST is not supported on the situation when ARCHIVE_DEST is set`。该检查发生在实例启动阶段。

**取值范围**：字符串，格式为 `location=<目录>`；参数视图未提供范围。

**默认值**：（空）。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。取值格式与 `ARCHIVE_DEST_2` 一致。

**配置建议**：同 `ARCHIVE_DEST_2`。`LOG_ARCHIVE_DEST_1/2/3/10` 是 `ARCHIVE_DEST_1/2/3/10` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），因此取值始终一致；查询 `ARCHIVE_DEST_1` 时会同时带出 `ARCHIVE_DEST_10`，属名称前缀包含（两者是不同参数），不代表参数间联动。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_10 = 'location=/path/to/archive_dest_10' SCOPE=MEMORY;
SELECT NAME, DATATYPE, RANGE, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_10';
-- VALUE = RUNTIME_VALUE = location=/path/to/archive_dest_10

ALTER SYSTEM SET ARCHIVE_DEST_10 = '' SCOPE=MEMORY;   -- 置空
```

## **ARCHIVE_DEST_STATE_1**

**参数说明**：设置归档目标 1 的状态。取值为枚举 `ENABLE`、`DEFER`、`ALTERNATE`（参数视图 `RANGE` 原文）。`ENABLE` 表示启用该归档目标；`DEFER` 与 `ALTERNATE` 都保留目标定义但不启用（源码 `arch_set_dest_state` 仅对 `ENABLE` 置启用）。`ALTERNATE` 是合法枚举值，当前版本没有“主目标失效后自动转为 `ENABLE`”的切换；默认值为 `ENABLE`。

**取值范围**：`ENABLE,DEFER,ALTERNATE`（参数视图 `RANGE` 原文）。

**默认值**：`ENABLE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设为 `DEFER` → 立即读回 `VALUE=RUNTIME_VALUE=DEFER`；还原 `ENABLE` → 立即读回 ENABLE/ENABLE。实测归档目标 1 处于使用中（归档已启用）时，修改本参数**不被拒绝**——与 `ARCHIVE_DEST_1` 的取值本身在使用中被 `OG-00857` 拒绝形成对照：目标取值在使用中不可改，目标状态可修改。设为 `DEFER` 的实测输出：

```
ALTER SYSTEM SET ARCHIVE_DEST_STATE_1 = 'DEFER' SCOPE=MEMORY;   -- Succeed.，即时读回 DEFER/DEFER
```

取值范围外的值同样被拒绝，报错中的参数名为占位名 `archive_dest_state_n`。

**配置建议**：修改立即生效，调整前请确认目标部署形态下的归档行为。`LOG_ARCHIVE_DEST_STATE_1` 是 `ARCHIVE_DEST_STATE_1` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_1 = 'DEFER' SCOPE=MEMORY;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_STATE_1';
-- DEFER / DEFER

ALTER SYSTEM SET ARCHIVE_DEST_STATE_1 = 'ENABLE' SCOPE=MEMORY;   -- 还原
```

## **ARCHIVE_DEST_STATE_2**

**参数说明**：设置归档目标 2 的状态。取值枚举与语义见 `ARCHIVE_DEST_STATE_1`。

**取值范围**：`ENABLE,DEFER,ALTERNATE`（参数视图 `RANGE` 原文）。

**默认值**：`ENABLE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设为 `DEFER` → 立即读回 `VALUE=RUNTIME_VALUE=DEFER`；还原 `ENABLE` → 立即读回 ENABLE/ENABLE。

**配置建议**：同 `ARCHIVE_DEST_STATE_1`。`LOG_ARCHIVE_DEST_STATE_2` 是 `ARCHIVE_DEST_STATE_2` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_2 = 'DEFER' SCOPE=MEMORY;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_STATE_2';
-- DEFER / DEFER

ALTER SYSTEM SET ARCHIVE_DEST_STATE_2 = 'ENABLE' SCOPE=MEMORY;   -- 还原
```

## **ARCHIVE_DEST_STATE_3**

**参数说明**：设置归档目标 3 的状态。取值枚举与语义见 `ARCHIVE_DEST_STATE_1`。

**取值范围**：`ENABLE,DEFER,ALTERNATE`（参数视图 `RANGE` 原文）。

**默认值**：`ENABLE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设为 `DEFER` → 立即读回 `VALUE=RUNTIME_VALUE=DEFER`；还原 `ENABLE` → 立即读回 ENABLE/ENABLE。

**配置建议**：同 `ARCHIVE_DEST_STATE_1`。`LOG_ARCHIVE_DEST_STATE_3` 是 `ARCHIVE_DEST_STATE_3` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_3 = 'DEFER' SCOPE=MEMORY;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_STATE_3';
-- DEFER / DEFER

ALTER SYSTEM SET ARCHIVE_DEST_STATE_3 = 'ENABLE' SCOPE=MEMORY;   -- 还原
```

## **ARCHIVE_DEST_STATE_4**

**参数说明**：设置归档目标 4 的状态。取值枚举与语义见 `ARCHIVE_DEST_STATE_1`。

**取值范围**：`ENABLE,DEFER,ALTERNATE`（参数视图 `RANGE` 原文）。

**默认值**：`ENABLE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：`DEFER` 与 `ALTERNATE` 两个枚举值均可设置并即时读回（`VALUE=RUNTIME_VALUE` 同步更新）；取值范围外的值被拒绝，报错中的参数名为占位名 `archive_dest_state_n`：

```
ALTER SYSTEM SET ARCHIVE_DEST_STATE_4 = 'ALTERNATE' SCOPE=MEMORY;   -- Succeed.，即时读回 ALTERNATE/ALTERNATE
ALTER SYSTEM SET ARCHIVE_DEST_STATE_4 = 'BOGUS_TEST' SCOPE=MEMORY;
OG-00202, The parameter value "archive_dest_state_n" was invalid
```

**说明**：上述“设置成功/读回”是参数值层面的结果，不代表归档目标被启用，也不代表发生自动切换。

**配置建议**：源码中 `arch_set_dest_state` 仅对 `ENABLE` 使该目标处于启用状态；`DEFER` 与 `ALTERNATE` 保留目标定义但不启用，当前版本未实现“主目标失效后自动转为 `ENABLE`”的切换。`ALTERNATE` 是合法枚举值，在启用判定上与 `DEFER` 相同，不会自动切换。`LOG_ARCHIVE_DEST_STATE_4` 是 `ARCHIVE_DEST_STATE_4` 的别名（同一配置项注册两个名字），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_4 = 'ALTERNATE' SCOPE=MEMORY;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_STATE_4';
-- ALTERNATE / ALTERNATE

ALTER SYSTEM SET ARCHIVE_DEST_STATE_4 = 'ENABLE' SCOPE=MEMORY;   -- 还原
```

## **ARCHIVE_DEST_STATE_5**

**参数说明**：设置归档目标 5 的状态。取值枚举与语义见 `ARCHIVE_DEST_STATE_1`。

**取值范围**：`ENABLE,DEFER,ALTERNATE`（参数视图 `RANGE` 原文）。

**默认值**：`ENABLE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设为 `DEFER` → 立即读回 `VALUE=RUNTIME_VALUE=DEFER`；还原 `ENABLE` → 立即读回 ENABLE/ENABLE。

**配置建议**：同 `ARCHIVE_DEST_STATE_1`。`LOG_ARCHIVE_DEST_STATE_5` 是 `ARCHIVE_DEST_STATE_5` 的别名（同一配置项注册两个名字），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_5 = 'DEFER' SCOPE=MEMORY;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_STATE_5';
-- DEFER / DEFER

ALTER SYSTEM SET ARCHIVE_DEST_STATE_5 = 'ENABLE' SCOPE=MEMORY;   -- 还原
```

## **ARCHIVE_DEST_STATE_6**

**参数说明**：设置归档目标 6 的状态。取值枚举与语义见 `ARCHIVE_DEST_STATE_1`。

**取值范围**：`ENABLE,DEFER,ALTERNATE`（参数视图 `RANGE` 原文）。

**默认值**：`ENABLE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设为 `DEFER` → 立即读回 `VALUE=RUNTIME_VALUE=DEFER`；还原 `ENABLE` → 立即读回 ENABLE/ENABLE。

**配置建议**：同 `ARCHIVE_DEST_STATE_1`。`LOG_ARCHIVE_DEST_STATE_6` 是 `ARCHIVE_DEST_STATE_6` 的别名（同一配置项注册两个名字），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_6 = 'DEFER' SCOPE=MEMORY;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_STATE_6';
-- DEFER / DEFER

ALTER SYSTEM SET ARCHIVE_DEST_STATE_6 = 'ENABLE' SCOPE=MEMORY;   -- 还原
```

## **ARCHIVE_DEST_STATE_7**

**参数说明**：设置归档目标 7 的状态。取值枚举与语义见 `ARCHIVE_DEST_STATE_1`。

**取值范围**：`ENABLE,DEFER,ALTERNATE`（参数视图 `RANGE` 原文）。

**默认值**：`ENABLE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设为 `DEFER` → 立即读回 `VALUE=RUNTIME_VALUE=DEFER`；还原 `ENABLE` → 立即读回 ENABLE/ENABLE。

**配置建议**：同 `ARCHIVE_DEST_STATE_1`。`LOG_ARCHIVE_DEST_STATE_7` 是 `ARCHIVE_DEST_STATE_7` 的别名（同一配置项注册两个名字），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_7 = 'DEFER' SCOPE=MEMORY;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_STATE_7';
-- DEFER / DEFER

ALTER SYSTEM SET ARCHIVE_DEST_STATE_7 = 'ENABLE' SCOPE=MEMORY;   -- 还原
```

## **ARCHIVE_DEST_STATE_8**

**参数说明**：设置归档目标 8 的状态。取值枚举与语义见 `ARCHIVE_DEST_STATE_1`。

**取值范围**：`ENABLE,DEFER,ALTERNATE`（参数视图 `RANGE` 原文）。

**默认值**：`ENABLE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设为 `DEFER` → 立即读回 `VALUE=RUNTIME_VALUE=DEFER`；还原 `ENABLE` → 立即读回 ENABLE/ENABLE。

**配置建议**：同 `ARCHIVE_DEST_STATE_1`。`LOG_ARCHIVE_DEST_STATE_8` 是 `ARCHIVE_DEST_STATE_8` 的别名（同一配置项注册两个名字），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_8 = 'DEFER' SCOPE=MEMORY;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_STATE_8';
-- DEFER / DEFER

ALTER SYSTEM SET ARCHIVE_DEST_STATE_8 = 'ENABLE' SCOPE=MEMORY;   -- 还原
```

## **ARCHIVE_DEST_STATE_9**

**参数说明**：设置归档目标 9 的状态。取值枚举与语义见 `ARCHIVE_DEST_STATE_1`。

**取值范围**：`ENABLE,DEFER,ALTERNATE`（参数视图 `RANGE` 原文）。

**默认值**：`ENABLE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设为 `DEFER` → 立即读回 `VALUE=RUNTIME_VALUE=DEFER`；还原 `ENABLE` → 立即读回 ENABLE/ENABLE。

**配置建议**：同 `ARCHIVE_DEST_STATE_1`。`LOG_ARCHIVE_DEST_STATE_9` 是 `ARCHIVE_DEST_STATE_9` 的别名（同一配置项注册两个名字），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_9 = 'DEFER' SCOPE=MEMORY;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_STATE_9';
-- DEFER / DEFER

ALTER SYSTEM SET ARCHIVE_DEST_STATE_9 = 'ENABLE' SCOPE=MEMORY;   -- 还原
```

## **ARCHIVE_DEST_STATE_10**

**参数说明**：设置归档目标 10 的状态。取值枚举与语义见 `ARCHIVE_DEST_STATE_1`。`ARCHIVE_DEST_STATE` 系列 1~10 在参数视图中连续注册，该编号可正常设置。

**取值范围**：`ENABLE,DEFER,ALTERNATE`（参数视图 `RANGE` 原文）。

**默认值**：`ENABLE`。

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。实测：设为 `DEFER` → 立即读回 `VALUE=RUNTIME_VALUE=DEFER`；还原 `ENABLE` → 立即读回 ENABLE/ENABLE。

**配置建议**：同 `ARCHIVE_DEST_STATE_1`。`LOG_ARCHIVE_DEST_STATE_10` 是 `ARCHIVE_DEST_STATE_10` 的**别名**（同一配置项的两个名字，`config_item_t.alias`），取值天然一致。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_DEST_STATE_10 = 'DEFER' SCOPE=MEMORY;   -- 立即生效
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='ARCHIVE_DEST_STATE_10';
-- DEFER / DEFER

ALTER SYSTEM SET ARCHIVE_DEST_STATE_10 = 'ENABLE' SCOPE=MEMORY;   -- 还原
```

## **ARCHIVE_FORMAT**

**参数说明**：设置归档文件的命名格式。默认值 `arch_%t_%r_%s.arc`。非 DBS（file）模式启动时读入本参数值作为内核归档格式；DBS 模式启动时读入 `ARCHIVE_FORMAT_WITH_LSN`。

**取值范围**：字符串；参数视图未提供范围。源码校验（`arch_set_format`；`knl_archive.c:3953`）在非 DBS 模式下只强制 `%s`（asn）与 `%r`（resetlog）；`%t`（instance）不在强制条件内，报错文案中的 `instance[t]` 与实际判定不一致。`%d`（start LSN）/`%e`（end LSN）能通过参数校验，但 file 模式的落盘函数 `arch_set_archive_log_name` 只展开 `%s/%S`、`%t/%T`、`%r/%R`；`%d/%e` 无法展开，归档线程报 `ABORT INFO: ARCHIVE_FORMAT '<格式串>' has wrong format '<占位符>' for ARCHIVE_FORMAT`（`knl_archive.c:458`）并终止实例（ogracd 进程退出）。因此 file 模式请勿使用含 `%d/%e` 的取值（参数校验不会拦截，风险发生在归档落盘阶段）。DBS 模式则强制包含 `%d/%e`（`knl_archive.c:3944`）；其报错文案写作 `start_lsn[s], end_lsn[r]`，括号字母与实际占位符不一致，与 `instance[t]` 属同类文案问题。

**默认值**：`arch_%t_%r_%s.arc`。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。实测：设置含 `%t_%r_%s` 要素的合法测试值并持久化 → 重启 → `RUNTIME_VALUE` 更新为测试值；还原默认值 → 重启 → 读回默认值。格式缺强制要素（`%s`、`%r`）时设置被拒（下例被拒原因是缺 `%r`；报错文案列出的 `instance[t]` 与实际校验条件不符）：

```text
ALTER SYSTEM SET ARCHIVE_FORMAT = 'v63fmt_%s.arc';
OG-00842, Invalid parameter('v63fmt_%s.arc' does not contains asn[s], resetlog[r] or instance[t] option for ARCHIVE_FORMAT)
```

**说明**：
- `DV_PARAMETERS.RUNTIME_VALUE` 对重启生效参数读取 `runtime_value`，`ALTER SYSTEM SET` 成功后仍显示重启前的值；内核归档格式串在 SET 成功时已由 notify（`arch_set_format`）更新。
- 并行刷盘下归档文件名在 `ARCHIVE_FORMAT` 展开名后追加 `_g<组号>`；每个有redo数据的刷盘组各生成一个归档文件，空组不生成归档文件
- 开启并行刷盘时，`DV_ARCHIVED_LOGS` 视图中每个ASN会同时显示多条记录，记录数量最大为并行刷盘的组数，具体的物理归档文件数量以物理清单（如 `dsscmd ls -p +vg3`）为准

**配置建议**：调整归档文件命名格式前请确认归档目录的写权限与磁盘容量；本参数重启生效，请安排在维护窗口操作。file 模式不要使用含 `%d/%e` 的格式串（见取值范围）。

**示例**：

```sql
ALTER SYSTEM SET ARCHIVE_FORMAT = 'arch_test_%t_%r_%s.arc';   -- 持久化（默认 SCOPE=BOTH）
-- deploy stop / deploy start 重启后读回：
-- VALUE = RUNTIME_VALUE = arch_test_%t_%r_%s.arc

ALTER SYSTEM SET ARCHIVE_FORMAT = 'arch_%t_%r_%s.arc';        -- 还原默认值
```

## **ARCHIVE_FORMAT_WITH_LSN**

**参数说明**：设置含日志序列信息的归档文件命名格式。默认值 `arch_%t_%r_%s_%d_%e.arc`。本参数与 `ARCHIVE_FORMAT` 的关系（源码启动/变更规则）：启动时 `arch_init` 按部署形态二选一读取——非 DBS（file）模式读 `ARCHIVE_FORMAT`，DBS 模式读本参数；读到的值写入 `arch_ctx->arch_format`。运行期对任一参数执行 `SCOPE` 非 `DISK` 的 `ALTER SYSTEM SET` 时，`sql_set_param` 会立即调用 notify（不看 `EFFECT_REBOOT`），notify 调用 `arch_set_format` 覆盖该内核字段。`DV_PARAMETERS.RUNTIME_VALUE` 对重启生效参数读取 `runtime_value`，`ALTER SYSTEM SET` 成功后仍显示重启前的值；内核格式串在 SET 成功时已更新。强制归档流程还会直接读取本参数的配置值。

**取值范围**：字符串；参数视图未提供范围。格式校验与 `ARCHIVE_FORMAT` 一致：非 DBS 只强制 `%s/%r`；`%d/%e` 能通过校验，但 file 落盘时 `%d/%e` 无法展开，归档线程报 `ABORT INFO: ARCHIVE_FORMAT '<格式串>' has wrong format '<占位符>' for ARCHIVE_FORMAT`（`knl_archive.c:458`）并终止实例；DBS 模式强制 `%d/%e`，报错文本中的参数名显示为 `ARCHIVE_FORMAT`，括号字母与实际占位符不一致。

**默认值**：`arch_%t_%r_%s_%d_%e.arc`。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。实测：设置含 `%t_%r_%s_%d_%e` 要素的合法测试值并持久化 → 重启 → `RUNTIME_VALUE` 更新为测试值；还原默认值 → 重启 → 读回默认值。格式缺强制要素（`%s`、`%r`）时设置被拒（报错文本中的参数名显示为 `ARCHIVE_FORMAT`）：

```text
ALTER SYSTEM SET ARCHIVE_FORMAT_WITH_LSN = 'v63lsn_%e.arc';
OG-00842, Invalid parameter('v63lsn_%e.arc' does not contains asn[s], resetlog[r] or instance[t] option for ARCHIVE_FORMAT)
```

**说明**：
- `DV_PARAMETERS.RUNTIME_VALUE` 对重启生效参数读取 `runtime_value`，`ALTER SYSTEM SET` 成功后仍显示重启前的值；内核格式串在 SET 成功时已由 notify（`arch_set_format`）更新。本节 `%t_%r_%s_%d_%e` 测试值只验证参数设置/持久化/读回，不代表 file 模式落盘安全。
- 并行刷盘下归档文件名在 `ARCHIVE_FORMAT` 展开名后追加 `_g<组号>`；每个有redo数据的刷盘组各生成一个归档文件，空组不生成归档文件
- 开启并行刷盘时，`DV_ARCHIVED_LOGS` 视图中每个ASN会同时显示多条记录，记录数量最大为并行刷盘的组数，具体的物理归档文件数量以物理清单（如 `dsscmd ls -p +vg3`）为准

**配置建议**：**file 模式风险**：本参数默认值 `arch_%t_%r_%s_%d_%e.arc` 含 `%d/%e`；在非 DBS（file）模式下执行 `SCOPE` 非 `DISK` 的 `ALTER SYSTEM SET` 会立即把该格式串写入内核归档格式字段，下一次 file 归档落盘时 `%d/%e` 无法展开，归档线程报 `ABORT INFO: ARCHIVE_FORMAT '<格式串>' has wrong format '<占位符>' for ARCHIVE_FORMAT`（`knl_archive.c:458`）并终止实例；file 模式请勿修改本参数。另：查询 `NAME='LOG_ARCHIVE_FORMAT'` 返回两行，是因为 `ARCHIVE_FORMAT` 与 `ARCHIVE_FORMAT_WITH_LSN` 都注册了别名 `LOG_ARCHIVE_FORMAT`（`srv_param.c:324/327`），别名查找分别命中两个配置项；两行不代表参数联动。

**示例（仅 DBS 模式）**：

> **仅 DBS 模式**：以下语句在非 DBS（file）模式执行会触发归档线程 ABORT 并终止实例；file 模式请勿执行。“还原默认值”同样含 `%d/%e`，在 file 模式下不是安全回退。

```sql
ALTER SYSTEM SET ARCHIVE_FORMAT_WITH_LSN = 'arch_test_%t_%r_%s_%d_%e.arc';   -- 仅 DBS 模式：持久化
-- deploy stop / deploy start 重启后读回：
-- VALUE = RUNTIME_VALUE = arch_test_%t_%r_%s_%d_%e.arc

ALTER SYSTEM SET ARCHIVE_FORMAT_WITH_LSN = 'arch_%t_%r_%s_%d_%e.arc';        -- 仅 DBS 模式：还原默认值
```

## **ARCHIVE_MAX_THREADS**

**参数说明**：设置归档的线程数量（参数名语义）。当前版本未发现内核消费该参数值的实现，具体生效机制待确认。

**取值范围**：整数；参数视图未提供范围。

**默认值**：`1`。

**生效方式**：**只读参数**（`MODIFIABLE=FALSE`、`EFFECTIVE=immediately`），不能通过 SQL 修改：

```
ALTER SYSTEM SET ARCHIVE_MAX_THREADS = 2;
OG-00626, Set ARCHIVE_MAX_THREADS is not supported
```

**配置建议**：只读参数，不能通过 SQL 修改（报 `OG-00626`）。当前版本的设置处理函数直接返回不支持，未发现消费该参数值的实现；通过配置文件调整的路径与效果待确认，请勿据此调整生产配置。

## **ARCHIVE_MIN_SUCCEED_DEST**

**参数说明**：设置归档的最少成功目标数（参数名语义）。当前版本未发现内核消费该参数值的实现，与 `ARCHIVE_DEST_n` 系列的联动关系及生效机制待确认。

**取值范围**：整数；参数视图未提供范围。

**默认值**：`1`。

**生效方式**：**只读参数**（`MODIFIABLE=FALSE`、`EFFECTIVE=reboot`），不能通过 SQL 修改：

```
ALTER SYSTEM SET ARCHIVE_MIN_SUCCEED_DEST = 2;
OG-00626, Set ARCHIVE_MIN_SUCCEED_DEST is not supported
```

**配置建议**：只读参数，不能通过 SQL 修改（报 `OG-00626`）。「影响归档成功判定」为参数名语义推断，当前版本的设置处理函数直接返回不支持，未发现消费该参数值的实现；通过配置文件调整的路径与效果待确认，请勿据此调整生产配置。

## **ARCHIVE_TRACE**

**参数说明**：归档过程追踪。该参数已注册，默认为关闭；当前版本的设置处理固定返回不支持，不能通过 `ALTER SYSTEM` 打开或调整。

**取值范围**：整数；参数视图未提供范围。

**默认值**：`0`

**生效方式**：重启生效（`MODIFIABLE=FALSE`、`EFFECTIVE=reboot`），**只读参数**，设置会被拒绝：

```sql
ALTER SYSTEM SET ARCHIVE_TRACE = 1;
OG-00626, Set ARCHIVE_TRACE is not supported
```

**配置建议**：保持默认 `0`。该参数不可修改，不能通过设置非 0 值开启归档追踪。

## **ARCH_LOG_CHECK**

**参数说明**：归档读取 redo 批次时是否做有效性检查。关闭后跳过的是该次读取的校验。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：`TRUE`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：保持默认 `TRUE`。关闭后该次 redo 读取不再做有效性检查，异常数据可能被跳过。

## **AUDIT_SYSLOG_LEVEL**

**参数说明**：审计日志输出到 syslog 的级别，取「syslog 设施.级别」形式。

**取值范围**：字符串；参数视图未提供范围（该行 `RANGE` 列为空）。

**默认值**：`LOCAL0.DEBUG`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：生产环境建议使用 `LOCAL0.INFO`，避免审计日志量过大；排查问题时临时降到 `DEBUG`。

## **CTRLLOG_BACKUP_LEVEL**

**参数说明**：控制日志的备份级别。

**取值范围**：字符串，`NONE,TYPICAL,FULL`。

**默认值**：`NONE`

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：需保留历史控制日志用于问题追溯时设为 `TYPICAL` 或 `FULL`；该功能仅在集群且启用 DBS 的条件下生效，单节点或未启用 DBS 的部署设置后不会起作用；普通部署保持 `NONE` 节省空间。

## **DSS_LOG_LEVEL**

**参数说明**：DSS 日志级别。该参数在内核中已注册；未部署 DSS 的安装包中不出现在参数视图。

**取值范围**：整数，`[0,65535]`。

**默认值**：`7`

**生效方式**：重启生效（`EFFECTIVE=reboot`）。

**配置建议**：仅在部署 DSS 的形态下可用。未部署 DSS 时，参数视图（本安装包单节点共 442 项）中查询不到该参数，`show parameter DSS_LOG_LEVEL` 亦无返回。

## **LOG_FILE_NAME_CONVERT**

**参数说明**：日志文件名转换规则，按逗号分隔的主备路径对（主路径与备路径成对出现）解析并替换。

**取值范围**：字符串，取「主路径,备路径」形式；参数视图未提供范围。

**默认值**：（空）

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。取值不是「路径对」时会被拒绝：

```sql
ALTER SYSTEM SET LOG_FILE_NAME_CONVERT = 'ogracd_%Y%m%d.rlog';
OG-00202, The parameter value "LOG_FILE_NAME_CONVERT" was invalid
```

**配置建议**：无明确转换需求时保持为空；配置时按「主路径,备路径」成对填写。

## **LOG_HOME**

**参数说明**：日志根目录，变更会影响 RUN、DEBUG、审计、操作、黑匣子、LONGSQL 等日志的上层目录。

**取值范围**：字符串（目录路径）；参数视图未提供范围。

**默认值**：内核默认值（空）；未配置时由部署目录决定。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：需要把日志落到独立磁盘或更大分区时才调整；修改后务必重启并确认各日志文件已在新目录生成，否则可能丢失故障现场。

## **LOG_REPLAY_PROCESSES**

**参数说明**：日志并行回放的进程数。官网 `SESSIONS` 条目在计算备机可用会话数时引用了本参数。

**取值范围**：整数；`ENABLE_DUAL_CLUSTER=FALSE` 时为 `[1,128]`，为 `TRUE` 时为 `[1,512]`。

> **备注：** `DV_PARAMETERS.RANGE` 显示为 `[1,512]`，实际设置上限取决于 `ENABLE_DUAL_CLUSTER`。

**默认值**：内核默认值 `1`；7.0.0-LTS 安装值为 `64`（部署时由自动调优写入）。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：备机并行回放能力与 CPU 核数相关，通常不超过可用核数；安装值 64 与内核默认值 1 相差较大，调整前应评估 CPU 余量。

## **MAX_LINK_TABLES**

**参数描述**

指定每个会话为数据库链接（DBLink）的远程表字典项预留的槽位数。创建会话时，数据库按该值为字典项分配指针数组。该参数不控制数据库链接的数量。

**类型与取值范围**

`OG_TYPE_INTEGER`，取值为 `[0,1024]` 范围内的整数。`0` 表示不预留槽位。

**默认值**

`32`。

**生效方式**

重启生效。需要持久调整时，使用 `SCOPE=PFILE` 保存配置，在维护窗口重启实例并核对运行值。

**配置建议与示例**

建议保留默认值。调大该值会增加每个新建会话所需的内存，应结合并发会话数和 `SESSIONS` 评估总开销。oGRAC 7.0.0 的查询校验会拒绝形如 `表名@链接名` 的远程表引用，调大此参数不能启用该查询方式。

以下示例仅展示 oGRAC 7.0.0-LTS 单节点文件系统实例的设置与读回结果。该实例接受了 `SCOPE=MEMORY` 试设，`VALUE` 从 `32` 变为 `33`，`RUNTIME_VALUE` 仍为 `32`。先查询并记录修改前的值。若原 `VALUE` 不为 `32`，请将恢复语句中的 `32` 替换为记录的原 `VALUE`。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'MAX_LINK_TABLES';
ALTER SYSTEM SET MAX_LINK_TABLES = 33 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'MAX_LINK_TABLES';
-- 恢复本例修改前的值并核对
ALTER SYSTEM SET MAX_LINK_TABLES = 32 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'MAX_LINK_TABLES';
```

## **MAX_PBL_FILE_SIZE**

**参数描述**

限制数据库加载弱口令配置文件 `cfg/pbl.conf` 时允许的最大文件大小。加载时，数据库按该上限申请临时读取缓冲区。文件大小超过上限时，加载失败。

**类型与取值范围**

`OG_TYPE_INTEGER`，取值范围为 `[10M,100M]`，其中 `1M` 为 1048576 字节。

**默认值**

`10M`。

**生效方式**

立即生效。修改上限不会自动重新加载文件。下次加载 `pbl.conf` 时，数据库按新的上限检查文件大小。在线加载方式见 [ALTER SYSTEM](../sql_reference/statements/alter_system.md) 中的 `RELOAD PBL CONFIG`。

**配置建议**

若默认值可以容纳现有文件，建议保留默认值。调小前先核对文件大小，避免下次加载失败。调大时应预留加载文件所需的临时内存。

## **MAX_REMOTE_PARAMS**

**参数描述**

该参数在实例级保存远程参数数量的配置值。oGRAC 7.0.0 的常规 SQL 绑定参数数量检查使用固定上限 `32768`，调整本参数不会改变该检查的上限。

**类型与取值范围**

`OG_TYPE_INTEGER`，取值为 `[0,32768]` 范围内的整数。

**默认值**

`300`。

**生效方式**

立即生效。在线修改时更新实例内存中的配置值，可通过 `DV_PARAMETERS` 查询修改后的 `VALUE` 和 `RUNTIME_VALUE`。

**配置建议**

建议保留默认值。若要判断远程 SQL 能否接受特定数量的参数，需在目标部署中验证相应语句。仅凭本参数的读回值无法确定远程 SQL 的实际限制。

## **MAX_TEMP_TABLES**

**参数描述**

设置每个会话的临时表缓存条目上限。会话打开临时表时，如果需要新增缓存条目但没有可用槽位，数据库会报错。创建本地临时表时，会话可用的本地临时表字典槽位数也受该参数限制。

**类型与取值范围**

`OG_TYPE_INTEGER`，取值为 `[64,8192]` 范围内的整数。

**默认值**

`256`。

**生效方式**

重启生效。数据库在创建会话时按生效值为临时表缓存、字典项指针和临时段管理结构分配内存。

**配置建议**

根据单个会话需要同时使用的临时表数量确定取值。调大该参数会增加每个会话的内存开销，应结合并发会话数和 `SESSIONS` 评估内存需求。

创建[本地临时表](../sql_reference/statements/create_table.md)还需启用 `LOCAL_TEMPORARY_TABLE_ENABLED`，表名须以 `#` 开头。仅调大 `MAX_TEMP_TABLES` 无法开启本地临时表功能。

## **MERGE_SORT_BATCH_SIZE**

**参数描述**

指定归并连接（Merge Join）对输入数据进行排序时每批最多读取的行数。生成归并连接计划时，若当前查询块含有聚合项或排序项，优化器将批次上限设为 `4294967295`，忽略本参数的配置值。

**类型与取值范围**

`OG_TYPE_UINT32`，取值为 `[100000,4294967295]` 范围内的整数，单位为行。

**默认值**

`100000`。

**生效方式**

立即生效。新生成的归并连接计划按上述条件读取该参数。已生成的计划使用生成时记录的批次大小。

**配置建议与示例**

调整前先检查 `ENABLE_MERGE_JOIN` 和目标 SQL 的执行计划，确认查询使用归并连接且满足批次限制的适用条件。调整时可比较相同负载下的执行时间和临时空间占用。

以下示例仅验证内存设置和读回。先记录原值，若原 `VALUE` 不为 `100000`，请将恢复语句中的 `100000` 替换为实际原值。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'MERGE_SORT_BATCH_SIZE';
ALTER SYSTEM SET MERGE_SORT_BATCH_SIZE = 100001 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'MERGE_SORT_BATCH_SIZE';
-- 恢复本例修改前的值并核对
ALTER SYSTEM SET MERGE_SORT_BATCH_SIZE = 100000 SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME = 'MERGE_SORT_BATCH_SIZE';
```

## **NODE_LOCK_STATUS**

**参数描述**

用于在 `DV_PARAMETERS` 中查看实例配置的节点锁状态标记。要核对 CMS 是否就绪和数据库资源是否在线，请分别使用 `cms stat -server` 和 `cms stat -res db`，详见[集群状态查询](../database_administration_guide/basic_management_of_database_system/cluster_status_query.md)。

**类型与取值范围**

`OG_TYPE_VARCHAR`，可选标记为 `NOLOCK`（无锁）、`SHARE`（共享）和 `EXCLUSIVE`（排他）。

**默认值**

`NOLOCK`。

**生效方式**

`DV_PARAMETERS` 中的 `EFFECTIVE` 为 `immediately`，`MODIFIABLE` 为 `FALSE`。该参数为只读项，正式版不支持通过 `ALTER SYSTEM SET` 修改。

**配置建议**

保留默认配置。不要通过修改此参数请求共享锁或排他锁，也不要根据该标记推断会话持有的表锁或行锁。

## **PAGE_CHECKSUM**

**参数描述**

设置数据页的校验级别，用于发现页内容与校验值不一致的情况。别名为 `DB_BLOCK_CHECKSUM`。

**类型与取值范围**

`OG_TYPE_VARCHAR`，可选以下三个级别。

- `OFF`：关闭页校验。检查点写页时将页校验值标记为无效。
- `TYPICAL`：在数据页读入内存和写入磁盘时进行校验处理。
- `FULL`：在 `TYPICAL` 的基础上，还会在修改内存中符合校验条件的页之前进行校验。

**默认值**

内核默认值为 `TYPICAL`。单节点安装模板也可显式写入 `TYPICAL`，此时即使参数值与默认值相同，`ISDEFAULT` 也会显示为 `FALSE`。

**生效方式**

重启生效。持久变更后，应在实例重启后查询 `DV_PARAMETERS.RUNTIME_VALUE` 确认实际校验级别。

**配置建议**

建议保留 `TYPICAL`。需要加强内存页校验时，先评估 `FULL` 对 CPU 负载和业务延迟的影响。关闭校验会降低发现页损坏的能力。各级别的说明可参见[参数配置说明](../database_administration_guide/data_object_management/parameter_description.md#page_checksum)。

## **PLAN_DISPLAY_FORMAT**

**参数描述**

控制 `EXPLAIN` 输出的执行计划列和附加信息。

**类型与取值范围**

`CT_TYPE_VARCHAR`。可选以下四种基本格式。

| 格式 | 显示内容 |
| --- | --- |
| `SIMPLE` | 仅选择操作编号、操作名称和表名。使用前请参见下方的版本限制。 |
| `BASIC` | 在 `SIMPLE` 的基础上增加所有者、估算行数、代价、字节数和备注等列。 |
| `TYPICAL` | 在 `BASIC` 的基础上显示可用的谓词信息。 |
| `ALL` | 包含 `TYPICAL` 的显示选项，并启用 `QUERY_BLOCK` 和 `OUTLINE` 选项。 |

同一设置中不能指定两种不同的基本格式。可在基本格式后用逗号分隔附加选项 `PREDICATE`、`QUERY_BLOCK`、`OUTLINE`。只指定附加选项时，基本格式为 `SIMPLE`。设置为 `'BASIC,PREDICATE'` 时会忽略 `PREDICATE`。实际输出取决于查询及可用的计划信息。

**默认值**

`TYPICAL`。

**生效方式**

立即生效。执行 `EXPLAIN` 时优先使用当前会话通过 `ALTER SESSION` 指定的格式。未单独设置会话格式时，使用实例的 `PLAN_DISPLAY_FORMAT` 值。

**配置建议**

建议保留 `TYPICAL`，以便查看执行步骤和过滤条件。仅排查当前会话时，建议在会话级别调整，避免影响其他使用实例默认格式的会话。

**版本限制**

在 oGRAC 7.0.0-LTS 单节点文件系统实例中，使用 `TYPICAL` 时能正常显示计划。切换到 `SIMPLE` 后可以读回该值，但在同一会话中对同一查询执行 `EXPLAIN` 时未观察到计划输出。建议避免使用 `SIMPLE`，也避免省略基本格式而只指定附加选项。

## **QUORUM_ANY**

**参数描述**

设置主库等待远端日志确认时的目标备端数。每个源实例在自己的复制目的端中，统计日志刷盘位置已达到本次提交位置的备端数。该参数不参与 CMS 节点仲裁。

**类型与取值范围**

`OG_TYPE_INTEGER`，取值为 `[0,9]` 范围内的整数。通过 `ALTER SYSTEM SET` 设置时，取值还不能超过本实例日志发送模块记录的备端数量。

- `0`：关闭按数量确认的方式。提交是否需要等待备端仍取决于保护模式和复制目的端配置。
- 正整数：按达到目标刷盘位置的备端数量判断是否满足确认要求。

**默认值**

`0`。

**生效方式**

`DV_PARAMETERS.EFFECTIVE` 标记为 `reboot`。需要持久调整时，使用 `SCOPE=PFILE` 保存配置，重启后核对运行值。若在内存中修改，参数通知函数会更新内核中的确认数量，日志发送模块在等待确认时会读取该值。即使视图中的 `RUNTIME_VALUE` 尚未变化，也应考虑对当前事务提交的影响。

**配置建议**

没有备端时保留 `0`。配置前核对保护模式、归档模式和已启用的复制目的端。主库配置备端时需开启归档模式。

- 最大保护模式下，必须保留足够的备端。确认数不足时，事务提交可能持续等待。
- 最大可用模式下，实际等待的确认数还受已建立连接的备端数量及临时异步状态影响。
- 最大性能模式下，提交不等待远端确认。

详细配置见[双集群操作说明](../characteristic_description/dual_cluster_description/dual_cluster_operations_guide.md)。

## **RCY_NODE_READ_BUF_SIZE**

**参数描述**

设置集群恢复时为每个待恢复节点分配的重做日志读取缓冲区个数。读写位置在这些缓冲区之间循环切换。集群备份的日志读取过程也使用该参数分配缓冲区。

**类型与取值范围**

`OG_TYPE_INTEGER`，取值为 `[2,10]` 范围内的整数，单位为个。

**默认值**

`4`。

**生效方式**

重启生效。持久修改后，重启实例并核对 `DV_PARAMETERS.RUNTIME_VALUE`。

**配置建议**

建议保留默认值。调大前按待恢复节点数、每个节点的缓冲区个数和单个缓冲区大小估算内存开销。文件系统部署中，单个读取缓冲区的大小取自日志写缓冲区，其大小由 `LOG_BUFFER_SIZE` 计算得出。在使用 DBStor 的非主库上，恢复时取日志写缓冲区大小与 DBStor 日志段大小中的较大值。

## **RAFT_LOG_ASYNC_BUF_NUM**

**参数说明**：RAFT 日志异步缓冲区数量。

**取值范围**：整数，`[1,128]`。

**默认值**：`16`

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：RAFT 日志写入压力大、出现等待时可适当增大；增大占用更多内存。

## **RAFT_ELECTION_TIMEOUT**

**参数描述**

RAFT 选举超时，**单位为秒**。

**取值范围**

整数，`[3, 60]`，单位秒。

**默认值**

`5`。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

重启生效：`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。

**配置建议**

保持默认值；网络抖动较大的部署可适当调大，但会延长选举完成时间。

## **RAFT_FAILOVER_LIB_TIMEOUT**

**参数描述**

RAFT 故障切换库超时，**单位为秒**。

下发给 RAFT 库之前会乘 `MILLISECS_PER_SECOND`；默认 `600` 即 10 分钟。

**取值范围**

大于等于 `5` 的整数，单位秒；视图 `RANGE` 为 `[5, -)`，表示未给出上限。

**默认值**

`600`（10 分钟）。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

重启生效：`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。

**配置建议**

按故障切换可接受时长设置；调大会延长切换判定时间。

## **RAFT_LAYOUT_INFO**

**参数描述**

RAFT 集群布局信息。

启动加载时该值若为空，`attr->raft_layout_info` 被置为空串；但 `repl_raft.c` 随后仍**无条件**调用 `raft_lib_set_param("RAFT_LAYOUT_INFO", …)` 把该值传给 RAFT 库——空值也会调用设置接口。

**取值范围**

字符串；参数视图未提供范围。

**默认值**

空。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

重启生效：`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。

**配置建议**

该值由集群建立流程维护，不建议人工修改；需要重建集群关系时应使用配套的 RAFT 管理接口。

## **RAFT_LOCAL_ADDR**

**参数描述**

本节点的 RAFT 通信地址。

启动时与 `RAFT_NODE_ID`、`RAFT_PEER_IDS`、`RAFT_PEER_ADDRS`、`RAFT_KUDU_DIR` 一起传给 RAFT 库（`repl_raft.c`），用于建立节点间通信。

**取值范围**

字符串（`IP:端口`）；参数视图未提供范围。

**默认值**

空（未配置）。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

重启生效：`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。

**配置建议**

启用 RAFT（`ENABLE_RAFT=TRUE`）时必须配置本节点地址，并与对端地址列表一致；未启用 RAFT 时保持为空。

## **RAFT_NODE_ID**

**参数描述**

RAFT 节点编号。

**取值范围**

大于等于 `1` 的整数；视图 `RANGE` 为 `[1,-)`，表示未给出上限。

**默认值**

空（未配置）。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

重启生效：`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。

**配置建议**

集群内必须唯一，并与 `RAFT_PEER_IDS`（对端节点**编号**列表）、`RAFT_PEER_ADDRS`（对端地址列表）以及本节点 `RAFT_LOCAL_ADDR` 共同规划，保证编号与地址映射一致。注意 `RAFT_PEER_IDS` 存的是编号，不要填入 `IP:端口`。

## **RAFT_LOG_LEVEL**

**参数说明**：RAFT 日志级别，数值越大输出越详细。

**取值范围**：整数，`[0,6]`。

**默认值**：`2`

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：日常保持默认；排查 RAFT 复制异常时临时调大，问题定位后及时调回，避免日志量激增。

## **RAFT_PEER_ADDRS**

**参数描述**
配置 RAFT 对端节点的通信地址列表。内核启动加载该值后，会把它连同本地地址、节点编号和对端编号传给 RAFT 库。

**类型与取值范围**
`OG_TYPE_VARCHAR`。参数视图的 `RANGE` 为 `-`，未给出完整格式约束。启用 RAFT 时本参数不能为空；内核启动时按分号分隔地址组、按英文逗号分隔组内地址，每个地址项必须包含冒号，并校验冒号前的 IP 地址。该段代码不校验冒号后的端口值，端口及节点映射仍需按 RAFT 库和实际部署要求确认。

单组地址示例：`10.0.0.2:19111,10.0.0.3:19111`。此处仅展示 `IP:端口` 与逗号分隔的写法；部署时应使用实际对端地址和端口。

**默认值**
空字符串。

**生效方式**
重启生效。

**依赖与配置建议**

- 仅在规划启用 `ENABLE_RAFT` 的集群中，与 `RAFT_PEER_IDS`、`RAFT_NODE_ID`、`RAFT_LOCAL_ADDR` 一起配置；对端编号、地址顺序和实际网络拓扑应相互对应。
- 本参数的 SQL 设置接口只执行通用字符串校验，不能用“设置成功”判断 RAFT 通信已经建立。修改前确认各节点配置和回退方案；未启用 RAFT 时保持默认值。

**配套参数**

| 参数 | 作用及启用 RAFT 时的要求 |
| --- | --- |
| `ENABLE_RAFT` | RAFT 功能开关，默认 `FALSE`；关闭时内核跳过 RAFT 专用参数的启动加载。启用前需完成节点及网络配置。 |
| `RAFT_NODE_ID` | 当前节点编号；启用 RAFT 时不能为空，须为不小于 `1` 的无符号整数，并与集群节点规划一致。 |
| `RAFT_LOCAL_ADDR` | 当前节点的 RAFT 通信地址；启用 RAFT 时不能为空，使用 `IP:端口` 格式。启动加载会检查冒号及其前的 IP 地址，端口仍需按部署方案确认。 |

## **RAFT_PEER_IDS**

**参数描述**
配置 RAFT 对端节点编号列表；内核把该值与对端地址一同传给 RAFT 库初始化集群通信。

**类型与取值范围**
`OG_TYPE_VARCHAR`。参数视图的 `RANGE` 为 `-`。启动时启用 RAFT 的情况下不允许为空；编号列表的进一步格式和拓扑约束取决于 RAFT 库，不能仅由此参数的 SQL 设置结果推断。

**默认值**
空字符串。

**生效方式**
重启生效。

**依赖与配置建议**
与 `RAFT_PEER_ADDRS`、`RAFT_NODE_ID` 及实际节点清单一起规划；未启用 RAFT 时保持默认值。

## **RAFT_PRIORITY_LEVEL**

**参数描述**
配置传递给 RAFT 库的节点优先级级别。具体选主行为由 RAFT 库和优先级策略决定。

**类型与取值范围**
`OG_TYPE_VARCHAR`，内容为 `0` 至 `16` 的十进制无符号整数。SQL 设置时按字符串形式填写，例如 `'1'`。

**默认值**
`0`。

**生效方式**
重启生效。

**依赖与配置建议**
仅在已规划的 RAFT 集群中与 `RAFT_PRIORITY_TYPE` 一起调整；取值被接受不代表已改变实际选主结果。

## **RAFT_PRIORITY_TYPE**

**参数描述**
配置传递给 RAFT 库的优先级策略类型。

**类型与取值范围**
`OG_TYPE_VARCHAR`；`External`、`Random`、`Static`、`AZFirst`。

**默认值**
`External`。

**生效方式**
重启生效。

**依赖与配置建议**
在 RAFT 集群内统一规划策略，并按具体 RAFT 库版本确认各策略语义；单节点或未启用 RAFT 的部署保持默认值。

## **RAFT_RAFT_ENTRY_CACHE_MEMORY_SIZE**

**参数描述**
配置传递给 RAFT 库的日志条目缓存内存大小。

**类型与取值范围**
参数视图显示 `OG_TYPE_INTEGER`、`[1,-)`；实际配置值支持容量单位，例如 `1G`。最小值为 1 字节，视图未给出固定上限；还需考虑主机可用内存和 RAFT 库约束。

**默认值**
`2G`。

**生效方式**
参数视图标记为重启生效。该参数也注册了内存通知回调，不能据此认定 RAFT 库已在运行时调整缓存；以 `VALUE`、`RUNTIME_VALUE` 和实际 RAFT 状态分别判断。

**依赖与配置建议**
仅在启用 RAFT 且评估日志负载、内存预算后调整；避免为缓存分配过多内存。变更前规划重启及回退窗口。

## **RAFT_MAX_SIZE_PER_MSG**

**参数描述**

RAFT 单条消息的最大容量。

**取值范围**

容量值，**不小于 `64M`**；视图 `RANGE` 为 `[64M,-)`，表示未给出上限。

**默认值**

`128M`。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

重启生效：`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。

**配置建议**

按日志/消息大小与网络 MTU 评估；调大会增加单次发送的内存占用。

## **RAFT_MEMORY_THRESHOLD**

**参数描述**

RAFT 使用的内存阈值，按容量描述。

**取值范围**

容量值；参数视图未提供范围。

**默认值**

`5G`。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

重启生效：`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。

**配置建议**

按实例内存总量与 RAFT 日志量评估，预留足够余量，避免与数据库缓冲池争抢内存。

## **RAFT_START_MODE**

**参数描述**
配置 RAFT 模块初始化时传入的启动模式。

**类型与取值范围**
`OG_TYPE_INTEGER`，`[0,3]`。现有数据库参数视图没有解释各数值的完整含义；应按所用 RAFT 库和集群部署方案选择。

**默认值**
`0`。

**生效方式**
重启生效。

**依赖与配置建议**
本参数与 `ENABLE_RAFT` 及 RAFT 集群启动流程相关，普通单节点部署保持 `0`。未经集群方案确认，不通过改动此值尝试恢复或切换角色。

## **RAFT_TLS_DIR**

**参数描述**
指定传递给 RAFT 库的 TLS 材料目录。空值时内核不向 RAFT 库传入此目录。

**类型与取值范围**
`OG_TYPE_VARCHAR`，参数视图的 `RANGE` 为 `-`。设置非空值时，内核要求路径对应已存在、可读写的目录，并校验长度及特殊字符；目录通过校验不代表 TLS 握手成功。

**默认值**
空字符串。

**生效方式**
重启生效。

**依赖与配置建议**
仅在按 RAFT 安全部署方案准备好各节点所需材料和目录权限后设置；避免把目录内容或密钥写入命令输出、日志和截图。未启用 RAFT 时保持默认值。

## **RAFT_KUDU_DIR**

**参数描述**

RAFT 使用的本地数据目录。

启动加载时若该值为空，内核会把它补成默认目录 `<数据目录>/kudu`（`pkg/src/kernel/replication/repl_raft.c`），再传给 RAFT 库。

**取值范围**

字符串（目录路径）；参数视图未提供范围。

**默认值**

空（启动时按 `<数据目录>/kudu` 处理）。

**生效方式**

重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

重启生效：`ALTER SYSTEM SET` 成功后 `VALUE` 立即变、`RUNTIME_VALUE` 仍为旧值，重启后两者才一致。

**配置建议**

仅在需要把 RAFT 数据放到独立磁盘时显式指定；目录需预先存在且属主为数据库用户。

## **REPL_AUTH**

**参数说明**：复制连接的认证开关。开启后复制连接需要认证，SCRAM 等认证方式才生效。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：`FALSE`

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：多节点部署且需要认证复制连接时开启；开启后需同时配置 `REPL_SCRAM_AUTH` 与认证凭据，并保证两端一致。

## **REPL_PORT**

**参数说明**：复制监听端口。`0` 表示不启用，非 0 时取 `[1024,65535]` 区间内的端口号。

**取值范围**：整数，`0` 或 `[1024,65535]`。

**默认值**：`0`

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：启用前确认端口未被占用且防火墙已放通；端口须与对端复制配置一致。

## **REPL_SCRAM_AUTH**

**参数说明**：复制连接是否使用 SCRAM 认证。仅在 `REPL_AUTH=TRUE` 时生效。

**取值范围**：布尔值，`FALSE,TRUE`。

**默认值**：内核默认值 `FALSE`；7.0.0-LTS 安装值为 `TRUE`。

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：多节点部署建议开启以获得更强的认证强度；两端须同时启用并支持 SCRAM，否则复制认证会失败。

## **REPL_TRUST_HOST**

**参数说明**：复制信任主机列表。

**取值范围**：字符串（主机地址列表）；参数视图未提供范围。

**默认值**：（空）

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：按对端实际地址填写，避免使用过宽的通配范围。

## **REPL_WAIT_TIMEOUT**

**参数说明**：复制等待超时时间。

**取值范围**：整数，最小值为 `3`，单位秒。

**默认值**：`10`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：网络 RTT 大或跨机房部署时可适当增大；过大导致故障检测变慢。

## **SSL_CA**

**参数说明**：SSL CA 证书文件路径。

**取值范围**：字符串（文件路径）；参数视图未提供范围。

**默认值**：（空）

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：启用 SSL 前先准备好证书文件；文件权限设为「运行用户可读，其他用户不可读」。

## **SSL_CERT**

**参数说明**：SSL 服务器证书文件路径。

**取值范围**：字符串（文件路径）；参数视图未提供范围。

**默认值**：（空）

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：与 `SSL_KEY` 配对使用，证书与私钥须匹配；文件权限设为「运行用户可读，其他用户不可读」。

## **SSL_CIPHER**

**参数说明**：SSL 加密套件配置。

**取值范围**：字符串（套件列表）；参数视图未提供范围。

**默认值**：（空）

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：按安全基线选择，避免包含已废弃的弱套件。

## **SSL_CRL**

**参数说明**：SSL 证书吊销列表文件路径。

**取值范围**：字符串（文件路径）；参数视图未提供范围。

**默认值**：（空）

**生效方式**：重启生效（`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`）。

**配置建议**：需要吊销检查的合规场景才配置，并建立 CRL 定期更新机制；文件权限设为「运行用户可读，其他用户不可读」。

## **SSL_EXPIRE_ALERT_THRESHOLD**

**参数说明**：证书过期告警阈值，单位天。

**取值范围**：整数，`[7,180]`。

**默认值**：`90`

**生效方式**：立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**：提前告警窗口。证书更换周期长的环境可加大，但不建议小于 7。

## **RAFT_TOKEN_VERIFY**

**参数描述**
配置传递给 RAFT 库的令牌校验开关。

**类型与取值范围**
`OG_TYPE_VARCHAR`；设置校验接受大写 `TRUE` 或 `FALSE`。参数视图的 `RANGE` 为 `-`，不能据此推断可接受其他拼写。

**默认值**
`FALSE`。

**生效方式**
重启生效。

**依赖与配置建议**
启用前按 RAFT 库的安全配置要求准备令牌并协调集群各节点；未启用 RAFT 或尚未完成安全部署时保持默认值。设置接口接受 `TRUE` 不等于令牌校验已经工作。

## **RAFT_PENDING_CMDS_BUFFER_SIZE**

**参数描述**：设置 RAFT 待处理命令缓冲区大小。

**类型与取值范围**

`OG_TYPE_INTEGER`；取值范围 `[1, 4294967295]`（下限 1；上限按 32 位无符号整数校验）。

**默认值**：1000（7.0.0-LTS 实例 `DV_PARAMETERS.DEFAULT_VALUE`）。

**生效方式**：`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`。7.0.0-LTS 实测：`ALTER SYSTEM SET` 后 `VALUE` 立即变、`RUNTIME_VALUE` 不变；重启后 `RUNTIME_VALUE` 才等于新 `VALUE`。使用 `SCOPE=MEMORY` 仅用于临时验证、不持久化；持久化请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`。

**配置建议**：视图 `RANGE` 为 `[1,-)`，即未给出固定上限。7.0.0-LTS 实测下限被拒，报错原文：

```
alter system set RAFT_PENDING_CMDS_BUFFER_SIZE = 0;  ->  OG-00209, The value of parameter "RAFT_PENDING_CMDS_BUFFER_SIZE" is too small, at least 1
```

上限为 4294967295（32 位无符号整数校验上限）。修改需重启。**生效条件**：仅在启用 RAFT 的部署中生效；单节点、未启用 RAFT 时该值仅保存，不代表已生效。

**试设与恢复示例**（下列设置值取自7.0.0-LTS 实测设置过的值）：

```sql
-- 试设（7.0.0-LTS 实测设置值 2000）
ALTER SYSTEM SET RAFT_PENDING_CMDS_BUFFER_SIZE = 2000 SCOPE=MEMORY;

-- 读回
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='RAFT_PENDING_CMDS_BUFFER_SIZE';

-- 恢复安装后原值（7.0.0-LTS 实例安装后原值为 1000，请与实际实例核对后再执行）
ALTER SYSTEM SET RAFT_PENDING_CMDS_BUFFER_SIZE = 1000 SCOPE=MEMORY;
-- 该参数为 reboot 生效：重启（deploy stop / deploy start）后 RUNTIME_VALUE 才恢复为新设置值
```

## **RAFT_RECEIVE_BUFFER_SIZE**

**参数描述**：设置 RAFT 接收缓冲区大小。

**类型与取值范围**：`OG_TYPE_INTEGER`；取值范围 `[1,10000]`。

**默认值**：100（7.0.0-LTS 实例 `DV_PARAMETERS.DEFAULT_VALUE`）。

**生效方式**：`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`。7.0.0-LTS 实测：`ALTER SYSTEM SET` 后 `VALUE` 立即变、`RUNTIME_VALUE` 不变；重启后 `RUNTIME_VALUE` 才等于新 `VALUE`。使用 `SCOPE=MEMORY` 仅用于临时验证、不持久化；持久化请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`。

**配置建议**：取值范围 `[1,10000]`。7.0.0-LTS 实测越界被拒，报错原文：

```
alter system set RAFT_RECEIVE_BUFFER_SIZE = 99999;  ->  OG-00211, The value of parameter "RAFT_RECEIVE_BUFFER_SIZE" should be in [1, 10000]
```

（`OG-00211` 是 7.0.0-LTS 实测见到的第三类越界错误码，`should be in [a, b]` 形式，与 `OG-00209`（too small）、`OG-00210`（too large）并列。）修改需重启。**生效条件**：仅在启用 RAFT 的部署中生效；单节点、未启用 RAFT 时该值仅保存，不代表已生效。

**试设与恢复示例**（下列设置值取自7.0.0-LTS 实测设置过的值）：

```sql
-- 试设（7.0.0-LTS 实测设置值 200）
ALTER SYSTEM SET RAFT_RECEIVE_BUFFER_SIZE = 200 SCOPE=MEMORY;

-- 读回
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='RAFT_RECEIVE_BUFFER_SIZE';

-- 恢复安装后原值（7.0.0-LTS 实例安装后原值为 100，请与实际实例核对后再执行）
ALTER SYSTEM SET RAFT_RECEIVE_BUFFER_SIZE = 100 SCOPE=MEMORY;
-- 该参数为 reboot 生效：重启（deploy stop / deploy start）后 RUNTIME_VALUE 才恢复为新设置值
```

## **RAFT_SEND_BUFFER_SIZE**

**参数描述**：设置 RAFT 发送缓冲区大小。

**类型与取值范围**：`OG_TYPE_INTEGER`；取值范围 `[1,10000]`。

**默认值**：100（7.0.0-LTS 实例 `DV_PARAMETERS.DEFAULT_VALUE`）。

**生效方式**：`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`。7.0.0-LTS 实测：`ALTER SYSTEM SET` 后 `VALUE` 立即变、`RUNTIME_VALUE` 不变；重启后 `RUNTIME_VALUE` 才等于新 `VALUE`。使用 `SCOPE=MEMORY` 仅用于临时验证、不持久化；持久化请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`。

**配置建议**：取值范围 `[1,10000]`。7.0.0-LTS 实测越界被拒，报错原文：

```
alter system set RAFT_SEND_BUFFER_SIZE = 0;  ->  OG-00211, The value of parameter "RAFT_SEND_BUFFER_SIZE" should be in [1, 10000]
```

修改需重启。**生效条件**：仅在启用 RAFT 的部署中生效；单节点、未启用 RAFT 时该值仅保存，不代表已生效。

**试设与恢复示例**（下列设置值取自 7.0.0-LTS 实测设置过的值）：

```sql
-- 试设（7.0.0-LTS 实测设置值 200）
ALTER SYSTEM SET RAFT_SEND_BUFFER_SIZE = 200 SCOPE=MEMORY;

-- 读回
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='RAFT_SEND_BUFFER_SIZE';

-- 恢复安装后原值（7.0.0-LTS 实例安装后原值为 100，请与实际实例核对后再执行）
ALTER SYSTEM SET RAFT_SEND_BUFFER_SIZE = 100 SCOPE=MEMORY;
-- 该参数为 reboot 生效：重启（deploy stop / deploy start）后 RUNTIME_VALUE 才恢复为新设置值
```

## **USE_RBP**

**参数描述**  
RBP 总开关。开启后，数据库可与 RBPS 配合保存和读取恢复所需页面，用于缩短实例或节点故障后的恢复时间。

**版本说明**

本节 RBP 参数定义以 oGRAC 7.0.0 实现为依据。在 openEuler 20.03/aarch64 的 7.0.0 发行包中，`DV_PARAMETERS` 实测包含 `USE_RBP`、`RBP_PORT` 和 `RBP_RT_ANALYSIS`；此前测试的 7.0.0-RC3 发行包未检出这三项。使用其他发行包前，应先在实际实例的参数视图中核对可用项。

默认关闭：未部署 RBPS 或不需要恢复加速时，关闭该能力可以避免引入额外资源开销。

**取值范围**

- 布尔型。
- `TRUE`、`ON`、`1`：启用 RBP。
- `FALSE`、`OFF`、`0`：关闭 RBP。
- 建议统一使用 `TRUE` / `FALSE`，便于与参数视图对照。

**默认值**  
`FALSE`

**生效方式**  
重启生效。可用 `SCOPE=PFILE` 写入参数文件，按部署流程重启后检查运行值；`MODIFIABLE=TRUE` 不表示无需重启即可启用 RBP。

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

**部署形态**

该参数在内核中已注册（`srv_param.c:1200`，默认 `TRUE`，取值 `FALSE,TRUE,OFF,ON,0,1`，重启生效）。本安装包的单节点部署未部署 RBPS，参数视图（共 442 项）中 `RBP_FOR_RECOVERY` 零命中，`%RBP%` 与 `%RECOVERY%` 均无匹配项，`show parameter RBP_FOR_RECOVERY` 亦无返回。

**配置建议**

- 常规恢复加速场景保持默认值。
- 需要临时关闭 RBP 恢复加速时，可设置为 `FALSE` 后重启实例。

## **RBP_IP**

**参数描述**  
配置数据库连接 RBPS 的目标地址列表，最多可配置 8 个 IPv4 地址。

在两节点 DTC 部署中，数据库侧通常配置为连接对端 RBPS。RBP 通信建议与业务访问使用不同网卡。

**类型**

`OG_TYPE_VARCHAR`。

**取值范围**

- 非空字符串。
- 可配置英文逗号分隔的 IPv4 地址列表，最多 8 个地址。
- 地址列表不支持空项或分号分隔。

**默认值**  
`127.0.0.1`

**生效方式**  
重启生效。

**配置建议**

- 仅在计划使用 RBP/RBPS 时，根据 `USE_RBP`、`RBP_PORT` 及 RBPS 的实际部署配置目标地址；该地址列表不会自行启动 RBPS。
- 根据部署规划填写 RBPS 路由目标地址，例如 `node1_rbp_ip,node0_rbp_ip`；配置时需将示例占位符替换为实际 IPv4 地址。
- 按节点编号配置地址列表时，确保地址顺序与部署规划中的节点和 RBPS 路由关系一致。
- 如果 RBP 使用独立网卡，建议配置 RBP 网络上的地址，而不是业务访问地址。

## **RBP_PORT**

**参数描述**  
配置数据库连接 RBPS 的 TCP 端口。该端口必须与 RBPS 服务端 `rbps.conf` 中的监听端口一致。


**取值范围**  
整数，`[1024, 65535]`

该参数指定数据库连接 RBPS 的目标 TCP 端口，不是数据库 SQL 客户端监听端口。

**默认值**  
`2611`

**生效方式**  
重启生效。

**配置建议**

- 如需变更端口，需要同步修改所有数据库节点的 `RBP_PORT` 和所有相关 RBPS 的服务端监听端口，并重启对应组件。
- 写入参数文件后，应在重启及服务端端口调整完成后核对运行值和连通性；仅设置成功不能证明数据库已连接到新的 RBPS 端口。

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

- 布尔型。
- `TRUE`、`ON`、`1`：开启运行期分析。
- `FALSE`、`OFF`、`0`：关闭运行期分析。

**默认值**  
`FALSE`

**生效方式**  
重启生效。

**配置建议**

- 该参数需要 `USE_RBP=TRUE`、`RBP_FOR_RECOVERY=TRUE` 才有实际意义。
- oGRAC 7.0.0 的运行期分析启用检查还要求 DTC 集群模式、节点数为 2，并且未启用 DBStor。单独将本参数设为 `TRUE` 不足以证明运行期分析线程已经工作。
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
安装时指定。运行期禁止通过`ALTER SYSTEM SET`修改当前redo刷盘的模式为与当前安装的数据库不匹配的模式。

**配置建议**

- 一般保持默认值。

## **PARA_LOG_DUAL_CLUSTER_CHANNELS**

**参数描述**

控制并行刷盘双集群中主节点向复制目的端发送 redo 日志的通道数。

**取值范围**

- `0`：每个源日志分组（lane）使用一个通道。
- `1`～`24`：指定复制通道数，实际通道数不超过源日志分组数。

**默认值**

`0`

**生效方式**

重启实例后生效。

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

默认值为 `300`。该值限制单次从 RBP 队列扫描的候选项数量；实际效率取决于队列内容和工作负载。

**类型**

`OG_TYPE_INTEGER`。

**取值范围**  
整数，`[100, 1000000]`

**默认值**  
`300`

**生效方式**  
立即生效。

**配置建议**

- 未启用 `USE_RBP` 或未部署 RBPS 时保持默认值；这时即使设置接口成功，也无法据此验证实际页面组装和发送行为。
- 在 RBP 写入队列确有扫描瓶颈时再调整；增大上限会允许单次遍历更多候选项，应结合负载与 CPU 开销评估。

## **_QOS_SLEEP_TIME**

**参数描述**

设置 QOS（服务质量控制）限流退避过程中单次等待的基础时长，单位为毫秒。

开启 `_ENABLE_QOS` 后，受 QOS 保护的内部流程在并发执行数达到阈值时会循环退避等待，每轮实际等待时长约为 `_QOS_SLEEP_TIME × (1000 + itl_id % _QOS_RANDOM_RANGE)` 微秒。其中 `itl_id` 为会话最近一次修改数据页时使用的页面 ITL 槽号；当 `_QOS_RANDOM_RANGE` 取最小值 `1` 时，等待时长即为 `_QOS_SLEEP_TIME` 毫秒。

该参数只影响受 QOS 保护的内部流程（如 UNDO 预分配/预加载）的退避等待，不会改变普通 SQL 会话的执行等待。累计等待超过 200 毫秒后停止退避，实际累计等待可能略超过该值。

**取值范围**

- 整数，`[1, 4294967295]`，单位为毫秒。
- 设置为 `0` 时会被拒绝。

**默认值**

`20`

**生效方式**

在线生效与重启生效并存。通过 `SCOPE=MEMORY/BOTH` 修改立即生效，重启后失效；持久化需通过 `SCOPE=PFILE` 或修改配置文件后重启数据库。

**配置建议**

- 只有 `_ENABLE_QOS=TRUE` 时才产生实际作用，调整前先确认 QOS 开关状态。
- 一般保持默认值。该参数不用于给业务会话限流。
- 调整时应同时评估 `_QOS_CTRL_FACTOR` 与 `_QOS_RANDOM_RANGE`。

## **_QOS_RANDOM_RANGE**

**参数描述**

设置 QOS 限流退避的随机抖动范围，用于打散多个并发执行者的退避等待时长，避免集中苏醒后再次争抢资源。

单次等待中的随机系数为 `(1000 + itl_id % _QOS_RANDOM_RANGE) / 1000`，其中 `itl_id` 为会话最近一次修改数据页时使用的页面 ITL 槽号。默认取值 `64` 时随机系数约为 `[1.000, 1.063]`。

该参数仅在 `_ENABLE_QOS=TRUE` 时生效，与 `_QOS_SLEEP_TIME` 共同决定单次退避的实际等待时长，同样只作用于受 QOS 保护的内部流程。

**取值范围**

- 整数，`[1, 4294967295]`。
- 设置为 `0` 时会被拒绝。

**默认值**

`64`

**生效方式**

在线生效与重启生效并存。通过 `SCOPE=MEMORY/BOTH` 修改立即生效，重启后失效；持久化需通过 `SCOPE=PFILE` 或修改配置文件后重启数据库。

**配置建议**

- 一般保持默认值。
- 高并发场景下出现周期性集中苏醒时，可适当调大该值以进一步打散等待时间。
- 该参数只决定抖动上限，不决定等待时长本身。

## **_QUERY_TOPN_THRESHOLD**

**参数描述**

设置启用 TOP-N 排序优化的 `ROWNUM` 行数上限阈值。

当查询结果集排序算子的 `rownum_upper` 不超过该阈值，且该阈值不为 `0` 时，执行器改用 TOP-N 排序方式处理，无需对全部结果集排序，从而减少排序开销与中间结果物化量。该阈值同时参与 `EXPLAIN` 输出执行计划的判断。

设置为 `0` 时关闭该优化，带有 `ROWNUM` 上限的排序按普通全量排序处理。

**取值范围**

- 整数，`[0, 10000]`。
- `0` 表示关闭 TOP-N 排序优化。

**默认值**

`1000`

**生效方式**

立即生效。

**配置建议**

- 一般保持默认值。
- 业务中 `ROWNUM` 上限较大的排序（如深分页）可适当调大该值。
- 阈值并非越大越好：取值过大时，原本适合普通排序的结果集也会改用 TOP-N 方式，应结合 `EXPLAIN` 的实际执行计划评估。

## **_RCY_CHECK_PCN**

**参数描述**

控制崩溃恢复、日志回放等重做（Redo）过程中是否校验页面的 PCN（Page Change Number）。

设置为 `TRUE` 时，重做符合条件的日志记录会校验页面 PCN 是否与日志记录匹配，用于识别重做顺序异常、重复重做或漏重做导致的页面不一致。

以下情形不参与 PCN 校验：进入/离开页面的控制类日志、逻辑操作日志、格式化页面的重做、页面栈为空、页面 PCN 为 0、页面已标记软损坏，以及表级 nologging 操作产生的重做。此外，进入页面时若页面所在表空间为 NOLOGGING 属性，或指定了不读盘的选项，该层会被标记为跳过，其后属于该层的日志记录不再参与校验；数据库已处于 OPEN 状态且日志类型为事务结束或 XA 一阶段提交时，若该层已被标记为跳过，同样不参与校验。

**取值范围**

- `TRUE`：重做时校验页面 PCN。
- `FALSE`：重做时不校验页面 PCN。

**默认值**

`TRUE`

**生效方式**

立即生效。

**配置建议**

- 保持默认值 `TRUE`，以便在恢复过程中尽早发现页面不一致。
- 仅在性能压测、缺陷定位等场景下临时关闭。关闭后将失去该层面的校验能力，不建议在生产环境长期关闭。

## **_RCY_SLEEP_INTERVAL**

**参数描述**

设置并行恢复等待日志回放到位时的自旋休眠间隔，单位为自旋轮数。

并行恢复的等待循环中，每累计自旋该参数所设置的轮数后执行一次休眠并释放 CPU，随后计数清零并继续自旋等待。

**取值范围**

- 整数，`[1, 1024]`，单位为自旋轮数。

**默认值**

`32`

**生效方式**

立即生效。

**配置建议**

- 一般保持默认值。
- 减小该值会缩短连续自旋时长、使休眠更频繁，减少 CPU 空转，但等待日志到位的响应可能变慢。
- 增大该值会延长连续自旋时长、降低休眠频率，空转期间的 CPU 占用随之上升，响应相对更快。
- 实际效果与并行回放线程数、日志产生速率等负载相关，调整后应结合并行恢复的实际运行指标评估。

## **_REMOTE_ACCESS_LIMIT**

**参数描述**

设置集群多写（DTC）场景下，页面被本节点远程访问的次数上限。

当页面的远程访问次数达到该阈值时，页面属主节点在响应一致性读页面（PCR）请求时会标记强制转换，促使页面归属迁移到访问节点，以减少后续的跨节点访问次数与访问时延。

设置为 `0` 时不进行强制转换，即不限制页面的远程访问次数。

**取值范围**

- 整数，`[0, 255]`。
- `0` 表示不限制远程访问次数。

**默认值**

`4`

**生效方式**

立即生效。

**配置建议**

- 一般保持默认值。
- 热点页面存在大量跨节点一致性读、且跨节点访问已成为瓶颈时，可适当调小该值，让页面更快地归属到访问节点。
- 调小会增加页面归属迁移的频率；调大或设置为 `0` 会保留更多跨节点访问，应结合集群节点间的负载与网络状况评估。

## **_REPL_MAX_PKG_SIZE**

**参数描述**

设置主备复制链路单次发送的数据包大小上限。

取值不为 `0` 时，待发送数据按该大小拆分为多个数据包依次发送；取值为 `0` 时不拆分，整块数据一次性发送。

该参数影响主备间日志传输、备机增量构建、归档日志拉取、页面自动修复、备份集传输等复制相关链路的分包行为。分包不会缩减已分配的发送缓冲区。

**取值范围**

- `0`：不分包，整块数据一次性发送。
- `[512K, 8M]`：按该大小分包发送，支持 `K`、`M` 单位。不在该区间内的非 `0` 取值会被拒绝。

**默认值**

`0`

**生效方式**

立即生效。

**配置建议**

- 一般保持默认值 `0`，由数据库按整块数据发送。
- 网络单次传输能力受限时，可设置具体的分包大小，取值应落在 `[512K, 8M]` 区间内。
- 分包过小会增加收发交互次数与单批处理开销，使整体传输耗时上升；分包过大会接近不分包的效果。调整时应在单次发送大小、发送调用次数与传输总耗时之间权衡。

## **_RESERVED_SQL_CURSORS**

**参数描述**

设置实例为系统会话预留的 SQL 游标数量。该参数与 `_SQL_CURSORS_EACH_SESSION` 共同决定 SQL 游标池的规模：

- 初始游标数 = `_RESERVED_SQL_CURSORS` + `_SQL_CURSORS_EACH_SESSION` × 34（34 为固定的系统会话数）
- 游标池可扩展上限 = `_RESERVED_SQL_CURSORS` + `_SQL_CURSORS_EACH_SESSION` × `SESSIONS`

初始游标数在数据库启动时一次性分配。在线调大只会抬高可扩展上限，不会重算启动时已分配的初始游标池。

**取值范围**

- 整数，`[0, 1000]`。

**默认值**

`80`

**生效方式**

立即生效。在线修改会立即更新游标池的可扩展上限；启动时已分配的初始游标池不会因此重新计算，调整初始规模需修改参数文件后重启数据库。该参数仅支持在线调大，不支持在线调小。

**配置建议**

- 一般保持默认值。
- 会话并发量较高、游标池频繁触发扩展时，可适当调大该值，但不应超过上限 `1000`。
- 该参数与 `_SQL_CURSORS_EACH_SESSION`、`SESSIONS` 共同决定共享内存中游标池的占用，调整时应一并评估内存开销。

## **OG_GDV_SQL_SESS_TMOUT**

**参数描述**

全局数据视图（GDV）相关 SQL 的会话级超时时间，**单位为秒**。

超时判断用该值乘 `MICROSECS_PER_SECOND` 换算；`0` 表示空闲会话在下一次检查时即满足超时条件。

**取值范围**

整数。视图 `RANGE` 为 `[0,1000]`；在线 `ALTER SYSTEM SET` 只做整数转换（`sql_notify_als_gdv_sess_tmout`），**不按该上界校验**——设置 1001 会成功。超范围取值请自行避免。

**默认值**

`10`。

**生效方式**

立即生效（`MODIFIABLE=TRUE`、`EFFECTIVE=immediately`）。

**配置建议**

按 GDV 查询的空闲会话回收需求设置秒数；`0` 会让空闲会话在下一次检查即被判超时，除测试场景外不要设为 0。

## **_RESTORE_CHECK_VERSION**

**参数描述**

控制执行 RESTORE 时是否校验备份集的数据库版本与当前数据库版本一致。

设置为 `TRUE` 时，恢复任务在打开备份集阶段做版本校验，避免使用不兼容的备份集恢复数据。校验取版本号按点号分隔的前三段进行比较（例如 `7.0.0.sp001` 只比较 `7.0.0`），前三段一致才通过，构建后缀不同不影响通过。旧的非并行备份格式在校验开启时会被直接拒绝。

设置为 `FALSE` 时跳过该版本校验，直接继续恢复。

**取值范围**

- `TRUE`：RESTORE 时校验备份集版本。
- `FALSE`：RESTORE 时不校验备份集版本。

**默认值**

`TRUE`

**生效方式**

重启生效。

**配置建议**

- 保持默认值 `TRUE`，在恢复早期发现版本不匹配。
- 仅在前三段版本号确实不同的备份集、且已评估兼容性风险并确需恢复时才设置为 `FALSE`。
- 旧的非并行格式备份集在校验开启时会被直接拒绝，只能将该参数设置为 `FALSE` 后使用。

## **_SERIALIZED_COMMIT**

**参数描述**

控制事务结束阶段是否串行排队执行。

设置为 `TRUE` 后，事务在进入结束阶段时会获取所在实例事务区的串行提交锁，使同一事务区内处于该阶段的操作排队执行。会获取该锁的路径包括普通事务提交、普通事务回滚的收尾、XA 事务的一阶段准备，以及 XA 事务提交与回滚的收尾。因此开启后并非只有 `COMMIT` 会串行，上述操作之间也会互相排队。

默认值为 `FALSE`，即这些操作可以并行进行。

**取值范围**

- `TRUE`：事务结束阶段串行排队执行。
- `FALSE`：事务结束阶段并行执行。

**默认值**

`FALSE`

**生效方式**

重启生效。

**配置建议**

- 保持默认值 `FALSE`，以获得更高的提交并发能力与吞吐。
- 仅在需要控制提交顺序，或排查与并发提交相关的确定性问题时临时设置为 `TRUE`。
- 开启后会降低提交并发度，且事务回滚收尾、XA prepare 也会参与排队，因此大回滚、XA 事务较多的业务受影响更明显，不建议在生产环境长期使用。

## **INIT_LOCK_POOL_PAGES**

**参数描述**

设置实例初始化锁池时从共享内存池申请的页数。`lock_area_init` 按此值创建锁池，并据此确定初始锁项容量。这里的页是共享内存池的页，7.0.0 源码中的大小为 32 KiB。

**类型与取值范围**

`OG_TYPE_INTEGER`。取值为 `[128, 32768]` 内的整数，单位为页。视图将上限显示为 `32K`，设置时使用整数页数。

**默认值**

`1024`。

**生效方式**

可修改，`DV_PARAMETERS.EFFECTIVE` 为 `reboot`。在线设置的通知函数更新实例属性，实际锁池容量由启动时的建池过程决定。持久调整可用 `SCOPE=PFILE`，在维护窗口重启后确认运行值。

**配置建议**

结合 `SHARED_POOL_SIZE` 和锁使用情况规划初始页数。共享池还供其他组件使用，调大初始锁池会减少可供它们分配的空间。内存紧张时应先评估启动所需的共享池空间，再选择页数。

## **INI_TRANS**

**参数描述**

设置新建用户表和索引在未指定 `INITRANS` 时使用的默认初始事务槽数。建表和建索引的解析路径读取实例的 `INI_TRANS`，对象语句显式指定的 `INITRANS` 优先。`SYS` 模式对象有单独的默认值路径。

**类型与取值范围**

`OG_TYPE_INTEGER`。取值为 `[1, 255]` 内的整数，单位为事务槽。

**默认值**

`2`。

**生效方式**

可在线修改，`DV_PARAMETERS.EFFECTIVE` 为 `immediately`。修改后，后续建表和建索引语句解析时可以读取新的实例默认值。已有对象保留各自的 `INITRANS` 配置。

**配置建议**

通常保留默认值。若同一数据页上的并发事务经常争用事务槽，先检查相关表或索引，再按对象评估 `INITRANS`。初始事务槽会占用页内空间，提高实例默认值会影响后续创建的多个对象。

## **LARGE_VARIANT_MEMORY_AREA_SIZE**

**参数描述**

指定实例全局共享内存（SGA）中大页变长内存区的容量。实例启动时将该区域划分为 256 KiB 内部内存页，供变长内存池使用。SQL 执行等路径通过 `vmc_alloc` 分配变长内存时，先尝试 `VARIANT_MEMORY_AREA_SIZE` 对应的普通区，分配失败后再尝试大页区。

**类型与取值范围**

`OG_TYPE_INTEGER`。取值为 `[1M, 32T]`，单位为字节，支持容量后缀。合法范围是参数校验范围，实际可分配容量受实例的 SGA 总量及可用内存约束。

**默认值**

`32M`。

**生效方式**

可修改，`DV_PARAMETERS.EFFECTIVE` 为 `reboot`。持久修改可使用 `SCOPE=PFILE` 并在维护窗口重启。使用 `SCOPE=MEMORY` 试设时，可分别查询 `VALUE` 和 `RUNTIME_VALUE`，区分内存配置记录与本次启动加载的值。

**配置建议**

结合 `VARIANT_MEMORY_AREA_SIZE`、其他 SGA 内存区和主机可用内存估算启动开销。调整前确认工作负载确有变长内存分配压力，并为实例其他内存和操作系统保留空间。

下例适用于原值和运行值均为 `32M` 的验证实例。请先记录实际原值，恢复时使用该实例记录的值。7.0.0-LTS 实例上试设后读回 `33M / 32M`，恢复后读回 `32M / 32M`。验证范围为设置接口及读回。

```sql
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS
WHERE NAME = 'LARGE_VARIANT_MEMORY_AREA_SIZE';

ALTER SYSTEM SET LARGE_VARIANT_MEMORY_AREA_SIZE = 33M SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS
WHERE NAME = 'LARGE_VARIANT_MEMORY_AREA_SIZE';

ALTER SYSTEM SET LARGE_VARIANT_MEMORY_AREA_SIZE = 32M SCOPE=MEMORY;
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS
WHERE NAME = 'LARGE_VARIANT_MEMORY_AREA_SIZE';
```

## **LOB_REUSE_THRESHOLD**

**参数描述**

设置 LOB 段尝试复用空闲页的容量门槛。LOB 分配路径将该值按数据库页大小折算为页数，再与该段已分配的页数比较。段达到门槛后，还需满足空闲页比例达到 `PCTVERSION`、段未处于收缩状态、待复用页通过事务安全检查等条件。

**类型与取值范围**

`OG_TYPE_INTEGER`。取值为 `[4M, 4G)`，单位为字节，支持容量后缀。`4M` 可用，最大整数值为 `4G - 1` 字节。

**默认值**

`80M`。

**生效方式**

可在线修改，`DV_PARAMETERS.EFFECTIVE` 为 `immediately`。通知函数更新实例阈值，后续 LOB 页分配按新值判断是否尝试复用。

**配置建议**

根据 LOB 段增长、可复用页比例和写入负载评估。提高门槛可能推迟尝试复用，使段继续增长。需要验证复用时，应在隔离环境观测实际页分配和事务条件。

## **LOCAL_KEY**

**参数描述**

保存由本实例因子密钥保护的工作密钥编码串。启动加载路径在该参数为空时生成工作密钥并保存。修改此参数时，通知函数会尝试用新工作密钥重新加密已有的 `SSL_KEY_PASSWORD`。

**类型与取值范围**

`OG_TYPE_VARCHAR`。视图显示长度要求为 `88`。设置值须为长度 88 字节的工作密钥编码串，并通过与本实例因子密钥配合的加密校验。

**默认值**

内核注册默认值为空字符串。初始化完成的实例可保存已经生成的工作密钥。

**生效方式**

`DV_PARAMETERS.MODIFIABLE` 为 `TRUE`，`EFFECTIVE` 为 `immediately`。7.0.0 的设置校验要求 `SCOPE=BOTH`。修改涉及运行配置、参数文件和已有 SSL 口令密文，应通过实例的密钥维护流程进行。

**配置建议**

保护工作密钥、因子密钥、相关配置及备份。核对参数时，只查询类型、长度、生效方式等非敏感属性，值字段使用掩码。7.0.0-LTS 验证实例仅完成视图与源码核对。

## **LOCAL_TEMPORARY_TABLE_ENABLED**

**参数描述**

控制实例是否允许创建本地临时表。创建 `TEMPORARY TABLE` 时，解析器检查此开关，并要求表名以 `#` 开头。本地临时表的定义和数据属于创建它的会话，相关临时资源随会话结束释放。该语法要求保留行至会话结束，`ON COMMIT DELETE ROWS` 不适用于本地临时表。

**类型与取值范围**

`OG_TYPE_BOOLEAN`。可选值为 `FALSE`、`TRUE`。

**默认值**

`FALSE`。

**生效方式**

可在线修改，`DV_PARAMETERS.EFFECTIVE` 为 `immediately`。通知函数更新实例开关，后续本地临时表创建及相关 PL 解析路径读取该值。开关的作用范围为实例，创建出的本地临时表按会话隔离。

**配置建议**

应用需要本地临时表时再启用。确认建表权限、会话中的临时表数量和临时空间开销。会话的临时表缓存和本地临时表字典容量受 `MAX_TEMP_TABLES` 约束，应结合会话数评估内存占用。

## **MAX_ALLOWED_PACKET**

**参数描述**

设置服务端协议包缓冲区可扩展到的最大容量。服务端 agent 初始化时用该值设置收发包上限，协议层在扩展缓冲区时检查大小。支持该字段的客户端协议版本可在登录响应中取得服务端上限。

**类型与取值范围**

`OG_TYPE_INTEGER`。取值为 `[96K, 64M]`，单位为字节，支持容量后缀。

**默认值**

`64M`。

**生效方式**

可修改，`DV_PARAMETERS.EFFECTIVE` 为 `reboot`。持久修改可使用 `SCOPE=PFILE`，并在维护窗口重启以使 agent 按新配置初始化。7.0.0 源码中，内存设置的通知函数也会更新实例属性，新初始化的 agent 和登录响应可能读取该属性。评估在线修改影响时，应结合设置方式、连接状态和客户端协议版本。

**配置建议**

结合应用的协议包大小、客户端限制和并发连接数评估。较小的上限可能使大请求或结果传输失败，较大的上限会提高活跃连接在收发大包时可能使用的缓冲区容量。临时设置后可读回 `VALUE` 和 `RUNTIME_VALUE` 核对设置接口，实际协议限制应使用独立连接验证。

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

**生效方式**

重启生效（7.0.0-LTS 实测 `EFFECTIVE=reboot`）。7.0.0-LTS 实测：`ALTER SYSTEM SET TEMP_BUFFER_SIZE = 1G` 返回 `Succeed.`，随后回退为 `2G`；实例启动加载的仍是 `2G`。

数据库启动时出现告警（原文来自7.0.0-LTS 实例运行日志 `ogracd.rlog`）：

```
The parameter temp pool num (8) is too large, reset to (1), each temp pool must not be smaller than (2147483648).
```

该告警说明的是配置文件中 `TEMP_POOL_NUM = 8` 因单个临时池不得小于 `2G` 而被重置为 `1`，**每次启动均会出现，并非设置 `1G` 所触发**。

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

**默认值**：`192M`（内核缺省值，部署配置可能覆盖）。

**取值范围**：整数，SQL 设置及实例启动时的有效范围为 `[136M,32T]`（单位：字节）。

**生效方式**：重启生效。

## **PMA_BUFFER_SIZE**

**参数描述**：设置 PMA 缓冲区大小。

**类型与取值范围**：`OG_TYPE_INTEGER`；取值范围 `[0,1T]`。

**默认值**：128M（7.0.0-LTS 实例 `DV_PARAMETERS.DEFAULT_VALUE`）。

**生效方式**：`MODIFIABLE=TRUE`、`EFFECTIVE=reboot`。7.0.0-LTS 实测：`ALTER SYSTEM SET` 后 `VALUE` 立即变、`RUNTIME_VALUE` 不变；`deploy stop` 后 `deploy start` 重启，重启后 `RUNTIME_VALUE` 才等于新 `VALUE`。使用 `SCOPE=MEMORY` 仅用于临时验证、不持久化；持久化请省略 scope（默认 `SCOPE=BOTH`）或使用 `SCOPE=PFILE`。

**配置建议**：视图 `RANGE` 为 `[0,1T]`。7.0.0-LTS 实测越界被拒，报错原文：

```
alter system set PMA_BUFFER_SIZE = 2T;  ->  OG-00601, [1:36]Sql syntax error: size value is bigger than maximum(1099511627776) required
```

1099511627776 字节 = 1T，与视图上限一致。修改需重启，请安排在维护窗口。

**试设与恢复示例**（下列设置值取自7.0.0-LTS 实测设置过的值）：

```sql
-- 试设（7.0.0-LTS 实测设置值 256M）
ALTER SYSTEM SET PMA_BUFFER_SIZE = 256M SCOPE=MEMORY;

-- 读回：VALUE 立即为新值，RUNTIME_VALUE 在重启前仍为旧值
SELECT NAME, VALUE, RUNTIME_VALUE FROM DV_PARAMETERS WHERE NAME='PMA_BUFFER_SIZE';

-- 恢复安装后原值（7.0.0-LTS 实例安装后原值为 128M，请与实际实例核对后再执行）
ALTER SYSTEM SET PMA_BUFFER_SIZE = 128M SCOPE=MEMORY;
-- 该参数为 reboot 生效：重启（deploy stop / deploy start）后 RUNTIME_VALUE 才恢复为新设置值
```

### 2. 检查点（Checkpoint）

#### `CHECKPOINT_IO_CAPACITY`

**作用**：控制每次 Checkpoint 触发时写入磁盘的脏页数量（以页为单位）。

**取值范围**：整数，[1, 4096]  
**默认值**：1024

**生效方式**

立即生效（7.0.0-LTS 实例 `DV_PARAMETERS` 实测 `EFFECTIVE=immediately`、`MODIFIABLE=TRUE`）。

7.0.0-LTS 实测 `ALTER SYSTEM SET CHECKPOINT_IO_CAPACITY = 5000 SCOPE=MEMORY;` 报错：

```
OG-00210, The value of parameter "CHECKPOINT_IO_CAPACITY" is too large, at most 4096
```

#### `_CHECKPOINT_TIMED_TASK_DELAY`

**作用**：设置两次定时 Checkpoint 任务之间的间隔时间（毫秒）。

- 定时 Checkpoint 由 `checkpoint_pages` 和 `checkpoint_period` 共同控制，本参数用于调节执行频率。

**取值范围**：整数，[0, 2³² − 1]（单位：毫秒）  
**默认值**：100

### 3. 事务类

#### `_UNDO_AUTO_SHRINK`

**作用**：控制是否启用 Undo Segment 的自动收缩功能。

**取值**：

- `true`：启用自动收缩
- `false`：禁用自动收缩

**默认值**：`true`

### 4. 进程类

#### `DBWR_PROCESSES`

**作用**：设置后台写脏页（DBWR）线程的数量。

- 增大该值可提升 I/O 并发能力，但会增加 CPU 和内存开销。
- **默认配置因安装包类型而异**：
  - 共享存储安装包：默认设为 **36**
  - 其他类型安装包：默认设为 **8**
- **特殊建议**：当 `FILE_OPTIONS = ASYNCH` 或 `SETALL`（即启用异步 I/O）时，建议将该参数设为 **1**，因为异步 I/O 本身已具备高并发能力，无需额外增加 DBWR 线程。

**取值范围**：整数，[1, 36]  
**默认值**：8  
**生效方式**：重启生效（EFFECT_REBOOT），修改后需按部署流程重启数据库实例。

### 5. 会话级参数

#### `_DOUBLEWRITE`

**作用**：控制是否启用双写（Double Write）机制，用于提升数据写入的可靠性，防止部分写（Partial Write）问题。

**取值**：

- `TRUE`：启用双写
- `FALSE`：关闭双写

**默认值**：`TRUE`

> **说明**：所有"仅支持在线调大"的参数，若需缩小，必须通过配置文件或 `SCOPE=PFILE` 修改，并**重启数据库实例**后生效。
