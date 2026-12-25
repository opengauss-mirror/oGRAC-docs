# 操作系统语言为中文导致安装时无法获取 NUMA 信息卡住

## 一、问题现象
安装单节点 oGRAC 数据库，执行安装命令时卡住：

```
sh local_install.sh install -u ograc_user
```

命令回显一直在刷屏 Instance startup in progress, please wait：

```
用户id=1000(ogracdba) 组id=1000(ogracdba) 组=1000(ogracdba)
Checking runner.
Checking parameters.
End check parameters.
Checking old install.
End check old install.
Checking kernel parameters.
Checking directory.
Checking integrity of run file...
Decompressing run file.
Setting user env.
Checking data dir and config file
Initialize db instance.
Creating database with dbcompatibility 'A'.
RUN_MODE set to ogracd_in_cluster and made persistent.
Starting cms...
cms has started
Starting ogracd...
Instance startup in progress, please wait.
Instance startup in progress, please wait.
Instance startup in progress, please wait.
Instance startup in progress, please wait.
Instance startup in progress, please wait.
Instance startup in progress, please wait.
Instance startup in progress, please wait.
Instance startup in progress, please wait.
Instance startup in progress, please wait.
```

## 二、定位方法
查看数据库日志，发现有一行报错：

```
ERROR>g_cpu_group_num init error, g_cpu_group_num is 0
INFO>begin to shutdown, mode abort
INFO>begin to pause all listener
```

可以看出安装命令回显第一行是中文，可能为中文语言环境。查看当前语言设置：

```
localectl status
```

会显示类似：

```
System Locale: LANG=zh_CN.UTF-8
```

说明为中文环境。

## 三、问题根因

操作系统语言为中文，安装脚本用 lscpu 命令获取 NUMA 相关信息时，识别不了中文信息，因此获取信息到的 NUMA node 数量为 0，无法进行下一步。

## 四、解决方法

当前暂不支持中文环境安装，可临时将系统环境切换为英文，然后执行命令安装：

```
export LANG=en_US.UTF-8
```

> [!NOTE]说明
>
> 上述 `export` 仅对当前 shell 会话及其子进程生效，退出会话即失效，且不会传递给 ssh 新建的会话，不会写入系统配置。
>
> * 单节点 `local_install.sh` 流程在同一会话内执行，`export` 即可满足要求。
> * 两节点 `appctl.sh` 流程中，脚本通过 ssh 到各节点执行，且 `storage_deploy/install.sh` 校验的是系统级 locale，需在每个节点执行 `localectl set-locale LANG=en_US.UTF-8` 修改系统级配置（重启后仍保留，安装完成后可按需改回）。
>
> 修改前可先确认 locale 数据已生成：`locale -a | grep -i en_US`；若不存在，需先执行 `localedef -c -f UTF-8 -i en_US en_US.UTF-8`，否则设置后仍会报 `cannot change locale`。
