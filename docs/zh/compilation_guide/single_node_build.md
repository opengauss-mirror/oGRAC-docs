# 单节点编译

请根据单节点安装方式选择本地编译或 RPM 打包。

## 编译准备

在编译机上完成[搭建编译环境](./setting_up_the_compilation_environment.md)和[获取源码及第三方依赖库](./compiling_the_version.md)中的单节点准备步骤。

## 本地编译

以编译用户进入 `[compile_path]/oGRAC/build` 目录。

> [!NOTE]说明
>
> 以下命令以 openEuler（`/bin/sh` 指向 Bash）为例。在 Ubuntu 24.04 LTS 上，请将 `sh local_install.sh` 替换为 `bash local_install.sh`，其余参数保持不变。

编译 Debug 版本时，建议关闭虚拟内存保护。如需关闭，请在编译前执行以下命令。

```bash
sed -i 's/DUSE_PROTECT_VM=ON/DUSE_PROTECT_VM=OFF/g' Makefile.sh
```

通过 `-b <type>` 或 `--build_type=<type>` 指定构建类型，默认值为 `release`。首次编译时选择以下一种方式。

- Release 版本：`sh local_install.sh compile -b release`。
- Debug 版本：`sh local_install.sh compile -b debug`。

增量编译仅适用于 Debug 版本。首次全量编译 Debug 版本后，可在同一源码和 `build` 目录下执行以下命令。

```bash
sh local_install.sh compile -b debug --incremental
```

增量编译复用已有的 CMake 缓存，仅重新编译受源码修改影响的目标。

全量编译和增量编译均在源码目录下生成 `oGRAC-DATABASE-*-64bit` 安装目录，后续安装步骤相同。

编译完成后，参见[本地安装](../installation_guide/single_node_guide/local_installation_on_a_single_node.md)。

## RPM 打包

单节点 RPM 打包仅适用于 Ubuntu 24.04 LTS（x86_64）。请使用支持 Ubuntu 24.04 单节点 RPM 打包的源码版本。`7.0.0` 分支的 RPM 规格文件与本节的单节点打包流程不同。

检查编译机是否已安装 `rpmbuild`。

```bash
command -v rpmbuild
```

若未安装 `rpmbuild`，请以 root 用户执行以下命令。

```bash
apt-get update
apt-get install -y rpm
```

以编译用户进入 `[compile_path]/oGRAC/build` 目录，根据构建类型执行以下命令之一。

- Release 版本执行 `bash build_ograc_rpm.sh -b release`。
- Debug 版本执行 `bash build_ograc_rpm.sh -b debug`。

`-b` 的可选值为 `release` 和 `debug`，默认值为 `release`。`build_ograc_rpm.sh` 自动完成编译和打包，无需预先执行 `local_install.sh compile`、`build.sh` 或 `build_ograc.sh`。

构建完成后，RPM 包位于 `oGRAC/output/rpm/RPMS/x86_64/` 目录。以下示例使用 1.0.0 版本的文件名。检查和安装 RPM 包时，请使用实际生成的文件名。

```text
ograc_all_in_one-1.0.0-00.release.x86_64.rpm
ograc_all_in_one-1.0.0-00.debug.x86_64.rpm
```

以下以 Release 版本为例，在 `oGRAC/build` 目录中检查 RPM 包及其信息。

```bash
ls -l ../output/rpm/RPMS/x86_64/ograc_all_in_one-1.0.0-00.release.x86_64.rpm
rpm -qip ../output/rpm/RPMS/x86_64/ograc_all_in_one-1.0.0-00.release.x86_64.rpm
```

将生成的 RPM 包复制到目标主机，参见[RPM 安装](../installation_guide/single_node_guide/ubuntu_installation_on_a_single_node.md)。
