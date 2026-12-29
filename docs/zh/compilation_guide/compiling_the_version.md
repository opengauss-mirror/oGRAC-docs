# 获取源码及第三方依赖库

## 1. 获取源码

按[搭建编译环境](./setting_up_the_compilation_environment.md)中的步骤配置编译机。`[compile_path]` 表示编译工作目录。若已获取目标版本的源码，请进入 `[compile_path]/oGRAC` 目录，按编译目标准备依赖。

### 克隆源码仓库

在 openEuler 或 Ubuntu 主机上，请以编译用户执行以下命令。若当前用户为 root，可执行 `su - [build_user]` 切换至编译用户。若在容器内编译，请继续使用容器内的 root 用户。

```bash
cd [compile_path]
git clone https://gitcode.com/opengauss/oGRAC.git
cd oGRAC
```

### 选择源码版本

根据目标版本和操作系统选择源码。使用仓库默认分支时，无需执行切换命令。

**openEuler**

如需编译指定分支的源码，请在源码根目录执行以下命令，将 `[branch_name]` 替换为目标分支名。

```bash
git checkout [branch_name]
```

**Ubuntu 24.04 LTS（x86_64）**

在 Ubuntu 24.04 上，请选择支持 apt 的源码分支（如 `master`），以便通过 `local_install.sh prepare` 安装依赖。可参考[提交 `30f81356`](https://gitcode.com/opengauss/oGRAC/tree/30f8135605ec6c776f23f60c32bd4fc637ecbc48) 的依赖安装脚本。

### 选择编译目标

- 单节点本地编译或 RPM 打包前，请按第 2 节的步骤准备依赖。
- 编译两节点安装包时，按第 3 节准备第三方依赖库，无需执行第 2 节的操作。

## 2. 单节点本地安装或 RPM 打包

以 root 用户进入 `[compile_path]/oGRAC/build` 目录。单节点 RPM 打包仅适用于 Ubuntu 24.04 LTS（x86_64）。

以下命令以 openEuler（`/bin/sh` 指向 Bash）为例。在 Ubuntu 24.04 LTS 上，请执行 `bash local_install.sh prepare`。

```bash
sh local_install.sh prepare
```

依赖安装完成后，请切换至编译用户。若在容器内安装，请继续以 root 用户执行后续操作。

在 Ubuntu 上，脚本通过 apt 依次安装依赖包并准备 Bison。若部分软件包安装失败，脚本会输出 `WARNING` 并继续执行。请根据告警信息补装缺失的软件包，确认依赖完整后再编译。

在 openEuler 24.03 上，如果自行安装了 CMake，请以编译用户执行 `cmake --version`，确认版本符合要求。

准备完成后，根据安装方式执行[单节点编译](./single_node_build.md)中的本地编译或 RPM 打包步骤。

## 3. 准备两节点编译所需的第三方依赖库

使用 `master` 分支编译两节点安装包时，请先按[检查环境](./setting_up_the_compilation_environment.md#3-检查环境)中的要求确认 Bison 版本。

选择与操作系统版本和 CPU 架构匹配的第三方依赖库，解压到 `oGRAC` 源码目录中。

### openEuler

解压后保留原目录名。编译脚本根据系统版本和 CPU 架构匹配目录。aarch64 架构对应的 `<arch>` 为 `arm`，x86_64 架构对应的 `<arch>` 为 `x86_64`。下表仅用于核对目录名，安装包的可用范围以相应版本的发布信息为准。

| 系统版本 | 解压后的目录名 |
| --- | --- |
| 20.03 | `openGauss-third_party_binarylibs_openEuler_<arch>` 或 `openGauss-third_party_binarylibs_openEuler_2003_<arch>` |
| 22.03 | `openGauss-third_party_binarylibs_openEuler_2203_<arch>` |
| 24.03 | `openGauss-third_party_binarylibs_openEuler_2403_<arch>` |

以下以 openEuler 24.03（aarch64）为例。以编译用户进入 `[compile_path]/oGRAC` 目录。若在编译 CMake 时已下载同一版本和架构的压缩包，可将该文件复制到当前目录，直接执行解压命令。

```bash
wget \
https://opengauss.obs.cn-south-1.myhuaweicloud.com/latest/binarylibs/gcc10.3/openGauss-third_party_binarylibs_openEuler_2403_arm.tar.gz

tar -zxf openGauss-third_party_binarylibs_openEuler_2403_arm.tar.gz
```

### Ubuntu 24.04 LTS x86_64

Ubuntu 24.04 LTS x86_64 使用 x86_64 架构的 `openGauss-third_party_binarylibs`。

以下命令以 x86_64 依赖包为例。请选择与源码版本匹配的依赖包。

```bash
cd [compile_path]/oGRAC

wget \
https://opengauss.obs.cn-south-1.myhuaweicloud.com/latest/binarylibs/gcc10.3/openGauss-third_party_binarylibs_openEuler_x86_64.tar.gz

tar -zxf openGauss-third_party_binarylibs_openEuler_x86_64.tar.gz
```

在非 openEuler 系统上，构建脚本检查目录名中的架构后缀，不严格匹配操作系统版本。x86_64 主机上的解压目录名应以 `_x86_64` 结尾，请勿使用 `_arm` 包。

### CentOS 7.6（x86_64）

若使用原有的 CentOS 7.6 依赖包，请确认依赖库与目标源码版本匹配。在 `[compile_path]/oGRAC` 目录下执行 `tar -zxf openGauss-third_party_binarylibs_Centos7.6_x86_64.tar.gz`，保留解压后的目录名。

### 后续操作

如果第三方依赖库未直接解压到 `oGRAC` 根目录，请在编译时通过 `--third-party-path <path>` 指定依赖库目录的父目录。该路径必须位于 `oGRAC` 目录内。

准备完成后，参见[两节点编译](../installation_guide/two_nodes_guide/compiling_the_version_two_node.md)。
