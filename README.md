# DPD-FW-WRT

在 [VIKINGYFY/OpenWRT-CI](https://github.com/VIKINGYFY/OpenWRT-CI) 基础上做的
ImmortalWrt 云编译。**固件源码始终是上游 `VIKINGYFY/immortalwrt@owrt`**，本仓库
只做少量构建期改动（默认值、设备清单、包裁剪）。

数据面本身（DPD、einat、honk p1 core）在 **[kwrum1/dpd-fw](https://github.com/kwrum1/dpd-fw)**
编译发布，本仓库只下载产物。IPQ60xx 上不启用 eBPF 数据面，走内核
flowtable / PPE；`ebpf/` 目录保留，但不会装进这些镜像。

## 当前构建范围（重要）

只编译 **Qualcommax IPQ60xx**，由两个工作流分别出 PPE 和 NSS 两套固件，矩阵都是下面两个配置：

| 工作流 | 源码分支 | 加速路径 |
|---|---|---|
| `QCA-PPE` | `VIKINGYFY/immortalwrt@owrt` | 内核 flowtable / PPE |
| `QCA-NSS` | `VIKINGYFY/immortalwrt@main` | QCA NSS 固件栈 |

| 配置 | 说明 |
|---|---|
| `IPQ60XX-WIFI-YES` | 带无线（ath11k + 对应固件包） |
| `IPQ60XX-WIFI-NO` | 不带无线（`kmod-ath11k*`、`ath11k-firmware-*` 全部 `=n`） |

两个配置包含的设备完全相同，只有这三个：

| 设备 profile | 机型 |
|---|---|
| `jdcloud_re-cs-02` | 京东云 RE-CS-02 |
| `jdcloud_re-cs-07` | 京东云 RE-CS-07 |
| `jdcloud_re-ss-01` | 京东云 RE-SS-01 |

其余平台（X86、ROCKCHIP、IPQ807X、IPQ53XX、IPQ95XX、MEDIATEK、AIROHA）的
`Config/*.txt` 和对应工作流（`EBPF-WRT-ALL`、`MTK-ALL`、`WRT-TEST`）
已删除，不再参与编译。如需恢复，从 git 历史里取回即可。

## 固件默认值

| 项目 | 值 | 注入位置 |
|---|---|---|
| 主机名 | `HOMR` | `Scripts/Settings.sh` → `package/base-files/files/bin/config_generate` |
| WiFi 名称（SSID） | `Superman` | `Scripts/Settings.sh` → `luci-app-router-tool` 的出厂预设 `/etc/config/router-tool` |
| WiFi 密码 | `@1234567890` | 同上 |
| WiFi 地区（country） | `US` | `Scripts/Settings.sh` → `wifi-scripts` 的 `mac80211.uc` 生成器 |
| LAN 地址 | `192.168.10.1` | `Scripts/Settings.sh` 全局替换 `192.168.x.x` |
| LuCI 密码 | 无（首次登录直接进） | `WRT_PW: 无` |
| 主题 | `vantage` | `WRT_THEME` |

这些值由 `.github/workflows/QCA-PPE.yml` 的 `WRT_NAME` / `WRT_SSID` /
`WRT_WORD` / `WRT_IP` 传入 `WRT-CORE.yml`，再由 `Scripts/Settings.sh` 写进源码树。

### 三个值各自怎么生效

1. **主机名**：`config_generate` 是首启生成 `/etc/config/system` 的脚本，里面
   `set system.@system[-1].hostname='...'` 被 sed 换掉。
2. **SSID / 密码**：上游 `wifi-scripts` 在首启生成 `/etc/config/wireless` 时会读
   `/etc/config/router-tool` 的 `defaults` 段作为出厂预设；`Settings.sh` 改的就是
   这个文件里的 `option ssid ''` / `option key ''`。
   密码必须满足上游校验：8-63 位可打印 ASCII，否则整条预设被丢弃、回落到
   `12345678`。`@1234567890` 满足该规则。
3. **地区**：生成器里 `let country = uc(configured_country || 'US');` 被改写成
   `let country = uc('US');`，无论板级默认值和 provision 存储写的是什么，生成出来
   的每个 `wifi-device` 都是 `option country 'US'`。

`Settings.sh` 对这三处都加了断言：sed 之后 grep 不到期望值就 `exit 1`，不会出现
「编译成功但默认值没改」的静默失败。

> 注意：以上都是**出厂默认值**。用 sysupgrade 保留配置升级时，
> `/etc/config/system`、`/etc/config/wireless` 会原样保留，新默认值不生效；
> 只有首次启动或恢复出厂才会用到这里设置的值。

## 额外引入的插件

| 包 | 来源 | 作用 |
|---|---|---|
| `luci-app-oaf`（含 `oaf`、`appfilter`） | `destan19/OpenAppFilter@oaf-6.1` | 应用过滤（内核 DPI） |
| `luci-app-gecoosac`（含 `gecoosac`） | `VIKINGYFY/packages@main` | gecoosac 客户端 |
| `luci-app-harbor-file` | `destan19/luci-app-harbor-file@main` | Harbor 文件管理 |
| `luci-app-podman` | `Zerogiven-OpenWRT-Packages/luci-app-podman@main` | Podman 管理界面（本体未选，见下） |

这些插件由 `Scripts/Packages.sh` 的 `UPDATE_PACKAGE` clone 进 `package/`，并在
`Config/GENERAL-STOCK.txt` 里以 `CONFIG_PACKAGE_*=y` 选中；两个 WiFi 变体都会带上。

`luci-app-podman` 只装了 LuCI 界面：podman 本体连同 conmon / netavark /
slirp4netns 等依赖大约 40 MB 以上，ipq60xx 的 128 MB flash 装不下。要用的话在
`Config/GENERAL-STOCK.txt` 里加 `CONFIG_PACKAGE_podman=y`，并做好镜像超限的准备。

## 发布形式

- 每个配置一个 release，tag 为 `dpd-fw-wrt-<CONFIG>-<构建时间>`，例如
  `dpd-fw-wrt-IPQ60XX-WIFI-YES-26.12.05-06.12.01`。
- 固件文件名以 `dpd-fw-wrt-` 开头，带机型、wifi 变体（`YES` / `NO`）和时间：
  `dpd-fw-wrt-jdcloud_re-cs-02-YES-26.12.05-06.12.01.img`。
- 每个 release 附带 `provenance-<CONFIG>.txt`：源码提交、配置、内核、clang/libbpf。
- 编译结束若 `upload/` 里没有任何大于 1 MB 的镜像，流水线会直接失败，不会发出
  只有配置文件的空 release。

## 触发

| 方式 | 行为 |
|---|---|
| 定时 | `Auto-Clean` 每天 04:00（北京时间）清空旧 release / tag / artifacts / 运行记录，完成后通过 `workflow_run` 触发 `QCA-PPE` 和 `QCA-NSS` 各两个 job |
| 手动 | Actions → `QCA-PPE` / `QCA-NSS` → Run workflow；`PACKAGE` 可追加 `.config` 行，`TEST=true` 只生成配置不出镜像 |
| 缓存 | `Cache-Clean` 每周日 04:00 清空 Actions 缓存 |

## 构建流程（`WRT-CORE.yml`）

1. checkout → `Scripts/Fetch-DPD.sh` 拉 `kwrum1/dpd-fw@arm` 的包骨架（仅用于
   provenance，不装进 IPQ 镜像）
2. 装编译依赖（clang / libbpf / llvm 等）
3. 从 `Config/<CONFIG>.txt` 解析 target / subtarget
4. clone `VIKINGYFY/immortalwrt@owrt`，删掉国内镜像源
5. `Scripts/verify-drift.sh` 一致性闸门（包清单 ↔ menu.d ↔ ACL ↔ `/etc/config`）
6. 恢复构建缓存（`.ccache`、`staging_dir/host*`、`staging_dir/tool*`）
7. `feeds update/install` → `Packages.sh` / `Handles.sh`
8. `Settings.sh` 生成 `.config` 并注入默认值 → `make defconfig`
9. `make download` → `make -j$(nproc)`，失败回退 `make -j1 V=s`
10. 打包、校验镜像存在、生成 provenance、发 release

## 目录

```
Config/              各配置的 defconfig 片段（当前只有 IPQ60XX-WIFI-YES/NO + GENERAL-STOCK）
ebpf/                数据面包（IPQ60xx 不安装）：router-dataplane、einat-ebpf、LuCI
patches/honk/        honk 包源码补丁（X86/RK 历史路径，IPQ 用上游原版）
Scripts/             Packages.sh / Handles.sh / Settings.sh / verify-drift.sh
.github/workflows/   QCA-PPE + 公用核心 WRT-CORE + Auto-Clean / Cache-Clean
```

## 维护

- **改设备**：编辑 `Config/IPQ60XX-WIFI-YES.txt` / `IPQ60XX-WIFI-NO.txt` 的
  `CONFIG_TARGET_DEVICE_qualcommax_ipq60xx_DEVICE_*` 列表，两个文件保持一致。
- **改默认主机名 / SSID / 密码 / LAN**：改 `.github/workflows/QCA-PPE.yml` 里的
  `WRT_NAME` / `WRT_SSID` / `WRT_WORD` / `WRT_IP`。
- **改 WiFi 地区**：改 `Scripts/Settings.sh` 里的 `WRT_COUNTRY`（当前为 `US`）。
- **上游漂移**：`Settings.sh` 的 sed 都带断言，上游改了写法会直接构建失败，
  不会静默用回上游默认值。
- **构建缓存**：包含 `.ccache`、`staging_dir/host*`、`staging_dir/tool*`；`dl/`
  里已下载的源码包会被 `make download` 直接复用。
