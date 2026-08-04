# Codex Proxy Guardian

Codex Proxy Guardian 是一个跨平台的 Codex 代理守护工具，主要减少因 Codex 没有继承代理或仍在使用旧端口造成的反复重连。

当前正式版本：**v1.4.5**。新安装默认使用自动模式、开启每日更新检查，并只跟随 Stable Release。Windows 一键安装器会显示当前阶段和 0–100% 进度，并在完成前核对 Guardian 进程确实存活。

很多代理软件会在本机提供 `127.0.0.1:端口`。浏览器能联网，不代表 Codex 已经拿到了同一个代理；代理软件重启、切换配置或更新后，端口还可能变化。Guardian 会持续发现并实际验证当前代理，再按平台采用安全的处理方式。

**v1.4.5 的首要原则是既保护任务，也把故障边界说清楚：**同一个主机和端口即使被代理软件交替标记为 HTTP 或 SOCKS，也视为同一个实际端点；协议首选可以为后续自然启动更新，但不会关闭当前 Codex。代理验证要求 `chatgpt.com` 关键入口必须通过，不能由另外两个目标成功掩盖。Windows 版只有在实际代理端点确实变化、并且满足防抖等安全条件后才会提出修复；关闭现有 Codex 前必须显示前台确认框。

> [!IMPORTANT]
> Codex 显示“正在重新连接”只代表流式连接正在重试，**不能单独证明 Guardian 重启了 Codex**。请对照同一时间的 Guardian 日志：存在 `codex_restart` 或 `proxy_changed`，才有 Guardian 生命周期动作的证据；若两者都没有，而代理日志出现 TLS EOF、WebSocket reset、Windows `10054` 或请求超时，通常是代理服务商上游节点或链路中断。Guardian 不会擅自切换订阅节点，也不会修改系统网络配置。

## 支持哪些平台

| 平台 | 面向的 Codex | 安装后怎么用 |
| --- | --- | --- |
| Windows 11 x64 / ARM64 | Store / MSIX 桌面端 | 继续点击原来的 Codex 图标 |
| macOS Intel / Apple Silicon | ChatGPT / Codex 桌面应用 | 继续正常打开桌面应用 |
| Linux x64 / ARM64 | 官方 Codex CLI | 用 `codex-guard` 代替 `codex` 启动 |

Windows 和 macOS 可以在防抖、冷却与熔断保护下受控修复桌面应用。Linux 当前没有官方 Codex 桌面应用，因此 Guardian 不会结束或重启交互式终端；`codex-guard` 会把已经验证的代理注入新启动的官方 Codex CLI，并保留终端与全部参数。

## 普通用户怎么用

1. 打开[最新正式版](https://github.com/CH-ZHOU-0512/codex-proxy-guardian/releases/latest)，下载与系统和 CPU 对应的安装包。
2. Windows 双击 Setup EXE；macOS/Linux 解压后以普通用户运行 `./install.sh`，不要使用管理员权限或 `sudo`。
3. Windows/macOS 以后照常打开桌面应用；Linux 使用 `codex-guard`。
4. Guardian 会随当前用户登录静默启动，不需要每次手动运行守护程序。

新用户建议继续阅读：

- [安装与日常使用](Getting-Started)
- [自动与严格模式](Modes)
- [安全自动更新](Automatic-Updates)
- [故障排查](Troubleshooting)
- [常见问题](FAQ)

> 本项目不是代理软件，不提供代理节点；电脑上必须已经有可用的 HTTP/HTTPS、SOCKS5 代理，或由系统配置的 PAC/WPAD。本项目是独立社区工具，不隶属于 OpenAI，也不会修改系统网络配置。

---

本文档已与正式版 **v1.4.5** 同步。
