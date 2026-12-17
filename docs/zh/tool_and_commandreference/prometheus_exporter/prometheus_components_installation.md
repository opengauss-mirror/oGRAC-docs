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

一个 oGRAC Exporter 可通过多目标配置采集多个数据库。

部署顺序：Exporter → 按需安装 node_exporter、Pushgateway → Prometheus → Grafana。

## 2. 安装前准备

### 2.1 软件包与架构

先执行 `uname -m` 检查安装主机架构：`x86_64` 对应下载项 `linux-amd64`，`aarch64` 对应 `linux-arm64`。分别为各主机准备匹配架构的软件包。

- Prometheus、node_exporter、Pushgateway：从 [Prometheus 官方下载页](https://prometheus.io/download/) 选择与主机架构匹配的软件包，核对发布页的 SHA256。
- Grafana：从 [Grafana 下载页](https://grafana.com/grafana/download) 选择与主机操作系统和架构匹配的软件包。本文使用 tar.gz 安装包，启动方式参见 [Grafana 官方启动说明](https://grafana.com/docs/grafana/latest/setup-grafana/start-restart-grafana/)。

离线环境先下载软件包和依赖，再传至对应主机。

下面使用 `/opt/ograc-monitoring` 保存二进制组件。创建安装目录需使用有相应权限的账号；运行账号须能读取配置、写入数据和日志目录。

### 2.2 网络与端口

| 访问方 | 目标 | 默认端口 |
| --- | --- | --- |
| Prometheus | oGRAC Exporter | 9853 |
| Prometheus | 各数据库主机的 node_exporter | 9100 |
| Grafana | Prometheus | 9090 |
| 浏览器 | Grafana | 3000 |
| 批处理任务、Prometheus | Pushgateway（可选） | 9091 |

Exporter 到数据库的 JDBC 网络要求见 Exporter 使用说明。表中均为默认端口；修改监听端口后，所有访问该服务的地址也要同步修改。按表中方向配置网络访问，并将指标接口的访问来源限制为需要采集这些指标的主机。

本文将运行 Prometheus、Grafana 等监控组件的主机称为“监控服务器”。以下为文档专用示例 IP，部署时替换为实际可达的地址：

| 主机 | 示例 IP | 部署组件 |
| --- | --- | --- |
| 数据库节点 0 | `192.0.2.10` | oGRAC 数据库、node_exporter |
| 数据库节点 1 | `192.0.2.11` | oGRAC 数据库、node_exporter、oGRAC Exporter |
| 监控服务器 | `192.0.2.20` | Prometheus、Grafana、可选 Pushgateway |

示例仅在节点 1 启动一个 Exporter，通过多目标配置采集两个数据库节点。若 Exporter 部署在其他机器，两条数据库抓取目标都应改为该机器的地址；node_exporter 仍填写各数据库主机地址。Grafana 数据源 URL 填写 Grafana 服务端可访问的 Prometheus 地址。

## 3. 安装 node_exporter

### 3.1 步骤一：准备软件包

以下操作在每台需要主机指标的数据库节点执行。选定一个已有的运行账号，使用该账号执行本章命令并通过 `nohup` 启动 node_exporter；LUN 脚本和 crontab 也使用该账号。安装与指标目录由该账号持有，目录准备需要的管理权限见第 2.1 节。选择对应架构的软件包：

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

### 3.3 步骤三：配置 LUN 采集（可选）

需要监控 LUN 路径存在性时，在每台需要检查 LUN 的数据库节点完成本节。第 3.1 节选定的运行账号须能检查 LUN 路径，并在 textfile 目录中创建和替换文件。目录创建权限不足时，由管理员创建目录并将属主设为该运行账号；父目录须允许该账号访问。

从 [oGRAC-common-tools 仓库](https://gitcode.com/opengauss/oGRAC-common-tools) 获取脚本。在有网络的机器执行以下克隆命令；已有仓库时使用现有源码。将其中的 `tools/oGRAC-prometheus-exporter/scripts/ograc_lun_disk_textfile.sh` 复制或上传到每台需检查 LUN 的节点的 `/opt/ograc-monitoring/node_exporter/` 目录。

```bash
git clone https://gitcode.com/opengauss/oGRAC-common-tools.git
```

先在各数据库节点确认要监控的 LUN，可用以下命令查看设备名称、大小和 WWN：

```bash
lsblk -p -o NAME,TYPE,SIZE,WWN
```

根据 LUN 分配信息，从上述输出中选择本节点要监控的设备路径，填入 `OGRAC_LUN_DISKS`，多个路径用英文逗号分隔、不加空格。例如要检查 `/dev/sda`、`/dev/sdb`、`/dev/sdc`、`/dev/sdd`，填写 `OGRAC_LUN_DISKS="/dev/sda,/dev/sdb,/dev/sdc,/dev/sdd"`。手动执行命令和下方 crontab 中的该变量均须替换为实际路径。

以选定的运行账号执行：

```bash
cd /opt/ograc-monitoring/node_exporter
chmod 755 ograc_lun_disk_textfile.sh
install -d -m 755 /var/lib/node_exporter/textfile_collector
NODE_EXPORTER_TEXTFILE_DIR=/var/lib/node_exporter/textfile_collector \
OGRAC_LUN_DISKS="/dev/sda,/dev/sdb,/dev/sdc,/dev/sdd" \
./ograc_lun_disk_textfile.sh && chmod 644 /var/lib/node_exporter/textfile_collector/ograc_lun_disks.prom
cat /var/lib/node_exporter/textfile_collector/ograc_lun_disks.prom
```

确认文件生成后，用同一账号执行 `crontab -e` 进入编辑器，将以下三行写入编辑器并保存。替换实际 LUN 路径；任务每分钟执行一次，须确保 cron 服务运行。

```cron
NODE_EXPORTER_TEXTFILE_DIR=/var/lib/node_exporter/textfile_collector
OGRAC_LUN_DISKS=/dev/sda,/dev/sdb,/dev/sdc,/dev/sdd
* * * * * /opt/ograc-monitoring/node_exporter/ograc_lun_disk_textfile.sh && chmod 644 /var/lib/node_exporter/textfile_collector/ograc_lun_disks.prom
```

脚本每次替换指标文件，故手工执行和定时任务都在采集成功后设置 `.prom` 权限为 `644`。指标目录须与启动参数 `--collector.textfile.directory` 一致。只创建目录不会生成 LUN 指标。

### 3.4 步骤四：启动服务

按是否采集 LUN 指标选择以下启动命令。已有进程先按[第 9 节](#9-停止进程)停止。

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

### 3.5 步骤五：验证指标

```bash
curl -fsS http://127.0.0.1:9100/metrics | grep '^node_memory_MemTotal_bytes'
tail -n 50 /opt/ograc-monitoring/node_exporter/node_exporter.log
```

正常时返回 `node_memory_MemTotal_bytes` 数值，且日志没有启动失败信息。

已配置 LUN 采集时，再执行：

```bash
curl -fsS http://127.0.0.1:9100/metrics \
  | grep -E '^ograc_lun_disk_|^node_scrape_collector_success\{collector="textfile"\}'
stat /var/lib/node_exporter/textfile_collector/ograc_lun_disks.prom
```

应出现四类 LUN 指标，且 `node_scrape_collector_success{collector="textfile"}` 为 `1`。所配路径均存在时，`ograc_lun_disk_all_present` 为 `1`；路径缺失时为 `0`，此时采集仍可正常完成。等待一分钟后再次执行 `stat`，确认文件修改时间更新。没有 LUN 指标时，检查脚本执行结果、目录与文件的属主和权限、启动参数及日志；文件时间不更新时，检查该账号的 crontab 和 cron 服务。

从 Prometheus 所在机器访问 `http://实际数据库节点IP:9100/metrics`，确认 9100 端口可达，再按第 5 章配置抓取任务。LUN 指标含义和可导入的面板示例见 [LUN 采集与自定义面板](ograc_prometheus_exporter_instructions.md#92-lun-采集与自定义面板可选)。node_exporter 的基本采集方式参见 [官方主机监控指南](https://prometheus.io/docs/guides/node-exporter/)。

## 4. 安装 Pushgateway（仅短期任务需要）

仅在短期批处理任务需要主动推送指标时安装 Pushgateway。不安装 Pushgateway 不影响 Prometheus 抓取 oGRAC Exporter 或 node_exporter 的指标，LUN 采集使用 textfile collector。

- **逐节点部署**：数据库节点上的短期任务需要向本机推送指标时，可与 node_exporter 同机部署；Prometheus 抓取各节点的 9091 端口。
- **集中部署**：可部署在监控服务器，前提是各推送任务能访问该服务，且 Prometheus 能抓取其 9091 端口。第 2 节拓扑采用此方式作为示例。


### 4.1 步骤一：准备软件包

在选定的 Pushgateway 主机上准备对应架构的软件包，在同一终端依次执行下列步骤；逐节点部署时，每台主机均需完成：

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

由任务推送指标并清理失效分组，使用方法见 [Pushgateway 官方说明](https://github.com/prometheus/pushgateway)。

## 5. 安装与配置 Prometheus

确认所需采集组件的指标接口可访问，记录地址；按以下步骤配置抓取任务并启动 Prometheus。

### 5.1 步骤一：准备软件包

将软件包传至监控服务器，设置安装包路径：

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

将软件包解压到空目录。

### 5.3 步骤三：配置抓取任务

新建或编辑 `/opt/ograc-monitoring/prometheus/prometheus.yml`。以下示例包含自监控、同一集群两个数据库节点及两台主机的抓取任务。未安装 node_exporter 时，删除 `node_exporter` 任务；需要短期任务指标时，添加后文的 Pushgateway 任务。替换所有示例 IP，并确认数据库目标 ID 与实际 JSON 配置一致，再进行校验。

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

- `ograc` 任务中两条 `targets` 都是 `192.0.2.11:9853`，因为共用节点 1 上的 Exporter；两条路径分别选择不同数据库目标。
- `exporter_target_id` 必须与 `multi-target.json` 的 `targets[].id` 相同，对应抓取路径 `/metrics/<id>`。
- `instance` 是看板中显示的数据库实例名，每个数据库目标应唯一。

`host_id` 标识数据库实际所在主机。数据库和对应 node_exporter 的 `host_id` 必须相同。不同主机使用不同值；同一主机上的多个数据库可以共用。`host_id` 在 Prometheus 抓取配置的 `labels` 中设置。

node_exporter 抓取路径为 `/metrics`。

若第 4 节采用逐节点部署，编辑`prometheus.yml`，在已有的 `scrape_configs:` 下添加以下抓取任务，与前面的 `ograc`、`node_exporter` 任务同级，并替换为实际 Pushgateway 地址：

```yaml
  - job_name: pushgateway
    honor_labels: true
    static_configs:
      - targets: ["192.0.2.10:9091", "192.0.2.11:9091"]
```

集中部署时，将上述 `targets` 改为监控服务器地址，例如 `["192.0.2.20:9091"]`。`honor_labels: true` 保留推送指标自带的标签。配置校验并启动或重载 Prometheus 后，查询 `up{job="pushgateway"}`，每个网关应为 `1`；该值仅表示网关可抓取，不代表批处理任务执行成功。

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

端口冲突时，先确认占用服务，再选择空闲端口，例如把启动参数改为 `--web.listen-address=:9099`。同时修改自监控的 `localhost:9090`、Grafana 数据源地址和验证 URL。启动方式参见 [Prometheus 官方入门说明](https://prometheus.io/docs/prometheus/latest/getting_started/)。

安装 node_exporter 后，还应查询以下指标，确认主机抓取成功且两侧标签一致：

```promql
up{job="node_exporter"}
up{job="ograc", instance="ograc_a"}
node_memory_MemTotal_bytes{job="node_exporter", host_id="host_a"}
```

数据库面板正常而主机曲线中断时，先检查两侧 `host_id`。使用最近 5 分钟的数据验证。后续修改抓取配置时，按第 7 节校验并重载。

## 6. 安装 Grafana 并导入看板

### 6.1 步骤一：准备安装包

在监控服务器准备与操作系统和架构匹配的 Grafana tar.gz 安装包：

```bash
GRAFANA_PACKAGE=/path/to/grafana-VERSION.linux-ARCH.tar.gz
```

将变量值替换为实际安装包路径，后续步骤在同一终端执行。

### 6.2 步骤二：解压软件

```bash
mkdir -p /opt/ograc-monitoring/grafana
tar -xzf "$GRAFANA_PACKAGE" -C /opt/ograc-monitoring/grafana --strip-components=1
cd /opt/ograc-monitoring/grafana
```

运行账号须能写入安装目录下的 `data` 目录和日志文件。

### 6.3 步骤三：启动服务

```bash
cd /opt/ograc-monitoring/grafana
nohup ./bin/grafana server --homepath=/opt/ograc-monitoring/grafana \
  > grafana.log 2>&1 &
```

### 6.4 步骤四：验证服务并登录

```bash
tail -n 50 /opt/ograc-monitoring/grafana/grafana.log
curl -fsS http://127.0.0.1:3000/api/health
```

浏览器访问 `http://192.0.2.20:3000`，使用管理员账号登录；首次登录按页面要求设置密码。

### 6.5 步骤五：配置 Prometheus 数据源

1. 打开数据源管理页面，新增 Prometheus 数据源。
2. 将数据源名称设置为 `prometheus-ograc`，URL 填 Grafana 服务端实际可达的 Prometheus 地址，例如 `http://192.0.2.20:9090`。
3. 保存并测试连接。

### 6.6 步骤六：导入看板

先按 [Exporter 源码获取与编译步骤](ograc_prometheus_exporter_instructions.md#41-准备文件) 获取源码。将同一份源码中的 `config/grafana/detail.json` 下载或复制到打开 Grafana 浏览器的电脑上。

1. 登录第 6.4 节的 Grafana 地址，在左侧菜单进入 **Dashboards（仪表板）**。
2. 点击 **New（新建）→ Import（导入）**。
3. 点击 **Upload dashboard JSON file**，选择 `detail.json`。
4. 确认看板名称和保存目录，点击 **Import** 完成导入。看板使用第 6.5 节创建的 `prometheus-ograc` 数据源。

需要独立主机看板时，用同样的方法导入 `config/grafana/node.json`。操作入口也可直接访问 Grafana 地址下的 `/dashboard/import`，例如 `http://192.0.2.20:3000/dashboard/import`，部署时替换为实际地址。参见 [Grafana 官方导入看板说明](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/import-dashboards/)。

### 6.7 步骤七：验证看板数据

选择数据库实例和最近 5 分钟，确认数据库指标可见；部署 node_exporter 后，再核对 CPU、内存和网络面板。切换到另一个数据库实例，检查显示的主机数据是否与对应节点一致。

看板的实例与数据源要求详见 [Exporter 使用说明的 Grafana 接入章节](ograc_prometheus_exporter_instructions.md#8-grafana-接入)。

## 7. 配置生效、启停与日志

本文各组件均使用 `nohup` 启动，日志保存在各自安装目录。

- node_exporter、Pushgateway：修改启动参数后需重启相应进程。
- Grafana：修改配置后重启进程，日志通过 `tail /opt/ograc-monitoring/grafana/grafana.log` 查看。

修改 Prometheus 配置后，使用 `promtool check config` 校验运行进程 `--config.file` 指定的配置文件。校验通过后，定位进程并核对完整启动参数：

```bash
ps -eo pid,args | grep '[p]rometheus.*--config.file'
```

确认 PID 后，使用 `kill -HUP 实际PID` 重载 Prometheus 配置。

停止组件的操作见第 9 节。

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
| 只有主机面板无新数据 | 检查两侧 `host_id`、运行进程加载的配置和重载日志 |
| Grafana 数据源连接失败 | 从 Grafana 服务端检查 Prometheus URL、端口和网络，避免跨主机误用 localhost |
| 配置重载后无变化 | 核对运行进程、配置路径、配置校验结果及重载日志 |

## 9. 停止进程

1. 执行 `ps -eo pid,args`，核对待停止组件的可执行文件、启动参数和配置路径。
2. 对确认的 PID 执行 `kill 实际PID`，确认该进程已退出。

Exporter 的操作见 [停止进程](ograc_prometheus_exporter_instructions.md#104-停止进程)。
