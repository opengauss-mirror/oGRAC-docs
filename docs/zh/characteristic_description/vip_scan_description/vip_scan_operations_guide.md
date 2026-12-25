# oGRAC VIP / SCAN 操作说明

## 1. 文档说明

本文面向已按 [VIP / SCAN 搭建指南](./vip_scan_setup_guide.md) 启用 Node VIP / SCAN 的集群，说明日常管理、漂移行为、SCAN 转发与客户端连接。


## 2. 运行期配置

| 配置 | 路径 | 说明 |
| --- | --- | --- |
| Node VIP | `$CMS_HOME/cfg/vip.conf` | 节点 VIP 映射、网卡、掩码等 |
| SCAN | `$CMS_HOME/cfg/scan.conf` | SCAN VIP 映射、端口、选路模式等 |
| 库参数 | `$OGDB_DATA/cfg/ogracd.ini` | 含 `REMOTE_LISTENER`（实例向 SCAN 注册的地址列表）等 |

### 2.1 SCAN 常用项（`scan.conf`）

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `SCAN_CLB_MODE` | `LONG` | 选路模式：`LONG` / `SHORT` / `THROUGHPUT` / `RR` |
| `SCAN_EP_TTL_SEC` | `5` | 注册超时后剔除不可用节点 |

## 3. Node VIP 日常管理

推荐使用：

```shell
cms vip -status
cms vip -start <vipN>
cms vip -stop <vipN>
```

VIP 地址、网卡、掩码等配置见 `$CMS_HOME/cfg/vip.conf`。

也可用通用资源命令：`cms res -start/-stop vipN`。

说明：

- 每个 Node VIP 有归属节点（home）和当前运行节点。
- 正常时 VIP 在 home 上；故障后可运行在其他节点。
- 仅在 home 上启停时，才会同步本机数据库监听地址；漂移到非 home 时只迁移 IP，不改该节点库监听。

## 4. VIP 漂移

集群会自动检测 VIP 是否可用。持有节点故障、网卡异常、地址丢失或对端不可达等情况下，连续多次确认异常后，由 CMS 主节点将 VIP 迁到其他可用节点，并保证同一 VIP 只在一个节点上生效。

管理员手动停止资源后，不会自动再拉起。

### 4.1 回切

- Node VIP：home 宕机并恢复后，等待约 30 秒再迁回 home。
- 若 home 一直在线，只是手工把 VIP 启到其他节点，不会自动迁回。

## 5. SCAN：从 SCAN VIP 到 Node VIP

```text
客户端 --1.连接 SCAN--> SCAN 服务
数据库实例 --定期注册--> SCAN 服务
SCAN 服务 --2.返回重定向地址--> 客户端
客户端 --3.再连 Node VIP--> 数据库（业务）
```

要点：

1. 实例按 `REMOTE_LISTENER` 向 SCAN 注册。
2. 客户端连接 SCAN 入口并开启重定向后，获取目标 Node VIP。
3. 由客户端再连接 Node VIP 完成建连；业务流量不经 CMS 转发。

选路由 `SCAN_CLB_MODE` 决定（默认按会话数分散；也可按响应时间、吞吐或轮询）。

## 6. 客户端通过 SCAN 名称连接

服务端启用 SCAN 后，客户端仍须显式打开重定向开关；默认关闭时与改造前直连行为一致。也可直接连 Node VIP / 节点 IP，无需打开开关。

共性流程（开启后）：解析 SCAN 名称 → 探测 SCAN Listener（`GET ogdb`）→ 跟随 `REDIRECT` 连接 Node VIP → 完成建连。

### 6.1 JDBC

| 参数 | 默认 | 含义 |
| --- | --- | --- |
| `enableScanRedirect` | `false` | 总开关：开启后才走 SCAN 解析与重定向。取值对齐 ODBC：`true/on/1/yes`、`false/off/0/no`；未知值回退默认 |
| `scanRedirectTimeoutMs` | `2000` | SCAN 探测超时（毫秒），须为 `(0, 600000]` 的整数，非法值建连失败 |

```text
jdbc:oGRAC://ograc-scan.example.com:1611?enableScanRedirect=true
jdbc:oGRAC://ograc-scan.example.com:1611?enableScanRedirect=on&scanRedirectTimeoutMs=3000
```

### 6.2 ODBC

在 DSN 或连接串中配置（名称与 ogconn 对齐）：

| 参数 | 默认 | 含义 |
| --- | --- | --- |
| `enableScanRedirect` | off | 总开关 |
| `scanLoadBalance` | on（总开关打开后） | 多个 SCAN 地址时打乱探测顺序 |
| `scanFailover` | on | 某个 SCAN 地址失败时尝试下一个 |
| `scanRetryCount` | `0`（上限 16） | 整表额外遍历次数 |

连接串示例：

```text
Driver={...};Server=ograc-scan.example.com;Port=1611;enableScanRedirect=on;scanLoadBalance=on;scanFailover=on
```

也可写入 `odbc.ini` 对应 DSN 段。

### 6.3 ogsql（ogconn）

ogsql 走 ogconn，在连接 URL 查询参数中携带上述开关（也可用连接属性 `OGCONN_ATTR_SCAN_*`）：

| URL 参数 | 连接属性 | 默认 | 含义 |
| --- | --- | --- | --- |
| `enableScanRedirect` | `OGCONN_ATTR_SCAN_ENABLE_REDIRECT` | off | 总开关 |
| `scanLoadBalance` | `OGCONN_ATTR_SCAN_LOAD_BALANCE` | on（总开关打开后） | SCAN 地址探测顺序随机化 |
| `scanFailover` | `OGCONN_ATTR_SCAN_FAILOVER` | on | 失败切换下一地址 |
| `scanRetryCount` | `OGCONN_ATTR_SCAN_RETRY_COUNT` | `0` | 整表额外遍历次数 |

```shell
ogsql user/password@ograc-scan.example.com:1611?enableScanRedirect=on
```

## 7. 常用命令

```shell
cms vip -status
cms scan -status
cms res -list

cms vip -start vip0
cms vip -stop vip0
cms scan -start scanvip0
cms scan -stop scanvip0

cms vip -check
cms scan -dns
```
