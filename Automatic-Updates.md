# 安全自动更新

正式版新安装默认开启每日更新检查，并只跟随 `Stable` 通道。愿意提前测试 Alpha/Beta 的用户可以在设置窗口主动选择 `Prerelease`。

一键 EXE 主要用于首次安装和手动升级；已经安装 Guardian 的电脑仍通过经过多重校验的 Release ZIP 自动更新，不需要反复下载 EXE。

## 更新器检查什么

更新器只读取固定仓库 `CH-ZHOU-0512/codex-proxy-guardian` 的 GitHub Release，并要求以下信息一致：

- 通道允许目标版本，且语义版本高于当前版本；
- Release 标签、ZIP 文件名和包内 `VERSION` 一致；
- ZIP 的 SHA-256 与 Release 附带的 `.sha256` 一致；
- GitHub 提供资产摘要时，该摘要也必须一致；
- ZIP 不包含越界路径，文件数量和展开大小不超过安全限制。

安装前会快照当前文件。安装中断时会尝试恢复原版本并重新启动原 Guardian。更新失败不会修改 Windows 网络配置，结果记录在 `logs\update-*.jsonl`。

## 手动检查

```powershell
.\Control.ps1 -Action CheckUpdate
.\Control.ps1 -Action Update
```

## 关闭或切换通道

打开 **Codex Proxy Guardian Settings**，可关闭自动更新，或在稳定与预发布通道之间切换。升级会保留已有模式、通道、自定义任务名称和快捷方式设置。

`.sha256` 与 Release 来自同一 GitHub 仓库，因此主要用于发现下载损坏和资产不一致；GitHub 账号与仓库本身仍是信任边界。

---

[返回首页](Home) · 本文档已与正式版 **v1.1.0** 同步。
