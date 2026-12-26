# 两节点编译

本节介绍如何从源码构建两节点集群安装包。若已有与目标操作系统和 CPU 架构匹配的安装包，参见[集群安装准备](./preparation.md)。

## 1. 检查编译环境

完成[搭建编译环境](../../compilation_guide/setting_up_the_compilation_environment.md)和[获取源码及第三方依赖库](../../compilation_guide/compiling_the_version.md)中的两节点准备步骤后，以编译用户进入 `[compile_path]/oGRAC/build` 目录。

> [!NOTE]说明
>
> 以下命令以 openEuler（`/bin/sh` 指向 Bash）为例。在 Ubuntu 24.04 LTS 上，调用 `build_dss.sh` 和 `build_ograc.sh` 时，请将命令开头的 `sh` 替换为 `bash`，其余参数保持不变。

如需在编译前检查第三方依赖库的路径和架构，请根据依赖库所在目录执行相应的检查命令。

依赖库位于默认目录时，执行以下命令。

```bash
sh build_dss.sh release --check-only
```

依赖库位于其他目录时，将 `[third_party_path]` 替换为依赖库目录的父目录。

```bash
sh build_dss.sh release [third_party_path] --check-only
```

## 2. 编译两节点安装包

> [!NOTE]说明
>
> 编译 Debug 版本前，请关闭虚拟内存保护，避免部分环境因虚拟内存页配置导致数据库启动失败。
>
>   ```bash
>   cd [compile_path]/oGRAC/build
>   sed -i 's/DUSE_PROTECT_VM=ON/DUSE_PROTECT_VM=OFF/g' Makefile.sh
>   ```

根据编译类型执行以下命令之一。编译两节点集群安装包时，必须指定 `--with-dss`。

- Release 版本：`sh build_ograc.sh release --with-dss`。
- Debug 版本：`sh build_ograc.sh debug --with-dss`。

如需指定第三方依赖库目录的父目录，请在所选编译命令末尾追加 `--third-party-path [third_party_path]`，并将 `[third_party_path]` 替换为实际路径。以下以 Release 版本为例。

```bash
sh build_ograc.sh release --with-dss --third-party-path [third_party_path]
```

### 增量编译（可选）

在同一源码和编译环境中完成带 `--with-dss` 参数的 Debug 全量编译后，可执行以下命令进行增量编译。

```bash
sh build_ograc.sh debug --with-dss --incremental
```

增量编译复用已有的 DSS/CBB 调试版本，仅重新编译 oGRAC 内核，并重新生成 OM、部署脚本和完整安装包。如果 DSS/CBB 源码或第三方依赖库发生变化，请重新执行全量编译。

### 编译参数

| 参数 | 说明 |
|------|------|
| `release` | 编译发布版本，适用于功能验证和交付 |
| `debug` | 编译调试版本，包含调试符号，便于 gdb 调试 |
| `--with-dss` | 启用 DSS 相关组件（两节点及以上部署必须） |
| `--incremental` | 启用增量编译，仅支持 `debug`；两节点场景必须与 `--with-dss` 一起使用 |
| `--third-party-path <path>` | 指定包含 `openGauss-third_party_binarylibs_*` 目录的父目录。该路径必须位于 `oGRAC` 目录内，默认使用 `oGRAC` 根目录 |
| `-h`, `--help` | 显示帮助信息 |

## 3. 检查并分发安装包

编译成功后，安装包位于 `oGRAC/package/` 目录。请在 `oGRAC/build` 目录下执行以下命令查看安装包。

```bash
ls -lh ../package/*.tgz
```

选择与目标操作系统和 CPU 架构匹配的两节点安装包。Debug 版本的安装包文件名包含 `-debug-`。请勿分发文件名以 `-symbols.tgz` 结尾的符号包，也不得使用文件名包含 `-single-` 的单节点安装包。

以 Ubuntu 24.04 LTS（x86_64）为例，Release 和 Debug 安装包的文件名分别为 `openGauss-oGRAC-*-linux-x86_64.tgz` 和 `openGauss-oGRAC-*-linux-debug-x86_64.tgz`。请以实际生成的文件名为准。

完成[集群安装准备](./preparation.md)后，按[获取安装包](./package.md)中的步骤分发并解压安装包。更新现有集群时，应按升级流程操作，禁止直接覆盖集群运行目录。
