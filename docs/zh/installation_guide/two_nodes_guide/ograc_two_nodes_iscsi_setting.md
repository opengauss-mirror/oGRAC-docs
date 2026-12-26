# 配置共享存储

两个节点需访问同一组共享盘。以下以 iSCSI 为例说明 LUN 映射操作。若已通过其他方式完成映射，请从“核验共享盘并配置软链接”开始执行。

## 1. 配置 iSCSI 共享存储

### 准备 iSCSI 客户端

在两个节点上分别以 root 用户执行与操作系统对应的安装命令，然后查看各节点的 iSCSI 启动器 IQN。

#### openEuler

```bash
# 安装iSCSI客户端工具
yum install -y iscsi-initiator-utils

# 启动iscsid核心服务
systemctl start iscsid

# 启动iscsi登录管理服务
systemctl start iscsi
```

#### Ubuntu 24.04

```bash
apt-get update
apt-get install -y open-iscsi
systemctl enable --now iscsid
```

#### 查看本机 iSCSI 启动器 IQN

记录两个节点各自的启动器 IQN，配置存储映射时使用。

```bash
cat /etc/iscsi/initiatorname.iscsi
```

**输出示例**：

```text
InitiatorName=iqn.2012-01.com.openeuler:存储IP
```

### 配置存储映射

以下以 Device Manager 为例。使用浏览器登录存储设备的管理界面，执行以下操作。

1. 打开“服务 → 主机组 → 启动器 → iSCSI”，分别核对两个节点的 IQN。若列表中没有对应的启动器，请按 IQN 添加。
2. 为两个节点分别创建主机并绑定各自的启动器，将两台主机加入同一主机组。
3. 选择“服务 → LUN 组 → 创建”，按[集群安装准备](./preparation.md)中的共享盘规划创建数据盘、Redo 盘、归档盘和 CM 仲裁盘。
4. 将同一组 LUN 映射至这两个节点所在的主机组，记录各盘的用途和 WWN。

### 登录存储目标并核验 LUN

请在两个节点上分别以 root 用户执行以下命令。将 `[storage_ip]` 替换为存储目标的 IP 地址。

```bash
iscsiadm -m discovery -t sendtargets -p [storage_ip]
```

将 `[target_iqn]` 替换为上一步发现的目标 IQN，不能使用本机启动器的 IQN。按存储侧要求完成认证配置后，登录目标并检查设备。

```bash
iscsiadm -m node -T [target_iqn] -p [storage_ip] -l
iscsiadm -m session --rescan
lsblk -d -o NAME,SIZE,TYPE,WWN,MODEL
```

同一块共享盘在两个节点上的 WWN 应一致，并与存储侧记录一致。若有设备缺失或标识不符，请先检查主机映射和会话状态。

在已安装 `rescan-scsi-bus.sh` 和 `lsscsi` 的 openEuler 主机上，如需重新扫描 SCSI 总线并查看设备标识和容量，可执行以下命令。

```bash
rescan-scsi-bus.sh
lsscsi -is
```

扫描后，请再次核对设备 WWN。

## 2. 核验共享盘并配置软链接

确认存储映射已完成。以下操作需在两个节点上分别以 root 用户执行。

> [!WARNING]警告
>
> 安装程序会初始化配置中指定的共享盘。禁止将系统盘或存有业务数据的磁盘配置为共享盘。安装前必须核对设备 WWN，并备份需要保留的数据。

### 识别共享盘

在两个节点上分别核对设备的 WWN（World Wide Name）。同一块 LUN 在两个节点上的 WWN 应相同，设备名称可能不同。例如，同一块 LUN 在节点 0 上可能为 `/dev/sda`，在节点 1 上可能为 `/dev/sdb`。

设备名称可能在重启或设备变更后发生变化。请使用 `/dev/disk/by-id/` 下的持久标识识别设备。同一设备可能同时对应 `wwn-*` 和 `scsi-*` 链接。若设备没有 WWN，请联系存储管理员确认可用的持久标识。

使用下列命令查看 WWN 链接及设备信息，并根据容量、WWN 和存储侧映射确认每块 LUN 的用途：

```bash
ls -l /dev/disk/by-id/
lsblk -d -o NAME,SIZE,TYPE,WWN,MODEL
```

### 创建软链接

请根据操作系统选择以下一种方式，在两个节点上分别配置共享盘别名。

**openEuler（使用 udev 规则）**

为避免设备重新发现或系统重启后软链接和权限丢失，请在两个节点上分别创建 `/etc/udev/rules.d/99-ograc-disks.rules`。将各 WWN 占位符（含尖括号）替换为对应设备的实际 WWN，即 `/dev/disk/by-id/` 下 `wwn-0x...` 链接名去掉 `wwn-` 前缀后的值。若已手动创建同名软链接，请先核对其指向，确认无误后移除旧链接，由 udev 统一管理。

```text
# dss-disk1 数据盘
SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", ENV{ID_WWN_WITH_EXTENSION}=="<数据盘WWN>", SYMLINK+="dss-disk1", OWNER="ograc", GROUP="ograc", MODE="0660"

# dss-disk2 Redo 盘
SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", ENV{ID_WWN_WITH_EXTENSION}=="<Redo盘WWN>", SYMLINK+="dss-disk2", OWNER="ograc", GROUP="ograc", MODE="0660"

# dss-disk3 归档盘
SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", ENV{ID_WWN_WITH_EXTENSION}=="<归档盘WWN>", SYMLINK+="dss-disk3", OWNER="ograc", GROUP="ograc", MODE="0660"

# gcc-disk CM 仲裁盘
SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", ENV{ID_WWN_WITH_EXTENSION}=="<仲裁盘WWN>", SYMLINK+="gcc-disk", OWNER="ograc", GROUP="ograc", MODE="0660"
```

示例中的运行用户和用户组均为 `ograc`。若使用其他用户或用户组，请相应修改 `OWNER` 和 `GROUP`。执行以下命令加载并触发 udev 规则。

```bash
udevadm control --reload-rules
udevadm trigger --subsystem-match=block
```

若尚未创建运行用户，此时仅创建共享盘别名。预安装成功后，需重新加载并触发规则，使属主、属组和 `0660` 权限生效，具体步骤参见[安装两节点集群](./ograc_two_node_installation.md)。

运行用户创建后，系统重启或重新发现设备时，udev 会根据 WWN 自动重建共享盘别名并设置权限。

**Ubuntu 24.04 LTS（手动创建软链接）**

若软链接已存在，请核对其指向的设备。仅当目标设备与规划不符时才需调整软链接。

确认四块 LUN 的用途后，在两个节点上分别执行以下命令创建软链接。请根据 `ls -l /dev/disk/by-id/` 的输出，将每条命令中的 `/dev/disk/by-id/wwn-0x...` 替换为对应 LUN 的完整 WWN 路径。

```bash
ln -s /dev/disk/by-id/wwn-0x... /dev/dss-disk1 # 数据盘
ln -s /dev/disk/by-id/wwn-0x... /dev/dss-disk2 # Redo 盘
ln -s /dev/disk/by-id/wwn-0x... /dev/dss-disk3 # 归档盘
ln -s /dev/disk/by-id/wwn-0x... /dev/gcc-disk # CM 仲裁盘
```

### 软链接与 DSS 卷的对应关系

共享盘容量建议见[集群安装准备](./preparation.md#共享盘规划)。

| 软链接 | 用途 | DSS 卷 |
| --- | --- | --- |
| `/dev/gcc-disk` | CM 仲裁盘 | 不适用 |
| `/dev/dss-disk1` | 数据盘 | `vg1` |
| `/dev/dss-disk2` | Redo 盘 | `vg2` |
| `/dev/dss-disk3` | 归档盘 | `vg3` |

> **说明**：`gcc` 为 CM 组件内部名称，与编译器无关。

### 核验设备和权限

创建软链接后，在两个节点上分别核对各链接指向的设备及其 WWN，确认设备用途与上表一致。

```bash
readlink -f /dev/dss-disk1
readlink -f /dev/dss-disk2
readlink -f /dev/dss-disk3
readlink -f /dev/gcc-disk
lsblk -d -o NAME,SIZE,TYPE,WWN,MODEL
```

两个节点上对应 LUN 的 WWN 必须一致，且各软链接均应指向预期设备。安装程序会初始化这四块共享盘，安装前请确认盘中没有需要保留的数据。

按部署环境的设备权限策略，确保数据库和集群组件的运行用户对指定共享盘有读写权限。

在两个节点上分别执行以下命令，核对软链接所指向的块设备及其属主、属组和权限。若使用其他设备路径，请将命令中的路径替换为实际路径。

```bash
ls -lL /dev/dss-disk1 /dev/dss-disk2 /dev/dss-disk3 /dev/gcc-disk
```

四个软链接必须分别指向不同的块设备。请核对块设备本身的权限，不能仅查看软链接的权限。

- 若运行用户已存在，预安装前请确认该用户对四块共享盘均具有读写权限。
- 若由预安装脚本创建运行用户，请提前配置设备权限规则。使用 udev 规则时，请按 WWN 标识设备，并在预安装成功后核验属主、属组和权限。
- 若预安装因权限不足而失败，请核对运行用户、用户组和设备权限，修正后重新执行预安装。

设备重新发现或系统重启后，手动设置的权限可能被重置。请重新核验设备及其权限。

完成设备和权限核验后，参见[安装两节点集群](./ograc_two_node_installation.md)。
