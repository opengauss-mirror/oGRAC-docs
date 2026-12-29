# 鲲鹏超节点 SCN 可靠性

## 可获得性

本特性随 oGRAC 8.0.0-RC1 版本提供。运行前需具备可用的鲲鹏超节点环境。

## 相关参数

相关参数如下，修改后需重启生效：

| 开关组合 | SCN 槽位置 | 说明 |
| --- | --- | --- |
| `_ENABLE_GBP=TRUE` | GBP 远程 SGA | 开启 GBP 后，SCN 始终落在 GBP 共享区 |
| `_ENABLE_GBP=FALSE` 且 `_ENABLE_SCN_UBSMEM=TRUE` | 独立 SCN UB 区 | 仅启用 SCN 内存语义，热页仍走原有集群缓冲路径 |
| 两者均为 `FALSE` | 不使用 UB | 保持原有本地 SCN + MES 广播 |

`_ENABLE_GBP` 与 `_ENABLE_SCN_UBSMEM` 默认均为 `FALSE`。两者同时为 `TRUE` 时，`_ENABLE_SCN_UBSMEM` 不改变布局，SCN 仍在 GBP 远程 SGA 中。

本特性仅在启用 SCN 内存语义时生效。

## 特性简介

UB 内存或链路故障时，继续访问共享内存可能触发 SIGBUS。默认处理会导致进程退出、节点不可用。本特性从可靠性侧加固该场景：在 SCN 槽访问窗口内捕获 UB 类 SIGBUS，并结合 SysSentry / CMS 故障告警提前停用 UB SCN，使实例回退到本地 SCN + MES 广播，同时保证 SCN 不回退。

## 客户价值

- SCN 槽访问窗口内发生 UB 类 SIGBUS 时，实例可降级并继续对外服务。
- 节点下电、panic 或内核重启可被提前感知，缩短继续访问失效 UB 页的窗口。

## 特性描述

### SCN 内存语义同步

启用 SCN UB 后，每个节点维护本节点 SCN 槽，并映射集群内其他节点的对应槽：

- 读取 SCN 时访问本节点槽。
- 更新 SCN 时先更新本节点槽，再将更大的 SCN 抬升到已映射的对端槽。
- SCN 只升不降。
- UB 路径可用期间，MES 广播将当前 SCN 置为 0，接收端不再用该字段更新 SCN；`min_scn`、LSN 等其他广播保持原有行为。

UB 路径不可用，或实例已降级时，重新通过 MES 广播当前 SCN。

### 持久化

后台线程定期将当前 SCN 写入共享存储文件 `+vg1/scn`。

### SIGBUS 反应式降级

SIGBUS 窗口捕获在 aarch64 构建上启用。当访问 SCN UB 槽失败并触发可恢复的 UB 类 SIGBUS 时：

1. 仅在 SCN 槽访问窗口内截获该信号，不在信号上下文继续读取故障页。
2. 本节点标记降级，停止继续访问 UB SCN。
3. 按 seed 抬升本地 SCN，保证水位不回退。
4. 通过 MES 通知对端同步降级。对端收到通知后同样停止使用 UB SCN，且不再二次转发。

当前可恢复的 UB 类 SIGBUS 包括 `SI_KERNEL` 和 `BUS_OBJERR`。其他 SIGBUS 交给原有信号处理逻辑。

进程内降级是单向的。重新启用 UB SCN 需要重启已降级的数据库实例，建议集群内相关实例一并重启。

### SysSentry 预判停用

在已配置 CMS SysSentry 的环境中，下列告警会通知数据库停用 UB SCN：

| 事件 ID | 含义 |
| --- | --- |
| 1007 | Panic |
| 1009 | 带内内核重启 |

收到 1007 或 1009 时，CMS 先通知本机数据库停用 UB SCN，再继续集群仲裁。

数据库走与 SIGBUS 相同的降级入口。若实例尚未启用 SCN UB，或已经降级，则忽略该通知。

SysSentry 路径用于尽量在踩到失效 UB 页之前离开 UB SCN。两条路径谁先到达，谁先完成降级。可在 ogracd 日志中区分触发来源：

```text
[SHMEM-SCN] SIGBUS/UB fault captured at ub_read
[SHMEM-SCN] SIGBUS/UB fault captured at cms_xalarm_stop_ub
[SHMEM-SCN] cms stop-ub ignored (already degraded)
```

### 降级后的运行方式

- 实例改回本地 SCN + MES 广播。
- SCN 水位不低于降级 seed。
- 已建立的 UB 映射保留到实例退出或完整清理，避免仍在运行的会话访问已解除映射的地址。
- 重启实例并重新完成 SCN UB 初始化后，才再次启用 UB 路径。

ogracd 日志中，SCN UB 相关信息以 `[SHMEM-SCN]` 为前缀。可用于确认初始化方式、降级原因和对端通知。

## 特性增强

无。

## 特性约束

- 依赖多节点集群和可用的 UB/UBS 共享内存环境。仅修改开关不会自动安装或启动 UB/UBS。
- SIGBUS 窗口捕获依赖 aarch64 架构。
- 窗口捕获仅覆盖 SCN 槽访问路径。其他 UB 访问场景的 SIGBUS 仍按原有逻辑处理。
- `_ENABLE_GBP`、`_ENABLE_SCN_UBSMEM` 为重启参数。
- 建议集群各节点开关策略保持一致。
- 降级后当前进程不再重新启用 UB SCN，需重启实例。
- SysSentry 预判停用还依赖操作系统侧 SysSentry / xalarmd，以及 CMS 中合法的 `XALARM_NODE_MAP`。未配置时，仍可由 SIGBUS 路径触发降级。
- 对端已经失联时，MES 降级通知允许失败；本节点仍会完成本地降级。
- SIGBUS 窗口捕获依赖操作系统内核模块 `ub_esb_sigbus_redirect.ko`。该模块将 UB 故障产生的 `SIGKILL` 重定向为 `SIGBUS`。数据库据此识别可恢复的 UB 类故障。模块未加载时，UB 链路断开故障可能无法进入窗口捕获和降级流程。

## 依赖关系

- 多节点 CMS 集群与共享存储。
- 鲲鹏超节点 UB/UBS 共享内存，以及 UBS SDK。默认库路径为 `/usr/local/ubs_mem/lib/libubsm_sdk.so`，也可通过环境变量 `OGRAC_UB_SDK_LIB` 指定。
- 开启 GBP 路径时，还需满足 GBP 对 `GBP_UBS_CLUSTER_HOSTS` 等参数的要求。
- 使用预判停用时，依赖 [CMS SysSentry 故障检测](../resource_pooling/cms_syssentry_fault_detection.md)。
- 加载内核模块 `ub_esb_sigbus_redirect.ko`。

启用前，使用 `root` 或 `ubse` 用户检查当前节点是否支持 UB Memory：

```shell
ubsectl display cluster
ubsectl display memory -t borrow_detail
```

## 相关文档

- [基于内存语义的全局缓冲池（GBP）](../global_buffer_pool/memory_semantic_gbp.md)
- [基于内存语义的GBP参考](../../database_reference/gbp_reference/gbp_parameters.md)
- [CMS SysSentry 故障检测](../resource_pooling/cms_syssentry_fault_detection.md)
