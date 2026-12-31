<div align="center">

# YiClaw

**运维工程师 · 把运维资料做成可离线核对的 AI 技能**

NetBackup · 云运维 · Local-first

</div>

---

## 按目标选择：一条命令，看到什么

所有命令从对应仓库根目录运行。状态与 Release 命令只查询 GitHub；本地样例命令使用仓库内示例数据。

| 目标 | 项目 / 一条命令 | 预期输出 |
|---|---|---|
| 查 NetBackup 命令、状态码和场景 | [NBU Command Kit](https://github.com/YiClaw/nbu-command-kit) · `python3 scripts/nbu_lookup.py stats` | 收录统计：177 条命令、157 个状态码、84 个场景；退出码 0 |
| 检查账单样例 | [Cloud Health Check](https://github.com/YiClaw/cloud-health-check) · `python3 scripts/summarize_billing.py examples/billing-sample.json` | JSON 汇总含 `"status": "partial"` 与无效行说明；样例退出码 2 |
| 不用云凭证检查报价结构 | [Cloud Quote Master](https://github.com/YiClaw/cloud-quote-master) · `python3 scripts/build_quote.py --config assets/sample_config.json --output /tmp/quote.xlsx --dry-run` | `status=partial full_total=null fields_checked=region,zone,image_id,items`；不联网、不运行 tccli |
| 查看 GoodBar 下载版本 | [GoodBar](https://github.com/YiClaw/macos-goodbar) · `gh release view v0.3.6 --repo YiClaw/macos-goodbar --json tagName --jq .tagName` | `v0.3.6`；该 Release 有 arm64 与 x86_64 zip |
| 查看 SSHUltra 下载版本 | [SSHUltra](https://github.com/YiClaw/macos-remote) · `gh release view v0.2.3 --repo YiClaw/macos-remote --json tagName --jq .tagName` | `v0.2.3`；该 Release 只提供 arm64 zip |
| 查看账号切换源码快照 | [Workbuddy Switch](https://github.com/YiClaw/ai-workbuddy-switch) · `gh repo view YiClaw/ai-workbuddy-switch --json name,hasIssuesEnabled --jq '{name,hasIssuesEnabled}'` | 仓库名与 `hasIssuesEnabled: false`；本仓没有公开 Release 或安装包 |
| 查看择栖官方桌面版 | [ZeQi 官方仓](https://github.com/banbanzhige/zeqi) · `gh release view v1.2.11 --repo banbanzhige/zeqi --json tagName --jq .tagName` | `v1.2.11`；YiClaw fork 不发布安装包 |
| 使用 UEditor Plus 文档 / 发行页 | [UEditor Plus 官方 Releases](https://github.com/modstart-lib/ueditor-plus/releases) · `gh release view snapshot --repo YiClaw/macos-ueditor --json tagName --jq .tagName` | `snapshot`；这是 YiClaw 镜像的快照发行，不是上游稳定版 |
| 查 Codex Adaptive Agents 来源状态 | [上游仓](https://github.com/aweiht/codex-adaptive-agents) · `gh repo view YiClaw/codex-adaptive-agents --json isArchived --jq .isArchived` | `true`；YiClaw 仓为只读归档镜像，安装与更新请走上游 |

## 仓库状态

版本与 GitHub 状态于 **2026-12-31** 通过 `gh` 只读查询核对。CI 列只描述仓库工作流与最近可查运行，不代表本机安装或真实账号场景验收。

| 项目 | 当前版本 / 来源 | 最新 Release | CI | 最近核对 |
|---|---|---|---|---|
| [NBU Command Kit](https://github.com/YiClaw/nbu-command-kit) | 2.0.0 | 无 | 未配置 GitHub Actions | 2026-12-31 |
| [Cloud Health Check](https://github.com/YiClaw/cloud-health-check) | 1.0.0 | 无 | 未配置 GitHub Actions | 2026-12-31 |
| [Cloud Quote Master](https://github.com/YiClaw/cloud-quote-master) | 1.0.0 | 无 | 未配置 GitHub Actions | 2026-12-31 |
| [GoodBar](https://github.com/YiClaw/macos-goodbar) | main / Release：0.3.6；`release/goodbar-0.6.5` 分支：0.6.5 build 24 | [v0.3.6](https://github.com/YiClaw/macos-goodbar/releases/tag/v0.3.6) | macOS CI 工作流启用；main 最近一次 CI 失败（2026-12-21） | 2026-12-31 |
| [SSHUltra](https://github.com/YiClaw/macos-remote) | 0.2.3 preview | [v0.2.3](https://github.com/YiClaw/macos-remote/releases/tag/v0.2.3) | CI 工作流启用；main 最近一次 CI 成功（2026-12-21） | 2026-12-31 |
| [Workbuddy Switch](https://github.com/YiClaw/ai-workbuddy-switch) | 0.1.5 源码快照 | 无 | macOS ARM64 checks 启用；main 最近一次成功（2026-11-22） | 2026-12-31 |
| [ZeQi](https://github.com/YiClaw/zeqi) | fork 镜像；上游 v1.2.11 | [上游 v1.2.11](https://github.com/banbanzhige/zeqi/releases/tag/v1.2.11) | fork 未配置工作流；上游 CI 最近成功（2026-12-31） | 2026-12-31 |
| [UEditor Plus](https://github.com/YiClaw/macos-ueditor) | 镜像 snapshot | [snapshot](https://github.com/YiClaw/macos-ueditor/releases/tag/snapshot) | Snapshot Build 最近成功（2026-11-09）；Release、PR Verification 工作流启用 | 2026-12-31 |
| [Codex Adaptive Agents](https://github.com/YiClaw/codex-adaptive-agents) | 0.9.0 归档镜像 | 无 | 镜像已归档；没有最近运行记录 | 2026-12-31 |

## 项目定位

- 采购前用 **Cloud Quote Master**，运营期用 **Cloud Health Check**，NetBackup 专项检索用 **NBU Command Kit**。
- **SSHUltra** 与 **GoodBar** 是 macOS 预览项目；下载时以各自 Release 资产为准。
- **Workbuddy Switch、ZeQi、UEditor Plus、Codex Adaptive Agents** 是 fork 或镜像。源码、下载和反馈入口见各项目首屏声明；归档镜像的安装与更新以 Codex Adaptive Agents 上游为准。

## 联系

- NBU、Cloud Health Check、Cloud Quote Master、GoodBar、SSHUltra 的问题与建议，可到对应仓库提交 Issue。
- Workbuddy Switch、ZeQi、UEditor Plus 和 Codex Adaptive Agents 的官方来源、下载与反馈边界，见对应仓库 README 首屏。
- 其他交流，请通过 GitHub 私信联系。

---

*GitHub 状态最后核对：2026-12-31。*
