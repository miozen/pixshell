# 开发接力状态

- **Last Updated**: 2026-12-14（完成 SysInfo CRLF/locale、监控切签重置与 5s 超时、路由主机校验修复并推送 `origin/dev`；待 Windows 端编译测试）
- **Current Branch**: `dev`（已同步推送至 `origin/dev`，含两轮后置修复）
- **Working Tree**: **CLEAN**（全部修复、测试与文档已提交并推送 `origin/dev`）
- **Current Phase**: **R0–R5 专项整治后两轮体验、Debian 脚本兼容与安全加固修复完成（待 Windows 端回归测试与构建验证）**。
- **Current Task**: 等待在 Windows 环境或 `dev` 分支手动触发 GitHub Actions 运行 `dotnet test`、Release 构建与实机冒烟。
- **Last Completed**:
  - 第一批（`5a47745`）：连接管理器滚轮统一、Debian 监控 LF+`LC_ALL=C`+端口读取+展开刷新、快速连接保留侧栏/底栏与 `MonitorScriptTests`；
  - 第二批：抽取 `RemoteScripts` 为 `SysInfoWindow` 注入 LF+`LC_ALL=C`、切签调用 `Monitor.ResetMetrics()` 并收敛 `PollMonitor` 超时至 `5s`、为 `ToolsPanel.CmdRoute` 增加主机校验与转义，并新增 `RemoteScriptsTests`。
- **Validation Performed**:
  - `git diff --check` 通过；
  - `MonitorScript` 与 `RemoteScripts` 的 POSIX 脚本均已在本机 `/bin/sh`（`dash`）实跑通过（退出码 `0`、`stderr` 为空）。
- **Validation Pending / Environment-Limited**:
  - `Pending`：当前 Linux 主机未安装 `dotnet` SDK 及 WPF targets，`dotnet test win/tests/PixShell.Tests.csproj -c Release`、Windows `Release / net10.0-windows / win-x64` 构建、实机冒烟（连接管理器滚轮、Debian 监控/系统信息、切签图表重置、快速连接布局、路由追踪拦截）及 `dev` 分支 GitHub Actions 安装包验证均待执行。
- **Known Issues / Blockers**:
  - 本机未安装 `dotnet` SDK（无法在本地运行 xUnit 测试与 WPF 编译）。
- **Exact Next Action**: 在 Windows 环境拉取最新 `origin/dev` 或手动触发 `dev` 分支 GitHub Actions，运行 `dotnet test win/tests/PixShell.Tests.csproj -c Release` 与 Release 构建并完成上述实机冒烟。
- **Cross-machine Ready**: **YES** — 全部改动已提交并推送 `origin/dev`。
