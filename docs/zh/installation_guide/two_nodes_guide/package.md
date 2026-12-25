# 获取安装包

完成[集群安装准备](./preparation.md)后，为节点 0 和节点 1 准备同一安装包。如需自行构建，参见[两节点编译](./compiling_the_version_two_node.md)。以下操作均以 root 用户执行。

## 1. 准备安装目录

在两个节点上分别创建独立的安装包存放目录。为避免权限问题，请勿在 `/home` 或系统目录下下载、解压或安装两节点集群软件包。以下以 `/data/ograc` 为例。

```bash
mkdir -p /data/ograc
cd /data/ograc
```

若已获取安装包，请将同一安装包复制到两个节点的 `/data/ograc` 目录，并按“在两个节点解压安装包”中的步骤解压。Ubuntu 24.04 LTS 使用对应的 x86_64 两节点安装包。

## 2. 下载 openEuler 安装包（可选）

以下以 openEuler 上的 oGRAC 7.0.0 为例。安装其他版本时，请使用对应版本的安装包。

在目标节点上查询操作系统版本和 CPU 架构。

```bash
cat /etc/os-release
uname -m
```

根据查询结果选择一个安装包，下载后分发到两个节点的 `/data/ograc` 目录。各平台的适用范围见[集群安装准备](./preparation.md)。

| 系统和架构 | 安装包 |
| --- | --- |
| openEuler 20.03 / aarch64 | [openGauss-oGRAC-7.0.0-openEuler20.03-aarch64.tgz](https://opengauss.obs.cn-south-1.myhuaweicloud.com/7.0.0/openEuler20.03/arm/openGauss-oGRAC-7.0.0-openEuler20.03-aarch64.tgz) |
| openEuler 22.03 / aarch64 | [openGauss-oGRAC-7.0.0-openEuler22.03-aarch64.tgz](https://opengauss.obs.cn-south-1.myhuaweicloud.com/7.0.0/openEuler22.03/arm/openGauss-oGRAC-7.0.0-openEuler22.03-aarch64.tgz) |
| openEuler 24.03 / aarch64 | [openGauss-oGRAC-7.0.0-openEuler24.03-aarch64.tgz](https://opengauss.obs.cn-south-1.myhuaweicloud.com/7.0.0/openEuler24.03/arm/openGauss-oGRAC-7.0.0-openEuler24.03-aarch64.tgz) |
| openEuler 24.03 / x86_64 | [openGauss-oGRAC-7.0.0-openEuler24.03-x86_64.tgz](https://opengauss.obs.cn-south-1.myhuaweicloud.com/7.0.0/openEuler24.03/x86/openGauss-oGRAC-7.0.0-openEuler24.03-x86_64.tgz) |

以下以 openEuler 24.03（aarch64）为例。若已获取安装包，请跳过下载步骤。

```bash
cd /data/ograc
wget https://opengauss.obs.cn-south-1.myhuaweicloud.com/7.0.0/openEuler24.03/arm/openGauss-oGRAC-7.0.0-openEuler24.03-aarch64.tgz
```

## 3. 在两个节点解压安装包

在两个节点上分别执行以下命令。将 `[package_name].tgz` 替换为实际文件名。例如，使用上述安装包时，将 `[package_name].tgz` 替换为 `openGauss-oGRAC-7.0.0-openEuler24.03-aarch64.tgz`。

```bash
cd /data/ograc
tar -zxvf [package_name].tgz
chown -R root:root ograc_connector
```

根据安装环境设置解压目录的权限。Ubuntu 24.04 使用以下命令。

```bash
chmod -R 755 ograc_connector
```

> [!WARNING]注意
>
> 以下 openEuler 示例仅适用于隔离的测试环境。`777` 会允许所有本地用户修改安装脚本。请勿在生产环境或共享主机上使用该权限，安装脚本仅应由受信任的管理员修改。

```bash
chmod -R 777 ograc_connector
```

解压完成后，确认两个节点上均已生成 `/data/ograc/ograc_connector/action` 目录，再按[配置共享存储](./ograc_two_nodes_iscsi_setting.md)中的步骤配置并核验共享盘。
