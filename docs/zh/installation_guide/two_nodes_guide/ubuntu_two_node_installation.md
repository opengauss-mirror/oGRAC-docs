# oGRAC Ubuntu 24.04 两节点安装指南

## 概述

本文档介绍在 **Ubuntu 24.04 LTS x86** 上编译 oGRAC 两节点安装包，并通过非 RPM 方式完成两节点集群部署的方法。

> [!NOTE]说明
>
> * 本文档仅适用于 Ubuntu 24.04 LTS x86。
> * 两节点部署使用 `build_ograc.sh --with-dss` 生成的 tar 安装包，并依赖共享存储。
> * Ubuntu 两节点仅支持本文档所述的非 RPM 部署方式，**不支持 RPM 双节点或 RPM 集群部署**。
> * RPM 编译打包和 RPM 部署仅支持 Ubuntu 单节点，请参见 [oGRAC Ubuntu 24.04 单节点安装指南](../single_node_guide/ubuntu_installation_on_a_single_node.md)。
> * openEuler 单节点不支持该 RPM 打包部署方式；openEuler 两节点仍使用原有部署指南。

## 1. 环境要求

### 1.1 硬件与共享存储

两节点部署至少需要两台 Ubuntu 24.04 LTS x86 物理机或虚拟机，推荐单节点最低配置如下：

* CPU：8 核。
* 内存：16 GB。
* 本地磁盘可用空间：不少于 100 GB。
* 操作系统使用英文语言环境。

共享存储需要至少四块未分区的裸 LUN，并同时映射给两个节点：

| 用途 | 建议容量 | 节点上的软链接 |
|------|----------|----------------|
| 数据盘 | 4 TB，可按业务调整 | `/dev/dss-disk1` |
| Redo 盘 | 2 TB，可按业务调整 | `/dev/dss-disk2` |
| 归档盘 | 2 TB，可按业务调整 | `/dev/dss-disk3` |
| CM 仲裁盘 | 5 GB | `/dev/gcc-disk` |

> [!WARNING]警告
>
> 安装过程会初始化配置中的共享盘。不要将系统盘或存有业务数据的磁盘用于上述配置，安装前必须确认设备 WWN 并备份需要保留的数据。

### 1.2 网络与时间同步

两个节点之间需要保持网络互通，并根据实际配置放通 CMS、DSS、数据库和节点间通信端口。

openEuler 默认不使用 Apport，无需执行关闭Apport的操作。Ubuntu 24.04 可能由 Apport 接管进程崩溃转储；相关 `apport.service` 由 `apport-core-dump-handler` 软件包提供，最小化或自定义系统可能未安装该服务。大内存 `ogracd` 进程异常退出时，崩溃信息收集会延长进程退出时间，可能导致停止流程等待超时。为避免该差异影响部署和启停验证，两个 Ubuntu 节点需在 Apport 服务存在时将其关闭：

```bash
if systemctl cat apport.service >/dev/null 2>&1; then
    systemctl disable --now apport
else
    echo "apport.service 不存在，无需关闭。"
fi
```

如果 `systemctl status apport` 提示 `Unit apport.service could not be found.`，表示当前系统没有该服务，无需处理，也不要为了关闭而安装 Apport。

集群环境对时间一致性要求较高，请先执行 `date` 命令检查各节点时间是否一致；若一致，则可跳过该步骤，否则请务必完成时间同步（若使用虚拟机，需先关闭与宿主机的时间同步策略，防止出现时间跳变问题）。集群运行期间还请注意时间是否发生跳变或偏差过大，必要时及时调整。

#### 情况一：节点可访问外网

两节点分别执行：

```bash
apt-get update
apt-get install -y ntpdate
ntpdate -u [外网 ntp 服务器网址]
```

#### 情况二：无外网环境

* 节点 0 作为时间服务器
* 节点 1 向节点 0 同步时间

**节点 0：**

```bash
apt-get update
apt-get install -y chrony
sed -i "1i allow all" /etc/chrony/chrony.conf
sed -i 's/^#local stratum 10/local stratum 10/' /etc/chrony/chrony.conf
systemctl enable --now chrony
systemctl restart chrony
ss -unlp | grep chronyd
```

**节点 1：**

```bash
apt-get update
apt-get install -y chrony
sed -i "1i server [节点 0 IP 地址] iburst" /etc/chrony/chrony.conf
systemctl enable --now chrony
systemctl restart chrony       # 若后续由于其他因素导致时间偏差过大，可通过该命令快速触发强制同步
chronyc tracking
```

如需立即执行步进校准，可在确认时间源可靠后执行 `chronyc makestep`；`systemctl restart chrony` 仅用于重启服务，不等同于强制同步。

Ubuntu 的 Chrony 配置文件为 `/etc/chrony/chrony.conf`，服务名为 `chrony`；其余操作流程与原两节点部署指南一致。

## 2. 编译两节点安装包

### 2.1 获取源码并准备编译依赖

#### 安装系统依赖

oGRAC 在 Ubuntu 24.04 上编译和运行需要以下系统依赖：

```bash
sudo apt update
sudo apt install -y build-essential gcc g++ make cmake \
    libssl-dev libncurses-dev libreadline-dev zlib1g-dev \
    libaio-dev flex bison patch perl \
    autoconf automake libtool m4 \
    numactl libnuma-dev unixodbc unixodbc-dev \
    python3 python3-dev libxml2-dev libxslt1-dev \
    libldap2-dev libpam0g-dev libicu-dev libkrb5-dev \
    libcurl4-openssl-dev tcl-dev libperl-dev uuid-dev \
    liblz4-dev libzstd-dev protobuf-compiler libprotobuf-dev \
    git wget tar bzip2 unzip xz-utils file net-tools \
    vim pkg-config
```

其中 lz4 版本要求不低于 1.8.3。`autoconf`、`automake` 和 `libtool` 是 PCRE2、protobuf-c 源码构建过程中执行 `autoreconf` 的必需依赖，分别提供 `autoconf`/`autoreconf`、`aclocal` 和 `libtoolize`。CMake 要求 Bison 版本不低于 3.6.4，可使用 `bison --version` 检查。如果系统版本不足，在源码根目录执行 `sudo bash build/prepare_bison.sh`。

构建 DSS 符号包时还需要 `file` 识别 ELF 可执行文件和动态库；缺少它可能导致符号包内容不完整。可在编译机上执行 `command -v file` 和 `file /bin/bash` 验证。目标节点仅运行安装包时无需单独安装 `file`。

在 `/home/` 下创建编译目录，获取源码并准备依赖：

```bash
mkdir -p [compile_path]
cd [compile_path]
git clone https://gitcode.com/opengauss/oGRAC.git
```


### 2.2 准备第三方依赖库

两节点编译需要 x86_64 架构的 `openGauss-third_party_binarylibs`。将依赖包下载并解压到 `oGRAC` 源码目录内。

以下为现有编译流程使用的 x86_64 依赖包示例，实际版本应与代码验证环境保持一致：

```bash
cd [compile_path]/oGRAC

wget --no-check-certificate \
https://opengauss.obs.cn-south-1.myhuaweicloud.com/latest/binarylibs/gcc10.3/openGauss-third_party_binarylibs_openEuler_x86_64.tar.gz

tar -zxf openGauss-third_party_binarylibs_openEuler_x86_64.tar.gz
```

在非 openEuler 系统上，构建脚本不按三方包名称中的 OS 版本做严格匹配，但会检查架构后缀。确保解压目录以 `_x86_64` 结尾，不要在 x86_64 主机上使用 `_arm` 包。

如果三方库位于 `oGRAC` 目录内的其他位置，可在编译时通过 `--third-party-path <path>` 指定其父目录。

### 2.3 执行编译

在 `oGRAC/build` 目录执行：

```bash
# Release 编译
bash build_ograc.sh release --with-dss

# Debug 编译
bash build_ograc.sh debug --with-dss
```

首次完成全量 Debug 编译后，可执行增量编译：

```bash
bash build_ograc.sh debug --with-dss --incremental
```

`--with-dss` 是两节点部署必需的参数。增量编译仅支持 debug，并且必须先完成一次相同源码环境下的全量 Debug 编译；DSS/CBB 源码或三方依赖变化后应重新执行全量编译。

编译前如需单独检查三方库路径及架构是否匹配，可执行：

```bash
bash build_dss.sh release --check-only
```

如果三方库不在默认位置：

```bash
bash build_dss.sh release [third_party_path] --check-only
```

### 2.4 检查安装包产物

编译成功后，安装包位于 `oGRAC/package/`：

```text
openGauss-oGRAC-*-linux-x86_64.tgz
```

Debug 安装包名称包含 `-debug`：

```text
openGauss-oGRAC-*-linux-debug-x86_64.tgz
```

将实际生成的安装包复制到两个目标节点。两个节点必须使用同一个安装包。

## 3. 准备目标节点

以下步骤在两个节点上分别执行。

目标节点的依赖安装、共享盘配置以及 `pre_install`、`install`、`start`、`stop`、`uninstall` 操作均使用 root 用户执行。

### 3.1 安装运行依赖

```bash
apt-get update
apt-get install -y wget git python3 python3-dev iputils-ping iproute2 \
    patchelf lz4 liblz4-dev openssl libaio1t64 libnuma1
```

安装过程需要使用 `openssl`，数据库启动时会加载 `libaio.so.1`。如果节点只提供 Ubuntu 24.04 的 `libaio.so.1t64`，需以 root 用户创建兼容软链：

```bash
if [ -f /usr/lib/x86_64-linux-gnu/libaio.so.1t64 ] && [ ! -e /usr/lib/x86_64-linux-gnu/libaio.so.1 ]; then
    ln -s /usr/lib/x86_64-linux-gnu/libaio.so.1t64 /usr/lib/x86_64-linux-gnu/libaio.so.1
    ldconfig
fi
```

如果系统中已经存在 `libaio.so.1`，不要覆盖。要求 lz4 版本不低于 1.8.3。根据共享存储组网方式，还需安装并配置相应的 iSCSI、NVMe over Fabrics 或多路径软件；这些组件不属于 RPM 单节点安装的依赖。

### 3.2 解压安装包

建议新建单独的安装目录（本文档以 /data 目录为例），请勿在 /home 或系统目录下下载或安装软件包，以避免权限问题。

```bash
mkdir -p /data/ograc
cd /data/ograc
tar -zxvf [package_name].tgz
chown -R root:root ograc_connector
chmod -R 755 ograc_connector
```

`[package_name].tgz` 应替换为第 2.4 节生成的实际安装包名称。解压后应得到 `/data/ograc/ograc_connector/` 目录。

### 3.3 配置共享盘软链接

在两个节点上分别查看共享设备的持久标识：

```bash
ls -l /dev/disk/by-id/
lsblk -d -o NAME,SIZE,TYPE,WWN,MODEL
```

通过 WWN 确认两个节点看到的是同一组共享 LUN。不要仅凭 `/dev/sdX` 名称判断，因为同一 LUN 在两个节点上的名称可能不同，重启后也可能变化。

确认设备用途后，使用实际 WWN 路径创建软链接：

```bash
ln -s /dev/disk/by-id/wwn-0x... /dev/dss-disk1
ln -s /dev/disk/by-id/wwn-0x... /dev/dss-disk2
ln -s /dev/disk/by-id/wwn-0x... /dev/dss-disk3
ln -s /dev/disk/by-id/wwn-0x... /dev/gcc-disk
```

如果目标软链接已经存在，应先检查当前指向，不要直接覆盖。创建后在两个节点上分别核对：

```bash
readlink -f /dev/dss-disk1
readlink -f /dev/dss-disk2
readlink -f /dev/dss-disk3
readlink -f /dev/gcc-disk
```

## 4. 配置两节点安装参数

进入 `action` 目录并编辑配置文件：

```bash
cd /data/ograc/ograc_connector/action
vi config_params_lun.json
```

节点 0 配置示例如下。请将 IP 替换为两个节点的实际地址，并根据环境核对磁盘、目录和端口：

```json
{
    "deploy_mode": "dss",
    "node_id": "0",
    "cms_ip": "192.0.2.10;192.0.2.11",
    "db_type": "1",
    "mes_ssl_switch": false,
    "MAX_ARCH_FILES_SIZE": "300G",
    "redo_num": "6",
    "redo_size": "5G",
    "ENABLE_PARA_LOG_FLUSH": false,
    "auto_tune": "1",
    "dss_vg_list": {
        "vg1": "/dev/dss-disk1",
        "vg2": "/dev/dss-disk2",
        "vg3": "/dev/dss-disk3"
    },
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

两个节点都必须检查该文件，重点核对：

1. 节点 0 的 `node_id` 为 `"0"`，节点 1 为 `"1"`。
2. `cms_ip` 按相同顺序填写两个节点的实际 IP 地址。
3. `vg1`、`vg2`、`vg3` 分别对应数据盘、Redo 盘和归档盘，`gcc_home` 对应 CM 仲裁盘。
4. `ograc_home`、`data_root` 和 `user` 符合本机部署规划，两个节点的运行用户应保持一致。
5. `redo_num × redo_size × 2` 小于 Redo 盘可用容量。
6. 端口未被其他服务占用；同机部署其他实例时，`_SHM_KEY` 不得冲突。
7. Node VIP / SCAN 为可选项，默认示例不含相关字段；如需启用见 [VIP / SCAN 搭建指南](../../characteristic_description/vip_scan_description/vip_scan_setup_guide.md)。
8. 小规格环境可设置 `auto_tune` 为 `"1"`，由安装流程进行自适应参数配置。

如需指定数据库兼容性，可在两个节点的 `action/ograc/install_config.json` 中配置相同的 `DBCOMPATIBILITY`：

```json
{
    "DBCOMPATIBILITY": "A"
}
```

支持 `A`、`B`、`C`。文件不存在时可手动创建。

## 5. 安装并启动集群

### 5.1 预安装与安装

先在节点 0 执行，完成后再在节点 1 执行：

```bash
cd /data/ograc/ograc_connector/action
bash appctl.sh pre_install config_params_lun.json
bash appctl.sh install config_params_lun.json
```

安装过程中按提示设置数据库 `SYS` 用户密码，两个节点必须设置相同密码。密码应满足安装程序的长度与复杂度要求。

如果节点 0 的预安装或安装失败，应先根据日志解决问题，不要继续安装节点 1。

### 5.2 启动节点

先启动节点 0，再启动节点 1：

```bash
cd /data/ograc/ograc_connector/action
bash appctl.sh start
```

节点 0 首次启动会创建 Redo 和数据文件，耗时可能较长。节点 0 启动完成后再启动节点 1。

## 6. 验证集群

在任意节点切换到配置的运行用户并查询资源状态：

```bash
su -s /bin/bash ograc
cms stat -res db
```

两个节点的 `STAT` 均为 `ONLINE` 后，分别连接数据库：

```bash
ogsql / as sysdba -q
```

可在节点 0 执行：

```sql
CREATE TABLE ubuntu_cluster_check(id INT);
INSERT INTO ubuntu_cluster_check VALUES(1);
COMMIT;
```

然后在节点 1 执行：

```sql
SELECT * FROM ubuntu_cluster_check;
```

能够查询到节点 0 写入的数据，即表示两节点基本读写验证通过。验证完成后可删除测试表：

```sql
DROP TABLE ubuntu_cluster_check;
```

## 7. 停止与卸载

卸载前必须先停止集群。卸载会清理安装和共享存储中的数据库数据。

如需重新部署，先在两个节点分别停止服务：

```bash
cd /data/ograc/ograc_connector/action
bash appctl.sh stop
```

再在两个节点分别执行卸载：

```bash
bash appctl.sh uninstall override
```

卸载完成后，方可更换安装包或调整配置并重新安装。不要直接覆盖正在运行的集群目录。

## 8. 故障定位

安装或启动失败时，优先检查：

* `config_params_lun.json` 中的节点编号、IP、共享盘和路径是否与实际环境一致。
* 两个节点的时间是否同步，网络与端口是否互通。
* 两个节点上的共享盘 WWN 是否一致，软链接是否指向预期设备。
* `ograc_home` 下的 `log/deploy/` 和 `log/ograc/` 日志。

其他常见问题可参见 [oGRAC 安装部署常见问题定位与解决](./installation_deployment_issues.md)。

如有疑问，请联系 openGauss 官方社区，相关开发人员将提供支持。
