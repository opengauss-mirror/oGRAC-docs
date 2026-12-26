# 安装 oGRAC

本节以 openEuler 环境下的单节点本地安装为例，介绍如何在开发主机上安装 oGRAC 并验证数据库连接。已安装 oGRAC 的用户可直接参见[访问和使用 oGRAC](./access_and_use_ograc.md)。

## 1. 准备开发环境

确认主机满足[单节点安装准备](../installation_guide/requirements.md)中的本地安装要求。使用独立的开发环境，避免安装脚本清理其他实例的进程和数据。

## 2. 安装单节点数据库

1. 按[搭建编译环境](../compilation_guide/setting_up_the_compilation_environment.md)中的 openEuler 步骤创建编译用户和工作目录，并安装系统依赖。
2. 按[获取源码及第三方依赖库](../compilation_guide/compiling_the_version.md)第 1 节获取源码，根据目标版本选择分支，并按第 2 节准备单节点编译依赖。
3. 按[单节点编译](../compilation_guide/single_node_build.md#本地编译)中的“本地编译”步骤编译 Debug 版本。确认源码目录下已生成 `oGRAC-DATABASE-*-64bit` 目录。
4. 按[本地安装](../installation_guide/single_node_guide/local_installation_on_a_single_node.md#2-安装数据库)第 2 节的步骤安装数据库，并记录数据库运行用户名。

## 3. 验证数据库连接

将 `[user_name]` 替换为安装时指定的数据库运行用户名。

```bash
su - [user_name]
ogsql / as sysdba
```

进入 `ogsql` 交互界面，表示连接成功。若继续使用当前会话，请从[访问和使用 oGRAC](./access_and_use_ograc.md)中的“创建数据库用户”开始操作。

如需卸载本次安装的数据库，请先备份需要保留的数据，再按[本地安装](../installation_guide/single_node_guide/local_installation_on_a_single_node.md#5-卸载与清理可选)中的“卸载与清理”步骤操作。
