# Instance Start and Stop

<!-- md-trans-meta sourceCommit=unknown translatedAt=2026-08-14T11:00:03.674Z pushedAt=2026-08-20T03:49:48.995Z -->

Use `cms` to start or stop the local CMS service and to manage resources on all nodes or a specified node. A database instance (DB) accesses data and archive files through the Distributed Storage Service (DSS). Start DSS before DB and stop DB before DSS.

Run `cms` commands as the cluster user. For example, log in as root and switch to the cluster user `ograc`.

```bash
su -s /bin/bash - ograc
```

## Command Description

```text
cms server -start
cms server -stop
cms res -start RESOURCE_NAME [TIMEOUT]
cms res -start RESOURCE_NAME -node NODE_ID
cms res -stop RESOURCE_NAME [-node NODE_ID]
```

Brackets indicate optional arguments. When starting or stopping DB or DSS, omit `-node` to apply the operation to all nodes. Specify `-node` to apply it only to the selected node.

| Parameter | Description |
| --- | --- |
| RESOURCE_NAME | Name of a registered resource. Run `cms res -list` to list resources such as `db` and `dss`. If VIPs or SCAN VIPs are configured, the list may also include `vip0` or `scanvip0`. |
| NODE_ID | Node ID. Run `cms stat -node` to list node IDs. |
| TIMEOUT | Time to wait for startup, in milliseconds. The default is `600000` (600 seconds). With `-node`, only the default applies. This argument does not change the resource attribute `START_TIMEOUT(ms)` shown by `cms res -list`. |

## Start the CMS Service

Check whether the CMS process is running on the target node.

```bash
ps -ef | grep '[c]ms server'
```

If CMS is running, skip this step. A second start attempt returns `cms startup failed:Another cms server is running.`.

If CMS is stopped, run `cms server -start &` to start it in the background. Omit `&` to run it in the foreground. The following example starts CMS in the foreground. Run subsequent commands in a separate terminal. Installation paths, GCC devices, and version details vary by deployment.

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

Run `cms stat -server` and verify that `SRV_READY` is `TRUE` on the target node before starting resources. For field descriptions, see [Cluster Status Query](./cluster_status_query.md).

## Start Resources

Choose the procedure for all nodes or a single node. If VIPs or SCAN VIPs are configured, follow [Check and Restore Network Resources](#check-and-restore-network-resources) before starting DB.

### Start Resources on All Nodes

Start DSS on all nodes.

```bash
cms res -start dss
```

```text
start resource succeed.
```

Run `cms stat -res dss`. Once all target nodes show `STAT` of `ONLINE` and `WORK_STAT` of `1` for DSS, start DB.

```bash
cms res -start db
```

```text
start resource succeed.
```

### Start Resources on a Single Node

Start DSS on node 0.

```bash
cms res -start dss -node 0
```

```text
start resource succeed.
```

Run `cms stat -res dss`. Once node 0 shows `STAT` of `ONLINE` and `WORK_STAT` of `1` for DSS, start DB.

```bash
cms res -start db -node 0
```

```text
start resource succeed.
```

### Specify a Startup Timeout

The following example sets a timeout for starting DB on all nodes.

```bash
cms res -start db 120000
```

```text
start resource succeed.
```

The value `120000` sets the timeout to 120 seconds. If startup succeeds before the timeout expires, the command returns immediately.

Startup may continue after the command times out. If `STAT` is `OFFLINE` and `TARGET_STAT` is `ONLINE`, run `cms stat -res db` again later to check the result.

### Responses to Repeated Start Requests

The following examples show possible responses to repeated requests to start DB or DSS.

| Request | Response |
| --- | --- |
| DB or DSS is joining the cluster on the specified node | `resource is being started.` |
| DB or DSS is online and has joined the cluster on the specified node | `resource has been started already.` |
| The request succeeds with all resources already online and no node specified | `start resource succeed.` |

## Stop Resources

Stopping DSS can take DB offline on the same node. For a planned shutdown, stop DB and verify that it is offline before stopping DSS.

Choose the procedure for the required scope.

### Stop Resources on All Nodes

Stop DB on all nodes.

```bash
cms res -stop db
```

```text
stop resource succeed.
```

Run `cms stat -res db`. Once all target nodes show `OFFLINE` for DB, stop DSS.

```bash
cms res -stop dss
```

```text
stop resource succeed.
```

### Stop Resources on a Single Node

Stop DB on node 0.

```bash
cms res -stop db -node 0
```

```text
stop resource succeed.
```

Run `cms stat -res db`. Once node 0 shows `OFFLINE` for DB, stop DSS.

```bash
cms res -stop dss -node 0
```

```text
stop resource succeed.
```

### Verify the Shutdown

After a successful stop request, `STAT` may briefly remain `ONLINE` while `TARGET_STAT` is `OFFLINE`. Run `cms stat` to verify that `STAT` changes to `OFFLINE` for the affected resources.

## Stop the CMS Service

If you run only `cms server -stop`, the daemon restarts CMS automatically. To keep CMS stopped during maintenance, delete `$CMS_HOME/cfg/cms_enable` before running `cms server -stop`. Recreate the file after maintenance to restore automatic restart.

```bash
cms server -stop
```

```text
stop cms server succeed.
```

## Check and Restore Resources After Maintenance

After stopping DSS or restarting CMS, check each resource even if CMS is ready to accept requests. The following steps use node 0 as an example. Replace `0` in the commands with the target node ID.

1. Run `cms stat -server` and verify that `SRV_READY` is `TRUE` on the target node.
2. Run `cms stat` to check current and target states. Skip resources that are already online. If `TARGET_STAT` is `ONLINE` and `STAT` is `OFFLINE`, first check whether startup is still in progress.
3. If DSS needs to be restored, run `cms res -start dss -node 0`. Run `cms stat -res dss` and verify that DSS on node 0 shows `ONLINE` for `STAT` and `1` for `WORK_STAT`.
4. If VIPs or SCAN VIPs are configured, follow [Check and Restore Network Resources](#check-and-restore-network-resources).
5. If DB needs to be restored, run `cms res -start db -node 0` once DSS and all configured network resources are ready. Run `cms stat -res db` and verify that DB on node 0 shows `ONLINE` for `STAT` and `1` for `WORK_STAT`.

### Check and Restore Network Resources

Run `cms stat` and check `STAT` and `RUN_NODE` for VIPs and SCAN VIPs. If a resource is online on another node, do not start it again on its home node.

Replace `vip0` and `scanvip0` in the examples with the names from `cms res -list`. Run start commands only for resources that are still offline and need to be restored.

1. Start the node VIP and verify that it is online.

   ```bash
   cms vip -start vip0
   cms vip -status vip0
   ```

2. If a SCAN VIP is configured, start it after the node VIP is online. Check the status of the SCAN VIP and the SCAN listener.

   ```bash
   cms scan -start scanvip0
   cms scan -status scanvip0
   cms scan -listener -status
   ```
