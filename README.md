# 子母钟管理系统（ClockSystem）

**本项目为控制塔钟子母钟所制作的管理系统，用于安装在塔钟服务器上。** 系统基于 WPF 构建，提供母钟时间基准显示与调整、钟表灯光定时控制、以及自定义整点 / 半点报时等核心功能，后续将继续完善子钟硬件交互模块。

---

## 目录

- [项目简介](#项目简介)
- [功能概览](#功能概览)
- [功能实现进度](#功能实现进度)
- [技术栈](#技术栈)
- [项目结构](#项目结构)
- [核心设计原则](#核心设计原则)
- [运行与部署](#运行与部署)
- [配置说明](#配置说明)
- [程序截图](#程序截图)
- [后续规划](#后续规划)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

---

## 项目简介

ClockSystem 是一款面向塔钟 / 子母钟系统的管理控制台应用。程序部署于塔钟服务器端，以 Windows 桌面程序的形式运行，负责：

- 维护母钟时间基准并向操作人员展示；
- 按预设时间段自动管理钟表灯光的开关；
- 在整点 / 半点按照配置播放音乐、钟声及自定义语音文件，实现自定义报时；
- 通过可视化配置界面管理报时策略、音频资源路径与灯光时段。

## 功能概览

### 母钟时间

- **基础时间显示**：实时展示时 / 分 / 秒、日期、星期；
- **时间调整**：支持在界面中进行母钟时间微调，并同步至系统逻辑；
- **时间基准**：母钟时间作为子钟与报时逻辑的唯一基准来源。

### 钟表灯光

- **定时开关灯**：可在设置中配置灯光开始与结束时间（支持跨零点时段，如 `18:00 – 06:00`）；
- **自动状态切换**：系统每秒检查当前时间，根据配置自动切换灯光的开启 / 关闭状态并记录日志。

### 报时设置

- **整点报时**：到达整点时依次播放音乐、相应次数的钟声以及该整点的自定义语音；
- **半点报时**：到达半点时播放音乐、单次钟声以及该半点的自定义语音；
- **按小时开关**：支持针对 24 个小时分别独立开启或关闭整点 / 半点报时；
- **自定义音频路径**：音乐、钟声、整点 / 半点语音均可配置为本地音频文件路径。

### 子钟控制（规划中）

- 子钟硬件交互；
- 子钟时间微调；
- 子钟反馈调节与同步校准。

## 功能实现进度

| 模块 | 功能 | 状态 |
| :--- | :--- | :---: |
| 母钟时间 | 基础时间显示（时 / 分 / 秒、日期 / 星期） | ✅ |
| 母钟时间 | 母钟时间调整 | ✅ |
| 子钟控制 | 子钟硬件交互 | ❌ |
| 子钟控制 | 子钟微调 | ❌ |
| 子钟控制 | 子钟反馈调节 | ❌ |
| 钟表灯光 | 定时开关钟表灯光 | ✅ |
| 报时设置 | 自定义报时（整点 / 半点） | ✅ |
| 报时设置 | 报时广告 | ❌ |

## 技术栈

- **框架**：.NET 8 / WPF（`net8.0-windows10.0.18362.0`）
- **UI 组件**：Microsoft.UI.Xaml 2.8.7
- **配置存储**：JSON（`clock.json`）
- **音频播放**：`System.Media.SoundPlayer`（wav / 兼容格式）
- **语言**：C# 12（启用 `Nullable` 与 `ImplicitUsings`）
- **开发工具**：Visual Studio 2022 17.8 及以上 / .NET 8 SDK

## 项目结构

```
ClockSystem/
├── Models/
│   └── ConfigModel.cs        # 配置数据模型（路径、开关、灯光）
├── Services/
│   ├── ClockService.cs       # 核心时钟服务：灯光、整点、半点逻辑
│   ├── AudioService.cs       # 音频播放服务
│   └── ConfigService.cs      # 配置读写服务（clock.json）
├── ViewModels/
│   └── MainViewModel.cs      # 主窗口视图模型
├── App.xaml / App.xaml.cs    # WPF 应用入口
├── MainWindow.xaml(.cs)      # 主界面
├── SettingsDialog.xaml(.cs)  # 设置对话框
├── TimeAdjustDialog.xaml(.cs)# 时间调整对话框
├── ClockSystem.csproj        # 项目文件
├── ClockSystem.sln           # 解决方案
├── clock.json                # 默认配置（运行时自动生成 / 加载）
└── global.json               # .NET SDK 版本锁定
```

### 核心服务说明

- [ConfigService](file:///workspace/ClockSystem/Services/ConfigService.cs)：负责 `clock.json` 的读取与持久化，当配置文件缺失或解析失败时自动回退到默认配置；
- [AudioService](file:///workspace/ClockSystem/Services/AudioService.cs)：封装 `SoundPlayer`，同步播放给定路径的音频文件，文件不存在或失败时静默忽略；
- [ClockService](file:///workspace/ClockSystem/Services/ClockService.cs)：主循环每秒触发一次，依次执行：
  - 计算并切换钟表灯光状态；
  - 判定整点（第 59 分 30 秒后预触发下一小时）并执行整点报时；
  - 判定半点（第 29 分 30 秒后预触发当前小时半点）并执行半点报时；
  - 通过 `LogMessage` 事件向 UI 推送运行日志。

## 运行与部署

### 环境要求

- 操作系统：Windows 10 18362+ / Windows 11 / Windows Server（推荐 2019 及以上）
- 运行时：.NET 8 Desktop Runtime（官方下载：https://dotnet.microsoft.com/download/dotnet/8.0）
- 音频输出：服务器端需具备可用的音频播放设备（用于报时声音输出）

### 本地开发运行

1. 克隆仓库：

   ```bash
   git clone https://github.com/qiyao11/ClockSystem.git
   cd ClockSystem
   ```

2. 使用 Visual Studio 2022 打开 `ClockSystem/ClockSystem.sln`。

3. 直接按 F5 运行（或使用命令行）：

   ```bash
   cd ClockSystem
   dotnet run --project ClockSystem.csproj
   ```

   首次运行时，程序会在可执行文件所在目录自动生成 `clock.json` 作为默认配置。

### 发布为可执行文件

```bash
cd ClockSystem
dotnet publish -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true
```

发布后，将 `bin/Release/net8.0-windows10.0.18362.0/win-x64/publish/` 目录下的文件复制到目标服务器即可运行。

### 服务器部署

1. 目标服务器安装 .NET 8 Desktop Runtime；
2. 将发布产物（含 `ClockSystem.exe`、`clock.json`、`Resources/` 音频资源等）拷贝至服务器的安装目录；
3. 根据实际业务需求修改 `clock.json` 中的灯光时间段、报时开关、音频路径；
4. 双击运行 `ClockSystem.exe`（如需开机自启，可将快捷方式放入系统「启动」文件夹，或通过任务计划程序配置）。

## 配置说明

程序配置以 JSON 形式保存在可执行文件同目录下的 `clock.json` 中，主要结构如下：

```json
{
  "Path": {
    "MusicPath": "Resources/music.mp3",
    "BellPath":  "Resources/bell.mp3",
    "HourPaths": [
      { "Key": 0,  "Value": "Resources/hour_0.mp3"  },
      { "Key": 1,  "Value": "Resources/hour_1.mp3"  },
      "..."
    ],
    "HalfPaths": [
      { "Key": 0,  "Value": "Resources/half_0.mp3"  },
      { "Key": 1,  "Value": "Resources/half_1.mp3"  },
      "..."
    ]
  },
  "Switch": {
    "HourSwitches": [
      { "Key": 0,  "Value": false },
      { "Key": 6,  "Value": true  },
      { "Key": 21, "Value": true  },
      { "Key": 22, "Value": false }
    ],
    "HalfSwitches": [ "..." ]
  },
  "Light": {
    "LightOnTime":  "18:00",
    "LightOffTime": "06:00"
  }
}
```

字段含义：

- **Path.MusicPath**：整点 / 半点报时前播放的音乐路径；
- **Path.BellPath**：整点对应次数（1–12 循环）或半点单次的钟声路径；
- **Path.HourPaths / HalfPaths**：按小时配置的整点 / 半点自定义语音路径；
- **Switch.HourSwitches / HalfSwitches**：按小时（0–23）配置的整点 / 半点报时开关，默认 `6–21 点` 开启；
- **Light.LightOnTime / LightOffTime**：灯光开启 / 关闭时间，支持跨零点（如 `18:00` 至次日 `06:00`）。

> 提示：所有音频路径均支持绝对路径，也可使用相对于可执行文件的相对路径。推荐使用 WAV 格式以获得更稳定的播放效果。

## 程序截图

以下截图展示了系统当前的主要界面：

![主界面](assets/屏幕截图%202026-03-19%20143235.png)

![时间控制](assets/屏幕截图%202026-03-19%20143249.png)

![设置](assets/屏幕截图%202026-03-19%20143301.png)

## 核心设计原则

1. **时间基准唯一**：优先保障母钟时间准确性，子钟控制与报时逻辑全部基于母钟基准实现，避免多源导致的时间漂移；
2. **模块化分层**：UI（Xaml）/ 视图模型（ViewModels）/ 服务（Services）/ 数据模型（Models）清晰分层，便于后续功能扩展与维护；
3. **配置驱动**：核心功能（灯光时段、报时开关、音频路径）全部通过 `clock.json` 配置，适配不同塔钟场景的需求；
4. **容错运行**：单轮循环中的异常被捕获并忽略，确保时钟主循环长时间稳定运行；同时通过 `LogMessage` 事件对外输出运行日志，便于排障。

## 后续规划

- [ ] 完成子钟控制全量功能开发与硬件联调；
- [ ] 新增子钟故障告警模块（支持短信 / 邮件 / 系统内告警）；
- [ ] 增加数据统计分析模块，统计灯光运行时长、报时次数、子钟同步偏差率等数据；
- [ ] 优化前端交互界面，提升操作便捷性；
- [ ] 完善系统日志与异常监控机制（日志文件、异常通知）；
- [ ] 支持报时广告与自定义插播规则。

## 贡献指南

欢迎为项目贡献代码与建议！详细流程请查阅 [CONTRIBUTING.md](file:///workspace/CONTRIBUTING.md)。

简要流程：

1. Fork 本仓库并创建特性分支：`git checkout -b feature/your-feature-name`；
2. 完成代码修改并遵循 C# 编码规范；
3. 提交并推送：`git commit -m "Add: 描述你的更改"`，`git push origin feature/your-feature-name`；
4. 在 GitHub 上创建 Pull Request。

## 许可证

本项目采用 [LICENSE](file:///workspace/LICENSE) 文件中声明的许可证，欢迎在遵循许可证条款的前提下使用与二次开发。
