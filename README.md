# APBUHud 1.1.1

《ALL PASSENGERS BUCKLE UP Demo》的本地只读航班提示 HUD。本版在八语言界面、系统语言自动识别和右上角 Globe 快速切换的基础上，加入失焦自动隐藏；重启游戏后仍会记住你的语言和面板选择。

> **重要说明：APBUHud 是一个独立的外部透明 HUD 窗口，不是游戏内置界面，也不是游戏窗口的一部分。** 它由独立的 .NET 程序 `APBUHud.exe` 绘制，并置顶覆盖在游戏画面上；只在游戏处于前台时显示。F5 存档界面是另一个游戏内 C++ 模组，两者实现方式不同。

测试过的游戏构建：`v1.0.0-27472029`（Steam Demo）。

## 发行档

同一份 1.1.1 模组提供两种压缩包，内容对应相同版本与测试结果：

- **Full（完整版）**：`APBUHud-1.1.1-Full.zip`。解压后是 `TrashJet` 文件夹和 `README_Install.txt`，内含已测试的 UE4SS v4.0.0 Experimental、整合版 `mods.txt` 与 APBUHud；适合从零安装或没有其它模组的玩家，解压到游戏根目录。这是此前的整合发布包。
- **Mod Only（仅模组）**：`APBUHud-1.1.1-ModOnly.zip`。解压后只有 `APBUHud` 文件夹，供已经装好 UE4SS v4.0.0 Experimental 的玩家使用；把 `APBUHud` 放进现有 `TrashJet\Binaries\Win64\ue4ss\Mods`，再在现有 `mods.txt` 末尾加 `APBUHud : 1`。不要用 Full 覆盖已有的 `mods.txt`。

## 1.1.1 修复

- **只在游戏前台显示**：HUD 通过系统前台窗口及其进程 ID 判断当前是否在游戏内。切到桌面、浏览器或其它应用时，HUD 在约 0.15 秒内隐藏，不会再盖在其它窗口上；切回游戏后自动恢复。打开 `F7` 设置窗口时仍会保留 HUD，方便边调边看。

## 1.1.0 新增

- **八种界面语言**：简体中文、繁體中文、English、日本語、한국어、Русский、Español、Deutsch。游戏内目标原文、乘客姓名、物品名和游戏自身按键提示仍由游戏提供，不随 HUD 语言变化。
- **自动跟随系统语言**：首次运行且尚未保存语言时，根据 Windows 系统显示语言选择界面语言；简体中文系统选简体，繁体中文系统选繁體，日本語／한국어／Русский／Español／Deutsch 系统选对应语言；无法识别的语言回落为 English。
- **Globe 切换器**：右上角航班关键数值面板左侧有 Globe 按钮，悬停可点，点击展开语言菜单。菜单第一项是“自动（跟随系统）”，下面列出自带语言名称的八个选项；当前选项有金色标记。
- **设置窗口联动**：`F7` 的界面语言下拉框与 Globe 菜单双向同步。通过 Globe 切换会立即重绘当前 HUD，写入 `config.ini` 的 `language=`，并同步设置窗口。
- **模块化六个面板**：航班目标与进度、航班关键数值、危险与告警、乘客需求、队伍状态，以及登机阶段总览。每个模块可在 `F7` 设置窗口单独开关；无内容或未触发的告警不占用画面。
- **可读性调整**：小语种长标签会自动缩放，超长内容使用省略号；俄语、德语等长词不会越出面板或压住数值。

## 运行要求

- Windows 10 / 11 x64。
- .NET Framework 4.8（Windows 10 1903+ / Windows 11 自带）。
- 整包安装：UE4SS v4.0.0 Experimental 已包含在包内，无需另装。
- 单独使用 `APBUHud` 模组目录：需要游戏内已安装 UE4SS v4.0.0 Experimental，并具有 `ue4ss\Mods` 布局。
- 本模组是独立的外部 HUD 窗口，不是游戏内绘制界面；它不依赖也不修改 `TrashJetSaveMod`。

## 使用

- 从 Steam 正常启动游戏，由游戏加载的 Lua 自动拉起独立的 HUD 窗口。不要手动双击 `APBUHud.exe`。
- `F7`：打开 / 关闭 HUD 设置窗口，开关六个面板模块、选择界面语言。
- `F8`：临时隐藏 / 恢复整个 HUD。
- 切换到桌面、浏览器或其它应用时 HUD 自动隐藏；切回游戏自动恢复。此行为只改变本机窗口显示，不写入游戏状态。
- 右上角 Globe 按钮：直接展开语言菜单。若想跟随系统，选择菜单首项“自动（跟随系统）”。
- 语言、各面板开关和隐藏状态保存在模组目录的 `config.ini`；首次生成后可在游戏运行时保留。
- 若游戏尚无可读取状态，HUD 会在短暂宽限后退出，下一次 Lua 采集成功时会自动重新拉起。

## 面板

| 位置 | 模块 | 内容 |
|---|---|---|
| 左上 | 航班目标与进度 | 当前阶段、游戏内目标、资金、配额进度条、剩余航班、入座人数、登机口状态 |
| 右上 | 航班关键数值 | 速度、高度、燃油、机身、航向、过载；起落架、襟翼、安全带、自动驾驶、机门、引擎等短标签；失速、低油、结冰、偏航、火情、机舱故障等告警 |
| 顶部中央 | 危险与告警 | 只在存在告警时显示；如失速、低油、失压、机翼结冰、火情、呕吐物等，包含同类的数量 |
| 左下 | 乘客需求 / 登机 | 巡航时列出有需求或需要关注的乘客（姓名、需求、座位、满意度、是否携带武器）；登机阶段显示已入座、登机口、护照查验、门口乘客等总览 |
| 右下 | 队伍状态 | 玩家名、主机/成员标签、是否在岗或手持物品、服务 / 修复 / 跌倒统计 |

告警把同类故障合并为“火情 / 呕吐物 ×N”等短标签，不显示故障位置。界面中的英文或中文游戏原始目标会按原文显示，不会被机器翻译。

## 语言与界面细节

- 支持八种语言的全部 HUD 静态文案、面板标题、状态标签、告警名称、语言菜单和设置窗口选项；当前版本共 123 个文案键 × 8 语言。
- 界面语言只影响本机 HUD 的显示，不会改变游戏语音、字幕或游戏自身语言设置，也不会影响其他玩家。
- Globe 按钮位于右上角面板外侧；它和展开的语言菜单可点击，其余透明区域仍会将鼠标交给游戏。
- 字体按语言自动选择可用的系统中文字体/东亚字体或常见西文字体；系统字体缺失时回退到通用无衬线字体。

## 只读与联机边界

- Lua 采集器只读取游戏状态并写本地 `state.json` / `hud.log`；HUD 只读 `state.json` 并写本地配置和日志。没有交互调用、属性写入、RPC、生成、传送或网络接口。
- 不读取角色、乘客、故障、物品或标记的坐标、相机或屏幕投影，不做世界空间标记或边缘追踪。
- 单人 / 联机共用同一条只读采集路径。顶栏按 `PlayerArray` 人数显示：`>1` 为“联机 · 只读”，`1` 为“单机 · 只读”。因此公开房只有一名玩家时会显示单机标签；这只是一条人数文案，不改变采集逻辑。
- 本地 HUD 只影响安装者的显示。即使只读，联机中仍可能带来信息优势；使用前应自行确认联机伙伴和游戏规则允许。
- 在联机中使用前，请确认服务器/房主及伙伴接受只读辅助界面；不要在竞技或禁止第三方界面的场合使用。

## 已验证项目

- 1.1.1 编译：.NET Framework 4.8 `csc.exe` 生成独立 WinExe `APBUHud.exe`（95,744 字节）；前台进程判断只用 `GetForegroundWindow` / `GetWindowThreadProcessId` 与游戏进程名，不向游戏发送输入。
- 1.1.1 多语言回归：8 种语言 × 123 个文案键全部存在且非空；`SettingsForm` 对每种语言生成 9 个语言下拉选项（自动 + 8 种语言）；八种语言均成功完成密集状态渲染，0 个绘制异常。
- 1.1.1 持久化回归：`SetLanguage("ja")` 后 `config.ini` 写入 `language=ja`；`SetLanguage("auto")` 会恢复自动配置并解析到系统语言；未知语言代码回落为 `auto`。
- 密集状态渲染测试覆盖 3 名有需求的乘客、2 名队伍成员、12 类飞行/危险警告；多语言截图人工检查，修正了德语速度标签重叠与俄语文本省略后重新通过。
- 1.1.1 前台行为验证：用独立测试夹具启动了同名的游戏进程窗口、真实 `APBUHud.exe` 与新鲜状态快照。HUD 在测试窗口处于后台时启动，日志未显示 HUD；将测试窗口切到前台后记录 `game foreground: show HUD`，最小化后记录 `game in background: hide HUD`，再次切回后重新显示且进程保持存活。最终实机“切出隐藏、切回显示”仍欢迎作者重启游戏后目视确认；不把 1.1.0 的实机记录当作 1.1.1 的实机验证。
- 1.1.0 实机启动（Steam）：`hud.log` 记录 `APBUHud 1.1.0 loaded (i18n; ...)` 与 `overlay launch requested: true`；`overlay.log` 记录 `overlay started 3840x2160 scale=2 language=auto resolved=zh-Hans`；`state.json` 的来源为 `APBUHud 1.1.0 read-only`，连续刷新后正常进入游戏状态，无启动错误、采集异常或 HUD Tick 异常；用户已看到并操作测试新版 HUD 与语言切换。
- 1.0.0 实机基线：读取到真实乘客需求、飞行告警和巡航数值；作者已验证双人联机只读显示及真实呕吐物事件。
- 整合包干净解压审计：UE4SS 运行文件与原始备份逐字节一致，包内仅启用 `APBUHud`，不含 `TrashJetSaveMod`、个人存档、崩溃转储或运行日志。
- 除实机已观察到的告警外，其余故障类别的样式使用真实状态快照做过离线渲染，不宣称每一种都做过逐项实机触发验证。

## 安装

### 整包解压（未装过 UE4SS）

1. 退出游戏。
2. 在 Steam 中右键《ALL PASSENGERS BUCKLE UP Demo》→ 管理 → 浏览本地文件，进入游戏根目录。
3. 把压缩包里的 `TrashJet` 文件夹解压到游戏根目录，提示合并文件夹和覆盖文件时选择“是”。
4. 从 Steam 启动游戏，进入大厅或航班后四角/顶部应出现透明 HUD。看到后按一次 `F7` 或点右上角 Globe 可检查语言。

不需要运行安装程序；升级已有安装时，请先退出游戏。

### 已安装其它模组（例如 TrashJetSaveMod）

**不要用整包覆盖已有的 `ue4ss` 和 `mods.txt`**，否则可能关闭或替换其它模组。只做两步：

1. 把压缩包里的 `TrashJet\Binaries\Win64\ue4ss\Mods\APBUHud` 整个文件夹复制到你的游戏目录对应 `Mods` 下（先删除旧的 APBUHud 文件夹或覆盖其中的旧文件，保留 `config.ini` 即可保留语言设置）。
2. 在你的 `Mods\mods.txt` 末尾添加 `APBUHud : 1`，保留其它行不动；若已有这一行就不要重复。

整合包自带的 UE4SS 与 `TrashJetSaveMod` 当前使用的 UE4SS v4.0.0 Experimental 文件相同，不需要升级或替换它。

## 卸载

在游戏目录的 `TrashJet\Binaries\Win64\ue4ss\Mods\APBUHud` 中运行 `uninstall.ps1`，或在 PowerShell 中执行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "<游戏目录>\TrashJet\Binaries\Win64\ue4ss\Mods\APBUHud\uninstall.ps1"
```

卸载会删除本模组目录并移除 `mods.txt` 中的 `APBUHud` 行；如果 HUD 暂时无法结束，先退出游戏，或等待其检测到状态超过约 20 秒未更新后自行退出。它不会删除共享的 UE4SS 或其它模组；如果整包只给本机用、且没有其它模组，可以再手动删除 `Win64\dwmapi.dll` 和 `Win64\ue4ss`。

## 文件

| 文件 | 用途 |
|---|---|
| `APBUHud.exe` | 预编译 HUD 宿主，WinForms 透明置顶窗口 |
| `Program.cs` | HUD UI、设置窗口、Globe 切换器及 Win32 交互源码 |
| `Localization.cs` | 八语言文案表、自动语言检测、字体栈与格式辅助 |
| `AssemblyInfo.cs` | 程序集版本元数据 |
| `build.ps1` | 开发者重新编译 HUD 使用的构建脚本，游戏运行时不调用 |
| `scripts\main.lua` | UE4SS Lua 只读采集器 / `APBUHud.exe` 启动器 |
| `enabled.txt` | UE4SS 启用的空标记文件 |
| `LICENSE.txt` | APBUHud 的 MIT 许可证 |
| `uninstall.ps1` | 卸载入口 |
| `config.ini` | 运行后生成的面板、隐藏状态与语言配置 |
| `state.json`、`hud.log`、`overlay.log` | 本地运行数据 / 日志，不上传 |

整合包还会附带 `TrashJet\Binaries\Win64\dwmapi.dll`、`ue4ss\UE4SS.dll`、`ue4ss\UE4SS-settings.ini`、模板布局文件和 UE4SS 的 MIT `LICENSE`。它们不包含在本模组文件夹的运行文件表中。

## 许可证与第三方

- APBUHud 的代码与文档采用 MIT License，见 `LICENSE.txt`。
- UE4SS v4.0.0 Experimental 采用 MIT License，原始许可保存在 `ue4ss\LICENSE`。
- 本模组不包含、不修改、不重新分发 `TrashJetSaveMod` 的 DLL 或存档。
- 《ALL PASSENGERS BUCKLE UP》的名称和素材归其权利人所有；本包只分发自制代码和第三方 UE4SS 运行文件。

## 从源码构建 HUD

开发用 PowerShell 构建脚本只在需要重新编译时使用，游戏运行时不调用它：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1
```

脚本调用 Windows 自带的 .NET Framework 4.x `csc.exe`，加入 `Program.cs` 与 `Localization.cs`，输出到 `build\APBUHud.exe`。构建脚本使用 UTF-8 代码页编译以保留多语言字符串。

## 发布状态

- 本版面向个人使用与 Nexus Mods 上架准备；上传前请以发布页填写简介、截图、标签和许可信息，并按平台规则检查游戏版本兼容性。
- 游戏构建或 UE4SS 版本更新后应重新实测；截图和实机验证只对应本包标注的游戏构建。
