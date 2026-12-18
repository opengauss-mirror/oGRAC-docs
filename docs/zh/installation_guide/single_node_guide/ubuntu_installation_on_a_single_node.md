# oGRAC Ubuntu 24.04 单节点安装指南

## 概述

本文档介绍 oGRAC 在 **Ubuntu 24.04 LTS x86** 上的源码编译、本地安装，以及 RPM 方式的单节点部署方法。

支持以下两种安装方式：

* **源码本地安装**：使用 `local_install.sh` 完成依赖准备、编译、安装和清理，适用于功能验证、源码调试和开发联调。
* **RPM 单节点安装**：使用 `build_ograc_rpm.sh` 完成编译和打包，再通过 RPM 包安装、启动和卸载单节点数据库。

> [!NOTE]说明
>
> * 本文档仅适用于 Ubuntu 24.04 LTS x86，不表示其他 Ubuntu 版本或架构已经验证。
> * RPM 部署仅支持单节点，不适用于双节点或集群部署。
> * RPM 单节点使用本地文件系统目录，不使用两节点部署中的 DSS/LUN 配置。
> * 单节点模式不支持多写，也不能在现有环境上平滑扩展为多节点集群。
> * openEuler 原有编译和部署流程不受本文档所述方式影响。

## 1. 环境准备

### 1.1 前置条件

开始前请确认：

1. 操作系统为 Ubuntu 24.04 LTS x86。
2. 系统使用英文语言环境，否则可能影响数据库启动。
3. 数据库可独占内存满足 16 GB，安装目录所在文件系统至少有 20580 MB 可用空间。
4. 编译环境可以访问 apt 软件源和源码仓库；离线环境需提前准备对应依赖。
5. 依赖准备、源码安装和 RPM 安装所需的操作使用 root 用户或具有相应权限的 `sudo` 用户执行。
6. 源码编译目录位于 `/home/` 下。

Ubuntu 的 `/bin/sh` 默认指向 `dash`，而 oGRAC 构建和安装脚本使用 Bash 语法。本文档中的 `local_install.sh` 和 `build_ograc_rpm.sh` 必须使用 `bash` 执行，不能改为 `sh`。

按现场安全策略配置防火墙。仅在本地连接数据库时，无需为了安装额外对外开放数据库端口。

**关闭 Apport**

openEuler 默认不使用 Apport，无需执行本节操作。Ubuntu 24.04 可能由 Apport 接管进程崩溃转储并生成 `/var/crash/*.crash`；相关 `apport.service` 由 `apport-core-dump-handler` 软件包提供，最小化或自定义系统可能未安装该服务。`ogracd` 内存较大时，收集崩溃现场会延长进程退出时间，可能导致部署后的停止流程等待超时。因此，在 Ubuntu 上进行编译、部署安装及启停验证前，需要在 Apport 服务存在时将其关闭：

```bash
if systemctl cat apport.service >/dev/null 2>&1; then
    systemctl disable --now apport
else
    echo "apport.service 不存在，无需关闭。"
fi
```

如果 `systemctl status apport` 提示 `Unit apport.service could not be found.`，表示当前系统没有该服务，无需处理，也不要为了关闭而安装 Apport。关闭操作仅应在允许停用系统崩溃报告收集的部署或测试环境执行。

### 1.2 获取源码

#### 安装系统依赖

oGRAC 在 Ubuntu 24.04 上编译和运行需要以下系统依赖：

```bash
sudo apt update
sudo apt install -y build-essential gcc g++ make cmake \
    autoconf automake libtool m4 \
    libssl-dev openssl libncurses-dev libreadline-dev zlib1g-dev \
    libaio-dev flex bison patch perl \
    libnuma-dev unixodbc unixodbc-dev \
    python3 python3-dev libxml2-dev libxslt1-dev \
    libldap2-dev libpam0g-dev libicu-dev libkrb5-dev \
    libcurl4-openssl-dev tcl-dev libperl-dev uuid-dev \
    liblz4-dev libzstd-dev protobuf-compiler libprotobuf-dev \
    git wget tar bzip2 unzip xz-utils net-tools \
    vim pkg-config
```

其中 lz4 版本要求不低于 1.8.3。

创建源码工作目录并获取代码：

```bash
mkdir -p [compile_path]
cd [compile_path]
git clone https://gitcode.com/opengauss/oGRAC.git
cd oGRAC/build
```

`[compile_path]` 为 `/home/` 下的实际源码工作目录，执行时应替换为具体路径。

### 1.3 准备编译依赖

在 `oGRAC/build` 目录执行：

```bash
bash local_install.sh prepare
```

在 Ubuntu 上，该命令通过 apt 安装编译和安装依赖，并准备 Bison。脚本会逐个安装 apt 软件包；如果部分软件包安装失败，脚本会输出 `WARNING` 并继续执行。看到该告警时，必须根据输出检查并手动安装失败的软件包，不能仅根据脚本继续执行就认定依赖已完整安装。

如需构建 RPM，还需确认 `rpmbuild` 可用：

```bash
command -v rpmbuild
```

如果命令没有输出，安装 RPM 构建工具：

```bash
apt-get update
apt-get install -y rpm
```

## 2. 源码编译与本地安装

### 2.1 编译源码

在 `oGRAC/build` 目录执行 release 或 debug 编译：

```bash
# Release 编译
bash local_install.sh compile -b release

# Debug 编译
bash local_install.sh compile -b debug
```

首次完成全量 Debug 编译后，可在同一源码和 `build` 目录下执行增量编译：

```bash
bash local_install.sh compile -b debug --incremental
```

`--incremental` 仅支持 debug，并且必须先完成一次全量 Debug 编译。编译产物包括源码目录下的 `oGRAC-DATABASE-*-64bit` 安装目录。

在部分 Debug 调试场景中，如需关闭虚拟内存保护，可在编译前执行：

```bash
sed -i 's/DUSE_PROTECT_VM=ON/DUSE_PROTECT_VM=OFF/g' Makefile.sh
```

### 2.2 执行本地安装

在 root 用户下，于 `oGRAC/build` 目录执行：

```bash
bash local_install.sh install -u [user_name]
```

`[user_name]` 为数据库运行用户。用户不存在时，安装脚本会创建该用户。可通过 `-c` 指定数据库兼容性，支持 `A`、`B`、`C`，默认为 `A`：

```bash
bash local_install.sh install -u [user_name] -c A
```

> [!WARNING]注意
>
> 安装脚本会先执行清理，并按进程名终止主机上的 `ogracd` 和 `cms` 进程，删除编译工作目录下的 `ograc_data/*`、指定用户的安装和数据目录，以及 `/data/data/*`。该操作并非只影响当前实例；不得在同时运行其他 oGRAC 实例的共享主机上直接执行，重复安装前必须核对进程和目录范围并备份数据。

### 2.3 验证源码安装

切换到安装时指定的用户并连接数据库：

```bash
su - [user_name]
ogsql / as sysdba
```

进入数据库命令终端后，可执行以下 SQL 验证基本读写功能：

```sql
CREATE TABLE install_check(id INT);
INSERT INTO install_check VALUES(1);
COMMIT;
SELECT * FROM install_check;
DROP TABLE install_check;
```

查询返回插入的数据，即表示基本读写验证通过。

当需要重启时，可以使用如下命令启动数据库：

```bash
/home/[user_name]/install/bin/ogracd -D /home/[user_name]/data &
```

### 2.4 清理源码安装环境

在 root 用户下，于 `oGRAC/build` 目录执行：

```bash
bash local_install.sh clean -u [user_name]
```

该操作会按进程名终止主机上的 `ogracd` 和 `cms` 进程，并删除编译工作目录下的 `ograc_data/*`、指定用户的安装和数据目录、`/data/data/*` 及相关环境变量。执行前必须确认没有其他实例受到影响，并备份需要保留的数据。

## 3. 构建单节点 RPM 包

在 `oGRAC/build` 目录执行：

```bash
# 构建 Release RPM
bash build_ograc_rpm.sh -b release

# 构建 Debug RPM
bash build_ograc_rpm.sh -b debug
```

`-b` 可指定 `release` 或 `debug`，默认为 `release`。`build_ograc_rpm.sh` 会自动完成 oGRAC 编译和 RPM 打包，**无需提前执行** `local_install.sh compile`、`build.sh` 或 `build_ograc.sh`。

构建完成后，产物位于 `oGRAC/output/rpm/RPMS/x86_64/`：

```text
ograc_all_in_one-1.0.0-00.release.x86_64.rpm
ograc_all_in_one-1.0.0-00.debug.x86_64.rpm
```

在 `oGRAC/build` 目录可通过以下命令检查 release 产物：

```bash
ls -l ../output/rpm/RPMS/x86_64/ograc_all_in_one-1.0.0-00.release.x86_64.rpm
rpm -qip ../output/rpm/RPMS/x86_64/ograc_all_in_one-1.0.0-00.release.x86_64.rpm
```

如需在其他 Ubuntu 24.04 LTS x86 主机上安装，请将 RPM 包复制到目标主机。目标主机必须满足第 1.1 节中的运行环境要求，并准备安装和运行依赖：

```bash
apt-get update
apt-get install -y bash python3 rpm openssl \
    libaio1t64 libnuma1 liblz4-1
```

安装过程会调用 `openssl`，数据库启动时会加载 `libaio.so.1`。如果目标机只提供 Ubuntu 24.04 的 `libaio.so.1t64`，需以 root 用户创建兼容软链：

```bash
if [ -f /usr/lib/x86_64-linux-gnu/libaio.so.1t64 ] && [ ! -e /usr/lib/x86_64-linux-gnu/libaio.so.1 ]; then
    ln -s /usr/lib/x86_64-linux-gnu/libaio.so.1t64 /usr/lib/x86_64-linux-gnu/libaio.so.1
    ldconfig
fi
```

如果系统中已经存在 `libaio.so.1`，不要覆盖。构建主机上执行 `local_install.sh prepare` 所创建的软链不会随 RPM 自动复制到目标主机。

## 4. 配置 RPM 安装参数（可选）

RPM 安装读取 **`/opt/config_params_lun.json`**。该文件不是两节点部署中的 DSS 配置文件，不能使用包含 `deploy_mode`、`dss_vg_list` 或 `gcc_home` 的两节点示例代替，具体实例如下。

不提供该文件时，安装流程使用以下默认值：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `OGDB_USER` | `ograc` | 数据库运行用户 |
| `OGDB_GROUP` | `ograc` | 数据库运行用户组 |
| `OGDB_INSTALL_PATH` | `/home/ograc/install` | 数据库安装目录 |
| `OGDB_DATA_PATH` | `/home/ograc/data` | 数据库数据目录 |
| `OGDB_LOG_PATH` | `/home/ograc/logs/install.log` | 安装日志路径 |

> [!WARNING]密码安全
>
> 未配置 `SYS_PASSWORD` 时，安装流程会使用安装链路中的默认密码。该默认值仅用于兼容安装流程，不应作为正式环境的有效凭据；部署后应立即修改数据库 `SYS` 用户密码。

为避免默认路径和用户不符合实际部署规划，强烈建议安装前创建配置文件：

```bash
install -m 600 /dev/null /opt/config_params_lun.json
vi /opt/config_params_lun.json
```

配置示例：

```json
{
    "OGDB_USER": "ograc",
    "OGDB_GROUP": "ograc",
    "OGDB_INSTALL_PATH": "/home/ograc/install",
    "OGDB_DATA_PATH": "/home/ograc/data",
    "OGDB_LOG_PATH": "/home/ograc/logs/install.log",
    "SYS_PASSWORD": "<请替换为符合复杂度要求的密码>"
}
```

各配置项需满足以下约束：

* `OGDB_USER` 和 `OGDB_GROUP` 必须符合操作系统账号命名规则，不能为 `root`，也不能使用 UID/GID 为 0 的账号。
* 如果 `OGDB_USER` 已存在，`OGDB_GROUP` 必须已经存在且为该用户的主用户组，用户家目录必须为绝对路径。新用户和新用户组由安装流程自动创建。
* 用户家目录由 `OGDB_USER` 决定：新用户默认使用 `/home/<OGDB_USER>`，已有用户使用其现有家目录，不能通过 `OGDB_HOME` 配置。
* `OGDB_INSTALL_PATH`、`OGDB_DATA_PATH` 和 `OGDB_LOG_PATH` 必须为绝对路径，不能为 `/`，不能包含空白或 shell 特殊字符。
* 安装目录和数据目录不能相同，也不能相互嵌套。
* `SYS_PASSWORD` 用于设置数据库 `SYS` 用户密码。部署时应选择 8～64 个字符，并至少包含大写字母、小写字母、数字、特殊字符中的三类；只能使用安装程序支持的字符，不能与 `OGDB_USER` 相同或为 `OGDB_USER` 的倒序。这些属于部署安全要求，当前 RPM 非交互安装路径不会对显式配置的密码执行完整的复杂度校验，不要依赖安装脚本代替人工检查。

配置文件包含明文密码时，必须限制访问权限：

```bash
chmod 600 /opt/config_params_lun.json
```

不要将真实密码提交到代码仓库。安装完成后，应清除配置文件中的明文密码或按现场安全规范妥善保管。

## 5. 安装并验证 RPM

### 5.1 安装 RPM 包

以 root 用户进入 RPM 包所在目录，执行：

```bash
rpm -ivh ograc_all_in_one-1.0.0-00.release.x86_64.rpm
```

安装流程会校验配置、创建所需用户和目录、释放文件、安装并启动数据库。

在确有需要时，可增加 `--nodeps`：

```bash
rpm -ivh --nodeps ograc_all_in_one-1.0.0-00.release.x86_64.rpm
```

> [!NOTE]说明
>
> * `--nodeps` 仅跳过 RPM 软件包依赖关系检查，不会安装缺失依赖。
> * `--nodeps` 不会跳过 JSON 格式、用户、用户组和路径等安装校验。
> * 在 Ubuntu 上构建的 RPM 已关闭自动依赖探测，通常不需要额外使用 `--nodeps`；使用前应确认目标主机的运行依赖已经满足。

当上次安装失败后，如果包已登记，可在修复包后使用如下命令重新安装：

```bash
rpm -ivh --replacepkgs ograc_all_in_one-1.0.0-00.release.x86_64.rpm
```

### 5.2 验证安装结果

检查软件包：

```bash
rpm -q ograc_all_in_one
```

切换到 `OGDB_USER` 指定的用户，检查数据库资源状态并连接数据库：

```bash
su - ograc
cms stat -res db
ogsql / as sysdba -q
```

如果修改了 `OGDB_USER`，请将命令中的 `ograc` 替换为实际用户。进入数据库命令终端后执行：

```sql
SELECT NAME, STATUS, OPEN_STATUS FROM DV_DATABASE;
```

能够查询到数据库状态，即表示安装和基本连接验证通过。

安装失败时，优先查看 `OGDB_LOG_PATH` 指定的安装日志。默认路径为：

```text
/home/ograc/logs/install.log
```

RPM 安装状态保存在 `/var/lib/ograc/ograc_all_in_one.json`，卸载流程使用该文件确定实际用户和清理路径。

## 6. 卸载 RPM 包

> [!WARNING]警告
>
> `rpm -e` 会按进程名终止主机上的 `ogracd` 和 `cms` 进程，并非只终止当前实例；同时删除实际安装目录、数据目录、`/opt/ograc` 和 RPM 安装状态文件。不要在同时运行其他 oGRAC 实例的共享主机上直接执行。**卸载前必须核对影响范围。**

以 root 用户执行：

```bash
rpm -e ograc_all_in_one
```

卸载还会清理安装流程写入用户 `.bashrc` 的环境变量，但不会自动删除 OS 用户、用户组、用户整个家目录，以及位于安装目录和数据目录之外的日志。

## 7. 调试与故障定位

使用 `gdb` 断点调试时，CM 可能因心跳超时误判数据库异常并终止进程。仅在调试环境中，可临时调整超时时间：

```bash
su - [user_name]
cms res -edit db -attr HB_TIMEOUT=100000000
cms res -edit db -attr CHECK_TIMEOUT=10000000
```

调试完成后应恢复默认配置。
