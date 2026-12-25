# 集群状态查询

以集群用户身份执行 `cms stat` 命令，查询集群中的资源状态、节点角色和 CMS 服务状态。

## 命令说明

```text
cms stat
cms stat -node [NODE_ID]
cms stat -res [RESOURCE_NAME]
cms stat -server [SERVER_ID]
```

方括号表示可选参数。省略参数时，命令返回对应查询范围内的所有记录。

| 参数 | 说明 |
| --- | --- |
| NODE_ID | 节点 ID。 |
| RESOURCE_NAME | 已注册的资源名称。执行 `cms res -list` 可查看资源名称，例如 `db` 和 `dss`。配置 VIP 或 SCAN VIP 后，资源列表中还可能包含 `vip0`、`scanvip0` 等。 |
| SERVER_ID | 运行 CMS 服务的节点 ID。 |

## 查询集群状态

执行以下命令查看各资源的状态。以下示例中，两个节点上的 DB 和 DSS 均已在线。

```bash
cms stat
```

```text
NODE_ID  NAME      STAT    PRE_STAT    TARGET_STAT   WORK_STAT   SESSION_ID   INSTANCE_ID   ROLE     HOME_NODE  RUN_NODE   LAST_CHECK              HB_TIME                 STAT_CHANGE
      0  db        ONLINE  OFFLINE     ONLINE                1            0             0   REFORMER -          -          2025-10-28 11:19:44.427 2025-10-28 11:19:44.427 2025-10-27 20:57:51.886
      1  db        ONLINE  OFFLINE     ONLINE                1            0             1            -          -          2025-10-28 11:19:46.179 2025-10-28 11:19:46.179 2025-10-27 20:58:33.151
      0  dss       ONLINE  OFFLINE     ONLINE                1            1             0   REFORMER -          -          2025-10-28 11:19:45.789 2025-10-28 11:19:45.789 2025-10-27 14:25:12.349
      1  dss       ONLINE  OFFLINE     ONLINE                1            1             1            -          -          2025-10-28 11:19:45.444 2025-10-28 11:19:45.444 2025-10-27 17:19:20.978
```

| 字段 | 说明 |
| --- | --- |
| NODE_ID | 节点 ID。 |
| NAME | 资源名称，例如 `db`、`dss` 或 `vip0`。 |
| STAT | 资源当前状态。`ONLINE` 表示在线，`OFFLINE` 表示离线，`UNKNOWN` 表示状态未知。 |
| PRE_STAT | 资源上一次的状态。 |
| TARGET_STAT | 资源的目标状态。 |
| WORK_STAT | 资源工作状态。<br />`0`（RC_JOINING）表示正在加入集群。<br />`1`（RC_JOINED）表示已加入集群。<br />`2`（RC_LEAVING）表示正在离开集群。<br />`3`（RC_LEFT）表示已离开集群。 |
| SESSION_ID | 资源在 CMS 中注册的会话 ID。资源离线时为 `-1`。 |
| INSTANCE_ID | 资源实例 ID。 |
| ROLE | 资源实例的角色。承担 Reformer 角色时显示 `REFORMER`，否则为空。 |
| HOME_NODE | 资源的归属节点 ID。未指定或不适用时显示 `-`。 |
| RUN_NODE | 资源实际运行的节点 ID。未确定或不适用时显示 `-`。 |
| LAST_CHECK | 上次检查资源状态的时间。 |
| HB_TIME | 上次收到心跳消息的时间。 |
| STAT_CHANGE | 资源状态上次发生变化的时间。 |

判断资源是否已完成启停时，应查看 `STAT`。例如，`TARGET_STAT` 为 `OFFLINE` 且 `STAT` 为 `ONLINE`，表示资源尚未离线。VIP 漂移后，`RUN_NODE` 可能与 `HOME_NODE` 不同。

如果多次查询发现 `LAST_CHECK` 持续更新而 `HB_TIME` 不变，请检查 CMS 服务、存储阵列及其通信状态。

## 查询节点角色

查询所有节点的角色。

```bash
cms stat -node
```

```text
NODE_ID   NODE_NAME                       ROLE
      0   node0                           server
      1   node1                           agent
```

查询节点 0 的角色。

```bash
cms stat -node 0
```

```text
NODE_ID   NODE_NAME                       ROLE
      0   node0                           server
```

| 字段 | 说明 |
| --- | --- |
| NODE_ID | 节点 ID。 |
| NODE_NAME | 节点名称。 |
| ROLE | 节点的 CMS 角色。`server` 表示该节点为 CMS 主节点，负责脑裂仲裁等工作。`agent` 表示该节点为非主节点。 |

## 查询资源状态

查询所有已注册资源的状态。

```bash
cms stat -res
```

```text
NODE_ID   RESOURCE_NAME                   STAT        PRE_STAT    TARGET_STAT   WORK_STAT   LAST_CHECK                 STAT_CHANGE
0         db                              ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:15.408    2026-12-14 11:25:15.438
1         db                              ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:14.895    2026-12-14 11:25:26.502
0         dss                             ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:14.879    2026-12-14 11:03:53.831
1         dss                             ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:15.218    2026-12-14 11:08:10.156
```

查询各节点上的 DB 状态。

```bash
cms stat -res db
```

```text
NODE_ID   RESOURCE_NAME                   STAT        PRE_STAT    TARGET_STAT   WORK_STAT   LAST_CHECK                 STAT_CHANGE
0         db                              ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:23.409    2026-12-14 11:25:15.438
1         db                              ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:24.900    2026-12-14 11:25:26.502
```

查询各节点上的 DSS 状态。

```bash
cms stat -res dss
```

```text
NODE_ID   RESOURCE_NAME                   STAT        PRE_STAT    TARGET_STAT   WORK_STAT   LAST_CHECK                 STAT_CHANGE
0         dss                             ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:21.843    2026-12-14 11:03:53.831
1         dss                             ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:22.077    2026-12-14 11:08:10.156
```

如果已注册 `vip0`，可执行 `cms stat -res vip0` 查询其状态。输出中的 `RESOURCE_NAME` 对应 `cms stat` 输出中的 `NAME`。其他字段的含义请参见[查询集群状态](#查询集群状态)。

## 查询 CMS 服务状态

查询所有节点的 CMS 服务状态。

```bash
cms stat -server
```

```text
NODE_ID  SRV_READY  SEND_QUE  RECV_QUE  TIME_GAP(ms)
0        TRUE       0         0         0
1        TRUE       0         0         1
```

查询节点 0 的 CMS 服务状态。

```bash
cms stat -server 0
```

```text
NODE_ID  SRV_READY   SEND_QUE  RECV_QUE  TIME_GAP(ms)
0        TRUE        0         0         0
```

| 字段 | 说明 |
| --- | --- |
| NODE_ID | 节点 ID。 |
| SRV_READY | CMS 服务是否就绪。`TRUE` 表示已就绪，`FALSE` 表示未就绪。 |
| SEND_QUE | CMS 发送队列中的消息数。 |
| RECV_QUE | CMS 接收队列中的消息数。 |
| TIME_GAP(ms) | 本节点 CMS 与其他节点 CMS 之间的最大时间偏差，单位为毫秒。 |
