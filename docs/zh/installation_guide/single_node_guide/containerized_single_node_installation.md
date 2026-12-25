# 容器化安装

本节介绍如何在 openEuler 22.03 LTS aarch64 容器中安装单节点 oGRAC。可在容器内编译源码，也可使用已有的单节点编译产物。该方式仅用于开发验证。宿主机需具备与镜像架构匹配的 Docker 环境，并满足[单节点安装准备](../requirements.md)中的内存和磁盘空间要求。

## 1. 在宿主机加载镜像

在宿主机上，以具有 Docker 操作权限的用户执行以下命令，并记录新加载镜像的 `IMAGE ID`。

```bash
wget https://repo.openeuler.org/openEuler-22.03-LTS/docker_img/aarch64/openEuler-docker.aarch64.tar.xz
docker load < ./openEuler-docker.aarch64.tar.xz
docker images
```

## 2. 创建并进入容器

> [!WARNING]注意
>
> 示例容器使用特权模式和宿主机网络，仅适用于隔离的开发环境。容器内的 `/home` 映射至宿主机目录，安装和清理操作会影响该目录中的数据。请挂载专用空目录，禁止挂载宿主机的整个 `/home` 目录。

将 `IMAGE_ID` 替换为镜像 ID，将 `/home/user_name/docker/data` 替换为专用目录。示例容器名为 `mirror_name`，共享内存上限设置为 128 GB，建议不低于此值。

```bash
docker run --name mirror_name -itd -v /home/user_name/docker/data:/home --privileged=true --network=host --shm-size=128g IMAGE_ID tail -f /dev/null
docker ps
docker exec -it mirror_name /bin/bash
```

## 3. 准备容器内的安装环境

在容器内以 root 用户创建并进入工作目录 `/home/build`。该目录对应宿主机挂载目录下的 `build` 子目录。

```bash
mkdir -p /home/build
cd /home/build
```

确认容器可以访问 yum 软件源后，根据安装方式选择以下一组命令。如需通过代理访问软件源或 GitCode，请在容器内配置相应的代理。

从源码编译时，请确认容器可以访问 GitCode，并安装编译依赖。

```bash
yum install -y git wget unzip vim lz4 lz4-devel patch xz flex unixODBC-devel unixODBC numactl numactl-devel cmake
```

编译前，请按[检查环境](../../compilation_guide/setting_up_the_compilation_environment.md#3-检查环境)中的要求核对 CMake 版本，并确认 lz4 版本不低于 1.8.3。

使用已有的单节点编译产物时，请安装运行依赖。

```bash
yum install -y wget git python3 python3-devel iputils iproute --skip-broken
```

## 4. 在容器内编译并安装

> [!WARNING]注意
>
> 安装脚本会清理旧进程和数据。执行前请确认容器及挂载目录中没有需要保留的实例或数据。

以下步骤均在容器内以 root 用户执行。引用文档中的编译用户为容器内的 root 用户，`[compile_path]` 为 `/home/build`。将 `[user_name]` 替换为数据库运行用户名。

在容器内编译源码时，请依次执行步骤 1～3。若使用已有的单节点编译产物，请按以下要求准备文件，然后执行步骤 3。

- 选用与容器操作系统和 CPU 架构匹配的[单节点本地编译产物](../../compilation_guide/single_node_build.md#本地编译)。两节点集群安装包不适用于此流程。
- 确认容器内的 `/home/build/oGRAC/build/local_install.sh` 与编译产物来自同一版本的源码。若缺少该脚本，请按[获取源码](../../compilation_guide/compiling_the_version.md#1-获取源码)中的步骤在 `/home/build` 下获取对应版本的源码。
- 将编译机上 `oGRAC` 源码根目录下完整的 `oGRAC-DATABASE-*-64bit` 目录复制到容器内的 `/home/build/oGRAC/` 下。若使用该目录的 tar 压缩包，请将其解压到同一位置。

1. **获取源码并准备依赖**。按[获取源码及第三方依赖库](../../compilation_guide/compiling_the_version.md)第 1 节获取源码，根据目标版本选择分支。进入 `/home/build/oGRAC/build` 目录后，执行该文档第 2 节的单节点准备命令。无需准备两节点第三方依赖库。
2. **编译源码**。在 `/home/build/oGRAC/build` 目录中，按[单节点编译](../../compilation_guide/single_node_build.md#本地编译)中的“本地编译”步骤编译源码。本示例使用 Debug 版本。确认 `/home/build/oGRAC` 下已生成 `oGRAC-DATABASE-*-64bit` 安装目录。
3. **安装数据库**。在 `/home/build/oGRAC/build` 目录下执行[本地安装](./local_installation_on_a_single_node.md#2-安装数据库)中的安装命令。安装完成后，在容器内按“验证安装”中的步骤验证数据库连接。

## 5. 验证安装

在容器内切换到数据库运行用户并连接数据库。将 `user_name` 替换为安装时指定的用户名。

```bash
su - user_name
ogsql / as sysdba
```

连接成功后，执行以下 SQL 语句。

```sql
SELECT 1;
```

查询返回 `1`，表示数据库连接和 SQL 执行正常。
