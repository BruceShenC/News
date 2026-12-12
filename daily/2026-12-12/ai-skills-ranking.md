# AI 独立 Skill 热度双榜｜2026-12-12

**近周净增：Impeccable +3,446 继续居首，Last30Days +2,907、Taste +2,736 分列二、三。** 今天更推荐看 Last30Days 如何保留新闻日期，避免把旧消息当新证据。

**数据口径：** 北京时间 12 月 12 日约 08:59，复核固定池 14 个公开候选，按项目 README／技能定义判定，13 个符合独立分发。11 项取 GitHub 详情 API 整数，另 3 项仅取仓库页约数。读取时点不等于 GitHub 生成数据的时点。框架、市场、合集排除；这不是 GitHub 全站排名。[Archify](https://github.com/tt-a1i/archify) 整仓 **107,925** 星，包含独立配套 Skill，仅观察。

## 总 Stars｜样本前九与第十候选

1. [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills) **240,079**：先说明假设、收敛改动、写清验收目标；研发与 QA；Claude Code、Cursor。
2. [Taste](https://github.com/Leonxlnx/taste-skill) **128,321**：网页设计与浏览器检查；前端、设计；Claude Code、Codex 等。用前核对 hooks 和素材授权。
3. [Impeccable](https://github.com/pbakaus/impeccable) **125,436**：界面检查、设计与润色；前端、UI QA；Claude Code、Codex 等。
4. [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) **约 85.1k**：防御性代码审查和证据复核；安全、平台 QA；Claude Code 等兼容宿主。仅审查获授权代码。
5. [Last30Days](https://github.com/mvanhorn/last30days-skill) **83,548**：检索近期讨论与网页信息；产品、研究；Claude Code、Codex、Cursor 等。不同来源可用性不同。
6. [Diagram Design](https://github.com/cathrynlavery/diagram-design) **81,545**：生成 HTML／SVG 技术图；架构、文档；Claude Code、Codex、Cursor 等。连线与依赖须复核。
7. [Humanizer](https://github.com/blader/humanizer) **79,596**：润色模板化文风；作者、编辑；Claude Code、Codex 等。复核是否引入新事实。
8. [Hallmark](https://github.com/Nutlope/hallmark) **69,475**：网站设计、检查与改版；前端、设计；Claude Code、Codex、Cursor、OpenCode。
9. [I Have ADHD](https://github.com/ayghri/i-have-adhd) **约 66.1k**：将指引拆成可操作的短步骤；偏好结构化输出的人；Claude Code、Cursor 等，非医疗用途。
10. **第十不强排。** [Book to Skill](https://github.com/virgiliojr94/book-to-skill) **约 40.2k**，把有权使用的材料整理成可追溯 Skill，适合知识团队，支持 Claude Code、Codex、Copilot 等；[女娲 Skill](https://github.com/alchaincyf/nuwa-skill) **40,248**，以人物视角组织研究与写作，支持 Claude Code、Codex、Cursor 等。页面约数与 API 整数太接近。

## 近 7 日 Stars 净增｜9 个可比样本

[12 月 5 日约 09:07](https://github.com/BruceShenC/News/blob/main/daily/2026-12-05/ai-skills-ranking.md) 至 12 月 12 日约 08:59，北京时间约 **6 天 23 小时 52 分钟**。同一仓库 ID 的 API 整数相减，包含取消 Star；比例相对期初，非 Trending 或安装量。

1. Impeccable：121,990 → 125,436，**+3,446（2.82%）**
2. Last30Days：80,641 → 83,548，**+2,907（3.60%）**
3. Taste：125,585 → 128,321，**+2,736（2.18%）**
4. Hallmark：66,868 → 69,475，**+2,607（3.90%）**
5. Humanizer：77,087 → 79,596，**+2,509（3.25%）**
6. Diagram Design：79,141 → 81,545，**+2,404（3.04%）**
7. Karpathy Guidelines：238,529 → 240,079，**+1,550（0.65%）**
8. 女娲 Skill：39,750 → 40,248，**+498（1.25%）**
9. [归藏 PPT](https://github.com/op7418/guizang-ppt-skill)：30,880 → 31,216，**+336（1.09%）**。做技术汇报的 HTML 幻灯片，不是原生 PPTX；Claude Code、Codex 等。

**榜单变化：** 与[昨日](https://github.com/BruceShenC/News/blob/main/daily/2026-12-11/ai-skills-ranking.md)的可比排名相比，Last30Days 由第三升第二，Taste 由第五升第三。滚动窗口的起点也在移动，不把名次变化当作单日加速。[ICM Architect](https://github.com/RinDig/icm-architect) **11,295** 星，距 12 月 8 日首个整数基线不足一周，不并榜。

**值得先看 [Last30Days 4.10.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.10.0)。** 12 月 10 日的版本开始从 Brave 新闻区、Serper 热门报道区吸收窗口内有日期的报道，和普通结果合并去重并共用条数上限。作者用保存的 Serper 返回重放，同一五条上限下 JSON 新闻由 0 到 3、简报由 0 到 2；只能说明这一对照，不代表全网召回提升。可用一条窗口内报道、一条已过窗报道和一个重复链接验收：保留日期与出处，不把重复来源算两条。[合入改动与验证记录](https://github.com/mvanhorn/last30days-skill/pull/1802) 本期未运行项目；热度不等于质量或安全性。

**整数观察记录（仓库 ID:Stars）：** 1142983825:240079、1162099055:128321、1097346685:125436、1140843380:83548、1212769188:81545、1136666433:79596、1222917575:69475、1201730379:40248、1219042200:31216、1211139949:107925（仅观察）、1304957651:11295。[详情 API 示例](https://api.github.com/repos/mvanhorn/last30days-skill)

**项目仓库是否被维护者设为只读归档状态：** 11 个详情 API 样本均为否，另外 3 个未用详情 API 复核。它不是本期简报的归档状态。
