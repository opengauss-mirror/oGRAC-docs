# CMS磁盘阈值管理检测

## 可获得性<a name="section3480125215575"></a>

本特性自oGRAC版本开始引入。

## 特性简介<a name="section5814521587"></a>

CMS磁盘阈值管理检测用于对数据库本地数据目录和DSS共享存储VG进行周期性容量采集，并基于统一阈值判断磁盘使用率风险。

## 客户价值<a name="section148987345811"></a>

本特性能够在磁盘使用率达到阈值时自动触发数据库切换为只读模式，避免磁盘持续写满导致实例异常、日志写入失败或业务数据风险。

## 特性描述<a name="section117041846581"></a>

oGRAC新增CMS磁盘阈值管理能力，支持由CMS对数据库本地数据目录和DSS共享存储VG进行周期性容量采集，并基于统一阈值判断磁盘使用率风险。当本地磁盘或DSS VG使用率达到配置阈值时，CMS可自动触发数据库切换为只读模式；当磁盘使用率恢复到阈值以下后，CMS可在冷却时间控制下自动恢复数据库读写状态。该特性提供统一的`cms diskreadonly`管理命令，支持查看当前磁盘使用率、阈值配置、自动只读保护状态，以及在线调整阈值、采集间隔、冷却时间和自动保护开关。配置项写入`cms.ini`后持久生效，CMS后台任务会按配置周期持续采集并执行保护逻辑。

### 参数说明

相关参数保存在各节点的`$CMS_HOME/cfg/cms.ini`中。`cms.ini`中未配置某参数时，使用该参数的默认值。

| 参数 | 含义 | 类型 | 取值范围 | 默认值 |
| :--- | :--- | :--- | :--- | :--- |
| `_DISK_USAGE_THRESHOLD` | 磁盘使用率保护阈值，单位为百分比。任一采集成功的磁盘对象使用率大于等于该值时，触发只读保护判断 | 整数 | `1`~`100` | `85` |
| `_DISK_USAGE_CHECK_INTERVAL` | 磁盘使用率采集周期，单位为秒 | 整数 | `5`~`3600` | `30` |
| `_DISK_USAGE_READONLY_COOLDOWN` | 两次只读或读写切换动作之间的最小间隔，单位为秒 | 整数 | `1`~`3600` | `120` |
| `_DISK_USAGE_PROTECT_ENABLE` | 是否开启自动只读保护。关闭后仍采集和展示磁盘使用率，但不自动切换只读或读写状态 | 布尔型 | `TRUE`、`FALSE` | `TRUE` |

### 配置方法

推荐使用`cms diskreadonly`命令修改参数。命令会校验取值范围，并将参数写入当前节点的`cms.ini`：

```bash
# 查看当前磁盘使用率、参数配置和只读保护状态
cms diskreadonly -show

# 设置磁盘使用率保护阈值，对应_DISK_USAGE_THRESHOLD
cms diskreadonly -set threshold 90

# 设置采集周期，对应_DISK_USAGE_CHECK_INTERVAL
cms diskreadonly -set interval 60

# 设置切换冷却时间，对应_DISK_USAGE_READONLY_COOLDOWN
cms diskreadonly -set cooldown 300

# 开启或关闭自动只读保护，对应_DISK_USAGE_PROTECT_ENABLE
cms diskreadonly -auto_change TRUE
cms diskreadonly -auto_change FALSE
```

也可以直接编辑`$CMS_HOME/cfg/cms.ini`，格式如下：

```ini
_DISK_USAGE_THRESHOLD = 85
_DISK_USAGE_CHECK_INTERVAL = 30
_DISK_USAGE_READONLY_COOLDOWN = 120
_DISK_USAGE_PROTECT_ENABLE = TRUE
```

配置说明：

- 修改后无需重启CMS。CMS每轮采集前重新读取`cms.ini`，新配置在下一轮采集时生效；修改采集周期时，当前这一轮等待结束后才按新周期执行。
- `cms diskreadonly -set`和`cms diskreadonly -auto_change`只修改执行命令所在节点的`cms.ini`。集群中各节点需分别配置。
- 直接编辑`cms.ini`时，取值超出范围或格式不正确的参数会被忽略，并按默认值生效。
- `cms diskreadonly -show`展示的是最近一轮采集的结果，修改参数后需等待下一轮采集完成才会显示新值。
- 关闭自动只读保护不会自动恢复已处于只读状态的数据库。确认磁盘空间已清理后，可执行`cms diskreadonly -recover-now`手动恢复读写。

更多命令输出和保护状态说明，请参见[CMS 磁盘使用率监控与自动只读保护](../../database_administration_guide/basic_management_of_database_system/disk_usage_readonly_protection.md)。

## 特性增强<a name="section21149265913"></a>

无。

## 特性约束<a name="section51513617597"></a>

仅适用于CMS已部署且可正常采集本地文件系统与DSS信息的场景。

## 依赖关系<a name="section20491151513592"></a>

依赖CMS管理组件和数据库本地存储、DSS共享存储的正常可达性。
