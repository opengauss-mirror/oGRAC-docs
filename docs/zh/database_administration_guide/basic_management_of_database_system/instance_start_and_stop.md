# 实例启停

使用 `cms` 命令可以启停本节点的 CMS 服务，以及集群中所有节点或指定节点上的资源。数据库实例（DB）通过分布式共享存储服务（DSS）访问数据文件和归档文件。启动时应先启动 DSS，再启动 DB。停止时应先停止 DB，再停止 DSS。

以集群用户身份执行 `cms` 命令。例如，以 root 用户登录后，可执行以下命令切换到集群用户 `ograc`。

```bash
su -s /bin/bash - ograc
```

## 命令说明

```text
cms server -start
cms server -stop
cms res -start RESOURCE_NAME [TIMEOUT]
cms res -start RESOURCE_NAME -node NODE_ID
cms res -stop RESOURCE_NAME [-node NODE_ID]
```

方括号表示可选参数。启停 DB 或 DSS 时，省略 `-node` 表示对集群中所有节点上的该资源执行操作。指定 `-node` 时，仅对指定节点上的该资源执行操作。

| 参数 | 说明 |
| --- | --- |
| RESOURCE_NAME | 已注册的资源名称。执行 `cms res -list` 可查看资源名称，例如 `db` 和 `dss`。配置 VIP 或 SCAN VIP 后，资源列表中还可能包含 `vip0`、`scanvip0` 等。 |
| NODE_ID | 节点 ID。可执行 `cms stat -node` 查询。 |
| TIMEOUT | 启动命令的等待超时时间，单位为毫秒，默认为 `600000`（600 秒）。指定 `-node` 时使用默认值，不能另行指定 `TIMEOUT`。该参数不修改 `cms res -list` 中的资源属性 `START_TIMEOUT(ms)`。 |

## 启动 CMS 服务

在目标节点执行以下命令检查 CMS 进程。

```bash
ps -ef | grep '[c]ms server'
```

如果 CMS 已运行，无需重复启动。重复启动时，系统提示 `cms startup failed:Another cms server is running.`。

如果 CMS 未运行，可执行 `cms server -start &` 在后台启动。省略 `&` 时，CMS 在前台运行。以下为前台启动示例。请在另一终端执行后续命令。示例中的安装路径、GCC 设备和版本信息因部署环境而异。

```bash
cms server -start
```

```text
NODE_ID     = 0
CMS_HOME    = /opt/ograc/cms
GCC_HOME    = /dev/gcc-disk
VERSION     = oGRAC Release 8.0.0-RC1 29699f3d build 2026-12-16 10:06:24
cms startup...
```

执行 `cms stat -server`，确认目标节点的 `SRV_READY` 为 `TRUE` 后，再启动资源。字段说明请参见[集群状态查询](./cluster_status_query.md)。

## 启动资源

以下示例分别介绍如何启动所有节点或指定节点上的 DSS 和 DB。若配置了 VIP 或 SCAN VIP，请在启动 DB 前按[检查和恢复网络资源](#检查和恢复网络资源)中的步骤确认相关资源已就绪。

### 启动所有节点上的资源

启动 DSS。

```bash
cms res -start dss
```

```text
start resource succeed.
```

执行 `cms stat -res dss`，确认所有目标节点的 DSS 已在线（`STAT` 为 `ONLINE`）且已加入集群（`WORK_STAT` 为 `1`）后，启动 DB。

```bash
cms res -start db
```

```text
start resource succeed.
```

### 启动指定节点上的资源

以节点 0 为例，启动 DSS。

```bash
cms res -start dss -node 0
```

```text
start resource succeed.
```

执行 `cms stat -res dss`，确认节点 0 的 DSS 已在线（`STAT` 为 `ONLINE`）且已加入集群（`WORK_STAT` 为 `1`）后，启动 DB。

```bash
cms res -start db -node 0
```

```text
start resource succeed.
```

### 指定启动等待时间

例如，启动所有节点上的 DB，并指定本次启动操作的等待超时时间。

```bash
cms res -start db 120000
```

```text
start resource succeed.
```

`120000` 表示等待超时时间为 120 秒。若资源在超时前启动成功，命令随即返回。

命令超时后，资源可能仍在启动。若 `STAT` 为 `OFFLINE` 且 `TARGET_STAT` 为 `ONLINE`，请稍后再次执行 `cms stat -res db` 查看启动结果。

### 重复启动时的返回信息

以下以 DB 和 DSS 为例，说明重复执行启动命令时可能返回的信息。

| 操作 | 返回信息 |
| --- | --- |
| 指定节点上的 DB 或 DSS 正在加入集群 | `resource is being started.` |
| 指定节点上的 DB 或 DSS 已在线且已加入集群 | `resource has been started already.` |
| 未指定节点，所有节点上的资源均已在线且命令执行成功 | `start resource succeed.` |

## 停止资源

直接停止 DSS 可能导致同一节点上的 DB 离线。计划停机时，请先停止 DB，确认 DB 离线后再停止 DSS。

根据操作范围选择以下一组命令。

### 停止所有节点上的资源

停止 DB。

```bash
cms res -stop db
```

```text
stop resource succeed.
```

执行 `cms stat -res db`，确认所有目标节点的 DB 已离线（`STAT` 为 `OFFLINE`）后，停止 DSS。

```bash
cms res -stop dss
```

```text
stop resource succeed.
```

### 停止指定节点上的资源

以节点 0 为例，停止 DB。

```bash
cms res -stop db -node 0
```

```text
stop resource succeed.
```

执行 `cms stat -res db`，确认节点 0 的 DB 已离线（`STAT` 为 `OFFLINE`）后，停止 DSS。

```bash
cms res -stop dss -node 0
```

```text
stop resource succeed.
```

### 确认停止结果

停止命令返回成功后，资源的目标状态（`TARGET_STAT`）可能已变为 `OFFLINE`，而当前状态（`STAT`）仍为 `ONLINE`。执行 `cms stat`，确认目标资源的 `STAT` 已变为 `OFFLINE`。

## 停止 CMS 服务

仅执行 `cms server -stop` 仍会被守护进程自动拉起。若只需停止 CMS，可先删除 `$CMS_HOME/cfg/cms_enable`，再执行 `cms server -stop`。维护结束后请重新创建该文件以恢复自动拉起。

```bash
cms server -stop
```

```text
stop cms server succeed.
```

## 维护后检查和恢复资源

停止 DSS 或重启 CMS 后，即使 CMS 服务已就绪，仍需检查各资源的状态。以下以节点 0 为例，请将命令中的节点 ID 替换为目标节点的 ID。

1. 执行 `cms stat -server`，确认目标节点的 `SRV_READY` 为 `TRUE`。
2. 执行 `cms stat`，检查资源的当前状态和目标状态。已在线的资源无需重复启动。对于目标状态为 `ONLINE`、当前状态为 `OFFLINE` 的资源，先确认是否仍在启动。
3. 如果需要恢复 DSS，执行 `cms res -start dss -node 0`。执行 `cms stat -res dss`，确认节点 0 上 DSS 的 `STAT` 为 `ONLINE` 且 `WORK_STAT` 为 `1`。
4. 如果配置了 VIP 或 SCAN VIP，按照[检查和恢复网络资源](#检查和恢复网络资源)中的步骤检查并恢复网络资源。
5. 如果需要恢复 DB，确认 DSS 和已配置的网络资源均已就绪后，执行 `cms res -start db -node 0`。执行 `cms stat -res db`，确认节点 0 上 DB 的 `STAT` 为 `ONLINE` 且 `WORK_STAT` 为 `1`。

### 检查和恢复网络资源

执行 `cms stat`，查看 VIP 和 SCAN VIP 的 `STAT` 和 `RUN_NODE`。如果资源已在其他节点上线，无需在归属节点重复启动。

以下以 `vip0` 和 `scanvip0` 为例。请根据 `cms res -list` 的查询结果替换资源名称，仅对需要恢复且仍处于离线状态的资源执行启动命令。

1. 启动节点 VIP，执行 `cms vip -status vip0` 确认其已在线。

   ```bash
   cms vip -start vip0
   cms vip -status vip0
   ```

2. 如果配置了 SCAN VIP，在节点 VIP 上线后启动 SCAN VIP，并检查 SCAN VIP 和监听服务的状态。

   ```bash
   cms scan -start scanvip0
   cms scan -status scanvip0
   cms scan -listener -status
   ```
