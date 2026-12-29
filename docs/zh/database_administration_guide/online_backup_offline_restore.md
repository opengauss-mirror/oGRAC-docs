# 在线备份与离线恢复

## 功能简介

`ogbackup`提供在线备份和离线恢复能力。在线备份阶段数据库保持运行，工具通过`ogsql`执行备份操作，将备份集写入指定目录；离线恢复阶段不启动`ogracd`和`ogsql`，直接读取本地目录中的备份集恢复物理文件。

离线恢复适用于需要在数据库服务未运行时恢复数据文件、控制文件、联机日志和归档日志的场景。恢复工具会校验备份链、备份分片、文件大小、校验和以及压缩或加密的备份载荷；校验通过后才会开始改写目标文件。

> **说明：**
>
> 离线恢复只完成物理文件恢复，不执行日志应用、不执行`RECOVER DATABASE`、不执行`RESETLOGS`，也不会自动打开数据库。文件恢复成功后，需按照既有维护流程启动数据库，由内核完成恢复，并验证数据库能够正常打开。

## 前提条件

- 执行`ogbackup`的操作系统用户环境中需设置`OGDB_HOME`和`OGDB_DATA`。工具通过`$OGDB_HOME/bin/ogsql`调用`ogsql`，不从`PATH`中查找；在线备份通过`ogsql / AS SYSDBA`本地登录数据库，该登录方式依赖`OGDB_DATA`。
- 在线备份时，数据库必须处于运行状态，执行用户需具有写入备份目录的权限。
- 离线恢复的`--backup-dir`必须是本地文件系统目录，不能是DSS路径。该目录应为某次备份生成的`oGRAC`子目录，详见“离线恢复的备份目录”。原地恢复时工具在该目录中写入状态标记，执行用户必须具有该目录的读写权限。
- 原地恢复前，必须停止当前操作系统用户的所有`ogracd`和CMS Server进程。本地存储场景下，当前用户不能有运行中的`dssserver`；DSS存储场景下，环境中的`DSS_HOME`必须可用，且只能保留一个当前用户以`maintenance`模式启动的`dssserver`，参考命令：`dssserver -D $DSS_HOME -M &`。工具会通过`$DSS_HOME/bin/dsscmd getstatus`确认`DSS_MAINTAIN is TRUE`。
- 原地恢复的备份链中包含归档日志时，工具从`$OGDB_DATA/cfg/ogracd.ini`读取`ARCHIVE_DEST_1`和`ARCHIVE_FORMAT`确定归档恢复路径；`ARCHIVE_DEST_1`为空时使用`$OGDB_DATA/archive_log`，该目录必须已存在且可读写。
- 使用加密备份集时，恢复端必须提供创建备份时使用的密码。推荐通过权限为`0600`的普通密码文件传递，避免密码出现在命令行参数中。
- 恢复前应确认备份目录、目标数据目录和归档目录有足够空间。备份集经过压缩或加密时，工具会将每个分片解码到`/tmp`下的临时文件，`/tmp`的可用空间必须大于单个分片大小加64MB。建议先在测试环境验证恢复流程。

## 在线备份

### 备份目录

`--target-dir`指定备份父目录，必须满足以下条件：

- 目录必须已存在且为空。工具在开始备份前检查，目录不存在或非空时直接报错。
- 路径长度不超过120个字符。

工具会在该目录下创建`oGRAC`子目录，数据库将备份集头文件`backupset`和各备份分片写入该子目录。例如`--target-dir=/backup/ograc/full_20260901`时，备份集位于`/backup/ograc/full_20260901/oGRAC`。

备份过程中，若`ogsql`输出`tcp connection is closed, reason: 32`并以非零退出码退出，且数据库仍在线，`ogbackup`会清空`--target-dir`后重试一次。若重试仍失败，`ogbackup`返回非零退出码。

若`ogsql`进程被信号终止（例如执行`kill -9`），`ogbackup`会报告终止信号并返回非零退出码，不会自动重试或清空备份目录。

### 执行全量备份

未指定`--incremental`时，`ogbackup`执行级别0备份，即全量备份，并作为后续增量备份的基线。

```bash
ogbackup --backup --target-dir=/backup/ograc/full_20260901
```

带并行度和LZ4压缩的全量备份示例：

```bash
ogbackup --backup --target-dir=/backup/ograc/full_20260901 --parallel=4 --compress=lz4
```

`--parallel`取值范围为`1`到`16`，不指定时数据库默认使用`4`。并行度应根据磁盘吞吐和数据库负载合理设置，避免备份任务影响在线业务。

`--compress=lz4`表示使用LZ4压缩备份集；不指定时备份集不压缩。

### 执行增量备份

差异增量备份会以最近一次备份为基础，仅备份变化的数据；累积增量备份会以最近一次全量备份为基础，备份自该全量备份以来变化的数据。增量备份必须依赖完整的全量备份链，不得删除或移动其依赖的全量或中间备份集。

执行差异增量备份：

```bash
ogbackup --backup --target-dir=/backup/ograc/inc_20260902 --incremental
```

执行累积增量备份：

```bash
ogbackup --backup --target-dir=/backup/ograc/cum_20260903 --incremental --cumulative
```

> **说明：**
>
> 仅在新的全量备份之后才能切换差异增量和累积增量备份类型。

### 加密备份

在线备份只能通过`--password-file`设置备份集加密密码，不能与`--password`同时指定。只指定`--password`时，该参数会被忽略，备份集不会加密。

```bash
chmod 600 /backup/ograc/.backup_password
ogbackup --backup --target-dir=/backup/ograc/full_encrypt --password-file=/backup/ograc/.backup_password
```

密码文件需满足以下条件：

- 提前创建，文件内容为明文密码。
- 必须是普通文件，不能是符号链接，权限必须为`0600`。
- 文件大小为1到511字节。文件末尾的换行符会被去掉，密码中间不能包含换行符。

密码本身还需满足数据库的备份密码规则，否则数据库拒绝执行备份：

- 长度为8到64个字符，不满足时报`OG-00658`错误。
- 只能由大写字母、小写字母、数字和特殊字符组成，且至少包含其中三类，类型不足时报`OG-00657`错误。特殊字符指除字母和数字以外的ASCII可打印字符，包括空格。
- 不能包含`;`，也不能包含中文等非ASCII字符，否则报`OG-00658`错误。

离线恢复加密备份集时不校验上述密码规则，只需提供与备份时相同的密码；使用`--password-file`时，密码文件仍需满足上述文件条件。

### 备份完成后的处理

备份成功后，应完整保留每次备份生成的`oGRAC`目录。离线恢复按增量备份集中记录的备份目录路径查找其依赖的全量和中间备份集，因此依赖的备份集必须保留在备份时的原始路径。复制或归档到其他介质时，应将目标备份集及其依赖的全部备份集一起保存；恢复前需将它们放回原始路径，否则离线恢复无法构建完整恢复链。

建议定期将备份目录复制到独立介质或异地存储，并通过离线恢复演练验证备份可用性。

### 备份中断后的处理

服务端备份任务结束后，若`--target-dir`下的`oGRAC`子目录中仍缺少备份集头文件`backupset`，仅凭残留分片无法执行离线恢复。

`ogsql`进程被信号终止后，`ogbackup`返回非零退出码，表示客户端命令未正常完成。此时服务端可能仍在执行备份，也可能已经成功完成备份，`ogbackup`不会自动删除备份文件。清理前，请在实例未重启、未启动其他备份或恢复任务的情况下，查询发起备份的实例状态：

```sql
SELECT TYPE, STATUS, TOTAL_PROC FROM SYS.DV_BACKUP_PROCESSES;
```

当`TYPE`为`backup`、`TOTAL_PROC`为`0`且`STATUS`为`success`或`failed`时，表示任务已结束。`STATUS`为`success`时，应保留备份；为`failed`时，可在决定放弃本次备份后清理文件。

`backupset`文件存在不能单独保证备份完整，`SYS.SYS_BACKUP_SETS`中没有登记也不能单独证明备份文件损坏。可通过`--dry-run`执行离线恢复预检查，但预检查失败也可能由环境条件不满足引起，通过预检查仍不能代替实际恢复演练。具体用法见“离线恢复”。

## 离线恢复

### 离线恢复的备份目录

`--backup-dir`指定要恢复的备份链末端备份集所在目录，即该次在线备份`--target-dir`下的`oGRAC`子目录，目录中包含`backupset`文件。例如恢复`--target-dir=/backup/ograc/cum_20260903`生成的累积增量备份时，指定`--backup-dir=/backup/ograc/cum_20260903/oGRAC`。

工具读取该备份集，并按其中记录的路径依次加载依赖的全量和中间备份集，组成恢复链。

> **说明：**
>
> 如果`--backup-dir`下存在`offline_restore.manifest`或`manifest`文件，工具会优先按该清单加载备份链。`ogbackup`在线备份不会生成清单文件，请勿在备份目录中放置同名文件。
> 备份集中包含备份的数据库的刷redo模式，串行刷盘与并行刷盘模式的备份集不可互混恢复，跨模式恢复时`ogbackup`会报错提示。

### 恢复方式

离线恢复支持两种方式：

- 原地恢复：使用`--in-place`将数据文件、控制文件和联机日志恢复到最终控制文件记录的原始路径，归档日志按控制文件记录或`ogracd.ini`中的归档配置恢复。该操作会覆盖原有文件，必须同时指定`--force`确认。
- 目标目录恢复：不指定`--in-place`时，使用`--target-dir`指定恢复目标目录，目标目录必须使用绝对路径。数据文件恢复到`data`子目录，联机日志恢复到`redo`子目录，归档日志恢复到`arch`子目录，控制文件恢复为`data/ctrl1`、`data/ctrl2`、`data/ctrl3`，控制文件中的文件路径会改写为目标目录下的路径。DSS备份只支持原地恢复。

默认恢复到完成时间最新的备份集；也可用`--backup-id`指定恢复链末端，或使用`--target-time`选择完成时间不晚于指定时间的最新备份集。可选范围为`--backup-dir`中的备份集及其依赖的备份集。`--backup-id`和`--target-time`不能同时指定。

### 恢复前检查

执行实际恢复前，建议先使用`--dry-run`校验备份集并生成恢复计划。该模式不创建、不写入目标文件，也不写恢复状态标记；压缩或加密的分片仍会解码到`/tmp`下的临时文件进行校验，校验后删除。

原地恢复的`--dry-run`与实际恢复执行相同的进程检查，因此预检查前也必须按前提条件停止相关进程。

原地恢复预检查示例：

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --in-place --force --dry-run
```

恢复到指定目录的预检查示例：

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --target-dir=/restore/ograc --dry-run
```

预检查会验证备份链的身份、版本、日志范围和分片连续性；对于加密或压缩备份集，还会验证解密和解压是否成功。预检查失败时，应先根据输出修复备份文件或环境问题，不要执行实际恢复。

预检查输出的`selected backup chain`中列出所选恢复链上各备份集的`id`，即备份集tag，可作为`--backup-id`的取值。

### 执行原地恢复

确认预检查成功后，执行原地恢复：

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --in-place --force
```

恢复指定备份链末端的示例：

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --backup-id=<tag> --in-place --force
```

`--backup-id`取值为备份集tag。未在备份语句中指定tag时，数据库自动生成格式为`<备份开始时间>_<SCN>`的tag。可通过以下语句查询：

```sql
SELECT TAG, INCREMENTAL_LEVEL, BASE_TAG, DIR, COMPLETION_TIME FROM SYS.SYS_BACKUP_SETS ORDER BY COMPLETION_TIME;
```

按完成时间选择链尾的示例：

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --target-time=849398400000000 --in-place --force
```

`--target-time`只接受整数，单位为微秒，起点为2000-01-01 00:00:00，并按备份时数据库主机的本地时区计算，换算方式为`(Unix时间戳秒数 - 946684800 + 时区偏移秒数) × 1000000`。示例值对应东八区2026-12-01 00:00:00。

恢复加密备份集的示例：

```bash
chmod 600 /backup/ograc/.backup_password
ogbackup --offline-restore --backup-dir=/backup/ograc/full_encrypt/oGRAC --in-place --force --password-file=/backup/ograc/.backup_password
```

> **注意：**
>
> `--in-place`不能与`--target-dir`同时使用。原地恢复会覆盖最终控制文件中记录的原始数据文件、控制文件、联机日志和归档日志，操作不可逆。执行前必须确认选定的备份链、恢复目标和归档路径正确。

### 执行目标目录恢复

将备份恢复到新的本地目录时，指定绝对路径的`--target-dir`：

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --target-dir=/restore/ograc --force
```

目标目录的处理规则如下：

- 目录不存在时，实际恢复会自动创建；`--dry-run`不创建目录。
- 目录已存在且为空时，无需指定`--force`。
- 目录非空时，必须指定`--force`确认覆盖，`--dry-run`同样需要。
- 目录中存在`cfg/ogracd.ini`、`cfg/ogsql.ini`、`data`、`dbs`、`redo`、`ctrl`或`database.ctrl`时，工具视其为现有数据库目录，即使指定`--force`也拒绝恢复。

目标目录恢复不检查`ogracd`、CMS Server等进程，请勿将正在使用的数据库目录作为目标目录。

离线恢复读取并串行处理备份分片，`--parallel`只允许取值`1`。

### 恢复完成后的操作

成功完成物理文件恢复后，工具会在状态标记目录中生成`.ogbackup_offline_restore_file_phase_complete`标记文件。原地恢复的状态标记目录为`--backup-dir`；目标目录恢复的状态标记目录为`--target-dir`。该标记表示文件阶段已完成，不表示数据库已经恢复并打开。

后续操作如下：

1. 按数据库维护流程启动相关服务和`ogracd`。
2. 让数据库内核完成恢复；如维护流程要求，执行相应的恢复、日志重置或打开操作。
3. 检查数据库状态为`OPEN`，并验证关键表、索引和应用数据。
4. 完成验证后，再恢复业务连接。

## 失败处理

实际恢复过程中，工具在状态标记目录中维护以下故障保护标记：

- `.ogbackup_offline_restore_in_progress`：恢复正在进行。
- `.ogbackup_offline_restore_failed`：恢复在写入阶段失败，目标文件可能不一致。
- `.ogbackup_offline_restore_file_phase_complete`：物理文件恢复阶段完成，仍需执行后续数据库恢复和验证。

存在`in_progress`或`failed`标记时，不要启动该数据库。这些标记只由`ogbackup`检查，数据库启动时不会读取，工具不会阻止数据库启动。

存在`in_progress`或`failed`标记时，不指定`--force`的实际恢复命令会直接报错（`--dry-run`不检查这些标记）。必须先查明失败原因，确认需要重新开始恢复后按以下方式处理：

- 原地恢复：使用相同的恢复命令并保留`--force`，工具会重新准备所有计划目标并从头执行，不会跳过已处理文件或从中断位置续传。

  ```bash
  ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --in-place --force
  ```

- 目标目录恢复：如果上一次恢复已在目标目录中生成`data`、`redo`等子目录，工具会将其视为现有数据库目录并拒绝恢复，即使指定`--force`也不例外。需清空目标目录或改用新的空目录后重新执行。

不要手工删除标记文件来绕过恢复检查。

## 参数说明

| 参数 | 适用操作 | 说明 |
| :--- | :--- | :--- |
| `--target-dir` | 在线备份、目标目录恢复 | 在线备份时指定已存在的空备份父目录，长度不超过120个字符；目标目录恢复时指定绝对恢复目标目录。 |
| `--incremental` | 在线备份 | 执行级别1增量备份。 |
| `--cumulative` | 在线备份 | 指定增量备份为累积增量，必须与`--incremental`配合使用。 |
| `--parallel` | 在线备份、离线恢复 | 在线备份取值范围为`1`到`16`，不指定时默认为`4`；离线恢复仅允许`1`。 |
| `--compress=lz4` | 在线备份 | 使用LZ4压缩备份集；不指定时不压缩。 |
| `--password-file` | 在线备份、离线恢复 | 从权限为`0600`的普通文件读取备份加密密码，不能与`--password`同时指定。 |
| `--password` | 离线恢复 | 在命令行中指定备份加密密码，不推荐使用；在线备份不使用该参数。 |
| `--backup-dir` | 离线恢复 | 指定恢复链末端备份集所在的本地目录，即在线备份`--target-dir`下的`oGRAC`子目录。 |
| `--backup-id` | 离线恢复 | 指定恢复链末端备份集的tag。 |
| `--target-time` | 离线恢复 | 选择完成时间不晚于该值的最新备份集，取值为自2000-01-01起按数据库主机本地时区计算的微秒数。 |
| `--dry-run` | 离线恢复 | 仅校验并打印恢复计划，不写目标文件和状态标记。 |
| `--in-place` | 离线恢复 | 按最终控制文件记录的原始路径恢复，必须与`--force`配合使用。 |
| `--force` | 离线恢复 | 确认覆盖目标文件，或在失败后重新开始原地恢复。 |
