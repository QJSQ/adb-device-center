# Device Center

本地 Android 与 iOS 设备工作台。服务只监听
`127.0.0.1:17321`，Android 通过 `adb`/`emulator` 工作，iOS
Simulator 通过 Xcode `simctl` 工作，iOS 真机通过 `devicectl` 发现。各工具链独立检测，缺少其中一套
不会影响另一套功能。

## 启动

```bash
cd /path/to/adb-device-center
dart run bin/server.dart
```

打开 `http://127.0.0.1:17321`（可通过环境变量 `DEVICE_CENTER_PORT` 指定其他回环端口，服务始终仅监听 `127.0.0.1`）。

也可以在 Finder 中双击 `start.command` 启动。

## 开发与检查

```bash
python3 scripts/check.py
# 已安装 Playwright 和 Chromium 时，包含浏览器回归：
python3 scripts/check.py --browser
# 可追加已生成的 APK/AAB 测试文件目录：
python3 scripts/check.py --browser --fixtures /path/to/fixtures
```

检查脚本运行 Dart 分析、独立 Dart 测试（包含本地安全与接口集成测试 `test/server_security_test.dart`）、前端 JavaScript 语法检查和 Node 测试（包含 `test/frontend_fixes_test.cjs`）；默认明确跳过浏览器与 SDK fixture 集成测试。测试使用模拟设备。
可用 `DEVICE_CENTER_DART` 指定 Dart，`DEVICE_CENTER_PORT` 指定监听端口，`DEVICE_CENTER_PLAYWRIGHT` 指定 Playwright 模块路径，`DEVICE_CENTER_CHROMIUM` 指定已安装的 Chromium 可执行文件。浏览器测试拦截静态资源与 API，不连接真实设备。

服务入口是 `bin/server.dart`，HTTP 路由、设备、应用、日志、文件和录屏
按 `server_*.dart` 拆为同一 Dart library 的 part；独立的
`process_runner.dart`、`uploads.dart`、`ios_install.dart`、`local_presets.dart`
分别处理进程、上传、iOS ZIP 安装生命周期及本机配置。

前端 `core.js` 提供共享状态与请求管理，`device-tools.js`、`files.js`、
`logs.js`、`app-data.js` 提供功能，`app.js` 负责页面初始化和导航。
加载顺序由 `public/index.html` 固定。内存、偏好设置、文件目录、硬件查询、
剪贴板、设备时间、快捷设备操作、充电常亮、崩溃恢复、日志快照和 Deep Link
均绑定目标及请求版本，切换目标或再次读取时取消/丢弃旧响应，刷新设备也不会
强行切离当前工具页；已开始的文件推送仍使用原批次的目标设备。

普通命令超时会终止本次子进程，并返回退出码 124；这不表示已经执行的设备
操作被回滚。文件上传按实际字节限制为 1 GiB，空闲 30 秒或总时长超过
10 分钟会结束接收并清理临时文件。iOS ZIP 安装等待安装完成或失败后清理。

## 本机快捷输入

「设备操控 → 文本输入」中的「管理快捷输入」支持添加、编辑、删除分组及
字段。敏感字段默认隐藏，选中后保持密码输入框，修改内容也不会自动取消
敏感标记；发送结果不回显敏感文本。保存失败时保留编辑内容，取消时丢弃修改。

配置保存在 `.device-center/local/quick-text.json`，新安装默认没有预设。
此目录不通过静态资源提供，并已加入 `.gitignore`；macOS/Linux 上目录权限
为 700、配置文件为 600。文件是本机明文配置，复制项目时不要包含该目录。
本次升级已将原前端预设迁移至这个本机文件，前端源码不再包含预设值。

分享项目请使用以下打包命令，它仅收集源码、测试和文档，排除本机配置、
设备数据及工具二进制；接收者按下文安装所需工具：

```bash
python3 scripts/package.py /tmp/device-center-source.zip
```

打包命令不会覆盖已存在的 ZIP。

## 在新电脑上运行

`start.command` 需要保留 Unix 可执行权限。通过 Git、AirDrop、
`tar.gz` 或 macOS 创建的 ZIP 传输时通常会保留该权限；通过微信、
部分网盘、Windows/ExFAT 文件系统或某些解压工具传输时，权限可能丢失。

如果 Finder 提示“无法执行，因为你没有正确的访问权限”，请在终端进入
项目目录后执行：

```bash
chmod +x start.command
```

新电脑需要安装 Dart。Android 功能还需要 Android Platform Tools；iOS
Simulator 功能需要完整 Xcode。可使用以下命令检查：

```bash
dart --version
adb version
xcrun simctl list devices --json
xcrun devicectl list devices
```

如果项目通过 Git 分发，可在提交前记录脚本的可执行权限，避免其他电脑
检出后再次丢失：

```bash
git update-index --chmod=+x start.command
```

## 已实现

- Android、运行中的 iOS Simulator 与已配对 iOS 真机的统一设备发现、平台标识和能力控制
- Android 真机与模拟器 scrcpy 独立窗口投屏和控制，支持画质预设、多设备会话与运行日志
- ADB 可用性与已连接设备检测
- Android 11+ 无线配对、连接、指定地址断开、mDNS 发现及 USB/无线目标切换
- 真机/模拟器识别
- 系统架构、CPU、内存、屏幕、电池命令
- 命令文本、参数说明、兼容回退和原始输出
- AVD 枚举、冷启动和关闭接口
- 模拟器截图历史与 PNG 下载
- Android 真机与模拟器公共 Download 目录的文件推送与下载，支持多选文件和整页拖拽
- APK 安装（可覆盖已安装应用）
- APK / AAB 拖拽解析、版本与签名对比、显式覆盖和降级确认
- 一键问题现场 ZIP：截图、近期设备日志、设备属性、目标应用版本与内存、采集结果清单
- 用户 APK 列表、启动、停止、清除数据与卸载
- 最近 200 行起始的实时 Logcat、级别与关键词筛选
- Deep Link 启动与本地最近链接记录
- iOS Simulator 枚举、启动和关闭
- Simulator App 列表、安装、启动、停止与卸载
- iOS Unified Logging 实时日志
- iOS Simulator Deep Link、截图、录屏与剪贴板
- iOS 应用沙盒 `Documents`、`Library/Caches`、`tmp` 文件传输

iOS Simulator 安装支持 Mac 本地 `.app` 目录，或上传包含单个 `.app` 的
ZIP。普通 iPhone `.ipa` 不能安装到 Simulator。

所有执行命令由服务端白名单生成，前端无法提交任意 Shell 命令；需要经由
`adb shell` 传递的动态参数统一使用 POSIX 单引号转义。全部写操作 `/api/*`
接口强制校验回环 `Host`、`Origin`、`Sec-Fetch-Site`，JSON `POST` 接口要求
`Content-Type: application/json`；静态资源严格限制在 `public/` 目录内并拦截
目录穿越和符号链接逃逸。

## 顶部操作栏

顶部持续显示当前位置、当前设备和目标应用；应用选择器已从内容区移至顶部，旁边可刷新应用列表。切换顶部设备时保留当前功能页，清空旧应用并读取新设备的应用列表，旧请求不会覆盖新目标。设备未连接时显示「连接设备」入口；窄窗口自动使用两行布局。

## 侧栏导航

页面统一使用深蓝灰底色、青绿色强调色，卡片、输入框和日志通过不同深浅分层。左侧使用深色两级菜单：应用调试、应用数据、设备操控、系统与文件各自展开对应工具，同一时间展开一组。二级菜单纵向排列，选中工具及所属一级菜单同步高亮；再次点击一级菜单可折叠，保留当前工作页面。USB / 无线连接、硬件检测和模拟器管理保留直接入口。

## 权限与重置

统一入口：「应用数据 → 权限与重置」。原 APK 管理中的测试环境重置和清除数据按钮，以及系统设置中的应用权限入口，均合并到此页。

- **快捷设置**：页面顶部可一键打开当前应用的通知设置、应用详情，以及当前设备的 Google 广告 ID（GAID）设置；广告 ID 无需选择应用。点击「更多系统设置」可进入原有完整入口列表（定位、电池优化、开发者选项等）。
- **应用权限**：读取当前 Android 用户、目标应用的运行时权限和授权状态，支持单项授权、撤销、重置申请；通知、照片与视频等权限按设备实际返回展示。
- **重置权限申请**：对可调整的权限逐项撤销授权，并清除 `user-set` / `user-fixed` 标记，保留登录状态及本地数据。权限撤销可能终止应用进程，是否再次弹窗取决于 Android 版本、权限规则和应用逻辑。
- **在设备上管理权限**：保留原有系统权限页面入口，适用于特殊权限、部分照片访问及厂商限制；操作后可刷新网页状态。
- **清除数据并重启**：独立显示并再次确认，会永久删除本地数据。执行详情默认折叠，失败时展开。

系统或策略固定权限、旧版应用权限保持只读；未识别或未返回的权限不开放修改。写入前重新读取权限并核对 Android 用户，命令显式绑定用户；写入后再次读取验证。批量操作逐项报告结果，不调用全设备 `reset-permissions`，权限操作与数据重置互斥。切换目标后不会把旧请求的结果显示在新应用下。应用列表读取失败时会清除旧目标，避免误操作。

权限功能目前仅支持 Android。验证使用模拟设备，不修改真实手机状态：

```bash
dart analyze bin/app_permissions.dart bin/server.dart test/app_permissions_test.dart
dart run test/app_permissions_test.dart
dart run test/test_workflow_test.dart
# 需要可用的 Playwright 与 Chromium；也可用 DEVICE_CENTER_PLAYWRIGHT 指定模块路径
node --test test/app_permissions_ui_test.cjs
```

## 测试环境重置与复现记录

在「应用数据 → 权限与重置」顶部选择目标应用，点击「清除数据并重启」，确认设备、包名和数据删除提示后依次停止应用、清除数据、重新启动。仅支持 Android 已安装的用户应用。失败会停止后续步骤并报告已执行结果；不会自动卸载，已删除的本地数据无法恢复，不清除云端数据，也不承诺重置所有系统权限。

在「导出问题现场」点击「开始复现」，操作手机后点击「结束并导出 ZIP」。实时日志独立于网页 Logcat 订阅，绑定开始时的连接与应用，支持应用进程重启，起始边界精度 1 秒。最多记录 15 分钟 / 20 MiB；设备断开或达到上限时保留已收到的日志并标记原因。导出包含该段日志及导出时的截图、应用版本和内存；重试导出时重新采集截图/状态，日志时间段保持不变。单项失败在清单中标注。

刷新页面不丢失复现记录；设备断开后可通过「已有复现记录」选择原记录并导出。导出后保留日志，可重试；开始新一轮前需丢弃旧记录。最多保留 4 台设备的记录，正常退出服务时清理。普通「采集并下载 ZIP」仍提供最近 2000 条日志的即时快照。

验证：`dart run test/test_workflow_test.dart`（模拟 ADB，不清除真实应用数据）。

## USB / 无线连接

左侧「USB / 无线连接」支持 Android 11+ 官方无线调试。手机与电脑连接同一局域网，在手机「开发者选项 → 无线调试 → 使用配对码配对设备」中取得配对地址与 6 位码；配对后使用无线调试主页显示的连接地址连接。两种端口不同，重新开启无线调试后端口可能变化。配对码不保存，成功连接的地址保存在本机浏览器中，可一键重连；也可扫描 mDNS 自动发现地址。当前地址输入支持 IPv4 和主机名。

USB 仍可直接使用：插入数据线并授权调试，刷新连接后选择「使用 USB」。同一设备在可读取硬件序列号时会合并展示 USB/无线选项；无法确认身份时保留独立条目。每次操作使用当前选中的连接，切换会停止旧日志订阅，已运行的传输和投屏保持原连接；需要时停止旧窗口并在新连接启动。断开按钮只断开指定无线地址，不改变 USB 调试或关闭 ADB 服务。当前会话中手动选定或断开后不会自动切换到其他设备；新打开页面时若上次保存的地址已离线，会自动回退选中当前在线设备。

测试：`dart run test/wireless_adb_test.dart`、`node --check public/wireless.js`。

## 安装包与问题现场

在「应用调试 → APK 管理」选择 APK/AAB，或直接拖一个安装包到页面，先解析包名、版本号与签名，再确认安装。也可填写本地路径。手机已装版本变化后必须重新解析，降级需要显式勾选且仍可能被 Android 拒绝；签名不一致通常无法覆盖，不会自动卸载或清除应用数据。预览绑定目标设备，最长保留 30 分钟，最多 5 份，可手动清除。单文件上限 1 GiB。

「应用调试 → 两份 APK 对比」无需连接设备。分别选择 A/B 两份 APK，或一次拖入两个 APK，可比较包名、版本、文件大小、最低/目标 SDK、原生库架构、签名证书，以及 B 相对 A 新增/移除的权限名称。差异项高亮显示，不同包名不作升级/降级判断。对比完成后服务端自动清理上传的文件，不保留安装令牌。

APK 解析需要 Android SDK Build-Tools（aapt2、apksigner）。AAB 使用 Google bundletool 生成调试签名的通用 APK，需要 Java 和 `~/.android/debug.keystore`；可通过构建 Android 调试应用生成该签名。工具优先检测 `bundletool` 命令，也支持 `BUNDLETOOL_JAR` 环境变量，或项目 `.device-center/tools/bundletool.jar`。当前本机使用 Google 官方 1.18.3 JAR，下载地址：<https://github.com/google/bundletool/releases/download/1.18.3/bundletool-all-1.18.3.jar>，复用 Android Studio 自带 Java。

AAB 转换适合本地测试：通用 APK 只包含允许融合的功能模块，不等同于 Play 动态交付，不支持完整验证 Play Asset Delivery。它使用本机调试签名，通常不能覆盖正式签名或 Google Play 签名的应用。此版本不提供上传发布密钥的功能。

在「应用调试 → 导出问题现场」填写可选复现说明并导出 ZIP。顶部选择目标应用时包含应用版本与内存；未选择时只导出设备现场。ZIP 中的 `manifest.json` 记录设备、应用、时间、每项成功或失败状态，单项失败仍会输出其他结果。截图与日志并非原子快照，日志覆盖设备 main/system/crash 缓冲区最近 2000 条记录。当前这两项功能支持 Android，尚未验证 Windows。

新增功能测试：

```bash
dart analyze bin/server.dart bin/android_artifacts.dart bin/incident_report.dart test/android_features_test.dart test/android_artifacts_integration_test.dart
dart run test/android_features_test.dart
# 有 Android SDK / 调试签名 / bundletool 时生成隔离测试 APK/AAB：
dart run test/android_features_test.dart --fixtures
# 将上一条打印的 FIXTURES 目录传入（模拟 ADB，不操作真实手机）：
dart run test/android_artifacts_integration_test.dart /path/to/fixtures
node --check public/android-tools.js
node --test test/apk_comparison_test.cjs
```

## 屏幕投屏

Mac 需安装 scrcpy 2.0 或更新版本：`brew install scrcpy`。已安装旧版本时使用 `brew upgrade scrcpy`。服务自动检测 PATH、`/opt/homebrew/bin`、`/usr/local/bin`，并复用当前 ADB 工具。

未安装时，投屏页面提供「安装 scrcpy」按钮，通过本机 Homebrew 安装并显示日志。安装完成后自动检测，失败可重试。未安装 Homebrew 时会显示官网入口和操作提示。安装在后台进行，刷新网页不会重复启动；正常退出本地服务会短暂等待安装收尾（最多 5 秒），并清理活跃的投屏、录屏及复现记录。

选择在线 Android 设备，进入「设备操控 → 屏幕投屏」，点击「启动投屏」。画面显示在独立窗口中。支持流畅、均衡、清晰和自定义画质，默认均衡、允许控制、不传输声音、不修改手机屏幕状态。声音转发要求 Android 11+；仅观看模式不能开启保持唤醒或关闭实体屏幕。

每台设备最多一个本项目管理的窗口。切换设备、刷新或关闭网页不会结束投屏；关闭投屏窗口、点击停止或正常退出本地服务会结束相应会话。断线或编码失败后可展开运行日志排查，重连后手动启动。服务异常崩溃或被强制结束时可能需手动关闭遗留窗口。

中文输入建议使用 scrcpy 的剪贴板粘贴，部分安全输入框不支持；能投屏却不能操作时，请检查厂商的「USB 调试（安全设置）」。iOS 不支持 scrcpy，不显示该入口。无线连接需先通过 ADB 配对并连接。

### 验证

```bash
dart analyze bin/server.dart bin/scrcpy.dart test/scrcpy_test.dart
dart run test/scrcpy_test.dart
dart run test/scrcpy_installer_test.dart
node --check public/app.js
node --check public/scrcpy.js
node --test test/file_push_test.cjs
```

投屏自动化测试使用临时模拟进程，覆盖启动、重复启动、关闭、多设备隔离、取消启动、失败日志、参数校验和服务清理；不操作真实手机。

选择左侧 Android 设备后，进入「系统与文件 → 文件推送与下载」，选择一个或多个文件，再点击「推送到设备」；也可以将文件拖到页面任意位置直接推送。默认保存至公共下载目录 `/sdcard/Download`，同名文件会覆盖，单文件最大 1 GiB。传输面板可修改目标目录，逐个显示推送结果；传输过程中切换设备不会改变当前批次的目标。不支持直接拖入文件夹，可先压缩后推送。

文件传输允许访问 Android 真机与模拟器共享外部存储的 `/sdcard` 与
`/storage/emulated/0`，但不允许读取或写入 `/data`、`/system` 等系统路径。

iOS Simulator 文件传输必须先选择目标应用，并且只允许访问该应用沙盒中的
`Documents`、`Library/Caches` 和 `tmp`。iOS 真机第一阶段支持设备发现、连接状态和基本信息展示；其他操作保持关闭，避免误用 Simulator 或 Android 命令。
