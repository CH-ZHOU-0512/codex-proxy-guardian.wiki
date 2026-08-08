# 故障排查

## 先看状态与脱敏诊断

Windows：

```powershell
cd $env:LOCALAPPDATA\CodexProxyGuardian
.\Status.ps1
.\Doctor.ps1 -Online
```

macOS/Linux：

```sh
codex-proxy-guardian status
codex-proxy-guardian doctor
```

如果 POSIX 命令不存在，把 `~/.local/bin` 加入当前 shell 的 `PATH`，或直接运行 `~/.local/lib/codex-proxy-guardian/codex-proxy-guardian`。

## Windows/macOS 仍然需要多次重连

1. 确认代理软件已经运行，并开放 HTTP/HTTPS、SOCKS5 或混合端口；
2. 检查状态中的有效代理与效果证据；
3. Windows 可先用 **Codex (Managed Proxy)** 验证确定性启动；
4. 默认自动模式仍不稳定时，再尝试严格模式；
5. 提交 Issue 时附上 `Doctor` 的脱敏输出。

### Guardian 没有重启，但 Codex 仍显示“正在重新连接”

先对照发生时间查看 Guardian 日志。存在 `codex_restart` 或 `proxy_changed`，才有 Guardian 生命周期动作的证据。如果同一时间没有这两个事件，而代理或 Codex 日志出现 TLS EOF、WebSocket reset、Windows `10054` 或请求超时，那么被中断的通常是代理上游的流式连接，不是 Guardian 关闭了应用。

v1.4.5 起，Windows 设置页会直接显示归因说明；状态与 Doctor 会列出重连含义、应核对的事件、常见上游信号以及“Guardian 不管理服务商节点”的边界。`ProxyCriticalTargetsPassed` 与 `ProxyCriticalFailures` 仍用于判断 `chatgpt.com` 等关键入口能否通过。Guardian 可以尝试其他已发现的地址或协议，但不会擅自切换代理软件中的服务商节点。若代理软件日志出现上游 `i/o timeout`，请在代理软件里选择更稳定的节点。

## Windows/macOS 桌面应用反复重启

Windows 请先确认已经升级到 **v1.4.3 或更高版本**。v1.4.2 对混合端口的修复不完整，已标记为被取代的预发布版，请勿继续使用。v1.4.3 会把同一主机和端口的 HTTP/SOCKS 识别变化视为同一个端点，并在所有可能关闭现有 Codex 的 Guardian 路径上要求前台确认。

如果确认框出现但你正在执行任务，请选择“否”或让它超时，当前 Codex 会保持运行并进入暂缓期。如果 v1.4.3 仍在没有确认的情况下被关闭，先执行 `.\Control.ps1 -Action Stop` 停止 Guardian 后台进程以保护任务，再附上 `Doctor.ps1` 的脱敏输出和大致发生时间提交 Issue；这时也要排查 Codex 自身更新或 Windows 进程终止事件。

macOS 请先切回自动模式。达到次数限制后熔断器会阻止继续重启。检查最近日志中的代理候选变化和修复原因，不要关闭熔断后反复尝试。

## Linux 普通 `codex` 没有使用新代理

这是预期的平台边界。后台程序不能安全改写已经启动的终端环境。请运行：

```sh
codex-guard
codex-guard resume --last
```

`codex-guard` 会注入 Guardian 当前已验证的代理并透传全部参数。Guardian 不会结束或重启交互式 CLI 会话。

## Guardian 找不到代理

Guardian 支持带明确端口的 HTTP/HTTPS、SOCKS5/SOCKS5H 代理，也支持系统 PAC/WPAD。先检查代理软件是否真的暴露了代理端口；仅 TUN、SOCKS4 或带账号密码的代理 URL 不会被采用。

Windows 在安装目录的 `config.json` 设置：

```json
{
  "ExplicitProxy": "http://127.0.0.1:7890"
}
```

纯 SOCKS5 可写为 `"ExplicitProxy": "socks5h://127.0.0.1:1080"`。需要指定 PAC 时使用：

```json
{
  "ExplicitPAC": "https://example.com/proxy.pac"
}
```

macOS 配置位于 `~/Library/Application Support/CodexProxyGuardian/config.json`；Linux 位于 `${XDG_CONFIG_HOME:-~/.config}/codex-proxy-guardian/config.json`，使用同一字段。请把地址和端口换成代理程序实际提供的值。PAC 下载、执行和缓存都有时间/大小上限；无法安全验证时会保持原状。

## macOS 找不到桌面应用

确认 ChatGPT/Codex 位于 `/Applications` 或 `~/Applications`。状态显示 `CodexApplicationUnavailable` 时，可在配置中的 `MacApplicationPaths` 增加准确路径。Guardian 不会用模糊进程名去终止未知应用。

## 后台服务没有运行

- **Windows：**在设置窗口查看安装状态，或重新运行安装器修复当前用户计划任务。
- **macOS：**运行 `launchctl print gui/$(id -u)/io.github.ch-zhou-0512.codex-proxy-guardian`；重新执行 `./install.sh` 可修复 LaunchAgent。
- **Linux systemd：**运行 `systemctl --user status codex-proxy-guardian.service`；没有用户 systemd 时检查 `~/.config/autostart/codex-proxy-guardian.desktop`。

## 自动更新失败

先手动检查：

```powershell
.\Control.ps1 -Action CheckUpdate
```

或：

```sh
codex-proxy-guardian update
```

Windows 更新日志位于安装目录 `logs\update-*.jsonl`。macOS 日志位于 `~/Library/Application Support/CodexProxyGuardian/logs`；Linux 日志位于 `${XDG_STATE_HOME:-~/.local/state}/codex-proxy-guardian/logs`。更新校验或安装失败时会保留当前版本或回滚，不会修改系统代理。

Windows v1.4.4 起，如果“立即检查更新”显示“本次尚未完成检查”，表示另一个更新任务正在占用更新器，并不代表已经是最新版。稍后重试即可；正常结果会同时列出本机版本、远端版本、通道和检查时间。

## Codex 更新后又开始重连

先查看 `Status.ps1` 与 `Doctor.ps1 -Online`：

- `ObservingAfterCodexUpdate`：Guardian 正在等待至少 60 秒、3 次新鲜关键入口验证；不要把一条旧连接当作新版本已稳定。
- `UpstreamSuspected`：本地代理端口可达，但关键外部验证失败。Guardian 会保留 Codex，不会切换服务商节点；请检查代理软件的上游日志或手动换稳定节点。
- `CodexCompatibilityReviewRequired`：新版本的启动入口或代理证据无法确认。Guardian 已暂停自动修复并保持 Codex 打开，同时会继续按正式通道检查适配更新。
- `Compatible` 且没有 `codex_restart` / `proxy_changed`：界面重连更可能来自流式链路或上游节点，不应归因于 Guardian 重启。

短 HTTPS 探测与本地 TCP 元数据只能给出间接证据，无法从外部证明登录态长时间 SSE/HTTP 流绝对稳定；因此状态会如实显示 `StreamStability=IndirectEvidenceOnly`。

提交 Issue 时请附上脱敏 Doctor JSON，不要直接上传可能含私人路径的完整日志。

---

[返回首页](Home) · 本文档已与正式版 **v1.5.0** 同步。
