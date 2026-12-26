# DeskDock 桌面收纳

**Windows 11 x64 · 中文界面 · 本地运行**

隐藏桌面图标，保留壁纸。按 `Ctrl + Alt + Space` 打开 DeskDock，就能搜索、分组和启动个人桌面及公共桌面上的项目。自定义分组和图标位置不会移动原文件。

## 下载与安装

**[下载最新正式版 · Windows 11 x64 安装包](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/latest/download/DeskDock-Setup-Win11-x64.exe)**　[SHA-256 校验文件](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/latest/download/DeskDock-Setup-Win11-x64.sha256)　[全部版本与更新说明](https://github.com/LYC12138LYC/-DeskDock-Releases/releases)

1. 适用于 Windows 11 x64（内部版本 22000 或更高）。安装包包含 .NET 运行环境。不适用于 Windows 10。
2. 下载 `DeskDock-Setup-Win11-x64.exe`，无需下载 GitHub 自动生成的 Source code 压缩包。安装包未签名，Windows 可能提示发布者未知。请核对下载来源和校验值。
3. 升级前从托盘退出 DeskDock，备份 `%APPDATA%\DeskDock` 后再运行安装程序。旧版可能无法读取新版布局，回退前请先保留一份新版配置。

<details>
<summary>如何校验下载的文件？</summary>

在安装包所在文件夹打开 PowerShell：

```powershell
(Get-FileHash .\DeskDock-Setup-Win11-x64.exe -Algorithm SHA256).Hash.ToLowerInvariant()
```

与对应版本说明或同一版本的 `.sha256` 文件比较。若不一致，请不要运行。校验值不能代替数字签名。

</details>

## 第一次使用

- **唤出与收起**：默认快捷键是 `Ctrl + Alt + Space`，更新后沿用自定义快捷键。短按切换显示，按住超过两秒临时查看，松开即收起。
- **隐藏桌面图标（可选）**：先确认快捷键可用，再右键 Windows 桌面空白处 → 查看 → 取消勾选「显示桌面图标」。重新勾选即可恢复。
- **搜索与启动**：输入项目名或文件名，用方向键选择后按 `Enter`，也可单击图标。默认全屏展开，可在设置中切换为窗口。
- **批量处理**：按 `Ctrl+B`，单击或框选多个图标，按编号拖入分组。每组可分别设置排序和自动排序。
- **自由布局**：按 `Ctrl+G` 打开网格调整模式。自由画布允许拖动六点手柄定位分组，自由网格允许在图标之间留空。开启智能并排后拖右侧手柄调列数；自由网格底部手柄调行数。按 `Esc` 取消当前拖动或退出调整模式。

> **注意文件操作**：删除分组只会将项目移回「未分组」。拖到回收站或执行系统右键菜单中的删除、重命名，会作用于真实桌面项目。公共桌面变动可能影响其他用户。`Ctrl+Z` 和 `Ctrl+Y` 只用于内部布局历史，不能撤销真实文件操作。

## 设置与常见问题

右键任务栏通知区域的 DeskDock 图标 →「设置」，或在开始菜单打开「DeskDock 设置」。修改后自动保存。

| 想做什么 | 操作 |
| --- | --- |
| 改成双击打开 | 「图标启动方式」→「双击启动」，默认为单击。 |
| 调整背景深浅 | 「背景不透明度」从 0%（透明）到 100%（不透明）。全屏与窗口模式均生效，图标和文字保持清晰。关闭设置后重新唤出查看。 |
| 固定在屏幕一角 | 选「窗口弹出」，勾选「窗口模式允许拖拽移动」，按住左上角 DeskDock 标识拖到目标位置，再把「弹出位置」设为「固定位置」。关闭窗口拖拽不影响图标排序。 |
| 选择显示器或动画 | 可选鼠标所在显示器、主显示器或固定位置；可选边缘滑出、缩放淡入或展开式弹出。 |
| 快捷键没有反应 | 先在托盘点击「显示面板」。若能打开，在设置中点「修改快捷键」，换用未被占用的组合键。若托盘没有图标，从开始菜单重新启动。 |
| 关闭开机启动或退出 | 默认登录后静默驻留托盘。取消勾选「开机自动启动 DeskDock」可关闭自启动。收起面板不会退出程序；要完全关闭，右键托盘图标 →「退出 DeskDock」。 |
| 卸载 | 先退出 DeskDock，再在 Windows「设置」→「应用」→「安装的应用」中找到 DeskDock 并卸载。若此前隐藏了桌面图标，可按上面的步骤恢复。 |

## 本地数据与隐私

DeskDock 无需账号，未集成遥测或自动更新。它在本机监听桌面文件夹的变化，不会把桌面内容上传到本仓库。打开网络快捷方式、访问云端文件或调用第三方右键菜单时，Windows 或其他程序仍可能联网。

- 设置、分组与排序：`%APPDATA%\DeskDock\settings.json`，备份为同目录的 `settings.json.bak`。
- 运行日志：`%LOCALAPPDATA%\DeskDock\logs`。
- 这些文件可能包含本机路径、文件名或分组名称。反馈问题时请先遮盖个人信息，不要直接上传配置、备份和完整日志。

## 版本记录

点击版本号，查看中文说明、安装包和 SHA-256。历史版本为集中补档，GitHub 显示的是发布到本仓库的时间。

版本 | 主要变化
--- | ---
[v2.2.5](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.2.5) | 分组高度调整归入网格模式
[v2.2.4](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.2.4) | 自由画布防挤压
[v2.2.3](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.2.3) | 未分组支持自由移动
[v2.2.2](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.2.2) | 网格调整模式与横向拉伸
[v2.2.1](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.2.1) | 主界面快速调整网格
[v2.2.0](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.2.0) | 自由画布与图标网格
[v2.1.3](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.1.3) | 长按判定调整为超过两秒
[v2.1.2](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.1.2) | 分组移动手柄
[v2.1.1](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.1.1) | 批量模式下单项拖动
[v2.1.0](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.1.0) | 智能并排与布局外观
[v2.0.2](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.0.2) | 按住快捷键临时查看
[v2.0.1](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.0.1) | 普通模式回收与拖动反馈
[v2.0.0](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v2.0.0) | 批量管理与分组排序
[v1.0.5](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v1.0.5) | 弹出动画优化
[v1.0.4](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v1.0.4) | Steam 游戏图标修复
[v1.0.3](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v1.0.3) | 拖入系统回收站
[v1.0.2](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v1.0.2) | 桌面同步与回收站入口
[v1.0.1](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v1.0.1) | 窗口拖动与配置恢复
[v1.0.0](https://github.com/LYC12138LYC/-DeskDock-Releases/releases/tag/v1.0.0) | Windows 11 首版

本仓库只提供安装包、校验文件和使用说明，不包含应用源码。
