# 故障排查

## Codex 仍然需要多次重连

1. 确认代理软件已经运行，并开启 HTTP 或混合端口；
2. 运行 `Status.ps1`，查看 `ActiveProxyValid` 和 `EffectivenessEvidence`；
3. 普通启动仍不稳定时，先用 **Codex (Managed Proxy)** 验证确定性启动；
4. 再尝试从设置窗口将模式切换为严格；
5. 运行 `Doctor.ps1 -Online` 获取脱敏诊断。

## Codex 反复重启

立即切回自动模式。达到次数限制后熔断器会阻止继续重启。检查最近 Guardian 日志中的代理候选变化和重启原因，不要手动关闭熔断保护后反复尝试。

## Guardian 找不到代理

Guardian 只接受带明确端口的 HTTP/HTTPS 代理。纯 SOCKS、PAC/WPAD 或只有 TUN 的透明代理可能无法被明确发现与验证。可以在 `config.json` 设置：

```json
{
  "ExplicitProxy": "http://127.0.0.1:7890"
}
```

然后执行 `Control.ps1 -Action Restart`。

## 自动更新失败

查看：

```powershell
Get-Content .\logs\update-*.jsonl -Tail 20
.\Control.ps1 -Action CheckUpdate
```

当前版本会在校验或安装失败时保留或回滚，不会为了更新而修改系统代理。

提交 Issue 时请附上脱敏的 Doctor JSON，不要直接上传包含私人路径或日志正文的文件。

---

[返回首页](Home) · 本文档已与正式版 **v1.1.0** 同步。
