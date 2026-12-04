# AI 独立 Skill 热度双榜｜2026-12-04

**Diagram Design 近周净增 +4,568 居首；Hallmark +4,412 升至第二，与榜首差 156 星。** 这次最值得看的是 Diagram Design 把「检查图表」加进 PR 门禁，且找不到待检文件时会明确失败。

**样本与口径：** 北京时间 12 月 4 日约 09:00 核对同一批 13 个公开仓库，以 README 与 Skill 定义的独立分发边界为准，共 12 项合格。这不是 GitHub 全站排名，可能漏掉低星快涨项目。10 项取详情 API 整数，另 3 项取仓库页约数；读取时间不等于数据生成时间，来源可能有缓存。[Archify](https://github.com/tt-a1i/archify) **102,912** 星，仅观察，不把综合仓库的星数算给单个附带 Skill。框架、市场与合集不入榜。

## 总 Stars｜样本前十

1. [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) **238,289**：编码假设、小改动和验证目标；研发、QA；Claude Code、Cursor。
2. [Taste](https://github.com/Leonxlnx/taste-skill) **125,140**：网页设计与浏览器检查；前端、设计；Claude Code、Codex 等，先看 hooks 和素材授权。
3. [Impeccable](https://github.com/pbakaus/impeccable) **121,574**：界面设计、审查和复测；前端、UI QA；Claude Code、Codex、Cursor 等。
4. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) **约 82.0k**：防御性代码审查与证据复核；安全、平台 QA；Claude Code 等兼容宿主，仅审查获授权的代码。
5. [Last30Days](https://github.com/mvanhorn/last30days-skill) **80,149**：近期跨来源讨论及引用；研究、产品；Claude Code、Codex、Cursor 等，来源覆盖受权限和额度影响。
6. [Diagram Design](https://github.com/cathrynlavery/diagram-design) **78,473**：HTML／SVG 技术图解；架构、文档；Claude Code、Codex、Cursor 等，依赖方向仍需核对。
7. [Humanizer](https://github.com/blader/humanizer) **76,689**：减少模板化文风；作者、编辑；Claude Code、Codex 等，谨防引入原文没有的事实。
8. [Hallmark](https://github.com/Nutlope/hallmark) **66,095**：站点设计、审查和改版；前端、设计；Claude Code、Codex、Cursor、OpenCode。
9. [I Have ADHD](https://github.com/ayghri/i-have-adhd) **约 63.9k**：用短步骤和行动优先组织输出；偏好结构化指引的人；Claude Code、Cursor，非医疗用途。
10. **第 10 位不强排：** [Book to Skill](https://github.com/virgiliojr94/book-to-skill) **约 39.6k**，将有权使用的文档制成可追溯知识 Skill，适合知识团队，支持 Claude Code、Codex、Copilot 等；[女娲 Skill](https://github.com/alchaincyf/nuwa-skill) **39,679**，面向研究、写作，以人物观点组织思考，支持 Claude Code、Codex、Cursor 等，生成内容不是人物原话。约数与整数不能在这里可靠定序。

## 近 7 日 Stars 净增｜9 个可比样本

[11 月 27 日 10:38](https://github.com/BruceShenC/News/blob/main/daily/2026-11-27/ai-skills-ranking.md) 到 12 月 4 日约 09:00，北京时间，实际约 **6 天 22 小时 22 分**。按同一个 GitHub 仓库 ID 的详情整数相减。含取消 Star，括号为相对起点增长率，不是 Trending 或安装量；缺本期整数的 3 项不参与排序。

1. Diagram Design：73,905 → 78,473，**+4,568（6.18%）**
2. Hallmark：61,683 → 66,095，**+4,412（7.15%）**
3. Last30Days：75,813 → 80,149，**+4,336（5.72%）**
4. Impeccable：117,578 → 121,574，**+3,996（3.40%）**
5. Taste：122,007 → 125,140，**+3,133（2.57%）**
6. Humanizer：74,022 → 76,689，**+2,667（3.60%）**
7. Karpathy Guidelines：235,941 → 238,289，**+2,348（1.00%）**
8. 女娲 Skill：39,109 → 39,679，**+570（1.46%）**
9. [归藏 PPT](https://github.com/op7418/guizang-ppt-skill)：30,493 → 30,831，**+338（1.11%）**。适合做技术汇报；Claude Code、Codex 等，输出 HTML 幻灯片而非原生 PPTX。

**榜单变化：** 对比[昨日](https://github.com/BruceShenC/News/blob/main/daily/2026-12-03/ai-skills-ranking.md)，Hallmark 与 Last30Days 交换第 2、3 名，本期差 76 星。两次起点和有效长度不同，不据此判定持续加速。

**值得读：Diagram Design 的 [图表 CI 检查](https://github.com/cathrynlavery/diagram-design/pull/564) 与 [缺陷草稿](https://github.com/cathrynlavery/diagram-design/pull/569)。** 两项分别于 11 月 30 日和 12 月 1 日合入 main。前者复查已提交的 HTML 图，匹配不到文件也会失败；作者报告 238 份示例通过。适合做三格验收：正常图通过、几何问题定位到文件与行、图目录改名后未匹配应失败。后者默认先展示脱敏草稿再外发，项目另有自动上报选项；企业环境建议保留人工确认，先用合成日志检查是否泄露不该外发的内容。本期未安装、运行或提交 Issue。

**整数观察记录（仓库 ID:Stars）：** 1142983825:238289、1140843380:80149、1222917575:66095、1211139949:102912（仅观察）、1162099055:125140、1097346685:121574、1136666433:76689、1212769188:78473、1201730379:39679、1219042200:30831。[详情 API 示例](https://api.github.com/repos/cathrynlavery/diagram-design)

**项目仓库是否被维护者设为只读归档状态：** 10 个详情 API 样本均为否；另外 3 个未用详情 API 复核。与本期简报归档无关。平台兼容性来自项目声明，Stars 不代表成熟度或安全性。
