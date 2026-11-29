# AI 独立 Skill 热度双榜｜2026-11-29

**Diagram Design 近周净增 +5,129，仍居样本增长榜第一；Last30Days +4,859。** 总榜第 10 的女娲比 Book to Skill 多 35 星。Impeccable 到 4.12.0，值得核对新运行时的校验和回退行为。

北京时间 09:01:31.920–09:01:32.245，批量读取 13 项公开 GitHub 详情 API。另复查 [Agent Skills 主题](https://github.com/search?q=topic%3Aagent-skills+stars%3A%3E30000&type=repositories)、[仓库名](https://github.com/search?q=skill+in%3Aname+stars%3A%3E30000&type=repositories)、[描述](https://github.com/search?q=skill+in%3Adescription+stars%3A%3E50000&type=repositories)，分别读 30、25、30 个有重叠的结果。是已验证样本，不是全站穷尽；搜索阈值会漏掉低星快涨项。排除多技能合集、宿主集成和通用工具，如 Ponytail、Stitch Skills、REA；Archify 默认同时装主 Skill 与 archify-pr，**只观察整库 101,240 星，不参与单 Skill 排名**。

## 总 Stars 前十

1. [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) **236,751**：给开发和 QA 的小改动、可验证目标约束；Claude Code、Cursor。不能替代实测。
2. [Taste](https://github.com/Leonxlnx/taste-skill) **122,661**：为前端、设计提供页面设计与浏览器检查；Claude Code、Codex 等。先看 hooks 和素材许可。
3. [Impeccable](https://github.com/pbakaus/impeccable) **118,541**：界面诊断、设计和润色；前端和界面 QA，Claude Code、Codex、Cursor 等。
4. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) **79,662**：给平台、安全和 QA 团队的防御性审查及证据复核；Claude Code 等具备所需工具和子 Agent 能力的宿主。
5. [Last30Days](https://github.com/mvanhorn/last30days-skill) **76,876**：给研究和产品团队的近期讨论聚合与来源归并；Claude Code、Codex、Cursor 等。部分来源覆盖受限。
6. [Diagram Design](https://github.com/cathrynlavery/diagram-design) **74,948**：给架构、文档团队的 HTML/SVG 技术图；Claude Code、Codex、Cursor 等。方向、依赖仍须逐条确认。
7. [Humanizer](https://github.com/blader/humanizer) **74,664**：给作者、编辑的文风修订；Claude Code、Codex 和兼容宿主。复核是否添了原文没有的事实。
8. [I Have ADHD](https://github.com/ayghri/i-have-adhd) **62,898**：行动优先与跨轮状态提示，适合需要分步指引的使用者；Claude Code、Cursor。非诊断或治疗。
9. [Hallmark](https://github.com/Nutlope/hallmark) **62,528**：给前端和设计团队的设计审查与改版；Claude Code、Codex、Cursor、OpenCode。不替代真实浏览器验收。
10. [女娲 Skill](https://github.com/alchaincyf/nuwa-skill) **39,259**：按人物资料组织观点和分析；研究、写作，Claude Code、Codex、Cursor 等。生成内容不是当事人原话。

## 近 7 日 Stars 净增前十

同仓库 ID 的两个快照：[11 月 22 日](https://github.com/BruceShenC/News/blob/main/daily/2026-11-22/ai-skills-ranking.md) 09:28:28.921 至本期 09:01:31.920，北京时间，约 **6 天 23 小时 33 分**；这是总 Stars 净差，包含取消 Star，不是 Trending 周榜。

1. Diagram Design：69,819 → 74,948，**+5,129**
2. Last30Days：72,017 → 76,876，**+4,859**
3. Impeccable：114,556 → 118,541，**+3,985**
4. Hallmark：59,077 → 62,528，**+3,451**
5. Cloudflare Security Audit：76,707 → 79,662，**+2,955**
6. Taste：119,754 → 122,661，**+2,907**
7. Humanizer：71,999 → 74,664，**+2,665**
8. Karpathy Guidelines：234,919 → 236,751，**+1,832**
9. I Have ADHD：61,894 → 62,898，**+1,004**
10. [Book to Skill](https://github.com/virgiliojr94/book-to-skill)：38,647 → 39,224，**+577**。把授权文档变成可追溯的知识 Skill；Claude Code、Codex、Copilot 等，适合知识库团队。

**本期建议：** Impeccable [Skill 4.12.0](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.12.0) 切到 Engine 0.1.32，发布说明称启动器在运行前校验发布的 checksum。隔离验证时，分别观察首次下载、已缓存启动和校验失败时是否拒绝运行，不能把能安装当成校验已覆盖。未安装或实测。11 月 28 日至本期约 24 小时，Diagram Design +482、Last30Days +503、Impeccable +480；近周排序和这段短窗排序不同，不能据此认定长期反超。

**公开观察记录（仓库 ID:Stars）：** 1142983825:236751、1162099055:122661、1097346685:118541、1211139949:101240、1273427276:79662、1140843380:76876、1136666433:74664、1212769188:74948、1238120057:62898、1222917575:62528、1201730379:39259、1226123343:39224、1219042200:30561。[API 示例](https://api.github.com/repos/pbakaus/impeccable)

**项目仓库是否被维护者设为只读归档状态：本期 13 项均为否（GitHub archived=false）。** 这是仓库属性，不等于维护活跃，也不是简报归档状态。
