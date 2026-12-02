# AI 独立 Skill 热度双榜｜2026-12-02

**Diagram Design 近周净增 +5,057，仍居可比样本第一；Last30Days +4,670、Impeccable +3,995，前三顺序不变。** 今天我更建议先看 Impeccable 4.13.0：它开始区分本轮发现与上轮遗留，适合拿来检验 UI 审查报告能否支撑复测。

**口径：** 北京时间 12 月 2 日约 **08:57** 读取 13 个固定公开候选的仓库资料，沿用[上期](https://github.com/BruceShenC/News/blob/main/daily/2026-12-01/ai-skills-ranking.md)的 README／技能定义分类，复核选定更新。12 项符合独立 Skill 口径，不是 GitHub 全站榜，可能漏掉低星快涨项目。10 项读到[公开详情 API](https://api.github.com/repos/cathrynlavery/diagram-design)的整数（含仅观察的 [Archify](https://github.com/tt-a1i/archify)，102,134 星），另 3 项只有仓库页约数。读取时刻不等于数据生成时刻，页面可能有缓存。框架、市场、合集不入榜；大仓子目录不继承整仓 Stars。

## 总 Stars｜样本前十

1. [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) **237,777**：要求编码 Agent 写明假设、控制改动并定义验证目标。研发、QA；Claude Code、Cursor。
2. [Taste](https://github.com/Leonxlnx/taste-skill) **124,152**：网页设计与浏览器检查。前端、设计；Claude Code、Codex 等。安装前看 hooks 和素材授权。
3. [Impeccable](https://github.com/pbakaus/impeccable) **120,299**：界面审查与润色。前端、UI QA；Claude Code、Codex、Cursor 等。
4. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) **约 81.1k**：防御性代码审查与证据复核。平台 QA、安全团队；Claude Code 等兼容宿主，仅审查获授权的代码。
5. [Last30Days](https://github.com/mvanhorn/last30days-skill) **78,901**：汇总近期讨论及引用。研究、产品；Claude Code、Codex、Cursor 等。来源覆盖受权限与额度影响。
6. [Diagram Design](https://github.com/cathrynlavery/diagram-design) **77,119**：生成 HTML/SVG 技术图。架构、文档；Claude Code、Codex、Cursor 等。图中依赖关系仍要人工核对。
7. [Humanizer](https://github.com/blader/humanizer) **75,850**：减少文案的模板化表达。作者、编辑；Claude Code、Codex 等。复核是否添加了原文没有的事实。
8. [Hallmark](https://github.com/Nutlope/hallmark) **64,272**：辅助网站设计、审查和改版。前端、设计；Claude Code、Codex、Cursor、OpenCode。
9. [I Have ADHD](https://github.com/ayghri/i-have-adhd) **约 63.4k**：按短步骤、行动优先组织输出。适合偏好结构化指引的人；Claude Code、Cursor。非医疗用途。
10. **第 10 位不强排：** [Book to Skill](https://github.com/virgiliojr94/book-to-skill) **约 39.5k**，面向知识团队，把有权使用的文档制成可追溯 Skill，支持 Claude Code、Codex、Copilot 等；[女娲 Skill](https://github.com/alchaincyf/nuwa-skill) **39,461**，面向研究、写作，以人物观点组织思考，支持 Claude Code、Codex、Cursor 等，生成内容不是人物原话。仓库约数与 API 整数来源不同，无法稳妥定序。

## 近 7 日 Stars 净增｜9 个可比样本

[11 月 25 日 09:30](https://github.com/BruceShenC/News/blob/main/daily/2026-11-25/ai-skills-ranking.md) 至 12 月 2 日约 08:57，北京时间，实长约 **6 天 23 小时 27 分**。对同一仓库 ID 的详情值取差，差额含取消 Star；括号是相对起点增幅，不是 Trending 或安装量。3 项缺本期整数，不参与净增排序。

1. Diagram Design：72,062 → 77,119，**+5,057（7.02%）**
2. Last30Days：74,231 → 78,901，**+4,670（6.29%）**
3. Impeccable：116,304 → 120,299，**+3,995（3.43%）**
4. Hallmark：60,580 → 64,272，**+3,692（6.09%）**
5. Taste：121,129 → 124,152，**+3,023（2.50%）**
6. Humanizer：73,201 → 75,850，**+2,649（3.62%）**
7. Karpathy Guidelines：235,523 → 237,777，**+2,254（0.96%）**
8. 女娲 Skill：38,958 → 39,461，**+503（1.29%）**
9. [归藏 PPT](https://github.com/op7418/guizang-ppt-skill)：30,372 → 30,705，**+333（1.10%）**。用于技术汇报，Claude Code、Codex 等；输出 HTML 幻灯片，不是原生 PPTX。

**和昨天相比：** 9 个可比项目的近周净增名次均不变；连续两期的近周窗口起点不同，不把差额变化直接解读为加速。今天也不把不足 24 小时且有缓存可能的差额写成 24 小时净增。

**优先验证 Impeccable [Skill 4.13.0](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.0)。** 发布说明称同一页面再次审查时会列出与上次相比的变化，审查明细改由文件传递；不要把 [engine 的独立发布标签](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.34)误当成 Skill 版本。建议用一张非敏感固定页面，第一轮放两个可验证问题；第二轮修一个、留一个、再引入一个，检查报告能否分清「已修、仍在、新增」，并核对每项证据指向本轮页面。文档核验，未安装或运行。

**整数观察记录（仓库 ID:Stars）：** 1142983825:237777、1162099055:124152、1097346685:120299、1140843380:78901、1212769188:77119、1136666433:75850、1222917575:64272、1201730379:39461、1219042200:30705、1211139949:102134（仅观察）。

**项目仓库是否被维护者设为只读归档状态：** 10 个详情 API 样本均为否，另外 3 个未由详情 API 复核。这不是本期简报归档状态。兼容性为项目公开声明；Stars 不代表成熟度或安全性。
