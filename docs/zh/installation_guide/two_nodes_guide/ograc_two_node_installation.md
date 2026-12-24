# oGRAC 两节点部署指南

## 1. 文档简介

本文档用于指导开发者在 **两台物理机或虚拟机** 上完成 oGRAC 的 **两节点集群安装与部署**。

---

## 2. 安装前须知

### 2.1 硬件要求

oGRAC 两节点部署至少需要两台服务器，推荐硬件规格如下：

* 主机数量：2 台 ARM 架构物理机或 DCS 虚拟机
* 单台主机最低推荐配置：
  * 内存：16 GB
  * CPU：8 核
  * 磁盘可用空间：不少于 100 GB
* 共享盘要求：
  * 需要至少 4 块裸 LUN 盘（且不能为分区 LUN），所在存储节点需与两台主机处于同一组网，并可直接访问。

> [!NOTE]说明
>
> 资源不足可能导致安装阶段失败，尤其是在共享存储和 CM 组件初始化时。

---

### 2.2 操作系统要求

* 支持的操作系统版本：

  * openEuler 20.03 LTS (aarch64)
  * openEuler 22.03 LTS (aarch64)
  * openEuler 24.03 LTS (aarch64)

> **建议**：建议使用上述版本安装包。其余系统环境可自行编译安装包，但官方未进行完整兼容性验证。

Ubuntu 24.04 LTS x86 的源码编译及非 RPM 两节点部署，请参考 [oGRAC Ubuntu 24.04 两节点安装指南](./ubuntu_two_node_installation.md)。

---

## 3. 安装准备

以下步骤需要在两台节点上分别执行，且需使用 `root` 用户，除非特别说明。

### 3.1 系统初始化
> **提示**：如下操作建议仅在测试或非生产环境中执行；如需在生产环境执行，请先咨询运维管理人员确认安全策略，勿直接关闭防火墙。

为避免 SELinux 和防火墙影响节点通信及数据库进程启动，需要对其进行处理。

```shell
setenforce 0
sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
systemctl stop firewalld
systemctl disable firewalld
```

### 3.2 安装系统依赖

oGRAC 安装依赖 Git、Python、时间同步和网络工具，请在两节点上执行：

```shell
yum install -y wget git ntpdate chrony python3 python3-devel iputils iproute patchelf lz4 --skip-broken
```

要求 lz4 版本在 1.8.3 以上。

注意：当前 `openEuler 20.03` 官方源中没有 `patchelf` 安装包，如使用 `openEuler 20.03` 系统需手动安装 `patchelf`：

```shell
yum install -y gcc make automake autoconf libtool
# 拉取 patchelf，推荐 0.18.0
git clone https://github.com/NixOS/patchelf.git
cd patchelf
./bootstrap.sh
# 根据个人使用情况，可以利用 --prefix 指定安装路径
./configure --prefix=/usr/local
make -j$(nproc)
make install
# 输出应该类似：patchelf 0.18.0
patchelf --version
```
---

## 4. 获取并准备安装包

### 4.1 创建安装目录

建议新建单独的安装目录（本文档以 `/data` 目录为例），请勿在 `/home` 或系统目录下下载或安装软件包，以避免权限问题。

```shell
mkdir -p /data/ograc
cd /data/ograc
```
---

### 4.2 下载安装包
通过如下命令，可查看节点对应的操作系统版本，以获取对应架构的安装包：

```shell
cat /etc/os-release
```

在节点 0 和节点 1 的当前目录下，根据操作系统版本和 CPU 架构下载对应的 7.0.0 官方安装包：
```shell
# openEuler 20.03 / aarch64
wget https://opengauss.obs.cn-south-1.myhuaweicloud.com/7.0.0/openEuler20.03/arm/openGauss-oGRAC-7.0.0-openEuler20.03-aarch64.tgz
# openEuler 22.03 / aarch64
wget https://opengauss.obs.cn-south-1.myhuaweicloud.com/7.0.0/openEuler22.03/arm/openGauss-oGRAC-7.0.0-openEuler22.03-aarch64.tgz
# openEuler 24.03 / aarch64
wget https://opengauss.obs.cn-south-1.myhuaweicloud.com/7.0.0/openEuler24.03/arm/openGauss-oGRAC-7.0.0-openEuler24.03-aarch64.tgz
# openEuler 24.03 / x86_64
wget https://opengauss.obs.cn-south-1.myhuaweicloud.com/7.0.0/openEuler24.03/x86/openGauss-oGRAC-7.0.0-openEuler24.03-x86_64.tgz
```
---

## 5. 两节点共享存储准备

### 5.1 LUN 规划说明

oGRAC 两节点集群需要使用共享存储，请提前在存储侧准备 **4 个 LUN** 并完成主机组映射，使得两个节点均能访问到这四块盘。

以下容量为规划示例，可根据业务需要调整：

* 1 × 4T：数据盘
* 1 × 2T：Redo 盘
* 1 × 2T：归档盘
* 1 × 5G：CM 仲裁盘

LUN 容量可根据实际业务需要进行适当调整。对于性能敏感环境，应保证数据盘和 Redo 盘容量充足，以避免无法满足日志和业务数据需求。常规大小关系建议满足 `数据盘 > Redo 盘`；归档盘容量根据业务需求规划，CM 仲裁盘按集群要求配置。

以下查询、创建软链接和核验步骤需要在两台节点上分别执行。建议使用 `/dev/disk/by-id/` 下的 WWN 标识识别 LUN，避免把系统分配的 `/dev/sdX` 名称当作固定盘符。

WWN（World Wide Name）是用于识别存储设备或 LUN 的标识。Linux 通常会在 `/dev/disk/by-id/wwn-*` 下创建指向当前块设备（例如 `/dev/sdb`）的符号链接；`scsi-*` 是该目录下按 SCSI 设备标识生成的另一类链接名。同一 LUN 可能同时有 `wwn-*` 和 `scsi-*` 两个链接，它们指向同一设备。`/dev/sdX` 名称由系统发现设备的顺序分配，可能在重启或设备变化后改变。例如，同一块 LUN 可能在节点 0 上对应 `/dev/sda`，在节点 1 上对应 `/dev/sdb`；应通过 WWN 确认它们是同一块盘。两台节点上同一块共享 LUN 的 WWN 应相同。如果设备没有 WWN 标识，请先向存储管理员确认可用的持久设备标识，不要仅凭 `/dev/sdX` 名称判断。

使用下列命令查看 WWN 链接及设备信息，并根据容量、WWN 和存储侧映射确认每块 LUN 的用途：

```shell
ls -l /dev/disk/by-id/
lsblk -d -o NAME,SIZE,TYPE,WWN,MODEL
```

四块盘用途说明如下表所示：

| 软链接       | 用途     | DSS 卷   | 建议大小 |
| --------- | ------ | ------- | ---- |
| gcc-disk  | CM 仲裁盘 | 不纳入 LUN 管理组件管理 | 5G   |
| dss-disk1 | 数据盘    | vg1     | 4T   |
| dss-disk2 | Redo 盘 | vg2     | 2T   |
| dss-disk3 | 归档盘    | vg3     | 2T   |

> [!NOTE]说明
>
> `gcc` 为 CM 组件内部名称，与编译器无关。

为避免系统重启或设备重新发现后 `/dev` 下的软链接和权限丢失，使用 udev 规则为四块共享盘创建固定别名并设置访问权限。在两台节点上分别创建 `/etc/udev/rules.d/99-ograc-disks.rules`，将占位符替换为实际 WWN 值：
```shell
# dss-disk1 数据盘
SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", ENV{ID_WWN_WITH_EXTENSION}=="<数据盘WWN>", SYMLINK+="dss-disk1", OWNER="ograc", GROUP="ograc", MODE="0660"

# dss-disk2 Redo 盘
SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", ENV{ID_WWN_WITH_EXTENSION}=="<Redo盘WWN>", SYMLINK+="dss-disk2", OWNER="ograc", GROUP="ograc", MODE="0660"

# dss-disk3 归档盘
SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", ENV{ID_WWN_WITH_EXTENSION}=="<归档盘WWN>", SYMLINK+="dss-disk3", OWNER="ograc", GROUP="ograc", MODE="0660"

# gcc-disk CM 仲裁盘
SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", ENV{ID_WWN_WITH_EXTENSION}=="<仲裁盘WWN>", SYMLINK+="gcc-disk", OWNER="ograc", GROUP="ograc", MODE="0660"
```

> [!NOTE]说明
>
> - `<...WWN>` 为占位符，不要直接复制尖括号；匹配值取 `/dev/disk/by-id/` 下 `wwn-0x...` 链接名去掉 `wwn-` 前缀后的值。
> - `OWNER="ograc"`、`GROUP="ograc"`、`MODE="0660"` 使设备节点仅对数据库用户 `ograc` 可读写，满足 DSS/CM 组件访问共享盘的要求。
> - `ograc` 用户在 7.1 节 `appctl.sh pre_install` 时创建；本节加载规则时该用户尚不存在，udev 会忽略 `OWNER/GROUP`，仅创建共享盘别名，属主/权限在 7.1 节 `pre_install` 后重新加载规则生效。
> - 若目标软链接已存在，先确认其当前指向无误后删除，由 udev 规则统一管理，避免旧链接与规则生成的别名不一致。

在两台节点上分别加载并触发 udev 规则，创建共享盘别名：

```shell
udevadm control --reload-rules
udevadm trigger --subsystem-match=block
```

在两台节点上分别核对链接目标及对应 WWN，确认磁盘用途与上表一致：

```shell
readlink -f /dev/dss-disk1
readlink -f /dev/dss-disk2
readlink -f /dev/dss-disk3
readlink -f /dev/gcc-disk
ls -lL /dev/dss-disk1 /dev/dss-disk2 /dev/dss-disk3 /dev/gcc-disk
lsblk -d -o NAME,SIZE,TYPE,WWN,MODEL
```

两节点应看到相同的四个 LUN WWN，且每个软链接均指向预期的设备。同一别名在两台节点上解析出的 `/dev/sdX` 名称可能不同，以 WWN 对应关系一致为准。共享盘属主/权限（`ograc ograc`、`brw-rw----`）在 7.1 节 `pre_install` 后重新加载 udev 规则时核验。

安装过程会初始化这些磁盘，开始安装前请确认盘上没有需要保留的数据。设备重新发现或系统重启后（此时 `ograc` 用户已存在），udev 规则会自动重建共享盘别名并设置 `ograc:ograc`、`0660` 权限，无需手工重新创建软链接或设置权限。


---

### 5.2 解压安装文件

在两节点上分别执行，将示例文件名替换为实际下载的安装包文件名：

```shell
cd /data/ograc
# 以 openEuler 24.03 / aarch64 为例，请替换为实际下载的安装包文件名
tar -zxvf openGauss-oGRAC-7.0.0-openEuler24.03-aarch64.tgz
chmod -R 777 ograc_connector
chown -R root:root ograc_connector
```

---

### 5.3 时间同步配置

集群环境对时间一致性要求较高，请先执行 `date` 命令检查各节点时间是否一致；若一致，则可跳过该步骤，否则请务必完成时间同步（若使用虚拟机，需先关闭与宿主机的时间同步策略，防止出现时间跳变问题）。

#### 情况一：节点可访问外网

两节点分别执行：

```shell
ntpdate -u [外网 ntp 服务器网址]
```

#### 情况二：无外网环境

* 节点 0 作为时间服务器
* 节点 1 向节点 0 同步时间

**节点 0：**

```shell
sed -i "1i allow all" /etc/chrony.conf
systemctl restart chronyd
sed -i 's/^#local stratum 10/local stratum 10/' /etc/chrony.conf
ss -unlp | grep chronyd
```

**节点 1：**

```shell
sed -i "1i server [节点 0 IP 地址] iburst" /etc/chrony.conf
systemctl enable --now chronyd
systemctl restart chronyd  # 若后续由于其他因素导致时间偏差过大，可通过该命令快速触发强制同步
chronyc tracking
```

---

## 6. 配置安装参数

### 6.1 修改配置文件

> **重要：`config_params_lun.json` 是安装必需配置。两台节点都要分别检查该文件，不能直接将节点 0 的示例原样用于节点 1。安装前请按下方清单核对本机和本节点参数。**

进入 action 目录并编辑 `config_params_lun.json`：

```shell
cd /data/ograc/ograc_connector/action
vim config_params_lun.json
```

配置重点核对项：

1. 两节点的 `node_id` 必须分别设置为 `0` 和 `1`。
2. `cms_ip` 应填写两节点实际使用的 IP 地址。
3. `dss_vg_list` 中 `vg1`、`vg2`、`vg3` 的设备路径应分别对应上文的数据盘、Redo 盘和归档盘软链接；`gcc_home` 应对应 CM 仲裁盘软链接。
4. `module_config` 中的安装目录、数据目录和数据库用户应符合本机部署规划。
5. 如端口与现有服务冲突，需调整对应端口；同一环境部署多套数据库时，`_SHM_KEY` 应使用不同值。
6. 内存较小的机器（如 DCS 虚拟机、内存小于 300 GB 的物理机等）请设置 `auto_tune = 1`。
7. `redo_num × redo_size × 2` 应小于 Redo 盘大小。
8. Node VIP / SCAN VIP 为可选能力：配置组合、校验规则与示例见 [VIP / SCAN 搭建指南](../../characteristic_description/vip_scan_description/vip_scan_setup_guide.md)。

节点 0 示例。节点 1 的 `node_id` 需设置为 `1`；两节点的其余参数也应按上方清单逐项核对：

```json
{
    "deploy_mode": "dss",
    "node_id": "0",
    "cms_ip": "xxx.xxx.xxx.xxx;xxx.xxx.xxx.xxx",
    "db_type": "1",
    "mes_ssl_switch": false,
    "MAX_ARCH_FILES_SIZE": "300G",
    "redo_num": "6",
    "redo_size": "5G",
    "auto_tune": "1",
    "dss_vg_list": {
        "vg1": "/dev/dss-disk1",
        "vg2": "/dev/dss-disk2",
        "vg3": "/dev/dss-disk3"
    },
    "ENABLE_PARA_LOG_FLUSH": false,
    "gcc_home": "/dev/gcc-disk",
    "cms_port": "14587",
    "dss_port": "1811",
    "ograc_port": "1611",
    "interconnect_port": "1601,1602",
    "_SHM_KEY": 17,
    "module_config": {
        "ograc_home": "/data/ograc_install/ograc",
        "data_root": "/data/ograc_install/dbdata",
        "user": "ograc"
    }
}
```

其中，各字段含义如下：

* deploy_mode：安装模式，当前应使用 `dss` 模式安装；
* node_id：节点序号，从 `0` 开始；
* cms_ip：当前业务网络与心跳网络未分离时，填写两节点主机 IP 即可；
* db_type：数据库标识，不建议修改；
* mes_ssl_switch：MES 通信是否通过 SSL 加密；
* MAX_ARCH_FILES_SIZE：归档最大文件大小，建议不要超过归档盘大小；
* redo_num：Redo 文件数量；
* redo_size：Redo 文件大小。由于首次起库会通过 `dd` 抹除盘中所有内容，不建议设置过大，以免首次 `start` 时间过长。
* auto_tune：是否开启自适应参数配置（小规格机器建议开启）；
* dss_vg_list：分别对应数据盘、Redo 盘和归档盘盘符；
* ENABLE_PARA_LOG_FLUSH：是否启用并行持久化Redo的部署架构，默认不启用；
* gcc_home：CM 仲裁盘盘符；
* cms_port：CMS 端口，支持自定义；
* dss_port：DSS 端口，支持自定义；
* ograc_port：oGRAC 数据库端口，支持自定义；
* interconnect_port：oGRAC 数据库节点间通信端口，支持自定义；
* _SHM_KEY：共享内存 key 值。如果当前环境需要安装多个数据库，建议修改为唯一 key 值，以避免冲突。
* module_config：模块安装配置。其中 `ograc_home` 为 oGRAC 安装目录，`data_root` 为数据库数据目录（建议与安装目录使用统一根目录），`user` 为数据库用户，均支持自定义。
* （可选）`node_vip` / `vip_netmask` / `vip_nic` / `scan_name` / `scan_vip` / `scan_port`：启用 Node VIP 与 SCAN 时追加；默认不配置则不启用。详见 [VIP / SCAN 搭建指南](../../characteristic_description/vip_scan_description/vip_scan_setup_guide.md)。
---

### 6.2 修改数据库兼容性（可选）

```shell
cd /data/ograc/ograc_connector/action
vim ograc/install_config.json
```

增加 `DBCOMPATIBILITY` 字段声明数据库的兼容性，支持指定为 A/B/C 兼容性，如下所示：

```json
{
  "DBCOMPATIBILITY": "A"
}
```

如果当前包第一次安装数据库，则需要提前创建 `install_config.json` 文件。若安装过则直接修改对应的 `DBCOMPATIBILITY` 字段即可。

### 6.3 使用部署 skill（可选）

可使用 [ograc-deploy-two-node skill](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/skills/ograc-deploy-two-node/SKILL.md)，让支持 skill 的 AI 编程助手协助完成两节点安装、启动和验证。

将 skill 链接发送给 AI 编程助手，并提供两节点地址及登录方式、安装包路径、安装目录、分配给本集群的四块共享盘路径及端口配置。由 AI 先检查环境、节点间 SSH 和磁盘权限，协助补齐安装条件后再执行安装，无需手工克隆仓库。例如：

```text
请读取以下 skill，并按需获取其配套脚本和配置文件：
https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/skills/ograc-deploy-two-node/SKILL.md
使用已准备好的安装包，完成指定环境的 oGRAC 两节点安装。
先核对环境和磁盘权限，再依次安装节点 0、节点 1，完成启动和集群验证。
```

密码按 skill 要求通过环境变量提供，勿写入文档或日志。完成后可参照后续章节核验集群状态，无需重复安装。

## 7. 安装与启动集群

安装部署中遇到的常见问题可参见 [oGRAC 安装部署常见问题定位与解决](./installation_deployment_issues.md) 章节。
### 7.1 安装节点

在两节点上依次执行，建议等待节点 0 安装完毕后，再进行节点 1 安装。

1）临时放开四块共享盘权限：

```shell
chmod 0666 /dev/dss-disk1 /dev/dss-disk2 /dev/dss-disk3 /dev/gcc-disk
```
> [!NOTE]说明
>
> `pre_install` 前，`ograc` 用户尚未创建，udev 规则中的 `OWNER/GROUP` 还未生效，共享盘属主仍为 `root:disk`。`pre_install` 的共享盘检查会按 `ograc` 用户检查读写权限，因此先临时放开四块共享盘权限

2）执行预安装：

```shell
sh appctl.sh pre_install config_params_lun.json
```

3）`pre_install` 成功后，`ograc` 用户已存在，重新加载并触发 udev 规则：

```shell
udevadm control --reload-rules
udevadm trigger --subsystem-match=block
```

确认四块共享盘属主/权限为 `ograc ograc`、`brw-rw----`。

4）执行安装：

```shell
sh appctl.sh install config_params_lun.json
```

在每次安装过程中，需要在如下阶段设置数据库 `sys` 用户密码：

```shell
please enter ograc_sys_pwd:
```

密码为字母、数字、特殊符号混合，不要求字母大写，两节点设置的密码需相同。

---

### 7.2 启动节点

建议先启动节点 0，再启动节点 1，并在两个节点上依次执行：

```shell
sh appctl.sh start
```
其中，节点 0 首次 `start` 会创建 Redo 和数据文件，耗时较长，请耐心等待；节点 1 首次 `start` 不涉及该过程，耗时相对较短。

---

## 8. 集群状态检查

在任意节点执行如下命令，查询集群状态：

```shell
su -s /bin/bash ograc
cms stat -res db
```

如下图所示：

![查询集群状态示意图](image-集群状态.png)

其中，主要关注 `STAT` 列，该列表示当前节点状态；当两节点均为 `ONLINE` 时，表示集群节点状态正常。

`PRE_STAT` 为先前节点状态，`TARGET_STAT` 为理想状态，可作为故障场景下的参考状态。

此时，可以在该集群上简单验证数据库功能，在两个节点上分别执行：

```shell
su -s /bin/bash ograc
ogsql / as sysdba -q
```

进入数据库命令终端，在其中一个节点上执行：

```shell
create table test(a int);
insert into test values(123);
commit;
```

然后在另一个节点上执行：

```shell
select * from test;
```

即可获得之前插入的数据，由此可见数据库功能正常。

---

### （可选）运行 oGRAC 两节点多写功能测试 DEMO

集群安装成功后，可以参考 [oGRAC 两节点多写功能测试 DEMO 使用指南](./ograc_two_nodes_multiwrite_testdemo.md)，运行 oGRAC 两节点多写功能测试 DEMO。

## 9. 重新安装 oGRAC

如果需要在该环境上重新部署 oGRAC，需先停止集群并完成卸载清理，之后方可重新安装。
### 9.1 停止服务

分别在节点 0 和节点 1 的 `/data/ograc/ograc_connector/action` 目录下，以 `root` 用户执行以下命令停止节点。

```shell
cd /data/ograc/ograc_connector/action
sh appctl.sh stop
```

### 9.2 卸载清理

然后，分别在节点 0 和节点 1 执行以下命令进行卸载：

```shell
sh appctl.sh uninstall override
```

然后即可更换包版本或修改配置文件，重新按照文档步骤进行安装。

---

## 10. 总结

至此，oGRAC 两节点部署指南结束。如有疑问，请联系 openGauss 官方社区，相关开发人员将提供支持。
