# oGRAC VIP / SCAN 搭建指南

## 1. 文档说明

本文说明如何在 oGRAC 安装阶段启用 Node VIP 与 SCAN VIP。

配套文档：

- 特性概述：[Node VIP / SCAN VIP 特性说明](./vip_scan_overview.md)
- 运维与客户端：[VIP / SCAN 操作说明](./vip_scan_operations_guide.md)
- 基础安装：[oGRAC 两节点部署指南](../../installation_guide/two_nodes_guide/ograc_two_node_installation.md)

## 2. 部署入参（`config_params_lun.json`）

在基础安装参数之外，按需增加下列**可选**字段。多值用英文分号 `;` 分隔。

| 参数 | 默认 / 说明 | 生效 | 作用 |
| --- | --- | --- | --- |
| `node_vip` | 每节点一个 IP，个数须等于 `cms_ip` | 安装 | Node VIP 地址表 |
| `vip_netmask` | 空则按 `24` | 安装 | 前缀长度 / 掩码 |
| `vip_nic` | 空则按持有 `cms_ip` 的网卡自动探测（优先 bond） | 安装 | VIP 绑定网卡 |
| `scan_vip` | 1～3 个 IP | 安装 | SCAN VIP 地址表 |
| `scan_name` | 空允许；作为 DNS 域名 | 安装 | SCAN DNS 名 |
| `scan_port` | 空则同 `ograc_port` | 安装 | SCAN Listener 端口 |

## 3. 合法配置组合

| 组合 | `node_vip` | `scan_vip` | 效果 |
| --- | --- | --- | --- |
| 都不开（默认） | 不写或空 | 不写或空 | 不生成 VIP / SCAN 资源 |
| 仅 Node VIP | 必填 | 不写或空 | 只启用节点 VIP |
| Node VIP + SCAN | 必填 | 必填（1～3 个） | 同时启用 VIP 与 SCAN |

非法：只配 `scan_vip`、不配 `node_vip` → 安装预检报错（`scan_vip requires node_vip`）。

## 4. 参数约束与示例

### 4.1 参数约束

安装预检与 CMS 启动写资源时会校验：

- `node_vip` 个数 = `cms_ip` 个数；地址唯一，且不与 `cms_ip` 冲突；与对应 `cms_ip` 同网段（`vip_netmask`）。
- `scan_vip` 个数为 1～3；地址唯一，不与 `cms_ip` / `node_vip` 冲突；与 `cms_ip` 同网段。
- `scan_name` 非空时须符合 DNS 域名规范。
- `scan_port` 须在 `1024`～`65535`。
- `vip_nic` 若填写，写配置时会检查网卡是否存在；为空则按 `cms_ip` 自动探测。

### 4.2 配置示例

两节点 + Node VIP 示例：

```json
{
    "deploy_mode": "dss",
    "node_id": "0",
    "cms_ip": "xxx.xxx.xxx.xxx;xxx.xxx.xxx.xxx",
    "node_vip": "xxx.xxx.xxx.xxx;xxx.xxx.xxx.xxx",
    "vip_netmask": "24",
    "vip_nic": "",
    "db_type": "1",
    "mes_ssl_switch": false,
    "MAX_ARCH_FILES_SIZE": "300G",
    "redo_num": "6",
    "redo_size": "5G",
    "ENABLE_PARA_LOG_FLUSH": false,
    "auto_tune": "1",
    "dss_vg_list": {
        "vg1": "/dev/dss-disk1",
        "vg2": "/dev/dss-disk2",
        "vg3": "/dev/dss-disk3"
    },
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

两节点 + Node VIP + 3 个 SCAN VIP 示例：

```json
{
    "deploy_mode": "dss",
    "node_id": "0",
    "cms_ip": "xxx.xxx.xxx.xxx;xxx.xxx.xxx.xxx",
    "node_vip": "xxx.xxx.xxx.xxx;xxx.xxx.xxx.xxx",
    "vip_netmask": "24",
    "vip_nic": "",
    "scan_name": "ograc-scan.example.com",
    "scan_vip": "xxx.xxx.xxx.xxx;xxx.xxx.xxx.xxx;xxx.xxx.xxx.xxx",
    "scan_port": "1611",
    "db_type": "1",
    "mes_ssl_switch": false,
    "MAX_ARCH_FILES_SIZE": "300G",
    "redo_num": "6",
    "redo_size": "5G",
    "ENABLE_PARA_LOG_FLUSH": false,
    "auto_tune": "1",
    "dss_vg_list": {
        "vg1": "/dev/dss-disk1",
        "vg2": "/dev/dss-disk2",
        "vg3": "/dev/dss-disk3"
    },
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

### 4.3 DNS 配置

若配置了 `scan_name`，请在 DNS 中将该名称解析到全部 SCAN VIP。客户端开启 `enableScanRedirect` 后会对解析结果做展开与探测。

## 5. 安装

### 5.1 安装步骤

除在 `config_params_lun.json` 中按上文追加 VIP / SCAN 相关配置外，其余安装步骤与两节点部署相同，请参见 [oGRAC 两节点部署指南](../../installation_guide/two_nodes_guide/ograc_two_node_installation.md)。

### 5.2 安装后验证

```shell
cms stat
cms vip -status
cms scan -status
```

确认 VIP / SCAN 资源状态为 `ONLINE`。客户端连通与运维操作见 [VIP / SCAN 操作说明](./vip_scan_operations_guide.md)。
