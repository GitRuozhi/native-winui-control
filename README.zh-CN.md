# native-winui-control

**让 AI Agent 零依赖操控 WinUI 3 原生桌面应用的技能。**
用纯 PowerShell 走 UI Automation 无障碍树驱动任意 Windows App SDK 应用——不截图、不 OCR、不装任何工具。

> English version: [README.md](README.md)。

## 为什么需要它

AI Agent 操作 Windows 桌面应用的常规打法是"截图 → OCR 猜坐标 → 模拟鼠标"。
对 WinUI 3 应用其实有更好的路：每个控件本来就在 Windows UI Automation
无障碍树里，标识稳定、坐标实时。

| | 截图 + OCR | 本技能（UIA 无障碍树） |
| --- | --- | --- |
| 定位原理 | 逐字识别 → 猜坐标 | `AutomationId` / 类名 / 标题 → 实时坐标 |
| DPI / 分辨率变化 | 差（坐标直接失效） | 强（每步现取） |
| 窗口移动 / 缩放 | 差 | 强（矩形每次重新解析） |
| 中文等非拉丁文本 | OCR 误读 | 树里取精确文本 |
| 失败模式 | 悄悄点错 | 找不到模式 → 停下 |
| 需要安装 | 视觉栈、额外工具 | **无** |

零依赖就是字面意思：Windows PowerShell 5.1+（或 PowerShell 7）、Windows
自带的 .NET UIAutomation 程序集、`user32.dll` P/Invoke。什么都不用装——
这对锁定的工作站、临时 CI Runner、装不了工具的 Agent 沙箱正是意义所在。

## 技能能做什么

- **窗口发现** —— 按类名（`WinUIDesktopWin32WindowClass`）+ 精确标题找到
  WinUI 3 顶层窗口，多应用并存也不混淆。
- **无障碍树检查** —— 动手前先枚举控件类型、名称、AutomationId、支持的模式。
- **模式驱动操作** —— 点按钮（`InvokePattern`）、选标签/列表项
  （`SelectionItemPattern`）、按能力读写值。
- **真实鼠标输入** —— 画布/自绘控件没有可用模式时，走 `user32`，
  坐标每次从最新矩形重新计算。
- **DPI 感知截图验证** —— 截取目标窗口作为客观证据。
- **启动验证** —— `MainWindowHandle -ne 0` + 期望的 `MainWindowTitle`；
  进程起来了不算数。

技能还内置了让 Agent 用得稳的纪律：优先 AutomationId 匹配、每步操作后
重新观察、绝不复用坐标、模糊结果一律按失败处理。

## 安装

把本文件夹拷进你的 Agent 技能目录：

| 宿主 | 路径 |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| ZCode | `~/.zcode/skills/` |
| 任何兼容 `.agents` 的宿主 | `~/.agents/skills/` |

也可以直接单用 PowerShell 配方——[SKILL.md](SKILL.md) 里每个代码块都能在
Windows 上独立运行。

## 与其他工具的关系

- **[microsoft/winappCli](https://github.com/microsoft/winappCli)** —— 官方
  `winapp` CLI 覆盖类似能力（`winapp ui` 的 inspect/invoke/click…），**能装
  的话很好用**。本技能是零安装的对应物，外加把裸 UIA 访问变成可靠 Agent
  行为的操作知识（重观察纪律、版本脆性记录）。装了 `winapp` 就优先用
  `winapp`；没装，本技能让你不被卡住。
- **视觉路线的 CUA 框架**（trycua/cua 等） —— 层级不同：它们靠像素驱动
  任意应用。本技能专攻 WinUI 3 的无障碍树：确定性、不用视觉模型、不猜
  坐标。

## 实测记录

在一个真实 WinUI 3 应用上跨 14 个版本开发和验证——记录了哪些事实稳定
（窗口类名、UIA 模式、对话框 AutomationId），哪些会碎（标签文案、视图模型
类型名漏进 UIA 名称）。见
[references/verified-apps.md](references/verified-apps.md)。欢迎提交新应用的
实测记录。

## 安全边界

UIA 模式操作是应用内动作，不是系统级变更。真实鼠标输入只留给没有可用
模式的控件，且永远以重新读取的矩形为准。技能要求 Agent 停留在导航级操作
和读回验证，除非用户明确要求破坏性动作。

## 许可

[MITNC-1.1](LICENSE)
