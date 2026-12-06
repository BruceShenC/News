# AI 独立 Skill 热度双榜｜2026-12-06

**Hallmark 连续两期位列近 7 日净增第一：+4,760，比 Diagram Design 多 202 星。** 今天更值得细读的是 Diagram Design 的校验提案：挡住被裁切的标签，同时别拦住正常标签。

**样本与口径：** 北京时间 12 月 6 日约 08:59，复查固定 13 个公开仓库，按 README／Skill 定义判断独立分发，12 项合格。沿用此前的 Agent Skills 主题、仓库名和描述搜索样本，未做全站穷尽；低星快涨项目可能遗漏。10 个公开详情 API 读到整数，3 个回退到 GitHub 页面约数，可能有缓存。[Archify](https://github.com/tt-a1i/archify) **103,674** 星，仅观察：默认分发同时包含配套 Skill，不能将整仓星数算给单 Skill。框架、插件市场及合集不纳入。

## 总 Stars｜样本前九与第十候选

1. [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) **238,770**：把编码假设、改动范围和验收目标说清楚；研发、QA；Claude Code、Cursor。
2. [Taste](https://github.com/Leonxlnx/taste-skill) **125,962**：网页设计与浏览器检查；前端、设计；Claude Code、Codex 等。先核对 hooks 和素材授权。
3. [Impeccable](https://github.com/pbakaus/impeccable) **122,483**：界面设计、诊断与润色；前端、UI QA；Claude Code、Codex、Cursor 等。
4. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) **约 82.5k**：防御性代码审查与证据复核；安全、平台 QA；Claude Code 等兼容宿主。
5. [Last30Days](https://github.com/mvanhorn/last30days-skill) **81,051**：聚合近期讨论和来源；研究、产品；Claude Code、Codex、Cursor 等。不同来源的覆盖和权限不一致。
6. [Diagram Design](https://github.com/cathrynlavery/diagram-design) **79,506**：生成 HTML／SVG 技术图；架构、文档；Claude Code、Codex、Cursor 等。图的连线和依赖仍要核对。
7. [Humanizer](https://github.com/blader/humanizer) **77,334**：减少模板化文风；作者、编辑；Claude Code、Codex 等。注意改写是否引入新事实。
8. [Hallmark](https://github.com/Nutlope/hallmark) **67,288**：网页设计、审查与改版；前端、设计；Claude Code、Codex、Cursor、OpenCode。
9. [I Have ADHD](https://github.com/ayghri/i-have-adhd) **约 64.6k**：用行动优先和短步骤组织输出；偏好结构化指引的人；Claude Code、Cursor 等，非医疗用途。
10. **第 10 位暂不定序。** [Book to Skill](https://github.com/virgiliojr94/book-to-skill) **约 39.8k**，面向知识团队，把有权使用的文档整理成可追溯的 Skill，支持 Claude Code、Codex、Copilot 等；[女娲 Skill](https://github.com/alchaincyf/nuwa-skill) **39,767**，面向研究和写作，支持 Claude Code、Codex、Cursor 等，生成内容不是人物原话。约数与整数过近，不强排。

## 近 7 日 Stars 净增｜9 个可比样本

[11 月 29 日 09:01:32](https://github.com/BruceShenC/News/blob/main/daily/2026-11-29/ai-skills-ranking.md) 至本期约 08:59，北京时间，约 **6 天 23 小时 57 分**。按同仓库 ID 的详情整数作差，含取消 Star，括号为相对起点增幅；不是 Trending 周榜数字或安装量。3 项缺本期整数，未估算、未按零处理。

1. Hallmark：62,528 → 67,288，**+4,760（7.61%）**
2. Diagram Design：74,948 → 79,506，**+4,558（6.08%）**
3. Last30Days：76,876 → 81,051，**+4,175（5.43%）**
4. Impeccable：118,541 → 122,483，**+3,942（3.33%）**
5. Taste：122,661 → 125,962，**+3,301（2.69%）**
6. Humanizer：74,664 → 77,334，**+2,670（3.58%）**
7. Karpathy Guidelines：236,751 → 238,770，**+2,019（0.85%）**
8. 女娲 Skill：39,259 → 39,767，**+508（1.29%）**
9. [归藏 PPT](https://github.com/op7418/guizang-ppt-skill)：30,561 → 30,904，**+343（1.12%）**。面向技术汇报，支持 Claude Code、Codex 等；输出 HTML 幻灯片，不是原生 PPTX。

**榜单变化：** [上期](https://github.com/BruceShenC/News/blob/main/daily/2026-12-05/ai-skills-ranking.md) Hallmark 领先 Diagram Design 98 星，本期领先 202 星；窗口起点跟着日期移动，不能读成单日增速翻倍。

**优先读 [Diagram Design #581](https://github.com/cathrynlavery/diagram-design/pull/581)（12 月 5 日提出，尚未合入）。** [报告](https://github.com/cathrynlavery/diagram-design/issues/580)中，一个 160 px 宽节点的标签按字体度量约 148.5 px，旧检查却估成约 180 px；另一个标签的锚点在画布内，但文字实际被裁切，旧检查仍放行。可借鉴成成对回归：同版本、等字体加载后，正常标签应通过，锚点在内但文字被裁切应失败。作者报告了分支上的测试，不是发布承诺；本期未安装或实测。另可读 [Book to Skill v2.1.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.1.0)：生成内容可选输出来源记录，适合验证结论能否回指授权原文，不能据此推断回答准确率。

**整数观察记录（仓库 ID:Stars）：** 1142983825:238770、1162099055:125962、1097346685:122483、1140843380:81051、1212769188:79506、1136666433:77334、1222917575:67288、1201730379:39767、1219042200:30904、1211139949:103674（仅观察）。[详情 API 示例](https://api.github.com/repos/Nutlope/hallmark)

**项目仓库是否被维护者设为只读归档状态：** 10 个详情 API 样本均为否，另 3 个未用详情 API 复核。这是项目属性，与本期简报是否归档无关。Stars 不代表维护活跃度、成熟度或安全性。
