# RPM 安装

本节介绍如何在 Ubuntu 24.04 LTS（x86_64）上使用单节点 RPM 包安装 oGRAC。如需从源码编译后直接安装，参见[本地安装](./local_installation_on_a_single_node.md)。

如需自行构建 RPM 包，请按[单节点编译](../../compilation_guide/single_node_build.md)中的“编译准备”和“RPM 打包”依次完成操作。

## 1. 准备目标主机

确认目标主机满足[单节点安装准备](../requirements.md)。如果编译机和目标主机不同，请将 RPM 包复制到目标主机。以下操作由 root 用户在目标主机上执行。

按现场安全策略配置防火墙。仅在本地连接数据库时，无需为了安装额外对外开放数据库端口。

在目标主机上[检查 Apport 服务](../../compilation_guide/setting_up_the_compilation_environment.md#检查-apport-服务)。若编译机与目标主机为同一台主机，且已在编译前完成检查，可跳过此步骤。

安装运行依赖并检查兼容软链接。

```bash
apt-get update
apt-get install -y bash python3 rpm openssl \
    libaio1t64 libnuma1 liblz4-1
```

安装过程会调用 `openssl`，数据库启动时会加载 `libaio.so.1`。如果目标主机只提供 Ubuntu 24.04 的 `libaio.so.1t64`，需以 root 用户创建兼容软链接：

```bash
if [ -f /usr/lib/x86_64-linux-gnu/libaio.so.1t64 ] && [ ! -e /usr/lib/x86_64-linux-gnu/libaio.so.1 ]; then
    ln -s /usr/lib/x86_64-linux-gnu/libaio.so.1t64 /usr/lib/x86_64-linux-gnu/libaio.so.1
    ldconfig
fi
```

如果目标主机上已存在 `libaio.so.1`，请勿覆盖。在编译机上执行 `local_install.sh prepare` 时创建的软链接不会随 RPM 包复制到目标主机。

## 2. 配置 RPM 安装参数（可选）

安装程序从 `/opt/config_params_lun.json` 读取单节点 RPM 安装参数。两节点集群的 DSS 配置文件包含 `deploy_mode`、`dss_vg_list` 或 `gcc_home` 等字段，不能直接用于单节点 RPM 安装。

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
> 未配置 `SYS_PASSWORD` 时，安装程序使用默认密码。该默认值仅用于兼容现有安装流程。安装完成后，请立即修改数据库 `SYS` 用户密码。

安装前，建议创建配置文件，指定数据库运行用户、安装路径和密码。若 `/opt/config_params_lun.json` 已存在，请先核对文件内容，确认该文件用于本次单节点 RPM 安装。

```bash
touch /opt/config_params_lun.json
chmod 600 /opt/config_params_lun.json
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
* `SYS_PASSWORD` 用于设置数据库 `SYS` 用户的密码。密码长度应为 8～64 个字符，至少包含大写字母、小写字母、数字和特殊字符中的三类。仅可使用安装程序支持的字符。密码不能与 `OGDB_USER` 相同，也不能是 `OGDB_USER` 的倒序。请在安装前核对密码是否符合上述要求。

配置文件包含明文密码时，必须限制访问权限：

```bash
chmod 600 /opt/config_params_lun.json
```

请勿将真实密码提交至代码仓库。安装完成后，应清除配置文件中的明文密码，或按所在环境的安全规范妥善保管配置文件。

## 3. 安装并验证 RPM

### 安装 RPM 包

以 root 用户进入 RPM 包所在目录。以下命令以 1.0.0 的 Release 包为例，安装和重新安装时请使用实际文件名。安装成功后，按“验证安装结果”中的步骤检查数据库。

```bash
rpm -ivh ograc_all_in_one-1.0.0-00.release.x86_64.rpm
```

安装流程会校验配置、创建所需用户和目录、释放文件、安装并启动数据库。

**可选安装参数**

如需跳过 RPM 软件包依赖关系检查，可在安装时指定 `--nodeps`。

```bash
rpm -ivh --nodeps ograc_all_in_one-1.0.0-00.release.x86_64.rpm
```

> [!NOTE]说明
>
> * `--nodeps` 仅跳过 RPM 软件包依赖关系检查，不会安装缺失依赖。
> * `--nodeps` 不会跳过 JSON 格式、用户、用户组和路径等安装校验。
> * 在 Ubuntu 上构建的 RPM 已关闭自动依赖探测，通常不需要额外使用 `--nodeps`；使用前应确认目标主机的运行依赖已经满足。

**重新安装**

如果安装失败且 RPM 包已登记，请先排除故障，再执行以下命令重新安装。

```bash
rpm -ivh --replacepkgs ograc_all_in_one-1.0.0-00.release.x86_64.rpm
```

### 验证安装结果

查询已安装的 RPM 包。

```bash
rpm -q ograc_all_in_one
```

切换到数据库运行用户，检查数据库资源状态并连接数据库。示例使用默认用户名 `ograc`。如果修改了 `OGDB_USER`，请将 `ograc` 替换为实际用户名。

```bash
su - ograc
cms stat -res db
ogsql / as sysdba -q
```

连接成功后，在数据库命令终端执行以下 SQL 语句。

```sql
SELECT NAME, STATUS, OPEN_STATUS FROM DV_DATABASE;
```

能够查询到数据库状态，即表示安装和基本连接验证通过。

### 安装故障定位

安装失败时，请先查看 `OGDB_LOG_PATH` 指定的安装日志。默认日志路径如下。

```text
/home/ograc/logs/install.log
```

## 4. 开发调试（可选）

以下示例使用默认运行用户 `ograc`，自定义时请替换为 `OGDB_USER` 的实际值。使用 `gdb` 断点调试时，CM 可能因心跳超时误判数据库异常并终止进程。仅在调试环境中，可临时调整超时时间：

```bash
su - ograc
cms res -edit db -attr HB_TIMEOUT=100000000
cms res -edit db -attr CHECK_TIMEOUT=10000000
```

调试完成后应恢复默认配置。

## 5. 卸载 RPM 包（可选）

> [!WARNING]警告
>
> `rpm -e` 按进程名终止主机上的 `ogracd` 和 `cms` 进程，可能影响其他实例。该命令还会删除实际安装目录、数据目录、`/opt/ograc` 和 RPM 安装状态文件。禁止在同时运行其他 oGRAC 实例的共享主机上直接执行该命令。**卸载前必须核对影响范围。**

安装程序将 RPM 安装状态保存在 `/var/lib/ograc/ograc_all_in_one.json` 中。卸载程序根据该文件确定运行用户和清理路径。

以 root 用户执行以下命令。

```bash
rpm -e ograc_all_in_one
```

卸载程序会清理安装时写入用户 `.bashrc` 的环境变量，保留操作系统用户、用户组、用户家目录以及安装目录和数据目录以外的日志。
