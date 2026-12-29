# 集群安装准备

## 主机要求

| 项目 | 两节点集群 |
| --- | --- |
| 主机数量 | 2 台物理机或虚拟机 |
| CPU | 每台建议至少 8 核 |
| 可用内存 | 每台建议至少 16 GB |
| 本地磁盘可用空间 | 每台建议至少 100 GB |
| 数据存储 | 至少 4 块未分区的共享裸 LUN |
| 系统语言 | 英文 |

> [!NOTE]说明
>
> 资源不足可能导致安装失败，尤其是在初始化共享存储和 CM 组件时。

## 操作系统要求

- openEuler 推荐使用 20.03 LTS（aarch64）、22.03 LTS（aarch64）或 24.03 LTS（aarch64、x86_64）。
- Ubuntu 24.04 LTS（x86_64）需使用包含 DSS 的非 RPM 安装包。

两节点集群安装包须与目标节点的操作系统版本和 CPU 架构匹配。其他系统环境未经过完整的兼容性验证。如需自行编译安装包，请在部署前确认兼容性。

## 网络要求

两个节点之间需保持网络互通和时间同步，并根据实际配置放通 CMS、DSS、数据库和节点间通信端口。

## 共享盘规划

规划至少 4 块未分区的裸 LUN。两个节点均需能访问同一组 LUN。各共享盘的用途和建议容量如下。

| 用途 | 建议容量 | 节点上的软链接 |
|------|----------|----------------|
| 数据盘 | 4 TB，可按业务调整 | `/dev/dss-disk1` |
| Redo 盘 | 2 TB，可按业务调整 | `/dev/dss-disk2` |
| 归档盘 | 2 TB，可按业务调整 | `/dev/dss-disk3` |
| CM 仲裁盘 | 5 GB | `/dev/gcc-disk` |

建议数据盘容量大于 Redo 盘容量，归档盘容量根据业务需求规划。存储映射和设备核验步骤见[配置共享存储](./ograc_two_nodes_iscsi_setting.md)。

> [!WARNING]警告
>
> 安装程序会初始化配置中指定的共享盘。禁止将系统盘或存有业务数据的磁盘配置为共享盘。安装前必须核对设备 WWN，并备份需要保留的数据。

## 配置目标节点

除非另有说明，以下操作均需在两个节点上分别以 root 用户执行。

根据目标节点的操作系统执行相应的配置步骤。在两个节点上分别执行 `date`，核对系统时间。两个节点可使用已有 NTP 服务器或节点 0 作为时间源。若两个节点已通过可靠的时间源保持同步，则无需重新配置时间同步。使用虚拟机时，在配置 NTP 或 chrony 前，请关闭虚拟机与宿主机之间的时间同步功能，避免多个时间源同时校时。集群运行期间，请定期检查两个节点的时间偏差。

### openEuler

在两个节点上按安全策略配置 SELinux 和防火墙，确保数据库进程可访问所需路径，节点间通信端口已放通。隔离测试环境如需关闭上述安全服务，参见[搭建编译环境](../../compilation_guide/setting_up_the_compilation_environment.md)中的“系统初始化（可选）”。

#### 安装运行依赖

在两个节点上分别安装 Git、Python、时间同步工具和网络工具等依赖。

```bash
yum install -y wget git ntpdate chrony python3 python3-devel iputils iproute patchelf lz4 --skip-broken
```

确认 lz4 版本不低于 1.8.3。

openEuler 20.03 官方软件源未提供 `patchelf` 安装包。使用该版本时，请手动安装 `patchelf`。

```bash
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

#### 配置时间同步

**使用已有 NTP 服务器**

将 `[NTP 服务器地址]` 替换为实际地址，在两个节点上分别执行以下命令。

```bash
ntpdate -u [NTP 服务器地址]
```

**使用节点 0 作为内网时间服务器**

节点 1 与节点 0 同步时间。将 `[集群网段/CIDR]` 替换为允许访问的实际网段，将 `[节点 0 IP 地址]` 替换为节点 0 的地址。若配置项已存在且取值正确，无需重复写入。

**节点 0：**

```bash
sed -i "1i allow [集群网段/CIDR]" /etc/chrony.conf
sed -i 's/^#local stratum 10/local stratum 10/' /etc/chrony.conf
systemctl restart chronyd
ss -unlp | grep chronyd
```

**节点 1：**

```bash
sed -i "1i server [节点 0 IP 地址] iburst" /etc/chrony.conf
systemctl enable --now chronyd
systemctl restart chronyd
chronyc tracking
```

### Ubuntu 24.04 LTS x86_64

在两个节点上分别[检查 Apport 服务](../../compilation_guide/setting_up_the_compilation_environment.md#检查-apport-服务)。

#### 安装运行依赖

```bash
apt-get update
apt-get install -y wget git python3 python3-dev iputils-ping iproute2 \
    patchelf lz4 liblz4-dev openssl libaio1t64 libnuma1
```

安装过程需要使用 `openssl`，数据库启动时会加载 `libaio.so.1`。如果节点只提供 Ubuntu 24.04 的 `libaio.so.1t64`，需以 root 用户创建兼容软链接：

```bash
if [ -f /usr/lib/x86_64-linux-gnu/libaio.so.1t64 ] && [ ! -e /usr/lib/x86_64-linux-gnu/libaio.so.1 ]; then
    ln -s /usr/lib/x86_64-linux-gnu/libaio.so.1t64 /usr/lib/x86_64-linux-gnu/libaio.so.1
    ldconfig
fi
```

如果系统中已有 `libaio.so.1`，请勿覆盖。确认 lz4 版本不低于 1.8.3。根据共享存储组网方式，安装并配置相应的 iSCSI、NVMe over Fabrics 或多路径软件。

#### 配置时间同步

**使用已有 NTP 服务器**

将 `[NTP 服务器地址]` 替换为实际地址，在两个节点上分别执行以下命令。

```bash
apt-get update
apt-get install -y ntpdate
ntpdate -u [NTP 服务器地址]
```

**使用节点 0 作为内网时间服务器**

节点 1 与节点 0 同步时间。将 `[集群网段/CIDR]` 替换为允许访问的实际网段，将 `[节点 0 IP 地址]` 替换为节点 0 的地址。若配置项已存在且取值正确，无需重复写入。

**节点 0：**

```bash
apt-get update
apt-get install -y chrony
sed -i "1i allow [集群网段/CIDR]" /etc/chrony/chrony.conf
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
systemctl restart chrony
chronyc tracking
```

如需立即执行步进校准，可在确认时间源可靠后执行 `chronyc makestep`；`systemctl restart chrony` 仅用于重启服务，不等同于强制同步。

完成两个节点的环境配置后，参见[获取安装包](./package.md)。
