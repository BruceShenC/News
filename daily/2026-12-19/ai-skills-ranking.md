# AI 独立 Skill 热度双榜｜2026-12-19

**近 7 日净增前三：Impeccable +2,729、Humanizer +2,589、ICM Architect +2,166。** 本期收紧计数口径：Taste 和女娲转为观察，不把多技能仓的总 Stars 归给其中一个 Skill。

北京时间 12 月 19 日约 09:04，复核 14 个固定候选的 GitHub 仓库详情 API，11 个入榜；补查公开发现页，未把规范项目或合集纳入。不是全 GitHub 穷尽排名。仓库计数取样时点不等于 GitHub 实际刷新时点。

## 总 Stars｜样本前十

1. [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) **241,914**：限制改动范围、明确验收；研发、QA；Claude Code、Cursor。
2. [Impeccable](https://github.com/pbakaus/impeccable) **128,165**：界面诊断与润色；前端、UI QA；Claude Code、Codex 等。
3. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) **88,802**：防御性审查与证据复核；安全、平台 QA；Claude Code 等，仅限已授权代码。
4. [Last30Days](https://github.com/mvanhorn/last30days-skill) **85,668**：近期讨论与来源梳理；产品、研究；Claude Code、Codex、Cursor 等。
5. [Diagram Design](https://github.com/cathrynlavery/diagram-design) **82,870**：可编辑 HTML/SVG 技术图；架构、文档；Claude Code、Codex、Cursor 等。
6. [Humanizer](https://github.com/blader/humanizer) **82,185**：英文编辑；作者、编辑；Claude Code、Codex 等，需独立核对原文事实。
7. [Hallmark](https://github.com/Nutlope/hallmark) **71,310**：网页设计与检查；前端、设计；Claude Code、Codex、Cursor、OpenCode。
8. [I Have ADHD](https://github.com/ayghri/i-have-adhd) **67,053**：把指引拆成短步骤；偏好结构化说明者；Claude Code、Cursor 等，非医疗用途。
9. [Book to Skill](https://github.com/virgiliojr94/book-to-skill) **40,569**：把有权使用的资料变成可追溯技能；知识团队；Claude Code、Codex、Copilot 等。
10. [归藏 PPT](https://github.com/op7418/guizang-ppt-skill) **31,489**：HTML 技术汇报幻灯片；研发、文档；Claude Code、Codex 等，非原生 PPTX。

## 近 7 日 Stars 净增｜8 个可比样本

对照 [12 月 12 日约 08:59](https://github.com/BruceShenC/News/blob/main/daily/2026-12-12/ai-skills-ranking.md)，间隔约 **7 天 5 分钟**。同一仓库 ID 的两个整数相减，包含取消 Star；同增量按相对期初的增幅排序；不是 Trending 或安装量。Cloudflare Security Audit、I Have ADHD、Book to Skill 期初只有约数，不混排。

1. [Impeccable](https://github.com/pbakaus/impeccable)：125,436 → 128,165，**+2,729**
2. [Humanizer](https://github.com/blader/humanizer)：79,596 → 82,185，**+2,589**
3. [ICM Architect](https://github.com/RinDig/icm-architect)：11,295 → 13,461，**+2,166**。把工作拆成文件、步骤和状态；研发、QA；支持 Skill 与文件读取的宿主。
4. [Last30Days](https://github.com/mvanhorn/last30days-skill)：83,548 → 85,668，**+2,120**
5. [Hallmark](https://github.com/Nutlope/hallmark)：69,475 → 71,310，**+1,835**
6. [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills)：240,079 → 241,914，**+1,835**
7. [Diagram Design](https://github.com/cathrynlavery/diagram-design)：81,545 → 82,870，**+1,325**
8. [归藏 PPT](https://github.com/op7418/guizang-ppt-skill)：31,216 → 31,489，**+273**

**近 24 小时单列：** [12 月 18 日约 08:59](https://github.com/BruceShenC/News/blob/main/daily/2026-12-18/ai-skills-ranking.md)至本期，Impeccable +387、Humanizer +333、Last30Days +288。榜位变化包含口径调整，不等于项目降温。

**分类更正：** [Taste](https://github.com/Leonxlnx/taste-skill#install) 的设计和文案可分别安装，**131,027** 星只属于共享仓库。[女娲](https://github.com/alchaincyf/nuwa-skill) 同仓另有带独立 `SKILL.md` 的人物示例，**40,748** 星也仅观察。这两项以前按单 Skill 计入，本期纠正。[Archify](https://github.com/tt-a1i/archify) 整仓 **112,164** 星仍不算给配套 Skill。

**值得读 [ICM Architect 的工作区验收方法](https://github.com/RinDig/icm-architect#what-it-does)。** 用合成的三步测试工作区做交接：给一个从未参与的 Agent 入口文件和当前状态，对照「验收记录确实存在」与「状态写完成但缺记录」。看它能否定位当前步骤、指出证据缺口并停止，而不是只看是否会读目录。先走只读验证，不让工具重排真实仓库。未安装或运行；热度不等于成熟度或安全性。

**整数记录（仓库 ID:Stars）：** 1142983825:241914、1162099055:131027（观察）、1097346685:128165、1273427276:88802、1140843380:85668、1212769188:82870、1136666433:82185、1222917575:71310、1238120057:67053、1201730379:40748（观察）、1226123343:40569、1219042200:31489、1211139949:112164（观察）、1304957651:13461。[详情 API 示例](https://api.github.com/repos/RinDig/icm-architect)

**项目仓库是否被维护者设为只读归档状态：** 14 个详情 API 样本均为否。这是项目属性，不代表本期简报的归档状态。
