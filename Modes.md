# 自动与严格模式

模式控制的是“发现桌面应用代理参数可能不正确时，Guardian 应该多谨慎”。它不会改变系统代理。

## 自动（推荐 / Safe）

这是默认模式。桌面应用缺少当前代理参数时，Guardian 不会马上重启，而会先等待实际代理流量证据：

- 已经观察到 Codex 使用当前有效代理：保持不动；
- 等待期结束仍无证据：在安全限制允许时进行一次受控修复；
- 代理无效或状态不确定：不冒险接管。

适合绝大多数用户。

## 严格（Enforce）

只要 Codex 桌面根进程缺少当前代理参数，就会在防抖、冷却、频率限制和熔断允许时校正。适合普通启动方式经常无法继承代理、并且希望启动参数确定一致的机器。

## Linux 的边界

Linux 当前面向官方 Codex CLI，不会自动结束或重启交互式终端。Safe/Enforce 都不会越过这个边界；要确定应用当前已验证代理，请用 `codex-guard` 启动新的 CLI 会话。

## 怎么切换

Windows 从开始菜单打开 **Codex Proxy Guardian Settings**，选择模式并应用；也可执行：

```powershell
.\Control.ps1 -Action SetMode -Mode Auto
.\Control.ps1 -Action SetMode -Mode Strict
.\Control.ps1 -Action ToggleMode
```

macOS/Linux：

```sh
codex-proxy-guardian mode auto
codex-proxy-guardian mode strict
```

模式由 Guardian 热加载，不需要手动重启服务。两种模式都受防抖、冷却、次数限制与熔断保护；Guardian 不会自行把长期策略从自动改成严格。

---

[返回首页](Home) · 本文档已与正式版 **v1.4.1** 同步。
