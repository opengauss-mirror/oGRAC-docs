# Deployment Recommendations

This document provides network and storage deployment recommendations for an oGRAC resource-pooling cluster, so that fault detection, arbitration, and node recovery work as expected.

## Network Planning

An oGRAC cluster involves three types of traffic:

| Network | Traffic | Requirement |
| --- | --- | --- |
| Service network | Client access (VIP, SCAN VIP, database listener) | Faces applications. |
| CMS management/heartbeat network | CMS node heartbeats and arbitration messages, DSS node interconnect, and ogracd node interconnect (reform, cache consistency) | Low latency and stable. An exception on this network directly triggers arbitration and node eviction. |
| Storage network | Access to shared LUNs (iSCSI, NoF, FC) | Independent of the preceding two networks. For details, see [NoF Connectivity Configuration Guide Based on Kunpeng Servers](../performance_tuning_guide/nof_configure_guide.md). |

Network configuration constraints in the current version:

- The deployment parameters contain only one `cms_ip`. The CMS heartbeat, DSS interconnect, and ogracd interconnect all use this IP address. There are no separate parameters for them.
- The node VIP and SCAN VIP must be in the same subnet as `cms_ip`. Placing the service VIP and `cms_ip` in different network segments is not supported.
- When the service network and heartbeat network are not separated, set `cms_ip` to the host IP addresses of the two nodes. For details, see [Two-Node Installation](../../installation_guide/two_nodes_guide/ograc_two_node_installation.md).

## Is Separation Required

| Network | Separation Required | Description |
| --- | --- | --- |
| Storage network vs. service/heartbeat network | Yes | Network partition arbitration depends on shared storage. If a heartbeat NIC failure also makes storage unreachable, neither node can complete voting, and after the CMS disk detection times out, both nodes exit, making the whole cluster unavailable. |
| Service network vs. heartbeat network | Recommended, not mandatory | When they share one NIC, a failure of that NIC interrupts both the heartbeat and service access, which inevitably triggers a node eviction, and all services on the failed node fail. Burst service traffic on the shared network may also cause heartbeat loss and trigger arbitration by mistake. |

## Recommended Practices

1. Use dedicated NICs and dedicated switches for the storage network, and configure multipathing to avoid single points of failure.
2. Use a dedicated low-latency NIC for the heartbeat (`cms_ip`) network, and preferably use NIC bonding and dual switches for redundancy. Use other NICs for service access, with IP addresses in the same subnet as the VIPs. Because of the preceding constraints, evaluate the configuration carefully when the service and heartbeat networks need to be separated.
3. Keep the MTU and time synchronization (NTP/chrony) of all NICs on both nodes consistent. The time difference between nodes can be observed through `TIME_GAP` of `cms stat -server`, and it affects the analysis of failure timelines across multi-node logs.
4. Confirm that both nodes access the same LUN as the GCC disk, and that the WWNs of the DSS volumes are the same on both nodes.
5. Connect to the operating system SysSentry/xalarmd, so that panic and reboot failures are detected within sub-second time and the service interruption time is shortened. This is done by configuring the `XALARM_NODE_MAP` parameter of CMS.
6. Use a VIP or SCAN VIP for service access, and implement reconnection and transaction retry on the application side.
7. Keep `_SPLIT_BRAIN=TRUE`.

## Limitations of a Two-Node Cluster

- There is no third-party arbitration node (majority). When a two-node cluster is split completely symmetrically, the arbitration rules ultimately favor the side with the smaller node ID, which is not necessarily the side with more services or a better network.
- When only one node remains, there is no redundancy, and one additional failure makes the cluster unavailable. Recover the failed node as soon as possible.
- The surviving node must complete IO fence before it can continue. If IO fence fails consecutively, the CMS performing the fence also exits. In this case, troubleshoot according to [Node Failure Impact and Recovery](./node_failure_impact_and_recovery.md).

## Related Documents

- [High Availability Architecture](./ha_architecture.md)
- [Fault Detection, Arbitration, and Isolation](./failure_detection_and_isolation.md)
- [Installation Failure Caused by Abnormal CM Voting Disk](../../troubleshooting/issues_during_the_installation_phase/installation_failure_due_to_cm_voting_disk_abnormal.md)
- [Installation Failure Caused by Time Out of Sync Between Nodes](../../troubleshooting/issues_during_the_installation_phase/installation_failure_due_to_node_time_is_out_of_sync.md)
