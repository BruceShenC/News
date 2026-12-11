# AI 独立 Skill 热度双榜｜2026-12-11

**近周净增：Impeccable +3,426 居首，Hallmark +3,156、Last30Days +3,021 紧随。** 本期最值得看的是 Impeccable 的检测证据从「每类一条」细化到具体元素。

北京时间 12 月 11 日约 09:01，复核固定池 14 个公开候选，按 README／技能定义识别独立分发对象，13 个符合。11 项取 GitHub 仓库详情 API 整数（含 Archify、ICM），3 项仅取仓库页面约数；读取时间不等于 GitHub 生成数据的时间，不是全站排名。框架、市场、多技能合集不入榜。[Archify](https://github.com/tt-a1i/archify) 整仓 **107,363** 星，仅观察，不归给其中某一个 Skill。

## 总 Stars｜样本前九与第十候选

1. [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) **239,942**：明确假设、限制改动和验证目标；研发、QA；Claude Code、Cursor。
2. [Taste](https://github.com/Leonxlnx/taste-skill) **127,938**：网页设计与浏览器检查；前端、设计；Claude Code、Codex 等。先核对 hooks 和素材授权。
3. [Impeccable](https://github.com/pbakaus/impeccable) **125,000**：界面诊断、设计和润色；前端、UI QA；Claude Code、Codex 等。
4. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) **约 84.2k**：防御性代码审查与证据复核；安全、平台 QA；Claude Code 等，仅用于获授权的代码。
5. [Last30Days](https://github.com/mvanhorn/last30days-skill) **83,170**：找近期讨论和来源；研究、产品；Claude Code、Codex、Cursor 等。来源权限与覆盖不一致。
6. [Diagram Design](https://github.com/cathrynlavery/diagram-design) **81,304**：HTML／SVG 技术图；架构、文档；Claude Code、Codex、Cursor 等。连线与依赖仍需验收。
7. [Humanizer](https://github.com/blader/humanizer) **79,158**：减少模板化文风；写作、编辑；Claude Code、Codex 等。核对是否引入新事实。
8. [Hallmark](https://github.com/Nutlope/hallmark) **69,251**：网站设计、检查和改版；前端、设计；Claude Code、Codex、Cursor、OpenCode。
9. [I Have ADHD](https://github.com/ayghri/i-have-adhd) **约 66.0k**：把指引改成行动优先、短步骤；Claude Code、Cursor 等，非医疗用途。
10. **第 10 位不强排。** [Book to Skill](https://github.com/virgiliojr94/book-to-skill) **约 40.2k**，把有权使用的文档整理成可追溯 Skill，面向知识团队，支持 Claude Code、Codex、Copilot 等；[女娲 Skill](https://github.com/alchaincyf/nuwa-skill) **40,177**，用人物视角组织研究和写作，支持 Claude Code、Codex、Cursor 等，生成内容不是人物原话。整数与约数过近。

## 近 7 日 Stars 净增｜9 个可比样本

[12 月 4 日约 09:00](https://github.com/BruceShenC/News/blob/main/daily/2026-12-04/ai-skills-ranking.md)至 12 月 11 日约 09:01，北京时间，约 **7 天 1 分钟**。同一仓库 ID 的详情 API 整数相减，计入取消 Star；百分比相对期初，不是 GitHub Trending 值。

1. Impeccable：121,574 → 125,000，**+3,426（2.82%）**
2. Hallmark：66,095 → 69,251，**+3,156（4.77%）**
3. Last30Days：80,149 → 83,170，**+3,021（3.77%）**
4. Diagram Design：78,473 → 81,304，**+2,831（3.61%）**
5. Taste：125,140 → 127,938，**+2,798（2.24%）**
6. Humanizer：76,689 → 79,158，**+2,469（3.22%）**
7. Karpathy Guidelines：238,289 → 239,942，**+1,653（0.69%）**
8. 女娲 Skill：39,679 → 40,177，**+498（1.26%）**
9. [归藏 PPT](https://github.com/op7418/guizang-ppt-skill)：30,831 → 31,180，**+349（1.13%）**。技术汇报用 HTML 幻灯片，不是原生 PPTX；Claude Code、Codex 等。

**榜单变化：** Impeccable 领先 Hallmark 270 星。昨天是晚间补采、窗口更长，不能据此断言单日加速。[ICM Architect](https://github.com/RinDig/icm-architect) **10,949** 星（12 月 8 日首个整数基线 8,818），不足一周，不并榜。

**值得先看 [Impeccable 4.13.7](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.7)。** 12 月 10 日的 beta 说明称，同类低对比度等问题可以按元素报出；显式指定的程序缺失或不可执行时明确报错，不默默换成另一个版本。[转稳定版的 PR](https://github.com/pbakaus/impeccable/pull/2043)已合入；未核验各分发渠道。可用合成页面验证：两个同类坏元素、一个正常对照，应返回两个独立可定位的问题，正常元素不误报。未运行项目；热度不等于质量或安全性。

**整数观察记录（仓库 ID:Stars）：** 1142983825:239942、1162099055:127938、1097346685:125000、1140843380:83170、1212769188:81304、1136666433:79158、1222917575:69251、1201730379:40177、1219042200:31180、1211139949:107363（仅观察）、1304957651:10949。[详情 API 示例](https://api.github.com/repos/pbakaus/impeccable)

**项目仓库是否被维护者设为只读归档状态：** 11 个通过详情 API 核对的仓库均为否，另外 3 个未用详情 API 复核。此处是项目属性，不是本期简报的归档状态。
