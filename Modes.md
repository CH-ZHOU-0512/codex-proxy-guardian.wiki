# 自动与严格模式

模式控制的是“发现桌面应用代理参数可能不正确时，Guardian 应该多谨慎”。它不会改变系统代理。

## 自动（推荐 / Safe）

这是默认模式。桌面应用缺少当前代理参数时，Guardian 会先等待实际代理流量证据，并始终保持 Codex 运行：

- Windows 同时观察到受管启动参数和新进程真实代理流量：保持不动；
- 只观察到普通启动的系统代理 HTTP 流量：不再误判成 WebSocket/流式代理已生效；
- 等待期结束仍无充分证据：保持 Codex 运行，记录状态，并在兼容旧端点可用时尝试原地转发；
- 代理无效或状态不确定：不冒险接管。

适合绝大多数用户。

## 严格（Enforce）

Strict 会更积极地重新验证候选代理、缩短观察时间，并在兼容的旧回环端点可用时建立原地转发。它不会关闭或重启正在工作的 Codex；无法原地修复时只记录准确状态，把新端点用于下次自然启动。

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

模式由 Guardian 热加载，不需要手动重启服务。两种模式都受防抖和稳定性验证保护；Guardian 不会自行把长期策略从自动改成严格。

## 两种模式共同遵守的无重启规则

Safe 与 Enforce 只决定“何时重新验证和尝试原地修复”。v1.8.0 将 `CodexRestartPolicy=Never` 设为硬策略，不存在手动或自动关闭 Codex 的运行路径。

此外，自动发现得到的 `http://127.0.0.1:端口` 与 `socks5h://127.0.0.1:同一端口` 属于同一个生命周期端点。仅协议标签变化不会触发端点切换；只有主机或端口等实际变化才进入原地修复判断。用户明确配置的 `ExplicitProxy` 仍按显式选择处理。

v1.5.0 起，两种模式还共同受 Codex 版本兼容审计约束。发现 Codex 更新时会先重新解析和观察；若无法确认新版本启动入口或代理证据，`CodexCompatibilityReviewRequired` 安全保持会优先于 Safe/Enforce，暂停自动修复并保留当前 Codex。

---

[返回首页](Home) · 本文档已与正式版 **v1.8.0** 同步。
