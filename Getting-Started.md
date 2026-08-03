# 安装与日常使用

## 适用环境

- Windows 11 当前用户桌面会话；
- Microsoft Store / MSIX 版 Codex；
- Windows PowerShell 5.1 或 PowerShell 7；
- 本机已有可用的 HTTP/HTTPS 代理，例如 Clash、Mihomo、v2rayN、sing-box 等提供的 HTTP/混合端口。

纯 SOCKS、只有 TUN 而没有 HTTP/混合端口、PAC/WPAD 等环境不一定能被明确验证。

## 安装

### 推荐：一键安装

从[最新正式版](https://github.com/CH-ZHOU-0512/codex-proxy-guardian/releases/latest)下载 `CodexProxyGuardian-Setup-版本号.exe`，双击后确认界面中的仓库地址为 `CH-ZHOU-0512/codex-proxy-guardian`，然后点击“立即安装”。安装到当前用户，无需管理员权限。

项目目前没有商业代码签名证书，Windows SmartScreen 可能显示无法识别提示。只应从本仓库的正式 Release 下载；不确定来源或企业策略阻止未签名 EXE 时，使用下面的 ZIP 方式，不要关闭 Windows 安全功能。

### 备用：ZIP 手动安装

下载正式 Release ZIP 与对应 `.sha256`，解压后在普通权限 PowerShell 中执行：

```powershell
Unblock-File .\Install.ps1
.\Install.ps1
```

默认安装到 `%LOCALAPPDATA%\CodexProxyGuardian`，并创建：

- 登录后自动运行的 Guardian 计划任务；
- 每日安全更新任务；
- **Codex (Managed Proxy)** 快捷方式；
- **Codex Proxy Guardian Settings** 设置入口。

安装器不会修改 Windows 系统代理、WinHTTP、DNS、路由或永久环境变量。

## 安装后是否还要手动操作

不用。安装完成后 Guardian 会立即启动，以后登录 Windows 时自动静默运行。日常可以直接点击原来的 Codex 图标；默认自动模式会先观察真实代理流量，必要时才修复。

**Codex (Managed Proxy)** 是希望立即、明确地带当前已验证代理启动 Codex 时使用的确定路径，并不是每天必须点击的入口。

## 查看状态

```powershell
cd $env:LOCALAPPDATA\CodexProxyGuardian
.\Status.ps1
.\Doctor.ps1 -Online
```

状态中的 `Ready`、`ActiveProxyValid = True` 和 `TrafficObserved` 是最强的有效性证据组合。

## 卸载

```powershell
.\Uninstall.ps1
```

卸载器会核对安装标记、任务动作与快捷方式目标，只删除本项目拥有的资源。

---

[返回首页](Home) · 本文档已与正式版 **v1.1.0** 同步。
