# 部署建议

本文给出oGRAC资源池化集群在网络与存储方面的部署建议，以保证故障检测、仲裁和节点恢复按预期工作。

## 网络划分

oGRAC集群涉及三类流量：

| 网络 | 承载流量 | 要求 |
| --- | --- | --- |
| 业务网络 | 客户端访问（VIP、SCAN VIP、数据库监听） | 面向应用。 |
| CMS管理/心跳网络 | CMS节点心跳与仲裁消息、DSS节点互联、ogracd节点互联（reform、缓存一致性） | 低时延、稳定。该网络异常会直接触发仲裁和节点淘汰。 |
| 存储网络 | 访问共享LUN（iSCSI、NoF、FC） | 独立于上述两类网络，参见[基于鲲鹏服务器的NoF连通性配置指导](../performance_tuning_guide/nof_configure_guide.md)。 |

当前版本的网络配置约束：

- 部署参数中只有一个`cms_ip`，CMS心跳、DSS互联和ogracd互联均使用该IP；没有分别配置的独立参数。
- 节点VIP和SCAN VIP必须与`cms_ip`处于同一子网，不支持业务VIP与`cms_ip`分处不同网段。
- 业务网络与心跳网络未分离时，`cms_ip`填写两节点主机IP即可，参见[两节点部署](../../installation_guide/two_nodes_guide/ograc_two_node_installation.md)。

## 是否必须分离

| 网络 | 是否必须分离 | 说明 |
| --- | --- | --- |
| 存储网络与业务/心跳网络 | 必须 | 网络分区仲裁依赖共享存储。如果心跳网卡故障同时导致存储不可达，两个节点都无法完成投票，CMS磁盘探测超时后各自退出，整个集群不可用。 |
| 业务网络与心跳网络 | 建议，非强制 | 共用一块网卡时，该网卡故障会同时造成心跳中断和业务不可达，必然触发一次节点淘汰，故障节点业务全部失败。共用网络上的业务流量突发还可能造成心跳丢失，误触发仲裁。 |

## 推荐方式

1. 存储网络使用独立网卡和独立交换机，并配置多路径，避免单点。
2. 心跳（`cms_ip`）网络使用独立的低时延网卡，建议通过网卡绑定（bond）和双交换机做冗余；业务访问使用另外的网卡，且其IP与VIP在同一子网（受上述约束，需要业务与心跳分离时，请评估后配置）。
3. 两节点所有网卡的MTU、时间同步（NTP/chrony）保持一致。节点间时间偏差可通过`cms stat -server`的`TIME_GAP`观察，且会影响多节点日志的故障时序分析。
4. 确认两节点访问的GCC盘是同一块LUN，DSS卷在两节点WWN一致。
5. 接入操作系统SysSentry/xalarmd，使panic、reboot类故障在亚秒级被感知，缩短业务中断时间，参见[CMS SysSentry 故障检测](../../characteristic_description/resource_pooling/cms_syssentry_fault_detection.md)。
6. 对业务访问使用VIP或SCAN VIP，参见[VIP/SCAN概述](../../characteristic_description/vip_scan_description/vip_scan_overview.md)，并在应用侧实现断线重连和事务重试。
7. 保持`_SPLIT_BRAIN=TRUE`。

## 双节点集群的局限

- 没有第三方仲裁节点（多数派）。两节点完全对称分裂时，仲裁规则最终偏向节点号较小的一侧，该一侧并不一定是业务量更大或网络更好的一侧。
- 仅剩一个节点时没有冗余，一次额外的故障将导致集群不可用，需要尽快恢复故障节点。
- 存活节点需要完成IO fence才能继续，若IO fence连续失败，执行方CMS也会退出，此时需要按[节点故障影响与恢复](./node_failure_impact_and_recovery.md)排查。

## 相关文档

- [高可用架构](./ha_architecture.md)
- [故障检测、仲裁与隔离](./failure_detection_and_isolation.md)
- [安装失败：CM投票盘异常](../../troubleshooting/issues_during_the_installation_phase/installation_failure_due_to_cm_voting_disk_abnormal.md)
- [安装失败：节点时间不同步](../../troubleshooting/issues_during_the_installation_phase/installation_failure_due_to_node_time_is_out_of_sync.md)
