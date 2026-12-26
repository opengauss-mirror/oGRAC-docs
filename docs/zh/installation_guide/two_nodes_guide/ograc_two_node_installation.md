# 安装两节点集群

安装前，请依次完成[集群安装准备](./preparation.md)、[获取安装包](./package.md)和[配置共享存储](./ograc_two_nodes_iscsi_setting.md)。除非另有说明，以下操作均需在两个节点上分别以 root 用户执行。

## 1. 配置安装参数

### 修改配置文件

> [!WARNING]注意
>
> 安装程序需要读取 `config_params_lun.json`。两个节点的 `node_id` 不同，请分别配置并核对两个节点的参数。

进入 `action` 目录，编辑 `config_params_lun.json`。

```bash
cd /data/ograc/ograc_connector/action
vim config_params_lun.json
```

按以下要求核对配置。

1. 两节点的 `node_id` 必须分别设置为 `0` 和 `1`。
2. 在两个节点上配置 `cms_ip` 时，均按节点 0、节点 1 的顺序填写实际 IP 地址。
3. `dss_vg_list` 中 `vg1`、`vg2`、`vg3` 的设备路径应分别对应共享盘规划中的数据盘、Redo 盘和归档盘软链接；`gcc_home` 应对应 CM 仲裁盘软链接。
4. 根据部署规划设置 `module_config` 中的安装目录 `ograc_home`、数据目录 `data_root` 和数据库运行用户 `user`。两个节点的运行用户应保持一致。
5. 如端口与现有服务冲突，需调整对应端口；同一环境部署多套数据库时，`_SHM_KEY` 应使用不同值。
6. 对于内存较小的主机（如 DCS 虚拟机、内存小于 300 GB 的物理机），请将 `auto_tune` 设置为 `1`。
7. `redo_num × redo_size × 2` 应小于 Redo 盘大小。
8. 如需配置 Node VIP 或 SCAN VIP，请参见[VIP / SCAN 搭建指南](../../characteristic_description/vip_scan_description/vip_scan_setup_guide.md)。

以下为节点 0 的配置示例。配置节点 1 时，请将 `node_id` 设置为 `"1"`，并按上述要求核对其他参数。

```json
{
    "deploy_mode": "dss",
    "node_id": "0",
    "cms_ip": "xxx.xxx.xxx.xxx;xxx.xxx.xxx.xxx",
    "db_type": "1",
    "mes_ssl_switch": false,
    "MAX_ARCH_FILES_SIZE": "300G",
    "redo_num": "6",
    "redo_size": "5G",
    "auto_tune": "1",
    "dss_vg_list": {
        "vg1": "/dev/dss-disk1",
        "vg2": "/dev/dss-disk2",
        "vg3": "/dev/dss-disk3"
    },
    "ENABLE_PARA_LOG_FLUSH": false,
    "gcc_home": "/dev/gcc-disk",
    "cms_port": "14587",
    "dss_port": "1811",
    "ograc_port": "1611",
    "interconnect_port": "1601,1602",
    "_SHM_KEY": 17,
    "module_config": {
        "ograc_home": "/data/ograc_install/ograc",
        "data_root": "/data/ograc_install/dbdata",
        "user": "ograc"
    }
}
```

### 安装参数说明

| 参数 | 说明 |
| --- | --- |
| `deploy_mode` | 安装模式，当前应使用 `dss` 模式安装 |
| `node_id` | 节点序号，从 `0` 开始 |
| `cms_ip` | 业务网络与心跳网络未分离时，填写两个节点的主机 IP 地址 |
| `db_type` | 数据库标识，不建议修改 |
| `mes_ssl_switch` | MES 通信是否通过 SSL 加密 |
| `MAX_ARCH_FILES_SIZE` | 归档文件大小上限，建议不超过归档盘容量 |
| `redo_num` | Redo 文件数量 |
| `redo_size` | 单个 Redo 文件的大小。数据库首次启动时会通过 `dd` 清除盘中数据。该值过大会延长首次启动时间。 |
| `auto_tune` | 是否启用自适应参数配置。内存较小的主机建议启用。 |
| `dss_vg_list` | 分别对应数据盘、Redo 盘和归档盘盘符 |
| `ENABLE_PARA_LOG_FLUSH` | 是否启用 Redo 并行持久化，默认不启用。 |
| `gcc_home` | CM 仲裁盘盘符 |
| `cms_port` | CMS 端口，支持自定义 |
| `dss_port` | DSS 端口，支持自定义 |
| `ograc_port` | oGRAC 数据库端口，支持自定义 |
| `interconnect_port` | oGRAC 数据库节点间通信端口，支持自定义 |
| `_SHM_KEY` | 共享内存键值。在同一环境中部署多套数据库时，应为各数据库设置不同的值。 |
| `module_config` | `ograc_home` 指定安装根目录，`data_root` 指定数据目录，`user` 指定数据库运行用户。建议安装目录和数据目录使用相同的根目录。 |

如需启用 Node VIP 或 SCAN，可按需添加 `node_vip`、`vip_netmask`、`vip_nic`、`scan_name`、`scan_vip` 和 `scan_port`。默认不启用这些功能，配置方法见 [VIP / SCAN 搭建指南](../../characteristic_description/vip_scan_description/vip_scan_setup_guide.md)。

### 修改数据库兼容性（可选）

在两个节点的 `action/ograc/install_config.json` 文件中设置相同的数据库兼容性。如果文件不存在，请创建该文件。如果文件已存在，请仅修改 `DBCOMPATIBILITY` 字段，保留其他设置。

```bash
cd /data/ograc/ograc_connector/action
vim ograc/install_config.json
```

通过 `DBCOMPATIBILITY` 设置数据库兼容性，可选值为 `A`、`B`、`C`。以下以 `A` 为例。

```json
{
  "DBCOMPATIBILITY": "A"
}
```

### 使用部署技能安装集群（可选）

使用 AI 编程助手部署集群时，可通过技能 [ograc-deploy-two-node](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/skills/ograc-deploy-two-node/SKILL.md) 完成安装、启动和验证。如需手动安装，请直接执行第 2 节“安装并启动集群”。

向支持该技能的编程助手提供技能链接、两节点地址及登录方式、安装包路径、安装目录、四块共享盘路径和端口配置。请先检查节点间的 SSH 连接和磁盘权限，再执行安装。无需手动克隆仓库。以下为请求示例。

```text
请读取以下 skill，并按需获取其配套脚本和配置文件：
https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/skills/ograc-deploy-two-node/SKILL.md
使用已准备好的安装包，完成指定环境的 oGRAC 两节点安装。
先核对环境和磁盘权限，再依次安装节点 0、节点 1，完成启动和集群验证。
```

按技能说明通过环境变量提供密码，请勿将密码写入文档或日志。集群启动后，按[验证集群](./verify.md)中的步骤检查集群状态和跨节点读写功能，避免重复安装。

## 2. 安装并启动集群

### 安装节点

在节点 0 上依次完成预安装和安装。节点 0 安装成功后，在节点 1 上执行相同操作。

> [!NOTE]说明
>
> 以下命令以 openEuler（`/bin/sh` 指向 Bash）为例。在 Ubuntu 24.04 LTS 上，请将 `sh appctl.sh` 替换为 `bash appctl.sh`，其余参数保持不变。

**预安装**

> [!WARNING]注意
>
> 在 openEuler 上，若运行用户由预安装脚本创建，预安装前 udev 规则中的属主和属组尚未生效。为通过预安装的读写权限检查，需临时授予共享盘读写权限。以下命令允许所有本地用户读写设备，仅在确认四块盘均为本集群专用盘且环境允许时执行。若预安装失败，请立即恢复设备权限，排查故障后再重试。

```bash
chmod 0666 /dev/dss-disk1 /dev/dss-disk2 /dev/dss-disk3 /dev/gcc-disk
```

在当前节点上执行预安装命令。

```bash
cd /data/ograc/ograc_connector/action
sh appctl.sh pre_install config_params_lun.json
```

在 openEuler 上，预安装成功后，执行以下命令重新加载并触发 udev 规则，核验共享盘权限。

```bash
udevadm control --reload-rules
udevadm trigger --subsystem-match=block
ls -lL /dev/dss-disk1 /dev/dss-disk2 /dev/dss-disk3 /dev/gcc-disk
```

确认四块共享盘的属主和属组与 udev 规则一致（示例为 `ograc:ograc`），权限为 `brw-rw----`（`0660`）。在 Ubuntu 上，请确认数据库运行用户对四块共享盘均具有读写权限。若权限不符合要求，请按[配置共享存储](./ograc_two_nodes_iscsi_setting.md)中的“核验设备和权限”处理，确认权限正确后再执行安装。

**安装**

请在交互式终端中执行以下命令。安装过程中，按提示输入并确认数据库 `SYS` 用户的密码。两个节点必须设置相同的密码。密码应包含字母、数字和特殊符号，并满足安装程序的长度要求。

```bash
sh appctl.sh install config_params_lun.json
```

若节点 0 预安装或安装失败，请根据日志排查故障。在节点 0 安装成功前，不得安装节点 1。

### 启动节点

请先在节点 0 上执行以下命令。确认节点 0 启动完成后，再在节点 1 上执行相同的命令。

```bash
cd /data/ograc/ograc_connector/action
sh appctl.sh start
```

节点 0 首次启动时需要创建 Redo 文件和数据文件，耗时较长。节点 1 首次启动时无需创建这些文件。

两个节点启动后，参见[验证集群](./verify.md)。

## 3. 故障定位

安装或启动失败时，优先检查以下项目。

* `config_params_lun.json` 中的节点编号、IP、共享盘和路径是否与实际环境一致。
* 两个节点的时间是否同步，网络与端口是否互通。
* 两个节点上的共享盘 WWN 是否一致，软链接是否指向预期设备。
* `ograc_home` 下的 `log/deploy/` 和 `log/ograc/` 日志。

更多问题参见[安装阶段问题](../../troubleshooting/issues_during_the_installation_phase/index.md)。
