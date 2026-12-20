<div align="center">

# YiClaw

**运维工程师 · 把运维资料做成可离线核对的 AI 技能**

NetBackup · 云运维 · Local-first

</div>

---

## 我在做什么

把运维手册、云账单、报价需求、告警和 SOP，做成 AI 助手可以安全使用的本地技能。它们离线可查、证据可核对、风险有边界，不替人操作生产环境。

- **离线可用**：数据留在本机，不依赖云端知识库
- **证据可核对**：结论标明依据，证据不足时明确降级
- **风险有边界**：高危操作显式标记，变更和删除类动作只给方案

## 核心技能

| 项目 | 解决什么问题 | 形态 |
|---|---|---|
| **[NBU Command Kit](https://github.com/YiClaw/nbu-command-kit)** | NetBackup 命令与状态码离线检索：177 条命令、157 个状态码、84 个运维场景，21 条高危命令显式标记 | Python · AI 技能 |
| **[Cloud Health Check](https://github.com/YiClaw/cloud-health-check)** | 把云账单、资源清单、告警、SOP 和 IaC 变成可核对的巡检、排障、应急、容灾与成本分析文档 | Python · AI 技能 |
| **[Cloud Quote Master](https://github.com/YiClaw/cloud-quote-master)** | 把腾讯云资源需求变成带目录价和折扣价的 Excel 报价表，价格来自官方接口实时询价 | Python · AI 技能 |

采购前用 **Cloud Quote Master**，运营期用 **Cloud Health Check**，专项排障用 **NBU Command Kit**。

## macOS 实验

| 项目 | 一句话 |
|---|---|
| **[SSHUltra](https://github.com/YiClaw/macos-remote)** | 开源 SSH 工作台：分屏终端、批量命令和 SFTP。当前为预览版。 |
| **[GoodBar](https://github.com/YiClaw/macos-goodbar)** | Touch Bar / 菜单栏助手：AI 额度、系统状态和快捷控制。当前为实验预览。 |

## 接下来

- 把 NetBackup 命令台做成可被真实运维流程反复使用的旗舰项目
- 补齐核心技能的发布、示例和真实场景验证
- 根据真实反馈扩展云运维与存储备份技能

## 联系

- 项目问题与建议，请在对应仓库提交 Issue
- 其他交流，请通过 GitHub 私信联系

---

*Last updated: 2026-12*
