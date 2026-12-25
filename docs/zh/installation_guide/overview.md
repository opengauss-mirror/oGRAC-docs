# 安装概述

oGRAC 支持单节点部署和两节点集群部署。

## 单节点部署

单节点使用本地文件系统存储数据，适用于开发、调试和功能验证。单节点不支持多写，也不支持直接扩展为两节点集群。

安装前，请确认主机满足[单节点安装准备](./requirements.md)中的要求。根据使用环境选择[本地安装](./single_node_guide/local_installation_on_a_single_node.md)、[RPM 安装](./single_node_guide/ubuntu_installation_on_a_single_node.md)或[容器化安装](./single_node_guide/containerized_single_node_installation.md)。

## 两节点集群部署

两节点集群使用共享存储，支持跨节点读写。两个节点必须使用同一安装包，并访问同一组共享盘。单节点 RPM 包不能用于两节点集群。

部署前，请按[集群安装准备](./two_nodes_guide/preparation.md)中的要求配置两个节点。安装包的获取方式见[获取安装包](./two_nodes_guide/package.md)。

## 安装故障排查

单节点或两节点集群安装失败时，请根据故障现象参见[安装阶段问题](../troubleshooting/issues_during_the_installation_phase/index.md)。
