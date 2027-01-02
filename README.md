# Droidspaces 软件包构建

本仓库为 Droidspaces 容器构建并分发 ARM64 发行版软件包、运行期管理工具 [Droidspaces TUI](scripts/tui/README.md)、校验清单与 CNB 国内镜像。

## 产物总览

| 类别 | 固定 Release 标签 | 覆盖发行版（ARM64） | 触发方式 | 安装入口 |
| --- | --- | --- | --- | --- |
| Anland 桌面组件（KDE / GNOME / Niri / Hyprland / Mango / Denial） | `anland-<组件>-packages` | Ubuntu 26.04、Debian 13、Fedora 43/44/45、Arch Linux ARM | 每日 08:00（UTC+8）/ 手动 | `Gold-bug-tui.tar.gz` 中的 `install-anland-*.sh` |
| Anland labwc | `anland-labwc-packages` | Debian 13、Ubuntu 26.04、Termux 原生（aarch64/bionic） | 每日 08:00（UTC+8）/ 手动 | 容器：`Gold-bug-tui.tar.gz` 中的 `install-anland-labwc.sh`；Termux 原生：解压 `anland-labwc-termux-*.tar.gz` 后 `pkg reinstall ./anland-labwc-packages/termux/labwc-anland_*.deb` |
| **Anland Lws 合成器** | `anland-lws-packages` | Debian 13、Termux 原生（aarch64/bionic） | 每日 08:00（UTC+8）/ 手动（`lws.yml`） | Debian：下载 `anland-lws-debian13-*.tar.gz`，`sudo apt install ./anland-lws-packages/debian13/lws_*.deb`，然后运行 `lws`；Termux：下载 `anland-lws-termux-*.tar.gz`，`pkg reinstall ./anland-lws-packages/termux/lws-anland_*.deb`，然后运行 `startlws-anland` |
| Anland Next session | `anland-session-packages` | Ubuntu 26.04、Debian 13、Fedora 43/44/45、Arch Linux ARM | 每日 08:00（UTC+8）/ 手动 | `Gold-bug-tui.tar.gz` 中的 `install-anland-next.sh` |
| **labwc 静态可执行文件**（仅 labwc，纯 CPU；tag 回退版） | `labwc-static` | 任意现代 Linux 内核 ARM64（musl 静态；无 `/dev/shm` 修复，Android 容器需提供 `/dev/shm`） | 每日 08:00（UTC+8）/ 手动（`static.yml`） | 下载 `labwc-static-<版本>-arm64.tar.gz`，解压后直接运行 `labwc` |
| **labwc 静态 GPU 可执行文件**（混合静态，支持 kgsl/Turnip GPU；含 `labwc` 与 `labwc-vulkan`） | `labwc-static-gpu` | glibc ARM64（Ubuntu 24.04+、Debian 13 等）且具备 Mesa/EGL/Vulkan 运行时 | 每日 08:00（UTC+8）/ 手动（`static-gpu.yml`） | 下载 `labwc-static-gpu-<版本>-arm64.tar.gz`，解压后 `bash ../wayland ./anland-env ./labwc`（Vulkan 渲染器用 `./labwc-vulkan`） |
| **labwc 可移植 Glibc 前缀包**（保留全部功能） | `labwc-portable` | Debian 13 glibc 前缀（ARM64，可 chroot 或迁移运行；含 kgsl/Turnip、Vulkan、Xwayland、PipeWire） | 每日 08:00（UTC+8）/ 手动（`portable.yml`） | 下载 `labwc-portable-<版本>-arm64.tar.gz`，解压后 `chroot labwc-portable /bin/startlabwc-anland` 或运行 `labwc-portable/bin/startlabwc-anland` |
| **labwc 最小 Debian 13 Slim rootfs**（Docker / busybox；不编译） | `labwc-slim` | Debian 13（trixie）Slim 的 chroot rootfs；预编译 Anland labwc/Xwayland + Latest Mesa + PipeWire/WirePlumber/libcamera + busybox | 每日 08:00（UTC+8）/ 手动（`slim.yml`） | 下载 `labwc-slim-<版本>-arm64.tar.gz`，解压后运行 `labwc-slim/start-labwc-rootfs.sh` |
| Mesa + 视频编解码（VA-API） | `mesa-for-android-container` | Debian 12/13、Ubuntu 24.04/25.10（历史版本）/26.04、Fedora 43/44/45、Arch Linux ARM | 手动 | `install-mesa.sh` |
| Hangover Wine | `hangover-wine-packages` | Ubuntu 24.04/25.10/26.04、Debian 13、Fedora 43/44/45、Arch Linux ARM | 每周日 10:00（UTC+8）/ 手动 | `install-hangover-wine.sh` |
| Wine 开源替代字体 | `winefonts` | 通用（与发行版无关） | 本地脚本发布 | `install-winefonts.sh` |
| systemd 257 旧内核兼容包 | `systemd257-packages` | Ubuntu 26.04、Fedora 43/44/45、Arch Linux ARM | 手动 | 由 RootFS 构建期 `systemd257.sh` 消费 |
| Droidspaces TUI 与受管脚本 | `Gold-bug-tui` | 通用（覆盖上述受支持发行版） | 手动 | `install-tui.sh` / `droidspaces-tui` |

所有 CI 构建均使用 `ubuntu-24.04-arm` 原生 ARM64 runner（在目标发行版容器内编译）或 `ubuntu-26.04` 协调 runner。

## 源码来源与工作流

| 工作流 / 脚本 | 说明 | 默认源码来源 |
| --- | --- | --- |
| **构建 Anland 软件包**（`build-anland-packages.yml` + `build-anland-compositor.yml`） | 八条独立流水线并行构建与发布。每次先将 ref 解析为单个提交；`all` 中失败的平台沿用固定 Release 的旧包，指定单平台失败时不更新该 Release，没有新包时跳过发布。发行版桌面包包含配套 patched Xwayland，依赖由目标系统的 apt、dnf 或 pacman 管理；labwc 额外提供 `termux` 目标，在 `termux/termux-docker:aarch64` 容器中按 `producers/labwc/Termux/` 配方构建 Termux 原生（bionic）包，不重新构建 Xwayland。 | KDE、GNOME、Niri、Hyprland、Mango、Denial、labwc（含 `producers/labwc/Termux/`）：`https://github.com/KDJCPM/anland.git` 的 `legacy` 分支；Next session：`https://github.com/SuperTurtleDev/anland.git` 的 `main` 分支。 |
| **构建 Anland Lws 合成器**（`lws.yml`） | 为 [KDJCPM/Lws](https://github.com/KDJCPM/Lws) 添加 `--backend=anland`：Lws 作为 Anland producer 连接 daemon/Android consumer，将 CPU canvas 复制到 consumer 选中的 dmabuf，并把 consumer 的键盘/指针/触摸/滚轮/剪贴板事件接入正常 Wayland seat/data-device；`lws.patch` 与 `anland_backend/` 位于 Anland 的 `producers/lws/`。在 Debian 13 与 Termux 原生容器中分别构建 `lws` / `lws-anland` `.deb`，Debian 构建运行伪 daemon/consumer 端到端冒烟测试，发布 `anland-lws-packages`。 | `https://github.com/KDJCPM/anland.git` 的 `legacy` 分支（`producers/lws/`）；Lws 源码固定为 `KDJCPM/Lws` 提交 `172f33e`。 |
| **构建 labwc 静态可执行文件**（`static.yml`） | 仅为 labwc 添加：工作流与 `producers/labwc/Static/` 配方已回退到 tag `labwc-static`（`ef7a3da` / 旧发布 `7b0aab3`）状态（仅保留 cairo 源地址修复以可构建）：在 Alpine 3.22（musl）容器中完全静态编译 labwc + wlroots（pixman 软件渲染）+ Anland 后端，ELF 无 `DT_NEEDED`/无动态解释器，不依赖 EGL/GLES/Mesa、libinput、Xwayland 或 PipeWire；**不包含** `/dev/shm` 修复与伪 consumer 冒烟测试；发布 `labwc-static` 可执行文件 tar 包（非 `.deb`）。Android 无 `/dev/shm` 场景请使用 `labwc-static-gpu`。 | `https://github.com/KDJCPM/anland.git` 的 `legacy` 分支（`producers/labwc/Static/`）。 |
| **构建 labwc 静态 GPU 可执行文件**（`static-gpu.yml`） | 仅为 labwc 添加：在 Ubuntu 24.04 arm64 容器中构建混合静态版——labwc、wlroots、wayland、xkbcommon、pixman、glib、cairo、pango、harfbuzz、fontconfig、freetype、libxml2 等全部静态链接，仅 glibc 与 GPU 栈保持动态。产出两个二进制：`labwc`（默认，wlroots `gles2` + `gbm`，动态库仅 `libEGL.so.1`/`libGLESv2.so.2`/`libgbm.so.1`，不依赖 `libvulkan.so.1`，与动态版 labwc 的 GPU 闭包一致）与 `labwc-vulkan`（额外启用 wlroots `vulkan` 渲染器，额外依赖 `libvulkan.so.1`，使用目标 `libvulkan_freedreno.so` ICD）。两者 Anland 后端均使用 kgsl DRM render node，默认 GPU 渲染；`auto` 模式下 GPU 初始化失败回退 pixman（`wlroots-hybrid.patch`），`WLR_RENDERER=pixman` 强制 CPU；CI 校验两个 ELF 的 `DT_NEEDED` 白名单、运行时动态库解析、无 `/dev/shm` 冒烟测试（pixman 与 auto 回退）；发布 `labwc-static-gpu`。 | `https://github.com/KDJCPM/anland.git` 的 `legacy` 分支（`producers/labwc/StaticGpu/`）。 |
| **构建 labwc 可移植 Glibc 前缀包**（`portable.yml`） | 仅为 labwc 添加：在工作流中创建 Debian 13（trixie）arm64 chroot，编译 labwc 0.8.3、wlroots 0.18.2、Anland 后端、patched Xwayland 与完整运行时依赖；拉取并编译 `mesa-for-android-container`（Freedreno/Turnip kgsl、Vulkan、EGL/GLES/GLX/GBM/VA）；根路径为 `$PREFIX`，ELF 使用 `$ORIGIN` RUNPATH，动态链接器使用 Debian 13 的 `ld-linux-aarch64.so.1`；发布可迁移/可 chroot 的 `labwc-portable-<版本>-arm64.tar.gz`。 | `https://github.com/KDJCPM/anland.git` 的 `legacy` 分支（`producers/labwc/Portable/`）；Mesa：`https://github.com/lfdevs/mesa-for-android-container.git`（默认 `mesa-27.0.0-devel-20261129-r1`）。 |
| **构建 labwc 最小 Debian 13 Slim rootfs**（`slim.yml`） | 用 Docker 官方 `debian:13-slim` 搭建运行环境，**不编译**：labwc/Xwayland 使用 `anland-labwc-packages` 预编译 `.deb`，Mesa/驱动使用 `mesa-for-android-container` 的 Latest Release（`debian_trixie_arm64`）；安装音视频/XKB/字体等后卸载 bash/coreutils/apt/dpkg/systemd 等，并在容器内 `busybox --install -s /usr/bin`；导出 chroot rootfs 与外部启动脚本（绑定 `/dev/dri`、`/proc`、`/sys`、`/run/display.sock`、`XDG_RUNTIME_DIR` 到 `/xdg_dir`；`startlabwc-anland` 内 `XDG_RUNTIME_DIR=/xdg_dir`）。 | `https://github.com/KDJCPM/anland.git` 的 `legacy` 分支（`producers/labwc/Slim/`）；labwc/Xwayland：`anland-labwc-packages`；Mesa：`lfdevs/mesa-for-android-container` 的 Latest（或手动指定标签）。 |
| **分发 Mesa for Android Container**（`distribute-mesa.yml`） | 按版本号去重分发上游 Mesa 资产（保留所选版本及此前最多两个不同版本号），可选补充构建上游未提供的 Debian 12（bookworm）ARM64 资产（默认跳过并复用上次发布），同时同步 `msm_drm_drv_video.so` VA-API 驱动，生成 `mesa-distribution-manifest` 与 `mesa-versions-manifest`。 | Mesa：`https://github.com/lfdevs/mesa-for-android-container`；媒体解码：`https://github.com/Goldzxcbug/droidspaces-media-decode`。 |
| **构建 Hangover Wine 软件包**（`build-wine.yml`） | 构建各发行版 ARM64 原生 Hangover Wine 包并生成 `hangover-wine-manifest`；支持 `all` 或替换单个平台。 | `https://github.com/mikugirls/hangover.git` 的 `main` 分支。 |
| **Wine 开源替代字体**（`scripts/prepare-winefonts.sh`、`scripts/publish-winefonts.sh`） | 在本地从开源字体目录打包最高压缩率 `tar.xz`、校验 `FONT-LICENSES.tsv` 许可证清单，并发布 `winefonts` Release 与 `winefonts-manifest`。 | 由本地字体目录及 `FONT-LICENSES.tsv` 指定。 |
| **构建 systemd 257 软件包**（`build-packages.yml`） | 应用 `patches/` 中的 Droidspaces 旧内核及新工具链兼容补丁，按发行版原生格式构建完整 systemd 257 包族并生成 `SHA256SUMS`。 | 各目标发行版原生打包规则与 `patches/*.patch`。 |
| **发布 Droidspaces TUI**（`publish-tui.yml`） | 对 `scripts/package-tui.sh`、`scripts/render-standalone-installer.sh` 与 `scripts/tui/` 执行 `bash -n` 及 `shellcheck -S error` 检查，打包发布 `Gold-bug-tui.tar.gz`、`install-tui.sh` 与 `Gold-bug-tui-manifest`。 | 本仓库 `main` 分支的 `scripts/tui/`。 |
| **同步 GitHub Release 到 CNB**（`sync-cnb-release.yml`） | 手动同步单个或全部 GitHub Release 到 CNB 国内镜像。 | 当前仓库已发布的 GitHub Release。 |
| **清理过期 Actions 运行记录**（`cleanup-actions.yml`） | 按保留天数清理已完成的工作流运行记录与关联 artifact，默认 `dry_run: true`。 | — |

手动运行构建工作流时可按输入参数覆盖源码仓库或 ref。新增 Anland producer 配方、`producers/common/` 或共享源码修改应先提交并推送到所选 ref；Actions 从该远端提交读取源码和检查配方。

## 安装与发布约定

### 使用 Droidspaces TUI（推荐）

从 `Gold-bug-tui` Release 下载独立引导安装器 `install-tui.sh` 安装完整 TUI、所有组件安装器与共享库，详见 [Droidspaces TUI 文档](scripts/tui/README.md)：

```bash
curl -fsSLO https://github.com/KDJCPM/droidspaces-package/releases/download/Gold-bug-tui/install-tui.sh
sudo bash install-tui.sh --source github
```

### 从组件 Release 直接安装

- **Anland 组件**：从对应 `anland-<组件>-packages` 或 `anland-session-packages` Release 下载 `Gold-bug-tui.tar.gz`，保持解压后的 `tui/` 和 `tui/lib/` 目录完整（labwc 对应 `anland-labwc-packages`）：
  ```bash
  tar -xzf Gold-bug-tui.tar.gz
  sudo bash tui/install-anland-niri.sh --1
  ```
- **Anland labwc（Termux 原生）**：在 `anland-labwc-packages` Release 下载 `anland-labwc-termux-<版本>-aarch64.tar.gz`，解压后把 `anland-labwc-packages/termux/labwc-anland_*.deb` 复制到 Termux 中安装，然后运行 `startlabwc-anland`（需要 Anland: Termux 的 `anland` 守护程序及 `xwayland`/`mesa`/`pipewire`）。该归档不包含 patched Xwayland；TUI 桌面安装器仅支持 Debian 13 与 Ubuntu 26.04 容器。
- **Anland Lws（Debian 13 / Termux 原生）**：`anland-lws-packages` Release 提供 `anland-lws-debian13-<版本>-arm64.tar.gz` 与 `anland-lws-termux-<版本>-aarch64.tar.gz`。Debian 13：
  ```bash
  tar -xzf anland-lws-debian13-0.13.0+anland1-arm64.tar.gz
  sudo apt install ./anland-lws-packages/debian13/lws_*.deb
  # 确保 Anland daemon/consumer 已启动（默认 /run/display.sock）
  lws
  ```
  Termux Native（先安装 Anland: Termux 的 daemon/app、xwayland/mesa 等客户端依赖）：
  ```bash
  tar -xzf anland-lws-termux-0.13.0+anland1-aarch64.tar.gz
  pkg reinstall ./anland-lws-packages/termux/lws-anland_*.deb
  startlws-anland
  ```
  Lws 使用 CPU canvas 合成：consumer 缓冲区须为 CPU 可映射的 linear 8-bit SDR（Anland 线格式为 Android HAL `RGBA_8888(1)`/`RGBX_8888(2)`/`BGRA_8888(5)`/`BGRX_8888(7)`；HDR `R10G10B10A2(43)` 不支持，需在 Anland app 关闭 HDR），GPU 客户端走既有 linear dmabuf 软件导入；支持键盘/指针/触摸/垂直滚轮/UTF-8 剪贴板，不含 Xwayland、输入法、多输出、音频/摄像头。详见 `producers/lws/README.md`。
- **labwc 静态可执行文件（纯 CPU / 混合 GPU）**：`labwc-static` Release 已回退到 tag `labwc-static` 时期的纯静态（musl + pixman、无 glibc/GPU 依赖、**无 `/dev/shm` 修复**）版本；Android 容器没有 `/dev/shm` 时请使用 `labwc-static-gpu`（含 file-backed shm 修复），或为 `labwc-static` 提供 `/dev/shm`。`labwc-static-gpu` Release 提供混合静态 GPU 版 `labwc-static-gpu-<版本>-arm64.tar.gz`：
  ```bash
  tar -xzf labwc-static-gpu-0.8.3+anland6-arm64.tar.gz
  cd labwc-static
  bash ../wayland ./anland-env ./labwc          # 默认：EGL/GLES2（不依赖 libvulkan）
  bash ../wayland ./anland-env ./labwc-vulkan   # 可选：Vulkan 渲染器（需 libvulkan.so.1）
  ```
  混合版要求目标为 glibc >= 2.39（Ubuntu 24.04+、Debian 13、Ubuntu 26.04 等），并已提供与动态版 labwc 相同的 Mesa for Android Container/Turnip 运行时（`libEGL.so.1`、`libGLESv2.so.2`、`libgbm.so.1`；`labwc-vulkan` 或 Vulkan 客户端还需要 `libvulkan.so.1` 与 `libvulkan_freedreno.so`）以及 kgsl render node。默认 `labwc` 走 EGL/GLES，与动态版 GPU 闭包一致，可在没有 Vulkan loader 的环境启动；`labwc-vulkan` 支持 `WLR_RENDERER=vulkan`。两个二进制都可用 `WLR_RENDERER=gles2`（默认）、`pixman`（强制 CPU）或 `auto` 回退；纯静态版仍适用于无 GPU 栈或非 glibc 环境。详见 `producers/labwc/StaticGpu/README.md`。
- **Anland labwc（最小 Debian 13 Slim rootfs）**：在 `labwc-slim` Release 下载 `labwc-slim-<版本>-arm64.tar.gz`，解压后确保 Anland display daemon 运行在 `/run/display.sock`、`/dev/dri` 可用，然后直接运行：
  ```bash
  tar -xzf labwc-slim-0.8.3+anland5-arm64.tar.gz
  cd labwc-slim
  ./start-labwc-rootfs.sh
  ```
  该 rootfs 基于 Docker 官方 `debian:13-slim`，不含 bash/coreutils/apt/dpkg，使用 busybox 提供 `ls`/`mkdir`/`ps`/`sh` 等；按最小化需求还移除了 `foot`/`footclient`/`fuzzel`、D-Bus 客户端工具、`pw-*`/`spa-*` CLI、xkb 辅助工具、`fc-*` 查询工具、`clear`/`tput`/`tzselect`/`zdump`/`update-mime-database` 等，保留 SPA `.so` 插件、`dbus-daemon`、`fc-cache`，并在构建时执行 `fc-cache -fv`。`rootfs/startlabwc-anland` 将 `XDG_RUNTIME_DIR` 固定为 `/xdg_dir`（宿主 `XDG_RUNTIME_DIR` 的绑定），并尽力启动 D-Bus/PipeWire/WirePlumber/`pipewire-pulse`。rootfs 不含终端模拟器/启动器，需要时请自行加入。详见 `producers/labwc/Slim/README.md`。
- **Anland labwc（可移植 Glibc 前缀包）**：在 `labwc-portable` Release 下载 `labwc-portable-<版本>-arm64.tar.gz`。作为 chroot rootfs 使用：
  ```bash
  tar -xzf labwc-portable-0.8.3+anland5-arm64.tar.gz
  sudo mount --bind /dev labwc-portable/dev
  sudo mount -t proc proc labwc-portable/proc
  sudo mount --bind /sys labwc-portable/sys
  sudo chroot labwc-portable /bin/startlabwc-anland
  ```
  也可以不 chroot、直接运行 `labwc-portable/bin/startlabwc-anland`（启动器按自身路径计算 `$PREFIX`，显式调用随包的 Debian 13 动态链接器）。`startlabwc-anland` 会尽力启动私有 D-Bus 会话总线、PipeWire、WirePlumber 与 `pipewire-pulse`，日志写入 `$XDG_RUNTIME_DIR/anland-*.log`。两种方式都需要可用的 Anland display daemon（默认 socket `/run/display.sock`，可用 `ANLAND_SOCKET` 覆盖）与 kgsl 渲染节点（`/dev/dri/renderD128`，可用 `ANLAND_DRM_DEVICE` 覆盖）。详见 `producers/labwc/Portable/README.md`。
- **Mesa / Hangover Wine / Wine 字体**：可直接使用 TUI，也可从对应 Release 下载独立渲染好的单文件脚本（发布时通过 `scripts/render-standalone-installer.sh` 自动内联 `lib/operation-common.sh`）运行，例如 `sudo bash install-mesa.sh --1`。

安装器通用参数：`-1`/`--1`、`-2`/`--2`、`-3`/`--3` 分别选择 GitHub、`gh-proxy.com` 代理和 CNB，`--uninstall` 用于卸载。

### 清单、共享库与 CNB 同步

- **共享库**：`scripts/tui/lib/` 中的共享函数（事务锁与备份恢复 `operation-common.sh` 及 Anland 共用库 `anland-*.sh`）随 `Gold-bug-tui.tar.gz` 一起打包发布，系统安装目标为 `/usr/local/lib/droidspaces/tui/`。RootFS 构建通过 `sync-tui.sh` 下载校验同一压缩包并安装到容器内。
- **校验清单**：Anland 桌面归档目录为 `anland-<组件>-packages/<小写平台>/`，由 `anland-<组件>-manifest` 映射附件与摘要（Niri、Hyprland、Mango、Denial 和 Next session 同时提供 `SHA256SUMS`）；Mesa、Hangover Wine 与 Wine 字体均附带各自 manifest 供 GitHub/CNB 校验；沿用的旧包保留自身构建信息。
- **CNB 同步**：所有自动发布工作流默认同步到 CNB，需要配置仓库 Secret `CNB_TOKEN` 和 Variable `CNB_REPO`，手动触发时可关闭 `publish_cnb`。
