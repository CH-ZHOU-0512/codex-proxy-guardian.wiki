# 安全自动更新

正式版新安装默认开启每日更新检查，并只跟随 `Stable` 通道。愿意提前测试 Alpha/Beta 的用户才需要主动改为 `Prerelease`。

## 各平台下载什么

- Windows 已安装版本使用对应 Release ZIP 更新，不需要反复下载 Setup EXE。
- macOS/Linux 只接受与当前操作系统和 CPU 架构精确匹配的 `.tar.gz`。

## 更新器检查什么

更新器固定读取 `CH-ZHOU-0512/codex-proxy-guardian` 的 GitHub Release，并要求：

- 通道允许目标版本，且语义版本高于当前版本；
- Release 标签、资产名称和包内 `VERSION` 一致；
- 下载内容与 Release 附带的 `.sha256` 一致；
- GitHub 提供资产摘要时，摘要也必须一致；
- 压缩包没有路径穿越、异常文件类型或超出数量与大小限制的内容。

Windows 会在安装前快照现有文件，失败时尝试恢复原版本并重启原 Guardian。macOS/Linux 通过安全解包后原子替换二进制并执行新版；更新失败会继续使用当前版本或保留 `.previous` 回退副本。任何平台的更新器都不会修改系统网络配置。

## 手动检查或安装

### Windows 旧版始终说“没有更新”

v1.0.0–v1.3.0 在 Windows PowerShell 5.1 下可能无法枚举 GitHub 返回的 Release 数组，从而误报 `update_not_available`。请从[最新正式版](https://github.com/CH-ZHOU-0512/codex-proxy-guardian/releases/latest)下载 v1.3.1 或更高版本的 Setup EXE 原位安装一次；之后每日自动检查即可恢复。现有配置会被保留。

Windows：

```powershell
.\Control.ps1 -Action CheckUpdate
.\Control.ps1 -Action Update
```

Windows v1.4.4 起，设置窗口的“立即检查更新”会显示本机版本、远端版本、当前选择的 Stable/Prerelease 通道、检查时间和 GitHub Releases 来源。界面刚切换通道时可以直接检查，不必先点“应用”。如果另一个更新任务正在运行，界面会明确说“本次尚未完成检查”，不会把未执行的检查误报成“已经是最新版”。

macOS/Linux：

```sh
codex-proxy-guardian update
codex-proxy-guardian update --install
```

## 关闭或切换通道

Windows 可打开 **Codex Proxy Guardian Settings**。macOS/Linux 可编辑各自的 `config.json` 中的 `AutomaticUpdates` 与 `UpdateChannel`：

- macOS：`~/Library/Application Support/CodexProxyGuardian/config.json`
- Linux：`${XDG_CONFIG_HOME:-~/.config}/codex-proxy-guardian/config.json`

`UpdateChannel` 只接受 `Stable` 或 `Prerelease`。普通用户保持默认 Stable 即可。

`.sha256` 与程序包来自同一 GitHub Release，因此主要用于发现下载损坏和资产不一致；GitHub 账号与仓库本身仍是信任边界。

---

[返回首页](Home) · 本文档已与正式版 **v1.4.4** 同步。
