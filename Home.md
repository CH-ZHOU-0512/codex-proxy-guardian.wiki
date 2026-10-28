# Codex Proxy Guardian

Codex Proxy Guardian 是一个跨平台的 Codex 代理守护工具，主要减少因 Codex 没有继承代理或仍在使用旧端口造成的反复重连。

当前正式版本：**v1.8.1**。新安装默认使用自动模式、开启安全自动更新，并只跟随 Stable Release。Windows 一键安装器会显示当前阶段和 0–100% 进度，并在完成前核对 Guardian 进程确实存活。

**首次会话仍重连的修复：**部分 Codex 版本默认关闭 `respect_system_proxy`，导致 WebSocket 首次连接没有正确使用 Windows 系统代理。v1.8.1 在系统代理通过验证后，检测当前 app-server CLI 是否支持该能力，支持时为新会话启用。它保留内置 OpenAI provider 和 Dot，修改配置前备份，并尊重用户显式关闭的选择。该能力在 Codex 中仍属开发中开关，Guardian 按实际支持情况检测。当前会话不会被关闭或重启。

很多代理软件会在本机提供 `127.0.0.1:端口`。浏览器能联网，不代表 Codex 已经拿到了同一个代理；代理软件重启、切换配置或更新后，端口还可能变化。Guardian 会持续发现并实际验证当前代理，再按平台采用安全的处理方式。

**v1.8.0 把“永不重启 Codex”设为硬策略：**检测到 Store/MSIX 包版本变化后，Guardian 会重新解析应用 ID、可执行文件与根进程，重新审计真实代理流量，并立即触发一次经过路径校验的 Guardian 正式版更新检查。Windows 本地代理端口变化后，旧端口已释放且协议兼容时，会用本机轻量转发接到新端点，Codex 原进程保持运行。

代理验证也不再把“本地端口能连上”当成“上游稳定”。新版本会在 Codex 更新后至少观察 60 秒并取得 3 次新鲜关键入口验证；本地监听正常但关键外部验证失败时显示 `UpstreamSuspected`，不会因此重启 Codex、切换代理软件节点或修改系统网络配置。

**v1.6.1 增加事件监听和可靠直连回退：**Guardian 会增量监听 Codex 日志与更新结果文件，发现真实 WebSocket/流式失败后立即丢弃旧缓存并重新验证当前代理；每 60 分钟确认一次正式版更新，计划任务失效时从安装目录安全兜底。代理出口被 GitHub API 限流时，Windows 更新器会明确使用 `curl --noproxy "*"` 直连，不会把同一个受限代理重复当成默认网络。

> [!IMPORTANT]
> **Guardian 不会关闭或重启 Codex。** Codex `26.1021.3705.0` 起的 app-server 重连记录位于 `logs_2.sqlite`；v1.8.0 会实时识别 `Reconnecting 1/5 → 5/5`、远控 WebSocket 和本地 IPC 故障。若端点与本机转发均正常，而日志出现 TLS EOF、WebSocket reset、Windows `10054` 或请求超时，通常是代理服务商上游节点或链路中断。

## 支持哪些平台

| 平台 | 面向的 Codex | 安装后怎么用 |
| --- | --- | --- |
| Windows 11 x64 / ARM64 | Store / MSIX 桌面端 | 正常打开 Codex；端口变化自动原地接续 |
| macOS Intel / Apple Silicon | ChatGPT / Codex 桌面应用 | 继续正常打开桌面应用 |
| Linux x64 / ARM64 | 官方 Codex CLI | 用 `codex-guard` 代替 `codex` 启动 |

Windows、macOS 和 Linux 都不会被 Guardian 关闭或重启。Windows 对兼容的回环端口变化使用本机 TCP 转发；macOS 会让当前应用保持运行，并把新端点用于下次自然启动；Linux 的 `codex-guard` 会把已经验证的代理注入新启动的官方 Codex CLI，并保留终端与全部参数。

## 为什么新版更可靠

v1.8.1 同时监听旧版文本日志和新版 SQLite 日志，通过 Windows 自带 SQLite 引擎只读查询已提交记录，修复 WAL 大小不变时的漏报。检测到真实流式重连后，会立即清除旧验证缓存并重新检查代理；只读取连接遥测，不收集任务正文或工具回显。

更新器会优先复用 Guardian 已验证的 HTTP/HTTPS 或 SOCKS5 路径，失败后有限重试，并在必要时使用明确的 Windows 直连回退。自动更新成功后只通知一次版本变化，不中断 Codex。

每次检测到 Codex 包版本变化，旧兼容证据都会失效。Guardian 会重新解析 MSIX 真实入口、执行新鲜关键目标验证、重新建立进程流量证据，并立即检查经过版本、资产名和 SHA-256 校验的 Guardian 更新；每小时检查继续兜底。无法确认时进入安全保持，不用反复重启假装已经修好。

这套机制自动处理的是**发现变化、通用适配、重新验证、精确降级和安装已经发布的适配**。如果未来 Codex 删除现有启动机制或引入全新协议，任何本地工具都不能在新代码发布前自动发明实现；Guardian 会先保护当前任务并给出准确证据，适配发布后再自动更新接管。

## 普通用户怎么用

1. 打开[最新正式版](https://github.com/CH-ZHOU-0512/codex-proxy-guardian/releases/latest)，下载与系统和 CPU 对应的安装包。
2. Windows 双击 Setup EXE；macOS/Linux 解压后以普通用户运行 `./install.sh`，不要使用管理员权限或 `sudo`。
3. Windows 和 macOS 照常打开桌面应用；Linux 使用 `codex-guard`。Guardian 在后台工作，不需要额外确认或重启 Codex。
4. Guardian 会随当前用户登录静默启动，不需要每次手动运行守护程序。

新用户建议继续阅读：

- [安装与日常使用](Getting-Started)
- [自动与严格模式](Modes)
- [安全自动更新](Automatic-Updates)
- [故障排查](Troubleshooting)
- [常见问题](FAQ)

> 本项目不是代理软件，不提供代理节点；电脑上必须已经有可用的 HTTP/HTTPS、SOCKS5 代理，或由系统配置的 PAC/WPAD。本项目是独立社区工具，不隶属于 OpenAI，也不会修改系统网络配置。

---

本文档已与正式版 **v1.8.1** 同步。
