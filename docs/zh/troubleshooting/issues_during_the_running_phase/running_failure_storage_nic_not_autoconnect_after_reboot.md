# 节点重启后存储网卡未自动连接导致 iSCSI 会话和共享 LUN 不恢复

## 一、问题现象

  oGRAC 多节点环境中，单节点正常重启后可能出现：

  1. 存储网卡物理状态为 UP，但未自动配置存储 IP；
  2. 到 iSCSI target ping 不通，100% 丢包；
  3. `iscsiadm -m session` 无活动会话；
  4. `lsblk` 看不到共享 LUN；
  5. CMS 报 `initialize gcc disk lock failed`，对应节点 DSS/DB 无法启动，状态为 OFFLINE。

## 二、定位方法

  1. 列出网卡和 NetworkManager 连接，获取候选网卡名和连接名：

  ```bash
  ip -br link
  ip -br addr
  nmcli dev status
  nmcli con show
  ```

  2. 检查存储网卡是否开机自动连接、是否配置存储 IP：

  ```bash
  grep -H -E 'ONBOOT|IPADDR|PREFIX|DEVICE|BOOTPROTO' /etc/sysconfig/network-scripts/ifcfg-<存储网卡>
  nmcli -f connection.autoconnect,ipv4.addresses con show "<存储连接名>"
  ```

  若 `ONBOOT=no` 或 `connection.autoconnect: no`，且存储网卡无存储 IP，说明节点重启后存储网卡不会自动连接。

  3. 重启后检查存储链路：

  ```bash
  ip -br addr show <存储网卡>
  ping -c 3 <iSCSI target IP>
  iscsiadm -m session
  lsblk -o NAME,SIZE,TYPE,MODEL,WWN
  ```

  4. 使用 oGRAC 运行用户检查 CMS/DSS/DB 状态：

  ```bash
  cms stat -res dss
  cms stat -res db
  ```

  故障时可见：`iscsiadm -m session` 无活动会话，ping iSCSI target 100% 丢包，CMS 日志报 `initialize gcc disk lock failed`。

## 三、问题根因

  存储网卡配置为 `ONBOOT=no`，NetworkManager 连接为 `connection.autoconnect: no`，节点重启后存储网卡未自动连接并配置存储 IP。

  ```text
  存储网卡无 IP
  → iSCSI target 不可达
  → iSCSI 无活动会话
  → 共享 LUN 不可见
  → CMS 初始化共享盘锁失败
  → DSS/DB 无法启动
  ```

## 四、解决方法

  **1. 临时修复**

  确认存储网卡未自动配置存储 IP 时，按顺序执行：

  ```bash
  ip addr add <存储IP>/<前缀长度> dev <存储网卡>
  ping -c 3 <iSCSI target IP>
  iscsiadm -m node --login
  iscsiadm -m session
  rescan-scsi-bus.sh
  lsblk -o NAME,SIZE,TYPE,MODEL,WWN
  ```

  确认共享 LUN、WWN、软链和权限可见后，等待 CMS 自动拉起 DSS/DB，不要直接重启数据库进程。`ip addr add` 为临时配置，重启后失效；临时修复仅用于当前故障节点现场恢复，恢复后仍需对所有节点执行永久修复。

  **2. 永久修复**

  将存储网卡改为开机自动连接并配置静态存储 IP：

  ```bash
  nmcli connection modify "<存储连接名>" \
    connection.autoconnect yes \
    ipv4.method manual \
    ipv4.addresses <存储IP>/<前缀长度>
  ```

  验证：

  ```bash
  nmcli -f connection.autoconnect,ipv4.addresses con show "<存储连接名>"
  grep -E 'ONBOOT|IPADDR|PREFIX|BOOTPROTO' /etc/sysconfig/network-scripts/ifcfg-<存储网卡>
  ```

  期望 `connection.autoconnect: yes`、`ONBOOT=yes`。

  oGRAC 集群内所有配置独立存储网和 iSCSI 共享 LUN 的节点，均需确认存储网卡 `ONBOOT=yes` 或 `connection.autoconnect=yes`，并使用各自的静态存储 IP；每个节点应分别确认实际存储网卡名、连接名和存储 IP，不能只配置故障节点。

