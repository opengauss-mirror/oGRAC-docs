# Prometheus 监控组件安装部署

本文介绍 oGRAC 监控配套组件的安装与验证，适用于 Linux 主机。oGRAC Exporter 的数据库账号、JAR、查询配置和启动方式见 [oGRAC Prometheus Exporter 使用说明](ograc_prometheus_exporter_instructions.md)。已有监控平台时，可直接使用现有组件，仅补充抓取任务和看板，不要覆盖已有配置。

## 1. 按需求选择组件

| 需求 | 安装组件 | 部署位置 | 操作入口 |
| --- | --- | --- | --- |
| 收集、存储数据库指标 | oGRAC Exporter、Prometheus | Exporter 能连接数据库即可；Prometheus 部署在监控服务器 | Exporter 使用说明、第 5 节 |
| 查看数据库图形看板 | Grafana | 监控服务器或独立服务器 | 第 6 节 |
| 查看 CPU、内存、网络等主机指标 | node_exporter | 每台被监控的数据库主机 | 第 3 节 |
| 查看 LUN 存在性 | node_exporter 的 textfile collector、LUN 脚本 | 每台需检查 LUN 的主机 | 第 3 节、Exporter 使用说明“主机与 LUN 指标” |
| 接收短期批处理任务主动推送的指标 | Pushgateway | 能被任务和 Prometheus 访问的服务器 | 第 4 节，可跳过 |

数据库和普通主机监控不依赖 Pushgateway。一个 oGRAC Exporter 可以监控多个数据库目标，不要求每个数据库节点都启动一个 Exporter。


部署顺序：先按 Exporter 使用说明启动数据库采集，再按需安装 node_exporter 和 Pushgateway；准备好所有抓取地址后，统一配置并启动 Prometheus，最后配置 Grafana 数据源和看板。仅监控数据库时，可跳过第 3、4 节。

Exporter 的运行参数与采集 SQL 分开维护：三个可配置运行参数统一放在 `multi-target.json` 顶层，`config.json` 负责 SQL 查询；队列容量固定为 128，刷新等待固定为 10 秒。参数范围见 [Exporter 运行参数说明](ograc_prometheus_exporter_instructions.md#54-高级配置并发超时与参数优先级)，旧部署更换 JAR 前先按 [旧配置迁移](ograc_prometheus_exporter_instructions.md#542-旧配置迁移) 整理配置。

## 2. 安装前准备

### 2.1 软件包与架构

先执行 `uname -m` 检查安装主机架构：`x86_64` 通常对应下载项 `linux-amd64`，`aarch64` 对应 `linux-arm64`。分别为各主机准备匹配架构的软件包。

- Prometheus、node_exporter、Pushgateway：从 [Prometheus 官方下载页](https://prometheus.io/download/) 选择现场认可的稳定版本，核对发布页的 SHA256。
- Grafana：从 [Grafana 下载页](https://grafana.com/grafana/download) 选择与现场操作系统、架构和看板兼容的版本。RPM 安装方法参见 [Grafana 官方安装说明](https://grafana.com/docs/grafana/latest/setup-grafana/installation/redhat-rhel-fedora/)。

本文不固定第三方组件版本。使用发布说明中确认过的兼容版本，并记录实际安装版本；不要直接沿用旧部署记录中的安装包名。离线环境先下载软件包和依赖，再传至对应主机。

下面使用 `/opt/ograc-monitoring` 保存二进制组件。创建目录、安装软件和配置系统服务需要管理员权限；运行账号须能读取配置、写入数据和日志目录。

### 2.2 网络与端口

| 访问方 | 目标 | 默认端口 |
| --- | --- | --- |
| Prometheus | oGRAC Exporter | 9853 |
| Prometheus | 各数据库主机的 node_exporter | 9100 |
| Grafana | Prometheus | 9090 |
| 浏览器 | Grafana | 3000 |
| 批处理任务、Prometheus | Pushgateway（可选） | 9091 |

Exporter 到数据库的 JDBC 网络要求见 Exporter 使用说明。表中均为默认端口；修改监听端口后，所有访问该服务的地址也要同步修改。按实际方向开放访问，监控接口部署在受控网络内。

本文使用以下文档专用示例 IP，部署时必须替换为实际可达的地址：

| 主机 | 示例 IP | 部署组件 |
| --- | --- | --- |
| 数据库节点 0 | `192.0.2.10` | oGRAC 数据库、node_exporter |
| 数据库节点 1 | `192.0.2.11` | oGRAC 数据库、node_exporter、oGRAC Exporter |
| 监控服务器 | `192.0.2.20` | Prometheus、Grafana、可选 Pushgateway |

示例仅在节点 1 启动一个 Exporter，通过多目标配置采集两个数据库节点。若 Exporter 部署在其他机器，两条数据库抓取目标都应改为该机器的地址；node_exporter 仍填写各数据库主机地址。Grafana 数据源地址由 Grafana 服务端访问，不是由用户浏览器访问。

## 3. 安装 node_exporter

### 3.1 步骤一：准备软件包

以下操作在每台需要主机指标的数据库节点执行。选择对应架构的软件包：

```bash
NODE_EXPORTER_PACKAGE=/path/to/node_exporter-VERSION.linux-ARCH.tar.gz
```

将变量值替换为已上传的软件包绝对路径。本章各步骤在同一终端依次执行，两个数据库节点均需完成。

### 3.2 步骤二：解压并检查版本

```bash
mkdir -p /opt/ograc-monitoring/node_exporter
tar -xzf "$NODE_EXPORTER_PACKAGE" -C /opt/ograc-monitoring/node_exporter --strip-components=1
cd /opt/ograc-monitoring/node_exporter
./node_exporter --version
```

版本信息应正常输出；出现 `Exec format error` 时，重新核对软件包架构。

### 3.3 步骤三：准备 LUN 采集目录（可选）

只监控 CPU、内存和网络时跳过本步骤。需要 LUN 指标时，创建允许采集脚本写入、node_exporter 读取的目录：

```bash
mkdir -p /var/lib/node_exporter/textfile_collector
```

### 3.4 步骤四：启动服务

以下两种方式只选择一种。已有进程先按第 7 节停止，不要同时启动两个占用 9100 端口的进程。

不采集 LUN 指标时：

```bash
cd /opt/ograc-monitoring/node_exporter
nohup ./node_exporter --web.listen-address=:9100 > node_exporter.log 2>&1 &
```

需要 LUN 指标时：

```bash
cd /opt/ograc-monitoring/node_exporter
nohup ./node_exporter --web.listen-address=:9100 \
  --collector.textfile.directory=/var/lib/node_exporter/textfile_collector \
  > node_exporter.log 2>&1 &
```

### 3.5 步骤五：验证指标并配置 LUN 任务

```bash
curl -fsS http://127.0.0.1:9100/metrics | grep '^node_memory_MemTotal_bytes'
tail -n 50 /opt/ograc-monitoring/node_exporter/node_exporter.log
```

正常时返回 `node_memory_MemTotal_bytes` 数值，且日志没有启动失败信息。

需要 LUN 指标时，再按 [Exporter 使用说明](ograc_prometheus_exporter_instructions.md#9-主机与-lun-指标) 配置脚本和定时任务，并确认 `.prom` 文件生成。仅指定 textfile 目录不会自动生成 LUN 数据。node_exporter 的基本采集方式参见 [官方主机监控指南](https://prometheus.io/docs/guides/node-exporter/)。

确认本机指标接口正常后，记录主机地址和主机标识（如 `host_a`），在第 5 节统一配置 Prometheus 抓取。此时无需提前启动 Prometheus。

## 4. 安装 Pushgateway（仅短期任务需要）

仅在已有批处理任务需要主动推送指标时安装。CPU、内存、网络使用 node_exporter；LUN 使用 textfile collector，无需安装旧部署记录中的自定义采集脚本。

### 4.1 步骤一：准备软件包

在监控服务器上准备对应架构的软件包，在同一终端依次执行下列步骤：

```bash
PUSHGATEWAY_PACKAGE=/path/to/pushgateway-VERSION.linux-ARCH.tar.gz
```

将变量值替换为软件包实际路径。

### 4.2 步骤二：解压并检查版本

```bash
mkdir -p /opt/ograc-monitoring/pushgateway
tar -xzf "$PUSHGATEWAY_PACKAGE" -C /opt/ograc-monitoring/pushgateway --strip-components=1
cd /opt/ograc-monitoring/pushgateway
./pushgateway --version
```

### 4.3 步骤三：启动服务

```bash
cd /opt/ograc-monitoring/pushgateway
nohup ./pushgateway --web.listen-address=:9091 > pushgateway.log 2>&1 &
```

### 4.4 步骤四：验证服务

```bash
curl -fsS http://127.0.0.1:9091/metrics | head
tail -n 50 /opt/ograc-monitoring/pushgateway/pushgateway.log
```

接口应返回 Prometheus 文本格式的指标，日志没有端口占用等启动失败信息。

确认服务启动后，记录地址，在第 5 节统一接入 Prometheus。还需由任务推送指标并管理失效分组的清理；仅启动 Pushgateway 不会自动采集数据库或主机指标。使用边界见 [Pushgateway 官方说明](https://github.com/prometheus/pushgateway)。

## 5. 安装与配置 Prometheus

此时应已完成所需采集组件的安装。先确认 Exporter、node_exporter 和可选 Pushgateway 的指标接口可访问，再一次性配置所需任务并启动 Prometheus。

### 5.1 步骤一：准备软件包

将软件包传至监控服务器。下面以文件名变量表示所选版本，将变量值替换为实际文件名：

```bash
PROMETHEUS_PACKAGE=/path/to/prometheus-VERSION.linux-ARCH.tar.gz
```

将变量值替换为实际文件路径，后续步骤在同一终端依次执行。

### 5.2 步骤二：解压并检查版本

```bash
mkdir -p /opt/ograc-monitoring/prometheus
tar -xzf "$PROMETHEUS_PACKAGE" -C /opt/ograc-monitoring/prometheus --strip-components=1
cd /opt/ograc-monitoring/prometheus
./prometheus --version
./promtool --version
```

首次安装使用空目录。升级已有服务前，应停止服务并备份配置、数据，按所选版本的升级说明操作，不要直接覆盖运行中的目录。

### 5.3 步骤三：配置抓取任务

新建或编辑 `/opt/ograc-monitoring/prometheus/prometheus.yml`。以下示例包含自监控、同一集群两个数据库节点及两台主机的抓取任务。未安装 node_exporter 时，删除 `node_exporter` 任务；没有短期任务指标推送需求时，不添加后文的 Pushgateway 任务。替换所有示例 IP，并确认数据库目标 ID 与实际 JSON 配置一致，再进行校验。

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: ograc
    relabel_configs:
      - source_labels: [exporter_target_id]
        regex: "(.+)"
        target_label: __metrics_path__
        replacement: "/metrics/$1"
    static_configs:
      - targets: ["192.0.2.11:9853"]
        labels:
          instance: ograc_a
          exporter_target_id: cluster_a_db1
          host_id: host_a
      - targets: ["192.0.2.11:9853"]
        labels:
          instance: ograc_b
          exporter_target_id: cluster_b_db1
          host_id: host_b

  - job_name: node_exporter
    static_configs:
      - targets: ["192.0.2.10:9100"]
        labels:
          instance: node_a
          host_id: host_a
      - targets: ["192.0.2.11:9100"]
        labels:
          instance: node_b
          host_id: host_b
```

- `ograc` 任务中两条 `targets` 都是 `192.0.2.11:9853`，因为共用节点 1 上的 Exporter；这不是重复采集，两条路径分别选择不同数据库目标。
- `exporter_target_id` 必须与 `multi-target.json` 的 `targets[].id` 相同，示例中两个目标 ID 分别为 `cluster_a_db1`、`cluster_b_db1`，与 Exporter 使用说明及配置模板一致，请求路径分别为 `/metrics/cluster_a_db1`、`/metrics/cluster_b_db1`。这两个 ID 是自定义标识，不表示必须属于不同集群；本例将它们分别连接到同一集群的节点 0 和节点 1。
- `instance` 是看板中显示的数据库实例名，每个数据库目标应唯一。
- `host_id` 是数据库实际所在主机的标识。需要看板联动主机指标时，在 node_exporter 任务中配置相同值；它与 Exporter 所在主机无关。

数据库和对应 node_exporter 的 `host_id` 必须相同。不同主机使用不同值；同一主机上的多个数据库可以共用。`host_id` 由 Prometheus 添加，无需写入 `multi-target.json`，也不会从 `hostname` 自动生成。

node_exporter 直接抓取 `/metrics`，不配置 `exporter_target_id`；数据库多目标任务用该标签选择 `/metrics/<id>`。

若第 4 节已安装 Pushgateway，再向同一个 `scrape_configs` 列表追加以下任务；未安装时不要添加：

```yaml
  - job_name: pushgateway
    honor_labels: true
    static_configs:
      - targets: ["192.0.2.20:9091"]
```

不要将 `scrape_configs` 重复添加为两个 YAML 顶层键。合入已有配置时，只往现有列表追加任务；同名任务应合并。

### 5.4 步骤四：校验配置

在 Prometheus 安装目录执行：

```bash
cd /opt/ograc-monitoring/prometheus
./promtool check config prometheus.yml
```

校验成功后再执行下一步；若提示 YAML 格式或任务定义错误，修正并重新校验。

### 5.5 步骤五：启动服务

```bash
cd /opt/ograc-monitoring/prometheus
nohup ./prometheus \
  --config.file=/opt/ograc-monitoring/prometheus/prometheus.yml \
  --storage.tsdb.path=/opt/ograc-monitoring/prometheus/data \
  --web.listen-address=:9090 > prometheus.log 2>&1 &
```

### 5.6 步骤六：验证服务和抓取结果

先检查本机就绪接口与日志：

```bash
curl -fsS http://127.0.0.1:9090/-/ready
tail -n 50 /opt/ograc-monitoring/prometheus/prometheus.log
```

在浏览器访问 `http://192.0.2.20:9090/targets`，确认 `ograc` 目标为 UP；在查询页面执行 `up{job="ograc"}`，两个数据库目标的结果均应为 1。这只证明 HTTP 抓取正常，还需检查 `ograc_db_up` 和 `ograc_query_success`，判断数据库采集是否成功。

端口冲突时，先确认占用服务，再选择空闲端口，例如把启动参数改为 `--web.listen-address=:9099`。同时修改自监控的 `localhost:9090`、Grafana 数据源地址和验证 URL；仅修改 YAML 中的目标端口不会改变 Prometheus 的监听端口。启动方式参见 [Prometheus 官方入门说明](https://prometheus.io/docs/prometheus/latest/getting_started/)。


安装 node_exporter 后，还应查询以下指标，确认主机抓取成功且两侧标签一致：

```promql
up{job="node_exporter"}
up{job="ograc", instance="ograc_a"}
node_memory_MemTotal_bytes{job="node_exporter", host_id="host_a"}
```

数据库面板正常而主机曲线中断时，先检查两侧 `host_id`。新增标签不会补写历史数据，使用最近 5 分钟验证。后续修改抓取配置时，按第 7 节校验并重载。

## 6. 安装 Grafana 并导入看板

### 6.1 步骤一：准备安装包

以下以支持 RPM 和 systemd 的 Linux 主机为例。下载匹配架构的 Grafana RPM 后，在监控服务器执行：

```bash
GRAFANA_PACKAGE=/path/to/grafana-VERSION.ARCH.rpm
```

将变量值替换为软件包实际路径，后续安装命令在同一终端执行。

### 6.2 步骤二：安装软件

```bash
sudo yum install -y "$GRAFANA_PACKAGE"
```

使用 DNF 的系统可将安装命令替换为 `sudo dnf install -y "$GRAFANA_PACKAGE"`。离线环境需同时准备依赖；不要通过跳过依赖检查强行安装。非 RPM 系统按所用版本的官方安装说明操作。

### 6.3 步骤三：启动服务并设置开机启动

```bash
sudo systemctl enable --now grafana-server
sudo systemctl status grafana-server
```

状态应为 `active (running)`。若启动失败，先查看下一步的日志，不要重复安装。

### 6.4 步骤四：验证服务并登录

```bash
sudo journalctl -u grafana-server -n 50 --no-pager
curl -fsS http://127.0.0.1:3000/api/health
```

浏览器访问 `http://192.0.2.20:3000`，使用部署时设置的管理员账号登录；首次登录按页面要求设置密码。不要将实际登录凭据写入使用文档。

### 6.5 步骤五：配置 Prometheus 数据源

1. 打开数据源管理页面，新增 Prometheus 数据源。不同 Grafana 版本的菜单名称可能不同。
2. 将数据源名称设置为 `prometheus-ograc`，URL 填 Grafana 服务端实际可达的 Prometheus 地址，例如 `http://192.0.2.20:9090`；Prometheus 改端口后这里也要修改。
3. 保存并测试连接。Grafana 与 Prometheus 不在同一机器或网络命名空间时，不要填 `localhost`。

数据源连接测试通过后，再导入看板。

### 6.6 步骤六：导入看板

打开看板导入页面，上传同版本 `config/grafana/detail.json`。需要独立主机看板时，再导入 `config/grafana/node.json`。这些文件来自 `oGRAC-common-tools/tools/oGRAC-prometheus-exporter` 项目目录或对应发布附件。

### 6.7 步骤七：验证看板数据

选择数据库实例和最近 5 分钟，确认数据库指标可见；部署 node_exporter 后，再核对 CPU、内存和网络面板。切换到另一个数据库实例，检查显示的主机数据是否与对应节点一致。

数据库主看板中的主机面板通过 `host_id` 联动，不要求数据库与 node_exporter 的 `instance` 同名。看板的实例与数据源要求详见 [Exporter 使用说明的 Grafana 接入章节](ograc_prometheus_exporter_instructions.md#8-grafana-接入)。

## 7. 配置生效、启停与日志

二进制启动示例使用 `nohup`，不会自动配置开机启动。正式部署可按现场规范交给 systemd：使用绝对路径设置 `ExecStart`、指定运行账号及工作目录、确保数据目录可写，并设置适当的重启策略。已由 systemd 管理的服务不要再用 `nohup` 启动第二份。

- Grafana RPM 服务：使用 `systemctl start/stop/restart/status grafana-server`；日志通过 `journalctl -u grafana-server` 查看。
- Prometheus：修改配置后先用 `promtool check config` 校验，再向已核对的对应进程发送 SIGHUP。服务单元配置了 `ExecReload` 时也可使用 `systemctl reload`。
- node_exporter、Pushgateway：修改启动参数后需重启相应进程。

先定位进程并核对完整启动参数：

```bash
ps -eo pid,args | grep '[p]rometheus.*--config.file'
```

确认 PID 后，使用 `kill -HUP 实际PID` 重载对应配置。停止手工启动的组件时，对已核对的 PID 发送 SIGTERM，例如 `kill -TERM 实际PID`，等待退出后再启动。不要使用宽泛的进程名批量停止其他实例。

特别注意实际进程的 `--config.file`：如果运行的是 `all-prometheus.yml`，就应编辑和校验该文件，而不是另一个 `prometheus.yml`。Prometheus 的 HTTP 重载接口需要额外启用，本文不依赖该接口。oGRAC Exporter 自己的重载方式见其使用说明，不能用来重载其他组件。

## 8. 部署验收与常见问题

| 检查项 | 通过标准或处理方法 |
| --- | --- |
| Prometheus | `/-/ready` 成功，所需抓取目标 UP |
| 数据库采集 | `ograc_db_up=1`，启用查询成功，最后成功时间持续按周期更新 |
| 主机采集 | `up{job="node_exporter"}=1`，目标主机的 CPU、内存指标存在 |
| 看板主机联动 | 数据库与对应主机两侧 `host_id` 一致；刷新看板并用最近时段验证 |
| Grafana | 数据源测试通过，所选实例的面板有数据 |
| `address already in use` | 查占用进程，避免重复启动；换端口时同步抓取和访问地址 |
| `Exec format error` | 核对软件包架构与 `uname -m` 是否匹配 |
| node_exporter 目标 DOWN | 从 Prometheus 主机检查到数据库主机 9100 端口的访问，并检查 node_exporter 日志 |
| 只有主机面板无新数据 | 检查两侧 `host_id` 和实际加载配置，确认重载成功；不是只修改仓库模板 |
| Grafana 数据源连接失败 | 从 Grafana 服务端检查 Prometheus URL、端口和网络，避免跨主机误用 localhost |
| 配置重载后无变化 | 核对运行进程、配置路径和日志；原配置不合法时不要假定加载成功 |
