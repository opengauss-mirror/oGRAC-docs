# 在线备份与离线恢复

## 功能简介

`ogbackup`支持在线备份和离线恢复。在线备份时，数据库保持运行。`ogbackup`通过`ogsql`执行备份命令，将备份集写入指定目录。

离线恢复时，`ogbackup`不启动`ogracd`和`ogsql`，直接读取本地目录中的备份集，恢复数据文件、控制文件、联机日志和归档日志。使用DSS存储时，需先以维护模式启动`dssserver`。

> **说明**
>
> 离线恢复仅恢复物理文件，不应用日志，也不会自动打开数据库。文件恢复成功后，仍需启动数据库并确认其状态为`OPEN`。

## 前提条件

**在线备份**

- 确认主库处于`OPEN`状态、可读写且已启用归档模式。执行`ogbackup`的操作系统用户必须具有连接数据库和写入备份目录的权限。
- 设置环境变量`OGDB_HOME`和`OGDB_DATA`，确认可通过`$OGDB_HOME/bin/ogsql / AS SYSDBA`在本地登录数据库。
- `--target-dir`指定的备份目录必须已存在且为空。`ogbackup`在备份前检查该目录，目录不存在或非空时直接报错退出，不会删除已有文件。备份失败并触发自动重试时，`ogbackup`会先清空该目录再重试。

**离线恢复**

- `--backup-dir`必须指向本地文件系统中的目录，不能指定DSS路径。目录中必须包含可用的备份集，恢复链依赖的全量和中间备份集目录也必须可访问。具体路径请参见“离线恢复的备份目录”。
- 恢复加密备份集时，必须提供备份时使用的密码。建议通过权限为`0600`的普通文件传递密码，避免在命令行中显示密码。
- 确认备份目录、目标数据目录和归档目录有足够的可用空间。将备份分片写入临时文件前，`/tmp`必须有足够的空间存放当前分片，并额外预留至少64MB。对于压缩备份集，还需确保有足够的空间存放解压后的数据。

**原地恢复的其他要求**

- 执行用户必须对`--backup-dir`指定的目录具有读写权限。`ogbackup`在该目录中写入恢复状态标记。
- 执行原地恢复或原地恢复预检查前，必须停止当前操作系统用户的所有`ogracd`和CMS Server进程。
  - 使用本地存储时，当前用户不能有正在运行的`dssserver`进程。
  - 使用DSS存储时，设置`DSS_HOME`，确保当前用户只有一个以维护模式运行的`dssserver`进程。可在恢复节点执行`dssserver -D $DSS_HOME -M &`启动该进程。禁止在多个节点同时以维护模式启动`dssserver`。执行`$DSS_HOME/bin/dsscmd getstatus`，确认服务状态为`OPEN`且输出包含`DSS_MAINTAIN is TRUE`。
- 恢复链中包含归档日志时，设置环境变量`OGDB_DATA`，并检查`$OGDB_DATA/cfg/ogracd.ini`中的`ARCHIVE_DEST_1`和`ARCHIVE_FORMAT`。
  - 使用本地存储时，归档目录必须使用绝对路径。`ARCHIVE_DEST_1`为空时，默认使用`$OGDB_DATA/archive_log`。该默认目录必须已存在，且执行用户必须具有读、写和执行权限。
  - 使用DSS存储时，归档目录必须使用以`+`开头的DSS路径。

## 在线备份

### 备份目录

使用`--target-dir`指定已存在的空目录，路径长度不得超过120字节。目录中不能包含隐藏文件或隐藏目录。

备份集头文件`backupset`和各备份分片保存在`--target-dir`指定目录下的`oGRAC`子目录中。

> **注意**
>
> 备份期间请勿向备份目录写入其他文件，以免自动重试时被删除。

备份过程中，若`ogsql`输出`tcp connection is closed, reason: 32`并以非零退出码退出，且数据库仍在线，`ogbackup`会清空`--target-dir`后重试一次。若重试仍失败，`ogbackup`返回非零退出码。

若`ogsql`进程被信号终止（例如执行`kill -9`），`ogbackup`会报告终止信号并返回非零退出码，不会自动重试或清空备份目录。

以下示例假设`/backup/ograc`已存在且可写。各示例均使用`mkdir`为本次备份创建空目录。

### 执行全量备份

未指定`--incremental`时，`ogbackup`执行全量备份（级别0）。该全量备份是后续增量备份的基线。

```bash
mkdir /backup/ograc/full_20260901
ogbackup --backup --target-dir=/backup/ograc/full_20260901
```

以下示例将并行度设置为`4`，并启用LZ4压缩。

```bash
mkdir /backup/ograc/full_lz4_20260901
ogbackup --backup --target-dir=/backup/ograc/full_lz4_20260901 --parallel=4 --compress=lz4
```

`--parallel`指定备份并行度，取值范围为`1`到`16`，默认值为`4`。请根据磁盘吞吐量和数据库负载设置并行度，避免影响在线业务。

默认不压缩备份集。指定`--compress=lz4`可启用LZ4压缩。压缩通常可减少备份集占用的存储空间，但会增加CPU开销。

### 执行增量备份

执行增量备份前，必须有可用的全量备份。同一备份链中，差异增量备份和累计增量备份只能选择一种。切换增量备份类型前，必须重新执行全量备份。

**差异增量备份**

指定`--incremental`且未指定`--cumulative`时，`ogbackup`备份自最近一次全量备份或差异增量备份以来发生变化的数据。

```bash
mkdir /backup/ograc/inc_20260902
ogbackup --backup --target-dir=/backup/ograc/inc_20260902 --incremental
```

**累计增量备份**

同时指定`--incremental`和`--cumulative`时，`ogbackup`备份自最近一次全量备份以来发生变化的数据。

```bash
mkdir /backup/ograc/cum_20260903
ogbackup --backup --target-dir=/backup/ograc/cum_20260903 --incremental --cumulative
```

### 加密备份

在线备份时，只能通过`--password-file`指定密码文件来加密备份集。仅指定`--password`时，`ogbackup`忽略该参数，不会加密备份集。同时指定这两个参数时，`ogbackup`报错退出。

**密码文件要求**

- 备份前创建密码文件，以明文保存密码。请将密码文件保存在`--target-dir`指定的目录之外。
- 密码文件必须是普通文件，不能是符号链接。文件权限必须为`0600`。
- 文件大小为1到511字节。`ogbackup`读取密码时会去除文件末尾的换行符。密码中间不能包含换行符。

**备份密码要求**

- 密码长度为8到64个字符，只能包含可打印的ASCII字符，且不能包含分号（`;`）。
- 密码必须包含大写字母、小写字母、数字和特殊字符中的至少三类。空格属于特殊字符。

以下示例使用已创建的密码文件`/backup/ograc/.backup_password`执行加密全量备份。

```bash
chmod 600 /backup/ograc/.backup_password
mkdir /backup/ograc/full_encrypt
ogbackup --backup --target-dir=/backup/ograc/full_encrypt --password-file=/backup/ograc/.backup_password
```

### 备份完成后的处理

备份成功后，应保留每次备份生成的`oGRAC`目录及其中的全部文件。复制或归档时，应同时保存目标备份集及其依赖的全量和中间备份集。如果目录中有恢复清单（`offline_restore.manifest`或`manifest`），还需一并保存该清单。

离线恢复时，`ogbackup`按恢复清单或备份集头文件中记录的路径查找依赖的备份集。删除任一依赖的备份集都会导致`ogbackup`无法构建完整的恢复链。将备份集复制到其他目录或主机后，路径变化可能导致恢复失败。恢复前，请确认仍能按记录的路径访问所有依赖的备份集。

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

`--backup-dir`指定备份集所在的本地目录。使用`ogbackup`在线备份生成的备份集时，请指定备份目录下包含`backupset`文件的`oGRAC`子目录。

例如，备份时指定`--target-dir=/backup/ograc/cum_20260903`，恢复时应指定`--backup-dir=/backup/ograc/cum_20260903/oGRAC`。

恢复清单是可选的。`ogbackup`在线备份不会生成恢复清单。离线恢复时，`ogbackup`先查找`offline_restore.manifest`，未找到时再查找`manifest`。

- 找到恢复清单时，按清单加载备份集。请勿在备份集目录中存放与恢复清单同名的无关文件。
- 两个文件均不存在时，按备份集头文件`backupset`中记录的路径加载依赖的备份集。

> **说明**
>
> 串行刷盘和并行刷盘模式下生成的备份集不能混用。原地恢复时，备份集与目标数据库的日志刷盘模式必须一致。采用并行刷盘模式时，日志分组数也必须一致。

### 恢复方式

离线恢复支持原地恢复和目标目录恢复。使用DSS存储时，仅支持原地恢复。

- **原地恢复**时，同时指定`--in-place`和`--force`，将数据文件、控制文件和联机日志恢复到原始路径。归档日志优先恢复到备份集中的控制文件所记录的路径。控制文件中没有对应记录时，按`ogracd.ini`中的归档配置恢复。
- **目标目录恢复**时，使用`--target-dir`指定本地目标目录的绝对路径。数据文件、联机日志和归档日志分别恢复到`data`、`redo`和`arch`子目录。控制文件恢复为`data/ctrl1`、`data/ctrl2`和`data/ctrl3`，其中记录的文件路径相应更新为目标目录下的路径。

### 恢复前检查

默认情况下，`ogbackup`从已加载的备份集中选择完成时间最晚的备份集作为恢复链末端。未使用恢复清单时，可选范围为`--backup-dir`中的备份集及其依赖的备份集。

建议先在恢复命令中添加`--dry-run`，校验备份集并生成恢复计划。预检查不会创建或写入目标文件，也不会写入恢复状态标记。

执行原地恢复预检查前，请按“原地恢复的其他要求”检查进程状态和相关配置。

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --in-place --force --dry-run
```

恢复到新的本地目录`/restore/ograc`前，执行以下命令进行预检查。

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --target-dir=/restore/ograc --dry-run
```

预检查通过后，请核对恢复计划中的备份集和文件路径。

- 在`selected backup chain`中核对目标备份集及其依赖的备份集。`id`为备份集标签（tag）。
- 在`files to restore`中核对数据文件、联机日志和归档日志的目标路径（`target`）。
- 在`control restore`中核对控制文件的恢复方式。

### 执行原地恢复

> **注意**
>
> 原地恢复会覆盖恢复路径下已有的同名文件，操作不可逆。执行前，请确认所选备份集和恢复路径正确。`--in-place`必须与`--force`同时指定，不能与`--target-dir`同时指定。

请根据需要选择以下一条命令，先添加`--dry-run`进行预检查。确认恢复计划无误后，移除`--dry-run`，其余参数保持不变。

**恢复最新备份集**

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --in-place --force
```

**按备份集标签恢复**

使用`--backup-id`指定恢复链末端的备份集。将以下命令中的`<tag>`替换为预检查报告中目标备份集的`id`。

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --backup-id='<tag>' --in-place --force
```

也可在停止数据库前执行以下语句查询备份集标签。

```sql
SELECT TAG, INCREMENTAL_LEVEL, BASE_TAG, DIR, COMPLETION_TIME FROM SYS.SYS_BACKUP_SETS ORDER BY COMPLETION_TIME;
```

**按备份完成时间恢复**

`--target-time`指定备份完成时间的上限。`ogbackup`选择完成时间不晚于该值的最新备份集。`--target-time`和`--backup-id`不能同时指定。

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --target-time=849398400000000 --in-place --force
```

`--target-time`以数据库主机的本地时间2000-01-01 00:00:00为起点，单位为微秒。按整秒换算时，使用备份时数据库主机的时区偏移量，换算公式为`(Unix时间戳秒数 - 946684800 + 时区偏移秒数) × 1000000`。示例中的`849398400000000`对应东八区2026-12-01 00:00:00。

**恢复加密备份集**

使用`--password-file`指定包含备份密码的文件。

```bash
chmod 600 /backup/ograc/.backup_password
ogbackup --offline-restore --backup-dir=/backup/ograc/full_encrypt/oGRAC --in-place --force --password-file=/backup/ograc/.backup_password
```

### 执行目标目录恢复

目标目录必须使用绝对路径，不能指定根目录`/`。以下示例将备份恢复到新的本地目录`/restore/ograc`。

```bash
ogbackup --offline-restore --backup-dir=/backup/ograc/cum_20260903/oGRAC --target-dir=/restore/ograc
```

预检查和实际恢复时，`ogbackup`按以下规则处理目标目录。

- 目录不存在时，预检查不创建目录，实际恢复时自动创建目录。
- 目录已存在且为空时，无需指定`--force`。
- 目录中存在`cfg/ogracd.ini`、`cfg/ogsql.ini`、`data`、`dbs`、`redo`、`ctrl`或`database.ctrl`时，`ogbackup`将其视为已有数据库目录。即使指定`--force`，也不能将备份恢复到该目录。
- 对于其他非空目录，预检查和实际恢复时均需指定`--force`确认覆盖。

执行目标目录恢复时，`ogbackup`不检查`ogracd`和CMS Server进程。请勿将正在使用的数据库目录作为恢复目标。

### 恢复完成后的操作

物理文件恢复成功后，`ogbackup`生成标记文件`.ogbackup_offline_restore_file_phase_complete`。原地恢复时，标记文件保存在`--backup-dir`指定的目录中。目标目录恢复时，标记文件保存在`--target-dir`指定的目录中。

该标记仅表示物理文件恢复完成。请按以下步骤完成数据库恢复和验证。

1. 确认目标实例的`CONTROL_FILES`指向本次恢复的控制文件。
2. 按数据库维护流程启动相关服务和`ogracd`，等待数据库完成恢复。
3. 确认数据库状态为`OPEN`，并验证关键表、索引和应用数据。
4. 验证通过后，恢复业务连接。

## 失败处理

恢复失败或中断后，请检查恢复状态标记。原地恢复时，检查`--backup-dir`指定的目录。目标目录恢复时，检查`--target-dir`指定的目录。

- `.ogbackup_offline_restore_in_progress`表示恢复正在进行，或上次恢复异常中断。
- `.ogbackup_offline_restore_failed`表示恢复失败，目标文件可能不一致。

> **注意**
>
> 存在上述任一标记时，请勿启动数据库，也不要手动删除标记文件。

`--dry-run`不检查上述标记。重新执行恢复前，请确认上次恢复已停止，并排除故障。

- **原地恢复**时，使用与上次相同的恢复命令，保留`--force`。恢复将从头开始。

- **目标目录恢复**时，如果上次恢复已在目标目录中创建`data`、`redo`等子目录，即使指定`--force`，`ogbackup`也会拒绝恢复。请改用新的空目录重新执行恢复。

## 参数说明

| 参数 | 适用操作 | 说明 |
| :--- | :--- | :--- |
| `--target-dir` | 在线备份、目标目录恢复 | 在线备份时，指定已存在的空目录，路径长度不超过120字节。目标目录恢复时，指定本地目标目录的绝对路径。 |
| `--incremental` | 在线备份 | 执行增量备份（级别1）。未同时指定`--cumulative`时，执行差异增量备份。 |
| `--cumulative` | 在线备份 | 与`--incremental`同时指定时，执行累计增量备份。 |
| `--parallel` | 在线备份、离线恢复 | 在线备份时，取值范围为`1`到`16`，默认值为`4`。离线恢复时，仅允许取值`1`。 |
| `--compress=lz4` | 在线备份 | 启用LZ4压缩。默认不压缩备份集。 |
| `--password-file` | 在线备份、离线恢复 | 从权限为`0600`的普通文件读取备份加密密码，不能与`--password`同时指定。 |
| `--password` | 离线恢复 | 在命令行中指定备份密码。建议使用`--password-file`。在线备份时，仅指定`--password`不会启用加密。 |
| `--backup-dir` | 离线恢复 | 指定备份集所在的本地目录。目录中可包含恢复清单`offline_restore.manifest`或`manifest`。 |
| `--backup-id` | 离线恢复 | 指定恢复链末端的备份集标签（tag）。可从`SYS_BACKUP_SETS.TAG`列或`--dry-run`报告中`selected backup chain`部分的`id`字段获取。 |
| `--target-time` | 离线恢复 | 选择完成时间不晚于该值的最新备份集，取值为自2000-01-01起按数据库主机本地时区计算的微秒数。 |
| `--dry-run` | 离线恢复 | 校验备份集并输出恢复计划，不写入目标文件和恢复状态标记。 |
| `--in-place` | 离线恢复 | 执行原地恢复。必须与`--force`同时指定，不能与`--target-dir`同时指定。 |
| `--force` | 离线恢复 | 确认覆盖目标文件。若`ogbackup`将`--target-dir`指定的目录识别为已有数据库目录，即使指定`--force`也会拒绝恢复。 |
