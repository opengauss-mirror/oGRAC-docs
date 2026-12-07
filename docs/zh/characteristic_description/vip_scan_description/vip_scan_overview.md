# oGRAC Node VIP / SCAN VIP 特性说明

## 可获得性

本特性随 oGRAC 8.0.0-RC1 版本提供。

## 特性简介

oGRAC 提供两类浮动地址能力：

- **Node VIP**：每个数据库节点对应一个浮动 IP。正常时绑定在归属节点（home），节点故障时可漂移到幸存节点，home 恢复后可回切。
- **SCAN VIP**：集群统一入口（通常 1～3 个地址）。客户端通过 SCAN 名称或 SCAN VIP 访问 SCAN Listener；Listener 通过 `GET` / `REDIRECT` 将连接引导到 Node VIP。SCAN Listener 集成在 CMS 上，业务流量不经 CMS 代理。

## 客户价值

- 通过统一 SCAN 名称连接，节点状态变化对业务端无感知。
- 网络故障时 VIP 漂移到其他节点，业务可快速感知并发起重连。

## 特性描述

### Node VIP

- 支持每个节点配置 1 个 VIP。
- 当 VIP 所在网卡出现故障时，VIP 漂移到其他存活节点；网络恢复后可自动回切。

### SCAN VIP 与 Listener

- 集群支持配置 1～3 个 SCAN VIP。
- SCAN Listener 集成在 CMS 上，收到连接后进行转发；业务端收到转发后连接到对应的 Node VIP。
- SCAN Listener 到 Node VIP 的转发支持负载均衡策略设置。

## 特性约束

- SCAN 依赖 Node VIP：只配置 `scan_vip`、不配置 `node_vip` 时安装校验失败。
- `cms_ip`、`node_vip`、`scan_vip` 须同一子网（`vip_netmask`）；不支持 CMS 与 VIP / SCAN 分网段。
- Node VIP 漂移到非 home 时，不会在该节点库上增加对应 `LSNR_ADDR`（fail-fast：客户端更快失败并重试）。

## 依赖关系

- 多节点 CMS 集群与网卡 / IP 管理权限。
- DNS（可选）：配置 `scan_name` 时，客户端需能解析到 SCAN VIP 列表。
- 配套客户端：支持 `enableScanRedirect` 的 JDBC / ogconn（ogsql）/ ODBC。

## 相关文档

- 安装配置：[VIP / SCAN 搭建指南](./vip_scan_setup_guide.md)
- 运维与客户端：[VIP / SCAN 操作说明](./vip_scan_operations_guide.md)
- 两节点安装：[oGRAC 两节点部署指南](../../installation_guide/two_nodes_guide/ograc_two_node_installation.md)
