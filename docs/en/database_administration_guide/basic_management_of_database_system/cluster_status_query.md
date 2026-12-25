# Cluster Status Query

<!-- md-trans-meta sourceCommit=unknown translatedAt=2026-08-14T11:00:00.907Z pushedAt=2026-08-19T03:49:57.781Z -->

Run `cms stat` as the cluster user to check resource status, node roles, and CMS service status.

## Command Description

```text
cms stat
cms stat -node [NODE_ID]
cms stat -res [RESOURCE_NAME]
cms stat -server [SERVER_ID]
```

Brackets indicate optional arguments. Omit the argument to display all entries for the selected query.

| Parameter | Description |
| --- | --- |
| NODE_ID | Node ID. |
| RESOURCE_NAME | Name of a registered resource. Run `cms res -list` to list resources such as `db` and `dss`. If VIPs or SCAN VIPs are configured, the list may also include `vip0` or `scanvip0`. |
| SERVER_ID | ID of the node running the CMS service. |

## Check Cluster Status

Run the following command to view the status of each resource. In this example, DB and DSS are online on both nodes.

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

| Field | Description |
| --- | --- |
| NODE_ID | Node ID. |
| NAME | Resource name, such as `db`, `dss`, or `vip0`. |
| STAT | Current resource state (`ONLINE`, `OFFLINE`, or `UNKNOWN`). |
| PRE_STAT | Previous resource state. |
| TARGET_STAT | Target resource state. |
| WORK_STAT | Resource membership status.<br />`0` (RC_JOINING) indicates that the resource is joining the cluster.<br />`1` (RC_JOINED) indicates that it has joined.<br />`2` (RC_LEAVING) indicates that it is leaving.<br />`3` (RC_LEFT) indicates that it has left. |
| SESSION_ID | Session ID assigned by CMS when the resource registers. The value is `-1` when the resource is offline. |
| INSTANCE_ID | Resource instance ID. |
| ROLE | Role of the resource instance. The field displays `REFORMER` for the reformer and is blank otherwise. |
| HOME_NODE | ID of the home node. A dash (`-`) indicates that the value is unspecified or inapplicable. |
| RUN_NODE | ID of the node running the resource. A dash (`-`) indicates that the value is unknown or inapplicable. |
| LAST_CHECK | Time of the last resource status check. |
| HB_TIME | Time of the last heartbeat received. |
| STAT_CHANGE | Time of the last resource state change. |

Check `STAT` to determine the current state. For example, a resource with a `TARGET_STAT` of `OFFLINE` and a `STAT` of `ONLINE` is still online. After VIP failover, `RUN_NODE` may differ from `HOME_NODE`.

If `LAST_CHECK` advances across queries while `HB_TIME` remains unchanged, check the CMS service, the storage array, and communication with the array.

## Check Node Roles

List the roles of all nodes.

```bash
cms stat -node
```

```text
NODE_ID   NODE_NAME                       ROLE
      0   node0                           server
      1   node1                           agent
```

Check the role of node 0.

```bash
cms stat -node 0
```

```text
NODE_ID   NODE_NAME                       ROLE
      0   node0                           server
```

| Field | Description |
| --- | --- |
| NODE_ID | Node ID. |
| NODE_NAME | Node name. |
| ROLE | CMS role. The `server` node is the CMS master and handles split-brain arbitration. Other nodes have the `agent` role. |

## Check Resource Status

Check all registered resources.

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

Check DB on each node.

```bash
cms stat -res db
```

```text
NODE_ID   RESOURCE_NAME                   STAT        PRE_STAT    TARGET_STAT   WORK_STAT   LAST_CHECK                 STAT_CHANGE
0         db                              ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:23.409    2026-12-14 11:25:15.438
1         db                              ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:24.900    2026-12-14 11:25:26.502
```

Check DSS on each node.

```bash
cms stat -res dss
```

```text
NODE_ID   RESOURCE_NAME                   STAT        PRE_STAT    TARGET_STAT   WORK_STAT   LAST_CHECK                 STAT_CHANGE
0         dss                             ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:21.843    2026-12-14 11:03:53.831
1         dss                             ONLINE      OFFLINE     ONLINE        1           2026-12-14 15:10:22.077    2026-12-14 11:08:10.156
```

If `vip0` is registered, run `cms stat -res vip0` to check its status. The `RESOURCE_NAME` field corresponds to `NAME` in the output of `cms stat`. For the other fields, see [Check Cluster Status](#check-cluster-status).

## Check CMS Service Status

Check CMS on all nodes.

```bash
cms stat -server
```

```text
NODE_ID  SRV_READY  SEND_QUE  RECV_QUE  TIME_GAP(ms)
0        TRUE       0         0         0
1        TRUE       0         0         1
```

Check CMS on node 0.

```bash
cms stat -server 0
```

```text
NODE_ID  SRV_READY   SEND_QUE  RECV_QUE  TIME_GAP(ms)
0        TRUE        0         0         0
```

| Field | Description |
| --- | --- |
| NODE_ID | Node ID. |
| SRV_READY | Whether CMS is ready (`TRUE`) or not ready (`FALSE`). |
| SEND_QUE | Number of messages in the CMS send queue. |
| RECV_QUE | Number of messages in the CMS receive queue. |
| TIME_GAP(ms) | Maximum time difference between CMS on this node and CMS on the other nodes, in milliseconds. |
