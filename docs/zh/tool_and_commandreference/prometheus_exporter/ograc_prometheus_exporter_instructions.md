# oGRAC Prometheus Exporter 使用说明

本文说明 oGRAC Exporter 的配置、采集和使用。尚未部署监控平台时，先参考 [Prometheus 监控组件安装部署](prometheus_components_installation.md)，按需安装以下组件；已有监控平台时，配置抓取任务和看板即可。安装顺序为采集组件、Prometheus、Grafana。

| 监控需求 | 安装部署参考 |
| --- | --- |
| 数据库指标采集与存储 | [安装 Prometheus](prometheus_components_installation.md#5-安装与配置-prometheus) |
| 监控指标可视化 | [安装 Grafana 并导入看板](prometheus_components_installation.md#6-安装-grafana-并导入看板) |
| 主机资源与 LUN 状态监控 | [安装 node_exporter](prometheus_components_installation.md#3-安装-node_exporter)；LUN 脚本配置见本文第 9 章 |
| 短期任务指标推送 | [安装 Pushgateway](prometheus_components_installation.md#4-安装-pushgateway仅短期任务需要)（可选） |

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
首次部署先完成第 3 章的账号准备和第 4.1 节的源码编译、配置修改。以下命令在 Exporter 源码目录执行。本文统一采用多目标配置；只有一个数据库时，在 `targets` 中保留一个目标即可。随后按下面 5 步操作。

| 步骤 | 操作 | 说明 |
| --- | --- | --- |
| 1 | 准备环境 | JDK 8+；能访问 oGRAC 的 JDBC 端口；准备具备查询权限的账号 |
| 2 | 准备配置 | 准备 `multi-target.json`（入口）和 `config.json`（公共查询） |
| 3 | 静态检查 | `--check-config`，只校验配置，不连接数据库 |
| 4 | 启动 | `java -jar ...` |
| 5 | 验证 | `curl http://127.0.0.1:9853/metrics/cluster_a_db1` |

```bash
# 1) 静态检查
java -Dogracexporter.config=config/exporter/multi-target.json \
     -jar target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar --check-config

# 2) 启动
java -Dogracexporter.config=config/exporter/multi-target.json \
     -jar target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar

```

保持 Exporter 在该终端运行，另开一个终端执行以下验证命令：

```bash
# 3) 抓取指标（cluster_a_db1 换成实际 targets[].id）
curl -fsS http://127.0.0.1:9853/metrics/cluster_a_db1 | head

# 4) 查看查询健康
curl -fsS http://127.0.0.1:9853/metrics/cluster_a_db1 | grep '^ograc_query_'
```

接口返回指标只说明 HTTP 服务可访问。等待首次采集完成后，还需确认 `ograc_db_up=1`、各启用查询的 `ograc_query_success=1`，确认最后成功时间更新，可判断采集正常。

## 2. 组件与运行方式
Exporter 位于 Prometheus 和被监控的 oGRAC 数据库之间。Prometheus 主动访问 Exporter 的 HTTP 接口，Exporter 通过 JDBC 查询 oGRAC，把查询结果转换为 Prometheus 指标。

![组件关系](images/component-relationship.png)

**图 1 组件关系**

| 组件 | 职责 |
| --- | --- |
| oGRAC 数据库 | 被监控对象，提供 DV_* 等系统视图 |
| oGRAC Exporter | 执行配置化 SQL，暴露 `/metrics/<id>`，维护查询健康指标 |
| Prometheus Server | 抓取、存储时序数据 |
| Grafana | 看板展示，按 instance 切换目标 |
| node_exporter | 可选，补充主机 CPU/内存/网络和 LUN textfile 指标 |
| Pushgateway | 可选，接收短期任务主动推送的指标 |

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
建议使用专用的监控账号，授予连接和采集 SQL 所需视图的查询权限：

+ 连接 oGRAC 的权限；
+ 对 exporter 查询涉及的 `DV_*` 视图/系统表的 `SELECT` 权限；

内置查询访问 `DV_SESSIONS`、`DV_SYS_STATS`、`DV_LATCHS`、`DB_TABLES` 等视图，探活还访问 `SYS.SYS_DUMMY`。根据实际启用的查询逐项授予读取权限，并使用监控账号执行这些 SQL 验证。若视图名无法解析，先核对当前版本的对象归属和公共同义词，再使用实际 schema 限定名称。

以下为部分授权示例。`MONITOR_USER` 应替换为已按现场规范创建的专用账号：

```sql
GRANT CREATE SESSION TO MONITOR_USER;
GRANT SELECT ON SYS.SYS_DUMMY TO MONITOR_USER;
GRANT SELECT ON SYS.DV_SESSIONS TO MONITOR_USER;
GRANT SELECT ON SYS.DV_SYS_STATS TO MONITOR_USER;
```

其余对象以实际查询配置为准。授权后仍提示权限不足时，应核对当前数据库的视图访问要求。

---

## 4. 安装与启动
### 4.1 准备文件
获取 [oGRAC-common-tools 仓库](https://gitcode.com/opengauss/oGRAC-common-tools)，进入 `tools/oGRAC-prometheus-exporter` 目录，按下文编译生成 `ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar`。配置文件、看板和脚本均位于该目录下。

需要 Git、JDK 8+ 和 Maven 3.6+。执行：

```bash
git clone https://gitcode.com/opengauss/oGRAC-common-tools.git
cd oGRAC-common-tools/tools/oGRAC-prometheus-exporter
```

Exporter 运行需要前两个 JSON 文件；接入 Prometheus 和 Grafana 时，使用对应配置及看板。

| 文件及仓库链接 | 何时需要 | 用途 |
| --- | --- | --- |
| [multi-target.json](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/config/exporter/multi-target.json) | 必需 | 多目标入口：数据库连接、端口、运行参数与公共查询配置路径 |
| [config.json](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/config/exporter/config.json) | 必需 | 所有目标共用的 SQL 查询、间隔与指标定义 |
| [prometheus.yml](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/config/prometheus/prometheus.yml) | 接入 Prometheus 时 | 抓取配置参考；仅保留 `global` 与 `scrape_configs`，按第 7 章调整 |
| [detail.json](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/config/grafana/detail.json) | 使用数据库看板时 | 数据库主看板，包含通过 `host_id` 联动的主机面板 |
| [node.json](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/config/grafana/node.json) | 可选 | 独立主机看板 |
| [ograc_lun_disk_textfile.sh](https://gitcode.com/opengauss/oGRAC-common-tools/blob/master/tools/oGRAC-prometheus-exporter/scripts/ograc_lun_disk_textfile.sh) | 采集 LUN 存在性时 | 配合 node_exporter 的 textfile collector 生成 LUN 指标 |

需要 LUN 采集时，还须将脚本复制到每台需检查 LUN 的数据库节点，放置在 `/opt/ograc-monitoring/node_exporter/`；配置与面板说明见[第 9.2 节](#92-lun-采集与自定义面板可选)。

入口和查询配置位于 `config/exporter/`。Prometheus 配置放在其实际配置目录，看板文件上传到 Grafana。

下文 Exporter 命令均在克隆后的 `oGRAC-common-tools/tools/oGRAC-prometheus-exporter` 目录执行。后台启动日志保存在该目录的 `exporter.log`。

默认 JDBC 依赖为 `org.opengauss:opengauss-jdbc:8.0.0-RC1`。可通过以下任一方式获取驱动：

- 从 [官方测试包目录](https://download-opengauss.osinfra.cn/archive_test/8.0.0-RC1/) 可按操作系统和架构选择最新版本 JDBC 压缩包，解压取得 `opengauss-jdbc-8.0.0-RC1.jar`。
- 从 [openGauss-connector-jdbc 仓库](https://gitcode.com/opengauss/openGauss-connector-jdbc) 获取 8.0.0-RC1 源码并构建jdbc。

在 Exporter 源码目录执行以下命令，将 `-Dfile` 替换为实际 JAR 路径，安装驱动并构建 Exporter：

```bash
mvn install:install-file \
  -Dfile=/absolute/path/to/opengauss-jdbc-8.0.0-RC1.jar \
  -DgroupId=org.opengauss -DartifactId=opengauss-jdbc \
  -Dversion=8.0.0-RC1 -Dpackaging=jar -DgeneratePom=true
mvn clean package
```

编译生成的 `target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar` 已包含 JDBC 驱动。

构建完成后，按第 5 章编辑 `config/exporter/multi-target.json` 中的数据库地址、账号和口令：

```bash
vi config/exporter/multi-target.json
```

运行账号须能读取连接与查询配置，并能在 Exporter 目录写入日志。配置文件包含明文口令时，建议执行 `chmod 600 config/exporter/multi-target.json`；文件所有者须为 Exporter 运行账号。

运行所需文件位于：

```text
oGRAC-prometheus-exporter/
├── config/exporter/
│   ├── multi-target.json
│   └── config.json
├── scripts/ograc_lun_disk_textfile.sh
└── target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar
```

#### 4.1.1 配置文件分工

| 文件 | 用途 |
| --- | --- |
| `multi-target.json` | 数据库连接、端口、运行参数和查询文件路径 |
| `config.json` | SQL、采集间隔、指标及标签 |
| `prometheus.yml` | Prometheus 抓取目标和标签 |
| `detail.json` / `node.json` | Grafana 看板 |
| `scripts/ograc_lun_disk_textfile.sh` | LUN 采集脚本 |

### 4.2 配置路径
本文将多目标入口命名为 `multi-target.json`，启动时通过 `-Dogracexporter.config` 指定；文件名可以自定义。

```bash
# Linux
java -Dogracexporter.config=config/exporter/multi-target.json \
     -jar target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar
```

`multi-target.json` 里的 `query_config_file` 用相对路径指向同目录的 `config.json`；部署时确认该路径存在、可读。

### 4.3 静态检查
启动前执行 `--check-config` 可校验目标定义的 `jdbc:` 前缀、`driver_class` 是否可加载。

```bash
java -Dogracexporter.config=config/exporter/multi-target.json \
     -jar target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar --check-config
echo "exit=$?"
```

预期输出类似：

```text
Using config file: config/exporter/multi-target.json
Configuration is valid: targets=2 queries=42 port=9853
exit=0
```

`queries` 是所有目标查询数的总和。例如 2 个目标共用 21 条查询，显示 `queries=42`。

### 4.4 启动方式
前台启动（调试用）：

```bash
java -Dogracexporter.config=config/exporter/multi-target.json \
     -jar target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar
```

后台启动：

```bash
nohup java -Dogracexporter.config=config/exporter/multi-target.json \
  -jar target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar \
  > exporter.log 2>&1 &
```

指定端口：

```bash
# Java 属性
java -Dogracexporter.port=9853 -Dogracexporter.config=config/exporter/multi-target.json \
     -jar target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar

# 环境变量
OGRAC_EXPORTER_PORT=9853 java -Dogracexporter.config=config/exporter/multi-target.json \
     -jar target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar
```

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

- `query_config_file` 指向公共查询配置，路径**相对于多目标入口配置文件所在目录**；公共查询配置保存 `queries`、`timeout_seconds` 等公共项，连接信息放在 `targets` 里。
- `targets[].config_file` 可选；指定后会覆盖 `query_config_file`，适合该目标需要独立 SQL 的场景。
- `id` 只能包含字母、数字、下划线和连字符，且必须唯一；转成大写并将 `-` 替换为 `_` 后也须唯一，例如 `a-b` 与 `a_b` 不能同时使用。
- `id` 同时用于 `/metrics/<id>` 路径。
- 每个目标填写 `hostname`；默认值为 Exporter 所在主机的主机名。
- 只提供 `/metrics/<id>` 和 `/metrics_now/<id>` 接口。
- `collection_parallelism`、`connect_timeout_seconds`、`socket_timeout_seconds` 仅在入口顶层配置，所有目标共用；写在查询文件或 `targets[]` 中会报错。SQL 执行超时 `timeout_seconds` 则在公共或目标独立查询文件中设置，单条 SQL 可覆盖。

#### 5.1.1 目标级环境变量（可选）

环境变量可覆盖 `multi-target.json` 中指定目标的连接配置。以 `id` 为 `cluster_a_db1` 的目标为例，保留其余连接信息，用环境变量提供数据库口令。

如果 Exporter 已运行，先按第 10.4 节停止原进程。在 Exporter 源码目录的同一终端设置实际口令并启动：

```bash
export OGRAC_TARGET_CLUSTER_A_DB1_PASSWORD='替换为实际数据库口令'
nohup java -Dogracexporter.config=config/exporter/multi-target.json \
  -jar target/ograc-prometheus-exporter-1.0.0-jar-with-dependencies.jar \
  > exporter.log 2>&1 &
```

该变量优先于该目标的 JSON `password`，JSON 中可省略该字段。变量未设置或为空时，使用 JSON 中的值。修改环境变量后需重新启动 Exporter。

支持的变量如下。其他目标将变量名中的 `CLUSTER_A_DB1` 替换为对应目标 ID：字母转为大写，`-` 替换为 `_`。

| 环境变量（以 `cluster_a_db1` 为例） | 覆盖字段 |
| --- | --- |
| `OGRAC_TARGET_CLUSTER_A_DB1_JDBC_URL` | `jdbc_url` |
| `OGRAC_TARGET_CLUSTER_A_DB1_USER` | `username` |
| `OGRAC_TARGET_CLUSTER_A_DB1_PASSWORD` | `password` |
| `OGRAC_TARGET_CLUSTER_A_DB1_DRIVER_CLASS` | `driver_class` |
| `OGRAC_TARGET_CLUSTER_A_DB1_HOSTNAME` | `hostname` |

### 5.2 查询字段

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | 否 | 查询名，默认用 `prefix` 或 `query_<序号>`；重名会追加 `#2` |
| `sql` | 是 | 只读 SQL；多条前置语句用分号加空格分隔，最后一条用于采集 |
| `interval` | 否 | 采集间隔，默认 60 秒；仅接受 1～86400 秒的整数，表示本次采集完成后到下次自动采集的等待时间，与 Prometheus 抓取周期分别生效 |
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
| `multi_row` | 否 | 是否处理所有结果行，默认 `false`；使用 SQL 标签列时自动处理所有行，无 SQL 行标签且启用时，第一列用于生成指标行名 |


### 5.3 结果映射

| 模式 | 配置 | 指标值 | 标签 |
| --- | --- | --- | --- |
| 显式值列 | 配置 `value_columns` | `value_columns` 指定的列 | 其余结果列 |
| 标签列 | 只配置 `label_columns` | 标签列之外的数值列 | 配置的标签列 |
| 自动 | 两者都不配置 | 所有数值列 | 无 SQL 行标签 |

显式值列和标签列模式在存在标签列时处理所有行；自动模式默认只处理第一行，`multi_row=true` 时处理所有行并用第一列作为行名。设置 `value_columns` 时 `label_columns` 被忽略，其余结果列作为标签；没有标签列时默认只处理第一行，可用 `multi_row` 处理所有行。

对于已选作指标值的结果列，当前实现按以下规则转换：

- SQL `NULL` 和空字符串（包括仅包含空白的字符串）转换为 `0`。查询应明确区分“没有数据”和业务上的零值。
- 数值及可解析的数字字符串按浮点数导出；无法解析的值跳过。布尔值转换为 `1` 或 `0`。自动模式和标签列模式按结果列类型选取数值列。
- 大整数和高精度小数转换为浮点数时可能损失精度，不适合依赖逐位精确数值的场景。
- Counter 列返回 `NULL` 或空字符串时也会变为 `0`，可能在时序上表现为累计值归零。应在 SQL 中根据实际业务含义处理空值。

#### 5.3.1 Counter 指标

默认配置把累计次数、累计耗时等列配置为 Counter，例如检查点、等待事件、Latch、`SESSION_GLOBAL_STATUS`、`CR_FILE_STATS`。Counter 导出数据库累计值；数据库重启后允许归零。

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

选中的行额外暴露 `<原指标名>_counter_total`，同时保留原 Gauge；不要把 Gauge 与 Counter 相加。`counter_rows` 要求查询带 `NAME` 标签，映射的列名必须大写，且不能与 `counter_columns` 重复。

对配置为 Counter 的样本，若返回负值或非有限值，Exporter 会移除该指标对应标签组合的异常样本。该查询本轮的 ograc_query_success 为 0，最后成功时间保持不变。

### 5.4 高级配置：并发、超时与参数优先级

多目标运行参数只在入口 `multi-target.json` 顶层设置。省略参数时使用下列默认值：

| 参数 | 默认值 | 允许范围 | 作用 |
| --- | ---: | --- | --- |
| `collection_parallelism` | 4 | 1～16 的整数 | 所有数据库目标共用的 SQL 采集并发上限 |
| `connect_timeout_seconds` | 5 秒 | 1～30 的整数，单位为秒 | 传给 JDBC 驱动的连接超时 |
| `socket_timeout_seconds` | 15 秒 | 1～120 的整数，单位为秒 | 传给 JDBC 驱动的网络读取超时 |

参数须为表中范围内的 JSON 整数。

HTTP 监听端口由入口的 `port` 指定，默认 9853；应选择可用的 TCP 端口。`socket_timeout_seconds` 限制网络读取等待，`timeout_seconds` 限制 SQL 执行等待。

全局环境变量：

| 环境变量 | 说明 |
| --- | --- |
| `OGRAC_EXPORTER_PORT` | HTTP 端口，优先级最高 |
| `PORT` | 通用端口变量 |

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

运行参数从入口顶层读取；SQL 参数按第 5.4.1 节配置。

#### 5.4.1 配置文件分工

| 配置内容 | 配置位置 |
| --- | --- |
| HTTP 端口 `port`、三个运行参数、公共查询路径 `query_config_file` | `multi-target.json` 顶层 |
| 目标 ID、连接地址、账号、口令、驱动、主机标签及独立查询路径 `config_file` | `multi-target.json` 的 `targets[]` |
| `queries` 和 SQL 默认执行超时 `timeout_seconds` | 公共 `config.json` 或目标独立查询文件 |

`targets[].config_file` 指定该目标使用的查询文件。

公共查询配置示例：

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

`timeout_seconds` 可省略；填写时须为非负整数，单位为秒。查询文件顶层默认 5 秒，单条查询未设置时继承顶层值。`timeout_seconds=0` 表示禁用 SQL 执行超时；建连、网络读取和 Prometheus HTTP 抓取各使用对应的超时配置。

### 5.5 高级配置：新增一个指标

在公共查询配置的 `queries` 数组中增加一个对象，重启后生效：

```json
{
  "name": "MY_METRIC",
  "interval": 60,
  "enabled": true,
  "prefix": "MY_METRIC",
  "label_columns": ["NAME"],
  "value_columns": ["VALUE"],
  "sql": "SELECT NAME, VALUE FROM DV_MY_VIEW ORDER BY NAME LIMIT 0, 100"
}
```

示例最多采集 100 行，过滤和聚合方式见第 5.5.1 节。新增前先用监控账号在数据库里执行 SQL，确认视图存在、权限足够、指标值列为数值类型；再用 `--check-config` 校验配置结构。

#### 5.5.1 过滤、行数限制与聚合

大结果集查询应根据指标用途设置采集范围，语法见 [SELECT](../../sql_reference/statements/select.md)。

对按行标签导出的普通 Gauge 查询，每行标签组合唯一时，单次业务时间序列数约为“返回行数 × 数值列数量”。例如，100 行结果、3 个数值列约产生 300 条时间序列。

例如，全量查询会话明细并以会话 ID、SQL ID 等取值多且持续变化的字段作为标签，会不断产生新时间序列，增加 Prometheus 的内存、存储和查询开销，并可能拖慢抓取。`LIMIT` 仅限制单次行数，仍需控制标签取值和变化。

明细查询建议先以 100 行试采集，再根据数值列数量、标签变化、抓取耗时和数据库负载调整行数上限。100 行是建议起点；实际采集范围应满足指标用途。

**条件过滤**：使用 `WHERE` 选择需要监控的对象，例如仅查询存在排队请求的页面：

```sql
SELECT FILE_ID, PAGE_ID, CONVERTQ_LEN
FROM DV_DRC_BUF_INFO
WHERE CONVERTQ_LEN > 0;
```

**明细行数上限**：使用 `ORDER BY` 和 `LIMIT`，例如按排队长度最多取 100 个页面：

```sql
SELECT FILE_ID, PAGE_ID, CONVERTQ_LEN
FROM DV_DRC_BUF_INFO
WHERE CONVERTQ_LEN > 0
ORDER BY CONVERTQ_LEN DESC, FILE_ID, PAGE_ID
LIMIT 0, 100;
```

100 为示例上限，应按采集需求设置。返回结果仅代表选中的明细。

**聚合采集**：按状态、类型等取值数量少的维度分组，例如统计各状态的会话数量：

```sql
SELECT STATUS, COUNT(*) AS SESSION_COUNT
FROM DV_SESSIONS
GROUP BY STATUS;
```

配置 `label_columns: ["STATUS"]`、`value_columns: ["SESSION_COUNT"]`。`GROUP BY` 的返回行数取决于分组数量。

行数限制和聚合仍可能扫描大量数据，启用前应验证 SQL 执行耗时、返回行数和数据库负载。

---

## 6. 接口与验证
| 路径 | 说明 |
| --- | --- |
| `/metrics/<id>` | 返回指定目标的缓存指标；未知 id 返回 404 |
| `/metrics_now/<id>` | 刷新并返回指定目标；距上次成功超过 5 秒才刷新，最多等待固定的 10 秒，超时返回当前缓存 |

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
| `ograc_query_success` | 最近一次采集是否成功；零行也算成功 | 0 表示查询失败、超时或异常样本 |
| `ograc_query_last_success_timestamp_seconds` | 最后一次成功的 Unix 时间戳；失败不覆盖 | 连续两个配置采集周期未更新时，可检查查询状态和日志 |
| `ograc_query_duration_seconds` | 最近一次已完成采集尝试的耗时（秒） | 耗时较高时，结合日志检查各阶段耗时 |
| `ograc_db_up` | 独立 JDBC 连接执行 `SELECT 1 FROM SYS.SYS_DUMMY`；每次探活结束后间隔 15 秒再探测 | 0 表示数据库连接/探活失败 |

查询执行、超时或结果读取失败时，清除该查询的业务指标，保留健康指标；后续采集成功后恢复导出。个别值无法解析，或 Counter 值为负数、非有限值时，仅移除对应样本，其余合法样本正常导出。

上述异常均使 `ograc_query_success=0`，最后成功时间保持不变。停止导出样本不影响 Prometheus 已存储的历史数据。

首次采集完成前，查询状态和耗时均为 0，应在首次采集完成后检查查询状态。

Prometheus 的 `up` 只表示是否抓到了 Exporter。数据库不可达时，Exporter 仍可能正常提供 `/metrics/<id>`，此时 `up=1` 但 `ograc_db_up=0`；判断数据库和查询状态要看 `ograc_db_up`、`ograc_query_success` 和 `last_success`。

---

## 7. Prometheus 接入

按第 7.2 节配置数据库与主机抓取任务，替换示例 IP 和端口。

### 7.1 组件安装

安装和启动步骤见 [Prometheus 安装部署](prometheus_components_installation.md#5-安装与配置-prometheus)。

### 7.2 抓取配置

使用 [抓取配置示例](prometheus_components_installation.md#53-步骤三配置抓取任务)，替换 Exporter 和数据库主机地址。配置要求：

- 每个数据库目标设置唯一的 `instance`；`exporter_target_id` 与 `multi-target.json` 的 `targets[].id` 一致。
- `ograc` 任务通过 `exporter_target_id` 将抓取路径设置为 `/metrics/<id>`。
- 使用随附看板时，数据库抓取任务的 `job_name` 设置为 `ograc`。
- 联动主机面板时，数据库目标和对应 node_exporter 目标配置相同的 `host_id`。
- 示例抓取周期为 15 秒；查询按自己的 `interval` 更新，两次抓取之间可返回相同值。

### 7.3 配置校验、重载与验证

修改抓取配置后，可校验实际使用的配置文件：

```bash
/opt/ograc-monitoring/prometheus/promtool check config /opt/ograc-monitoring/prometheus/prometheus.yml
```

校验通过后，按现场服务管理方式重载 Prometheus。直接启动的进程可向已核对的 Prometheus PID 发送 SIGHUP：

```bash
kill -HUP <Prometheus_PID>
```

随后检查 `/targets` 及以下指标：

| 检查项 | 期望结果 |
| --- | --- |
| Prometheus Targets | 每个 ograc target 为 UP |
| `up{job="ograc"}` | 1 |
| `ograc_db_up{job="ograc"}` | 正常情况下为 1 |
| `ograc_query_success{job="ograc"}` | 一个采集周期后为 1 |
| `ograc_query_last_success_timestamp_seconds` | 首次成功后非零，按各查询成功采集周期更新 |

---

## 8. Grafana 接入

安装、数据源配置和看板导入步骤见 [Grafana 安装与看板导入](prometheus_components_installation.md#6-安装-grafana-并导入看板)。随附看板要求：

- 数据源名称为 `prometheus-ograc`。
- 数据库抓取任务使用 `job_name: ograc`，每个数据库目标使用唯一的 `instance`。
- 主机面板需要 node_exporter；数据库与对应主机目标的 `host_id` 必须一致。

页面显示 No data 时，检查数据源连接测试、所选实例和时间范围，并在 Prometheus 中查询对应指标。只有主机面板无数据时，检查 node_exporter 的抓取状态和两侧 `host_id`。

常用 PromQL 见第 12.2 节。

---

## 9. 主机与 LUN 指标

### 9.1 主机指标

在需要监控的数据库主机安装 node_exporter，由 Prometheus 抓取其 `node_*` 指标。安装和抓取配置见 [node_exporter 安装步骤](prometheus_components_installation.md#3-安装-node_exporter)。`detail.json` 的 CPU、内存和网络面板通过 `host_id` 关联主机，配置见第 7.2 节；`node.json` 提供独立主机看板。

### 9.2 LUN 采集与自定义面板（可选）

`scripts/ograc_lun_disk_textfile.sh` 仅检查指定 lun 路径是否存在。脚本分发、权限、定时任务、node_exporter 启动及验证见[组件部署第 3.3–3.5 节](prometheus_components_installation.md#33-步骤三配置-lun-采集可选)。

脚本生成 `$NODE_EXPORTER_TEXTFILE_DIR/ograc_lun_disks.prom`，指标包括：

| 指标 | 含义 |
| --- | --- |
| `ograc_lun_disk_present{disk="...",path="..."}` | 路径存在为 1，否则为 0；`disk` 为配置项，`path` 为实际匹配路径，未找到时为空 |
| `ograc_lun_disk_present_total` | 当前存在的配置项数量 |
| `ograc_lun_disk_expected_total` | 配置的非空路径项数量 |
| `ograc_lun_disk_all_present` | 配置项非空且全部存在时为 1，否则为 0 |

LUN 路径由用户选择，因此 `node.json` 和 `detail.json` 未内置 LUN 面板。导入看板前，在 Prometheus 查询 `ograc_lun_disk_present{job="node_exporter"}`，确认已采集到指标。

将下面 JSON 保存为 `ograc-lun.json`，通过 **Dashboards → New → Import** 导入为独立看板。具体操作见[看板导入步骤](prometheus_components_installation.md#66-步骤六导入看板)。

看板使用 `prometheus-ograc` 数据源，导入前确认其连接测试通过。查询使用 `job="node_exporter"`，实际任务名不同时修改查询条件。

按本文示例，脚本每分钟检查一次，Prometheus 每 15 秒抓取一次，看板每分钟刷新，默认显示最近 24 小时。时间轴显示各路径的历史状态，无数据不等于路径缺失。

历史来自 Prometheus 抓取结果，可能遗漏短暂变化。脚本停止后旧值仍可能保留，应结合“距最近文件更新”判断；达到 3 分钟时该卡片标红。

```json
{
  "title": "oGRAC LUN 路径检查",
  "schemaVersion": 38,
  "version": 4,
  "refresh": "1m",
  "time": {
    "from": "now-24h",
    "to": "now"
  },
  "panels": [
    {
      "id": 1,
      "title": "预期路径数",
      "type": "stat",
      "datasource": "prometheus-ograc",
      "gridPos": {
        "h": 4,
        "w": 6,
        "x": 0,
        "y": 0
      },
      "targets": [
        {
          "refId": "A",
          "expr": "ograc_lun_disk_expected_total{job=\"node_exporter\"}",
          "instant": true,
          "range": false,
          "legendFormat": "{{instance}}",
          "interval": "15s"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short",
          "decimals": 0,
          "min": 0,
          "noValue": "无数据",
          "color": {
            "mode": "fixed",
            "fixedColor": "blue"
          },
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 1
              }
            ]
          }
        },
        "overrides": []
      },
      "options": {
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "colorMode": "value",
        "graphMode": "none",
        "textMode": "value_and_name",
        "text": {
          "titleSize": 13,
          "valueSize": 26
        }
      }
    },
    {
      "id": 2,
      "title": "存在路径数",
      "type": "stat",
      "datasource": "prometheus-ograc",
      "gridPos": {
        "h": 4,
        "w": 6,
        "x": 6,
        "y": 0
      },
      "targets": [
        {
          "refId": "A",
          "expr": "ograc_lun_disk_present_total{job=\"node_exporter\"}",
          "instant": true,
          "range": false,
          "legendFormat": "{{instance}}",
          "interval": "15s"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short",
          "decimals": 0,
          "min": 0,
          "noValue": "无数据",
          "color": {
            "mode": "fixed",
            "fixedColor": "blue"
          },
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 1
              }
            ]
          }
        },
        "overrides": []
      },
      "options": {
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "colorMode": "value",
        "graphMode": "none",
        "textMode": "value_and_name",
        "text": {
          "titleSize": 13,
          "valueSize": 26
        }
      }
    },
    {
      "id": 3,
      "title": "缺失路径数",
      "type": "stat",
      "datasource": "prometheus-ograc",
      "gridPos": {
        "h": 4,
        "w": 6,
        "x": 12,
        "y": 0
      },
      "targets": [
        {
          "refId": "A",
          "expr": "ograc_lun_disk_expected_total{job=\"node_exporter\"} - ograc_lun_disk_present_total{job=\"node_exporter\"}",
          "instant": true,
          "range": false,
          "legendFormat": "{{instance}}",
          "interval": "15s"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short",
          "decimals": 0,
          "min": 0,
          "noValue": "无数据",
          "color": {
            "mode": "thresholds"
          },
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 1
              }
            ]
          }
        },
        "overrides": []
      },
      "options": {
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "colorMode": "value",
        "graphMode": "none",
        "textMode": "value_and_name",
        "text": {
          "titleSize": 13,
          "valueSize": 26
        }
      }
    },
    {
      "id": 4,
      "title": "距最近文件更新",
      "type": "stat",
      "datasource": "prometheus-ograc",
      "gridPos": {
        "h": 4,
        "w": 6,
        "x": 18,
        "y": 0
      },
      "targets": [
        {
          "refId": "A",
          "expr": "time() - node_textfile_mtime_seconds{job=\"node_exporter\",file=\"/var/lib/node_exporter/textfile_collector/ograc_lun_disks.prom\"}",
          "instant": true,
          "range": false,
          "legendFormat": "{{instance}}",
          "interval": "15s"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "s",
          "decimals": 0,
          "min": 0,
          "noValue": "无数据",
          "color": {
            "mode": "thresholds"
          },
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 180
              }
            ]
          }
        },
        "overrides": []
      },
      "options": {
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "colorMode": "value",
        "graphMode": "none",
        "textMode": "value_and_name",
        "text": {
          "titleSize": 13,
          "valueSize": 26
        }
      }
    },
    {
      "id": 5,
      "title": "各路径检查历史",
      "description": "按主机和配置路径逐行展示。绿色=路径存在，红色=路径缺失；无数据不代表缺失。仅表示路径存在性。",
      "type": "state-timeline",
      "datasource": "prometheus-ograc",
      "gridPos": {
        "h": 9,
        "w": 24,
        "x": 0,
        "y": 4
      },
      "targets": [
        {
          "refId": "A",
          "expr": "min without (path) (ograc_lun_disk_present{job=\"node_exporter\"})",
          "instant": false,
          "range": true,
          "legendFormat": "{{instance}} {{disk}}",
          "interval": "15s"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "mappings": [
            {
              "type": "value",
              "options": {
                "0": {
                  "text": "路径缺失",
                  "color": "red"
                },
                "1": {
                  "text": "路径存在",
                  "color": "green"
                }
              }
            }
          ],
          "noValue": "无数据",
          "custom": {
            "fillOpacity": 80,
            "lineWidth": 0,
            "spanNulls": false
          },
          "color": {
            "mode": "thresholds"
          },
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "red",
                "value": null
              },
              {
                "color": "green",
                "value": 1
              }
            ]
          }
        },
        "overrides": []
      },
      "options": {
        "mergeValues": true,
        "showValue": "never",
        "rowHeight": 0.75,
        "alignValue": "left",
        "legend": {
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      }
    }
  ]
}
```

---

## 10. 日常运维
### 10.1 启停与日志
+ 前台运行：日志直接输出到终端；
+ 后台运行：重定向到 `exporter.log`，建议配置 logrotate。

### 10.2 采集负载

缩短采集间隔、增加并发或查询结果行数会增加数据库负载，调整后应观察数据库 CPU、连接数和查询耗时。逐页明细 `DRC_BUF_INFO` 默认关闭；启用前按第 5.5.1 节设置 SQL 过滤、行数上限或聚合。

`timeout_seconds` 限制客户端等待 SQL 结果的时间，不保证数据库服务端立即停止 SQL。

### 10.3 修改配置

修改配置后，按第 10.4 节停止 Exporter，再按第 4.4 节启动，并按第 6 节验证采集状态。

增删数据库目标、修改目标 ID 或 HTTP 端口时，同步修改 Prometheus 抓取配置，并按第 7.3 节校验和重载 Prometheus。

### 10.4 停止进程

停止 Exporter 会结束该进程中所有数据库目标的采集。

- 前台运行：在启动终端按 `Ctrl+C`。
- 后台运行：执行 `ps -eo pid,args`，核对 JAR 和配置文件路径，对确认的 PID 执行 `kill 实际PID`。

执行后确认原进程已退出。

其他监控组件的操作见 [停止进程](prometheus_components_installation.md#9-停止进程)。

### 10.5 卸载与清理

#### 10.5.1 停止与备份

先按[第 10.4 节](#104-停止进程)停止 Exporter，确认原进程已退出。重装前自行选择保留以下文件：

- 实际使用的 `multi-target.json` 及其引用的全部公共、目标独立查询配置；
- 当前运行的 JAR；
- 自定义的 `detail.json`、`node.json` 及其他看板文件；在 Grafana 中修改过的看板应先导出 JSON；
- 自行配置的启动脚本、环境变量文件，以及需要留存的日志。通过环境变量提供的连接信息须另行保存。

需要保留的文件应备份到待删除目录之外；备份含数据库口令时，应限制访问权限。

#### 10.5.2 删除部署文件

确认进程已停止、所需文件已备份后，删除实际 Exporter 部署目录及其中的配置、JAR、日志和构建产物。按第 4.1 节部署时，该目录为 `oGRAC-common-tools/tools/oGRAC-prometheus-exporter`。

从 Prometheus 抓取配置中移除该 Exporter 的目标，按[第 7.3 节](#73-配置校验重载与验证)校验并重载配置。Grafana 中不再使用的看板可按需删除。

#### 10.5.3 可选清理与权限回收

- **源码**：按第 4.1 节部署时，上一步已删除 Exporter 源码目录。单独保留的构建目录或仓库副本，确认不再使用后可删除；`oGRAC-common-tools` 仓库还包含其他工具，如确认不再使用可删除整个共享仓库。
- **Maven 缓存**：保留缓存不影响卸载或重装。确需清理时，仅删除构建账号本地仓库中的 Exporter 构件目录；默认路径的示例如下。使用自定义本地仓库时替换为实际路径，不建议删除整个 `~/.m2` 或其他项目共用的依赖、驱动及 `settings.xml`。

```bash
rm -rf -- "$HOME/.m2/repository/org/opengauss/ograc/ograc-prometheus-exporter"
```

- **账号与权限**：仅对专为 Exporter 创建且无其他用途的操作系统账号、数据库监控账号，由管理员确认无进程和其他依赖后按现场规范回收；共享账号仅撤销 Exporter 专用且不再需要的授权。清理启动脚本或环境变量文件中的连接口令；当前终端中设置的目标级环境变量可用 `unset 变量名` 清除。
- **其他监控组件**：若 node_exporter、LUN 定时任务、Prometheus 和 Grafana 仍服务于其他监控需求，应继续保留；自行选择是否同时移除这些组件。

---

## 11. 常见问题
| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| Prometheus `up=0` | 进程未启动、端口不通、防火墙 | 查进程/端口/网络；本机 `curl /metrics/<id>` |
| `/metrics` 返回 404 | 访问了不带目标 id 的 `/metrics` | 改用 `/metrics/<id>`，并检查 `exporter_target_id` |
| `ograc_db_up=0` | JDBC URL、账号、网络或探活 SQL 失败 | 查 exporter 日志；用同一账号手工连接测试 |
| `ograc_query_success=0` | 视图/权限/SQL/超时 | 查 query 标签对应 SQL；看日志中的 stage 和 SQLState |
| Grafana 无数据 | 数据源、job、instance、时间范围 | 逐项核对；在 Prometheus 里先执行同样 PromQL |
| 启动或配置检查提示运行参数非法 | 参数位置、类型或范围错误 | 按第 5.4 节检查，运行参数只放入口顶层 |
| 启动端口冲突 | 9853 被占用 | 换端口或停止占用进程 |
| 连接数耗尽 | 并发/空闲池/目标数过多 | 降低目标数或 `collection_parallelism`，并扩大数据库连接配额 |
| 查询成功但数值长时间不变 | 采集间隔未到、`/metrics/<id>` 只返回缓存、上游查询无变化 | 看 `ograc_query_last_success_timestamp_seconds`；必要时请求 `/metrics_now/<id>` |
| 看板指标名找不到 | 看板查询的指标名与实际导出不一致 | 对照 `/metrics/<id>` 输出核对看板 PromQL 的指标名 |
| `--check-config` 通过但采集失败 | 静态检查不连库、不执行 SQL | 检查网络、账号权限、视图和 SQL；看 `ograc_db_up`、`ograc_query_success` 与日志 |

---

## 12. 附录
### 12.1 默认查询
源码中的 `config/exporter/config.json` 共 22 条查询，默认启用 21 条（`DRC_BUF_INFO` 关闭）。`CKPT_STATUS`、`SYS_EVENTS`、`LATCH_STATS`、`WAIT_STATS` 等累计列按 Counter 导出，`DSS_TIME_STATS` 按 Gauge 导出读取后清零的统计增量；`SESSION_GLOBAL_STATUS`、`CR_FILE_STATS` 的部分行按 `counter_rows` 导出；`BUFFER_POOL_STATS` 使用 `ID` 区分同名缓冲池。

`DRC_BUF_SUMMARY` 每 300 秒聚合一次 `DV_DRC_BUF_INFO`，单次超时 15 秒，只导出页面总数、最长队列、平均队列和排队页面数；空视图返回零值。逐页明细 `DRC_BUF_INFO` 默认关闭；启用前应在 SQL 中限制采集范围。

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
| 运行权限与访问 | 监控账号可执行采集 SQL；运行账号可读取配置和写入日志；指标接口访问来源已按部署要求限制 |

---
