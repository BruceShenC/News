# AI 独立 Skill 热度双榜｜2026-12-07

**Hallmark 连续三期领跑，近 7 日净增 4,839 星。** 今天更值得看的是 Last30Days 的一个报告错误：总数覆盖的是 525 个 PR，仓库数却只统计了第一页。

**样本与口径：** 北京时间 12 月 7 日约 08:58，复查前期按 Agent Skills 主题、仓库名和描述找到的 13 个公开仓库，按 README 或 Skill 定义判断独立分发，12 项合格。这是固定样本，不是全站排名，可能漏掉低星快涨项目。10 项取得 GitHub 详情 API 整数，3 项使用仓库页约数；公开页面可能缓存。[Archify](https://github.com/tt-a1i/archify) 整仓 **104,490** 星，仅观察：默认同时分发配套 Skill，不能把整仓热度归给单个 Skill。框架、市场和合集不纳入。

## 总 Stars｜样本前九与第十候选

1. [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) **238,991**：把编码假设、改动范围和验收目标说清楚；研发、QA；Claude Code、Cursor。
2. [Taste](https://github.com/Leonxlnx/taste-skill) **126,376**：网页设计与浏览器检查；前端、设计；Claude Code、Codex 等。先核对 hooks 和素材授权。
3. [Impeccable](https://github.com/pbakaus/impeccable) **122,994**：界面设计、诊断与润色；前端、UI QA；Claude Code、Codex、Cursor 等。
4. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) **约 82.8k**：防御性代码审查与证据复核；安全、平台 QA；Claude Code 等兼容宿主。
5. [Last30Days](https://github.com/mvanhorn/last30days-skill) **81,431**：聚合近期讨论和来源；研究、产品；Claude Code、Codex、Cursor 等。不同来源的覆盖和权限不一致。
6. [Diagram Design](https://github.com/cathrynlavery/diagram-design) **79,883**：生成 HTML／SVG 技术图；架构、文档；Claude Code、Codex、Cursor 等。图的连线和依赖仍要核对。
7. [Humanizer](https://github.com/blader/humanizer) **77,677**：减少模板化文风；作者、编辑；Claude Code、Codex 等。注意改写是否引入新事实。
8. [Hallmark](https://github.com/Nutlope/hallmark) **67,788**：网页设计、审查与改版；前端、设计；Claude Code、Codex、Cursor、OpenCode。
9. [I Have ADHD](https://github.com/ayghri/i-have-adhd) **约 64.9k**：用行动优先和短步骤组织输出；偏好结构化指引的人；Claude Code、Cursor 等，非医疗用途。
10. **第 10 位暂不定序。** [Book to Skill](https://github.com/virgiliojr94/book-to-skill) **约 39.8k**，面向知识团队，把有权使用的文档整理成可追溯的 Skill，支持 Claude Code、Codex、Copilot 等；[女娲 Skill](https://github.com/alchaincyf/nuwa-skill) **39,823**，面向研究和写作，支持 Claude Code、Codex、Cursor 等，生成内容不是人物原话。约数与整数过近，不强排。

## 近 7 日 Stars 净增｜9 个可比样本

[11 月 30 日约 09:05](https://github.com/BruceShenC/News/blob/main/daily/2026-11-30/ai-skills-ranking.md) 至本期约 08:58，北京时间，约 **6 天 23 小时 53 分**。按同仓库 ID 的详情整数相减，已扣除取消 Star 的影响，括号为相对起点增幅。不是 Trending 或安装量；3 项缺精确值，不估算、不按零记。

1. Hallmark：62,949 → 67,788，**+4,839（7.69%）**
2. Diagram Design：75,471 → 79,883，**+4,412（5.85%）**
3. Impeccable：118,924 → 122,994，**+4,070（3.42%）**
4. Last30Days：77,454 → 81,431，**+3,977（5.13%）**
5. Taste：123,058 → 126,376，**+3,318（2.70%）**
6. Humanizer：74,972 → 77,677，**+2,705（3.61%）**
7. Karpathy Guidelines：237,169 → 238,991，**+1,822（0.77%）**
8. 女娲 Skill：39,278 → 39,823，**+545（1.39%）**
9. [归藏 PPT](https://github.com/op7418/guizang-ppt-skill)：30,611 → 30,953，**+342（1.12%）**。面向技术汇报，支持 Claude Code、Codex 等；生成 HTML 幻灯片，不是原生 PPTX。

**榜单变化：** Hallmark 本期领先 Diagram Design **427** 星，[上期](https://github.com/BruceShenC/News/blob/main/daily/2026-12-06/ai-skills-ranking.md)领先 202 星。两个滚动窗口的起点不同，不能把差额变化当成 24 小时净增。

**优先读 [Last30Days #1826](https://github.com/mvanhorn/last30days-skill/pull/1826)（12 月 4 日提出，尚未合入）。** 作者报告：旧摘要把全量 **525** 个合并 PR 和第一页 **100** 条样本中出现的 **3** 个仓库写在一起；深度模式翻完六页后，实际覆盖 **22** 个仓库。这是研究 Agent 容易漏测的一类错误：数字分别都对，拼成一句话就错。建议用两组离线数据做验收：完整分页时才允许写全量仓库数；中途超时或重复页时，只报实际覆盖，并给结论附真实合并日期。作者报告了公开数据回放和一次实时 API 对照，不代表已发布或独立复测。本期未安装、运行任何项目。

**整数观察记录（仓库 ID:Stars）：** 1142983825:238991、1162099055:126376、1097346685:122994、1140843380:81431、1212769188:79883、1136666433:77677、1222917575:67788、1201730379:39823、1219042200:30953、1211139949:104490（仅观察）。[详情 API 示例](https://api.github.com/repos/Nutlope/hallmark)

**项目仓库是否被维护者设为只读归档状态：** 10 个详情 API 样本均为否，另 3 个未用详情 API 复核。这是项目属性；简报归档另行核验。Stars 不等于成熟度或安全性。
