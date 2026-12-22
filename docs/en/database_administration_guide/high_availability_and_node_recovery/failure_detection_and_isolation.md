# Fault Detection, Arbitration, and Isolation

This document describes how oGRAC detects node failures, how it decides which side keeps providing services during a network partition (split-brain), and how it isolates a failed node.

## Fault Detection

| Detection Method | Mechanism | Judgment and Handling |
| --- | --- | --- |
| Node network heartbeat | CMS nodes send heartbeats to each other every second. Receiving any message from the peer resets the loss counter. | When the number of consecutive lost heartbeats exceeds `_CMS_NODE_FAULT_THRESHOLD` (deployed value: 6), the peer is considered lost, and split-brain arbitration is triggered after about 7 seconds. |
| Local disk detection | CMS reads the detection file on the GCC disk every second and writes the disk heartbeat. | If detection does not succeed within `_DETECT_DISK_TIMEOUT` (deployed value: 100 seconds), a read times out, or read/write permission is lost, CMS first stops the resources on the local node and prevents itself from being restarted, and then exits. This prevents the node from continuing to serve when the storage is unavailable. |
| db resource heartbeat | In each heartbeat period, ogracd reports a heartbeat to CMS through the local UDS. | If no heartbeat is received within the resource `HB_TIMEOUT` (10 seconds), CMS considers the db resource offline, performs IO fence on the local node first, and then sets the resource to `OFFLINE`. |
| Script-detected resources such as dss | CMS periodically runs the `-check` operation of the resource script. | If the check fails, the resource is considered offline. |
| SysSentry events (optional) | Subscribes to operating system panic and reboot events. | Detects a node failure within sub-second time and directly triggers eviction. |

> [!NOTE]
>
> The disk heartbeat is only used to determine whether the peer CMS is online and whether the whole cluster is restarting. It is not used directly to evict nodes. Eviction is decided only by split-brain arbitration triggered by network heartbeats (or by SysSentry events).

## Split-Brain Arbitration and Node Isolation

When `_SPLIT_BRAIN=TRUE` (the deployment default), a lost node is handled as follows.

### Arbitration Process

1. Trigger: when any node finds that the peer heartbeat loss exceeds the threshold, it starts a new voting round. Other nodes detect this through the vote trigger area on the GCC disk within 1 second and join the round.
2. Freeze: the voting state of this round is set to frozen. The voting window is 4 seconds.
3. Vote: every 500 ms within the window, each node writes its connectivity view of the other nodes (`GOOD`/`BAD`) into its own vote slot on the GCC disk. **Votes are transferred through shared storage and do not depend on the network between nodes.**
4. Tally: the CMS server reads the votes of all nodes and counts only valid votes within the window. Two nodes are considered connected only when each considers the other `GOOD`. The largest fully connected subset in the connectivity relationship is taken as the surviving set.
5. Tie-breaking: when the surviving set is not unique (for example, in a two-node cluster each node can only see itself), the following are compared in order:
   1. The set with more nodes.
   2. The set with more nodes whose db resource is `ONLINE`.
   3. The set with more nodes whose `WORK_STAT` is `RC_JOINED` (already joined the cluster).
   4. If still equal, the set with the smaller node ID (node 0 in a two-node cluster).
6. Execution: the CMS server performs IO fence on the nodes that are not in the surviving set, sets their resources to `OFFLINE` and broadcasts the change, and releases the DSS master lock held by them. The vote is then complete. After ogracd on the surviving nodes receives the resource state change, it initiates a reform.
7. Eviction: on a node that is not in the surviving set, CMS first stops the resources on the node, deletes the `cms_enable` flag to prevent the daemon from restarting it, and then exits. If the node is currently the CMS server, it releases the master lock before exiting.

> [!NOTE]
>
> The surviving side is determined by the preceding rules and is unrelated to whether a node is currently the CMS server or an agent. When a two-node cluster is split completely symmetrically, the rules ultimately favor the side with the smaller node ID. If the db on one side is already offline or has not joined the cluster, the other side is preferred.

### IO Fence

IO fence ensures that an evicted node cannot write to the shared disks even if it is still running.

- Implementation: based on SCSI-3 Persistent Reservation. Each node registers a key of `node ID + 1` on the DSS volumes. The CMS server preempts the peer key by running `dsscmd kickh -i <node ID>`. After the peer registration is removed, writes from that node to the shared LUNs fail with reservation conflicts.
- Scope: covers the data disks, redo disks, and archive disks managed by DSS. The GCC disk is protected by CMS self-exit and the disk lease lock.
- Retry: for each node to be kicked, up to 3 attempts are made (200 ms apart). If all 3 attempts fail, the CMS performing the kick also exits, to avoid continuing to run when isolation cannot be guaranteed.
- Note: oGRAC does not restart a failed node through IPMI/BMC. Isolation is achieved through IO fence plus self-exit of CMS and ogracd.

### Behavior on the Evicted Node

1. After CMS exits, the UDS connection between the local ogracd and CMS is broken. If ogracd fails to reconnect 6 consecutive times (1 second apart), it exits by itself (the log contains `ABORT INFO: cms cli conn retry failed`).
2. The write permission of this node on the shared volumes has been revoked by IO fence.
3. Because the `cms_enable` flag has been deleted, the daemon does not start CMS again, and the node stays offline until the O&M personnel handle it and run `cms_reg.sh enable`. For details, see [Node Failure Impact and Recovery](./node_failure_impact_and_recovery.md).

> [!WARNING]
>
> When `_SPLIT_BRAIN=FALSE`, neither voting nor IO fence is performed. The CMS server only marks the resources of the lost node as offline, so both sides may write to the shared disks at the same time. Keep this parameter `TRUE` in production.

## Network Partition Scenario

Take a two-node cluster as an example: node A is the faulty node (its NIC is down and it cannot communicate with B), and node B is the peer. Service access, CMS heartbeat, and ogracd interconnect share one NIC, while the storage network uses a separate NIC. Therefore, both A and B can still access the shared storage.

### Determining the Surviving Side

| Item | Description |
| --- | --- |
| Depends on shared storage arbitration | Yes. Vote data, the master lock, and the DSS master lock are all in shared storage. During a network partition, the two nodes still exchange votes through shared storage. |
| Which side keeps serving | Determined by the arbitration rules (see the tie-breaking above), regardless of the original CMS roles of A and B. |
| The other side | CMS and ogracd exit, and the write permission on the shared disks is revoked by IO fence. |

### Timeline

The following table shows a typical timeline. The magnitudes are estimated from default deployment parameters, and the actual values depend on shared storage response, load, and reform scale.

| Phase | What Happens | Approximate Duration |
| --- | --- | --- |
| 1. Loss detection | A and B lose each other's heartbeats, the counter exceeds the threshold, and both start voting. | About 7 seconds |
| 2. Vote arbitration | Votes are written within the 4-second window, and the CMS server tallies them to obtain the surviving set. | About 4 to 5 seconds |
| 3. Master switchover (only when the original CMS server is on the evicted side) | The CMS server on the evicted side exits and releases the master lock. The surviving side obtains the lock after the lease (10 seconds) expires or the lock is released, and then completes IO fence and state refresh. | 0 to 10 seconds |
| 4. Isolation and resource offline | The peer is fenced, its db and dss resources are set to `OFFLINE` and the change is broadcast, and the DSS master lock is released. | Seconds |
| 5. DSS recovery | If the original DSS master is on the evicted side, the surviving side obtains the DSS master lock (5-second lease, or forcibly cleared by CMS), replays the metadata redo, and resumes read and write. | About 5 seconds |
| 6. DB reform | ogracd on the surviving side receives the `OFFLINE` notification of the peer and initiates a reform: remaster, redo replay of the failed node, and rollback of uncommitted transactions. | Depends on the redo volume of the failed node |
| 7. Service recovery | After the reform is complete, the surviving node resumes full read and write. | - |

### Differences Between CMS Roles

| Scenario | Process | Impact on the Surviving Side |
| --- | --- | --- |
| A is the CMS server, B is the CMS agent, B wins | A is not in the surviving set. A releases the master lock and then exits. B obtains the master lock, performs IO fence on A, and refreshes the state. | One more master switchover, so the service interruption window is relatively longer. |
| A is the CMS server, B is the CMS agent, A wins | A, as the CMS server, directly performs IO fence on B. B exits. | B is evicted and A keeps serving. If services enter through B, the services connected to B fail. |
| B is the CMS server beforehand, A is the CMS agent | B has held the master lock all along and directly completes vote tallying, IO fence, and resource offline. | No master switchover, so the interruption window is relatively shorter. |

### Are Short-Term Service Failures Expected

Yes. During a network partition, services on the surviving side go through the following windows:

1. Loss detection and arbitration (about ten-plus seconds): cluster membership is not yet determined, and accesses involving cache pages and locks of the peer wait.
2. DSS recovery and reform: during remaster, page and lock accesses are blocked and services are basically unavailable. During the subsequent redo replay, pages that need recovery keep waiting, while other accesses are gradually released.
3. If CMS on the surviving side exits by itself within the window, for example because it missed a voting round or disk lock operations failed consecutively, the daemon restarts it. During this period, the connection between the local ogracd and CMS and the state of the db/dss resources also fluctuate briefly, which appears as a CMS restart and DSS/DB state changes.
4. If the client query timeout is short, the blocking above may appear as query failures.

Client connections on the evicted side are disconnected directly. The oGRAC driver does not provide transparent connection failover or transaction replay. Applications must reconnect and retry. For details, see "Application Handling" in [Node Failure Impact and Recovery](./node_failure_impact_and_recovery.md).

### Confirming Through Logs and Status

When the following logs or symptoms appear, interpret them as follows:

| Log/Symptom | Meaning |
| --- | --- |
| `OG-00332, Failed to establish uds connection to <data directory>/uds_emerg.server` | A local client (such as `ogsql / as sysdba`) cannot connect to the local UDS channel of the local ogracd, which means the local ogracd has exited or has not started. This is common when the node is evicted or when ogracd is stopped or restarting by CMS, and does not indicate an exception on the surviving side. |
| `Based on the vote, the node is removed from the cluster` | The node was removed from the cluster in this voting round. |
| `self abort, notified by CMS kick-out` | ogracd exits by itself after receiving the kick-out notification from CMS. |
| `ABORT INFO: cms cli conn retry failed` | ogracd exits after its connection retries to the local CMS fail. |
| `start resource failed`, `send message to server failed` | The local CMS is not running or is restarting, so resource operation commands cannot be delivered. |

During troubleshooting, run the following commands on both nodes:

```bash
cms stat -node
cms stat -res db
cms stat -res dss
```

Then compare the time order of the preceding keywords in the CMS, DSS, and ogracd logs to reconstruct the process: "heartbeat loss -> vote -> IO fence -> CMS exit -> ogracd exit -> reform on the surviving side".

### After the Network Recovers

After the network of the evicted node recovers, the node does not rejoin the cluster automatically. Follow the steps in [Node Failure Impact and Recovery](./node_failure_impact_and_recovery.md) to enable the CMS daemon and start the resources. The node triggers a reform by joining, and after it rejoins, services regain full multi-node capability.

## Related Documents

- [High Availability Architecture](./ha_architecture.md)
- [Deployment Recommendations](./deployment_recommendations.md)
