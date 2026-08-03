# Codex Proxy Guardian

Codex Proxy Guardian 是一个面向 Windows 11 Codex 桌面端的代理守护工具。它主要解决这个常见问题：**Codex 每次都要重连好几次，才开始正常思考或继续任务。**

当前正式版本：**v1.1.0**。新安装默认使用自动模式、开启每日更新检查，并只跟随 Stable Release。

很多代理软件会在本机提供 `127.0.0.1:端口`。浏览器能联网，不代表已经运行的 Codex 一定拿到了同一个代理；代理软件重启、切换配置或更新后，端口还可能变化。Guardian 会持续发现并验证当前代理，只在证据表明 Codex 没有正确使用它时进行受控修复。

## 普通用户怎么用

1. 从[最新正式版](https://github.com/CH-ZHOU-0512/codex-proxy-guardian/releases/latest)下载名称以 `CodexProxyGuardian-Setup-` 开头的 EXE。
2. 双击并点击“立即安装”；无需管理员权限，也不用先打开 PowerShell。
3. 以后照常打开 Codex。Guardian 会登录后自动静默运行，不需要每次手动启动。
4. 需要切换策略时，从开始菜单打开 **Codex Proxy Guardian Settings**。

新用户建议继续阅读：

- [安装与日常使用](Getting-Started)
- [自动与严格模式](Modes)
- [安全自动更新](Automatic-Updates)
- [故障排查](Troubleshooting)
- [常见问题](FAQ)

> 本项目不是代理软件，不提供代理节点；电脑上必须已经有可用的 HTTP/HTTPS 代理。本项目是独立社区工具，不隶属于 OpenAI。

---

本文档已与正式版 **v1.1.0** 同步。
