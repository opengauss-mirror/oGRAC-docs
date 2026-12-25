# 单节点安装准备

## 主机要求

| 项目 | 单节点 |
| --- | --- |
| 主机数量 | 1 台 |
| CPU | 按开发任务配置 |
| 可用内存 | 数据库可独占 16 GB |
| 本地磁盘可用空间 | 安装目录所在文件系统至少有 20580M 可用空间 |
| 数据存储 | 本地文件系统 |
| 系统语言 | 英文 |

## 操作系统要求

| 部署方式 | 操作系统及适用条件 |
| --- | --- |
| 本地安装 | 可选用 openEuler 或 Ubuntu。使用 Ubuntu 时，需采用 24.04 LTS 版本（x86_64）。 |
| RPM 安装 | 仅适用于 Ubuntu 24.04 LTS（x86_64）。 |
| 容器化安装 | 示例使用 openEuler 22.03 LTS（aarch64）镜像。宿主机需具备与镜像架构匹配的 Docker 环境。 |

## 安装方式

- [本地安装](./single_node_guide/local_installation_on_a_single_node.md)使用本机编译生成的安装目录。源码工作目录应位于 `/home/` 下。安装脚本将数据库软件和数据分别存放在 `/home/[user_name]/install` 和 `/home/[user_name]/data`，其中 `[user_name]` 为数据库运行用户名。
- [RPM 安装](./single_node_guide/ubuntu_installation_on_a_single_node.md)使用单节点 RPM 包，目标主机无需搭建编译环境。
- [容器化安装](./single_node_guide/containerized_single_node_installation.md)在容器内编译和安装数据库。
