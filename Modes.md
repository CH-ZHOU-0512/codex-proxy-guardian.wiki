# 自动与严格模式

## 自动（推荐 / Safe）

这是默认模式。普通 Codex 启动缺少当前代理参数时，Guardian 不会马上重启它，而是先等待实际代理流量证据：

- 已经观察到 Codex 使用当前有效代理：保持不动；
- 等待期结束仍无证据：进行一次受控修复；
- 代理无效或状态不确定：不冒险接管。

适合绝大多数用户。

## 严格（Enforce）

只要 Codex 根进程缺少当前代理参数，就会在防抖、冷却、频率限制和熔断允许时进行校正。适合普通启动方式经常无法继承代理、并且用户希望确定性接管的机器。

## 怎么切换

从开始菜单打开 **Codex Proxy Guardian Settings**，选择模式并应用。模式由 Guardian 后台热加载，不重启 Guardian，也不会因为设置切换主动关闭 Codex。

命令行方式：

```powershell
.\Control.ps1 -Action SetMode -Mode Auto
.\Control.ps1 -Action SetMode -Mode Strict
.\Control.ps1 -Action ToggleMode
```

两种模式都受到重启防抖、冷却、次数限制与熔断保护。Guardian 不会自行把用户的长期策略从自动改成严格。

---

[返回首页](Home) · 本文档已与正式版 **v1.0.0** 同步。
