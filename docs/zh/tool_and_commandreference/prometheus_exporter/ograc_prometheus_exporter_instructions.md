# oGRAC Prometheus Exporter 使用说明


本文说明 oGRAC Exporter 的配置、采集和使用。尚未部署监控平台时，先参考 [Prometheus 监控组件安装部署](prometheus_components_installation.md)，按需安装以下组件；已有组件可直接接入，不必重复安装。安装顺序为采集组件、Prometheus、Grafana；先完成所需采集组件部署，再统一配置和启动 Prometheus。

| 监控需求 | 安装部署参考 |
| --- | --- |
| 数据库指标采集与存储 | [安装 Prometheus](prometheus_components_installation.md#5-安装与配置-prometheus) |
| 监控指标可视化 | [安装 Grafana 并导入看板](prometheus_components_installation.md#6-安装-grafana-并导入看板) |
| 主机资源与 LUN 状态监控 | [安装 node_exporter](prometheus_components_installation.md#3-安装-node_exporter)；LUN 脚本配置见本文第 9 章 |
| 短期任务指标推送 | [安装 Pushgateway](prometheus_components_installation.md#4-安装-pushgateway仅短期任务需要)（可选，常规数据库及主机监控无需部署） |

## 目录
1. [快速开始](#1-快速开始)
2. [组件与运行方式](#2-组件与运行方式)
3. [环境准备](#3-环境准备)
4. [安装与启动](#4-安装与启动)
5. [配置说明](#5-配置说明)
6. [接口与验证](#6-接口与验证)
7. [Prometheus 接入](#7-prometheus-接入)
8. [Grafana 接入](#8-grafana-接入)
9. [主机与 LUN 指标](#9-主机与-lun-指标)
10. [日常运维](#10-日常运维)
11. [常见问题](#11-常见问题)
12. [附录](#12-附录)

---

## 1. 快速开始
首次部署先完成第 3 章的账号准备和第 4.1 节的文件准备。本文统一采用多目标配置；只有一个数据库时，在 `targets` 中保留一个目标即可。随后按下面 5 步操作。

| 步骤 | 操作 | 说明 |
| --- | --- | --- |
| 1 | 准备环境 | JDK 8+；能访问 oGRAC 的 JDBC 端口；准备只读账号 |
| 2 | 准备配置 | 准备 `multi-target.json`（入口）和 `config.json`（公共查询） |
| 3 | 静态检查 | `--check-config`，只校验配置，不连接数据库 |
| 4 | 启动 | `java -jar ...` |
| 5 | 验证 | `curl http://127.0.0.1:9853/metrics/cluster_a_db1` |


```bash
# 1) 静态检查
java -Dogracexporter.config=multi-target.json \
     -jar ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar --check-config

# 2) 启动
java -Dogracexporter.config=multi-target.json \
     -jar ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar

# 3) 抓取指标（cluster_a_db1 换成实际 targets[].id）
curl -fsS http://127.0.0.1:9853/metrics/cluster_a_db1 | head

# 4) 查看查询健康
curl -fsS http://127.0.0.1:9853/metrics/cluster_a_db1 | grep '^ograc_query_'
```

接口返回指标只说明 HTTP 服务可访问。等待首次采集完成后，还需确认 `ograc_db_up=1`、各启用查询的 `ograc_query_success=1`，以及最后成功时间为近期时间戳，才能判断采集正常。时间戳按各查询周期更新，不会在每次 HTTP 抓取时改变；异常处理见第 6.2 节。

## 2. 组件与运行方式
Exporter 位于 Prometheus 和被监控的 oGRAC 数据库之间。Prometheus 主动访问 Exporter 的 HTTP 接口，Exporter 通过 JDBC 查询 oGRAC，把查询结果转换为 Prometheus 指标。

![组件关系](images/component-relationship.png)

**图 1 组件关系**

几个关键点：

+ **Prometheus 主动抓取**：Exporter 不主动推送，只把当前指标放在 `/metrics/<id>` 接口上；历史数据存在 Prometheus，不存 Exporter。
+ **JDBC 只读查询**：oGRAC Exporter 通过 JDBC 查询系统视图，将瞬时值作为 Gauge 导出，将配置为累计值的列或指定行作为 Counter 导出。
+ **Pushgateway 可选**：用于短期任务主动 push；oGRAC Exporter 本身不依赖 Pushgateway。
+ **Grafana**：查询 Prometheus 并展示数据库和主机指标。

| 组件 | 职责 |
| --- | --- |
| oGRAC 数据库 | 被监控对象，提供 DV_* 等系统视图 |
| oGRAC Exporter | 执行配置化 SQL，暴露 `/metrics/<id>`，维护查询健康指标 |
| Prometheus Server | 抓取、存储时序数据 |
| Grafana | 看板展示，按 instance 切换目标 |
| node_exporter | 可选，补充主机 CPU/内存/网络和 LUN textfile 指标 |


---

## 3. 环境准备
### 3.1 软件与网络
| 项目 | 要求 | 说明 |
| --- | --- | --- |
| JDK | JDK 8 及以上 | jar 以 Java 8 字节码构建 |
| Exporter 端口 | 默认 9853/TCP | Prometheus 需要能访问 |
| oGRAC | JDBC 端口（示例 20033） | Exporter 需要能访问数据库 |
| Prometheus | 2.x | 默认 9090 |
| Grafana | 10.x | 默认 3000 |
| node_exporter | 可选 | 默认 9100；LUN 需要 textfile collector |


网络方向：

+ Prometheus → Exporter:9853
+ Exporter → oGRAC:20033
+ Grafana → Prometheus:9090

### 3.2 数据库账号
建议为 exporter 创建独立的只读账号，不要直接使用 `sys` 等管理账号。账号至少需要：

+ 连接 oGRAC 的权限；
+ 对 exporter 查询涉及的 `DV_*` 视图/系统表的 `SELECT` 权限；

内置查询访问 `DV_SESSIONS`、`DV_SYS_STATS`、`DV_LATCHS`、`DB_TABLES` 等视图，探活还访问 `SYS.SYS_DUMMY`。请 DBA 根据实际启用的查询逐项授予读取权限，并使用监控账号执行这些 SQL 验证。若视图名无法解析，先核对当前版本的对象归属和公共同义词，再使用实际 schema 限定名称。

以下是 DBA 在数据库客户端执行的部分授权示例，不是完整授权清单。`MONITOR_USER` 应替换为已按现场规范创建的专用账号：

```sql
GRANT CREATE SESSION TO MONITOR_USER;
GRANT SELECT ON SYS.SYS_DUMMY TO MONITOR_USER;
GRANT SELECT ON SYS.DV_SESSIONS TO MONITOR_USER;
GRANT SELECT ON SYS.DV_SYS_STATS TO MONITOR_USER;
```

其余对象以实际查询配置为准。不要为方便采集直接授予 `DBA`，也不需要为了专用监控账号开启 SYS/SYSDBA 远程登录。授权后仍提示权限不足时，应由 DBA 核对当前数据库版本的视图访问要求。

口令可通过第 5.1 节的目标级环境变量提供，也可保存在 `multi-target.json` 中。文件保存口令时应设置权限 `600`，仅允许运行 Exporter 的账号读取；不要将实际配置提交到代码仓库。

---

## 4. 安装与启动
### 4.1 准备文件
从所用发行版的发布说明获取兼容的 `ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar`，或按下文从源码构建。配置文件和看板从 [oGRAC-common-tools 仓库](https://gitcode.com/opengauss/oGRAC-common-tools) 获取，选择与 JAR 兼容的版本。

仅运行 Exporter 必须获取前两个 JSON 文件；接入 Prometheus 和 Grafana 时，再获取对应配置及看板。

| 文件及仓库链接 | 何时需要 | 用途 |
| --- | --- | --- |
| [multi-target.json](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/config/exporter/multi-target.json) | 必需 | 多目标入口：数据库连接、端口、线程池与公共查询配置路径 |
| [config.json](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/config/exporter/config.json) | 必需 | 所有目标共用的 SQL 查询、间隔与指标定义 |
| [prometheus.yml](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/config/prometheus/prometheus.yml) | 接入 Prometheus 时 | 抓取配置参考；仅保留 `global` 与 `scrape_configs`，按第 7 章调整 |
| [detail.json](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/config/grafana/detail.json) | 使用数据库看板时 | 数据库主看板，包含通过 `host_id` 联动的主机面板 |
| [node.json](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/config/grafana/node.json) | 可选 | 独立主机看板 |
| [ograc_lun_disk_textfile.sh](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/scripts/ograc_lun_disk_textfile.sh) | 采集 LUN 存在性时 | 配合 node_exporter 的 textfile collector 生成 LUN 指标 |

下载时保存文件内容，不能将网页 HTML 保存为 JSON、YAML 或 Shell 文件。`multi-target.json` 和 `config.json` 默认放在同一目录，保留 `query_config_file: "config.json"` 的相对路径关系；修改连接地址和凭据后再启动。Prometheus 配置放在其实际配置目录，看板文件上传到 Grafana。

本文统一使用 `/opt/ograc-exporter`。下文无绝对路径的 Exporter 命令均在该目录执行；Prometheus 和 Grafana 使用各自的部署目录。

如果从源码构建：

```bash
cd tools/oGRAC-prometheus-exporter
mvn clean package
```

需要 JDK 8+、Maven 3.6+。默认使用官方 JDBC `org.opengauss:opengauss-jdbc:8.0.0-RC1`。

构建后，在 `tools/oGRAC-prometheus-exporter` 目录执行以下命令。创建目录和设置权限可能需要管理员权限；复制模板后，仍须按第 5 章修改连接信息：

```bash
install -d /opt/ograc-exporter/scripts
cp target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar /opt/ograc-exporter/
cp config/exporter/multi-target.json config/exporter/config.json /opt/ograc-exporter/
cp config/prometheus/prometheus.yml /opt/ograc-exporter/
cp scripts/ograc_lun_disk_textfile.sh /opt/ograc-exporter/scripts/
chmod 600 /opt/ograc-exporter/multi-target.json
cd /opt/ograc-exporter
```

源码中的配置模板统一位于 `config/`：`exporter/` 保存连接与查询配置，`prometheus/` 保存抓取配置，`grafana/` 保存看板。`detail.json` 和 `node.json` 可从 `config/grafana/` 或同版本发布附件获取。看板用于上传 Grafana，不是 Exporter 启动的必需文件。

最小启动文件布局如下：

```text
/opt/ograc-exporter/
├── ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar
├── multi-target.json
└── config.json
```

Prometheus 配置由 Prometheus 加载，按第 7 章部署到其实际配置目录。

#### 4.1.1 配置文件与 YAML 文件介绍
**Exporter 读取 `multi-target.json` 和查询配置 JSON；`prometheus.yml` 由 Prometheus 加载，Grafana 看板 JSON 由 Grafana 导入。**

+ `multi-target.json` 决定连接哪些目标、端口和线程池；`config.json` 决定采哪些指标、SQL、间隔和标签；
+ `prometheus.yml` 决定 **Prometheus 去哪些节点抓取数据**；

| 文件 | 格式 | 谁读取 | 作用 | 修改后 |
| --- | --- | --- | --- | --- |
| `config.json` | JSON | Exporter | 多目标公共 SQL 查询配置 | 重启或按第 10.3 节热重载 |
| `multi-target.json` | JSON | Exporter | 运行参数、端口、目标连接信息及查询文件路径 | 目标连接信息可热重载；端口和三个运行参数变更须重启 |
| `prometheus.yml` | YAML | Prometheus | 抓取任务、`job_name`、`instance` 标签、`exporter_target_id` relabel | 重载 Prometheus |
| `detail.json` / `node.json` | JSON | Grafana | 数据库看板 / 主机看板 | 重新导入或更新看板 |
| `scripts/ograc_lun_disk_textfile.sh` | Shell | cron | 生成 LUN 存在性 `.prom` 文件 | 修改后下次 cron 生效 |

因此：

+ 查询定义和目标连接信息修改后，重启或按第 10.3 节热重载 Exporter。增删目标或修改 ID 后，还须同步 Prometheus 抓取配置；修改 HTTP 端口也须同步抓取地址。
+ 只改 `prometheus.yml`：不需要重启 Exporter，按第 7.3 节校验并重载 Prometheus；
+ `--check-config` 只检查 Exporter 的 JSON，不检查 Prometheus 的 YAML；Prometheus YAML 用 `promtool check config` 校验。


### 4.2 配置路径
本文将多目标入口命名为 `multi-target.json`，启动时通过 `-Dogracexporter.config` 指定；文件名可以自定义。公共 `config.json` 只包含查询定义时，不能直接作为入口配置。

```bash
# Linux
java -Dogracexporter.config=/opt/ograc-exporter/multi-target.json \
     -jar /opt/ograc-exporter/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar
```

`multi-target.json` 里的 `query_config_file` 用相对路径指向同目录的 `config.json`；部署时确认该路径存在、可读。

### 4.3 静态检查
启动前先执行 `--check-config`。它校验目标定义、`jdbc:` 前缀、`driver_class` 是否可加载、`username`/`password` 是否存在、查询定义能否解析；它不连接数据库、不执行 SQL，也不校验 Prometheus 的 YAML。

```bash
java -Dogracexporter.config=multi-target.json \
     -jar ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar --check-config
echo "exit=$?"
```

预期输出类似：

```text
Using config file: multi-target.json
Configuration is valid: targets=2 queries=42 port=9853
exit=0
```

`queries` 是所有目标查询数的总和。例如 2 个目标共用 21 条查询，显示 `queries=42`。


### 4.4 启动方式
前台启动（调试用）：

```bash
java -Dogracexporter.config=multi-target.json \
     -jar ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar
```

后台启动：

```bash
nohup java -Dogracexporter.config=multi-target.json \
  -jar ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar \
  > exporter.log 2>&1 &
```

指定端口：

```bash
# Java 属性
java -Dogracexporter.port=9853 -Dogracexporter.config=multi-target.json \
     -jar ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar

# 环境变量
OGRAC_EXPORTER_PORT=9853 java -Dogracexporter.config=multi-target.json \
     -jar ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar
```

systemd 示例：

```ini
[Unit]
Description=oGRAC Prometheus Exporter
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/ograc-exporter
ExecStart=/usr/bin/java -Dogracexporter.config=/opt/ograc-exporter/multi-target.json \
  -jar /opt/ograc-exporter/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

保存为 `/etc/systemd/system/ograc-exporter.service` 后执行：

```bash
systemctl daemon-reload
systemctl enable --now ograc-exporter
systemctl status ograc-exporter
```

停止服务：`systemctl stop ograc-exporter`。

---

## 5. 配置说明

本文采用多目标模式：`multi-target.json` 统一维护端口、三个运行参数、`targets` 连接信息和查询文件路径；`config.json` 只维护 `queries` 及可选的 SQL 默认执行超时 `timeout_seconds`。需要独立 SQL 的目标可通过 `config_file` 指定查询文件，但运行参数仍统一从入口读取。

### 5.1 多目标配置

```json
{
  "collection_parallelism": 4,
  "connect_timeout_seconds": 5,
  "socket_timeout_seconds": 15,
  "port": 9853,
  "query_config_file": "config.json",
  "targets": [
    {
      "id": "cluster_a_db1",
      "jdbc_url": "jdbc:oGRAC://ip1:20033",
      "username": "YOUR_DB_USER",
      "password": "<数据库密码>",
      "hostname": "cluster-a-db1"
    },
    {
      "id": "cluster_b_db1",
      "jdbc_url": "jdbc:oGRAC://ip2:20033",
      "username": "YOUR_DB_USER",
      "password": "<数据库密码>",
      "hostname": "cluster-b-db1"
    }
  ]
}
```

- `query_config_file` 指向公共查询配置，路径**相对于多目标入口配置文件所在目录**，不是启动目录；公共配置通常只放 `queries`、`timeout_seconds` 等公共项，连接信息放在 `targets` 里。
- `targets[].config_file` 可选；指定后会覆盖 `query_config_file`，适合该目标需要独立 SQL 的场景。
- `id` 只能包含字母、数字、下划线和连字符，且必须唯一；转成环境变量前缀后也不能重复（例如 `a-b` 和 `a_b` 都会变成 `A_B`）。
- `id` 同时用于 `/metrics/<id>` 路径。
- 每个目标都应显式填写 `hostname`；目标不会继承入口配置的 `hostname`，缺省时会回退到本机主机名，多个目标可能同名。
- 只提供 `/metrics/<id>` 和 `/metrics_now/<id>` 接口。
- `collection_parallelism`、`connect_timeout_seconds`、`socket_timeout_seconds` 仅在入口顶层配置，所有目标共用；写在查询文件或 `targets[]` 中会报错。SQL 执行超时 `timeout_seconds` 则在公共或目标独立查询文件中设置，单条 SQL 可覆盖。

目标级环境变量可以覆盖连接项。目标 ID 转大写，`-` 替换为 `_`，例如 `cluster_a_db1`：

| 环境变量 | 覆盖字段 |
| --- | --- |
| `OGRAC_TARGET_CLUSTER_A_DB1_JDBC_URL` | `jdbc_url` |
| `OGRAC_TARGET_CLUSTER_A_DB1_USER` | `username` |
| `OGRAC_TARGET_CLUSTER_A_DB1_PASSWORD` | `password` |
| `OGRAC_TARGET_CLUSTER_A_DB1_DRIVER_CLASS` | `driver_class` |
| `OGRAC_TARGET_CLUSTER_A_DB1_HOSTNAME` | `hostname` |

每个目标有独立的连接池、探活线程和指标注册表；SQL 采集共用全局有界线程池，默认最多 4 个查询同时执行。一个目标连接故障不会覆盖其他目标的同名指标，但线程池排队会受全局并发上限影响。

### 5.2 查询字段

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | 否 | 查询名，默认用 `prefix` 或 `query_<序号>`；重名会追加 `#2` |
| `sql` | 是 | 只读 SQL；多条前置语句用分号加空格分隔，最后一条用于采集 |
| `interval` | 否 | 采集间隔（秒），建议显式设置；不填时使用 2147483647 秒（约 68 年），首次采集后仍可通过刷新接口请求采集 |
| `timeout_seconds` | 否 | 单查询 SQL 超时；0 表示禁用；不填继承公共配置的顶层默认 |
| `prefix` | 否 | 指标名前缀；为空时直接使用列名 |
| `enabled` | 否 | `false` 时跳过该查询 |
| `label_columns` / `label_names` | 否 | 结果列作为 Prometheus 标签 |
| `value_columns` / `numeric_columns` | 否 | 结果列作为指标值 |
| `counter_columns` | 否 | 整列按 Counter 导出，必须引用 `value_columns` 中的列；指标名追加 `_total` |
| `counter_rows` | 否 | 对指定列中选中的标签行单独导出 Counter，指标名追加 `_counter_total` |
| `labels` | 否 | 固定标签，支持 `@hostname` 占位符 |
| `include_builtin_labels` | 否 | 是否带内置 hostname 标签，默认 true |
| `include_hostname` | 否 | 是否在指标名前加 `hostname__` 前缀，默认不加 |
| `multi_row` | 否 | 自动模式下是否处理所有行，默认只处理第一行 |

### 5.3 结果映射

| 模式 | 配置 | 指标值 | 标签 |
| --- | --- | --- | --- |
| 显式值列 | 配置 `value_columns` | `value_columns` 指定的列 | 其余结果列 |
| 标签列 | 只配置 `label_columns` | 标签列之外的数值列 | 配置的标签列 |
| 自动 | 两者都不配置 | 所有数值列 | 无 SQL 行标签 |

显式值列和标签列模式在存在标签列时处理所有行；自动模式默认只处理第一行，`multi_row=true` 时处理所有行并用第一列作为行名。设置 `value_columns` 时 `label_columns` 被忽略，其余结果列作为标签；没有标签列时默认只处理第一行，可用 `multi_row` 处理所有行。

对于已选作指标值的结果列，当前实现按以下规则转换：

- SQL `NULL` 和空字符串（包括仅包含空白的字符串）转换为 `0`，不作为缺失样本跳过。查询应明确区分“没有数据”和业务上的零值。
- 数值转换为 Java `double`；字符串在能够解析为数值时转换，不能解析时不更新对应样本，既有缓存值可能继续保留；布尔值转换为 `1` 或 `0`。自动模式和标签列模式还会先按结果列类型筛选数值列，并非所有字符串列都会作为指标。
- 大整数和高精度小数转换为 `double` 时可能损失精度，不适合依赖逐位精确数值的场景。
- Counter 列返回 `NULL` 或空字符串时也会变为 `0`，可能在时序上表现为累计值归零。应在 SQL 中根据实际业务含义处理空值，不能将其一概理解为数据库重启。

#### 5.3.1 Counter 指标

默认配置把累计次数、累计耗时等列配置为 Counter，例如检查点、等待事件、Latch、DSS、`SESSION_GLOBAL_STATUS`、`CR_FILE_STATS`。Counter 使用数据库绝对值，不在每次抓取时累加；数据库重启后允许归零。

整列 Counter：

```json
"value_columns": ["TOTAL_WAITS", "TIME_WAITED"],
"counter_columns": ["TOTAL_WAITS", "TIME_WAITED"]
```

指标名追加 `_total`，例如 `SYS_EVENTS__TOTAL_WAITS_total`。

同一列混合累计值和瞬时值时，按 `NAME` 标签精确选择：

```json
"label_columns": ["NAME"],
"value_columns": ["VALUE"],
"counter_rows": {"VALUE": ["commits", "rollbacks"]}
```

选中的行额外暴露 `<原指标名>_counter_total`，原 Gauge 仍保留用于兼容；不要把 Gauge 与 Counter 相加。未选中的行不会生成 Counter。`counter_rows` 要求查询带 `NAME` 标签，映射的列名必须大写，且不能与 `counter_columns` 重复。

如果数据库返回负值或非有限值，只移除对应标签下的异常样本，其余合法样本继续导出；本轮 `ograc_query_success` 为 0，最后成功时间不更新。

### 5.4 高级配置：并发、超时与参数优先级

首次部署保持默认值即可。仅在查询积压、连接配额不足或超时时调整，并先在测试环境验证。普通连接配置见第 5.1 节。

多目标运行参数只在入口 `multi-target.json` 顶层设置。以下默认值适用于常规部署，通常无需修改：

| 参数 | 默认值 | 允许范围 | 作用 |
| --- | ---: | --- | --- |
| `collection_parallelism` | 4 | 1～16 的整数 | 所有数据库目标共用的 SQL 采集并发上限 |
| `connect_timeout_seconds` | 5 秒 | 1～30 的整数，单位为秒 | 传给 JDBC 驱动的连接超时 |
| `socket_timeout_seconds` | 15 秒 | 1～120 的整数，单位为秒 | 传给 JDBC 驱动的网络读取超时 |

未填写时使用默认值。显式填写 `null`、小数、字符串、布尔值、非正数或超出范围的整数均会报错；例如 `"collection_parallelism": "4"` 无效，必须填写数值 `4`。启动、`--check-config` 和热重载读取配置时使用相同的范围校验。

三个运行参数修改后必须重启 Exporter，不能热重载；重载请求会被拒绝并提示 `Changing runtime parameters requires restart`，原运行配置继续生效。

全局等待队列容量固定为 **128**，`/metrics_now/<id>` 的总等待上限固定为 **10 秒**。`collection_queue_capacity` 和 `refresh_wait_seconds` 已移除，不得写在任何配置位置；即使填写原默认值，仍会提示删除旧字段。队列满时调度稍后重试；刷新达到等待上限时返回当前缓存，后台任务继续执行。

各目标的空闲连接池由程序按全局并发上限管理，不再通过查询文件中的同名 `collection_parallelism` 单独设置。并发上限不等于所有目标的连接总数上限，还应考虑各目标空闲连接和探活连接，合理预留数据库连接配额。允许范围是误配置保护，不是任意目标数量和数据库负载下的容量保证。

HTTP 监听端口由入口的 `port` 指定，默认 9853；应选择可用的 TCP 端口。连接和网络超时能否按预期执行还取决于 JDBC 驱动。`socket_timeout_seconds` 限制网络读取等待，不是整条 SQL 的总执行时间，也不会替代查询的 `timeout_seconds`。

全局环境变量：

| 环境变量 | 说明 |
| --- | --- |
| `OGRAC_EXPORTER_PORT` | HTTP 端口，优先级最高 |
| `PORT` | 通用端口变量 |
| `OGRAC_EXPORTER_RELOAD_TOKEN` | 热重载 Token；未设置则禁用重载 |

Java 系统属性：

| 属性 | 说明 |
| --- | --- |
| `ogracexporter.config` | 配置文件路径 |
| `ogracexporter.port` | HTTP 监听端口 |
| `ogracexporter.verbose` | `true` 时输出详细日志 |

端口优先级从高到低：

1. 环境变量 `OGRAC_EXPORTER_PORT`
2. 环境变量 `PORT`
3. Java 属性 `-Dogracexporter.port`
4. 配置文件 `port`
5. 默认 9853

连接字段优先级：目标级环境变量 > 外层 `targets[]` 字段 > 内层配置文件 > 默认值。运行参数只从入口顶层读取，SQL 参数按第 5.4.1 节的归属生效。

#### 5.4.1 配置文件分工

| 配置内容 | `multi-target.json` | 公共 `config.json` / 目标独立查询文件 |
| --- | --- | --- |
| HTTP 端口 `port` | 入口顶层设置 | 不在查询文件设置 |
| 三个运行参数 | 入口顶层设置，所有目标共用 | 禁止重复设置，误放会报错 |
| 目标 ID、连接地址、账号、口令、驱动和主机标签 | 在 `targets[]` 中按目标填写 | 公共查询模板不保存连接信息 |
| `query_config_file` / `targets[].config_file` | 指定公共或独立查询文件 | 不设置入口路径 |
| `queries` | 不在入口配置 SQL | 定义 SQL、周期、标签、指标类型等 |
| SQL 默认执行超时 `timeout_seconds` | 不在入口设置，入口同名项不参与查询超时 | 文件顶层设置，默认 5 秒；单条查询可覆盖 |
| 已移除的队列、刷新等待字段 | 禁止设置，保留时会报错 | 禁止设置，保留时会报错 |

指定 `targets[].config_file` 时，只替换该目标使用的查询文件；不改变三个运行参数的来源。目标连接字段仍可由第 5.1 节的环境变量覆盖。不要在不同文件中重复设置运行参数来尝试覆盖入口值。

以下为公共查询文件的结构示例：

```json
{
  "timeout_seconds": 5,
  "queries": [
    {
      "name": "SESSION_COUNT",
      "interval": 60,
      "value_columns": ["VALUE"],
      "sql": "SELECT COUNT(*) AS VALUE FROM DV_SESSIONS"
    }
  ]
}
```

上例仅说明文件分工，不用于替换发布包的完整查询模板。`timeout_seconds=0` 仅关闭 SQL 执行期限，不会关闭建连和网络读取超时；Prometheus 的 `scrape_timeout` 是另一个独立的 HTTP 抓取超时。

#### 5.4.2 旧配置迁移

升级到本配置规则对应的 Exporter 版本时，按以下步骤整理实际运行配置，而不是只修改仓库模板：

1. 备份入口文件和所有实际使用的查询文件。
2. 从所有位置删除 `collection_queue_capacity`、`refresh_wait_seconds`，程序分别固定为 128、10 秒。
3. 将查询文件中的 `collection_parallelism`、`connect_timeout_seconds`、`socket_timeout_seconds` 移到入口顶层，并删除原位置的字段；`targets[]` 中也不能保留这三项。
4. 按本节范围核对参数。旧部署若在不同目标使用不同超时，应选择适合所有目标的统一值；不要直接照搬超过新范围的值。不需调整时可省略，使用默认值。
5. 公共查询文件只保留查询定义和 SQL 默认执行超时；连接信息统一维护到对应 `targets[]`。
6. 使用新版本 JAR 执行 `--check-config`。校验通过后重启 Exporter，再验证数据库探活和查询健康状态。

旧字段不会被静默忽略，参数位置错误会给出迁移提示。仅更换 JAR 而保留旧参数可能导致启动失败。本文使用多目标模式；原有单目标部署仍可在一个完整入口文件中配置连接、三个运行参数和查询，首次自动生成的单目标模板保持可用。

### 5.5 高级配置：新增一个指标

在公共查询配置的 `queries` 数组中增加一个对象，重启或重载后生效：

```json
{
  "name": "MY_METRIC",
  "interval": 60,
  "enabled": true,
  "prefix": "MY_METRIC",
  "label_columns": ["NAME"],
  "value_columns": ["VALUE"],
  "sql": "SELECT NAME, VALUE FROM DV_MY_VIEW"
}
```

新增前先用只读账号在数据库里执行 SQL，确认视图存在、权限足够、返回列类型是数值；再用 `--check-config` 校验配置结构。

---

## 6. 接口与验证
| 路径 | 说明 |
| --- | --- |
| `/metrics/<id>` | 返回指定目标的缓存指标；未知 id 返回 404 |
| `/metrics_now/<id>` | 刷新并返回指定目标；距上次成功超过 5 秒才刷新，最多等待固定的 10 秒，超时返回当前缓存 |
| `/-/reload` | POST；仅回环地址 + Bearer Token |


### 6.1 抓取验证
```bash
# 抓取指定目标
curl -fsS http://127.0.0.1:9853/metrics/cluster_a_db1 | head

# 触发刷新
curl -fsS http://127.0.0.1:9853/metrics_now/cluster_a_db1 | head
```

指标中应至少出现：

+ `ograc_query_success{query="..."}`
+ `ograc_query_last_success_timestamp_seconds{query="..."}`
+ `ograc_query_duration_seconds{query="..."}`
+ 数据库探活：`ograc_db_up`

### 6.2 查询健康
| 指标 | 含义 | 异常判断 |
| --- | --- | --- |
| `ograc_query_success` | 最近一次采集是否成功；零行也算成功 | 0 表示失败/超时 |
| `ograc_query_last_success_timestamp_seconds` | 最后一次成功的 Unix 时间戳；失败不覆盖 | 长期不增长表示查询陈旧 |
| `ograc_query_duration_seconds` | 最近一次采集耗时（秒） | 接近 timeout 说明查询慢 |
| `ograc_db_up` | 独立 JDBC 连接执行 `SELECT 1 FROM SYS.SYS_DUMMY`；每次探活结束后间隔 15 秒再探测 | 0 表示数据库连接/探活失败 |

SQL 执行失败、网络/IO 失败或查询超时时，本轮 `ograc_query_success=0`，`last_success` 保持不变，**上一次成功采集的业务指标会继续保留**，不会立刻清空。看板应同时看 `ograc_query_success` 和 `last_success`，不要只看业务值是否存在。

Counter 出现负数或非有限值时，只移除对应标签下的异常样本，其他合法样本继续导出；本轮 `ograc_query_success` 仍为 0。

同一目标的探活和查询共享连接失败退避：失败后依次等待 5、10、20、40、60 秒，最高 60 秒；成功后重置。退避只限制重连，不改变 SQL 采集间隔。其他目标和已有正常连接不受影响。

首次采集完成前，查询状态和耗时均为 0，这是正常的启动状态；不要仅凭 `ograc_query_success=0` 判断查询失败，先确认已经过一个采集周期。

Prometheus 的 `up` 只表示是否抓到了 Exporter。数据库不可达时，Exporter 仍可能正常提供 `/metrics/<id>`，此时 `up=1` 但 `ograc_db_up=0`；判断数据库和查询状态要看 `ograc_db_up`、`ograc_query_success` 和 `last_success`。


---

## 7. Prometheus 接入

本章介绍 Exporter 的抓取配置。Prometheus 软件安装、启动和端口设置见 [配套组件安装文档](prometheus_components_installation.md#5-安装与配置-prometheus)。

仓库中的 `prometheus.yml` 可作为抓取配置参考。本文只需要 `global` 和 `scrape_configs` 两个顶层配置；使用仓库模板时只保留这两部分，并按第 7.2 节调整数据库与主机抓取任务。请按现场修改 IP 和端口，删除未部署组件的抓取任务。

### 7.1 组件安装

Prometheus 是独立的第三方组件，通常单独部署在一台监控服务器上；oGRAC Exporter 所在机器只运行 Exporter，不需要安装 Prometheus。

1. **准备安装包**

   从所用发行版认可的 Prometheus 发布渠道获取兼容的 Linux 二进制包，解压到监控服务器的部署目录。下面的 `./prometheus` 和 `./promtool` 命令均在该解压目录执行。

2. **修改配置**

   将 Exporter 随附的配置用作模板，或将需要的部分合入已有 Prometheus 配置，不要直接覆盖已有监控任务。首次只部署数据库监控时，保留自监控和 `ograc` 抓取，删除未部署的 Pushgateway、node_exporter 任务；地址使用实际可达的 Exporter 地址。

   - `ograc` 的 `job_name` 建议保持 `ograc`，与 Grafana 看板变量保持一致；使用其他名称时，需要同步修改看板变量的 `job` 过滤条件。
   - 多目标抓取配置见 7.2；每个 target 的 `exporter_target_id` 必须与 `multi-target.json` 的 `targets[].id` 完全一致。
   - `prometheus.yml` 配置抓取目标、标签和采集间隔，不配置 Prometheus 的 HTTP 监听端口。

3. **校验配置**

   确认配置仅包含本文所需的 `global` 和 `scrape_configs`，并已替换目标地址后执行：

   ```bash
   ./promtool check config prometheus.yml
   ```

   校验通过后再启动，避免配置错误导致进程反复退出。

4. **启动**

   ```bash
   nohup ./prometheus --config.file=prometheus.yml > prometheus.log 2>&1 &
   ```

   Prometheus 默认监听 `9090`。如果 9090 已被占用，用 `--web.listen-address` 换一个端口，例如 9091：

   ```bash
   nohup ./prometheus --config.file=prometheus.yml \
     --web.listen-address=:9091 > prometheus.log 2>&1 &
   ```

   如果出现 `bind: address already in use`，说明端口被占用，换端口或停止占用该端口的进程；不要继续用 9090 反复启动。

5. **验证**

   ```bash
   ps -ef | grep '[p]rometheus'
   curl -s http://127.0.0.1:9090/-/healthy
   curl -s http://127.0.0.1:9090/-/ready
   ```

   浏览器打开 `http://<Prometheus服务器IP>:9090/targets`，确认 `ograc`、`node_exporter`、`pushgateway` 等 target 为 UP。端口改成 9091 时，URL 也用 9091；只检查已部署且已配置的组件；本文按受控内网部署说明访问方式。

6. **查看日志**

   ```bash
   tail -f prometheus.log
   ```

   日志中没有 `level=error`，且 `/targets` 页面目标为 UP，即表示安装和抓取配置生效。

### 7.2 抓取配置

每个 static target 都必须加 `exporter_target_id`，并通过 relabel 改写路径：

```yaml
scrape_configs:
  - job_name: "ograc"
    metrics_path: "/metrics"
    static_configs:
      - targets: ["10.0.0.10:9853"]
        labels:
          instance: "cluster_a_db1"
          host_id: "host_a"
          exporter_target_id: "cluster_a_db1"
      - targets: ["10.0.0.10:9853"]
        labels:
          instance: "cluster_b_db1"
          host_id: "host_b"
          exporter_target_id: "cluster_b_db1"
    relabel_configs:
      - source_labels: [exporter_target_id]
        target_label: __metrics_path__
        replacement: /metrics/$1
      - action: labeldrop
        regex: exporter_target_id
  - job_name: "node_exporter"
    static_configs:
      - targets: ["10.0.0.11:9100"]
        labels:
          instance: "node_a"
          host_id: "host_a"
      - targets: ["10.0.0.12:9100"]
        labels:
          instance: "node_b"
          host_id: "host_b"
```

- `exporter_target_id` 必须与 `multi-target.json` 的 `targets[].id` 完全一致；
- 每个数据库实例使用唯一的 `instance`；
- 需要主看板联动主机指标时，数据库目标和对应 node_exporter 目标必须配置相同的 `host_id`。示例中 `10.0.0.11`、`10.0.0.12` 是数据库实际运行的主机，`10.0.0.10` 是 Exporter 所在主机；按现场替换。未部署 node_exporter 时，删除该抓取任务；
- 不要漏掉 `exporter_target_id`，否则无法正确生成 `/metrics/<id>` 路径，抓取可能返回 404；
- `job_name` 建议统一为 `ograc`，与看板变量一致；
- 抓取间隔建议 15–30 秒；随附配置中的大部分查询间隔为 60 秒，两次抓取之间看到相同值是正常的；
- `scrape_timeout` 是 Prometheus 的 HTTP 抓取超时，和 Exporter 的 SQL/连接/网络超时相互独立。


### 7.3 配置校验、重载与验证

修改抓取配置后，先校验实际使用的配置文件：

```bash
promtool check config /etc/prometheus/prometheus.yml
```

校验通过后，按现场服务管理方式重载 Prometheus。直接启动的进程可向已核对的 Prometheus PID 发送 SIGHUP：

```bash
kill -HUP <Prometheus_PID>
```

systemd 单元配置了 `ExecReload` 时，也可执行相应服务的 `systemctl reload`；否则发送 SIGHUP 或安排重启。随后检查 `/targets` 及以下指标：

| 检查项 | 期望结果 |
| --- | --- |
| Prometheus Targets | 每个 ograc target 为 UP |
| `up{job="ograc"}` | 1 |
| `ograc_db_up{job="ograc"}` | 正常情况下为 1 |
| `ograc_query_success{job="ograc"}` | 一个采集周期后为 1 |
| `ograc_query_last_success_timestamp_seconds` | 首次成功后非零，按各查询成功采集周期更新 |

---

## 8. Grafana 接入

尚未安装 Grafana 时，先按 [Grafana 安装步骤](prometheus_components_installation.md#6-安装-grafana-并导入看板) 部署服务，再执行本章的数据源与看板配置。

1. 在 Grafana 中添加 Prometheus 数据源，URL 指向 Prometheus，例如 `http://10.0.0.20:9090`。
2. 导入 `config/grafana/detail.json`（数据库主看板，包含联动的主机 CPU、内存和网络面板）；需要独立主机看板时再导入 `config/grafana/node.json`。主机指标均需部署 node_exporter 并配置 Prometheus 抓取。
3. 看板内的数据源名写死为 `prometheus-ograc`，导入时不会弹出数据源选择。请先确保 Grafana 中存在同名 Prometheus 数据源，或在导入后修改面板数据源。
4. `detail.json` 的实例变量来自 `up`，默认仅匹配 `ograc` 和 `ograc_exporter`（正则为 `ograc|ograc_exporter`）；选择实例后，数据库类面板按 instance 过滤。
5. 主看板按指标类别分组，DRC 行默认折叠，采集健康行位于底部。`detail.json` 已同步 Counter 名称；从旧版本升级时请重新导入，不要混用旧看板。

主看板的主机面板通过隐藏变量 `host_id` 跟随数据库实例选择。该变量从所选数据库的 `up` 指标读取 `host_id`，再过滤 `job="node_exporter"` 的主机指标。`host_id` 表示数据库实际运行的主机，与 Exporter 进程所在主机无关；同一主机上的多个数据库可以共用该值，数据库与主机的 `instance` 名称不必相同。

部署时先按第 7.2 节补齐两类目标的 `host_id`，重载 Prometheus，并等待新标签被抓取，再导入新版看板。只替换仓库模板不会更新运行中的配置；新增标签前的历史数据没有 `host_id`，应切换到最近时段验证。

常用 PromQL 见第 12.2 节。看板、查询配置和 JAR 应来自同一兼容版本；使用同版本发布说明提供的指标清单核对指标含义和单位，不要直接套用旧版本名称。

如果页面显示 No data：

- 确认 Prometheus 数据源 URL 正确、Save & test 通过；
- 确认数据源名称是 `prometheus-ograc`，或已修改看板里的数据源；
- 确认时间范围覆盖最近采集周期；
- 确认 `instance` 变量选中的值在 Prometheus 中存在；
- 确认 job 名称与看板变量一致；
- 主机面板无数据时，检查 node_exporter 是否被抓取、两类目标的 `host_id` 是否一致，以及最近采集的 `up` 是否已有该标签。


---

## 9. 主机与 LUN 指标

主机指标需要在每台数据库主机安装 node_exporter，安装和抓取接入见 [node_exporter 安装步骤](prometheus_components_installation.md#3-安装-node_exporter)。

数据库指标之外，主机 CPU、内存、网络由 node_exporter 提供；LUN 状态由 textfile collector 补充。

发布包提供 `scripts/ograc_lun_disk_textfile.sh`。脚本支持精确路径，也支持 `/dev/disk/by-id` 下的通配模式：

先在每个数据库节点上，以有权读取 LUN 路径并写入 textfile 目录的账号手工执行。创建目录和设置权限可能需要管理员权限，路径按现场替换：

```bash
install -d /var/lib/node_exporter/textfile_collector
chmod +x /opt/ograc-exporter/scripts/ograc_lun_disk_textfile.sh
NODE_EXPORTER_TEXTFILE_DIR=/var/lib/node_exporter/textfile_collector \
OGRAC_LUN_DISKS="/dev/mapper/mpatha,/dev/mapper/mpathb,/dev/mapper/mpathc,/dev/mapper/mpathd" \
/opt/ograc-exporter/scripts/ograc_lun_disk_textfile.sh
cat /var/lib/node_exporter/textfile_collector/ograc_lun_disks.prom
```

验证后执行 `crontab -e`，将以下内容写入同一账号的 crontab。这是定时任务配置，不能直接粘贴到终端；变量写在 crontab 中，不依赖交互终端的 `export`：

```cron
NODE_EXPORTER_TEXTFILE_DIR=/var/lib/node_exporter/textfile_collector
OGRAC_LUN_DISKS=/dev/mapper/mpatha,/dev/mapper/mpathb,/dev/mapper/mpathc,/dev/mapper/mpathd
* * * * * /opt/ograc-exporter/scripts/ograc_lun_disk_textfile.sh
```

node_exporter 运行账号需能读取生成的 `.prom` 文件。部署后检查文件更新时间，确认定时任务持续执行。

node_exporter 启动参数：

```bash
node_exporter --collector.textfile.directory=/var/lib/node_exporter/textfile_collector
```

脚本生成 `$NODE_EXPORTER_TEXTFILE_DIR/ograc_lun_disks.prom`，指标包括：

- `ograc_lun_disk_present{disk="...",path="..."}`：单个 LUN 是否存在，1/0；
- `ograc_lun_disk_present_total`：当前存在的 LUN 数；
- `ograc_lun_disk_expected_total`：预期 LUN 数；
- `ograc_lun_disk_all_present`：是否全部存在，1/0。

Prometheus 抓取 node_exporter 的 9100 端口，`detail.json` 通过两类抓取目标共有的 `host_id` 将主机指标与数据库实例关联，配置示例见第 7.2 节。

---

## 10. 日常运维
### 10.1 启停与日志
+ systemd：`systemctl start/stop/restart/status ograc-exporter`；
+ 前台运行：日志直接输出到终端；
+ 后台运行：重定向到 `exporter.log`，建议配置 logrotate。

### 10.2 容量与性能
+ **采集线程池**：所有数据库目标共用一个固定线程池，默认 `collection_parallelism=4`，即最多 4 个查询同时执行；等待队列固定为 128，不提供配置项。
+ **连接**：每个正在执行的查询独占一个 JDBC 连接，完成后归还该目标的空闲连接池。连接数不再简单等于“查询数 × 目标数”，取决于并发上限、各目标空闲池和实际负载，但仍需为每个目标预留连接配额。
+ **探活与退避**：同一目标的探活和查询共享连接失败退避，失败后等待 5、10、20、40、60 秒，最高 60 秒；成功后重置。退避只限制重连，不改变采集间隔。
+ **采集间隔**：随附配置中的大部分查询每 60 秒采集一次，`DRC_BUF_SUMMARY` 为 300 秒；高频采集和大结果集查询会增加数据库压力，先在测试环境评估。
+ **超时**：`timeout_seconds` 只保证客户端中断读取，不保证服务端立即停止 SQL；它不等同于 `connect_timeout_seconds`、`socket_timeout_seconds` 或 Prometheus 的 `scrape_timeout`。
+ **刷新等待**：`/metrics_now/<id>` 最多等待固定的 10 秒，达到上限返回当前缓存，后台任务继续执行。
+ **标签基数**：慢 SQL 的 `SQL_ID`/`SQL_TEXT`、`DRC_BUF_INFO` 等明细标签可能产生大量时间序列；默认关闭逐页明细，排障时先设计数据库端过滤和行数上限。
+ **Counter**：累计指标按 Counter 暴露，数据库重启后允许归零；不要用 `rate()` 去套非 Counter 的瞬时值。

### 10.3 修改配置与热重载

未设置管理令牌时，热重载接口禁用，修改配置后重启 Exporter 即可。需要热重载时，在启动 Exporter 的同一环境中设置令牌：

```bash
export OGRAC_EXPORTER_RELOAD_TOKEN="$(openssl rand -hex 32)"
java -Dogracexporter.config=/opt/ograc-exporter/multi-target.json \
  -jar /opt/ograc-exporter/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar
```

上例以前台运行演示。通过 systemd 启动时，将同名变量写入权限受限的环境文件，并在服务单元使用 `EnvironmentFile` 引入；交互终端的变量不会自动传入 systemd。令牌在启动时读取，启用或更换令牌须重启。

保存 JSON 配置后，在 Exporter 所在机器执行请求。下例假定当前终端持有与启动时相同的令牌：

```bash
curl -fsS -X POST \
  -H "Authorization: Bearer $OGRAC_EXPORTER_RELOAD_TOKEN" \
  http://127.0.0.1:9853/-/reload
```

成功返回类似 `Configuration reloaded: targets=2 changed=1`。400 表示配置非法，旧配置继续生效；401 表示令牌不匹配，403 表示请求不是来自回环地址，503 表示启动时未设置令牌。

- 查询定义、目标连接信息和目标增删可以热重载；未变化目标保留现有采集任务。
- HTTP 监听端口及三个运行参数变更后应重启 Exporter；队列容量和刷新等待为固定值，不支持配置。
- 增删目标或修改 ID 后，还须同步 Prometheus 抓取配置并重载 Prometheus；修改端口也须同步抓取地址。
- Prometheus 配置使用第 7.3 节的方式校验并重载，不使用 Exporter 的令牌和接口。

### 10.4 升级
升级前先按第 5.4.2 节迁移旧配置，删除已移除参数，并核对三个运行参数的位置、类型和范围。
停止服务 → 备份 `multi-target.json`、实际使用的查询配置、`detail.json` 和当前 jar → 替换 jar → 同步查询配置和看板（尤其是 Counter 名称变化）→ `--check-config` → 启动 → 验证 `up`、`ograc_db_up`、`ograc_query_success`、Grafana 面板。

默认使用官方 JDBC `org.opengauss:opengauss-jdbc:8.0.0-RC1`。仅替换 JAR、不同步实际查询配置和看板，可能无法获得 Counter 或 `BUFFER_POOL_STATS` 的 `ID` 标签修复。

---

## 11. 常见问题
| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| Prometheus `up=0` | 进程未启动、端口不通、防火墙 | 查进程/端口/网络；本机 `curl /metrics/<id>` |
| `/metrics` 返回 404 | 访问了不带目标 id 的 `/metrics` | 改用 `/metrics/<id>`，并检查 `exporter_target_id` |
| `ograc_db_up=0` | JDBC URL、账号、网络或探活 SQL 失败 | 查 exporter 日志；用同一账号手工连接测试 |
| `ograc_query_success=0` | 视图/权限/SQL/超时 | 查 query 标签对应 SQL；看日志中的 stage 和 SQLState |
| Grafana 无数据 | 数据源、job、instance、时间范围 | 逐项核对；在 Prometheus 里先执行同样 PromQL |
| reload 返回 401/403/503 | Token 错、非回环、未设 Token | 本机执行；设置 `OGRAC_EXPORTER_RELOAD_TOKEN` |
| reload 返回 400 | 新配置非法，或修改了必须重启生效的参数 | 查看日志；配置错误应修正，运行参数变化则校验后重启，旧配置继续生效 |
| 启动或配置检查提示运行参数非法 | 旧字段未删除、参数位置错误、类型或范围错误 | 按第 5.4.2 节迁移，删除已移除字段，运行参数只放入口顶层 |
| 启动端口冲突 | 9853 被占用 | 换端口或停止占用进程 |
| 连接数耗尽 | 并发/空闲池/目标数过多 | 降低目标数或 `collection_parallelism`，并扩大数据库连接配额 |
| 查询成功但数值长时间不变 | 采集间隔未到、`/metrics/<id>` 只返回缓存、上游查询无变化 | 看 `ograc_query_last_success_timestamp_seconds`；必要时请求 `/metrics_now/<id>` |
| 看板指标名找不到 | 仍使用旧看板/旧查询配置，Counter 名称已变为 `_total` / `_counter_total` | 同步最新 `detail.json` 和查询配置；不要混用新旧名称 |
| `--check-config` 通过但采集失败 | 静态检查不连库、不执行 SQL | 检查网络、账号权限、视图和 SQL；看 `ograc_db_up`、`ograc_query_success` 与日志 |


---

## 12. 附录
### 12.1 默认查询
发布包 `config.json` 共 22 条查询，默认启用 21 条（`DRC_BUF_INFO` 关闭）。`CKPT_STATUS`、`SYS_EVENTS`、`LATCH_STATS`、`WAIT_STATS`、`DSS_TIME_STATS` 等累计列按 Counter 导出；`SESSION_GLOBAL_STATUS`、`CR_FILE_STATS` 的部分行按 `counter_rows` 导出；`BUFFER_POOL_STATS` 使用 `ID` 区分同名缓冲池。

`DRC_BUF_SUMMARY` 每 300 秒聚合一次 `DV_DRC_BUF_INFO`，单次超时 15 秒，只导出页面总数、最长队列、平均队列和排队页面数；空视图返回零值。逐页明细 `DRC_BUF_INFO` 默认关闭，对应明细面板默认无数据，不要为了消除 No data 直接开启百万页面的全量导出。

| 查询名 | 间隔(s) | 源视图 | 主要指标 |
| --- | ---: | --- | --- |
| `SESSION_ACTIVE_STATUS` | 60 | `DV_SESSIONS` | 活跃/总会话数 |
| `HIT_RATIO_STATS` | 60 | `DV_BUFFER_ACCESS_STATS` | 命中率 |
| `MEMORY_USAGE_STATS` | 60 | `DV_MEM_STATS` | 共享/会话内存 |
| `CKPT_STATUS` | 60 | `DV_CKPT_STATS` | 检查点刷盘/等待 |
| `USERS` | 60 | `DV_USERS` | 用户/失败登录 |
| `SESSION_GLOBAL_STATUS` | 60 | `DV_SYS_STATS` | 全局统计 |
| `CR_FILE_STATS` | 60 | `DV_SYS_STATS` | CR 池/CR 操作 |
| `DATA_FILE_STATS` | 60 | `DV_DATA_FILES` | 数据文件 |
| `DB_TABLE_STATS` | 60 | `DB_TABLES` | 表大小 |
| `SYS_EVENTS` | 60 | `DV_SYS_EVENTS` | 等待事件 |
| `LATCH_STATS` | 60 | `DV_LATCHS` | Latch |
| `WAIT_STATS` | 60 | `DV_WAIT_STATS` | 等待类统计 |
| `BUFFER_POOL_STATS` | 60 | `DV_BUFFER_POOL_STATS` | Buffer Pool |
| `BUFFER_PAGE_STATS` | 60 | `DV_BUFFER_PAGE_STATS` | 页面类型 |
| `DRC_INFO_STATS` | 60 | `DV_DRC_INFO` | DRC 资源数量 |
| `DRC_RES_RATIO` | 60 | `DV_DRC_RES_RATIO` | DRC 使用率 |
| `DRC_BUF_SUMMARY` | 300 | `DV_DRC_BUF_INFO` | DRC 队列汇总 |
| `DRC_BUF_INFO` | 60 | `DV_DRC_BUF_INFO` | 关闭：页面明细 |
| `DRC_LOCAL_LOCK_INFO` | 60 | `DV_DRC_LOCAL_LOCK_INFO` | 本地锁 |
| `DSS_TIME_STATS` | 60 | `DV_DSS_TIME_STATS` | DSS IO 等待 |
| `SLOW_SQL` | 60 | `DV_SLOW_SQL` | 慢 SQL Top10 |
| `LOG_FILE_STATS` | 60 | `DV_LOG_FILES` | 日志文件 |


### 12.2 常用 PromQL
```promql
# 抓取是否成功
up{job="ograc"}

# 数据库探活
ograc_db_up{job="ograc"}

# 查询失败
ograc_query_success{job="ograc"} == 0

# 关键查询是否陈旧
time() - ograc_query_last_success_timestamp_seconds{job="ograc",query="SESSION_GLOBAL_STATUS"} > 180

# TPS（Counter，commits 是 counter_rows 选中的行）
rate(SESSION_GLOBAL_STATUS__VALUE_counter_total{job="ograc",NAME="commits"}[5m])

# 检查点刷盘速率（整列 Counter）
rate(CKPT_STATUS__FLUSH_PAGES_total{job="ograc"}[5m])

# 等待次数（整列 Counter）
rate(SYS_EVENTS__TOTAL_WAITS_total{job="ograc"}[5m])
```

部署文件清单见第 4.1 节，文件修改后的生效方式见第 4.1.1 节。

### 12.3 上线检查表
| 检查项 | 完成标准 |
| --- | --- |
| 配置检查 | `--check-config` 返回 0 |
| 进程启动 | 端口监听，日志无异常 |
| 本机抓取 | HTTP 返回 200，并完成下行的数据库和查询健康检查 |
| Prometheus | target UP，`up=1` |
| 查询健康 | 数据库探活为 1，各启用查询成功，最后成功时间按查询周期更新 |
| Grafana | 数据源名为 `prometheus-ograc`，能选择 instance 并看到数据 |
| Counter | `_total` / `_counter_total` 指标存在，看板已同步 |
| 权限与安全 | 只读账号、配置文件权限 600、指标接口仅内网 |


---
