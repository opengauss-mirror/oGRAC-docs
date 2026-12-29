# 搭建编译环境

在线编译时，编译机需能访问软件源和源码仓库。离线编译时，请提前准备源码和所需依赖。安装依赖需使用 root 用户或具有相应 sudo 权限的用户。使用已有安装包部署时，无需搭建编译环境。安装方式见[安装概述](../installation_guide/overview.md)。

## 1. 准备工作目录

以 root 用户创建编译用户和工作目录。将 `[compile_path]` 替换为 `/home/` 下的专用编译目录，将 `[build_user]` 替换为编译用户名。仅当编译用户不存在时执行 `useradd` 命令。执行递归授权前，请确认目录中仅包含本次编译所需的文件。

编译用户负责获取源码和编译。安装时需另行指定数据库运行用户。若编译用户需要使用密码登录，请以 root 用户执行 `passwd [build_user]` 设置密码。

以下示例假设编译用户的主用户组与用户名相同。若名称不同，请将 `chown` 命令中冒号后的 `[build_user]` 替换为实际主用户组名。

```bash
useradd -m [build_user]
mkdir -p [compile_path]
chown -R [build_user]:[build_user] [compile_path]
chmod 755 -R [compile_path]
```

> [!WARNING]注意
>
> 在隔离的 openEuler 单节点开发环境中，若多个用户需共用编译目录，可执行 `chmod -R 777 [compile_path]`。该命令允许所有本地用户修改目录中的文件。执行前，请确认该目录为本次编译的专用目录，且主机上的所有用户均可信。

## 2. 安装系统依赖

根据编译机的操作系统选择对应的安装步骤。安装系统依赖时使用 root 用户或具有相应 sudo 权限的用户。

### openEuler

#### 系统初始化（可选）

> [!WARNING]注意
>
> 以下命令仅适用于允许关闭安全服务的隔离测试环境。生产环境及共享主机请按安全策略配置 SELinux 和防火墙，放通所需端口。

如需关闭 SELinux 强制模式和防火墙，请以 root 用户执行以下命令。

```bash
setenforce 0
sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
systemctl stop firewalld
systemctl disable firewalld
```

`setenforce 0` 将当前 SELinux 模式切换为宽容模式。修改 `/etc/selinux/config` 会影响后续启动，`systemctl disable firewalld` 会取消防火墙服务的开机自启动。

#### 安装基础依赖

使用 yum 安装基础依赖。openEuler 24.03 LTS 的额外依赖和 CMake 安装步骤见本节的“openEuler 24.03 LTS 额外依赖”。

```bash
yum install -y libaio-devel openssl openssl-devel ndctl-devel unixODBC-devel unixODBC \
ncurses ncurses-devel libtirpc-devel expect ant bison iputils \
iproute wget make gcc gcc-c++ gdb gdb-gdbserver python3 python3-devel \
git net-tools perl rpm-build m4 tar automake byacc libtool lz4 lz4-devel patch xz flex numactl numactl-devel --skip-broken
```

`--skip-broken` 会跳过存在依赖冲突的软件包。请检查 yum 输出，补装未成功安装的依赖。lz4 版本应不低于 1.8.3。对于 20.03 和 22.03，可执行 `yum install -y cmake`。

#### openEuler 24.03 LTS 额外依赖

编译两节点安装包时，请安装以下依赖。单节点本地编译使用 `local_install.sh prepare` 安装这些依赖，无需重复安装。

```bash
yum install -y protobuf-c protobuf-c-devel \
           zlib zlib-devel \
           pcre2 pcre2-devel \
           libzstd libzstd-devel zstd \
           openssl openssl-devel openssl-libs
```

> [!WARNING]注意
>
> 在 openEuler 24.03 LTS 上编译两节点安装包时，yum 提供的 CMake 可能与第三方依赖库中的 GCC 运行库冲突。请勿直接使用 `yum install cmake` 安装 CMake。建议使用 GCC 10.3.0 或 10.3.1 编译安装 CMake。

以下以 aarch64 为例，请将示例中的用户名和路径替换为实际值。

1. 切换到编译用户并进入其家目录。示例中的 `user_name` 表示编译用户名。

   ```bash
   su user_name
   cd /home/user_name
   ```

2. 下载包含 GCC 的第三方依赖库。

   ```bash
   wget https://opengauss.obs.cn-south-1.myhuaweicloud.com/latest/binarylibs/gcc10.3/openGauss-third_party_binarylibs_openEuler_2403_arm.tar.gz
   ```

3. 解压第三方依赖库。

   ```bash
   tar -zxvf openGauss-third_party_binarylibs_openEuler_2403_arm.tar.gz
   ```

4. 下载 CMake 源码包。以下以 CMake 3.22.1 为例。

   ```bash
   wget https://github.com/Kitware/CMake/releases/download/v3.22.1/cmake-3.22.1.tar.gz
   ```

5. 解压源码包，进入源码目录，使用 GCC 10.3 编译并安装 CMake。

   ```bash
   # 解压
   tar -zxvf cmake-3.22.1.tar.gz
   cd cmake-3.22.1

   # 配置编译器
   export CC=/home/user_name/openGauss-third_party_binarylibs_openEuler_2403_arm/buildtools/gcc10.3/gcc/bin/gcc

   export CXX=/home/user_name/openGauss-third_party_binarylibs_openEuler_2403_arm/buildtools/gcc10.3/gcc/bin/g++

   export LD_LIBRARY_PATH=/home/user_name/openGauss-third_party_binarylibs_openEuler_2403_arm/buildtools/gcc10.3/isl/lib:$LD_LIBRARY_PATH

   export LD_LIBRARY_PATH=/home/user_name/openGauss-third_party_binarylibs_openEuler_2403_arm/buildtools/gcc10.3/mpfr/lib:$LD_LIBRARY_PATH

   export LD_LIBRARY_PATH=/home/user_name/openGauss-third_party_binarylibs_openEuler_2403_arm/buildtools/gcc10.3/gmp/lib:$LD_LIBRARY_PATH

   export LD_LIBRARY_PATH=/home/user_name/openGauss-third_party_binarylibs_openEuler_2403_arm/buildtools/gcc10.3/mpc/lib:$LD_LIBRARY_PATH

   export LD_LIBRARY_PATH=/home/user_name/openGauss-third_party_binarylibs_openEuler_2403_arm/buildtools/gcc10.3/gcc/lib64:$LD_LIBRARY_PATH

   # 配置
   ./bootstrap --prefix=/home/user_name/cmake-3.22.1 --parallel=$(nproc) --no-system-libs

   # 编译安装
   make -j $(nproc)
   make install

   # 验证
   /home/user_name/cmake-3.22.1/bin/cmake --version
   ```

6. 确认版本号后，在执行 oGRAC 编译的终端配置以下环境变量。切换用户或重新登录后，请再次检查 `command -v cmake` 指向的路径。

   ```bash
   export PATH=/home/user_name/cmake-3.22.1/bin:$PATH
   export LD_LIBRARY_PATH=/home/user_name/cmake-3.22.1/lib:$LD_LIBRARY_PATH
   ```

### Ubuntu 24.04 LTS x86_64

Ubuntu 的 `/bin/sh` 默认指向 `dash`。由于 oGRAC 构建和安装脚本使用 Bash 语法，请使用 `bash` 执行 `local_install.sh` 和 `build_ograc_rpm.sh`。

#### 检查 Apport 服务

请分别在 Ubuntu 24.04 LTS 编译机和目标主机上检查 Apport 服务。若在同一台主机上编译和安装，只需检查一次。

`ogracd` 进程异常退出时，Apport 收集崩溃信息可能延长进程退出时间，导致停止数据库时等待超时。请执行 `systemctl status apport` 检查服务状态。若提示 `Unit apport.service could not be found.`，表示系统未安装该服务，无需安装或执行停用操作。

若已安装 Apport 且系统管理策略允许停用该服务，请以 root 用户执行以下命令。

```bash
if systemctl cat apport.service >/dev/null 2>&1; then
    systemctl disable --now apport
fi
```

#### 安装编译依赖

```bash
sudo apt update
sudo apt install -y build-essential gcc g++ make cmake \
    libssl-dev openssl libncurses-dev libreadline-dev zlib1g-dev \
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

确认 lz4 版本不低于 1.8.3。构建 PCRE2 和 protobuf-c 时，`autoreconf` 依赖 `autoconf`、`automake` 和 `libtool`，分别提供 `autoconf`、`aclocal` 和 `libtoolize` 等工具。

构建 DSS 符号包时，请执行 `command -v file` 和 `file /bin/bash`，确认编译机已安装 `file`。缺少该工具可能导致符号包内容不完整。

仅运行安装包的目标节点无需单独安装 `file`。

## 3. 检查环境

```bash
git --version
gcc --version
cmake --version
bison --version
```

编译 `master` 分支时，CMake 版本不得低于 3.14.1。其他分支的最低要求见源码根目录下的 `CMakeLists.txt`。

使用 `master` 分支编译单节点或两节点版本时，Bison 版本不得低于 3.6.4。

- 单节点编译时，`local_install.sh prepare` 会检查并准备 Bison。
- 两节点编译时，若未安装 Bison 或版本过低，请在获取源码后进入源码根目录，执行 `sudo bash build/prepare_bison.sh`，再执行 `bison --version` 核对版本。

如果所用分支不包含 `build/prepare_bison.sh`，请跳过该脚本，按该分支的编译要求准备 Bison。

以编译用户[获取源码及第三方依赖库](./compiling_the_version.md)。
