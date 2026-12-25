# Banana Pi BPI-R3 Mini — OpenWrt 25.12.2 GitHub Actions 云编译

这是一个可直接推送到 GitHub 的纯源码编译模板。GitHub Actions 会从 OpenWrt 官方仓库检出 `v25.12.2`，下载依赖与源码，在本机托管 runner 上完整编译固件，并把生成的固件上传为可下载的 Actions Artifact。

不需要本地 Linux 环境、交叉编译工具链或任何仓库密钥。

## 编译目标

| 项目 | 值 |
| --- | --- |
| 设备 | Banana Pi BPI-R3 Mini（`bananapi,bpi-r3-mini`） |
| OpenWrt | `25.12.2`，Git 标签 `v25.12.2` |
| 目标平台 | `mediatek/filogic`（MediaTek Filogic，AArch64） |
| 设备 ID | `bananapi_bpi-r3-mini` |
| 根文件系统 | Squashfs |
| Runner | `ubuntu-24.04`（GitHub 托管） |
| 预计耗时 | 首次完整编译通常需要几十分钟到数小时，取决于 runner 与下载速度 |

默认固件包含：

- OpenWrt 官方为 BPI-R3 Mini 定义的全部默认软件包（包括 Wi‑Fi/Filogic 固件、USB3、风扇、EEPROM、以太网 PHY 固件、ext4/f2fs 工具等）。
- LuCI 网页管理界面（Bootstrap 主题）、Firewall 页面、Package Manager 页面。
- LuCI 基础界面、Firewall、Package Manager 的简体中文语言包。

不包含任何非官方插件源、主题或闭源驱动。

## 仓库文件

```text
.
├── .github/
│   └── workflows/
│       └── build.yml       # GitHub Actions 编译、校验、上传固件
├── configs/
│   └── r3-mini.seed        # 目标设备、镜像类型、软件包选择
└── README.md
```

## 使用方法

### 1. 创建 GitHub 仓库并上传这些文件

在 GitHub 新建一个空仓库（不要勾选自动生成 README 或 `.gitignore`），然后在本目录执行：

```bash
git init
git add .
git commit -m "Add OpenWrt 25.12.2 build for BPI-R3 Mini"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

也可以使用 GitHub Desktop 或网页上传，但必须保留目录结构，尤其是 `.github/workflows/build.yml`。

### 2. 启动编译

- **自动方式**：首次推送到 `main` 分支时会自动触发，因为本次提交包含 workflow 或其引用的配置文件。
- **手动方式**：打开仓库的 **Actions** → 左侧 **Build OpenWrt for BPI-R3 Mini** → **Run workflow** → 选择 `main` → 再次点击 **Run workflow**。

公开仓库使用标准 GitHub 托管 runner 不消耗私有仓库的 Action 分钟数；私有仓库会计入账户的每月免费额度。请勿在编译运行期间反复推送无关提交。

### 3. 下载固件

编译成功后，打开本次 workflow run，在页面底部的 **Artifacts** 区域下载：

```text
openwrt-v25.12.2-bpi-r3-mini
```

Artifact 保留 30 天，下载后解压即可。解压后的主要文件：

| 文件 | 用途 |
| --- | --- |
| `openwrt-25.12.2-mediatek-filogic-bananapi_bpi-r3-mini-squashfs-sysupgrade.itb` | **日常升级使用的主固件**。适用于当前已运行兼容 OpenWrt 布局的设备。 |
| `openwrt-25.12.2-mediatek-filogic-bananapi_bpi-r3-mini-initramfs-recovery.itb` | 恢复用 initramfs 镜像，由官方设备定义生成；不是常规 sysupgrade 升级包。 |
| `openwrt-25.12.2-mediatek-filogic-bananapi_bpi-r3-mini-snand-factory.bin` | SPI‑NAND 工厂镜像，用于对应的首次安装/恢复流程。 |
| `*-snand-preloader.bin`、`*-snand-bl31-uboot.fip` | SPI‑NAND 引导相关组件。 |
| `*-emmc-gpt.bin`、`*-emmc-preloader.bin`、`*-emmc-bl31-uboot.fip` | eMMC 分区表和引导相关组件。 |
| `SHA256SUMS` | 本次构建产物的 SHA-256 校验值；工作流在上传前已执行 `sha256sum --check`。 |
| `openwrt.config` | `make defconfig` 解析后的最终完整配置，可用于核对实际启用的软件包。 |
| `config.buildinfo`、`feeds.buildinfo`、`version.buildinfo` | OpenWrt 自动生成的构建信息（存在时一并打包）。 |

> **刷机安全提醒**
>
> - 本构建只适用于 **Banana Pi BPI-R3 Mini**，不要用于 BPI-R3、R3 Mini 的其他变种或 BPI-R4。
> - `sysupgrade.itb` 是 OpenWrt 系统升级包。若设备当前运行的是厂商固件、其他系统，或不确定分区/引导布局，不要直接把它当首次安装包；请先按 Banana Pi/OpenWrt 官方针对 BPI-R3 Mini 的安装说明操作。
> - factory 镜像、preloader、U-Boot、GPT 等属于底层组件，写错位置可能导致无法启动。只有在你明确需要刷新对应存储（SPI‑NAND 或 eMMC）并清楚恢复方法时才使用。
> - 升级前备份配置，保持供电稳定，并尽量通过有线网络操作。

在 Windows 上可用 PowerShell 核对下载文件的校验值：

```powershell
Get-FileHash .\openwrt-25.12.2-mediatek-filogic-bananapi_bpi-r3-mini-squashfs-sysupgrade.itb -Algorithm SHA256
```

将结果与 `SHA256SUMS` 中对应行比较。

## 自定义固件

编辑 [`configs/r3-mini.seed`](configs/r3-mini.seed) 即可，无需修改 workflow。推荐先只改这一处：

```ini
# 例如启用 Web 终端和 htop
CONFIG_PACKAGE_luci-app-ttyd=y
CONFIG_PACKAGE_htop=y
```

配置文件中已经列出可直接取消注释的可选示例：

- LuCI 应用：`luci-app-ttyd`（网页终端）、`luci-app-upnp`、`luci-app-wol`（网络唤醒）、`luci-app-sqm`（QoS）、`luci-app-ddns`（动态 DNS）、`luci-app-statistics`（统计）。这些应用在固定版本的 LuCI feeds 中都有简体中文翻译，启用应用后会自动选中。
- 命令行工具：`htop`、`curl`、`nano`、`bash`、`tcpdump`、`wget-ssl`、`openssh-sftp-server`。

新增软件包的规则：

1. 必须是 OpenWrt 25.12.2 官方 feeds 中、适用于 `mediatek/filogic` 的包，并写成 `CONFIG_PACKAGE_<包名>=y`。不确定包名时，可在 [OpenWrt 25.12.2 软件包目录](https://downloads.openwrt.org/releases/25.12.2/packages/aarch64_cortex-a53/) 中查找；带内核模块的包还需与当前内核版本匹配。
2. 编译进固件的包用 `=y`，不要用 `=m`（workflow 会把启用的软件安装进固件镜像）。
3. 简体中文已经由 `CONFIG_LUCI_LANG_zh_Hans=y` 全局开启。`luci-i18n-*-zh-cn` 是 LuCI 构建系统生成的隐藏包，**不要再把它们写成 `CONFIG_PACKAGE_luci-i18n-...=y`**；Kconfig 会丢弃这些隐藏包。启用 `luci-app-*` 后，`make defconfig` 会自动加入对应的中文翻译。若某个应用在上游没有中文翻译，界面会回退到英文。为兼容旧版模板，工作流也会在配置阶段自动移除这类直接选择并改用语言开关，同时在日志中给出警告。
4. 配置里的每个 `CONFIG_PACKAGE_*=y` 都会在 `make defconfig` 后被核对。如果名称写错、该版本不存在或不适用于此目标，工作流会在下载源码前报错并指出包名，不会拿错误配置继续编译。工作流还会核对默认 LuCI 组件和所列可选应用的中文翻译是否确实被选中。

修改配置后提交并推送到 `main`，会自动开始新一轮编译；也可以在 Actions 页面手动触发。产物名称固定为 `openwrt-v25.12.2-bpi-r3-mini`，同一仓库新的成功构建会更新 artifact。

注意：大量软件包会增加编译时间、固件大小和所需磁盘空间。若固件超过设备分区容量，镜像生成阶段会失败；请先增加少量必要的软件包，再逐步调整。

## Workflow 做了什么

1. 检出本仓库的配置。
2. 清理 runner 上与编译无关的 SDK，释放磁盘空间。
3. 安装 Ubuntu 主机侧编译依赖（编译器、flex/bison、Python、ncurses/OpenSSL、压缩工具等）。
4. 浅克隆官方 `openwrt/openwrt` 的 `v25.12.2` 标签。
5. 执行 `./scripts/feeds update -a` 与 `./scripts/feeds install -a`。
6. 读取 `configs/r3-mini.seed` 生成 `.config`（遇到旧版直接选择 `luci-i18n-*` 的配置时自动改用语言开关），执行 `make defconfig`，并核对目标设备、镜像类型、请求的软件包以及由语言选项自动生成的中文翻译包。
7. 执行 `make -j$(nproc) download V=s` 预下载源码。
8. 执行 `make -j$(nproc) V=s` 编译工具链、内核、软件包并生成固件镜像。
9. 收集 BPI-R3 Mini 的构建产物，生成 `SHA256SUMS` 并自检。
10. 上传固件 Artifact。若编译失败，则额外上传 `download.log` / `build.log`，保留 7 天，便于在 Actions 日志中定位问题。

只使用了 GitHub 官方维护的 `actions/checkout@v7` 和 `actions/upload-artifact@v7`，没有第三方 Action 或远程执行脚本。

## 常见问题

### 第一次运行要多久？

需要从零构建交叉编译工具链与内核，首次通常耗时较长。工作流超时设为 350 分钟（GitHub 托管 runner 单 job 上限为 6 小时）。不要在运行中频繁修改配置或取消任务；失败后如属于上游下载超时，可打开失败的 run 点击 **Re-run failed jobs**。

### 编译失败时先看哪里？

打开失败的 run → 点击失败的 build job → 展开红色的失败步骤。源码/软件包构建失败通常会出现在 **Download source archives** 或 **Compile firmware**。如果日志太长，可下载 `build-log-<run_id>-<attempt>` Artifact。若提示某个软件包名称未通过配置校验，请修正 `configs/r3-mini.seed` 中的名称。

### 为什么产物里有多个镜像？

它们都来自 OpenWrt 官方对 `bananapi_bpi-r3-mini` 的设备定义。普通升级只需要 `squashfs-sysupgrade.itb`；恢复/首次安装所需的 factory 或引导组件必须按该设备的官方流程使用。

### 如何确认最终固件里确实包含所选软件？

下载 Artifact 中的 `openwrt.config`，搜索 `CONFIG_PACKAGE_<包名>=y`；也可在刷入后使用 `apk list --installed`（OpenWrt 25.12 使用 apk 包管理器）核对已安装软件包。

### 这个模板适用于其他设备或其他 OpenWrt 版本吗？

可以借鉴，但不能只改版本号或型号就假定可用。不同版本的软件包名称、内核和镜像布局可能不同。本模板固定并校验的是 OpenWrt `v25.12.2` 的 `mediatek/filogic` 目标下的 `bananapi_bpi-r3-mini`。
