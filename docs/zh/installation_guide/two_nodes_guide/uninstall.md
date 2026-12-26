# 卸载集群

> [!WARNING]警告
>
> 卸载操作会清理安装目录和共享存储中的数据库数据。卸载前请备份需要保留的数据。确认卸载后，以 root 用户执行以下操作。

## 1. 停止服务

> [!NOTE]说明
>
> 以下命令以 openEuler（`/bin/sh` 指向 Bash）为例。在 Ubuntu 24.04 LTS 上，请将 `sh appctl.sh` 替换为 `bash appctl.sh`，其余参数保持不变。

在两个节点上分别执行以下命令停止服务。

```bash
cd /data/ograc/ograc_connector/action
sh appctl.sh stop
```

## 2. 卸载数据库

两个节点的服务均已停止后，在两个节点上分别执行以下卸载命令。

```bash
sh appctl.sh uninstall override
```

卸载完成后，方可更换安装包或调整配置并重新安装。禁止直接覆盖正在运行的集群目录。
