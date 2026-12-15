# CMS SysSentry 故障检测

## 可获得性

本特性随 oGRAC 版本提供。

## 特性简介

oGRAC CMS 支持对接操作系统侧 SysSentry 故障事件通道，实现节点级异常的快速感知，并触发集群仲裁。

## 客户价值

- 相比仅依赖心跳超时，可更快感知 panic、reboot 等节点级故障，故障检测时间小于1秒。

## 特性描述

oGRAC 由 CMS 直接订阅 SysSentry 故障事件。当 `cms.ini` 中 `XALARM_NODE_MAP` 非空且映射合法时，CMS 启动 xalarm 事件线程，向 xalarmd 注册关键事件并阻塞获取告警。

### 支持的关键事件

| 事件 ID | 含义 |
| ------- | ---- 
| 1007 | Panic |
| 1009 | 带内内核重启（kernel reboot） |

### 节点映射

`XALARM_NODE_MAP` 用于将 SysSentry 上报的服务器 CNA 映射为 CMS 节点 ID，格式为：

```text
nodeId1:cna1;nodeId2:cna2
```

配置要求：

- 须覆盖集群全部节点，且 `nodeId`、`cna` 均不重复。
- `nodeId` 与 GCC 中节点编号一致；`cna` 与 OS / SysSentry 侧配置一致。
- 参数为空时不启 xalarm 事件线程，特性不生效；修改后需重启 CMS。

示例（2 节点，CNA 分别为 201、202）：

```ini
XALARM_NODE_MAP = 0:201;1:202
```

### 处置概要

1. OS SysSentry 检测到节点级故障，经 xalarmd 推送给订阅方。
2. 本机 CMS 解析事件与 CNA，映射到故障 `nodeId`。
3. 对 panic / reboot 类事件：通知本地数据库停止 UB SCN，再按当前 CMS 主从关系踢出故障节点、强制资源 offline，或由幸存节点选主后踢出。

## 特性增强

无。

## 特性约束

- 依赖满足灵衢总线协议的服务器及操作系统侧 SysSentry / xalarmd 能力。
- 需安装并启动 SysSentry、xalarmd，并开启目标故障事件检测（如 panic、kernel_reboot 相关插件）。
- 运行时正确配置 `XALARM_NODE_MAP` 并重启 CMS。
- 当前仅覆盖 CMS 定义的关键故障场景（1007 / 1009）；未配置映射或映射错误时事件无法关联到节点。

## 依赖关系

- 操作系统：SysSentry、xalarmd、libxalarm，以及灵衢可靠性等相关插件。
- oGRAC：多节点 CMS 集群；CMS 与数据库客户端接口（本地 xalarm 通知、资源 offline、节点踢出 / IOFENCE）。

## 使用指导

1. 在各节点安装并启动 SysSentry、xalarmd，按硬件与组网配置 CNA / 通信插件，开启目标事件检测。
2. 在各节点 `cms.ini` 配置相同语义的 `XALARM_NODE_MAP`。
3. 重启 CMS 使配置生效，确认 CMS 日志中 xalarm 注册成功且无映射校验错误。
4. 发生 panic、内核重启时，观察 CMS 是否快速感知并完成故障节点踢出与集群状态更新。

## 使用场景

- 节点发生 panic、内核重启异常时，需要尽快触发 CMS 隔离故障节点并推进集群重构。
