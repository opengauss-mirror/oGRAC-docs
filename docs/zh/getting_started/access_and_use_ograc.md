# 访问和使用 oGRAC

## 访问 oGRAC

可使用以下方式访问 oGRAC。

- 使用 oGRAC 自带的命令行工具 `ogsql` 连接数据库，交互式执行 SQL 语句。详情请参见[ogsql 使用说明](../tool_and_commandreference/client_tool/ogsql_instructions.md)。
- 通过 JDBC 等应用程序接口连接数据库。详情请参见[JDBC 指南](../developer_guide/jdbc/development_process_jdbc.md)。

---

## 使用 oGRAC

本节介绍如何使用 `ogsql` 连接数据库、创建数据库用户和表，以及插入和查询数据。

### 前提条件

已安装 oGRAC 并启动数据库。

### 操作步骤

1. 以数据库运行用户登录已安装 oGRAC 的主机。

2. 连接数据库。

    请选择以下任一方式连接数据库。执行后续操作的用户需具有创建用户、授权和创建表的权限。

    在数据库所在主机上，以数据库运行用户执行以下命令。

    ```bash
    ogsql / as sysdba
    ```

    使用已有数据库用户连接本机数据库时，请将 `user_name`、`user_password` 和 `port` 分别替换为实际用户名、密码和端口号。

    ```bash
    ogsql user_name/user_password@127.0.0.1:port
    ```

    连接成功后，进入 `ogsql` 交互界面。

3. 创建数据库用户。

    执行以下 SQL 语句创建数据库用户。将 `user_name` 和 `user_password` 分别替换为新用户的用户名和密码。

    ```sql
    create user user_name identified by 'user_password';
    ```

    返回以下信息，表示用户创建成功。

    ```text
    Succeed.
    ```

    执行以下 SQL 语句为新用户授权。将 `user_name` 替换为上一步创建的用户名。

    ```sql
    grant all to user_name;
    ```

4. 创建表并验证数据读写。

    在当前会话中创建表 `mytable`。该表包含一个 `INT` 类型的字段 `firstcol`。

    ```sql
    create table mytable (firstcol int);
    ```

    返回以下信息，表示表创建成功。

    ```text
    Succeed.
    ```

    向表 `mytable` 中插入一条记录。

    ```sql
    insert into mytable values (1);
    ```

    返回以下信息，表示数据插入成功。

    ```text
    1 rows affected.
    ```

    查询表 `mytable` 中的数据。

    ```sql
    select * from mytable;
    ```

    查询结果如下：

    ```text
    FIRSTCOL
    ------------
    1

    1 rows fetched.
    ```
