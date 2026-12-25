# WSR报告<a name="ZH-CN_TOPIC_0000001835234417"></a>

## 什么是WSR报告

WSR（Workload Statistics Report）是一款专用于数据库性能分析的专业报告工具。报告包含一些性能统计信息，帮助开发维护人员快速定位性能问题。

WSR报告会定时产生快照（默认快照周期是30分钟，可以修改快照周期，也可以手动创建一个快照），通过两个快照之间收集到的信息来生成报表数据。

## 生成WSR报告步骤

执行 `WSR` 可以查看客户端帮助。下面列出适用于 oGRAC 共享存储架构的操作；部分旧版客户端帮助中的 `CREATE_GLOBAL_SNAPSHOT` 和 `shard` 属于 CN/分布式功能，不适用于 oGRAC。

    ```sql

    SQL> WSR
    
    The syntax of generating a WSR report is as follows: 

        Format:  WSR snap_id1 snap_id2 [ "FILENAME" ]
        Format:  WSR "starttime" "endtime" [ "FILENAME" ]
                snap_id1 and snap_id2 indicate the IDs of the start and end snapshots, respectively. FILENAME is optional.
                If no snapshot is generated, you can specify the start time and end time to generate the report. The time format is yyyy-mm-dd hh24:mi:ss.
                You can create a snapshot using the SYS.WSR$CREATE_SNAPSHOT stored procedure and obtain snapshot IDs from the adm_hist_snapshot system view.
                You can drop snapshots using the WSR$DROP_SNAPSHOT_RANGE stored procedure and obtain the latest 20 snapshot IDs by running the WSR list command.
        Example1: WSR 10 20
        Use snapshot 10 and snapshot 20 to generate a report, with a default report name.
        Example2: WSR 10 20 "e:\wsr.html"
        Use snapshot 10 and snapshot 20 to generate a report, with a specified report name.
        Example3: WSR list
        Obtain information about the latest 20 snapshots.
        Example4: WSR list 50
        Obtain information about the latest 50 snapshots.
        Example5: CALL WSR$CREATE_SNAPSHOT;
        Create a snapshot.
        Example6: CALL WSR$DROP_SNAPSHOT_RANGE(10, 20);
        Drop snapshots from snapshot 10 to snapshot 20.
        Example7: WSR "2021-06-16 10:00:00" "2021-06-16 10:10:00"
        Specify the start time and end time to generate the report.
    Note: SQL_STAT and TIMED_STATS must both be set to TRUE to generate a WSR report.

    ```

这些命令可以分为四大类：生成报告、查看快照列表、创建快照、删除快照。

## 命令详解

### 类别一：生成性能报告

1. WSR snap_id1 snap_id2

    含义：使用两个指定的快照ID（snap_id1 为开始，snap_id2 为结束）生成一份WSR性能报告。

    默认文件名为 `wsrrpt_<snap_id1>_<snap_id2>.html`，保存到启动 `ogsql` 时的当前工作目录（不是固定的用户 home 目录）。报告在客户端本地生成，Linux 下文件权限为 `0400`（`-r--------`，仅所有者可读），目录需允许当前用户写入。

2. WSR snap_id1 snap_id2 "FILENAME"

    含义：使用两个指定的快照ID生成一份WSR性能报告，并自定义报告的文件名和保存路径。

    可指定路径（如 Linux 下的 "/tmp/wsr.html"）将报告保存到特定位置；相对路径以 `ogsql` 当前工作目录为基准。

3. WSR "starttime" "endtime"

    含义：直接指定一个时间范围（而不是快照ID）来生成性能报告。

    时间格式必须为 "yyyy-mm-dd hh24:mi:ss"，开始时间和结束时间都必须使用双引号包裹。当需要分析一个非常具体的时间段（如已知的应用卡顿时间段），但该时间段没有精确的快照对应时使用。

    未指定文件名时，报告同样保存到 `ogsql` 当前工作目录，默认名称为 `wsrrpt_0_0.html`，权限同上。也可在两个时间参数后追加 `"FILENAME"` 指定文件名，建议为不同时间范围指定不同名称。

### 类别二：查看快照列表

4. WSR list

    含义：列出最新的20个快照的信息。

    快速查看最近有哪些可用的快照，以便选择正确的快照ID生成报告。

5. WSR list 50

    含义：列出指定数量（此处是50个）的最新快照信息。

    当需要查看更早的历史快照时，使用这个命令来扩展列表。

### 类别三：创建快照

6. CALL WSR$CREATE_SNAPSHOT;

    含义：手动立即创建一个性能快照。

    在需要进行性能分析前（如准备进行压力测试），或应用突然变慢时，手动打一个快照点，以便与之后的情况做对比。

### 类别四：删除快照

7. CALL WSR$DROP_SNAPSHOT_RANGE(10, 20);

    删除指定范围内的快照（此示例为删除从快照ID 10 到 20 的所有快照），清理不再需要的历史快照数据，释放存储空间。操作需谨慎，因为数据删除后无法恢复。

## WSR的配置信息

|WSR配置信息|变量信息|查看当前配置命令|修改配置信息|
|---|---|---|---|
| 是否自动收集快照信息 <br> 默认值：Y |  Y：自动收集 <br> N：不自动收集 | SELECT STATUS FROM WSR_CONTROL; |  call WSR$MODIFY_SETTING(STR_IN_STATUS => 'N'); |
| 自动生成快照的时间间隔<br>默认值：30（单位：分钟）  | 取值范围: [5,1440] <br> 参数为整数 |  SELECT SNAP_INTERVAL FROM WSR_CONTROL; |  call WSR$MODIFY_SETTING(I_IN_INTERVAL_MINUTES => 5); |
| 快照的保留天数<br>默认值：2（单位：天）  | 取值范围: [1,3000] <br> 参数为整数 |  SELECT RETENTION FROM WSR_CONTROL; |  call WSR$MODIFY_SETTING(I_IN_RETENTION_DAYS => 3000); |
| 异常日志的保留天数<br>默认值：30（单位：天）  | 取值范围: [1,1000] <br> 参数为整数 |  SELECT LOG_DAYS FROM WSR_CONTROL; |  call WSR$MODIFY_SETTING(I_IN_LOG_DAYS => 1000); |
| 报告中Top SQL个数<br>默认值：200（单位：个）  | 取值范围: [1,1000] <br> 参数为整数 |  SELECT TOPNSQL FROM WSR_CONTROL; |  call WSR$MODIFY_SETTING(I_IN_TOPSQL => 1000); |
| 是否开启准实时收集任务<br>默认值：Y  | Y：开启 <br> N：不开启 |  SELECT SESSION_STATUS FROM WSR_CONTROL; |  call WSR$MODIFY_SETTING(STR_IN_SESSION_STATUS => 'N'); |
| 准实时收集任务的间隔<br>默认值：30（单位：秒）  | 取值范围: [1,1000] <br> 参数为整数 |  SELECT SESSION_INTERVAL FROM WSR_CONTROL; |  call WSR$MODIFY_SETTING(I_IN_SESSION_INTERVAL => 300);<br>SESSION_STATUS='N' 时也可修改，无需先开启准实时收集任务 |
