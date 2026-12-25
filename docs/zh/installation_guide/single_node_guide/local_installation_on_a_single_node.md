# 本地安装

单节点本地安装适用于功能验证、源码调试和开发联调，不适用于生产环境。单节点模式仅支持单实例运行，不提供 DMS、DSS 等分布式组件的功能，不支持多写，也不能直接扩展为两节点集群。

## 1. 安装前检查

确认主机满足[单节点安装准备](../requirements.md)中的要求。按[单节点编译](../../compilation_guide/single_node_build.md)中的“编译准备”和“本地编译”依次完成操作，确认已生成 `[compile_path]/oGRAC/oGRAC-DATABASE-*-64bit` 目录。`[compile_path]` 表示编译工作目录。

使用 openEuler 时，系统初始化步骤参见[搭建编译环境](../../compilation_guide/setting_up_the_compilation_environment.md)中的“系统初始化（可选）”。使用 Ubuntu 时，请按安全策略配置防火墙。

## 2. 安装数据库

> [!WARNING]注意
>
> 安装脚本在安装前按进程名终止主机上的 `ogracd` 和 `cms` 进程，并删除编译工作目录下的 `ograc_data/*`、指定用户的安装目录和数据目录以及 `/data/data/*`。清理操作可能影响其他实例。禁止在同时运行其他 oGRAC 实例的共享主机上直接执行该脚本。重复安装前必须核对受影响的进程和目录，并备份数据。

以 root 用户进入 `[compile_path]/oGRAC/build` 目录。将 `[user_name]` 替换为 oGRAC 专用的非 root 运行用户名。用户不存在时，安装脚本会创建该用户。

使用已有用户时，请在执行安装命令前确认其主用户组与用户名相同，家目录为 `/home/[user_name]`。安装脚本会递归修改该目录及其内容的属主和属组。请勿使用其他业务的运行用户。

> [!NOTE]说明
>
> 以下命令以 openEuler（`/bin/sh` 指向 Bash）为例。在 Ubuntu 24.04 LTS 上，请将 `sh local_install.sh` 替换为 `bash local_install.sh`，其余参数保持不变。

安装命令的参数说明如下。

- `-u`（`--user`）指定数据库运行用户，默认值为 `ogracdba`。
- `-c`（`--compatibility`）指定数据库兼容性，取值为 `A`、`B` 或 `C`，默认值为 `A`。如需指定兼容性，请在以下命令末尾追加相应参数，例如 `-c B`。

确认参数后，执行以下命令安装数据库。安装命令只需执行一次。

```bash
sh local_install.sh install -u [user_name]
```

`local_install.sh` 自动调用 `install.py` 初始化数据库，无需单独执行 `install.py`。安装日志文件为 `/home/[user_name]/logs/install.log`。若安装失败，请根据终端提示和安装日志排查故障。

## 3. 验证安装

切换到安装时指定的用户并连接数据库：

```bash
su - [user_name]
ogsql / as sysdba
```

进入数据库命令终端后，逐条执行以下 SQL 语句，验证基本读写功能。若 `install_check` 表已存在，请在以下语句中统一改用未占用的表名。若建表失败，请勿继续执行后续语句。

```sql
CREATE TABLE install_check(id INT);
INSERT INTO install_check VALUES(1);
COMMIT;
SELECT * FROM install_check;
DROP TABLE install_check;
```

查询返回 `1`，表示数据库基本读写功能正常。

### 手动启动数据库（可选）

若数据库已停止，请以数据库运行用户在操作系统命令行中执行以下命令启动数据库。

```bash
/home/[user_name]/install/bin/ogracd -D /home/[user_name]/data &
```

## 4. 开发调试（可选）

单节点模式默认包含集群管理组件 CM（Cluster Manager）。使用 `gdb` 进行断点调试时，CM 可能因心跳超时误判数据库异常并终止进程。仅在调试环境中，可执行以下命令临时调整超时时间。

```bash
su - [user_name]
cms res -edit db -attr HB_TIMEOUT=100000000
cms res -edit db -attr CHECK_TIMEOUT=10000000
```

调试完成后应恢复默认配置。

## 5. 卸载与清理（可选）

该操作会按进程名终止主机上的 `ogracd` 和 `cms` 进程，并删除编译工作目录下的 `ograc_data/*`、指定用户的安装和数据目录、`/data/data/*` 及相关环境变量。执行前必须确认没有其他实例受到影响，并备份需要保留的数据。

以 root 用户进入 `[compile_path]/oGRAC/build` 目录，将 `[user_name]` 替换为安装时指定的数据库运行用户名，执行以下命令。

```bash
sh local_install.sh clean -u [user_name]
```
