# 版本编译

搭建好编译环境后，可按照以下步骤进行版本编译，支持编译 debug 和 release 版本。

## 获取源码

```shell
chmod 755 -R compile_path
cd compile_path
git clone https://gitcode.com/opengauss/oGRAC.git
```

## 配置修改

如需关闭保护虚拟内存选项（编译安装 debug 版本时建议关闭）：

```shell
cd oGRAC/build
sed -i 's/DUSE_PROTECT_VM=ON/DUSE_PROTECT_VM=OFF/g' Makefile.sh
```

## 编译

### 单节点编译

单节点支持本地编译调试。单节点 RPM 编译打包和 RPM 部署**仅支持 Ubuntu 24.04 LTS x86**。

```shell
cd build
sh local_install.sh prepare
sh local_install.sh compile -b debug
# 首次全量 Debug 编译完成后，可执行增量编译
sh local_install.sh compile -b debug --incremental
```

- `-b, --build_type=<type>`：指定编译类型（release/debug，默认release）
- `--incremental`：启用增量编译，仅支持 debug；首次使用前必须完成一次全量 Debug 编译

针对 Ubuntu 24.04 LTS x86，要使用 `bash local_install.sh`，不要使用 `sh local_install.sh`，以免 `/bin/sh` 指向 `dash` 导致执行失败。完整环境准备和安装步骤请参考 [oGRAC Ubuntu 24.04 单节点安装指南](../installation_guide/single_node_guide/ubuntu_installation_on_a_single_node.md)。

#### 生成目录

本地编译输出包位于：`oGRAC/oGRAC-DATABASE-*-64bit`

### Ubuntu 24.04 单节点 RPM 编译出包

本方式适用于 Ubuntu 24.04 LTS x86，RPM 部署仅支持单节点。构建环境需已安装编译依赖和 `rpmbuild`；如果缺少 `rpmbuild`，可执行 `apt-get install -y rpm`。

在 `oGRAC/build` 目录执行：

```bash
cd oGRAC/build
# 构建 Release RPM
bash build_ograc_rpm.sh -b release

# 构建 Debug RPM
bash build_ograc_rpm.sh -b debug
```

`-b` 可指定 `release` 或 `debug`，默认为 `release`。`build_ograc_rpm.sh` 会自动执行 oGRAC 编译和 RPM 打包，无需提前执行 `local_install.sh compile`、`build.sh` 或 `build_ograc.sh`。

#### 生成目录

产物位于 `oGRAC/output/rpm/RPMS/x86_64/`：

```text
ograc_all_in_one-1.0.0-00.release.x86_64.rpm
ograc_all_in_one-1.0.0-00.debug.x86_64.rpm
```

在 `oGRAC/build` 目录可执行以下命令确认 release 产物：

```bash
ls -l ../output/rpm/RPMS/x86_64/ograc_all_in_one-1.0.0-00.release.x86_64.rpm
```

RPM 的配置、安装、验证和卸载方法请参考 [oGRAC Ubuntu 24.04 单节点安装指南](../installation_guide/single_node_guide/ubuntu_installation_on_a_single_node.md)。

### 两节点编译出包

针对 Ubuntu 24.04 LTS x86，oGRAC 支持两节点非 RPM 源码编译出包部署，编译及部署脚本应使用 `bash` 执行；不支持 RPM 部署双节点。完整步骤请参考 [oGRAC Ubuntu 24.04 两节点安装指南](../installation_guide/two_nodes_guide/ubuntu_two_node_installation.md)。

#### 下载第三方依赖并解压

- ARM 环境：

```bash
cd oGRAC/
wget --no-check-certificate https://opengauss.obs.cn-south-1.myhuaweicloud.com/6.0.0/binarylibs/gcc10.3/openGauss-third_party_binarylibs_openEuler_2203_arm.tar.gz
tar -zxf openGauss-third_party_binarylibs_openEuler_2203_arm.tar.gz
```

- CentOS 环境：

```bash
cd oGRAC/
wget --no-check-certificate https://opengauss.obs.cn-south-1.myhuaweicloud.com/6.0.0/binarylibs/gcc10.3/openGauss-third_party_binarylibs_Centos7.6_x86_64.tar.gz
tar -zxf openGauss-third_party_binarylibs_Centos7.6_x86_64.tar.gz
```

#### 执行编译脚本

```bash
cd oGRAC/build
# 基本用法（三方库解压在 oGRAC 目录内）
sh build_ograc.sh [release|debug] --with-dss

# 指定三方库所在目录（路径必须在 oGRAC 目录内，指向包含三方库文件夹的父目录即可）
sh build_ograc.sh [release|debug] --with-dss --third-party-path <path>

# 首次双节点全量 Debug 编译完成后，可执行增量编译
sh build_ograc.sh debug --with-dss --incremental
```

参数说明：

| 参数 | 说明 |
|------|------|
| `release` / `debug` | 指定编译类型（release：发布版本；debug：调试版本） |
| `--with-dss` | 启用 DSS 相关组件编译（两节点及以上部署必须） |
| `--incremental` | 启用增量编译，仅支持 debug；双节点场景必须与 `--with-dss` 一起使用并先完成一次全量 Debug 编译 |
| `--third-party-path <path>` | 指定三方库依赖的查找路径，指向包含 `openGauss-third_party_binarylibs_*` 文件夹的父目录即可，**路径必须在 oGRAC 目录内**；不指定时默认在 oGRAC 目录根目录查找 |
| `-h`, `--help` | 显示帮助信息 |

> **编译前环境检查**
>
> 编译脚本已内置环境预检功能，会在编译前自动检查三方库依赖、OS 版本兼容性等。如三方库已解压到 oGRAC 目录内，脚本会自动查找，无需额外指定。
>
> 如需提前验证环境配置是否正确，也可单独运行环境检查（不执行编译）：
> ```bash
> cd oGRAC/build
> sh build_dss.sh [release|debug] --check-only
> ```
>
> 如果三方库不在默认路径，可指定路径（非必填）：
> ```bash
> sh build_dss.sh [release|debug] <path> --check-only
> ```
>
> `--check-only` 仅执行编译前环境检查，不执行实际编译流程。
>
> 双节点增量编译会复用已有 Debug DSS/CBB 产物，并重新生成完整安装包。如果 DSS/CBB 源码或三方依赖发生变化，请执行全量编译。

#### 生成目录

输出包位于：`oGRAC/package/` 目录下
