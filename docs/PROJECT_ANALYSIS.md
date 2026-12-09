# Mister Download Manager (MDM) 项目分析与使用总结

> 分析基于仓库当前状态（版本 `0.6.0-pre.1`，Rust Edition 2024，MSRV `1.98`）。

---

## 一、项目概况与定位

**Mister Download Manager (MDM)** 是一个使用 **Rust** 从零编写的免费开源（GPL-3.0）多平台下载管理器。

* **核心定位**：以**净室开发（Clean-room）**方式重制 Internet Download Manager (IDM) 的经典交互与工作流，同时补齐 IDM 缺失的现代能力（BitTorrent、跨平台、局域网远程控制、aria2 JSON-RPC、AI MCP Server 等），并在下载速度与落盘效率上超越 IDM。
* **代码规模**：Workspace 包含 **20 个 Rust Crate**，纯 Rust 源码约 **35 万行**；另含浏览器扩展（Chrome / Firefox / Safari）、Android 原生壳工程（Kotlin / Gradle）、Cloudflare Worker 崩溃转发服务、87 语应用翻译、22 语官网与帮助文档及全套 CI/CD、Fuzzing 与自动化测试工具链。
* **支持平台**：
  * **Windows**：Windows 10/11（x64、ARM64、x86，提供安装版、便携版与 WinGet；含实验性 Windows 7 支持）。
  * **Linux**：x86-64 与 ARM64（提供 `.deb`、`.rpm`、`AppImage`、`.tar.gz`，测试覆盖 GNOME / KDE Plasma / Xfce / Cinnamon 及 X11 / Wayland）。
  * **macOS**：Apple Silicon 与 Intel（`.dmg`，目前标记为实验性版本）。
  * **Android**：源码预览阶段（分为支持 YouTube 的 `full` 版与合规上架用的 `play` 版）。
  * **服务端 / NAS**：支持 `--headless` 无界面模式与官方 Docker 镜像部署。

---

## 二、整体架构与 Crate 职责划分

项目遵循**依赖向内收敛**的原则：下载引擎对 UI 零感知，桌面端、CLI、MCP、远程控制与浏览器宿主均复用同一套核心引擎与 IPC 协议。

| 架构层级 | Crate 路径 | 约略代码量 | 核心职责 |
| :--- | :--- | ---: | :--- |
| **核心引擎** | `crates/engine` | ~33,066 行 | HTTP(S)/FTP(S) 分段下载、动态切片调度、断点续传、限速、校验、TLS/代理/DoH/DoT、网盘解析、远程 ZIP 预览与定点修复、HF/GitHub 抓取 |
| | `crates/torrent` | ~11,940 行 | 基于定制版 `librqbit` 的 BitTorrent / Magnet、选择性下载、做种、IP 黑名单与 Peer 过滤 |
| | `crates/tools` | ~39,009 行 | 封装并自动校验更新外部工具 `yt-dlp`、`ffmpeg`、`gallery-dl`、`Node.js`，含网卡绑定中继与独立工作目录 |
| | `crates/extract` | ~5,441 行 | 压缩包解压（进程内 zip/tar/gz/xz + 外部 7-Zip 处理 7z/RAR）与归档完整性测试 |
| | `crates/debrid` | ~4,180 行 | Debrid 加速服务官方 API（Real-Debrid、AllDebrid、Premiumize、TorBox、Mega-Debrid） |
| **交互与入口** | `crates/app` | ~220,482 行 | 主桌面/移动端 GUI（基于 `egui`/`eframe`）、下载队列与计划任务、主题引擎、设置、系统集成、Headless 运行循环 |
| | `crates/android` | ~965 行 | Android `GameActivity` 加载的原生动态库 `libmdm.so` 桥接层 |
| | `crates/cli` | ~4,221 行 | 无头命令行下载（`get`/`resume`/`video-get`/`torrent-get` 等）与桌面端自动化 API 控制 |
| **生态与协议** | `crates/ipc` | ~7,302 行 | 单实例本地 Socket 通信（Token 保护）、数据目录规范、共享捕获规则与站点规则 |
| | `crates/nmhost` | ~3,699 行 | 浏览器 Native Messaging Host，衔接浏览器扩展与主程序 |
| | `crates/remote` | ~4,592 行 | 局域网 HTTPS 远程控制服务端（SPAKE2 安全配对、mDNS 发现、内置 PWA 页面） |
| | `crates/aria2` | ~3,278 行 | 兼容 aria2 的 `/jsonrpc` HTTP & WebSocket 接口，支持 AriaNg 等第三方客户端 |
| | `crates/mcp` | ~584 行 | 基于官方 `rmcp` SDK 的 stdio MCP Server，供 AI 助手直接管理下载任务 |
| | `crates/cnl` | ~884 行 | Click'n'Load 2 本地监听（`127.0.0.1:9666`），对接 Link Grabber |
| **基础设施** | `crates/crash` | ~6,420 行 | 进程外崩溃/卡死监控、Minidump 抓取、离线符号化堆栈还原 |
| | `crates/labserver` | ~11,115 行 | 自建 HTTP Range / FTP(S) 故障注入测试服务器（限速、断连、文件变更及模拟网盘/GitHub/HF） |
| | `crates/adblock` / `geo` / `version` / `filedialog` | ~996 行 | 手机内置浏览器广告拦截、离线 IP 归属地与国旗映射、版本规范、文件对话框封装 |

---

## 三、核心技术亮点

### 1. 高性能下载引擎（`crates/engine`）
* **动态分段与慢连接接管**：强制 HTTP/1.1 保证每个 Worker 独占真实 TCP 连接；空闲 Worker 自动对半切分剩余最大分片；卡顿超过 2 秒或显著慢于均值的连接自动重连/接管；采用 `craft-atomic` 原子化落盘续传状态，写入稀疏文件 `.mdm.part`，下载完成免合并直接改名就绪。
* **多镜像并行拉取**：支持同一文件配置多个镜像源（`--mirror`），校验一致后并发从多服务器拉取分片。
* **反爬 / TLS 指纹兜底**：当常规 `reqwest` 请求被目标站点的机器人检测拒绝时，自动切换到基于 BoringSSL 的 `wreq` 模拟真实浏览器 TLS 握手、HTTP/2 参数与请求头顺序重试。
* **远程 ZIP 预览与局部提取**：通过 HTTP Range 读取远端 ZIP 尾部目录，无需下载完整压缩包即可预览目录并只拉取解压所需单个文件，内置重叠条目等恶意 ZIP 防护。
* **ZIP 损坏定点修复**：归档完整性检查定位到损坏条目后，将文件恢复为分段状态，仅对损坏字节区间重新发起 `If-Range` 拉取修复。
* **站点与开源仓库专用解析**：内置 Google Drive、MediaFire、WeTransfer、Rapidgator、LuluStream、Gofile、Internet Archive 解析模块，以及 Hugging Face 模型/数据集与 GitHub Releases 树形抓取（自动继承官方 SHA-256 校验值）。

### 2. 深度定制的原生 GUI 与图形容错（`crates/app`）
* **非 Electron 原生桌面体验**：基于定制 `egui` / `eframe` / `winit` / `wgpu` 栈，直接调用 GPU（D3D12 / Vulkan / Metal / OpenGL）渲染。
* **经典控件与主题引擎**：自绘经典 Win32 风格控件与滚动条，支持浅色 / 深色 / 高对比度 / 跟随系统，内置 Classic、Metro、Luna、Aero、Aqua、Adwaita、Breeze、Emerald 等主题，通过 OKLab 色彩空间派生调色板并保证 WCAG AA 对比度；在 Windows 上通过 DirectWrite 提供 Classic（GDI 风格）与 Smooth 两种字形光栅化。
* **图形驱动自愈机制**：监控首帧超时（10 秒）、驱动内崩溃或 10 分钟内两次设备丢失，自动记录故障原因并回退至备用渲染后端（如 D3D12 ↔ OpenGL），保障软件在异常驱动环境下仍能打开。

### 3. 安全边界与工程化体系
* **严格内存安全**：全局开启 `unsafe_code = "deny"`，所有平台 FFI 严格隔离在 `win32.rs`、`unix.rs`、`android.rs` 中；代理密码、站点登录、Debrid Token 等敏感凭据写入系统钥匙串（Windows Credential Manager / Linux Secret Service / macOS Keychain）。
* **持续模糊测试与故障注入**：内置 **10 个 libFuzzer 目标**（压缩包、aria2 RPC、Click'n'Load、文件名清洗、HLS、签名、Torrent、网页解析、yt-dlp JSON、ZIP 目录），接入 ClusterFuzzLite；集成测试使用 `mdm-labserver` 注入真实网络故障。
* **零隐私泄露的崩溃上报闭环**：客户端不内嵌任何 GitHub Token；结构化崩溃报告发送至 Cloudflare Worker（`services/crash-relay`），经严格 Schema 校验并比对各版本函数符号索引后自动归并/重开 GitHub Issue。
* **87 语言国际化**：通过 `brotli` 分语种压缩内嵌，按需解压；CI 守护人工校对翻译不被机翻覆盖，并支持阿拉伯语/波斯语/希伯来语等完整 RTL 镜像布局。

---

## 四、多形态产品与 UI 交互现状

MDM 并非只有浏览器插件，目前已完整实现 **6 种产品形态**与 **4 套 UI 交互界面**：

1. **原生桌面端 GUI（主力形态）**：
   * 主窗口（菜单栏、工具栏、左侧分类树、右侧下载列表、搜索过滤、拖拽浮窗、托盘图标与任务栏/Dock 进度）。
   * 完整弹窗体系：新建下载、下载进度（含分段实时状态与限速/完成后关机）、批量下载、Link Grabber、视频画质与字幕选择、图集下载、Torrent 文件勾选、远程 ZIP 预览、RSS 订阅下载、计划任务与队列调度、多标签页设置中心、校验和验证、失效链接刷新。
2. **原生 Android 移动端触控 UI**：
   * 独立竖屏触控布局（`phone*.rs`），支持后台常驻下载、通知栏进度与跨应用分享接管。
   * 内置带广告与追踪拦截（`adblock-rust` + EasyList/EasyPrivacy）的手机浏览器，支持直接嗅探网页视频。
3. **浏览器扩展 UI（Chrome / Edge / Brave / Opera / Vivaldi / Firefox / Safari）**：
   * 网页视频悬浮“下载此视频”画质选择浮层。
   * 工具栏 Popup 面板：任务角标计数、搜索筛选最近下载、一键打开文件/目录、复制文件到剪贴板、探测当前页面所有媒体。
4. **局域网远程控制 Web UI（PWA）**：
   * 内置轻量前端（`crates/remote/web/`），手机扫码通过 SPAKE2 配对后即可在浏览器里管理电脑或 NAS 上的下载任务。
5. **纯终端命令行工具（`misterdownloadmanager-cli`）**：
   * 支持独立下载与控制运行中的桌面端，所有命令支持 `--json` 结构化输出。
6. **无界面服务端 & 协议接口**：
   * `--headless` / Docker 部署、aria2 JSON-RPC 服务端、AI MCP Server（`misterdownloadmanager-mcp`）、Click'n'Load 2 监听。

---

## 五、安装与使用指南

> **是否需要先部署服务？不需要。** 原生桌面软件与 Android 手机 App 均为纯单机独立软件，安装打开即可使用，无需服务器、无需登录账号。仅在希望将 NAS / 服务器用作 24 小时远程下载机时，才需要部署 Docker / `--headless` 服务端。

### 1. 原生桌面端
* **直接安装**：从 GitHub Releases 下载安装包：
  * Windows：`...-setup.exe`、便携版 `...-portable.zip`，或执行 `winget install AhmedNefzaoui.MisterDownloadManager`。
  * macOS（实验版）：下载对应 `arm64` / `x86_64` 的 `.dmg`，拖入 Applications 后首次右键 → 打开。
  * Linux：`.deb` / `.rpm` / `.AppImage` / `.tar.gz`。
* **从源码构建运行**（需 Rust >= 1.98、CMake、C/C++ 编译器、`libclang`，Windows 另需 NASM）：
  ```bash
  cargo run -p mdm-app --release
  # macOS 打包 .dmg
  ./tools/installer/build-macos.sh
  ```

### 2. Android 手机端（当前需源码构建）
目前尚未发布成品 APK / 上架 Google Play，需从源码编译安装：
```bash
# 检查并补齐 Android 构建环境（JDK 21 / NDK 28 / Gradle 8.14.3 / cargo-ndk）
node tools/android/preflight.mjs --fix

# 编译完整版 Debug APK
node tools/android/build-android.mjs assembleFullDebug

# 通过 adb 安装到手机
adb install -r android/app/build/outputs/apk/full/debug/app-full-debug.apk
```
> iOS 目前无原生 App；如需用 iPhone 遥控电脑端 MDM，直接在桌面端开启 Remote Control 并扫码使用 PWA 网页即可。

### 3. 命令行（CLI）常用示例
```bash
# 多线程下载 + SHA-256 校验
misterdownloadmanager-cli get https://example.com/big.iso -o ~/Downloads -c 16 --checksum sha256:...

# 断点续传
misterdownloadmanager-cli resume big.iso.mdm.json

# 下载在线视频（选画质 + 内嵌字幕）
misterdownloadmanager-cli video-get "https://www.youtube.com/watch?v=..." -q 1080 --embed-subs

# 下载磁力链中的指定文件
misterdownloadmanager-cli torrent-get "magnet:?xt=urn:btih:..." --files 0,2

# 控制正在运行的桌面端（需先 api on）
misterdownloadmanager-cli api on
misterdownloadmanager-cli status --json
misterdownloadmanager-cli add https://example.com/file.zip -o ~/Downloads -s
```

### 4. Docker / NAS 无界面部署
```bash
mkdir -p /srv/mdm-config /srv/downloads
docker run -d --name mdm --restart unless-stopped \
  -p 8463:8463 \
  -v /srv/mdm-config:/config \
  -v /srv/downloads:/downloads \
  -e MDM_REMOTE_URL=https://你的服务器IP:8463/ \
  --user "$(id -u):$(id -g)" \
  ghcr.io/anefzaoui/misterdownloadmanager:latest
```
通过 `docker logs mdm` 或 `docker exec mdm misterdownloadmanager-cli pair` 获取配对码与二维码。

### 5. 接入 AI 助手（MCP）与 aria2 生态
* **MCP Server**：在桌面端运行后执行 `misterdownloadmanager-cli api on`，然后将 `misterdownloadmanager-mcp` 配置进 Claude Desktop / Claude Code / Cursor / VS Code，即可通过自然语言查询、添加、暂停、恢复或清理下载任务。
* **aria2 RPC**：开启后可通过 `/jsonrpc`（HTTP / WebSocket + Token）对接 AriaNg 或现有 aria2 脚本工具。

---

## 六、能力边界与常见问题总结

### 1. 哪些链接能下，哪些不能下？

| 分类 | 具体范围 |
| :--- | :--- |
| **直接贴链接即可下** | 公开 HTTP(S)/FTP(S) 直链、HLS/DASH 流；`yt-dlp` 支持的 1000+ 视频站（YouTube、B站、Vimeo、X、TikTok 等）；`gallery-dl` 支持的图集站；BitTorrent 种子与磁力链；Google Drive / MediaFire / WeTransfer / Rapidgator / LuluStream / Gofile / Internet Archive；Hugging Face 与 GitHub Releases；已绑定账号的 Debrid 支持网盘 |
| **需配合浏览器扩展** | 需登录鉴权的私有资源（由扩展带 Cookie/Referer 接管）；带倒计时/点击中转页的下载；触发强人机交互验证（如 Cloudflare 勾选框）的站点（在浏览器通过校验后再由扩展接管） |
| **明确不能下载** | 带 **DRM 版权加密**的流媒体（Netflix、Disney+、爱优腾付费加密流等）；无公开直链的**国内封闭网盘分享页**（百度网盘、夸克、阿里云盘、115 等）；私有协议（`thunder://`、`ed2k://`） |

### 2. 与迅雷的异同对比

| 维度 | Mister Download Manager (MDM) | 迅雷 |
| :--- | :--- | :--- |
| **定位与商业模式** | 开源免费、零广告、不限速，偏向“IDM + qBittorrent + yt-dlp 三合一” | 商业闭源客户端，广告较多，依赖超级会员提速 |
| **加速机制** | **纯本地客户端直连**（多线程动态分段 + 慢连接接管），无官方云端缓存 | **P2SP + 中心化云端加速服务器** |
| **优势场景** | 网页直链、GitHub / Hugging Face 大文件、1000+ 站点在线视频、热门 BT、跨平台/NAS/极客自动化 | 国内冷门/死种磁力资源“云缓存复活”、电驴资源、自带云盘生态 |

### 3. 能否加速下载？有哪些上限？
* **为什么能加速**：将浏览器默认的单 TCP 连接扩展为默认 8 条（最高 128 条）独立连接并发拉取，突破服务端单连接限速与高延迟链路瓶颈；配合动态抢活切分、卡顿重连、多镜像拉取与稀疏文件免合并落盘，普遍比浏览器下载快数倍。
* **无法突破的上限**：无法突破本地物理宽带上限；无法突破服务端针对“单 IP 总带宽”的强限速或不支持 HTTP Range 断点续传的限制；无法凭空加速全网无做种者的冷门 BT。

### 4. 能否用于 `git clone` 加速？
* **不能直接加速 `git clone` 本身**：Git 协议由服务端实时动态打包流式推送 packfile，不支持静态文件分片，且 MDM 不是网络代理/线路加速器。
* **实用替代方案**：
  * **下 Hugging Face 大模型 / 数据集**：强烈推荐直接用 MDM 的 Link Grabber 替代 `git clone` + `git-lfs`，支持目录树勾选、多线程满速与断点续传，并自动验证官方 SHA-256。
  * **仅需 GitHub 代码快照**：直接用 MDM 下载 `https://github.com/<owner>/<repo>/archive/refs/heads/main.zip`。
  * **下 GitHub Releases 产物**：直接贴 Release 页面地址批量多线程下载并校验 SHA-256。
  * **确需加速 `git clone`**：使用 `git clone --depth 1`、`--filter=blob:none` 或为 Git 配置代理。

---

## 七、潜在痛点与维护风险评估

1. **巨型单文件复杂度高**：核心模块存在明显大文件膨胀，如 `crates/app/src/app.rs`（约 2.64 万行）、`win32.rs`（1.25 万行）、`winui.rs`（1.21 万行）、`dialogs.rs`（1.02 万行）、`crates/engine/src/download.rs`（9,264 行）、`options.rs`（8,970 行），长期演进与多人协作时存在较高阅读与合并成本。
2. **上游 Fork Patch 维护负担重**：`Cargo.toml` 中对 `egui`（10 个 crate）、`wgpu`（8 个 crate）、`winit`、`librqbit`（11 个 crate）、`windows-link` 均打了大量自定义 Git Commit Patch，虽然逐条标注了来源与修复 Issue，但升级上游版本时的 rebase 成本较高。
3. **源码构建依赖偏重**：`wreq` 源码编译 BoringSSL 需要 CMake、C/C++ 工具链、libclang（Windows 还需 NASM）；Android 构建涉及 NDK 交叉编译 7-Zip 与 ffmpeg；Release 默认开启 `lto = "fat"` 与 `codegen-units = 1`，全量编译耗时较长。
4. **边缘平台尚未完全成熟**：macOS 尚未完成真机全面验证（实验性）；Linux 屏幕阅读器（Orca）与 Flatpak 浏览器互通待完善；Android 尚在预览构建阶段。
